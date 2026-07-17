# Apps overview

Fleet Pi is a monorepo with one deployable application, `apps/web`. There is no second app or mobile target. All user-facing functionality lives in the web app.

## Purpose

The apps directory exists to isolate deployable units from shared packages. In this repository it holds a single TanStack Start application that serves the browser chat UI and the server-side API routes in a single process via Vite + Nitro.

## Directory layout

```
apps/
└── web/                 TanStack Start application (React 19 + TypeScript 6)
    ├── src/
    │   ├── routes/      File-based route tree (TanStack Router)
    │   ├── lib/         Server and client libraries
    │   ├── routeTree.gen.ts  Auto-generated route tree
    │   └── router.tsx   Router configuration
    ├── vitest.config.ts
    └── vercel.json      Vercel deployment config
```

## Key abstractions

| Abstraction | File | Role |
|---|---|---|
| Route tree | `apps/web/src/routes/` | File-based routing; each file declares a route with server handlers or React components |
| Chat API | `apps/web/src/routes/api/chat.ts` | Main NDJSON streaming endpoint |
| Pi integration | `apps/web/src/lib/pi/` | Pi session management, settings bridge, model catalog, plan mode |
| Auth | `apps/web/src/lib/auth/` | Better Auth integration, route guard, session ownership |
| Workspace | `apps/web/src/lib/workspace/` | `agent-workspace/` tree and file API |

## How it works

The web app is a full-stack application served by Nitro (the TanStack Start server). In development, Vite hot-reloads the client and the server restarts on file changes. On Vercel, Nitro builds a serverless output that handles both API requests and static asset serving.

The single entry route `apps/web/src/routes/index.tsx` composes a `ChatWorkspaceShell` component that wires together the chat UI, right-side panel (Pi resources, workspace tree, artifacts), settings dialog, and command palette. Server-only logic (Pi runtime, auth, database) lives in `apps/web/src/lib/` and never reaches the browser bundle.

## Integration points

- **`@workspace/hax-design`** (`packages/hax-design/`) -- All UI components. The app imports components via `@workspace/hax-design/*` and never defines app-local React components.
- **`@workspace/pi-protocol`** (`packages/pi-protocol/`) -- Wire types, Zod schemas, and model patterns shared between client and server.
- **`@earendil-works/pi-coding-agent`** -- The Pi coding agent SDK that provides `AgentSessionRuntime`, `SessionManager`, resource loading, and model registry.
- **Neon Postgres** (optional) -- Session mirroring for multi-user session ownership and queryable history.
- **Daytona sandboxes** (optional) -- Per-user isolated containers for sandboxed tool execution.

## Entry points for modification

| Task | File |
|---|---|
| Add a new page/route | Create a file under `apps/web/src/routes/` |
| Modify the chat UI | Edit components in `packages/hax-design/src/components/fleet-pi/` |
| Add a chat API endpoint | Create a file under `apps/web/src/routes/api/chat/` |
| Modify Pi runtime behavior | Edit files under `apps/web/src/lib/pi/runtime/` |
| Change auth logic | Edit files under `apps/web/src/lib/auth/` |

## Key source files

| File | Purpose |
|---|---|
| `apps/web/src/router.tsx` | Creates the TanStack Router instance with auto-generated route tree |
| `apps/web/src/routes/__root.tsx` | Root layout: HTML shell, CSS import, QueryClientProvider, Toaster |
| `apps/web/src/routes/index.tsx` | Main chat page with `ChatWorkspaceShell` |
| `apps/web/src/routes/login.tsx` | Login/signup page with email and Google OAuth |
| `apps/web/vitest.config.ts` | Vitest test configuration |
| `apps/web/vercel.json` | Vercel deployment settings |

## See also

- [Web application](web/index.md) -- Detailed walkthrough of the web app
- [Chat API](web/chat-api.md) -- The NDJSON streaming protocol and supporting endpoints
- [Pi integration](web/pi-integration.md) -- Server-side Pi runtime management
- [Plan mode](web/plan-mode.md) -- Read-only planning with numbered steps
