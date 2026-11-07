# Apps

Active contributors: Zachary Bensalem

Fleet Pi has one deployable unit, `apps/web`. The repository centers on a web workspace that combines a TanStack Start full-stack web application with the Pi coding agent, deployed as a Cloudflare Worker.

## Purpose

Fleet Pi exposes agent-driven coding capabilities to developers through a web browser. The application provides HTTP and streaming endpoints, serves the frontend client bundle, manages conversational transcripts, and coordinates external sandboxes and database state.

## Deployable Units

Fleet Pi defines one deployable unit:

| Unit | Path | Runtime Target | Primary Role |
| --- | --- | --- | --- |
| **Fleet Pi Web App** | `apps/web` | Cloudflare Workers (`workerd`) / Node.js | Serves the full-stack TanStack Start application, user-facing UI, REST and streaming chat APIs, workspace endpoints, and the `UserPiDurable` Durable Object transcript runtime. |

### `apps/web` (the primary workspace)

`apps/web` is the core application package. Built on TanStack Start (React 19 + TanStack Router), it runs in production as a Cloudflare Worker governed by `apps/web/wrangler.jsonc`. In local development, it can run directly under Node.js via Vite.

Responsibilities include:
- Serving server-rendered HTML shells and static frontend client assets.
- Hosting the user-facing chat interface, sidebar, settings dialogs, and workspace explorer using UI components from `@workspace/hax-design`.
- Handling all API routes under `/api/chat/*`, `/api/workspace/*`, `/api/sandbox/*`, `/api/auth/*`, and `/api/webhooks/*`.
- Hosting `UserPiDurable`, a Cloudflare Durable Object backed by SQLite that manages user transcripts, turn gates, and conversational forks.
- Enforcing per-request resource scoping (`apps/web/src/lib/runtime/request-scope.ts`) to avoid leaking connection pools across requests on Cloudflare Workers.
- Enforcing edge rate limits (`apps/web/src/lib/deployment/edge-rate-limit.ts`) before chat and auth handlers run.

For a full breakdown of the directory layout, routes, and lifecycles, see the [Web app](web/index.md) documentation.

## Key Abstractions

| Abstraction | Source Location | Description |
| --- | --- | --- |
| Worker Entry | `apps/web/src/server.ts` | The entry point for Cloudflare Workers. Manages edge rate limiting, per-request scopes, and Durable Object re-exports. |
| Chat Handlers | `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts` | Plain request handlers (post-chat, abort, fork, new, question, resume, run, runs, session, sessions) invoked directly by route files. |
| Request Scope | `apps/web/src/lib/runtime/request-scope.ts` | Uses `AsyncLocalStorage` to isolate database pools and environment bindings per request on Cloudflare Workers. |
| UserPiDurable | `apps/web/src/lib/pi/durable/user-pi-durable.ts` | Cloudflare Durable Object class providing persistent SQLite transcript storage and turn concurrency control. |

## How It Works

```mermaid
graph TD
    subgraph apps_web [apps/web on Cloudflare Workers]
        ClientReq[Browser Request] --> WorkerEntry[apps/web/src/server.ts]
        WorkerEntry --> RateLimit[enforceNamedEdgeRateLimit]
        RateLimit --> ScopeWrap[runInRequestScope + bindWorkerEnv]
        ScopeWrap --> TanStackEntry[TanStack Start Server Entry]
        TanStackEntry --> WebRoutes[apps/web/src/routes/]
        WebRoutes --> PostChatRoute[/api/chat Route]
        PostChatRoute --> PostChatHandler[postChatHandler]
    end

    PostChatHandler --> RuntimeSelection{Deployment & Session Type}
    RuntimeSelection -->|Cloudflare & durable:*| UserPiDO[UserPiDurable Durable Object]
    RuntimeSelection -->|Local or JSONL| PiEngine[handleChatTurn: Pi AgentSessionRuntime]
```

When an HTTP request enters the Worker:
1. **Edge Inspection**: Edge rate limiting runs before any application handlers execute (`FLEET_PI_CHAT_START` and `FLEET_PI_SIGN_IN`).
2. **Scoping**: The request is wrapped in `runInRequestScope` and the Worker `env` is bound for the request.
3. **Dispatching**: TanStack Start maps file-based routes in `apps/web/src/routes/` to HTTP verbs and calls the matching handler in `apps/web/src/lib/pi/chat-runtime/handlers/`. There is no separate router or dispatcher layer.

## Integration Points

- **Shared Protocol**: Wire types and validation schemas come exclusively from `packages/pi-protocol` (`packages/pi-protocol/src/chat-protocol.ts` and `packages/pi-protocol/src/chat-protocol.zod.ts`).
- **Shared UI Layer**: All React UI components are packaged in `packages/hax-design`. `apps/web` only renders and composes components; it never implements local UI primitives.
- **Database & Auth**: The application interacts with Neon Postgres via `apps/web/src/lib/db/` using the non-owner role `fleet_pi_app` with forced Row Level Security (`FORCE ROW LEVEL SECURITY`). Authentication is mediated by `apps/web/src/lib/auth/chat-api-auth.ts`.
- **Sandbox Environment**: Per-user sandboxes provided by Daytona are managed through `apps/web/src/lib/daytona/`.

## Key Source Files

| File | Purpose |
| --- | --- |
| `apps/web/src/server.ts` | Cloudflare Worker entry point, rate limiting, request-scope lifecycle, and `UserPiDurable` export. |
| `apps/web/wrangler.jsonc` | Cloudflare Workers configuration, bindings, compatibility date, and environment definitions. |
| `apps/web/package.json` | Web application package manifest, scripts, and runtime dependencies. |
| `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts` | Core chat turn handler: validation, security filtering, and hosted vs local runtime selection. |
| `apps/web/src/lib/runtime/request-scope.ts` | `AsyncLocalStorage` scoping mechanism preventing connection leaks across Cloudflare isolates. |

## Entry Points for Modification

- **Adding a Chat Route**: Implement the endpoint logic in `apps/web/src/lib/pi/chat-runtime/handlers/` and register the matching handler in a new route file under `apps/web/src/routes/api/chat/`. Route files call handlers directly; no dispatcher needs updating.
- **Modifying Worker Bindings**: Edit `apps/web/wrangler.jsonc` to declare bindings (e.g., rate limiters, KV, Durable Objects) and update `apps/web/src/server.ts` to expose them within `bindWorkerEnv`.
- **Altering Rate Limit Policies**: Adjust `EDGE_RATE_LIMIT_RULES` and `rateLimitRuleForRequest` in `apps/web/src/lib/deployment/edge-rate-limit.ts`.

## Related Links

- [Web app](web/index.md)
- [Chat API](web/chat-api.md)
- [Durable hosting](web/durable-hosting.md)
- [Pi integration](web/pi-integration.md)
- [Architecture](overview--architecture)
- [Deployment](deployment)
