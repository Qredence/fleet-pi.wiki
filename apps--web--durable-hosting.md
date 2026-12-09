# Durable hosting

Active contributors: Zachary Bensalem

On Cloudflare, a new conversation is a `durable:<id>` session whose transcript lives in the signed-in user's `UserPiDurable` Durable Object. The Worker keeps the HTTP surface, Settings, and catalogs; the object keeps the conversation, the `@earendil-works/pi-durable` Harness, and, without a Daytona key, a small text-only workspace.

## Purpose

Local and legacy sessions are Pi JSONL files on a disk a Worker does not have. Hosted sessions need a transcript that survives isolate restarts, a harness that owns tool execution, and a deletion path that removes user data. `apps/web/src/lib/pi/durable/` supplies all three behind a `durable:` id.

## Directory layout

```
apps/web/src/lib/pi/durable/
├── user-pi-durable.ts          UserPiDurable Durable Object class
├── user-pi-durable.worker.ts   Worker entry for the Workers test runtime
├── durable-namespace.ts        Binding lookup from request scope
├── durable-binding.ts          userPiDurableName, userPiDurableStub
├── durable-session.ts          durable: ids, isLegacyChatSession
├── hosted-agent-turn.ts        Worker-side forwarder, list, fork, erase
├── hosted-harness.ts           pi-durable Harness, tools, turn driver
├── hosted-tool-registry.ts     Per-mode gating and workspace guards
├── hosted-workspace-context.ts Prompt sections from the volume
├── hosted-sandbox.ts           Daytona adapter over HostedSandboxPort
├── hosted-sandbox-env.ts       ExecutionEnv over a HostedSandboxPort
├── durable-sandbox.ts          readHostedSandboxStatus
├── durable-sandbox-port.ts     openDaytonaSandboxPort
├── durable-model.ts            createDurableModels
├── durable-model-resolve.ts    resolveDurableAgentModel
├── durable-loop-settings.ts    Loop settings, hostedHarnessKey
├── durable-mcp.ts              HTTPS-only MCP validation
├── hosted-extensions.ts        Re-export of selectHostedExtensions
├── durable-events.ts           ConversationView to ChatStreamEvent
├── do-workspace-store.ts       Text-only workspace in DO SQLite
├── durable-workspace-fs.ts     WorkspaceFS over the DO store
├── seed-template-bundle.ts     Bundled templates/agent-workspace
├── cloudflare-workers.d.ts     Local cloudflare:workers typings
└── cloudflare-workers-node-stub.ts  Node stand-in for that import
```

## Key abstractions

| Abstraction | File | What it does |
| --- | --- | --- |
| `UserPiDurable` | `apps/web/src/lib/pi/durable/user-pi-durable.ts` | Routes `/agent`, `/agent/abort`, `/sessions`, `/session`, `/fork`, `/data`, `/workspace/fs` |
| `userPiDurableName` | `apps/web/src/lib/pi/durable/durable-binding.ts` | Object name is the user id; rejects empty or over 1024 UTF-8 bytes |
| `streamHostedAgentTurn` | `apps/web/src/lib/pi/durable/hosted-agent-turn.ts` | Resolves model and sandbox, then `stub.fetch("/agent")` |
| `openHostedHarness` / `runAgentTurn` | `apps/web/src/lib/pi/durable/hosted-harness.ts` | Opens the harness and drives one turn against it |
| `HostedToolMode` / `hostedToolAllowed` | `apps/web/src/lib/pi/durable/hosted-tool-registry.ts` | `sandbox`, `workspace` (file tools only), `model-only`; per-mode gating mirroring Plan mode |
| `HostedSandboxPort` | `apps/web/src/lib/pi/durable/hosted-sandbox-env.ts` | `read`, `write`, `exec`, optional `list` |
| `createDurableModels` / `resolveDurableAgentModel` | `apps/web/src/lib/pi/durable/durable-model.ts`, `durable-model-resolve.ts` | One-model pi-ai registry with a captured key; selection and OCC fallback |
| `DoWorkspaceStore` | `apps/web/src/lib/pi/durable/do-workspace-store.ts` | Text-only workspace with write allowlists and size caps |
| `eventsFromConversationView` | `apps/web/src/lib/pi/durable/durable-events.ts` | Diffs a conversation view into stream events |

## How it works

```mermaid
graph TD
    Browser["Browser NDJSON"] --> Worker["postChatHandler"]
    Worker --> Forward["streamHostedAgentTurn"]
    Forward --> Settings[("Neon: pi_user_settings, pi_user_providers")]
    Forward --> Stub["USER_PI_DURABLE.getByName(userId)"]
    Stub --> DO["UserPiDurable"]
    DO --> SQL[("DO SQLite transcript")]
    DO --> Harness["pi-durable Harness"]
    Harness --> Registry["Tools: read, search, write, edit, bash, codemode, MCP"]
    Registry --> Port{"HostedSandboxPort"}
    Port -->|sandbox creds present| Daytona["Daytona volume"]
    Port -->|no Daytona key| Store[("DO workspace store")]
```

### Object naming

One object per user id, and the name is the id itself. `userPiDurableName` rejects an empty id and any id over 1024 bytes, then `userPiDurableStub` calls `namespace.getByName(userId)`. Every read, write, fork, and erase for that user lands in the same object, so no cross-user lookup is possible without the id. `readDurableNamespace` reads `USER_PI_DURABLE` through `readBoundWorkerEnv()` from `apps/web/src/lib/runtime/request-scope.ts`, and returns `undefined` off Workers.

### Request path

`streamHostedAgentTurn` does the Worker-side preparation: read the namespace (missing means `503 {"message":"Hosted agent runtime is unavailable."}`), resolve the model via `resolveDurableAgentModel` (no result means `400 {"message":"Choose a model in Settings."}`), read sandbox status via `readHostedSandboxStatus` and project settings via `loadUserProjectSettings`, then `stub.fetch` at `https://user-pi-durable/agent` with `signal`. The body carries `prompt`, `create`, `conversationId`, `model`, `workspace`, and, when present, `mode`, `whenBusy`, `loop`, `extensions`, `codemode`, `mcpServers`, and `sandbox` (only when the sandbox is ready and has an `apiKey` and `sandboxId`).

**Worker to DO trust zone.** The BYOK model config (`apiKey`) and the Daytona sandbox credentials (`apiKey`, `sandboxId`, `apiUrl`, `target`) cross into the Durable Object inside that JSON body. A comment in `hosted-agent-turn.ts` records the intent to resolve credentials inside the DO from Neon later instead of forwarding plaintext keys. Until then treat the DO request body as secret material: do not log it, and keep new credential fields on a key name redacted by `apps/web/src/lib/logger.ts`.

### Durable Object surface

`UserPiDurable` extends `DurableObject` from `cloudflare:workers`, declared locally in `apps/web/src/lib/pi/durable/cloudflare-workers.d.ts` so the DOM+Node tsconfig does not need `@cloudflare/workers-types`. The constructor runs `blockConcurrencyWhile` to open and seed the workspace store, then open the harness in `sandbox` mode.

| Method and path | Behavior |
| --- | --- |
| `POST /agent` | Start or steer a turn; concurrent requests return 409 unless a same-conversation steer or follow-up |
| `POST /agent/abort` | Abort the in-flight turn's `AbortController` |
| `GET /sessions`, `GET /session?id=` | List conversations minus tombstoned ids; read one as `ChatMessage[]`, 404 on tombstone or missing |
| `DELETE /session?id=`, `DELETE /data` | Tombstone one conversation; or abort, `ctx.storage.deleteAll()`, re-seed |
| `POST /fork`, `POST /workspace/fs` | Fork (404 missing, 400 empty); Workspace panel file operations against the DO store |

A turn is gated by a `TurnClaim` reserved before the first await, so a fork cannot pass the idle check while the body is still being read. The claim holds the conversation id, the abort controller, and a `settled` promise. Once the NDJSON stream is returned, `handedOff` is true and the stream releases the gate in its own `finally` after `controller.close()`; if the response never hands off, `#startAgentTurn` releases it instead.

### Harness reuse

The harness is per object, not per conversation. `#ensureHarness` reuses the open harness only when the tool mode, the model config, `hostedHarnessKey`, and the sandbox port all match. The model comparison (`sameDurableModelConfig`) covers provider, modelId, apiKey, baseUrl, and api; the key is built from `loop`, `extensions`, `codemode`, and `mcpServers`.

On a turn, `runAgentTurn` either creates a conversation with `ownership: { kind: "ownerless" }` and the turn's model, or opens the existing `conversationId`, then calls `conversation.configure({ tools, model })` so a resumed conversation switches to this turn's model and mode. It reads `viewState`, subscribes to updates, submits, and waits while honoring the abort signal. `createDurableModels` rebuilds the one-model registry with the key captured at open time, so a rotated key forces a reopen; gateway hosts (`*.neon.tech`) get `max_tokens` 25000, other endpoints 32000.

### Events and tools

`eventsFromConversationView` diffs each new `ConversationView` against a `DurableViewDiff` (text per entry key, tool snapshots, live text, compaction key) and emits `delta`, `tool`, and `compaction` frames. The first view only baselines entry ids. A new user entry flushes the queue with `{type:"queue", steering:[], followUp:[]}`. The turn closes with `done` carrying accumulated text and tool parts, or with `stopReason: "aborted"` on `AbortError`.

`sandboxTools` defines `read`, `search`, `write`, `edit`, and `bash` against the execution env, gated by `hostedPathBlock` (the path must resolve inside `/home/daytona/agent-workspace`) and `hostedBashBlock` (Plan-mode command policy plus workspace guards). `optionalTools` adds `workspace_status`, `codemode`, and one stub tool per validated HTTPS MCP server. `toolsForChatMode` filters: `model-only` gets nothing, `workspace` keeps only the four file tools, `sandbox` keeps everything the chat mode allows. Harness-mode writes into protected paths need `confirm: true`.

Bundled hosted extensions are fixed by `selectHostedExtensions` in `packages/pi-protocol/src/hosted-resources.ts`: `hosted-sandbox`, `workspace-context`, `workspace-status`. Volume JavaScript is never evaluated.

### Workspace without a Daytona key

Without a sandbox the turn runs in `workspace` mode against the DO store. It is text-only, capped at 64 KiB per file, 2 MiB total, 500 files, 500 directories, and 1024 bytes per path. Writes are limited to `AGENTS.md`, `README.md`, and the directories `artifacts/`, `evals/`, `instructions/`, `memory/`, `pi/prompts/`, `pi/skills/`, `plans/`, `scratch/`, `system/`. `exec` always returns the "shell needs a Daytona sandbox" message. When a sandbox connection later appears, `#syncWorkspaceStore` copies store files onto the volume without blocking the turn and without overwriting differing files, which land under `.fleet/do-import/`.

`bundledSeedTemplate()` (`apps/web/src/lib/pi/durable/seed-template-bundle.ts`) inlines `templates/agent-workspace/**/*.{md,json}` and `.gitkeep` directory markers at build time through eager `?raw` globs, and requires a numeric `version` in `template.json`. A seed failure is logged and never blocks chat.

### Tombstones and account erasure

Pi Durable 1.2 has no per-conversation delete, and `ctx.storage.deleteAll()` is all-or-nothing. Deleting one hosted session records a tombstone: `#deleteSession` aborts any in-flight turn for that conversation, verifies it exists, and appends its id to the `fleet-pi:deleted-conversations` list in DO KV. Every read path checks that list, so `#listSessions` filters and `#readSession`, `#agentTurn` (non-`create`), and `#forkSession` return 404. Entries stay until account erasure; deleting a tombstoned session again returns `{deleted:true}`.

`DELETE /api/chat/account` (`apps/web/src/routes/api/chat/account.ts`) requires a signed-in user, then calls `eraseUserPiData(userId)` in `apps/web/src/lib/db/pi-session-deletion.ts` to drop mirrored sessions and BYOK rows (500 with `erased.reason`), then `eraseHostedDurableData(userId)` to call the DO's `DELETE /data` (500 with `hosted_erase_failed`). Inside the object, `#eraseAll` aborts any turn, waits for it to settle, awaits the workspace handover, drops the harness and storage references, clears the queue, resets the sandbox port and its connection key, runs `ctx.storage.deleteAll()`, then reopens the workspace store and the harness in `sandbox` mode. Both steps matter: the first alone leaves transcripts, the second alone leaves the Neon projection. The response reports `scope: "pi-mirror+hosted"` when a DO was erased and `"pi-mirror"` when no binding existed; auth identity rows are untouched.

## Integration points

- **Chat API:** this path runs when `isCloudflareDeployment()` and the session is not legacy. See [Chat API](apps--web--chat-api).
- **Pi runtime:** `apps/web/src/lib/pi/server-runtime.ts` is never used for `durable:` sessions. See [Pi integration](apps--web--pi-integration).
- **Session APIs:** `/api/chat/sessions` merges `listHostedDurableSessions`; `/api/chat/session` and `/api/chat/resume` route `durable:` ids to `readHostedDurableSession`.
- **Daytona:** `readHostedSandboxStatus` and `openDaytonaSandboxPort` wrap `apps/web/src/lib/daytona/`.

## Entry points for modification

| Change | File |
| --- | --- |
| Add a DO endpoint | `apps/web/src/lib/pi/durable/user-pi-durable.ts` (`fetch`), then a caller in `hosted-agent-turn.ts` |
| Change what crosses Worker to DO | `apps/web/src/lib/pi/durable/hosted-agent-turn.ts` body plus `AgentTurnBody` |
| Add a hosted tool | `apps/web/src/lib/pi/durable/hosted-harness.ts`, gating in `hosted-tool-registry.ts` |
| Change hosted model resolution | `apps/web/src/lib/pi/durable/durable-model-resolve.ts` |
| Change workspace store rules | `apps/web/src/lib/pi/durable/do-workspace-store.ts` |
| Change seed bundling | `apps/web/src/lib/pi/durable/seed-template-bundle.ts` |

## Key source files

| File | Role |
| --- | --- |
| `apps/web/src/lib/pi/durable/user-pi-durable.ts` | DO class: routing, turn gate, tombstones, erasure |
| `apps/web/src/lib/pi/durable/user-pi-durable.worker.ts` | Worker entry for `apps/web/vitest.workers.config.ts` |
| `apps/web/src/lib/pi/durable/hosted-agent-turn.ts` | Worker to DO forwarder plus list, read, fork, abort, erase |
| `apps/web/src/lib/pi/durable/hosted-harness.ts` | Harness open, tool definitions, turn driver, fork, list |
| `apps/web/src/lib/pi/durable/hosted-tool-registry.ts` | Mode gating, path and bash guards |
| `apps/web/src/lib/pi/durable/durable-session.ts` | `durable:` id helpers and legacy detection |
| `apps/web/src/lib/pi/durable/do-workspace-store.ts` | Text-only workspace store with limits |
| `apps/web/src/lib/pi/durable/seed-template-bundle.ts` | Build-time seed template |
| `apps/web/src/lib/pi/durable/durable-events.ts` | View to `ChatStreamEvent` conversion |
| `apps/web/src/routes/api/chat/account.ts` | Account erasure endpoint |

Related: [Web app](apps--web) · [Chat API](apps--web--chat-api) · [Pi integration](apps--web--pi-integration) · [Durable agent runtime](systems--durable-agent-runtime) · [Workspace store and seeding](systems--workspace-store-and-seeding) · [Deployment](deployment)
