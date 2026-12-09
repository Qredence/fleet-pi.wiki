# Workspace and platform endpoints

Active contributors: Zachary Bensalem

These routes cover everything outside a chat turn: reading the agent workspace, searching its projection, asking about sandbox state, proxying auth, and receiving Daytona lifecycle events. They share the auth and error machinery described in [API](api).

## Purpose

Document the non-chat HTTP surface so you can call it, secure it, and change it without breaking the panel. Two behaviors dominate: workspace routes constrain every path to `agent-workspace/`, and sandbox and auth routes use different gates than chat.

## Shared workspace plumbing

Read and projection routes go through `withWorkspaceQueryHandler()` in `apps/web/src/lib/workspace/workspace-route-handler.ts`. It authenticates with `withAuthenticatedChatRequest()`, resolves a runtime context with `resolveWorkspaceContext()`, and funnels any thrown error through `createWorkspaceRouteErrorResponse()`.

`resolveWorkspaceContext()` in `apps/web/src/lib/workspace/workspace-context.ts` picks the filesystem behind `agent-workspace/`:

| Condition | Filesystem |
| --- | --- |
| No authenticated user | Local checkout at `projectRoot/agent-workspace` |
| `requireDaytona: false` and no Daytona key | Local checkout, so chat-only surfaces still work |
| Hosted, no Daytona key | Durable Object store via `durableWorkspaceFSForUser()`, or 403 `daytona_credential_required` |
| Daytona key resolves | Sandbox volume through `resolveUserSandboxContext()` |

`createWorkspaceRouteErrorResponse()` maps three families: `WorkspaceQueryApiError` keeps its status and sanitized body; `RequestContextError` maps through `getResponseStatus()` and passes its message through `getSafeWorkspaceErrorMessage()`; anything else becomes 500 `Workspace query failed.` after a server-side `console.error`.

Status meanings in this group: 401 no user when auth is required; 403 path escape, permission denied, bad CSRF, or missing sandbox credential; 404 missing file or projection item; 429 reindex rate limit with `Retry-After: 60`; 503 workspace unavailable, projection degraded, or sandbox not enabled.

## GET /api/workspace/tree

Returns `{ root: "agent-workspace", nodes: WorkspaceTreeNode[], diagnostics: string[] }` where a node is `{ name, path, type: "directory" | "file", children? }`.

`loadAgentWorkspaceTree()` awaits `ensureAgentWorkspace()`, a bootstrap cached for 30 seconds per filesystem object that seeds missing files without overwriting existing ones. If bootstrap reports the workspace unavailable, the route throws 503 `Workspace is unavailable.`

`resolveWorkspaceListingRoot()` handles a polluted volume root: when `agent-workspace/agent-workspace/manifest.json` exists and either the root manifest is missing or foreign top-level entries are present, it re-roots the listing and adds a diagnostic saying so. Otherwise foreign top-level names are dropped from the tree and listed in a diagnostic.

## GET /api/workspace/file

| Aspect | Detail |
| --- | --- |
| Query | `path`, required, relative and inside `agent-workspace/` |
| Response | `{ path, name, content, mediaType, size?, status? }` |
| `mediaType` | `text/markdown` for `.md`, else `text/plain`, or `application/octet-stream` for binary |
| `status` | `ok`, `too-large`, or `unsupported` |
| Errors | 400 missing, absolute, or directory path; 403 outside workspace, unsafe segment, permission denied, symlink escape; 404; 500 |

Validation in `apps/web/src/lib/workspace/server.ts` checks four things: non-empty, not absolute, equal to `agent-workspace` or prefixed `agent-workspace/`, and free of `.` or `..` segments. The resolved path is then checked with `relative()`.

`resolveWorkspacePreviewFile()` opens the file first and only then calls `realpath()`, comparing `ino` and `dev` against the open handle. A separate `access()` call would leave a check-then-open race; this closes it and rejects a symlink that points outside with 403 `Workspace file path validation failed.`

### Preview limit

`WORKSPACE_PREVIEW_MAX_BYTES` is `256 * 1024`. A larger file returns `status: "too-large"`, empty `content`, and `mediaType: "text/plain"`. Binary detection samples the first 8192 bytes for a NUL byte and returns `status: "unsupported"` with `application/octet-stream`. Both keep `path`, `name`, and `size` so the panel can explain the missing preview.

```mermaid
sequenceDiagram
    participant Panel
    participant Route as "GET /api/workspace/file"
    participant Auth as withAuthenticatedChatRequest
    participant Ctx as resolveWorkspaceContext
    participant FS as workspace FS
    Panel->>Route: path=agent-workspace/memory/project/architecture.md
    Route->>Auth: authenticate
    Auth-->>Route: authSession or 401
    Route->>Ctx: resolve filesystem
    Ctx-->>Route: local, Daytona, or DO store
    alt workspace unavailable
        Route-->>Panel: 503
    else available
        Route->>FS: open, realpath, stat
        FS-->>Route: handle, size, inode
        alt symlink escapes or inode mismatch
            Route-->>Panel: 403 validation failed
        else size over 256 KB
            Route-->>Panel: 200 status too-large
        else readable text
            Route-->>Panel: 200 status ok
        end
    end
```

## Projection routes

The projection is a SQLite index over canonical workspace files. It is derived; the files stay authoritative. `WORKSPACE_PROJECTION_PROPAGATION` in `apps/web/src/lib/workspace/workspace-query.ts` declares mode `explicit`, trigger `POST /api/workspace/reindex`, and source of truth `canonical-files`, and every response repeats that block.

| Route | Query | Response | Errors |
| --- | --- | --- | --- |
| `GET /api/workspace/items` | none | `{ ok, total, items }` | 401, 503 |
| `GET /api/workspace/item` | `id` | `{ ok, item }` with `version` and `semanticRecords` | 400 `Missing workspace item id.`, 404 `Workspace item was not found.` |
| `GET /api/workspace/search` | `q` | `{ ok, query, total, hits }` | 400 `Missing workspace search query.` |

`WorkspaceItemSummary` is `{ id, canonicalPath, category, sourceOfTruth, parserKind, title, summary, currentVersionNumber, currentParserVersion, lastIndexedAt, lastModifiedMs }`. The item list has no pagination. Search deduplicates per item, caps at `WORKSPACE_QUERY_LIMIT = 25`, and adds `itemId`, `recordType`, `recordTitle`, and a match-centered `snippet`.

`openAvailableWorkspaceProjection()` gates all three: unavailable workspace is 503 `Workspace is unavailable.`, a degraded projection is 503 `Workspace projection is degraded.` with a `projection` block naming `agent-workspace/indexes`, and a failed open is 503 `Workspace projection is unavailable.`

### GET and POST /api/workspace/reindex

`GET` issues `{ csrfToken }` plus a `Set-Cookie` for `fleet_pi_csrf`, `HttpOnly; SameSite=Strict`, and `Secure` on HTTPS. `POST` runs the reindex after four gates: `withAuthenticatedChatRequest`; CSRF, satisfied by a Bearer token or by `validateCsrfRequest()` (403 `Invalid CSRF protection`); a per-user in-process limiter of 5 requests per 60 seconds (429 with `Retry-After: 60`); and `createWorkspaceReindexResponse()`, which returns 503 when the workspace or projection is unavailable.

The 200 body reports `outcome` (`complete` or `degraded`), `completion` (`complete`, `partial`, `failed`), and counts for `scanned`, `inserted`, `updated`, `unchanged`, `deleted`, `reactivated`.

CSRF details are in `apps/web/src/lib/auth/csrf.ts`: a `fleet_pi_csrf` cookie, an `x-fleet-csrf-token` header, a same-origin check against `Origin` or `Referer`, and `timingSafeEqual` on the two values.

## GET /api/workspace/health

Returns `{ status, workspaceAvailable, bootstrapComplete, projectionStatus, template }`; on a thrown error it logs and returns 503 with everything false or degraded.

The handler narrows the internal `WorkspaceHealthResponse`, which also carries section lists, missing directories, and diagnostics. A local security scan recorded the richer response as operational-state disclosure, so widening it again is a security change.

## GET and POST /api/sandbox/settings

`GET` is the panel's status probe. Hosted returns `{ daytonaApiKeyConfigured, daytonaTargetConfigured: false, daytonaTarget: "", sandboxReady, volumeName }`; local adds a real `daytonaTarget`, a `csrfToken`, and a `Set-Cookie`. A missing user on hosted is 401. Hosted reads go through `readHostedSandboxStatus()` in `apps/web/src/lib/pi/durable/durable-sandbox.ts`, which resolves the user's own Daytona key and checks the cached sandbox for a `started` state with a 4-second timeout before falling back to a lookup by sandbox name.

`POST` accepts `{ daytonaApiKey?, daytonaTarget? }`. On hosted it answers 400 `Not supported on Cloudflare`, because user sandboxes use BYOK rows written through `/api/chat/providers`. Locally it validates CSRF (403 on failure) and writes both values into `.env.local`.

## GET /api/sandbox/preview

| Aspect | Detail |
| --- | --- |
| Auth | `getChatAuthSession()` directly; 401 `Authentication required` |
| Query | `port`, default `3000`, integer 1 to 65535 |
| Success | `{ url, token, port }` |
| Errors | 400 `Invalid port`, 404 `No active sandbox for user`, 503 `Sandbox not available`, 500 from the SDK |

This route skips `withAuthenticatedChatRequest`. It resolves the user's Daytona key with `resolveDaytonaRuntimeApiKey()`, checks `isDaytonaEnabled()`, and requires a cached sandbox handle. An uncached user gets 404 rather than a cold start, so a preview request never blocks on sandbox creation.

## Auth routes

`GET` and `POST /api/auth/$` dispatch on `resolveAuthBackend()`. With Neon Auth configured it proxies to the upstream Managed Auth host; otherwise it uses the SQLite-backed adapter.

The proxy in `apps/web/src/lib/auth/neon-managed-auth.ts` forwards a fixed request header allowlist (`user-agent`, `authorization`, `referer`, `content-type`) and a fixed response allowlist including `set-cookie`, `set-auth-jwt`, and `set-auth-token`. It picks out `__Secure-neon-auth*` cookies and requires `NEON_AUTH_COOKIE_SECRET` (or `BETTER_AUTH_SECRET`) to be at least 32 characters before proxying.

`GET /api/auth/session` returns the session or `null`. Errors are caught, logged, and turned into `null`, so a signed-out browser sees 200 with `null` rather than an error.

## POST /api/webhooks/daytona

| Aspect | Detail |
| --- | --- |
| Auth | HMAC-SHA256 over the raw body, header `x-daytona-signature` |
| Secret | `DAYTONA_WEBHOOK_SECRET` |
| Success | `{ received: true }` |
| Errors | 401 `invalid signature`, 503 `webhook secret is not configured`, 500 `Webhook processing failed` |

Verification in `apps/web/src/routes/api/webhooks/daytona.ts` strips an optional `sha256=` prefix, requires 64 hex characters, computes `createHmac("sha256", secret).update(rawBody, "utf8").digest()`, and compares with `timingSafeEqual` after a length check.

Secret handling is deployment-aware. With no secret on hosted, the handler logs an error and returns 503 rather than trusting the caller. With no secret locally, it logs a warning and returns `{ received: true }` with no side effects.

The only side effect is cache invalidation: when `state === "error"` or `event === "sandbox.error"` and the name starts with `fleet-pi-user-`, it extracts the user id and clears that user's cached sandbox handle.

## GET /api/health

Returns `{ "status": "ok" }` with 200 and `Content-Type: application/json`. No auth, no dependency. A 200 means the Worker booted and routed, not that Postgres or a provider is reachable. Use `/api/workspace/health` for workspace state and `pnpm verify-deployment-readiness` for configuration state; see [Monitoring](how-to-monitor).

## Integration points

- The Workspace panel consumes the tree, file, item, search, and health routes; see [Workspace system](systems--workspace-system) and [Workspace store and seeding](systems--workspace-store-and-seeding).
- Sandbox routes pair with [Sandboxing](systems--sandboxing); auth routes with [Auth and tenancy](systems--auth-and-tenancy).
- `GET /api/workspace/file` and the projection routes are also reached from chat tooling, not only the panel.

## Entry points for modification

| Change | Start here |
| --- | --- |
| Path validation or size limit | `apps/web/src/lib/workspace/server.ts` |
| Projection response shape | `apps/web/src/lib/workspace/workspace-query.ts` |
| Error status mapping | `apps/web/src/lib/workspace/workspace-route-errors.ts`, `apps/web/src/lib/workspace/workspace-error-messages.ts` |
| Filesystem selection | `apps/web/src/lib/workspace/workspace-context.ts` |
| Reindex throttling or CSRF | `apps/web/src/routes/api/workspace/reindex.ts`, `apps/web/src/lib/auth/csrf.ts` |
| Webhook verification | `apps/web/src/routes/api/webhooks/daytona.ts` |
| Auth proxy | `apps/web/src/lib/auth/neon-managed-auth.ts` |

## Key source files

| File | Role |
| --- | --- |
| `apps/web/src/lib/workspace/workspace-route-handler.ts` | Shared auth and context wrapper |
| `apps/web/src/lib/workspace/server.ts` | Tree and file reads, 256 KB limit, symlink checks |
| `apps/web/src/lib/workspace/workspace-query.ts` | Projection responses, `WorkspaceQueryApiError` |
| `apps/web/src/lib/workspace/bootstrap-agent-workspace.ts` | Seeding and the full health shape |
| `apps/web/src/routes/api/workspace/reindex.ts` | CSRF issue, reindex, rate limit |
| `apps/web/src/routes/api/sandbox/settings.ts` | Sandbox status and local key write |
| `apps/web/src/routes/api/sandbox/preview.ts` | Preview link with port validation |
| `apps/web/src/routes/api/auth/$.ts` | Auth dispatch |
| `apps/web/src/lib/auth/neon-managed-auth.ts` | Managed Auth proxy and cookie handling |
| `apps/web/src/routes/api/webhooks/daytona.ts` | HMAC verification and cache invalidation |
| `apps/web/src/routes/api/health.ts` | Liveness endpoint |
| `apps/web/src/lib/pi/durable/durable-sandbox.ts` | Hosted sandbox status probe |

Related pages: [API](api) · [Chat endpoints](api--chat-endpoints) · [Workspace system](systems--workspace-system) · [Sandboxing](systems--sandboxing) · [Auth and tenancy](systems--auth-and-tenancy) · [Security](security)
