# Fleet Pi overview

Fleet Pi is a self-hosted agent workspace that runs the Pi coding agent behind a browser chat UI. It ships as a working monorepo: a TanStack Start app on Cloudflare Workers, a shared UI package, a wire-protocol package, and a durable `agent-workspace/` that the agent can read and improve.

The system is built for people who want to bring their own model keys and their own sandbox, keep every durable change reviewable in Git, and let the agent accumulate skills, plans, memory, and artifacts between sessions.

## What it does

Fleet Pi gives you a chat surface for a coding agent that operates on a project:

- **Agent mode** exposes read, write, edit, bash, web access, workspace tools, and approved Pi extensions.
- **Plan mode** is read-only. It explores, asks clarifying questions, and produces a numbered plan with Execute / Refine / Stay choices.
- **Harness mode** is for improving the agent workspace itself. It can write inside `agent-workspace/` and install Pi resources, but it does not get general repository write tools.

Chat turns stream as newline-delimited JSON. The browser renders text, thinking, tool cards, plan cards, questions, queue state, compaction, retries, and a final canonical message. Sessions survive page reloads.

## Two chat runtimes

Fleet Pi has two server paths, both reached through `POST /api/chat` in `apps/web/src/routes/api/chat.ts`:

1. **Local JSONL runtime.** `apps/web/src/lib/pi/handle-chat-turn.ts` drives a Pi `AgentSessionRuntime` and persists the transcript as a Pi JSONL session file. This path is used in local development and for sessions whose ids are not `durable:`.
2. **Hosted durable runtime.** On Cloudflare, a new session is forwarded by `apps/web/src/lib/pi/durable/hosted-agent-turn.ts` to the signed-in user's `UserPiDurable` Durable Object. The object's SQLite storage is the canonical transcript. Neon keeps auth, settings, BYOK providers, and an optional projection.

There is no third runtime. The Neon Function entry point and its `chat-runtime/router.ts` dispatcher were removed; every request now enters through TanStack Start routes.

The routing decision lives in `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts`. Local anonymous use is supported when no Neon Auth URL is configured and the app is not running as a hosted deployment.

## Core ideas

**The workspace is the durable layer.** `agent-workspace/` holds memory, plans, skills, evals, artifacts, scratch space, system policy, and workspace-installed Pi resources. The contract is executable in `apps/web/src/lib/workspace/workspace-contract.ts`; the directory is seeded by `apps/web/src/lib/workspace/bootstrap-agent-workspace.ts` without overwriting user files.

**Databases are projections.** The Neon `pi_*` tables mirror sessions, runs, tool executions, and file mutations for querying and recovery. They do not replace JSONL transcripts locally or the Durable Object transcript on Cloudflare. `agent-workspace/indexes/` is similarly non-canonical.

**Credentials stay with the user.** Local runs can use provider environment variables. Hosted runs use the signed-in user's encrypted BYOK rows in `pi_user_providers`, or the platform Neon AI Gateway for the OpenAI-compatible default slot. Org model keys are scrubbed on Workers.

**Sandboxes are per user.** When a user adds a Daytona key, Fleet Pi gives them a durable sandbox and a volume mounted at `/home/daytona/agent-workspace`. Without one, hosted chat still works, but file and shell tools are unavailable.

## Architecture at a glance

```mermaid
graph TD
    Browser[Browser: React 19 + TanStack Router] --> Worker[Cloudflare Worker / TanStack Start]
    Worker --> ChatRoute[/api/chat/]
    Worker --> WorkspaceAPI[/api/workspace/*/]
    Worker --> AuthAPI[/api/auth/*/]
    ChatRoute --> PostChat[post-chat handler]
    PostChat -->|durable session| HostedTurn[streamHostedAgentTurn]
    HostedTurn --> DO[UserPiDurable Durable Object]
    DO --> SandboxPort[Daytona sandbox port]
    PostChat -->|local JSONL| HandleTurn[handleChatTurn]
    HandleTurn --> Runtime[Pi AgentSessionRuntime]
    Runtime --> JSONL[Pi JSONL session file]
    Runtime --> Providers[Provider registry / Neon AI Gateway]
    Runtime --> Workspace[agent-workspace]
    WorkspaceAPI --> Workspace
    AuthAPI --> NeonAuth[Neon Managed Auth]
    PostChat --> Postgres[(Neon Postgres projection)]
    DO --> Postgres
    SandboxPort --> Daytona[Per-user Daytona sandbox]
```

The Worker entry is `apps/web/src/server.ts`. It applies named rate limits, binds request-scoped environment state, and exports `UserPiDurable`.

## Repository map

| Path | Role |
| --- | --- |
| `apps/web` | TanStack Start application, routes, chat runtime, database, auth, sandbox, workspace |
| `packages/hax-design` | The only UI source: shell, chat components, OpenUI renderer, primitives, styles |
| `packages/pi-protocol` | Browser-safe wire types, Zod schemas, provider catalog, model patterns, OpenUI prompt |
| `.pi` | Pi settings bridge, built-in extensions, committed skills, vendored extensions |
| `agent-workspace` | Canonical durable adaptive state and workspace-installed Pi resources |
| `docs` | Human documentation, generated references, ADRs, runbooks, the previous wiki |
| `scripts` | Docs generation, readiness checks, migrations, and repair tooling |

Three workspaces are declared in `pnpm-workspace.yaml`: `apps/web`, `packages/hax-design`, and `packages/pi-protocol`. Everything else is a single-package workspace at the repository root. Tooling runs through `vp` (Vite+): `pnpm lint` is Oxlint, `pnpm format` is Oxfmt, and both policies live in the root `vite.config.ts`.

## Where to go next

- [Architecture](overview--architecture) explains the runtime boundaries and request paths.
- [Getting started](overview--getting-started) covers install, providers, and smoke checks.
- [Glossary](overview--glossary) defines the project vocabulary.
- [Chat](features--chat) describes the user-facing conversation flow.
- [Web app](apps--web) maps the application code.
- [Deployment](deployment) covers Cloudflare, Neon, and the release gate.
- [Security](security) covers auth, tenancy, and credential isolation.

---

_Generated by [Factory](https://factory.ai)_
