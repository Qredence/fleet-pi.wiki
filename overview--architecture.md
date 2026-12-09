# Architecture

Fleet Pi is one deployable web app with two agent runtimes, a file-backed adaptive workspace, and external services for identity, persistence, model access, and isolated execution. This page maps the pieces and traces a chat turn through them.

## System boundaries

```mermaid
graph LR
    subgraph Client
        UI["React 19 + TanStack Router"]
        Reducer["Chat stream reducer"]
    end
    subgraph Worker["apps/web on Cloudflare Workers"]
        Routes["TanStack Start routes"]
        Chat["/api/chat handlers"]
        WorkspaceAPI["/api/workspace/*"]
        Catalog["models, providers, settings, resources"]
    end
    subgraph Local["Local path"]
        Pi["Pi AgentSessionRuntime"]
        JSONL[("Pi JSONL session")]
    end
    subgraph Hosted["Hosted path"]
        DO["UserPiDurable"]
        DBSQL[("DO SQLite transcript")]
    end
    subgraph External
        NeonAuth["Neon Managed Auth"]
        NeonPG[("Neon Postgres")]
        Gateway["Neon AI Gateway"]
        Daytona["Daytona sandbox"]
    end
    Files[("agent-workspace/")]
    UI --> Routes
    Reducer --> UI
    Routes --> Chat
    Chat --> Catalog
    Routes --> WorkspaceAPI
    Chat --> Pi
    Chat --> DO
    Pi --> JSONL
    Pi --> Files
    DO --> DBSQL
    DO --> Daytona
    DO --> Files
    Catalog --> NeonPG
    DO --> Gateway
    Pi --> Gateway
    Chat -.->|fail-open mirror| NeonPG
    Routes --> NeonAuth
```

Two facts drive most of the architecture:

1. **The transcript owner depends on the deployment.** Locally and for legacy sessions, the canonical transcript is a Pi JSONL file. On Cloudflare Workers, new conversations get `durable:` ids and live in the user's Durable Object. The Neon mirror is derived data and never becomes a second canonical transcript.
2. **Durable adaptive state is always files.** `agent-workspace/` is canonical whether it sits on the local disk, a Daytona volume mounted at `/home/daytona/agent-workspace`, or (without a Daytona key) a text-only store inside the Durable Object.

## Monorepo packages

| Package | Path | Role |
| --- | --- | --- |
| `web` | `apps/web/` | TanStack Start app: routes, chat runtime, hosted DO, auth, workspace APIs, Daytona adapters, Worker entry |
| `@workspace/hax-design` | `packages/hax-design/` | React UI: Fleet Pi shell and panels, `agent-elements/` chat surfaces, `openui/` renderer, primitives, tokens |
| `@workspace/pi-protocol` | `packages/pi-protocol/` | Wire types (`ChatMessage`, `ChatStreamEvent`), Zod schemas, provider catalog, model patterns, OpenUI prompt |

Root configuration hosts cross-cutting tooling: `vite.config.ts` carries the Oxlint/Oxfmt policy, `neon.ts` declares the Neon IaC (Managed Auth, AI Gateway, preview branches), `turbo.json` defines task graphs, and `pnpm-workspace.yaml` lists workspaces.

## `apps/web` internal structure

```
apps/web/src/
├── routes/                    File routes (page + API)
│   ├── index.tsx              Chat shell composition
│   ├── login.tsx
│   └── api/
│       ├── chat.ts            POST /api/chat
│       ├── chat/              session, models, providers, settings, resources, runs...
│       ├── workspace/         tree, file, item(s), search, reindex, health
│       ├── sandbox/           settings, preview
│       ├── auth/              Neon/Better Auth proxy
│       └── health.ts
└── lib/
    ├── pi/                    Chat turn logic, modes, plan state, resources
    │   ├── chat-runtime/      Route-facing handlers
    │   ├── runtime/           Session factory, settings bridge, catalogs, Gateway
    │   └── durable/           Hosted UserPiDurable, harness, DO workspace store
    ├── db/                    Postgres schema + migrations, mirror, provenance, projection
    ├── daytona/               Sandbox resolution, prepare, secrets, sync
    ├── workspace/             Contract, bootstrap, FS abstraction, query
    ├── auth/                  Backend selection, JWT verify, CSRF, crypto
    ├── deployment/            Trust zones, readiness, rate limit, preview isolation
    ├── pii/                   Email and phone sanitizer
    ├── analytics/             posthog-js funnel events
    ├── logger.ts              Pino with redaction
    └── app-runtime.ts         projectRoot / workspaceRoot resolution
```

No React components live under `apps/web/src`; `packages/hax-design` owns all UI.

## Request lifecycle

```mermaid
sequenceDiagram
    participant Browser
    participant Route as "/api/chat"
    participant Auth as chat-api-auth
    participant Local as handleChatTurn
    participant DO as UserPiDurable
    participant Model as "Gateway or BYOK"
    Browser->>Route: POST {message, sessionId, mode}
    Route->>Auth: withAuthenticatedChatRequest
    Auth-->>Route: authSession (or anonymous local)
    alt hosted, new-style session
        Route->>DO: "stub.fetch /agent"
        DO->>Model: model call
        Model-->>DO: stream
        DO-->>Browser: NDJSON ChatStreamEvent
    else local or legacy
        Route->>Local: handleChatTurn(...)
        Local->>Model: model call via Pi runtime
        Model-->>Local: stream
        Local-->>Browser: NDJSON ChatStreamEvent
    end
```

The route authenticates, parses the Zod `ChatRequest`, sanitizes PII, enforces session ownership, and then delegates. `handleChatTurn` (`apps/web/src/lib/pi/handle-chat-turn.ts`) owns turn semantics; `postChatHandler` (`apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts`) owns HTTP concerns.

## Stream contract

Every turn emits newline-delimited JSON where each line is a `ChatStreamEvent` from `packages/pi-protocol/src/chat-protocol.ts`:

`start` · `delta` · `tool` · `plan` · `state` · `queue` · `thinking` · `compaction` (start/end) · `retry` (start/end) · `done` · `error`

The browser reducer in `apps/web/src/lib/pi/chat-stream-state.ts` folds these events into message parts, and `apps/web/src/lib/pi/chat-fetch.ts` handles transport.

## Data stores

| Store | Contents | When active |
| --- | --- | --- |
| `UserPiDurable` SQLite DO | Canonical transcript for `durable:` conversations | Cloudflare deploys, new hosted sessions |
| Pi JSONL files | Canonical transcript for local and legacy sessions | Local dev, legacy hosted sessions |
| `agent-workspace/` files | Canonical adaptive state | Always |
| DO workspace store | Small text-only agent workspace in DO SQLite | Hosted user without a Daytona key |
| Neon Postgres `pi_*` | Session/run/event mirror, provenance, projections | When `FLEET_PI_CHAT_DATABASE_URL` is set |
| Neon `pi_user_settings`, `pi_user_providers` | Per-user Pi settings and encrypted BYOK credentials | Signed-in users |
| SQLite `.fleet/auth.sqlite` | Better Auth users and sessions | Local, no Neon Auth or Postgres |
| Daytona volume `fleet-pi-ws-{userId}` | Per-user `agent-workspace/` + shell | When a Daytona key resolves |

## External services

| Service | Configuration | Purpose |
| --- | --- | --- |
| Neon Managed Auth | `NEON_AUTH_BASE_URL`, `VITE_NEON_AUTH_URL`, JWKS/issuer env | Deployed identity; same-origin `/api/auth` proxy |
| Neon Postgres | `FLEET_PI_CHAT_DATABASE_URL` (app role) | Settings, providers, mirror, provenance |
| Neon AI Gateway | `NEON_AI_GATEWAY_*` via `neon.ts` preview config | Default hosted LLM access |
| Daytona | Per-user BYOK key in `pi_user_providers`, or env locally | Isolated filesystem and shell |
| PostHog | `VITE_PUBLIC_POSTHOG_KEY` | Client funnel analytics; no-op when unset |

## Deployment topology

`apps/web/src/server.ts` is the Worker entry. `apps/web/wrangler.jsonc` declares the `UserPiDurable` Durable Object binding, two rate-limit namespaces (sign-in and chat start), and preview vars. GitHub Actions runs CI and label-gated preview deploys; CircleCI owns production deploys. See [Deployment](deployment) for the full gate sequence.

## Design layers

The UI stack is deliberately one-directional: `apps/web` routes compose `@workspace/hax-design`, which imports `@workspace/pi-protocol` types and reads its own token layer (`globals.css` → `tokens.ts` → `springs.ts` → `layout-constants.ts`). Server code imports the protocol package but never the UI package.

Related pages: [Web app](apps--web), [Chat runtime](systems--chat-runtime), [Durable agent runtime](systems--durable-agent-runtime), [Session persistence](systems--session-persistence), [Deployment](deployment).
