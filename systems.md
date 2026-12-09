# Systems

Active contributors: Zachary Bensalem

Fleet Pi is built from a small set of cooperating subsystems: two agent runtimes that share one wire contract, one persistence story with a derived mirror, one file-backed workspace, and a set of policy layers that decide what an agent may touch. This page indexes them and explains which one owns which decision.

## Purpose

Use this page to find the subsystem responsible for a behavior before changing it. Each section below links to a page that documents the actual modules, functions, and data shapes. Cross-cutting guidance lives in [Architecture](overview--architecture) and [Patterns and conventions](how-to-contribute--patterns-and-conventions); vocabulary lives in [Glossary](overview--glossary).

The three rules that shape every subsystem:

1. **Transcript ownership follows the deployment.** Local and legacy sessions are Pi JSONL files under a session directory. Hosted conversations use `durable:` ids and live in the user's `UserPiDurable` Durable Object. The Neon mirror is derived data and never a second canonical transcript.
2. **Adaptive state is always files.** `agent-workspace/` is canonical whether it sits on local disk, on a Daytona volume at `/home/daytona/agent-workspace`, or in the Durable Object workspace store (`apps/web/src/lib/pi/durable/do-workspace-store.ts`) when no Daytona key resolves.
3. **Derived state fails open, authorization fails closed.** Mirror and provenance writes log and continue. Session ownership, row-level security, and sandbox path bounds reject on doubt.

## Component map

```mermaid
graph TD
    Route["/api/chat route"] --> Chat["Chat runtime"]
    Route --> Durable["Durable agent runtime"]
    Chat --> Persist["Session persistence"]
    Durable --> Persist
    Chat --> Catalog["Provider and model catalog"]
    Durable --> Catalog
    Chat --> Sandbox["Sandboxing"]
    Durable --> Sandbox
    Chat --> Workspace["Workspace system"]
    Durable --> Store["Workspace store and seeding"]
    Store --> Workspace
    Chat --> Provenance["Provenance"]
    Persist --> Provenance
    Chat --> Extensions["Extensions"]
    Auth["Auth and tenancy"] --> Route
    Auth --> Persist
```

## Subsystems

| Subsystem | Page | Owns |
| --- | --- | --- |
| Chat runtime | [Chat runtime](systems--chat-runtime) | Local turn orchestration, live `AgentSessionRuntime` cache and TTL, event translation to `ChatStreamEvent`, follow-up queueing, abort |
| Durable agent runtime | [Durable agent runtime](systems--durable-agent-runtime) | `UserPiDurable` Durable Object lifecycle, pi-durable Harness, hosted tool policy, sandbox port, hosted model resolution, tombstones |
| Session persistence | [Session persistence](systems--session-persistence) | Pi JSONL sessions, session directory resolution, Neon `pi_*` mirror writes and reads, ownership probes, recovery after isolate restart, RLS |
| Workspace system | [Workspace system](systems--workspace-system) | `agent-workspace/` contract, bootstrap, tree/file/search APIs, mutation tiers |
| Workspace store and seeding | [Workspace store and seeding](systems--workspace-store-and-seeding) | Seed template bundling, Durable Object text workspace, store-to-volume handover |
| Auth and tenancy | [Auth and tenancy](systems--auth-and-tenancy) | Neon Managed Auth and Better Auth selection, JWT verification, CSRF, BYOK encryption, trust zones |
| Sandboxing | [Sandboxing](systems--sandboxing) | Per-user Daytona sandbox, volume naming, sandbox path bounds, file and shell adapters |
| Extensions | [Extensions](systems--extensions) | `.pi/extensions/`, workspace-installed Pi resources, staged versus active lifecycle |
| Provider and model catalog | [Provider and model catalog](systems--provider-model-catalog) | Provider ids, BYOK storage, custom providers, model discovery, Gateway-backed OCC slot |
| Provenance | [Provenance](systems--provenance) | Run, event, tool-call, and file-mutation records; canonical path normalization; provenance read API |

## How the pieces connect

A chat request enters through `apps/web/src/routes/api/chat.ts`, whose only job is to call `postChatHandler` in `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts`. That handler authenticates, parses the Zod `ChatRequest`, sanitizes PII, enforces session ownership, and then chooses a runtime:

- Hosted Cloudflare deploys with a non-legacy session go to `streamHostedAgentTurn` in `apps/web/src/lib/pi/durable/hosted-agent-turn.ts`, which resolves the model, loop settings, extensions, MCP servers, and sandbox status, then forwards a JSON body to the user's Durable Object stub at `/agent`.
- Everything else goes to `handleChatTurn` in `apps/web/src/lib/pi/handle-chat-turn.ts`, which creates or reuses a Pi `AgentSessionRuntime` through `createPiRuntime` in `apps/web/src/lib/pi/server-runtime.ts`.

Both paths emit the same NDJSON stream of `ChatStreamEvent` values defined in `packages/pi-protocol/src/chat-protocol.ts`, so the browser reducer in `apps/web/src/lib/pi/chat-stream-state.ts` does not branch on deployment. That single contract is the main integration seam between the two runtimes.

Persistence sits underneath both. The local path writes Pi JSONL files and optionally mirrors them to Neon after a turn settles. The hosted path writes the transcript inside Durable Object SQLite and does not mirror the transcript at all. Provenance wraps the local streaming generator: `createRunProvenanceRecorder` is created per request in `post-chat.ts` and records each event as `handleChatTurn` yields it. Hosted turns have no equivalent recorder.

Workspace and sandbox are adjacent, not nested. The local runtime injects a `WorkspaceFS` into `AppRuntimeContext` when a user sandbox is warm; otherwise it operates on the repository's `agent-workspace/` directory. The hosted runtime hands the Durable Object a `HostedSandboxPort`, which is either a Daytona volume adapter (`apps/web/src/lib/pi/durable/durable-sandbox-port.ts`) or the Durable Object workspace store. Both implement the same four methods (`read`, `write`, `exec`, optional `list`), which is why tool implementations in `apps/web/src/lib/pi/durable/hosted-harness.ts` are deployment-agnostic.

## Shared contracts

| Contract | Defined in | Consumed by |
| --- | --- | --- |
| `ChatRequest`, `ChatStreamEvent`, `ChatMode`, `ChatWorkspaceStatus` | `packages/pi-protocol/src/chat-protocol.ts` | Route handlers, both runtimes, browser reducer |
| `ChatMessage`, `ChatToolPart` | `packages/pi-protocol/src/chat-types.ts` | Stream finalization, UI rendering |
| Zod request schemas | `packages/pi-protocol/src/chat-protocol.zod.ts` | `post-chat.ts`, `session-request.ts`, question route |
| `AppRuntimeContext` | `apps/web/src/lib/app-runtime.ts` | Chat runtime, workspace APIs, provenance |
| Mutation tiers | `apps/web/src/lib/pi/mutation-tier.ts` | Local tool policy, hosted tool policy, workspace writes |
| `HostedSandboxPort` | `apps/web/src/lib/pi/durable/hosted-sandbox-env.ts` | Daytona adapter, Durable Object store, hosted tools |
| `ProvenanceSink` | `apps/web/src/lib/db/provenance-sink.ts` | Run recorder, SQLite projection, Postgres mirror |

## Integration points

- **Route to runtime.** `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts` is the only place that chooses between `streamHostedAgentTurn` and `handleChatTurn`. Add deployment branching there, not in the runtimes.
- **Runtime to persistence.** `apps/web/src/lib/pi/server-runtime.ts` calls `createSessionManager` from `apps/web/src/lib/pi/server-sessions.ts`; mirror sync happens in `handle-chat-turn.ts` after `waitForIdle()`.
- **Runtime to policy.** Mode tool sets come from `apps/web/src/lib/pi/plan-mode.ts` (`CHAT_TOOL_ALLOWLIST`, `applyPlanMode`); hosted mode filtering comes from `apps/web/src/lib/pi/durable/hosted-tool-registry.ts`.
- **Runtime to sandbox.** `resolveDaytonaWorkspaceForUser` in `server-runtime.ts` mutates `AppRuntimeContext`; `readHostedSandboxStatus` in `apps/web/src/lib/pi/durable/durable-sandbox.ts` decides whether the Durable Object receives a sandbox connection at all.
- **Provenance to projection.** `openWorkspaceProvenance` in `apps/web/src/lib/db/workspace-provenance.ts` opens the same SQLite file as the workspace projection, so provenance tables live beside projection tables.

## Entry points for modification

| Task | Start here |
| --- | --- |
| Change what a local turn does | `apps/web/src/lib/pi/handle-chat-turn.ts` |
| Change runtime reuse, TTL, or eviction | `apps/web/src/lib/pi/server-runtime.ts`, `apps/web/src/lib/pi/runtime/active-sessions.ts` |
| Change a streamed event shape or ordering | `apps/web/src/lib/pi/server-chat-stream.ts`, then `packages/pi-protocol/src/chat-protocol.ts` and its Zod schema |
| Change hosted turn behavior | `apps/web/src/lib/pi/durable/user-pi-durable.ts`, `apps/web/src/lib/pi/durable/hosted-harness.ts` |
| Change hosted tool permissions | `apps/web/src/lib/pi/durable/hosted-tool-registry.ts` |
| Change mirror columns or queries | `apps/web/src/lib/db/chat-postgres-schema.ts`, then a new file registered in `apps/web/src/lib/db/chat-migrations.ts` |
| Change row-level security | `apps/web/src/lib/db/chat-postgres-force-rls.ts`, `chat-postgres-rls-strict.ts`, `chat-postgres-jwt-user-policies.ts` |
| Change provenance capture | `apps/web/src/lib/pi/run-provenance.ts` |

Any schema change requires `pnpm chat:migrate` afterwards. Any change to `packages/pi-protocol` schemas requires `pnpm generate:openapi`. Both are listed in `AGENTS.md`.

## Key source files

| File | Role |
| --- | --- |
| `apps/web/src/lib/pi/handle-chat-turn.ts` | Local turn generator |
| `apps/web/src/lib/pi/server-runtime.ts` | Runtime cache, TTL, reuse, eviction |
| `apps/web/src/lib/pi/server-chat-stream.ts` | Pi event to `ChatStreamEvent` translation |
| `apps/web/src/lib/pi/server.ts` | Route-facing barrel |
| `apps/web/src/lib/pi/durable/user-pi-durable.ts` | Hosted Durable Object class |
| `apps/web/src/lib/pi/durable/hosted-harness.ts` | pi-durable Harness, hosted tools, conversation operations |
| `apps/web/src/lib/pi/server-sessions.ts` | Session creation, hydration, recovery handoff |
| `apps/web/src/lib/db/pi-session-mirror.ts` | Mirror sync entry point |
| `apps/web/src/lib/db/chat-migrations.ts` | Ordered migration runner |
| `apps/web/src/lib/pi/run-provenance.ts` | Provenance recorder |

Related pages: [Architecture](overview--architecture) · [Web app](apps--web) · [Session and run](primitives--session-and-run) · [Transcript and events](primitives--transcript-and-events) · [API endpoints](api)
