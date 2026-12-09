# API

Active contributors: Zachary Bensalem

Fleet Pi exposes one HTTP surface from a single TanStack Start app deployed on Cloudflare Workers. The browser uses it for chat, workspace browsing, provider settings, and analytics; the app itself uses it for auth. There is no separate backend service.

## Purpose

This page maps the HTTP surface: how routes are grouped, how a streamed chat turn differs from a JSON request, which routes require a signed-in user, and what an error looks like. The two child pages document every endpoint:

- [Chat endpoints](api--chat-endpoints) covers `/api/chat` and everything under `/api/chat/`.
- [Workspace and platform endpoints](api--workspace-and-platform-endpoints) covers `/api/workspace/`, `/api/sandbox/`, `/api/auth/`, `/api/webhooks/daytona`, and `/api/health`.

## Route layout

Routes are file routes under `apps/web/src/routes/api/`. TanStack Start turns each exported `Route` into a server handler; the handler bodies are thin wrappers that delegate to modules under `apps/web/src/lib/`. The one exception is `/api/chat`, whose route file (`apps/web/src/routes/api/chat.ts`) calls `postChatHandler` from `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts`.

| Group | Path prefix | Handlers live in | Auth model |
| --- | --- | --- | --- |
| Chat turn | `/api/chat` | `apps/web/src/lib/pi/chat-runtime/handlers/` | `withAuthenticatedChatRequest` plus session ownership |
| Chat catalog | `/api/chat/models`, `/resources`, `/commands`, `/settings`, `/providers`, `/models/discover` | Route files plus `apps/web/src/lib/pi/runtime/` | `withAuthenticatedChatRequest` |
| Chat session records | `/api/chat/session`, `/sessions`, `/new`, `/resume`, `/fork`, `/abort`, `/question`, `/runs`, `/run`, `/provenance`, `/account` | `apps/web/src/lib/pi/chat-runtime/handlers/` and route files | `withAuthenticatedChatRequest`, ownership on session-scoped calls |
| Workspace | `/api/workspace/tree`, `/file`, `/items`, `/item`, `/search`, `/reindex`, `/health` | `apps/web/src/lib/workspace/` | `withWorkspaceQueryHandler` or `withAuthenticatedChatRequest` |
| Sandbox | `/api/sandbox/settings`, `/preview` | Route files | `withAuthenticatedChatRequest` |
| Auth proxy | `/api/auth/$`, `/api/auth/session` | `apps/web/src/lib/auth/` | Public proxy; session read returns `null` when signed out |
| Webhooks | `/api/webhooks/daytona` | Route file | HMAC signature, not user auth |
| Health | `/api/health` | Route file | Public, no auth |

## Auth by deployment

There is one policy function, `isChatAuthRequired()` in `apps/web/src/lib/auth/chat-api-auth.ts`. It returns true when any of these hold:

- `FLEET_PI_DEPLOYMENT=cloudflare` (set in `apps/web/wrangler.jsonc` under `vars`).
- Neon Managed Auth is configured, meaning `NEON_AUTH_BASE_URL` or `NEON_AUTH_URL` is set.
- `FLEET_PI_CHAT_RUNTIME_REQUIRE_AUTH=1` is set explicitly.

Local development with none of those set allows anonymous chat and workspace access against the checked-out repository. Hosted deployments always require a user. `getChatAuthSession()` first tries a Bearer token through `verifyNeonAuthAccessToken()` in `apps/web/src/lib/auth/jwt-verify.ts`, then falls back to the cookie session from `apps/web/src/lib/auth/server.ts`.

Session-scoped chat routes add ownership enforcement. `enforceChatSessionOwnership()` in `chat-api-auth.ts` returns 401 when auth is required and no user is present, 403 when the session belongs to another user, and allows `durable:` session ids through without a Postgres lookup. The full per-route matrix is asserted by `apps/web/src/lib/auth/__tests__/chat-route-matrix.test.ts`, which reads each handler file and checks for the wrapper and ownership calls.

## NDJSON streaming

`POST /api/chat` is the only streaming endpoint. It responds with `Content-Type: application/x-ndjson; charset=utf-8`, `Cache-Control: no-cache`, and `X-Content-Type-Options: nosniff`. Each line is one `ChatStreamEvent` from `packages/pi-protocol/src/chat-protocol.ts`.

```ts
type ChatStreamEvent =
  | { type: "start"; id: string; runId: string; sessionFile?: string; sessionId: string; sessionReset?: boolean; diagnostics?: string[] }
  | { type: "delta"; text: string; messageId?: string }
  | { type: "tool"; part: ChatToolPart; messageId?: string }
  | { type: "plan"; mode: ChatMode; executing: boolean; completed: number; total: number; message?: string; state: ChatPlanState }
  | { type: "state"; state: ChatStateEvent }
  | { type: "queue"; steering: string[]; followUp: string[] }
  | { type: "thinking"; text: string; messageId?: string }
  | { type: "compaction"; phase: "start" | "end"; reason: string }
  | { type: "retry"; phase: "start" | "end"; attempt: number }
  | { type: "done"; runId: string; message: ChatMessage; sessionFile?: string; sessionId: string; sessionReset?: boolean }
  | { type: "error"; message: string; runId?: string }
```

Two invariants hold. A stream always opens with `start` and always ends with `done` or `error`. Long-running failures are reported as a terminal `error` frame inside the stream, not as an HTTP status; the HTTP status covers only pre-stream failures such as a missing message (400) or an unauthenticated request (401).

Events are encoded by `encodeEvent()` in `apps/web/src/lib/pi/server-shared.ts`, which appends a newline and reuses a single `TextEncoder`.

## Error shapes

Most failures return JSON. Two shapes exist:

| Shape | Produced by | Typical statuses |
| --- | --- | --- |
| `{ "message": string }` | Chat and catalog handlers via `wrapApiHandler` or an explicit `Response.json` | 400, 401, 403, 404, 409, 500, 503 |
| `{ "ok": false, "code": string, "message": string, "diagnostics": [...] }` | Workspace projection routes via `WorkspaceQueryApiError` | 400, 404, 503 |

`getResponseStatus()` in `apps/web/src/lib/app-runtime.ts` maps a `RequestContextError` to its declared status and everything else to 500. `DaytonaCredentialRequiredError` is a `RequestContextError` with status 403 and the message `daytona_credential_required`. Workspace routes additionally filter messages through `getSafeWorkspaceErrorMessage()` in `apps/web/src/lib/workspace/workspace-error-messages.ts`, replacing anything not on the allowlist with `Workspace operation failed.`

The rate limiter uses a third shape, `{ "error": "rate-limited", "rule": string }` with status 429.

## Request ids

`postChatHandler`, `questionChatHandler`, and `withAuthorizedChatSessionRequest` read `x-request-id` from the request headers and fall back to `crypto.randomUUID()`. The value is attached to a pino child logger through `createRequestLogger()`, so every log line for that turn carries `requestId`. The header is read, not echoed back in the response; correlate in logs, not in the network panel. The client does not currently send the header, so server-generated ids are the norm. See [Monitoring](how-to-monitor).

## Rate limits

Two Cloudflare rate-limit bindings are declared in `apps/web/wrangler.jsonc` and mirrored in `apps/web/src/lib/deployment/edge-rate-limit.ts`:

| Binding | Namespace | Limit | Applies to |
| --- | --- | --- | --- |
| `FLEET_PI_SIGN_IN` | `1001` | 10 requests per 60 s | `POST /api/auth/*` paths matching `sign-in`, `sign-up`, or `callback` |
| `FLEET_PI_CHAT_START` | `1002` | 30 requests per 60 s | `POST /api/chat`, `/api/chat/new`, `/api/chat/resume` |

`enforceNamedEdgeRateLimit()` runs in `apps/web/src/server.ts` before the TanStack handler. The key is `cf-connecting-ip`, then the first `x-forwarded-for` entry, then the literal `unknown`. When the binding is absent the code falls back to an in-process bucket capped at 2048 keys, and only on Cloudflare or when `allowMemoryLimit` is passed.

A separate in-process limiter guards workspace reindex: five requests per 60 seconds per user, returning 429 with `Retry-After: 60`. It is implemented in `apps/web/src/routes/api/workspace/reindex.ts` and prunes on use rather than with a module-level timer, because Workers forbid timers at module load.

## OpenAPI document

`apps/web/openapi.json` describes 30 paths. It is generated, not hand-written:

```
pnpm generate:openapi          # rewrite apps/web/openapi.json
pnpm generate:openapi -- --check   # CI drift gate
```

The generator is `apps/web/scripts/generate-openapi.ts`. It registers each path with `@asteasolutions/zod-to-openapi` and pulls request and response schemas from `@workspace/pi-protocol/chat-protocol.zod`, which re-exports the Zod definitions in `packages/pi-protocol/src/schemas/`. `pnpm generate:openapi -- --check` also runs in the CircleCI `lint` job, so the spec cannot drift from the Zod schemas.

The document covers the chat, workspace, sandbox, webhook, health, and `/api/auth/session` routes. It does not cover the `/api/auth/$` proxy, which forwards to an external auth service.

## Integration points

- The browser client talks to these routes through `apps/web/src/lib/pi/chat-fetch.ts` (`fetchJson`, `fetchValidatedJson`, `readChatStream`) and `apps/web/src/lib/pi/chat-client.ts`. Both attach a Bearer token when `VITE_NEON_AUTH_URL` is configured.
- `apps/web/src/lib/pi/chat-stream-state.ts` folds `ChatStreamEvent` frames into message parts for the UI.
- Every handler resolves paths through `resolveAppRuntimeContext()` in `apps/web/src/lib/app-runtime.ts`, so `FLEET_PI_REPO_ROOT` and the `pnpm-workspace.yaml` marker decide the project root.
- Workspace requests may be upgraded to a Daytona sandbox filesystem by `resolveWorkspaceContext()` in `apps/web/src/lib/workspace/workspace-context.ts`; on hosted deploys without a Daytona key it falls back to the Durable Object workspace store.

## Entry points for modification

| Change | Start here |
| --- | --- |
| Add a chat endpoint | Add a file under `apps/web/src/routes/api/chat/`, put the logic in `apps/web/src/lib/pi/chat-runtime/handlers/`, and register the path in `apps/web/scripts/generate-openapi.ts` |
| Change a request or response shape | Edit `packages/pi-protocol/src/chat-protocol.ts` and `packages/pi-protocol/src/schemas/`, then run `pnpm generate:openapi` |
| Change who can call a route | `apps/web/src/lib/auth/chat-api-auth.ts`; update `apps/web/src/lib/auth/__tests__/chat-route-matrix.test.ts` |
| Change a rate limit | `apps/web/wrangler.jsonc` `ratelimits` and `apps/web/src/lib/deployment/edge-rate-limit.ts` together |
| Add a workspace route | `apps/web/src/lib/workspace/workspace-route-handler.ts` plus the route file |

## Key source files

| File | Role |
| --- | --- |
| `apps/web/src/server.ts` | Worker entry: rate limit, request scope, TanStack handler |
| `apps/web/src/routes/api/chat.ts` | `POST /api/chat` route definition |
| `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts` | Chat turn HTTP owner: parse, sanitize, auth, delegate |
| `apps/web/src/lib/auth/chat-api-auth.ts` | `isChatAuthRequired`, `withAuthenticatedChatRequest`, ownership checks |
| `apps/web/src/lib/deployment/edge-rate-limit.ts` | Named rate-limit rules and the in-process fallback |
| `apps/web/src/lib/api-utils.ts` | `wrapApiHandler`: catch, log, map to a JSON error |
| `apps/web/src/lib/app-runtime.ts` | `RequestContextError`, `getResponseStatus`, runtime context |
| `apps/web/src/lib/workspace/workspace-route-errors.ts` | Workspace error envelope mapping |
| `packages/pi-protocol/src/chat-protocol.ts` | Wire types including `ChatStreamEvent` |
| `apps/web/openapi.json` | Generated OpenAPI 3.1 document |
| `apps/web/scripts/generate-openapi.ts` | Spec generator |

Related pages: [Chat endpoints](api--chat-endpoints) · [Workspace and platform endpoints](api--workspace-and-platform-endpoints) · [Architecture](overview--architecture) · [Auth and tenancy](systems--auth-and-tenancy) · [Chat runtime](systems--chat-runtime) · [Security](security) · [Deployment](deployment)
