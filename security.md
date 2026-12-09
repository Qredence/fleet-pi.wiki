# Security

Active contributors: Zachary Bensalem

Fleet Pi runs model-generated tool calls against a real filesystem with real credentials. The security model is therefore mostly about containment: which principal is calling, which tenant owns the row, which paths are writable, and which destinations are reachable.

## Purpose

Collect the trust boundaries, the controls that enforce them, and where each control lives. The reporting process for external researchers is `SECURITY.md` at the repository root.

## Trust boundaries

```mermaid
graph LR
    Anon["Anonymous browser"] -->|"HTTPS"| Worker["Worker routes"]
    User["Signed-in tenant"] -->|"cookie + Bearer JWT"| Worker
    Worker -->|"fleet_pi_app"| PG[("Neon Postgres")]
    Worker -->|"stub.fetch by userId"| DO["UserPiDurable DO"]
    Worker -->|"JWKS verify"| Auth["Neon Managed Auth"]
    DO -->|"BYOK key"| Daytona["Daytona sandbox"]
    Model["Model output"] -->|"policy gates"| FS[("Filesystem")]
    Model -->|"URL policy"| Net["Public internet"]
    Hook["Daytona webhook"] -->|"HMAC"| Worker
```

Five boundaries matter: anonymous browser to route (`isChatAuthRequired()` plus the wrappers), tenant to tenant (Durable Object and Daytona volume naming, row-level security), Worker to Neon (the non-owner `fleet_pi_app` role plus `FORCE ROW LEVEL SECURITY`), model and tool input to filesystem and network (path validation, mutation tiers, Plan-mode policy, URL security), and third party to Worker (the HMAC-verified Daytona webhook).

## Authentication

`resolveAuthBackend()` in `apps/web/src/lib/auth/auth-mode.ts` selects `neon-managed` when `NEON_AUTH_BASE_URL` or `NEON_AUTH_URL` is set, and `local-better-auth` with SQLite at `.fleet/auth.sqlite` otherwise. That module is deliberately client-safe; server gates live in `apps/web/src/lib/auth/chat-api-auth.ts`.

`verifyNeonAuthAccessToken()` in `apps/web/src/lib/auth/jwt-verify.ts` fails closed three ways: no `NEON_AUTH_JWKS_URL` (or the `NEON_AUTH_JWKS` fallback) returns `null` instead of attempting a local decode; Managed Auth without `NEON_AUTH_ISSUER` returns `null`, so an issuer-pinned JWKS rejects a token minted elsewhere; and any `jwtVerify` throw returns `null`. The JWK set is a cached `createRemoteJWKSet()` keyed by URL, `audience` is passed only with `NEON_AUTH_AUDIENCE`, and the result is `{ sub, email? }` where `sub` is the downstream tenant id. Cookie sessions are the second path: `getChatAuthSession()` tries the Bearer token first, then `auth.api.getSession(request)`, which dispatches to the Managed Auth proxy or legacy Better Auth.

`apps/web/src/lib/auth/csrf.ts` implements a double-submit token: a `fleet_pi_csrf` cookie (`HttpOnly; SameSite=Strict`, `Secure` on HTTPS), an `x-fleet-csrf-token` header, a same-origin check against `Origin` or `Referer` (no header at all fails), and `timingSafeEqual` on the two values. CSRF applies only to state-changing routes that do not accept a Bearer token: `POST /api/workspace/reindex` exempts a Bearer request, and `POST /api/sandbox/settings` requires CSRF unconditionally on local deployments.

`apps/web/src/lib/auth/auth-host-policy.ts` pins hostnames instead of trusting a header. `HOSTED_AUTH_HOSTS` is `["fleet-pi-web.workers.dev"]`, and a configured `BETTER_AUTH_URL` adds its host. `resolveTrustedOriginsForDeployment()` returns configured origins when present, then `betterAuthUrl` plus `localhost:3000` through `3002` off a hosted deploy, `[betterAuthUrl]` for a preview (throwing when `BETTER_AUTH_URL` is missing), and `betterAuthUrl` plus `https://fleet-pi-web.workers.dev` in production. The proxy in `apps/web/src/lib/auth/neon-managed-auth.ts` forwards a fixed header allowlist each way.

## Route gates

Every chat and workspace route is wrapped, and `apps/web/src/lib/auth/__tests__/chat-route-matrix.test.ts` reads each handler source and asserts the wrapper and ownership call are present, which is why a new route cannot quietly skip auth.

| Gate | Function | Returns |
| --- | --- | --- |
| Auth required but absent | `requireHostedChatAuth` | 401 `Unauthorized` |
| Session owned by another user | `enforceChatSessionOwnership` | 403 |
| Run owned by another user | `enforceRunOwnership` | 403 |
| Ownership unknown on hosted | `shouldFailClosedOnMirrorError` | 403 |
| Workspace path outside root | `WorkspaceFileError` | 403 |

`enforceChatSessionOwnership()` has one deliberate exemption: a `durable:` session id with no `sessionFile` passes because the Durable Object is addressed by the authenticated user id, so the object name is the tenant boundary.

## Tenancy isolation

| Layer | Mechanism | Where |
| --- | --- | --- |
| Hosted transcript | One `UserPiDurable` per user, named by user id | `apps/web/src/lib/pi/durable/durable-binding.ts` |
| Hosted workspace | Text-only store in that same object | `apps/web/src/lib/pi/durable/do-workspace-store.ts` |
| Sandbox | Volume `fleet-pi-ws-{userId}`, sandbox `fleet-pi-user-{userId}` | `apps/web/src/lib/daytona/user-sandbox.ts` |
| Postgres | `pi_*` with `FORCE ROW LEVEL SECURITY` on `app.current_user_id` | `apps/web/src/lib/db/chat-postgres-rls-strict.ts`, `chat-postgres-force-rls.ts` |
| Runtime role | Non-owner `fleet_pi_app`, overridable with `FLEET_PI_APP_ROLE` | `apps/web/src/lib/db/app-role.ts` |
| Provenance | Filtered to session ids the caller owns | `apps/web/src/routes/api/chat/provenance.ts` |

`userPiDurableName()` rejects an empty user id and an id over 1024 bytes, so a malformed identity cannot address a shared object.

Row-level security turns on three details. `set_config('app.current_user_id', $1, true)` is transaction-scoped inside `withUserContext()`, so a pooled connection cannot leak the previous tenant's identity. `FORCE ROW LEVEL SECURITY` stops an owner connection string from bypassing isolation silently. SECURITY DEFINER probes (`fleet_pi_check_session_owner`, `fleet_pi_lookup_session_id_by_file`) bypass RLS on purpose so foreign-owned rows cannot hide, and their `EXECUTE` is revoked from Data API roles and granted only to the app role. Data API stays off: migrations `chat-postgres-data-api-revoke`, `chat-postgres-ownership-execute-revoke`, and `chat-postgres-data-api-revoke-again` exist because the grant can reappear.

Identity tables are the exception. `neon_auth.*` must stay private and must not use RLS. `pnpm auth:migrate` disables RLS on legacy Better Auth tables, grants `fleet_pi_app` DML, and drops legacy `public` auth tables once `neon_auth` exists.

## Prompt and tool containment

Model output is untrusted input. Three layers gate it.

Workspace API reads go through `apps/web/src/lib/workspace/server.ts`: the path must be relative and inside `agent-workspace/`, carry no `.` or `..` segments, and pass an open-then-`realpath` comparison of `ino` and `dev` so a symlink swap mid-read is caught. Extension writes go through `.pi/extensions/lib/safe-path.ts`, where `assertSafePath()` rejects symlinks at every segment and `writeNoFollowFile()` opens with `O_NOFOLLOW` and re-checks the handle's `dev` and `ino`.

| Tier | Paths | Requirement |
| --- | --- | --- |
| Free | `scratch/**`, `artifacts/traces/**`, `artifacts/reports/**`, `memory/daily/**` | None |
| Rationale | `memory/summaries/**`, `plans/**`, `memory/project/**`, `memory/research/**`, `skills/**`, `pi/skills/**`, `pi/prompts/**`, unclassified paths | Rationale |
| Protected | `system/**`, `evals/**` | `override` |

`rawWorkspaceMutationBlock()` in `apps/web/src/lib/pi/mutation-tier.ts` blocks raw `write` and `edit` on non-free paths and redirects the agent to `workspace_write`. `decideHeadlessProjectTrust()` returns `"no"` for a protected path and `"yes"` only inside `/home/daytona/agent-workspace`.

`evaluatePlanCommand()` in `apps/web/src/lib/pi/command-policy.ts` denies shell substitution and interpreter re-entry (`$(`, backticks, `<(`, `>(`, `bash -c`, `sh -c`, `zsh -c`, `fish -c`, `node -e`, `node -c`, `python -e`, `perl -e`, `ruby -e`), redirection (`>`, `>>`), and chaining (`;`, `&&`, `||`). It also holds `MUTATING_COMMANDS` (`rm`, `mv`, `cp`, `mkdir`, `touch`, `chmod`, `chown`, `ln`, `tee`, `truncate`, `dd`, `shred`, `install`, `sudo`, `su`, kill variants, editors, package installs) and `NETWORK_COMMANDS` (`curl`, `wget`, `nc`, `ncat`, `telnet`, `ssh`, `scp`, `sftp`, `rsync`). Mutating names buried as arguments are still extracted by `listMutatingCommandTargets()`, and `bashEvasionTargetsProtectedWorkspace()` rejects any invocation reaching `system/` or `evals/`. Plan mode also never receives mutating Pi tools: `PLAN_MODE_TOOLS` in `apps/web/src/lib/pi/mode-context-prompts.ts` excludes `write`, `edit`, `workspace_write`, `resource_install`, `subagent`, and `fetch_content`.

`apps/web/src/lib/pi/runtime/openai-chat-completions-url.ts` validates provider base URLs before storage and again before fetch. It requires HTTPS (loopback HTTP only off a deployed runtime), blocks `metadata.google.internal`, `metadata`, `*.internal`, `0.0.0.0`, `::`, and private, loopback, link-local, and CGNAT ranges, and unwraps IPv4-mapped IPv6 literals so `[::ffff:169.254.169.254]` cannot slip through. `isAllowedNeonAiGatewayHostname()` restricts the gateway to `*.neon.tech`.

`.pi/extensions/lib/url-security.ts` guards `fetch_content`: `validatePublicHttpsUrl()` requires `https:`, blocks localhost, loopback, RFC1918, link-local, and IPv6 unique-local forms, then resolves DNS and rejects any private answer. `fetchPublicHttpsUrl()` pins the connection to the exact validated address through an `undici` `Agent` with a custom `lookup` and sets `redirect: "error"`, closing the rebinding window. `isPrivateNetworkAddress()` also covers `100.64.0.0/10`, `198.18.0.0/15`, and `fe80::/10`. `apps/web/src/lib/pi/__tests__/url-security.test.ts` asserts loopback, RFC1918, and `169.254.169.254` rejection plus IPv4-mapped coverage.

## Secret handling

| Secret class | Protection |
| --- | --- |
| Org LLM keys (`GEMINI_API_KEY`, `HF_TOKEN`, and Pi's provider env map) | Deleted from `process.env` on every session creation when hosted |
| Neon AI Gateway credentials | Captured into memory, then scrubbed |
| User BYOK provider keys | AES-256-GCM in `pi_user_providers`, scrypt key from `BETTER_AUTH_SECRET` |
| Daytona keys | Per-user BYOK; org `DAYTONA_API_KEY` never backs a user sandbox on Workers |
| Log fields | Pino redaction at depth 0, 1, and 2 on eight credential key names |
| Prompt text | `sanitizePii()` before logging and again inside `handleChatTurn` |
| Daytona webhook | HMAC-SHA256 with `timingSafeEqual`; 503 rather than trust when unset on hosted |

The scrub list is `PROVIDER_ENV_SCRUB_VAR_NAMES` in `packages/pi-protocol/src/provider-catalog.ts`, enforced by `createSessionServices()` in `apps/web/src/lib/pi/runtime/session-factory.ts`. A test in `packages/pi-protocol/src/__tests__/provider-catalog.test.ts` fails when a provider in Pi's env map is missing from the list.

BYOK encryption in `apps/web/src/lib/auth/crypto.ts` is AES-256-GCM with a 16-byte IV, 16-byte salt, and 32-byte key derived by `scryptSync(password, salt, 32)` and cached in an LRU capped at 256 entries. The stored format is `salt:iv:tag:encrypted` as hex, and `decryptString()` returns `null` on any failure rather than throwing. So `BETTER_AUTH_SECRET` stays a runtime secret even when Managed Auth handles identity: losing or rotating it makes every stored provider key undecryptable.

## PII sanitizer

`apps/web/src/lib/pii/sanitizer.ts` replaces emails with `[EMAIL_REDACTED]` and phone numbers with `[PHONE_REDACTED]`. Carve-outs: `://`-prefixed URL userinfo, `git@host:path` remotes, and phone candidates under seven digits are left alone. `postChatHandler` sanitizes the prompt before `handleChatTurn`, which sanitizes again, so a direct call to the generator cannot bypass it. The sanitizer does not touch API keys, tokens, or file contents, which is why the pino list exists separately.

## Preview isolation

Preview Workers are the highest-risk surface because they share a Neon account with production. `apps/web/src/lib/deployment/preview-worker-isolation.ts` fails when the preview database URL is missing, equals production, or has the same host, database, and role after parsing; when the preview auth base URL is missing or normalizes to production; and when the auth host does not embed the preview Postgres endpoint id (`ep-….neonauth.…`). `PREVIEW_WORKER_SECRET_ALLOWLIST` has exactly 14 names, and `assertPreviewSecretAllowlist()` fails on an extra or a missing one. Cookie and Better Auth secrets must each be at least 32 characters, `resolvePreviewNeonAuthUrls()` refuses a partial override, and `.github/workflows/cloudflare.yml` runs resolve, validate, upload, then audit in that order.

## Local scan artifacts

`apps/codex-security/` is working-tree only and not tracked; `.gitignore` line 78 ignores `codex-security/`. It holds a Codex Security 0.1.11 scan of revision `938049f` with 8 findings (6 high, 2 medium) around workspace auth, the health response, agent URL fetch, a Plan-mode newline bypass, and symlink escapes. Treat it as leads, not an audit of the current commit. Several controls above exist because of findings in that class.

## Integration points

- The deployment contract these controls depend on is in [Deployment](deployment) and `docs/runbooks/deployment-release-gate.md`.
- The tenancy model is expanded in [Auth and tenancy](systems--auth-and-tenancy), sandbox isolation in [Sandboxing](systems--sandboxing), and log-based detection in [Monitoring](how-to-monitor).

## Entry points for modification

| Change | Start here |
| --- | --- |
| Widen or narrow auth | `apps/web/src/lib/auth/chat-api-auth.ts` plus the route matrix test |
| A new path policy | `apps/web/src/lib/pi/mutation-tier.ts` and `templates/agent-workspace/system/workspace-policy.md` |
| A new Plan-mode denial | `apps/web/src/lib/pi/command-policy.ts` |
| A new allowed destination | `apps/web/src/lib/pi/runtime/openai-chat-completions-url.ts` and `.pi/extensions/lib/url-security.ts` together |
| A new credential field | The pino list in `apps/web/src/lib/logger.ts` |
| A new provider | `PROVIDER_ENV_SCRUB_VAR_NAMES` in `packages/pi-protocol/src/provider-catalog.ts` |
| The preview secret set | `apps/web/src/lib/deployment/preview-worker-isolation.ts` |

## Key source files

| File | Role |
| --- | --- |
| `SECURITY.md` | Reporting policy and the accepted `braces` advisory |
| `apps/web/src/lib/auth/chat-api-auth.ts` | Auth gate and ownership enforcement |
| `apps/web/src/lib/auth/jwt-verify.ts`, `csrf.ts`, `crypto.ts` | JWKS verification, CSRF, BYOK encryption |
| `apps/web/src/lib/auth/auth-host-policy.ts` | Host and origin allowlists |
| `apps/web/src/lib/deployment/preview-worker-isolation.ts` | Preview allowlist and isolation checks |
| `apps/web/src/lib/workspace/server.ts` | Workspace path checks and the 256 KB limit |
| `.pi/extensions/lib/safe-path.ts` | Symlink-safe file write and remove |
| `apps/web/src/lib/pi/mutation-tier.ts`, `command-policy.ts` | Mutation tiers and Plan-mode bash policy |
| `apps/web/src/lib/pi/runtime/openai-chat-completions-url.ts` | Provider base URL validation |
| `.pi/extensions/lib/url-security.ts` | Public HTTPS fetch with pinned address |
| `apps/web/src/lib/pii/sanitizer.ts` | Email and phone redaction |

Related pages: [Deployment](deployment) · [Auth and tenancy](systems--auth-and-tenancy) · [Sandboxing](systems--sandboxing) · [Workspace system](systems--workspace-system) · [Monitoring](how-to-monitor) · [API](api)
