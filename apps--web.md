# Web app

Active contributors: Zachary Bensalem

The Fleet Pi web application is a full-stack TanStack Start application located at `apps/web`. It runs on Cloudflare Workers in production and under Node.js in development, serving the browser chat workspace and orchestrating the Pi coding agent. The app enforces strict boundaries: all React UI components reside in `@workspace/hax-design`, wire protocol types come from `@workspace/pi-protocol`, and server-side routes act strictly as thin adapters delegating to internal libraries.

## Purpose

The web app delivers a responsive, browser-based coding workspace for Pi agents operating against local or remote repositories. It handles user authentication, session lifecycle management, real-time newline-delimited JSON (NDJSON) streaming, external sandbox coordination through Daytona, and dual-runtime chat execution across Cloudflare Durable Objects and local JSONL session files.

## Directory Layout

The application code lives under `apps/web/src`:

```text
apps/web/
├── wrangler.jsonc            # Cloudflare Workers deployment config
├── vite.config.ts            # Vite & TanStack Start build definition
├── src/
│   ├── server.ts             # Cloudflare Worker entry (workerd main)
│   ├── router.tsx            # TanStack Router configuration
│   ├── routeTree.gen.ts      # Generated route tree (do not hand-edit)
│   ├── routes/               # File-based TanStack Start routes
│   │   ├── __root.tsx        # HTML document shell, head tags, TanStack Query provider
│   │   ├── index.tsx         # Main chat workspace page
│   │   ├── login.tsx         # User authentication route
│   │   └── api/              # HTTP API routes
│   │       ├── chat.ts       # POST /api/chat route definition
│   │       ├── chat/         # Supporting chat sub-endpoints
│   │       ├── workspace/    # Agent workspace file, search, and indexing APIs
│   │       ├── sandbox/      # Daytona sandbox management endpoints
│   │       ├── auth/         # Neon Auth proxy & Better Auth endpoints
│   │       ├── webhooks/     # External webhooks (Daytona events)
│   │       └── health.ts     # System health and readiness check
│   └── lib/                  # Server and client core logic
│       ├── pi/               # Chat runtime, client hooks, turn streaming
│       │   ├── runtime/      # Session factory, settings bridge, catalogs
│       │   ├── durable/      # Hosted UserPiDurable Durable Object path
│       │   └── chat-runtime/ # Handlers called directly by chat route files
│       ├── db/               # Neon Postgres schema, migrations, session mirror
│       ├── auth/             # Managed Auth, JWT verification, BYOK encryption
│       ├── daytona/          # Per-user Daytona sandbox & volume integration
│       ├── workspace/        # agent-workspace contract, seed, and FS
│       ├── deployment/       # Rate limiting, trust zones, environment flags
│       ├── runtime/          # Per-request scoping for Cloudflare Workers
│       ├── analytics/        # PostHog analytics integration
│       └── logger.ts         # Pino structured logging
```

## Scripts

`apps/web/package.json` drives the workspace. Lint and format are `vp lint` and `vp fmt` (Oxlint and Oxfmt via the `fmt` and `lint` blocks of the root `vite.config.ts`), and TypeScript scripts run through `vpx`:

| Script | Command | Purpose |
| --- | --- | --- |
| `dev` | `vite dev --port 3000` | Local development server. |
| `build` | `vite build` | Production build. |
| `build:cloudflare` | `FLEET_PI_TARGET=cloudflare vite build` | Worker-targeted build. |
| `lint` | `vp lint` | Lint the package. |
| `format` | `vp fmt` | Format the package. |
| `typecheck` | `tsc --noEmit` | Type check without emit. |
| `test` | `vitest run && vitest run --config vitest.workers.config.ts` | Node and Workers test runs. |
| `e2e` | `playwright test` | Playwright suite in `apps/web/e2e` (`*.e2e.ts`). |
| `generate:openapi` | `vpx scripts/generate-openapi.ts` | Regenerate the OpenAPI document. |
| `chat:migrate` | `vpx scripts/chat-migrate.ts` | Apply chat schema, grants, and RLS. |
| `chat:purge` | `vpx scripts/purge-chat-mirror.ts` | Purge the chat mirror projection. |
| `verify-deployment-readiness` | `vpx scripts/verify-deployment-readiness.ts` | Deployment readiness gate. |

Tests live next to the code in `__tests__/` directories. Playwright specs sit in `apps/web/e2e/` with the `.e2e.ts` suffix, with nested cases under `apps/web/e2e/__tests__/` and shared helpers in `apps/web/e2e/chat-flows-support.ts`. Artifacts go to `testInfo.outputPath()`, never a machine path.

## Route Map

Routes are file-based and defined under `apps/web/src/routes/`. TanStack Start compiles them into `apps/web/src/routeTree.gen.ts`.

### Pages

| Route | File Path | Description |
| --- | --- | --- |
| `/` | `apps/web/src/routes/index.tsx` | Main application shell. Renders `ChatWorkspaceShell`, managing chat transcript, model picker, settings dialog, and resizable side panels. |
| `/login` | `apps/web/src/routes/login.tsx` | Authentication page rendering the sign-in / sign-up forms and OAuth redirects. |

### API Routes: Chat

Chat routes are declared under `apps/web/src/routes/api/chat.ts` and `apps/web/src/routes/api/chat/`:

| Method | Path | Source File | Handler Delegation |
| --- | --- | --- | --- |
| `POST` | `/api/chat` | `apps/web/src/routes/api/chat.ts` | `postChatHandler` (turn streaming) |
| `POST` | `/api/chat/new` | `apps/web/src/routes/api/chat/new.ts` | `newChatHandler` |
| `POST` | `/api/chat/resume` | `apps/web/src/routes/api/chat/resume.ts` | `resumeChatHandler` |
| `POST` | `/api/chat/abort` | `apps/web/src/routes/api/chat/abort.ts` | `abortChatHandler` |
| `POST` | `/api/chat/question` | `apps/web/src/routes/api/chat/question.ts` | `questionChatHandler` |
| `POST` | `/api/chat/fork` | `apps/web/src/routes/api/chat/fork.ts` | `forkChatHandler` |
| `GET`, `DELETE` | `/api/chat/session` | `apps/web/src/routes/api/chat/session.ts` | `getChatSessionHandler` / `deleteChatSessionHandler` |
| `GET` | `/api/chat/sessions` | `apps/web/src/routes/api/chat/sessions.ts` | `listChatSessionsHandler` |
| `GET` | `/api/chat/run` | `apps/web/src/routes/api/chat/run.ts` | `getChatRunHandler` |
| `GET` | `/api/chat/runs` | `apps/web/src/routes/api/chat/runs.ts` | `listChatRunsHandler` |
| `GET` | `/api/chat/models` | `apps/web/src/routes/api/chat/models.ts` | Model catalog query |
| `POST` | `/api/chat/models/discover` | `apps/web/src/routes/api/chat/models.discover.ts` | Remote model discovery |
| `GET`, `POST`, `DELETE` | `/api/chat/providers` | `apps/web/src/routes/api/chat/providers.ts` | BYOK provider credentials |
| `GET`, `PATCH` | `/api/chat/settings` | `apps/web/src/routes/api/chat/settings.ts` | Pi user & project settings |
| `GET` | `/api/chat/resources` | `apps/web/src/routes/api/chat/resources.ts` | Installed skills/prompts/extensions |
| `GET` | `/api/chat/commands` | `apps/web/src/routes/api/chat/commands.ts` | Slash command catalog |
| `GET` | `/api/chat/provenance` | `apps/web/src/routes/api/chat/provenance.ts` | Run execution provenance |
| `DELETE` | `/api/chat/account` | `apps/web/src/routes/api/chat/account.ts` | Erases user sessions and DO state |

### API Routes: Workspace, Sandbox, and Auth

| Method | Path | Source File | Description |
| --- | --- | --- | --- |
| `GET` | `/api/workspace/tree` | `apps/web/src/routes/api/workspace/tree.ts` | Directory tree for `agent-workspace/` |
| `GET` | `/api/workspace/file` | `apps/web/src/routes/api/workspace/file.ts` | File content inspection |
| `GET` | `/api/workspace/item` | `apps/web/src/routes/api/workspace/item.ts` | Single workspace item lookup |
| `GET` | `/api/workspace/items` | `apps/web/src/routes/api/workspace/items.ts` | Semantic items (memories, plans) |
| `GET` | `/api/workspace/search` | `apps/web/src/routes/api/workspace/search.ts` | Workspace full-text search |
| `GET` | `/api/workspace/health` | `apps/web/src/routes/api/workspace/health.ts` | Workspace readiness probe |
| `GET`, `POST` | `/api/workspace/reindex` | `apps/web/src/routes/api/workspace/reindex.ts` | CSRF token fetch and workspace re-indexing |
| `GET`, `POST` | `/api/sandbox/settings` | `apps/web/src/routes/api/sandbox/settings.ts` | Daytona sandbox configuration |
| `GET` | `/api/sandbox/preview` | `apps/web/src/routes/api/sandbox/preview.ts` | Sandbox preview handle lookup |
| `POST` | `/api/webhooks/daytona` | `apps/web/src/routes/api/webhooks/daytona.ts` | Daytona lifecycle webhooks |
| `GET` | `/api/health` | `apps/web/src/routes/api/health.ts` | Health and readiness check |
| `GET` | `/api/auth/session` | `apps/web/src/routes/api/auth/session.ts` | Current auth session lookup |
| `ALL` | `/api/auth/$` | `apps/web/src/routes/api/auth/$.ts` | Auth proxy (Neon Managed Auth or local Better Auth) |

## Server/Client Boundary and Architectural Invariants

The web application enforces strict isolation rules:

1. **Adapter Rule**: Route files inside `apps/web/src/routes/` are thin HTTP adapters. They validate inputs, handle session authentication, and invoke backend business logic in `apps/web/src/lib/`.
2. **No App-Local UI Components**: There is no `apps/web/src/components/` directory. All React UI surfaces (shells, modals, buttons, tool renderers, discrete tabs) are imported from `@workspace/hax-design`.
3. **No UI Imports in Server Code**: Server-side files (`apps/web/src/lib/pi/`, `apps/web/src/lib/db/`, route handlers) import domain types and schemas from `@workspace/pi-protocol`. They never import React components from `agent-elements` or `openui`.
4. **Zod Validation at Boundaries**: Incoming JSON payloads are parsed through Zod schemas before being passed to core functions. Client-supplied user identity fields (`userId`, `userEmail`) are explicitly stripped and overwritten with authenticated session data.
5. **Request Scoping on Cloudflare**: Cloudflare Workers prohibit sharing stateful I/O objects (such as database connection pools or sockets) across distinct HTTP requests. `apps/web/src/server.ts` wraps each request in `runInRequestScope` (`apps/web/src/lib/runtime/request-scope.ts`), ensuring connection pools are isolated per request.

## Request Lifecycle and Runtime Selection

When an HTTP request reaches `apps/web`:

```mermaid
sequenceDiagram
    autonumber
    actor Client as Browser Client
    participant Worker as apps/web/src/server.ts
    participant Scope as Request Scope
    participant Route as /api/chat Route
    participant Auth as chat-api-auth
    participant PostChat as postChatHandler
    participant Durable as UserPiDurable (DO)
    participant LocalPi as handleChatTurn (Pi Runtime)
    participant Postgres as Neon Postgres

    Client->>Worker: POST /api/chat
    Worker->>Worker: enforceNamedEdgeRateLimit (30 req / 60s)
    Worker->>Scope: runInRequestScope & bindWorkerEnv
    Scope->>Route: handler.fetch(request)
    Route->>PostChat: postChatHandler(request)
    PostChat->>Auth: withAuthenticatedChatRequest
    Auth->>Auth: Verify JWT / Session Cookie
    Auth->>PostChat: authSession { user }
    PostChat->>PostChat: ChatRequestSchema.parse(body)
    PostChat->>PostChat: Sanitize PII & enforceChatSessionOwnership
    
    alt Hosted Cloudflare & !isLegacySession
        PostChat->>Durable: streamHostedAgentTurn(stub.fetch /agent)
        Durable->>Durable: Acquire Turn Gate & Run Pi in DO
        Durable-->>Client: Stream NDJSON Events (SQLite transcript)
    else Local JSONL Session
        PostChat->>LocalPi: handleChatTurn()
        LocalPi->>Postgres: syncPiSessionMirrorSafely (RLS)
        LocalPi-->>Client: Stream NDJSON Events (File transcript)
    end
```

### Runtime Selection Logic

The routing decision occurs inside `postChatHandler` (`apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts`):
- **Hosted Durable Runtime**: If the server environment is Cloudflare (`isCloudflareDeployment()`) and the session is not legacy (`!isLegacyChatSession(body)`), execution routes to `streamHostedAgentTurn`. The session is pinned to the user's `UserPiDurable` Durable Object, where SQLite acts as the canonical transcript storage.
- **Local JSONL Runtime**: If running in local development or accessing an existing file-based session (`sessionFile` provided or non-`durable:` ID), the turn executes through `handleChatTurn`. This initializes or reuses an in-process `AgentSessionRuntime` and writes JSONL transcripts to `.fleet/sessions/` while asynchronously updating the Neon database projection.

## Key Abstractions

| Abstraction | Path | Purpose |
| --- | --- | --- |
| `apps/web/src/server.ts` | `apps/web/src/server.ts` | Workerd entry point that executes edge rate limits and binds the request scope. |
| `requestScoped` | `apps/web/src/lib/runtime/request-scope.ts` | Creates and caches request-local objects (e.g. database pools) via `AsyncLocalStorage`. |
| `withAuthenticatedChatRequest` | `apps/web/src/lib/auth/chat-api-auth.ts` | Middleware wrapping API handlers to verify auth headers/cookies and inject identity. |
| `enforceChatSessionOwnership` | `apps/web/src/lib/auth/chat-api-auth.ts` | Validates session ownership against database records before permitting read or write operations. |
| `postChatHandler` | `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts` | Central chat handler validating schemas, scrubbing PII, and choosing between hosted and local runtimes. |
| `streamHostedAgentTurn` | `apps/web/src/lib/pi/durable/hosted-agent-turn.ts` | Connects Worker requests to the `UserPiDurable` Durable Object. |
| `handleChatTurn` | `apps/web/src/lib/pi/handle-chat-turn.ts` | Local turn orchestrator streaming events from the in-process Pi engine. |

## Key Source Files

| File | Purpose |
| --- | --- |
| `apps/web/src/server.ts` | Production Cloudflare Worker entry point. |
| `apps/web/src/routes/index.tsx` | Primary UI route hosting the `ChatWorkspaceShell`. |
| `apps/web/src/routes/api/chat.ts` | Server handler for the streaming chat endpoint. |
| `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts` | Chat request parsing, ownership checks, and runtime dispatching. |
| `apps/web/src/lib/runtime/request-scope.ts` | Resource isolation and request-scoped environment management. |
| `apps/web/src/lib/auth/chat-api-auth.ts` | Authentication and authorization gatekeepers for all chat APIs. |

## Entry Points for Modification

- **Registering a New API Route**: Create a `.ts` file under `apps/web/src/routes/api/`. Use `createFileRoute` with a `server.handlers` declaration, wrap the execution in `withAuthenticatedChatRequest`, and invoke logic located in `apps/web/src/lib/`.
- **Altering Chat Headers or Shell Layout**: Modify `apps/web/src/routes/index.tsx` or compose new header sections using `apps/web/src/lib/pi/use-chat-workspace-header.tsx`. Remember that primitive UI components must be added in `packages/hax-design`.
- **Modifying Request Scoping**: Update `apps/web/src/lib/runtime/request-scope.ts` if new connection-pooled resources (like external clients) must be managed across isolate boundaries.

## Related Links

- [Apps overview](apps)
- [Chat API](apps--web--chat-api)
- [Pi integration](apps--web--pi-integration)
- [Durable hosting](apps--web--durable-hosting)
- [Frontend](apps--web--frontend)
- [Chat runtime system](systems--chat-runtime)
- [Session persistence system](systems--session-persistence)
