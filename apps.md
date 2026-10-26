# Apps

Active contributors: Zachary Bensalem

Fleet Pi organizes its deployable units under `apps/web` and `functions/chat.ts`. The repository centers on a modern web workspace that combines a TanStack Start full-stack web application with the Pi coding agent. A secondary, headless serverless function exists for legacy Neon Function deployments.

## Purpose

Fleet Pi exposes agent-driven coding capabilities to developers through a web browser. Deployable applications provide HTTP and streaming endpoints, serve the frontend client bundle, execute background tasks, manage conversational transcripts, and coordinate external sandboxes and database projections.

## Deployable Units

Fleet Pi defines two deployable units:

| Unit | Path | Runtime Target | Primary Role |
| --- | --- | --- | --- |
| **Fleet Pi Web App** | `apps/web` | Cloudflare Workers (`workerd`) / Node.js | Serves the full-stack TanStack Start application, user-facing UI, REST and streaming chat APIs, workspace endpoints, and the `UserPiDurable` Durable Object transcript runtime. |
| **Legacy Chat Function** | `functions/chat.ts` | Neon Serverless Function (V8 isolate) | Headless HTTP chat function providing a subset of the chat runtime API directly next to the Neon database compute isolate. |

### 1. `apps/web` (The Primary Workspace)

`apps/web` is the core application package. Built on TanStack Start (React 19 + TanStack Router), it runs in production as a Cloudflare Worker governed by `apps/web/wrangler.jsonc`. In local development, it can run directly under Node.js via Vite.

Responsibilities include:
- Serving server-rendered HTML shells and static frontend client assets.
- Hosting the user-facing chat interface, sidebar, settings dialogs, and workspace explorer using UI components from `@workspace/hax-design`.
- Handling all API routes under `/api/chat/*`, `/api/workspace/*`, `/api/sandbox/*`, `/api/auth/*`, and `/api/webhooks/*`.
- Hosting `UserPiDurable`, a Cloudflare Durable Object backed by SQLite that manages user transcripts, turn gates, and conversational forks.
- Enforcing per-request resource scoping (`apps/web/src/lib/runtime/request-scope.ts`) to avoid leaking connection pools across requests on Cloudflare Workers.
- Enforcing edge rate limits (`apps/web/src/lib/deployment/edge-rate-limit.ts`) and opt-in diagnostic routes like the durable spike harness.

For a full breakdown of the directory layout, routes, and lifecycles, see the [Web app](web/index.md) documentation.

### 2. `functions/chat.ts` (Legacy Neon Function)

The file `functions/chat.ts` is a standalone serverless function entry point configured for deployment on Neon compute. It imports `handleChatRuntimeRequest` from `apps/web/src/lib/pi/chat-runtime/router.ts` and exports a standard fetch handler:

```typescript
import { handleChatRuntimeRequest } from "../apps/web/src/lib/pi/chat-runtime/router.ts"

export default {
  fetch: (request: Request) => handleChatRuntimeRequest(request),
}
```

Characteristics of the Neon Function runtime:
- **Headless API**: It serves no UI or client bundle; it strictly processes incoming HTTP requests matching `/api/chat` routes.
- **Surface Isolation**: Requests execute inside `runWithChatAuthSurface("neon-function", ...)`. This flag enforces mandatory authentication on all incoming requests; anonymous access is strictly forbidden.
- **In-Memory Rate Limiting**: Because Neon Functions do not run inside Cloudflare and lack Cloudflare rate limit bindings, rate limits fall back to in-memory buckets (`allowMemoryLimit: true`).
- **CORS Handling**: Applies cross-origin headers based on the `FLEET_PI_CHAT_RUNTIME_CORS_ORIGINS` environment variable, rejecting unlisted origins without reflecting headers.
- **Ephemeral State**: Unlike Cloudflare Workers with Durable Objects, the Neon Function isolate lacks durable local storage. Session JSONL files written to `/tmp/.fleet/sessions` are ephemeral, making database projection mirroring critical for state recovery.

## Key Abstractions

| Abstraction | Source Location | Description |
| --- | --- | --- |
| Worker Entry | `apps/web/src/server.ts` | The entry point for Cloudflare Workers. Manages edge rate limiting, spike routes, per-request scopes, and Durable Object re-exports. |
| Chat Runtime Router | `apps/web/src/lib/pi/chat-runtime/router.ts` | HTTP router that dispatches chat requests to specific endpoint handlers. Shared between `functions/chat.ts` and web routes. |
| Request Scope | `apps/web/src/lib/runtime/request-scope.ts` | Uses `AsyncLocalStorage` to isolate database pools and environment bindings per request on Cloudflare Workers. |
| UserPiDurable | `apps/web/src/lib/pi/durable/user-pi-durable.ts` | Cloudflare Durable Object class providing persistent SQLite transcript storage and turn concurrency control. |

## How It Works

```mermaid
graph TD
    subgraph apps_web [apps/web on Cloudflare Workers]
        ClientReq[Browser Request] --> WorkerEntry[apps/web/src/server.ts]
        WorkerEntry --> RateLimit[enforceNamedEdgeRateLimit]
        RateLimit --> SpikeCheck{Spike Route?}
        SpikeCheck -->|Yes| SpikeHarness[handleDurableSpikeRequest]
        SpikeCheck -->|No| ScopeWrap[runInRequestScope + bindWorkerEnv]
        ScopeWrap --> TanStackEntry[TanStack Start Server Entry]
        TanStackEntry --> WebRoutes[apps/web/src/routes/]
        WebRoutes --> PostChatRoute[/api/chat Route]
        PostChatRoute --> PostChatHandler[postChatHandler]
    end

    subgraph functions_chat [functions/chat.ts on Neon]
        NeonReq[External HTTP Request] --> NeonFunc[functions/chat.ts fetch]
        NeonFunc --> ChatRouter[handleChatRuntimeRequest]
        ChatRouter --> FuncRateLimit[enforceNamedEdgeRateLimit: memory]
        FuncRateLimit --> FuncAuth[runWithChatAuthSurface: neon-function]
        FuncAuth --> Dispatcher[dispatchChatRuntimeRequest]
        Dispatcher --> PostChatHandler
    end

    PostChatHandler --> RuntimeSelection{Deployment & Session Type}
    RuntimeSelection -->|Cloudflare & durable:*| UserPiDO[UserPiDurable Durable Object]
    RuntimeSelection -->|Local or JSONL| PiEngine[handleChatTurn: Pi AgentSessionRuntime]
```

When an HTTP request enters either deployable unit:
1. **Edge Inspection**: Edge rate limiting runs before any application handlers execute (`FLEET_PI_CHAT_START` and `FLEET_PI_SIGN_IN`).
2. **Dispatching**: In `apps/web`, TanStack Start maps file-based routes in `apps/web/src/routes/` to HTTP verbs. In `functions/chat.ts`, `dispatchChatRuntimeRequest` parses the URL pathname and forwards to the matching handler.
3. **Execution**: Both units converge on the shared request handlers in `apps/web/src/lib/pi/chat-runtime/handlers/`.

## Integration Points

- **Shared Protocol**: Wire types and validation schemas come exclusively from `packages/pi-protocol` (`packages/pi-protocol/src/chat-protocol.ts` and `packages/pi-protocol/src/chat-protocol.zod.ts`).
- **Shared UI Layer**: All React UI components are packaged in `packages/hax-design`. `apps/web` only renders and composes components; it never implements local UI primitives.
- **Database & Auth**: Both applications interact with Neon Postgres via `apps/web/src/lib/db/` using the non-owner role `fleet_pi_app` with forced Row Level Security (`FORCE ROW LEVEL SECURITY`). Authentication is mediated by `apps/web/src/lib/auth/chat-api-auth.ts`.
- **Sandbox Environment**: Per-user sandboxes provided by Daytona are managed through `apps/web/src/lib/daytona/`.

## Key Source Files

| File | Purpose |
| --- | --- |
| `apps/web/src/server.ts` | Cloudflare Worker entry point, rate limiting, request-scope lifecycle, and `UserPiDurable` export. |
| `apps/web/wrangler.jsonc` | Cloudflare Workers configuration, bindings, compatibility date, and environment definitions. |
| `apps/web/package.json` | Web application package manifest, scripts, and runtime dependencies. |
| `functions/chat.ts` | Serverless Neon Function export wrapping the chat runtime router. |
| `apps/web/src/lib/pi/chat-runtime/router.ts` | Route dispatcher, CORS enforcement, and auth surface configuration for headless requests. |
| `apps/web/src/lib/runtime/request-scope.ts` | `AsyncLocalStorage` scoping mechanism preventing connection leaks across Cloudflare isolates. |

## Entry Points for Modification

- **Adding a Chat Route**: Implement the endpoint logic in `apps/web/src/lib/pi/chat-runtime/handlers/`, register the route in `apps/web/src/routes/api/chat/`, and add matching dispatch rules in `apps/web/src/lib/pi/chat-runtime/router.ts` to keep `functions/chat.ts` in sync.
- **Modifying Worker Bindings**: Edit `apps/web/wrangler.jsonc` to declare bindings (e.g., rate limiters, KV, Durable Objects) and update `apps/web/src/server.ts` to expose them within `bindWorkerEnv`.
- **Altering Rate Limit Policies**: Adjust `EDGE_RATE_LIMIT_RULES` in `apps/web/src/lib/deployment/edge-rate-limit.ts`.

## Related Links

- [Web app](web/index.md)
- [Chat API](web/chat-api.md)
- [Durable hosting](web/durable-hosting.md)
- [Pi integration](web/pi-integration.md)
- [Architecture](overview--architecture)
- [Deployment](deployment)
