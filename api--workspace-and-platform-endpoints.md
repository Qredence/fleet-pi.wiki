# Workspace and platform endpoints

These endpoints expose the canonical `agent-workspace/`, the local Daytona configuration, the Daytona webhook, the auth session, and health checks. All workspace paths are confined to the workspace root, and hosted calls require auth.

## Workspace endpoints

The shared wrapper is `withWorkspaceQueryHandler` in `apps/web/src/lib/workspace/workspace-route-handler.ts`. It resolves the workspace context (`resolveWorkspaceContext`), which uses the local filesystem or a Daytona-backed `WorkspaceFS` depending on the deployment and the user's sandbox.

| Method and path | Query | Response |
| --- | --- | --- |
| `GET /api/workspace/tree` | none | Workspace tree with directories and files |
| `GET /api/workspace/file` | `path` | File content and metadata |
| `GET /api/workspace/items` | none | Projection items for the workspace |
| `GET /api/workspace/item` | `id` (required) | One projection item and its detail |
| `GET /api/workspace/search` | `q` (required) | Ranked workspace search results |
| `GET /api/workspace/health` | none | Workspace and projection health |
| `GET /api/workspace/reindex` | none | CSRF token and cookie for a reindex POST |
| `POST /api/workspace/reindex` | none | Rebuild the workspace projection |

Implementation:

- Tree, file, items, item, search, and reindex assembly live in `apps/web/src/lib/workspace/workspace-query.ts` and `apps/web/src/lib/workspace/server.ts`.
- Path safety is enforced by the workspace contract and the filesystem adapter in `apps/web/src/lib/workspace/workspace-fs.ts`.
- The local projection uses SQLite through `apps/web/src/lib/db/workspace-projection.ts`; hosted runs may degrade when no filesystem is available.
- The indexer scans canonical files, classifies them, parses semantic records, and upserts rows in `apps/web/src/lib/db/workspace-indexer.ts`.

### Reindex protections

`POST /api/workspace/reindex` is the only workspace write route in this group:

- It requires auth through `withAuthenticatedChatRequest`.
- When auth is required and the request is cookie-based, it requires a CSRF token from `GET /api/workspace/reindex`. Bearer requests skip CSRF.
- It limits each user to 5 requests per 60 seconds and returns `429` with `Retry-After: 60` beyond that.
- It returns `403` for an invalid CSRF token.

The limiter is an in-process map pruned on use, not a `setInterval`, because Workers forbid global timers.

## Sandbox endpoints

### GET /api/sandbox/settings

Returns local Daytona configuration and readiness:

- `daytonaApiKeyConfigured`
- `daytonaTargetConfigured`
- `daytonaTarget`
- `sandboxReady`
- `volumeName`
- `csrfToken` (local only)

On hosted deployments, the response comes from `readHostedSandboxStatus` and omits the local CSRF token. The route is `apps/web/src/routes/api/sandbox/settings.ts`.

### POST /api/sandbox/settings

Accepts `{ daytonaApiKey?, daytonaTarget? }`.

- Hosted: returns `400`, because user sandbox credentials live in `pi_user_providers` and are managed through Settings › Providers.
- Local: validates CSRF, writes the values through `updateEnvVar`, and refreshes sandbox credentials.

### GET /api/sandbox/preview?port=

Returns a Daytona preview URL and token for a running sandbox:

- Requires an authenticated session.
- Returns `503` when Daytona is not enabled for the user.
- Returns `400` for a port outside 1 to 65535.
- Returns `404` when no sandbox is cached.
- Returns `500` when the Daytona SDK fails to produce a link.

## Webhook

`POST /api/webhooks/daytona` receives Daytona events. It:

- Requires `DAYTONA_WEBHOOK_SECRET` and returns `503` when unset on a hosted deployment.
- Verifies the signature and returns `401` when invalid.
- Processes sandbox lifecycle events without exposing user content.

The handler is `apps/web/src/routes/api/webhooks/daytona.ts`.

## Auth and health

| Method and path | Behavior |
| --- | --- |
| `GET /api/auth/session` | Returns the active auth session or `null`; delegates to the configured auth backend |
| `GET /api/health` | Returns `{ "status": "ok" }` |

`/api/auth/*` is the same-origin proxy for Neon Managed Auth or the local Better Auth handler. The session route is `apps/web/src/routes/api/auth/session.ts`.

## Error mapping

| Status | Cause |
| --- | --- |
| 400 | Invalid port or missing required query |
| 401 | Missing auth on a protected deployment |
| 403 | CSRF failure or path outside the workspace |
| 404 | Missing file, item, or cached sandbox |
| 429 | Reindex limit exceeded |
| 503 | Sandbox unavailable or webhook secret missing |
| 500 | Filesystem, projection, or Daytona failure |

Workspace route errors are formatted by `apps/web/src/lib/workspace/workspace-route-errors.ts`.

## Related pages

- [Workspace system](systems--workspace-system)
- [Sandboxing](systems--sandboxing)
- [API overview](api)
- [Security](security)
