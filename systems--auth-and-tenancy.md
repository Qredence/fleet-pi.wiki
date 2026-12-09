# Auth and tenancy

Active contributors: Zachary Bensalem

Fleet Pi supports two identity backends behind one `auth` object, gates every session-scoped API on a verified user, and derives all tenancy from a single string: the user id. This page traces that path from backend selection to the Durable Object name.

## Purpose

Chat transcripts, provider keys, and workspaces are per-user data. The auth layer has to answer three questions identically on every surface:

1. Who is calling? A first-party cookie session, a Bearer JWT, or nobody.
2. Is auth required on this deployment? Cloudflare, configured Neon Auth, or an explicit flag say yes.
3. Does this user own the session, run, or provider row they are asking about?

A local-only exception keeps anonymous development possible: when no hosted deployment and no Neon Auth URL is configured, chat and workspace APIs run without a user.

## Directory layout

```text
apps/web/src/lib/auth/
├── auth-mode.ts                    backend selection, client URL, anonymous rule
├── server.ts                       facade: getSession + handler per backend
├── neon-managed-auth.ts            same-origin proxy + session read
├── legacy-better-auth-server.ts    local Better Auth (SQLite or Postgres)
├── legacy-better-auth-tanstack.ts  Better Auth with TanStack Start cookies
├── legacy-better-auth-tanstack-plugins.ts
├── jwt-verify.ts                   Bearer parse + JWKS verification
├── chat-api-auth.ts                request gates, ownership enforcement
├── csrf.ts                         double-submit token for local mutations
├── auth-host-policy.ts             allowed hosts and trusted origins
├── crypto.ts                       AES-256-GCM for BYOK rows
├── client.ts                       browser client, bearer minting and cache
└── use-auth.ts                     React hooks and sign-out
```

Related route surface: `apps/web/src/routes/api/auth/$.ts`, `apps/web/src/routes/api/auth/session.ts`.

## Key abstractions

| Abstraction | Location | Behavior |
| --- | --- | --- |
| `AuthBackend` | `apps/web/src/lib/auth/auth-mode.ts` | `"neon-managed"` when `NEON_AUTH_BASE_URL` or `NEON_AUTH_URL` is set, else `"local-better-auth"` |
| `resolveAuthBackend` | same | The single switch; `auth/server.ts` reads it once at module load |
| `isLocalAnonymousAuthAllowed` | same | False on Cloudflare; otherwise true only when Neon Auth is not configured |
| `resolveClientNeonAuthUrl` | same | Prefers `${appOrigin}/api/auth` so cookies stay first-party; falls back to `VITE_NEON_AUTH_URL` during SSR |
| `auth.api.getSession` | `apps/web/src/lib/auth/server.ts` | Delegates to the Neon session read or Better Auth |
| `getChatAuthSession` | `apps/web/src/lib/auth/chat-api-auth.ts` | Bearer JWT first, then cookie session |
| `isChatAuthRequired` | same | Cloudflare, Neon Auth configured, or `FLEET_PI_CHAT_RUNTIME_REQUIRE_AUTH=1` |
| `withAuthenticatedChatRequest` | same | 401 before the handler when auth is required and no user |
| `enforceChatSessionOwnership` | same | 403 for a foreign session; durable ids pass |
| `verifyNeonAuthAccessToken` | `apps/web/src/lib/auth/jwt-verify.ts` | JWKS verify with issuer pinning; fails closed on a missing issuer |
| `validateCsrfRequest` | `apps/web/src/lib/auth/csrf.ts` | Origin match plus timing-safe token comparison |
| `encryptString` / `decryptString` | `apps/web/src/lib/auth/crypto.ts` | AES-256-GCM, `scrypt` key from `BETTER_AUTH_SECRET`, format `salt:iv:tag:ciphertext` |
| `resolveDeploymentTrustZone` | `apps/web/src/lib/deployment/trust-zone.ts` | `local`, `cloudflare-preview`, `cloudflare-production` |

## How it works

### Backend selection

```mermaid
graph TD
    Start["Incoming request"] --> Mode{"resolveAuthBackend"}
    Mode -->|"NEON_AUTH_BASE_URL or NEON_AUTH_URL"| Neon["neon-managed-auth"]
    Mode -->|unset| Better["legacy Better Auth"]
    Neon --> Proxy["/api/auth proxy to Neon"]
    Neon --> Session["getNeonManagedSessionFromRequest"]
    Better --> Sqlite[("SQLite .fleet/auth.sqlite")]
    Better --> Pg[("FLEET_PI_AUTH_DATABASE_URL")]
    Proxy --> Cookies["Rewritten Set-Cookie on app host"]
    Session --> Gate
    Sqlite --> Gate
    Pg --> Gate
    Gate["isChatAuthRequired"] -->|yes, no user| Reject["401 Unauthorized"]
    Gate -->|"no, or user present"| Handler["withAuthenticatedChatRequest handler"]
```

`apps/web/src/lib/auth/server.ts` resolves the backend once, calls `assertDeploymentReadyOnBoot()`, and exposes `auth.api.getSession`, `auth.handler`, and `auth.backend`. Every caller imports that facade instead of a concrete backend.

### Modes

| Mode | Trigger | Session source | Chat/workspace auth | Anonymous allowed |
| --- | --- | --- | --- | --- |
| Neon Managed Auth | `NEON_AUTH_BASE_URL` or `NEON_AUTH_URL` | First-party cookies via `/api/auth` proxy, or Bearer JWT | Required | No |
| Local Better Auth (SQLite) | No Neon URL, no `FLEET_PI_AUTH_DATABASE_URL` | `.fleet/auth.sqlite` | Optional | Yes |
| Local Better Auth (Postgres) | `FLEET_PI_AUTH_DATABASE_URL` set | Postgres pool, per-request on Workers | Optional unless flagged | Yes |
| Forced gate | `FLEET_PI_CHAT_RUNTIME_REQUIRE_AUTH=1` | Either backend | Required | No |
| Cloudflare hosted | `FLEET_PI_DEPLOYMENT=cloudflare` | Managed Auth in practice | Required | No |

### Neon Managed Auth proxy

`handleNeonManagedAuthRequest` is a framework-agnostic reverse proxy, not a Next.js adapter. It accepts `GET`, `POST`, `PUT`, `DELETE`, `PATCH`; `extractAuthProxyPath` rejects `.` and `..` segments; `prepareUpstreamHeaders` forwards only allowlisted request headers, sets `Origin` from the request, forwards only `neon-auth.*` cookies, and adds the middleware header. On the way back, `rewriteNeonAuthSetCookieForAppHost` strips `Domain` and `Partitioned`, forces `SameSite=Lax`, and adds `Path=/` when the upstream omits it, so cookies bind to the app host. A missing or short (<32 chars) cookie secret throws at first use rather than degrading.

`getNeonManagedSessionFromRequest` calls `{baseUrl}/get-session` with the same header preparation and treats a 200 with a `null` body, a missing `user.id`, or a network failure as signed out.

### JWT verification

`parseBearerToken` reads only `Authorization: Bearer …`. `verifyNeonAuthAccessToken` requires `NEON_AUTH_JWKS_URL` (or `NEON_AUTH_JWKS`), caches one remote JWK set keyed by URL, and pins `issuer` from `NEON_AUTH_ISSUER` with optional `audience` from `NEON_AUTH_AUDIENCE`. If Neon Auth is configured and no issuer is set, it returns `null` rather than accepting a JWKS-only token. Verification failures return `null`; nothing throws into the request path.

The client side mints tokens with `authClient.token()`, not `getJWTToken()`, because `createAuthClient()` returns the adapter API and `getJWTToken` proxies to a 404. `getChatAuthBearerToken` caches until 60 seconds before `exp` (four-minute fallback), coalesces concurrent mints, and retries once. `clearChatAuthBearerTokenCache` runs on sign-out and after a 401.

### Request gates

`withAuthenticatedChatRequest(request, handler)` is the standard wrapper for `/api/chat/*`, `/api/sandbox/*`, `/api/workspace/*`, and the account route. It calls `requireHostedChatAuth`, which returns 401 when `isChatAuthRequired()` is true and there is no user, then hands `{ authSession, userId }` to the handler.

Ownership is enforced separately:

- `enforceChatSessionOwnership` returns 401 when auth is required and no user id exists, allows `durable:` ids without a session file, looks up the session id from a session file when needed, and returns 403 when `verifySessionOwnership` fails.
- `enforceRunOwnership` mirrors that shape for runs.
- `apps/web/src/lib/db/pi-session-ownership-db.ts` performs the checks; the ownership probes are `SECURITY DEFINER` functions so foreign rows cannot hide behind RLS.

The SQLite-then-Postgres ordering in `legacy-better-auth-server.ts` matters on Workers: a pool cannot be shared across requests, so `openAuthPool` returns a `Proxy` that resolves a request-scoped pool per call, and `FLEET_PI_AUTH_DATABASE_URL` is required on Cloudflare.

### CSRF and host policy

`issueCsrfToken` reuses the existing `fleet_pi_csrf` cookie or mints 32 random bytes, sets `HttpOnly; SameSite=Strict` (plus `Secure` on HTTPS), and returns the token for the response body. `validateCsrfRequest` requires a same-origin `Origin` or `Referer` and a byte-identical `x-fleet-csrf-token` header, compared with `timingSafeEqual`. Only local mutation routes call it, for example `POST /api/sandbox/settings`; on Cloudflare that route rejects the write outright.

`auth-host-policy.ts` pins `fleet-pi-web.workers.dev` for production and `localhost:3000-3002` for local. `resolveTrustedOriginsForDeployment` prefers `BETTER_AUTH_TRUSTED_ORIGINS`, then throws for a preview deploy without `BETTER_AUTH_URL`, and otherwise unions the configured URL with the environment's default host.

### BYOK encryption and tenancy

Provider secrets are encrypted with `encryptString(value, BETTER_AUTH_SECRET)` before they reach `pi_user_providers` and decrypted on read by `apps/web/src/lib/db/user-providers.ts`. `BETTER_AUTH_SECRET` is therefore required on Cloudflare even under Managed Auth. Decryption failure returns `null`, which surfaces as "provider not configured" rather than an exception.

Tenancy is one string with three derived names:

| Resource | Derivation | Source |
| --- | --- | --- |
| Durable Object | `userPiDurableName(userId)` = the raw user id (max 1024 bytes) | `apps/web/src/lib/pi/durable/durable-binding.ts` |
| Daytona sandbox | `fleet-pi-user-{userId}` | `apps/web/src/lib/daytona/user-sandbox.ts` |
| Daytona volume | `fleet-pi-ws-{userId}` | same |
| Provider rows | `pi_user_providers.user_id` | `apps/web/src/lib/db/user-providers.ts` |
| Settings rows | `pi_user_settings.user_id` | `apps/web/src/lib/db/user-settings.ts` |

Because the DO name is the user id itself, one user cannot address another user's object without knowing that id, and the Worker never constructs a name from client input.

### Trust zones and the anonymous exception

`resolveDeploymentTrustZone()` returns `cloudflare-preview` when `FLEET_PI_DEPLOYMENT_TRUST_ZONE=preview` on Cloudflare, `cloudflare-production` otherwise on Cloudflare, and `local` everywhere else. `shouldFailClosedOnMirrorError` returns true for the explicit auth flag, for a configured Neon URL, and for `FLEET_PI_DEPLOYMENT=cloudflare`; `requiresAuthenticatedMirrorOwner` reuses it. That keeps mirror ownership fail-closed in exactly the environments where cookies or JWTs are the only proof of identity, without importing `chat-api-auth` into the trust-zone module and creating a cycle.

The anonymous-local exception is narrow by construction: `isLocalAnonymousAuthAllowed` returns false on Cloudflare and false whenever Neon Auth is configured, so the only anonymous window is a local process with no hosted deployment marker and no Managed Auth URL. See [Security](security) for the RLS and grant rules that back this.

## Integration points

- `/api/chat` and every chat subroute call `withAuthenticatedChatRequest`; `apps/web/src/routes/api/chat.ts` delegates to `postChatHandler`.
- Workspace routes call `withWorkspaceQueryHandler`, which authenticates first and then resolves the workspace filesystem.
- `apps/web/src/routes/api/chat/account.ts` deletes the Durable Object and Neon rows for the signed-in user.
- `apps/web/src/lib/pi/durable/hosted-harness.ts` and `apps/web/src/lib/daytona/resolve-user-sandbox-context.ts` both receive a `userId` that originated here; neither derives one from request content.

## Entry points for modification

- Adding a backend: extend `AuthBackend` and `resolveAuthBackend` in `auth-mode.ts`, then add the branch in `auth/server.ts`. Do not bypass the facade.
- Changing what requires auth: `isChatAuthRequired` and `shouldFailClosedOnMirrorError` must stay aligned; the second avoids importing the first to prevent cycles.
- Adding an ownership check: add a verifier in `apps/web/src/lib/db/pi-session-ownership-db.ts` and an `enforce*Ownership` wrapper in `chat-api-auth.ts`.
- Rotating the BYOK secret: every stored value must be re-encrypted, because `decryptString` returns `null` on mismatch and provider rows silently read as unconfigured.
- Adjusting hosts: `auth-host-policy.ts` holds production and local host lists; preview origins must come from `BETTER_AUTH_URL` or `BETTER_AUTH_TRUSTED_ORIGINS`.

## Key source files

| File | Role |
| --- | --- |
| `apps/web/src/lib/auth/auth-mode.ts` | Backend switch, client URL, anonymous rule |
| `apps/web/src/lib/auth/server.ts` | Backend-agnostic `auth` facade |
| `apps/web/src/lib/auth/neon-managed-auth.ts` | Proxy, cookie rewriting, session read |
| `apps/web/src/lib/auth/legacy-better-auth-server.ts` | Local Better Auth, SQLite and Postgres |
| `apps/web/src/lib/auth/jwt-verify.ts` | Bearer parsing and JWKS verification |
| `apps/web/src/lib/auth/chat-api-auth.ts` | Auth gates and ownership enforcement |
| `apps/web/src/lib/auth/csrf.ts` | Double-submit CSRF token |
| `apps/web/src/lib/auth/auth-host-policy.ts` | Allowed hosts and trusted origins |
| `apps/web/src/lib/auth/crypto.ts` | AES-256-GCM encryption for provider secrets |
| `apps/web/src/lib/auth/client.ts` | Browser auth client and bearer cache |
| `apps/web/src/lib/auth/use-auth.ts` | Session hooks and sign-out |
| `apps/web/src/lib/deployment/trust-zone.ts` | Trust zone and fail-closed mirror rules |
| `apps/web/src/routes/api/auth/$.ts` | `/api/auth` proxy route |
| `apps/web/src/routes/api/auth/session.ts` | Session read route |

Related: [Security](security) · [Deployment](deployment) · [Durable agent runtime](systems--durable-agent-runtime) · [Sandboxing](systems--sandboxing) · [Session persistence](systems--session-persistence) · [Chat API](apps--web--chat-api) · [Workspace and platform endpoints](api--workspace-and-platform-endpoints)
