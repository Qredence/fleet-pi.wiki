# Systems

Active contributors: Zachary Bensalem

Fleet Pi is assembled from a small set of internal machinery. Each system below has a narrow owner file set and a stable seam into the rest of the app. This page is the map: read it to decide which subsystem to open before changing behavior.

## Chat runtime

One of the two execution paths, the local JSONL path. `handleChatTurn` (in `apps/web/src/lib/pi/handle-chat-turn.ts`) owns one turn: sanitize the prompt, obtain a runtime from `createPiRuntime`, subscribe to Pi session events, normalize them into `ChatStreamEvent` frames, and finish with a terminal `done` frame. `apps/web/src/lib/pi/server-runtime.ts` caches live `AgentSessionRuntime` records with a TTL and a concurrency cap, while `apps/web/src/lib/pi/server-chat-stream.ts` keeps the per-turn `AssistantTurnState`. Requests enter through TanStack Start file routes under `apps/web/src/routes/api/`, which call plain handler functions in `apps/web/src/lib/pi/chat-runtime/handlers/` with no router layer between them. See [Chat runtime](systems--chat-runtime).

## Durable agent runtime

The hosted path. Each signed-in user gets one `UserPiDurable` Durable Object backed by SQLite. It owns the transcript, the Pi Durable harness, a per-turn gate, steering and follow-up queues, fork, and tombstone deletion. `apps/web/src/lib/pi/durable/hosted-agent-turn.ts` forwards a Worker request into the object. See [Durable agent runtime](systems--durable-agent-runtime).

## Session persistence

Pi JSONL remains the canonical local transcript under `.fleet/sessions`; Neon mirrors it as a projection for listing and recovery, and hosted sessions store their transcript in the Durable Object instead. Path containment, ownership probes, recovery after cold starts, tombstones, and purge windows all live here. See [Session persistence](systems--session-persistence).

## Workspace system

`agent-workspace/` is the agent's durable home. `workspace-contract.ts` defines sections and kinds, `bootstrap-agent-workspace.ts` seeds missing stubs without overwriting user files, `workspace-fs.ts` abstracts local versus Daytona filesystems, and `server.ts` implements the tree, file, item, and search operations behind `/api/workspace/*`. The semantic index and its SQLite/Postgres projections sit alongside it. See [Workspace system](systems--workspace-system).

## Auth and tenancy

Deployed requests authenticate through Neon Managed Auth; local development uses Better Auth or an explicit anonymous mode. `auth-mode.ts` is client-safe, `chat-api-auth.ts` gates server routes, JWT verification lives in `jwt-verify.ts`, and BYOK encryption in `crypto.ts`. Postgres `pi_*` tables enforce `FORCE ROW LEVEL SECURITY` under the `fleet_pi_app` role. See [Auth and tenancy](systems--auth-and-tenancy).

## Sandboxing

Optional per-user Daytona sandboxes provide a real filesystem and shell. The volume `fleet-pi-ws-{userId}` mounts at `/home/daytona/agent-workspace`; the web adapter is `.pi/extensions/daytona-sandbox.ts`; sandbox warm-up is cached and never blocks a chat stream. Hosted sandboxes require the user's own Daytona key. See [Sandboxing](systems--sandboxing).

## Pi extensions

Extensions attach tools and hooks to the Pi event bus. Fleet ships built-ins under `.pi/extensions/`, vendored `filechanges` and `subagents` bundles, workspace skills, and npm packages listed in `.pi/settings.json`. Chat-installed resources land under `agent-workspace/pi/` and pass through a staged, enabled, reload-required lifecycle. See [Pi extensions](systems--extensions).

## Provider and model catalog

Pi's `ModelRegistry` and `SettingsManager` are the source of truth. Fleet layers a provider catalog, native custom providers (`custom+<slug>`), named OpenAI Chat Completions instances, the reserved OCC slot, and a Neon AI Gateway fallback for authenticated deploys without BYOK. `enabledModels` patterns decide what the composer may offer. See [Provider and model catalog](systems--provider-model-catalog).

## Provenance

Every run is recorded with ordered events, tool executions, and file mutations, keyed by run id and canonical paths. The recorder lives in `apps/web/src/lib/pi/run-provenance.ts`; persistence and queries live under `apps/web/src/lib/db/workspace-provenance.ts` and `/api/chat/provenance`. See [Provenance](systems--provenance).

## Cross-cutting seams

- `@workspace/pi-protocol` owns wire types and Zod schemas; server code never imports UI components.
- `@workspace/hax-design` owns all UI; routes compose exports only.
- Hosted behavior fails closed: `isHostedDeployment()` gates auth, mirror ownership, org-key scrubbing, and BYOK-only sandboxes.
- Runtime state is bounded: 50 concurrent runtimes, 600-second TTL, capped session maps.

Related: [Architecture](overview--architecture), [Pi integration](apps--web--pi-integration), [Glossary](overview--glossary).
