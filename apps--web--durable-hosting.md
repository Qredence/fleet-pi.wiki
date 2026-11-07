# Durable hosting

Active contributors: Zachary Bensalem

Fleet Pi runs in production on Cloudflare Workers (`workerd`) paired with Cloudflare Durable Objects and SQLite storage. The architecture hosts conversational transcripts inside a stateful, per-user `UserPiDurable` Durable Object, while using stateless worker isolates to serve HTTP routing, authentication, edge rate limiting, and client assets.

## Purpose

This document explains how Fleet Pi operates within Cloudflare's serverless edge environment. It details the Worker entry point, request lifecycle scoping, rate limit enforcement, transcript storage in Durable Object SQLite, turn concurrency gating, conversational forking, and account erasure.

## Directory and Layout

The durable hosting infrastructure spans:

```text
apps/web/
├── wrangler.jsonc            # Cloudflare Workers bindings, DO declarations, and env vars
├── src/
│   ├── server.ts             # Cloudflare Worker entry (fetch handler & DO re-export)
│   └── lib/
│       ├── runtime/
│       │   └── request-scope.ts  # AsyncLocalStorage per-request resource scoping
│       ├── deployment/
│       │   ├── edge-rate-limit.ts # Edge rate limiter implementation & bindings
│       │   └── environment.ts     # Deployment target detection (Cloudflare vs Node)
│       └── pi/
│           ├── durable/
│           │   ├── user-pi-durable.ts        # Core UserPiDurable Durable Object class
│           │   ├── user-pi-durable.worker.ts # Standalone DO Worker entry (404 fetch)
│           │   ├── hosted-harness.ts         # Pi Durable harness: models, tools, conversations
│           │   ├── hosted-agent-turn.ts      # Worker-to-DO dispatch and proxy logic
│           │   ├── hosted-sandbox-env.ts     # Hosted sandbox port contract and exec env
│           │   ├── hosted-sandbox.ts         # Daytona-backed hosted sandbox operations
│           │   ├── hosted-tool-registry.ts   # Tool registry and plan path policy
│           │   ├── hosted-extensions.ts      # Hosted extension selection
│           │   ├── durable-session.ts        # durable:* ID formatting and detection
│           │   ├── durable-binding.ts        # Durable Object namespace stub helpers
│           │   ├── durable-events.ts         # View diffing and NDJSON translation
│           │   ├── durable-loop-settings.ts  # Harness loop/thinking settings mapping
│           │   ├── durable-mcp.ts            # Hosted MCP server validation
│           │   ├── durable-model.ts          # Provider stream registration for the DO
│           │   ├── durable-model-resolve.ts  # BYOK model resolution inside the DO
│           │   ├── durable-sandbox.ts        # Daytona sandbox lookup for the DO
│           │   └── durable-sandbox-port.ts   # Daytona sandbox port for tool calls
│           └── chat-runtime/handlers/
│               └── post-chat.ts              # Hosted vs local routing branch
```

## Cloudflare Worker Entry: `apps/web/src/server.ts`

The Worker entry point wraps TanStack Start's server handler to satisfy Cloudflare platform constraints:

```typescript
export { UserPiDurable } from "@/lib/pi/durable/user-pi-durable"

export default {
  async fetch(request: Request, ...rest: Array<unknown>) {
    const limited = await enforceNamedEdgeRateLimit({
      request,
      env: rest[0] instanceof Object ? rest[0] : undefined,
    })
    if (limited) return limited

    return runInRequestScope(() => {
      bindWorkerEnv(rest[0])
      return handler.fetch(request, ...rest)
    })
  },
}
```

### Worker Entry Responsibilities

1. **Durable Object Export**: Re-exports `UserPiDurable` so the Cloudflare runtime can instantiate Durable Object isolates based on `wrangler.jsonc`.
2. **Edge Rate Limiting**: Intercepts requests before reaching application or auth layers, applying rate limiting rules.
3. **Request Scope Binding**: Stores the Cloudflare `env` object in request-local storage via `runInRequestScope` and `bindWorkerEnv` before delegating to the TanStack Start server entry.

## Request-Scoped Environment and Connection Isolation

Cloudflare Workers prohibit sharing stateful I/O resources (such as active TCP sockets or database connection pools) across separate HTTP requests. Sharing a module-level Postgres pool between requests causes workerd to throw exceptions or hang.

To resolve this, `apps/web/src/lib/runtime/request-scope.ts` uses `AsyncLocalStorage`:

- `runInRequestScope(fn)` creates an isolated `Map` for the active request.
- `bindWorkerEnv(env)` attaches the Cloudflare worker environment to this map.
- `requestScoped(key, create)` returns a cached instance of a resource for the duration of the current request, or instantiates a fresh one if absent.
- Outside of Cloudflare (e.g. local Node.js development or testing), `runInRequestScope` falls back to direct execution and preserves module-level singletons.

## Hosted vs Local Routing

When a chat turn reaches `postChatHandler` (`apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts`), it evaluates the deployment environment and session identifier:

- **Hosted Route**: Triggered when `isCloudflareDeployment()` is true AND `!isLegacyChatSession(body)`. A session is hosted if it has a `durable:<conversationId>` prefix or if it is a newly created session on Cloudflare. Execution forwards to `streamHostedAgentTurn`.
- **Local Route**: If the request specifies an explicit file path (`sessionFile`) or an existing UUID without the `durable:` prefix, it falls back to `handleChatTurn` in-process.

## The `UserPiDurable` Durable Object

Fleet Pi creates one `UserPiDurable` instance per user, addressed by the deterministic name returned by `userPiDurableName(userId)` (`apps/web/src/lib/pi/durable/durable-binding.ts`), which is the user id itself, rejected if empty or longer than 1024 bytes.

### Architecture and SQLite Storage

`UserPiDurable` (`apps/web/src/lib/pi/durable/user-pi-durable.ts`) extends `DurableObject` from `cloudflare:workers` and uses `@earendil-works/pi-durable/storage/sqlite/cloudflare`:

- **Canonical Transcript**: Unlike local development, where JSONL files are canonical, hosted chat transcripts reside directly inside the Durable Object's SQLite storage.
- **No Session Mirror on the Hosted Path**: The hosted turn returns from `streamHostedAgentTurn` without touching the local JSONL path, so no `pi_sessions` mirror write happens for it. Session lists come from the DO through `listHostedDurableSessions` (`apps/web/src/lib/pi/durable/hosted-agent-turn.ts`) and are merged with local summaries by `mergeDurableSessions`. Neon still holds auth, user settings, and BYOK credentials.
- **Daytona Tool Port**: Tool executions within the DO are proxied to the user's remote Daytona workspace sandbox via `openDaytonaSandboxPort`.

### Turn Concurrency Gate

To prevent race conditions, `UserPiDurable` enforces a mutual-exclusion gate (`#gate`):

```text
Idle ──> [Acquire Turn Claim] ──> Running Turn ──> [Release Claim] ──> Idle
  │                                    │
  ├──> [Incoming Turn (whenBusy)]      ├──> [POST /agent/abort] ──> Aborted
  │      ├── "steer" -> Inject         │
  │      └── "followUp" -> Queue       └──> [Incoming Turn (no queue)] ──> 409 Busy
  └──> [Incoming Fork] ──> Fork Claim ──> Complete ──> Idle
```

- **Turn Claim**: When `POST /agent` runs, it acquires a `TurnClaim`. If another turn request arrives without queue instructions, the DO responds immediately with `409 Conflict` (agent turn busy).
- **Steering and Follow-Up**: If `whenBusy: "steer"` or `"followUp"` is specified, the prompt is injected into the active Pi session or placed on the follow-up queue without interrupting current execution.
- **Forking**: `POST /fork` locks the gate with a `ForkClaim`, copies conversation history in SQLite to a new branch, and returns a fresh `durable:` session ID.

### Tombstone Deletion

Pi Durable 1.2 does not support granular, single-conversation hard deletion in SQLite. To delete an individual session, `DELETE /session?id=...` registers the conversation ID in a tombstone set under `fleet-pi:deleted-conversations`. Subsequent requests to load or resume that conversation return `404 Not Found`.

### Account Erasure

When a user triggers full data erasure via `DELETE /api/chat/account`:
1. The server calls `eraseUserPiData(userId)` to delete Neon Postgres rows (mirrored sessions, settings, and BYOK credentials).
2. The server calls `eraseHostedDurableData(userId)` which sends `DELETE /data` to the Durable Object.
3. The DO aborts any active turn, clears internal queues, and invokes `await this.ctx.storage.deleteAll()`, permanently wiping all conversations and tombstones from SQLite.

## Edge Rate Limiting

Rate limiting is evaluated in `apps/web/src/lib/deployment/edge-rate-limit.ts` before requests reach application routes:

| Rule Name | Target Paths | Limit | Window |
| --- | --- | --- | --- |
| `FLEET_PI_CHAT_START` | `POST /api/chat`, `POST /api/chat/new`, `POST /api/chat/resume` | 30 requests | 60 seconds |
| `FLEET_PI_SIGN_IN` | `/api/auth/*` (sign-in, sign-up, callback) | 10 requests | 60 seconds |

In production, rate limits use Cloudflare Workers rate limiting bindings (`env.FLEET_PI_CHAT_START` and `env.FLEET_PI_SIGN_IN`) declared in `apps/web/wrangler.jsonc`. When the binding is absent and the request runs on Cloudflare, or when `allowMemoryLimit` is passed explicitly, the limiter falls back to an in-memory sliding-window bucket capped at 2,048 entries.

## Cloudflare Workers vs Local Node Development

| Characteristic | Cloudflare Workers (`apps/web`) | Local Node development |
| --- | --- | --- |
| **Runtime** | Cloudflare Workers (`workerd`) | Node.js via Vite |
| **Transcript Storage** | Durable Object SQLite (`UserPiDurable`) | JSONL in `.fleet/sessions/` |
| **Data Durability** | Transcripts survive isolate teardown | Transcripts live on the local disk |
| **Concurrency Control** | Stateful turn claims and turn gate inside the DO | In-process active session map |
| **Rate Limiting** | Native Cloudflare rate limiting bindings | In-memory token bucket fallback |
| **Auth Surface** | Cookie and session auth through `withAuthenticatedChatRequest` | Same auth checks, optional local Better Auth |

## Key Abstractions

| Abstraction | Path | Purpose |
| --- | --- | --- |
| `apps/web/src/server.ts` | `apps/web/src/server.ts` | Worker entry point orchestrating rate limits, request scopes, and DO exports. |
| `UserPiDurable` | `apps/web/src/lib/pi/durable/user-pi-durable.ts` | Cloudflare Durable Object managing per-user conversation state and SQLite transcripts. |
| `streamHostedAgentTurn` | `apps/web/src/lib/pi/durable/hosted-agent-turn.ts` | Proxies chat requests from the Worker to the `UserPiDurable` instance. |
| `openHostedHarness` | `apps/web/src/lib/pi/durable/hosted-harness.ts` | Opens the Pi Durable harness inside the DO with hosted models and conversation operations. |
| `runInRequestScope` | `apps/web/src/lib/runtime/request-scope.ts` | Guarantees connection pool isolation per HTTP request. |

## Key Source Files

| File | Purpose |
| --- | --- |
| `apps/web/wrangler.jsonc` | Cloudflare Worker configuration, DO definitions, and compatibility settings. |
| `apps/web/src/server.ts` | Cloudflare Workers entry point and handler delegation. |
| `apps/web/src/lib/pi/durable/user-pi-durable.ts` | Durable Object implementation with SQLite transcript storage. |
| `apps/web/src/lib/pi/durable/hosted-harness.ts` | Pi Durable harness wiring models, tools, and conversation operations. |
| `apps/web/src/lib/pi/durable/hosted-agent-turn.ts` | HTTP communication layer bridging Worker requests to Durable Objects. |
| `apps/web/src/lib/deployment/edge-rate-limit.ts` | Edge rate limiting policy and binding handlers. |

## Entry Points for Modification

- **Adding Durable Object HTTP Endpoints**: Add route dispatch branches inside `UserPiDurable.fetch` in `apps/web/src/lib/pi/durable/user-pi-durable.ts`. The current endpoints are `POST /agent`, `POST /agent/abort`, `GET /sessions`, `GET /session`, `DELETE /session`, `POST /fork`, and `DELETE /data`.
- **Adjusting Rate Limits**: Modify the thresholds or windows in `EDGE_RATE_LIMIT_RULES` and the path matching in `rateLimitRuleForRequest`, both inside `apps/web/src/lib/deployment/edge-rate-limit.ts`.
- **Configuring Cloudflare Bindings**: Update bindings in `apps/web/wrangler.jsonc` and expose them through `bindWorkerEnv` in `apps/web/src/server.ts`.

## Related Links

- [Apps overview](apps)
- [Web app](apps--web)
- [Chat API](apps--web--chat-api)
- [Pi integration](apps--web--pi-integration)
- [Deployment](deployment)
- [Durable agent runtime system](systems--durable-agent-runtime)
