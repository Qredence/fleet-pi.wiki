# Architecture

Fleet Pi is a web application with two agent runtimes, a file-backed adaptive workspace, and a set of external services that provide identity, persistence, model access, and isolated execution. This page describes the pieces and how a chat turn moves through them.

## System boundaries

```mermaid
graph LR
    subgraph Client
        UI[React UI]
        Reducer[Chat stream reducer]
    end
    subgraph Worker["Cloudflare Worker (apps/web)"]
        Routes[TanStack Start routes]
        Chat[Chat handlers]
        Workspace[Workspace APIs]
        Settings[Settings and provider APIs]
    end
    subgraph LocalRuntime["Local runtime"]
        Pi[Pi AgentSessionRuntime]
        JSONL[(Pi JSONL)]
        Mirror[(Neon pi_* mirror)]
    end
    subgraph HostedRuntime["Hosted runtime"]
        DO[UserPiDurable]
        DBS[(DO SQLite transcript)]
    end
    subgraph External
        NeonAuth[Neon Managed Auth]
        Gateway[Neon AI Gateway]
        Daytona[Daytona sandbox]
    end
    WorkspaceFiles[(agent-workspace)]
    UI --> Routes
    Reducer --> UI
    Routes --> Chat
    Routes --> Workspace
    Routes --> Settings
    Chat --> Pi
    Chat --> DO
    Pi --> JSONL
    Pi --> Mirror
    Pi --> Gateway
    Pi --> WorkspaceFiles
    DO --> DBS
    DO --> Daytona
    DO --> WorkspaceFiles
    Worker --> NeonAuth
    Settings --> Mirror
```

The normal hosted split is:

- The Worker serves the UI, Settings, catalog APIs, workspace APIs, and the outer `/api/chat` route.
- A hosted turn is executed by the user's Durable Object. The Worker does not keep the transcript.
- Neon stores identity, `pi_user_settings`, encrypted `pi_user_providers`, and a fail-open mirror of sessions and provenance.
- Daytona provides a per-user filesystem and shell when the user supplies a key.

Locally, the same app runs under Vite. Sessions are Pi JSONL files on disk, auth can be local Better Auth or anonymous, and the Neon mirror is optional.

## Request path: a chat turn

1. The browser posts `ChatRequest` JSON to `/api/chat`. The route in `apps/web/src/routes/api/chat.ts` delegates to `postChatHandler` in `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts`.
2. `withAuthenticatedChatRequest` from `apps/web/src/lib/auth/chat-api-auth.ts` resolves the signed-in user when auth is required. The handler then parses `ChatRequestSchema` from `packages/pi-protocol/src/chat-protocol.zod.ts`, strips any client-supplied `userId`/`userEmail`, and replaces them with values from the auth session.
3. `sanitizePii` from `apps/web/src/lib/pii/sanitizer.ts` removes emails and phone numbers from the prompt before logging or forwarding.
4. `enforceChatSessionOwnership` checks that a JSONL session belongs to the caller. Durable ids bypass the database lookup but still require a signed-in user on hosted deployments.
5. On Cloudflare, a non-legacy session goes to `streamHostedAgentTurn`. It resolves the model, loop settings, workspace status, and sandbox status, then forwards the turn to `UserPiDurable` by user id.
6. Otherwise `handleChatTurn` creates or reuses a Pi `AgentSessionRuntime`, attaches the plan-mode extension, prompts the session, normalizes Pi events into `ChatStreamEvent` frames, and syncs the mirror after the turn.
7. The response is `application/x-ndjson`. The browser reducer in `apps/web/src/lib/pi/chat-stream-state.ts` applies each event to the current message state.

Every route is a TanStack Start file route under `apps/web/src/routes/`. The `chat-runtime/handlers/` modules are plain functions that the route files call; there is no separate HTTP dispatcher.

### Hosted turn internals

`UserPiDurable` (`apps/web/src/lib/pi/durable/user-pi-durable.ts`) is one Durable Object per user. It:

- Opens `@earendil-works/pi-durable` SQLite storage.
- Holds a turn gate so only one turn or fork writes at a time.
- Exposes conversation listing, transcript reads, forks, deletion, and an agent turn endpoint.
- Converts durable events into chat messages through `apps/web/src/lib/pi/durable/durable-events.ts`.
- Connects a Daytona sandbox through `apps/web/src/lib/pi/durable/durable-sandbox-port.ts`.
- Records per-conversation tombstones for deletion, because Pi Durable 1.2 has no per-conversation delete.

`streamHostedAgentTurn` is the Worker-side adapter. It forwards the prompt, model, mode, queue behavior, extensions, MCP server list, loop settings, workspace status, and sandbox connection in one JSON body. The code comments call out that BYOK credentials cross this Worker-to-Durable-Object boundary.

### Local runtime internals

`createPiRuntime` in `apps/web/src/lib/pi/server-runtime.ts`:

- Caps live runtimes at 50 (`MAX_CONCURRENT_RUNTIMES`) and disposes idle ones after 600 seconds by default (`FLEET_PI_RUNTIME_TTL_MS`).
- Resolves the workspace root and, when enabled, a Daytona-backed workspace filesystem.
- Builds Pi services with `createSessionServices` from `apps/web/src/lib/pi/server-shared.ts`.
- Opens or creates a JSONL session with `createSessionManager` from `apps/web/src/lib/pi/server-sessions.ts`.
- Applies the active mode and model before prompting.

The Pi session factory (`apps/web/src/lib/pi/runtime/session-factory.ts`) registers the plan-mode extension and returns a `createAgentSessionRuntime` factory. The circuit breaker in `apps/web/src/lib/pi/circuit-breaker.ts` wraps session creation to fail fast during provider or runtime outages.

## Data ownership

| Data | Canonical store | Derived stores |
| --- | --- | --- |
| Hosted transcript | `UserPiDurable` SQLite | Neon `pi_sessions` projection when written |
| Local transcript | Pi JSONL under `.fleet/sessions` | Neon mirror rows, hydration cache |
| Adaptive state | `agent-workspace/` files | Workspace projection (`indexes/`, SQLite or Postgres) |
| User settings | `.pi/settings.json` locally, `pi_user_settings` hosted | Runtime caches, model catalog |
| Provider credentials | Settings/env locally, encrypted `pi_user_providers` hosted | In-memory session provider config |
| Provenance | `pi_runs`, `pi_run_events`, `pi_tool_executions`, `pi_file_mutations` | API responses |

The rule is recorded in [ADR 0001](background--design-decisions): databases are projections, files are canonical. The one hosted exception is the transcript: on Cloudflare the Durable Object is the canonical transcript and Neon is a projection.

The chat Postgres pool is capped at 5 connections. It serves the Worker mirror, session ownership checks, and recovery. It no longer has a Neon Function consumer.

## Mode and tool boundaries

`apps/web/src/lib/pi/mode-context-prompts.ts` defines the tool catalog per mode, and `apps/web/src/lib/pi/plan-mode.ts` installs the extension that enforces it:

- **Plan:** read, read-only bash, grep, find, ls, questionnaire, workspace inspection, web search.
- **Harness:** adds `workspace_write`, `resource_install`, sandbox tools, and web fetch; excludes `edit` and `write`.
- **Agent:** full local tool set, including edits, subagents, experiments, and external fetches.

Bash in Plan and Harness modes is filtered by `evaluatePlanCommand` in `apps/web/src/lib/pi/command-policy.ts`. The policy rejects shell separators, substitutions, redirects, mutating commands, network tools, and unsafe git or package-manager subcommands.

## External services

| Service | Used for | Main integration |
| --- | --- | --- |
| Neon Postgres | Auth tables, settings, BYOK rows, session/provenance mirror | `apps/web/src/lib/db/` |
| Neon Managed Auth | Hosted identity, cookies, Bearer JWTs | `apps/web/src/lib/auth/neon-managed-auth.ts` |
| Neon AI Gateway | Default OpenAI-compatible model access for signed-in users | `apps/web/src/lib/pi/runtime/neon-ai-gateway.ts` |
| Daytona | Per-user sandbox and durable volume | `apps/web/src/lib/daytona/` |
| PostHog | Optional browser product analytics | `apps/web/src/lib/analytics/posthog.ts` |

## Deployment shape

`apps/web/wrangler.jsonc` declares the `fleet-pi-web` Worker, the `USER_PI_DURABLE` binding, SQLite-backed Durable Object storage, and two rate limits (sign-in and chat start). The Worker sets `FLEET_PI_DEPLOYMENT=cloudflare`, which makes `isHostedDeployment()` true.

GitHub Actions deploys the Worker on every `main` push through `.github/workflows/cloudflare.yml`. CircleCI runs the same validation gates and adds an approval-gated production redeploy with rollback; see [Deployment](deployment).

## Key source files

| File | Purpose |
| --- | --- |
| `apps/web/src/server.ts` | Worker entry, rate limits, request scope, Durable Object export |
| `apps/web/src/routes/api/chat.ts` | `POST /api/chat` TanStack Start route |
| `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts` | Auth, validation, ownership, runtime routing, NDJSON |
| `apps/web/src/lib/pi/handle-chat-turn.ts` | Local turn orchestration |
| `apps/web/src/lib/pi/server-runtime.ts` | Runtime cache, TTL, session creation, abort |
| `apps/web/src/lib/pi/durable/user-pi-durable.ts` | Hosted transcript and turn execution |
| `apps/web/src/lib/pi/durable/hosted-agent-turn.ts` | Worker-to-DO adapter |
| `apps/web/src/lib/db/chat-postgres-schema.ts` | Postgres schema and RLS baseline |
| `apps/web/src/lib/workspace/workspace-contract.ts` | Durable workspace contract |
| `apps/web/wrangler.jsonc` | Worker bindings, Durable Object, rate limits |

## Related pages

- [Chat API](apps--web--chat-api) for endpoint details and event types.
- [Pi integration](apps--web--pi-integration) for session and model internals.
- [Durable agent runtime](systems--durable-agent-runtime) for Durable Object behavior.
- [Session persistence](systems--session-persistence) for mirror and recovery.
- [Deployment](deployment) for the Cloudflare and Neon setup.
