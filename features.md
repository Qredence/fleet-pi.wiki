# Features overview

Fleet Pi is a browser-based coding-agent workspace. Its features form a layered system around the Pi AI coding agent runtime: a streaming chat surface, read-only plan mode for safe exploration, per-user Daytona sandboxes for isolated execution, a durable agent workspace for memory and artifacts, generative UI via OpenUI, and a hot-reloadable Pi runtime integration.

## Features at a glance

| Feature | Purpose | Key entry point |
|---|---|---|
| [Chat](features--chat) | Streaming NDJSON chat with session persistence, follow-up queuing, abort, and memory recall | `apps/web/src/lib/pi/use-pi-chat.ts` |
| [Plan mode](features--plan-mode) | Read-only exploration with structured numbered plans, question/answer flow, and execute/refine/stay decisions | `apps/web/src/lib/pi/plan-mode.ts` |
| [Daytona sandbox](features--daytona-sandbox) | Per-user isolated containers with durable volumes, BYOK credentials, and secret syncing | `apps/web/src/lib/daytona/user-sandbox.ts` |
| [Agent workspace](features--agent-workspace) | Durable `agent-workspace/` directory for memory, plans, artifacts, skills, and health-monitored bootstrap | `apps/web/src/lib/workspace/bootstrap-agent-workspace.ts` |
| [OpenUI](features--openui) | Inline generative UI that renders Pi-emitted OpenUI-Lang programs as interactive React components | `packages/hax-design/src/components/openui/openui-renderer.tsx` |
| [Pi runtime](features--pi-runtime) | Integration layer creating, configuring, and hot-reloading Pi sessions with model, resource, and provider management | `apps/web/src/lib/pi/runtime/session-factory.ts` |

## Architecture overview

The features share a common architecture:

- **Chat** is the primary user surface. It communicates with the server via newline-delimited JSON (NDJSON) over HTTP POST to `/api/chat`. The server owns Pi session lifecycle through `AgentSessionRuntime` instances held in memory with a configurable TTL.
- **Plan mode** injects Pi extensions that intercept tool calls and context messages. It is a server-side feature; the browser only sends a `mode: "plan"` flag.
- **Daytona sandboxes** are provisioned per user on demand. The sandbox mounts a durable volume at `/home/daytona/agent-workspace` and receives provider credentials through environment variables, `auth.json`, or Daytona org Secrets with egress host allowlisting.
- **Agent workspace** is a contract-driven directory tree under `agent-workspace/`. The bootstrap process creates it on first access and reports health diagnostics.
- **OpenUI** is a client-side renderer in `@workspace/hax-design`. Pi emits `openui` fenced blocks; the chat client segments them and passes content to `@openuidev/react-lang`'s `Renderer`.
- **Pi runtime** is a server-side integration that wraps `@earendil-works/pi-coding-agent` to create session services, manage model selection, and hot-reload settings and provider credentials without restarting sessions.

## Cross-cutting concerns

- **Mode system**: The browser can switch between `agent`, `plan`, and `harness` modes. Each mode activates different tool allowlists and Pi context prompts.
- **Authentication**: On Vercel, Better Auth protects session-scoped chat endpoints. Local development keeps anonymous chat on non-mutating routes.
- **Session persistence**: Pi sessions are JSONL files on disk. When `FLEET_PI_CHAT_DATABASE_URL` is set, sessions are mirrored to Neon Postgres.
- **Settings**: Project settings live in `.pi/settings.json` and control model defaults, enabled models, tool enablement, compaction, retry, resource paths, and skill commands. Settings saves hot-reload active Pi runtimes.
- **Credentials**: Provider API keys originate from environment variables (local), user-scoped encrypted Postgres rows (Vercel), or both (local with DB override). Daytona sandbox secrets use the Daytona org Secrets API when available, falling back to plaintext.
