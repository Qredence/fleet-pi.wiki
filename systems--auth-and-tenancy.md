# Auth and tenancy

Active contributors: Zachary Bensalem

Fleet Pi enforces single-tenant isolation across local development, serverless Cloudflare Workers, and managed Neon Postgres databases. Because the system manages sensitive artifacts, arbitrary shell execution via Daytona sandboxes, and user-provided API keys (BYOK), the authentication and tenancy layer guarantees that transcripts, configuration, and compute resources are inaccessible to unauthorized callers or adjacent tenants.

This page covers authentication backend resolution, same-origin proxying, JWT validation, CSRF defenses, named rate limits, session and run ownership enforcement, PostgreSQL Row-Level Security (RLS) under the `fleet_pi_app` role, cryptographic storage of provider credentials, account erasure, and deployment trust zones.

## Purpose

The auth and tenancy architecture secures the workspace across heterogeneous execution targets:

- **Unified access control across trust zones**: Seamless authentication whether running locally with SQLite, in ephemeral test harnesses, or on Cloudflare Workers backed by Neon Managed Auth.
- **Fail-closed multi-tenancy**: Hosted deployments strictly forbid unauthenticated turns, orphan session mirror records, and unverified cross-user reads.
- **Defense-in-depth database isolation**: PostgreSQL Row-Level Security (`FORCE ROW LEVEL SECURITY`) coupled with a restricted runtime role (`fleet_pi_app`) ensures database connections cannot bypass tenant boundaries even if application logic falters.
- **Zero-knowledge credential storage**: User BYOK keys are encrypted with AES-256-GCM using keys derived from platform secrets; org-level LLM keys are scrubbed from worker execution environments.
- **Auditable ownership and lifecycle management**: Sessions, runs, and tool mutations are bound to verified user IDs, backed by tombstones and account erasure capabilities.

## Directory layout

Authentication and tenant isolation modules are located across the web runtime, database migrations, and deployment boundary checks:

```text
apps/web/src/lib/auth/
├── auth-mode.ts                     # Client-safe backend resolver
├── chat-api-auth.ts                 # Server auth gates (withAuthenticatedChatRequest, ownership)
├── neon-managed-auth.ts             # Same-origin reverse proxy and cookie rewrite
├── jwt-verify.ts                    # Remote JWKS Bearer JWT verification (jose)
├── csrf.ts                          # Double-submit cookie CSRF tokens
├── crypto.ts                        # AES-256-GCM BYOK credential encryption
├── auth-host-policy.ts              # Origin and host validation rules
├── legacy-better-auth-server.ts     # Local Better Auth server wiring
├── legacy-better-auth-tanstack-plugins.ts # Local Better Auth TanStack integration
├── server.ts                        # Server entry resolving auth client
└── client.ts                        # Client-side auth hook and state

apps/web/src/lib/db/
├── pi-session-ownership-db.ts       # Database ownership verification and GUC setup
├── session-ownership.ts             # Status evaluation (owned, foreign, missing, orphan, deleted)
├── chat-postgres-session-owner-fn.ts# SECURITY DEFINER probe (fleet_pi_check_session_owner)
├── chat-postgres-force-rls.ts       # Migration forcing RLS on pi_* tables
├── chat-postgres-app-role-grants.ts # Privilege reconciliation for fleet_pi_app
├── chat-postgres-session-tombstones.ts # Tombstones schema for deleted conversations
├── chat-postgres-data-api-revoke.ts # Revokes permissions from authenticated/anonymous roles
└── pi-session-deletion.ts          # Relational data erasure routine

apps/web/src/lib/deployment/
├── boot-check.ts                    # Boot-time environment validation
├── environment.ts                   # Deployment surface helpers (isHostedDeployment, isCloudflareDeployment)
├── trust-zone.ts                    # Trust zones (local, cloudflare-production, cloudflare-preview)
├── edge-rate-limit.ts               # Named edge rate limiters (FLEET_PI_SIGN_IN, FLEET_PI_CHAT_START)
├── neon-postgres.ts                 # Managed Postgres bootstrap helpers
├── neon-preview-connection.ts       # Preview branch connection resolution
├── preview-worker-isolation.ts      # Preview Worker isolation guards
├── readiness.ts                     # Deployment gate validating RLS, markers, and migrations
└── wrangler-preview-json.ts         # Preview Wrangler config generation

apps/web/src/routes/api/
├── auth/$.ts                        # Wildcard route handling /api/auth/* proxying
└── chat/account.ts                  # DELETE /api/chat/account (erases transcripts and keys)
```

## Table of auth surfaces

Fleet Pi runs across multiple deployment targets with distinct identity providers and persistence guarantees:

| Surface | Deployment Environment | Identity Backend | Session Mechanism | Database Tenancy | Failure Policy |
| --- | --- | --- | --- | --- | --- |
| **Local Anonymous** | Local Vite | None (`isLocalAnonymousAuthAllowed() = true`) | Anonymous or client-supplied IDs | Optional local Neon mirror; RLS not enforced | Fails open |
| **Local Better Auth** | Local Vite | Better Auth (`.fleet/auth.sqlite`) | Cookie: `better-auth.session_token` | Local SQLite or optional Postgres mirror | Fails open |
| **Cloudflare Production** | Cloudflare Workers (`cloudflare-production`) | Neon Managed Auth (`neon_auth` schema) | First-party proxy cookies (`__Secure-neon-auth*`) | Postgres `pi_*`, `FORCE RLS`, `fleet_pi_app` role | Fails closed |
| **Cloudflare Preview** | Cloudflare Workers (`cloudflare-preview`) | Neon Managed Auth | First-party proxy cookies | Dedicated preview database branch; isolated marker | Fails closed |

## Key abstractions

| Abstraction | Location | Description |
| --- | --- | --- |
| `AuthBackend` | `apps/web/src/lib/auth/auth-mode.ts` | Type union (`"local-better-auth" \| "neon-managed"`) indicating the active identity provider. |
| `AuthenticatedChatContext` | `apps/web/src/lib/auth/chat-api-auth.ts` | Payload containing resolved `authSession` and normalized `userId` passed to protected route handlers. |
| `SessionOwnershipStatus` | `apps/web/src/lib/db/session-ownership.ts` | State discriminator: `"owned"`, `"foreign"`, `"missing"`, `"orphan"`, or `"deleted"`. |
| `fleet_pi_check_session_owner` | `apps/web/src/lib/db/chat-postgres-session-owner-fn.ts` | `SECURITY DEFINER` SQL function evaluating ownership and tombstone states without exposing foreign row data. |
| `fleet_pi_app` | `apps/web/src/lib/db/chat-postgres-app-role-grants.ts` | Non-owner, non-superuser PostgreSQL role executing all production queries under RLS. |
| `DeploymentTrustZone` | `apps/web/src/lib/deployment/trust-zone.ts` | Environment indicator (`"local"`, `"cloudflare-production"`, `"cloudflare-preview"`). |
| `EdgeRateLimitRule` | `apps/web/src/lib/deployment/edge-rate-limit.ts` | Rate limiter rule definition governing sign-in attempts and chat initiation. |

## How it works

The authorization lifecycle spans edge inspection, identity resolution, route gates, database context initialization, and cryptographic operations.

```mermaid
flowchart TD
    Req[Incoming HTTP Request] --> RateLimit{Edge Rate Limit Exceeded?}
    RateLimit -->|Yes| R429[HTTP 429 Too Many Requests]
    RateLimit -->|No| AuthCheck[Check Request Credentials]

    AuthCheck --> HasBearer{Bearer Token in Header?}
    HasBearer -->|Yes| VerifyJWT[verifyNeonAuthAccessToken via JWKS]
    VerifyJWT -->|Valid JWT| SetUser[Set Authenticated User ID]
    VerifyJWT -->|Invalid JWT| FailAuth[Return 401 Unauthorized]

    HasBearer -->|No| CheckCookie{Session Cookie Present?}
    CheckCookie -->|Yes| ProxySession[Fetch Session from Auth Provider]
    ProxySession -->|Active Session| SetUser
    ProxySession -->|No Session| CheckSurface{Is Hosted / Auth Required?}

    CheckCookie -->|No| CheckSurface
    CheckSurface -->|Yes| FailAuth
    CheckSurface -->|No - Local Dev| AllowAnon[Proceed as Anonymous]

    SetUser --> RouteGate[withAuthenticatedChatRequest]
    AllowAnon --> RouteGate

    RouteGate --> HasSessionId{Session-Scoped Operation?}
    HasSessionId -->|No| Handler[Execute Endpoint Handler]
    HasSessionId -->|Yes| IsDurable{Durable Object Session ID?}
    
    IsDurable -->|Yes| CheckDurableUser[Assert Session Owner == User ID]
    CheckDurableUser -->|Matches| Handler
    CheckDurableUser -->|Mismatch| R403[HTTP 403 Forbidden]

    IsDurable -->|No - Relational Mirror| ProbeDB[Call fleet_pi_check_session_owner]
    ProbeDB --> OwnershipStatus{Probe Result}
    OwnershipStatus -->|owned| SetGUC[set_config app.current_user_id]
    OwnershipStatus -->|foreign or orphan or deleted| R403
    OwnershipStatus -->|missing| CheckMissingPolicy{Fail Closed on Mirror Error?}
    CheckMissingPolicy -->|Yes| R403
    CheckMissingPolicy -->|No - Local Mode| Handler

    SetGUC --> RunRLS[Execute SQL under FORCE RLS]
    RunRLS --> Handler
```

### Auth backend resolution and same-origin proxy

Fleet Pi separates client-safe authentication metadata from server-only logic. In `apps/web/src/lib/auth/auth-mode.ts`, `resolveAuthBackend()` evaluates environment configuration:
- If `NEON_AUTH_BASE_URL` or `NEON_AUTH_URL` is set, the system activates `"neon-managed"`.
- Otherwise, it falls back to `"local-better-auth"`.

#### The same-origin reverse proxy

When using Neon Managed Auth, browser clients communicate with `/api/auth/*` on the app origin rather than contacting the upstream `neonauth.*` host. The handler in `apps/web/src/lib/auth/neon-managed-auth.ts`:
1. Forwards incoming credentials (`Cookie`, `Authorization`, `User-Agent`) to upstream Neon Auth.
2. Injects `x-neon-auth-middleware: true` and the application `Origin`.
3. Intercepts upstream `Set-Cookie` headers via `rewriteNeonAuthSetCookieForAppHost`: strips `Domain` and `Partitioned` attributes so cookies bind to the first-party origin, sets `SameSite=Lax`, and ensures `Path=/`.
4. Validates that `NEON_AUTH_COOKIE_SECRET` (or `BETTER_AUTH_SECRET`) is at least 32 characters long.

This proxy ensures session cookies remain first-party, preventing third-party cookie restrictions from breaking browser sessions while avoiding CORS complexity.

### Remote JWKS Bearer JWT verification

Non-browser clients and service-to-service callers authenticate using Bearer tokens. In `apps/web/src/lib/auth/jwt-verify.ts`:
1. `parseBearerToken(request)` extracts tokens from `Authorization: Bearer <token>`.
2. `verifyNeonAuthAccessToken(token)` caches a remote JWKS using `createRemoteJWKSet(new URL(NEON_AUTH_JWKS_URL))` from `jose`.
3. Validates signature, expiration, issuer (`NEON_AUTH_ISSUER`), and audience (`NEON_AUTH_AUDIENCE`). On hosted deployments with Neon Managed Auth, omitting `NEON_AUTH_ISSUER` fails closed.
4. Successfully verified tokens yield `{ sub: string, email?: string }`.

### Chat auth gates and request sanitization

All session-scoped chat and workspace endpoints pass through `withAuthenticatedChatRequest` in `apps/web/src/lib/auth/chat-api-auth.ts`.

`isChatAuthRequired()` returns true whenever:
- Running on a hosted Cloudflare deployment (`isHostedDeployment() === true`).
- Neon Managed Auth is configured (`NEON_AUTH_BASE_URL` or `NEON_AUTH_URL`).
- Explicitly requested via `FLEET_PI_CHAT_RUNTIME_REQUIRE_AUTH=1`.

There is no longer a runtime surface abstraction. `apps/web/src/lib/auth/chat-api-auth.ts` holds a single policy; the former `chat-auth-surface.ts`, `runWithChatAuthSurface`, and the `"neon-function"` surface value are gone. Every caller is evaluated against the same three conditions above.

When auth is required and no valid cookie or Bearer token is provided, the gate immediately responds with HTTP 401 Unauthorized.

When authenticated, the outer chat handler parses the payload with `ChatRequestSchema` from `@workspace/pi-protocol` and strips any client-provided `userId` or `userEmail`, replacing them exclusively with the cryptographically verified identity from the auth session. Client-supplied identities cannot spoof another tenant.

### Session and run ownership enforcement

To protect against cross-user snooping or unauthorized prompt injection into existing conversations, operations verify ownership before execution:

#### Durable Object sessions

Hosted sessions using Durable Object identifiers (`durable:<conversationId>`) route to the user's dedicated Durable Object (`USER_PI_DURABLE.getByName(userId)`) in `apps/web/src/lib/pi/durable/hosted-agent-turn.ts`.

#### Mirrored relational sessions

For mirrored PostgreSQL sessions, `enforceChatSessionOwnership` calls `verifySessionOwnership(sessionId, userId)`, querying `fleet_pi_check_session_owner`:
- `owned`: Session belongs to `userId`; access granted.
- `foreign` / `orphan` / `deleted`: Belongs to another user, lacks an owner, or is tombstoned; returns HTTP 403 Forbidden.
- `missing`: Denied on hosted deployments; allowed locally.

Run operations use `enforceRunOwnership(runId, userId)`, joining `pi_runs` and `pi_sessions` to verify `user_id`.

### Row-Level Security, the `fleet_pi_app` role, and ownership probes

Fleet Pi applies strict separation of privilege in PostgreSQL:

#### `FORCE ROW LEVEL SECURITY`

Standard PostgreSQL RLS does not apply to table owners. If an application connection accidentally uses an owner URL (such as a database migration connection), RLS policies are bypassed by default. Migration `20260723_pi_force_row_level_security` (`apps/web/src/lib/db/chat-postgres-force-rls.ts`) executes:

```sql
ALTER TABLE public.pi_sessions FORCE ROW LEVEL SECURITY;
ALTER TABLE public.pi_session_entries FORCE ROW LEVEL SECURITY;
ALTER TABLE public.pi_session_tombstones FORCE ROW LEVEL SECURITY;
ALTER TABLE public.pi_runs FORCE ROW LEVEL SECURITY;
ALTER TABLE public.pi_run_events FORCE ROW LEVEL SECURITY;
ALTER TABLE public.pi_tool_executions FORCE ROW LEVEL SECURITY;
ALTER TABLE public.pi_file_mutations FORCE ROW LEVEL SECURITY;
ALTER TABLE public.pi_user_providers FORCE ROW LEVEL SECURITY;
ALTER TABLE public.pi_user_settings FORCE ROW LEVEL SECURITY;
```

`FORCE ROW LEVEL SECURITY` mandates policy enforcement on all table access, even when connected as table owner.

#### The `fleet_pi_app` runtime role

Runtime operations must use `FLEET_PI_CHAT_DATABASE_URL` configured for the non-owner role `fleet_pi_app`.

On every database interaction, `assertChatRuntimeRole(pool)` in `apps/web/src/lib/db/pi-session-ownership-db.ts` queries:

```sql
SELECT rolname, rolbypassrls, rolsuper FROM pg_roles WHERE rolname = current_user
```

If the role has `rolbypassrls = true` or `rolsuper = true`, the application refuses to start and throws an error: `Chat runtime role bypasses row-level security. Set FLEET_PI_CHAT_DATABASE_URL to the non-owner fleet_pi_app role.`

Privileges for `fleet_pi_app` are reasserted on every migration run via `apps/web/src/lib/db/chat-postgres-app-role-grants.ts`, granting DML on `pi_*` tables, append-only `SELECT, INSERT` on tombstones, and `EXECUTE` on ownership functions. Neon Data API roles (`authenticated` and `anonymous`) have all permissions explicitly revoked.

#### Transactional user context

Tenant queries run inside explicit transactions wrapping queries with `withUserContext`:

```typescript
await client.query("BEGIN")
await client.query("SELECT set_config('app.current_user_id', $1, true)", [userId])
const result = await operation(client)
await client.query("COMMIT")
```

The third argument `true` scopes the configuration setting strictly to the current transaction, preventing connection pooling leaks across subsequent requests. RLS policies evaluate `user_id = current_setting('app.current_user_id', true)`.

#### `SECURITY DEFINER` ownership probes

The probe `fleet_pi_check_session_owner` in `apps/web/src/lib/db/chat-postgres-session-owner-fn.ts` runs with `SECURITY DEFINER` and `search_path = public`. This deliberate bypass allows the probe to distinguish between a session that does not exist (`missing`) and a session that exists but belongs to another user (`foreign`). Without this function, standard RLS would return zero rows for foreign sessions, masking unauthorized access attempts as missing files.

### BYOK AES-256-GCM encryption

User API keys (OpenAI, Anthropic, Gemini, Daytona) are encrypted in `pi_user_providers` via `apps/web/src/lib/auth/crypto.ts`:
- **Algorithm**: `aes-256-gcm` authenticated encryption with 128-bit authentication tags.
- **Key derivation**: `scryptSync(password, salt, 32)` using `BETTER_AUTH_SECRET` with an LRU cache (`derivedKeyCache`, max 256 keys).
- **Format**: `salt:iv:tag:ciphertext` with random 16-byte salt and IV.
- **Integrity**: `decipher.setAuthTag(tag)` verifies integrity; corrupted entries return `null`.

Platform environment variables containing org-level LLM keys (`GEMINI_API_KEY`, `OPENROUTER_API_KEY`) are scrubbed on Cloudflare Worker boot. The runtime relies solely on user BYOK keys or the platform Neon AI Gateway.

### CSRF defenses and named rate limits

Fleet Pi protects mutation endpoints against cross-site exploitation:

#### Double-submit cookie CSRF validation

`apps/web/src/lib/auth/csrf.ts` guards state-changing endpoints:
1. `issueCsrfToken(request)` generates a 32-byte base64url random string stored in an `HttpOnly; SameSite=Strict; Path=/` cookie named `fleet_pi_csrf`.
2. Mutation requests must provide an `x-fleet-csrf-token` header.
3. `validateCsrfRequest(request)`:
   - Validates that `Origin` or `Referer` matches the server host.
   - Compares the cookie value against the header value using `timingSafeEqual` to thwart timing side-channel attacks.
   - Requests authenticated via Bearer tokens are exempt from CSRF checks.

#### Edge rate limiting

Edge limits are defined in `apps/web/src/lib/deployment/edge-rate-limit.ts` and evaluated in `apps/web/src/server.ts` before reaching request handlers:
- **`FLEET_PI_SIGN_IN`**: 10 requests per 60 seconds (applied to `/api/auth/*` sign-in, sign-up, and callback routes).
- **`FLEET_PI_CHAT_START`**: 30 requests per 60 seconds (applied to POST `/api/chat`, `/api/chat/new`, `/api/chat/resume`).
- Implemented via Cloudflare Workers rate-limiting bindings or an in-memory fallback cache (up to 2,048 client IP buckets).

### Account erasure

Triggering account deletion via `DELETE /api/chat/account` (`apps/web/src/routes/api/chat/account.ts`):
1. Verifies caller identity via `withAuthenticatedChatRequest`.
2. Executes `eraseUserPiData(userId)` in `apps/web/src/lib/db/pi-session-deletion.ts`, deleting `pi_sessions` (cascading across entries, runs, events, tool executions, and file mutations), encrypted keys in `pi_user_providers`, and preferences in `pi_user_settings`.
3. Calls `eraseHostedDurableData(userId)` in `apps/web/src/lib/pi/durable/hosted-agent-turn.ts` to issue `DELETE /data` to the user's `UserPiDurable` Durable Object, aborting active turns and calling `ctx.storage.deleteAll()`.
4. Preserves identity rows in `neon_auth.user` so the account remains valid for subsequent sign-ins.

### Preview trust zones and deployment readiness

To support safe preview branches, `apps/web/src/lib/deployment/trust-zone.ts` defines `"local"`, `"cloudflare-production"`, and `"cloudflare-preview"`. Previews require `FLEET_PI_DEPLOYMENT_TRUST_ZONE=preview` and a distinct `FLEET_PI_PREVIEW_DATABASE_MARKER` to isolate branches and OAuth redirects.

Before promoting a build, `validateDeploymentReadiness` in `apps/web/src/lib/deployment/readiness.ts` verifies required environment variables, all 13 chat migrations, RLS enforcement on `pi_sessions`, non-superuser role status, absence of Data API privileges, and tombstone-aware ownership probes.

## Integration points

- **Chat runtime**: `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts` gates chat turns with `withAuthenticatedChatRequest`, sanitizing user metadata before prompt execution.
- **Workspace APIs**: `apps/web/src/lib/workspace/workspace-route-handler.ts` gates workspace tree, file, and query routes, resolving per-user Daytona credentials for storage isolation.
- **Provider catalog**: `apps/web/src/lib/pi/runtime/user-provider-secrets.ts` decrypts BYOK provider credentials on demand for outbound LLM API requests.
- **Settings UI**: `packages/hax-design/src/components/fleet-pi/pi/settings-dialog.tsx` provides credential management, automatically persisting encrypted keys via `PATCH /api/chat/settings`.

## Key source files

| File | Primary Role | Key Exports |
| --- | --- | --- |
| `apps/web/src/lib/auth/auth-mode.ts` | Backend detection | `resolveAuthBackend`, `isNeonManagedAuthConfigured`, `resolveClientNeonAuthUrl` |
| `apps/web/src/lib/auth/chat-api-auth.ts` | Route auth gates | `withAuthenticatedChatRequest`, `enforceChatSessionOwnership`, `enforceRunOwnership` |
| `apps/web/src/lib/auth/neon-managed-auth.ts` | Proxy and cookie rewrite | `handleNeonManagedAuthRequest`, `rewriteNeonAuthSetCookieForAppHost`, `getNeonManagedSessionFromRequest` |
| `apps/web/src/lib/auth/jwt-verify.ts` | JWKS validation | `verifyNeonAuthAccessToken`, `parseBearerToken` |
| `apps/web/src/lib/auth/csrf.ts` | Anti-CSRF protection | `issueCsrfToken`, `validateCsrfRequest` |
| `apps/web/src/lib/auth/crypto.ts` | Credential encryption | `encryptString`, `decryptString` |
| `apps/web/src/lib/db/pi-session-ownership-db.ts` | Database ownership checks | `verifySessionOwnership`, `verifyRunOwnership`, `withUserContext`, `assertChatRuntimeRole` |
| `apps/web/src/lib/db/session-ownership.ts` | Status evaluations | `resolveSessionOwnershipStatusFromRow`, `isSessionAccessAllowed` |
| `apps/web/src/lib/db/chat-postgres-session-owner-fn.ts` | SECURITY DEFINER SQL | `FLEET_PI_CHECK_SESSION_OWNER_SQL`, `assertChatRuntimeRole` |
| `apps/web/src/lib/db/chat-postgres-force-rls.ts` | RLS enforcement migration | `CHAT_POSTGRES_FORCE_RLS_SQL` |
| `apps/web/src/lib/db/chat-postgres-app-role-grants.ts` | Role grant reconciliation | `CHAT_POSTGRES_APP_ROLE_GRANTS_SQL` |
| `apps/web/src/lib/db/pi-session-deletion.ts` | User data cleanup | `eraseUserPiData` |
| `apps/web/src/lib/deployment/trust-zone.ts` | Environment policy | `resolveDeploymentTrustZone`, `shouldFailClosedOnMirrorError` |
| `apps/web/src/lib/deployment/edge-rate-limit.ts` | Request rate limiting | `enforceNamedEdgeRateLimit`, `EDGE_RATE_LIMIT_RULES` |
| `apps/web/src/lib/deployment/readiness.ts` | Promotion verification | `validateDeploymentReadiness` |
| `apps/web/src/routes/api/chat/account.ts` | Account erasure endpoint | Account deletion HTTP handler |

## Entry points for modification

- **Adding an authenticated route**: Wrap the route implementation in `withAuthenticatedChatRequest(request, async ({ authSession, userId }) => ...)` from `apps/web/src/lib/auth/chat-api-auth.ts`.
- **Modifying rate limits**: Update `EDGE_RATE_LIMIT_RULES` or route matching logic in `apps/web/src/lib/deployment/edge-rate-limit.ts`.
- **Extending Row-Level Security**: Add new tables to `CHAT_POSTGRES_FORCE_RLS_SQL` in `apps/web/src/lib/db/chat-postgres-force-rls.ts` and add appropriate DML grants to `CHAT_POSTGRES_APP_ROLE_GRANTS_SQL` in `apps/web/src/lib/db/chat-postgres-app-role-grants.ts`.
- **Updating BYOK provider encryption**: Key derivation parameters and caching limits can be tuned in `apps/web/src/lib/auth/crypto.ts`.
- **Adjusting deployment readiness checks**: Add validation probes to `validateDeploymentReadiness` in `apps/web/src/lib/deployment/readiness.ts`.

## Related links

- [Security](security)
- [Deployment](deployment)
- [Chat runtime](systems--chat-runtime)
- [Session persistence](systems--session-persistence)
- [Chat endpoints](api--chat-endpoints)
- [Architecture](overview--architecture)
- [Sandboxing](systems--sandboxing)
