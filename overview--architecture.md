# Architecture

Fleet Pi is a monorepo with one application, two packages, and a Pi runtime integration layer. The system processes chat messages through a streaming NDJSON pipeline, with Pi sessions persisting as JSONL files on the server filesystem.

```mermaid
graph TD
    Browser[Browser chat UI] -->|POST /api/chat| APIRoute[apps/web/src/routes/api/chat.ts]
    APIRoute -->|auth + parse| HandleTurn[handleChatTurn]
    HandleTurn -->|resume/create| PiSession[Pi AgentSessionRuntime]
    PiSession -->|read/write/edit/bash| Repo[Repository filesystem]
    PiSession -->|NDJSON stream| Browser

    subgraph "Server lib"
        HandleTurn
        ServerRuntime[server-runtime.ts]
        SessionFactory[session-factory.ts]
        SettingsBridge[settings-bridge.ts]
        ModelCatalog[model-catalog.ts]
    end

    subgraph "Data layer"
        PiSession -->|JSONL| SessionFile[.fleet/sessions/*.jsonl]
        PiSession -.->|optional mirror| NeonDB[(Neon Postgres)]
    end

    Browser -->|localStorage| SessionMeta[Session metadata]
    Browser -->|fetch resources| ResourceAPI[/api/chat/resources]
    Browser -->|fetch workspace| WorkspaceAPI[/api/workspace/tree]
```

## Major components

**Browser chat UI** -- A React 19 application built with TanStack Start. All UI lives in `@workspace/hax-design`. The chat client (`apps/web/src/lib/pi/chat-client.ts`) sends messages to `/api/chat` and processes the NDJSON stream through a state reducer.

**Pi server runtime** -- The server runs Pi `AgentSessionRuntime` instances in memory. Each session is backed by a JSONL file on disk. The runtime loads project-local skills, prompts, extensions, and packages from `.pi/` and `agent-workspace/pi/`.

**API routes** -- Chat endpoints live under `apps/web/src/routes/api/chat/`. The main chat route is `apps/web/src/routes/api/chat.ts`. Supporting routes handle models, settings, providers, sessions, resources, workspace tree/file, and the abort endpoint.

**Optional integrations** -- Neon Postgres mirror (for queryable session history), Daytona sandboxes (for isolated container execution), and Better Auth (for multi-user login).

## Key data flow

```mermaid
sequenceDiagram
    participant Browser
    participant APIRoute as /api/chat
    participant Pi as Pi AgentSessionRuntime
    participant FS as Filesystem

    Browser->>+APIRoute: POST { message, mode, sessionFile }
    APIRoute->>+Pi: resume or create session
    Pi->>FS: read session file
    loop NDJSON stream
        Pi-->>Browser: start, delta, thinking, tool, done events
    end
    APIRoute-->>-Browser: stream complete
    Browser->>Browser: persist sessionFile to localStorage
    Browser->>+APIRoute: on refresh, loadSession(sessionFile)
    APIRoute->>Pi: resume and hydrate transcript
    Pi-->>Browser: ChatMessage[]
```

## Tech stack

| Layer | Technology |
|---|---|
| Frontend framework | TanStack Start (React 19 + Vite + Nitro) |
| UI library | `@workspace/hax-design` (shadcn-style registry) |
| AI engine | `@earendil-works/pi-coding-agent` v0.80.2 |
| Package manager | pnpm 11.1.3 |
| Language | TypeScript 6 |
| Linting | ESLint, Prettier |
| Monorepo tool | Turborepo |
| CI | GitHub Actions (Blacksmith runners) |
