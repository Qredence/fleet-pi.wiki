# Durable agent runtime

Active contributors: Zachary Bensalem

The durable agent runtime is the hosted path. On Cloudflare Workers, new conversations get `durable:` session ids and run inside a per-user Durable Object that owns the transcript, the agent loop, and the tool registry. The local Pi path is in [Chat runtime](systems--chat-runtime).

## Purpose

A Worker isolate is disposable, so the conversation must live somewhere that is not. `UserPiDurable` keeps its transcript in Durable Object SQLite through `@earendil-works/pi-durable`, opens a `Harness` per conversation configuration, and exposes plain HTTP endpoints on its own stub so the Worker can drive it with `fetch`.

It also owns a fallback workspace. Without a Daytona key there is no per-user filesystem, so the object keeps a small text-only `agent-workspace/` in its own SQLite and exposes it to the Workspace panel and to file tools.

## Directory layout

```
apps/web/src/lib/pi/durable/
├── user-pi-durable.ts          # DurableObject class: routes, gate, turn claim
├── hosted-harness.ts           # Harness.open, tool definitions, conversation ops
├── hosted-agent-turn.ts        # Worker-side client: build body, call the stub
├── hosted-tool-registry.ts     # Mode tool policy, path/write/bash blocks
├── hosted-sandbox-port.ts      # HostedSandboxPort from a Daytona SDK sandbox
├── hosted-sandbox.ts           # Sandbox status, path bounds, Daytona port
├── hosted-sandbox-env.ts       # ExecutionEnv over a HostedSandboxPort
├── hosted-workspace-context.ts # Bundled workspace-context extension
├── durable-model.ts            # createModels provider for one turn's model
├── durable-model-resolve.ts    # ChatModelSelection to DurableAgentModelConfig
├── durable-loop-settings.ts    # Loop settings and harness key
├── durable-mcp.ts              # HTTPS-only MCP validation, tool naming
├── durable-events.ts           # ConversationView to ChatStreamEvent diffing
├── durable-session.ts          # durable: prefix helpers, isLegacyChatSession
├── durable-binding.ts          # userPiDurableName, userPiDurableStub
├── do-workspace-store.ts       # Text-only workspace in DO SQLite
└── seed-template-bundle.ts     # Build-time inlined seed template
```

## Key abstractions

| Name | Defined in | Meaning |
| --- | --- | --- |
| `UserPiDurable` | `apps/web/src/lib/pi/durable/user-pi-durable.ts` | `DurableObject` subclass, one instance per user id |
| `AgentGate` / `TurnClaim` | same | `TurnClaim` or `{ kind: "fork" }`; `phase`, `conversationId`, `handedOff`, `abortController`, `settled` |
| `HostedToolMode` | `apps/web/src/lib/pi/durable/hosted-harness.ts` | `"sandbox"` (Daytona volume), `"workspace"` (DO store, file tools only), `"model-only"` (no tools, no context) |
| `OpenHostedHarness` | same | Handle with `runAgentTurn`, `submitBusy`, `forkConversation`, `listConversations`, `readConversation` |
| `DurableAgentModelConfig` | `apps/web/src/lib/pi/durable/durable-model.ts` | `provider`, `modelId`, `apiKey`, `baseUrl`, `api` |
| `DurableLoopSettings` / `hostedHarnessKey` | `apps/web/src/lib/pi/durable/durable-loop-settings.ts` | Loop settings; JSON identity deciding whether to reopen |
| `HostedSandboxPort` | `apps/web/src/lib/pi/durable/hosted-sandbox-env.ts` | `read`, `write`, `exec`, optional `list` |
| `DoWorkspaceStore` | `apps/web/src/lib/pi/durable/do-workspace-store.ts` | `HostedSandboxPort` plus `seed`, `entries`, `syncToVolume` |
| `durableSessionId` / `isDurableSessionId` | `apps/web/src/lib/pi/durable/durable-session.ts` | `durable:` prefix helpers |
| `userPiDurableName` | `apps/web/src/lib/pi/durable/durable-binding.ts` | Rejects empty and over-1024-byte user ids; the id is the object name |
| `DELETED_CONVERSATIONS_KEY` | `apps/web/src/lib/pi/durable/user-pi-durable.ts` | KV key `fleet-pi:deleted-conversations` holding tombstones |

## Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Constructing: first stub.fetch
    Constructing --> Ready: blockConcurrencyWhile opens store and harness
    Ready --> Turn: POST /agent, gate claimed
    Turn --> Busy: second POST while gate held
    Busy --> Turn: same conversation + whenBusy => harness.submitBusy
    Busy --> Busy: otherwise 409
    Turn --> Ready: stream closes, #releaseTurn
    Ready --> Fork: POST /fork, gate kind fork
    Fork --> Ready: forkConversation returns
    Ready --> Erased: DELETE /data, deleteAll + reopen
    Erased --> Ready: store seeded and harness reopened
```

The constructor calls `blockConcurrencyWhile` to open the workspace store and the harness before any request runs. Store seeding is wrapped in try/catch: a seed failure never blocks chat.

### Endpoints, claiming, and busy turns

The stub answers `POST /agent` (start or continue a turn, NDJSON), `POST /agent/abort`, `GET /sessions`, `GET /session?id=`, `DELETE /session?id=`, `POST /fork`, `DELETE /data`, and `POST /workspace/fs`.

`#startAgentTurn` claims `#gate` synchronously before the first `await`, so a fork or a second turn cannot pass an idle check while the body is still being read. With the gate held and no valid steer or follow-up on the same conversation, it returns 409 "An agent turn is already in progress."

`#agentTurnWhileBusy` accepts a prompt only when the claim is `"active"`, the conversation matches, the harness exists, and `whenBusy` is `steer` or `followUp`. It calls `harness.submitBusy` and returns one `queue` event. The claim releases in the stream's `finally`; `claim.handedOff` is set before the `Response` returns so the outer `.finally` does not double-release.

## How it works

### Worker to Durable Object

`streamHostedAgentTurn` in `apps/web/src/lib/pi/durable/hosted-agent-turn.ts` performs all resolution on the Worker side, because the Durable Object should not read Neon itself for per-turn inputs. It returns 503 when `readDurableNamespace()` finds no `USER_PI_DURABLE` binding, and 400 when no model resolves.

```mermaid
sequenceDiagram
    participant Post as post-chat
    participant Hosted as streamHostedAgentTurn
    participant Stub as UserPiDurable stub
    participant Harness as pi-durable Harness
    participant Model as "BYOK or Gateway"
    Post->>Hosted: userId, prompt, sessionId, mode
    Hosted->>Hosted: resolveDurableAgentModel
    Hosted->>Hosted: readHostedSandboxStatus
    Hosted->>Hosted: durableLoopSettingsFromProject + hostedSessionExtras
    Hosted->>Stub: POST /agent JSON (model, sandbox, loop, mcpServers)
    Stub->>Stub: claim gate, pick tool mode
    Stub->>Harness: runAgentTurn (create or conversation)
    Harness->>Model: conversation.submit
    Model-->>Harness: streamed entries
    Harness-->>Stub: onView(ConversationView)
    Stub-->>Post: NDJSON start / delta / tool / done
```

`create` is true when the incoming `sessionId` is not a `durable:` id; the conversation id is the prefix-stripped form. The body carries the model including its API key, the sandbox connection when ready, loop settings when non-empty, allowed extensions, the codemode flag, MCP servers, and workspace status. A code comment records the tradeoff: BYOK credentials cross the Worker-to-DO trust zone in this JSON body, and the intended direction is to resolve them inside the DO.

### Tool modes and policy

`body.sandbox` decides the mode: present means `"sandbox"`, absent means `"workspace"`. `model-only` is reachable only through internal test entry points on the class. `openHostedHarness` builds the tool list once and `toolsForChatMode` filters it per turn.

| Tool | Plan | Agent | Harness |
| --- | --- | --- | --- |
| `read`, `search` | yes | yes | yes |
| `write`, `edit`, `bash`, `codemode`, `workspace_status` | no | yes | yes |
| MCP server tools | no | yes | yes |
| `workspace-context` extension | yes | yes | yes |

`hostedToolAllowed` in `apps/web/src/lib/pi/durable/hosted-tool-registry.ts` treats any unknown tool name as disallowed in Plan and allowed elsewhere. In `"workspace"` mode `toolsForChatMode` restricts to `WORKSPACE_FILE_TOOLS` (`read`, `search`, `write`, `edit`), so no `bash` is offered without a volume.

Three block functions enforce workspace policy. `hostedPathBlock` resolves against `/home/daytona/agent-workspace` and rejects escapes. `hostedWriteBlock` calls `agentWorkspaceMutationBlock` from `apps/web/src/lib/pi/command-policy.ts`: protected paths (`system/**`, `evals/**`) stay blocked unless harness mode passes `confirm: true`, and rationale-required paths need a non-empty `rationale`. `hostedBashBlock` runs `evaluatePlanCommand` in Plan mode, then `agentWorkspaceBashBlock`.

`apps/web/src/lib/pi/durable/hosted-sandbox-env.ts` adapts a `HostedSandboxPort` to the pi-durable `ExecutionEnv`, implementing `readTextFile`, `writeFile`, `exec`, and `cleanup`; other file methods return `FileError("not_supported", method)`.

### Model resolution

`resolveDurableAgentModel` in `apps/web/src/lib/pi/durable/durable-model-resolve.ts` loads `pi_user_settings`, parses the selection (string `provider/id` or `{ provider, id }`), and tries three sources in order: a matching custom provider registration, a builtin endpoint table (`anthropic`, `google`, `groq`, `mistral`, `openai`, `openrouter`, `vercel-ai-gateway`) plus the stored secret, then the resolved OpenAI Chat Completions configuration, which on hosted deploys can be the Neon AI Gateway. With no selection it uses `defaultProvider`/`defaultModel`, then the first custom provider's first model. Every branch applies `isEnabledChatModelSelection`, so an empty `enabledModels` list denies all.

`createDurableModels` in `apps/web/src/lib/pi/durable/durable-model.ts` registers exactly one model on a fresh registry, with `maxTokens` 25,000 on `*.neon.tech` OpenAI-family endpoints plus a gateway compat block, and 32,000 otherwise. `sameDurableModelConfig` compares all five fields because the registry captures the API key at open time.

### Harness reuse and loop settings

`#ensureHarness` reopens when the port changed, the mode changed, the model config differs, or `hostedHarnessKey(options)` differs. The key is JSON over loop settings, extensions, codemode, and MCP server names and URLs. `durableLoopSettingsFromProject` reads `compaction`, `retry`, `steeringMode`, `followUpMode`, and `defaultThinkingLevel`, dropping unknown or invalid values; `harnessSettingsFromLoop` maps the accepted subset to `HarnessSettings`.

MCP is HTTPS-only. `assertHttpsMcpServer` in `apps/web/src/lib/pi/durable/durable-mcp.ts` rejects non-https URLs, URLs that fail `assertSafeCustomProviderBaseUrl`, and empty names. Invalid servers are skipped in `optionalTools`, not fatal.

### Event derivation

The Durable Object never receives Pi's event bus. `eventsFromConversationView` in `apps/web/src/lib/pi/durable/durable-events.ts` diffs a `ConversationView` against a `DurableViewDiff` (text by entry key, tools by call id, live text) and returns `ChatStreamEvent` values. `normalizeDurableToolName` maps `read`, `write`, `edit`, `bash` to the part suffixes the UI expects. `runAgentTurn` also subscribes to `view` and runs a 40 ms pump loop, because the view does not push every intermediate state on its own; both are torn down in `finally` alongside `view.dispose()`.

### Tombstones and account deletion

Pi Durable has no per-conversation delete, so `#deleteSession` writes the conversation id into `fleet-pi:deleted-conversations` and returns `{ deleted: true }`. `#listSessions` and `#readSession` filter on that set, `#forkSession` rejects a tombstoned parent with 404, and deleting an already-tombstoned conversation is idempotent.

`#eraseAll` aborts the active turn and awaits `claim.settled`, awaits `#workspaceSync` so a pending handover does not write into deleted rows, clears the harness, storage, and queue, calls `ctx.storage.deleteAll()`, then reseeds the workspace store and reopens a fresh harness. `apps/web/src/routes/api/chat/account.ts` calls `eraseUserPiData` first and `eraseHostedDurableData` second, reporting `scope: "pi-mirror+hosted"` only when both succeed.

### Store to volume handover

When a sandbox appears after turns ran in `"workspace"` mode, `#syncWorkspaceStore` runs `store.syncToVolume(port)` on every sandbox turn. Only entries with `origin === "user"` and `synced === false` are considered. A file is copied when the volume has no such file or still holds the last synced content; a differing volume file is written to `.fleet/do-import/<path>` instead. Once any outcome is recorded, the `volume-canonical` meta flag stops the store from accepting further writes. Full detail is in [Workspace store and seeding](systems--workspace-store-and-seeding).

## Integration points

| Direction | Interface |
| --- | --- |
| Route in | `streamHostedAgentTurn` from `post-chat.ts` when `isCloudflareDeployment()` and the session is not legacy |
| Session APIs | `listHostedDurableSessions`, `readHostedDurableSession`, `deleteHostedDurableSession`, `forkHostedConversation`, `abortHostedAgentTurn`, `eraseHostedDurableData` |
| Workspace panel | `createDurableWorkspaceFS` in `apps/web/src/lib/pi/durable/durable-workspace-fs.ts` posts to `/workspace/fs` |
| Sandbox | `openDaytonaSandboxPort` with `{ apiKey, sandboxId, apiUrl, target }` from `readHostedSandboxStatus` |
| Worker entry | `apps/web/src/server.ts` re-exports `UserPiDurable`; `apps/web/wrangler.jsonc` binds it as `USER_PI_DURABLE` |

## Entry points for modification

| Change | File |
| --- | --- |
| Add a Durable Object endpoint | `fetch` in `apps/web/src/lib/pi/durable/user-pi-durable.ts` |
| Add or restrict a hosted tool | `sandboxTools` and `toolsForChatMode` in `apps/web/src/lib/pi/durable/hosted-harness.ts`, plus `hostedModes` in `hosted-tool-registry.ts` |
| Change write or bash policy | `hostedWriteBlock`, `hostedBashBlock` in `apps/web/src/lib/pi/durable/hosted-tool-registry.ts` |
| Change which model a hosted turn uses | `apps/web/src/lib/pi/durable/durable-model-resolve.ts` |
| Change what forces a harness reopen | `hostedHarnessKey` in `apps/web/src/lib/pi/durable/durable-loop-settings.ts` |
| Change workspace prompt sections | `apps/web/src/lib/pi/durable/hosted-workspace-context.ts` |

## Key source files

| File | Role |
| --- | --- |
| `apps/web/src/lib/pi/durable/user-pi-durable.ts` | Object class, routing, gate, turn stream, erasure |
| `apps/web/src/lib/pi/durable/hosted-harness.ts` | Harness open, tool definitions, conversation operations |
| `apps/web/src/lib/pi/durable/hosted-agent-turn.ts` | Worker-side hosted client and session APIs |
| `apps/web/src/lib/pi/durable/hosted-tool-registry.ts` | Mode matrix and path/write/bash blocks |
| `apps/web/src/lib/pi/durable/durable-sandbox.ts` | `HostedSandboxStatus`, path bounds, Daytona port |
| `apps/web/src/lib/pi/durable/durable-model.ts` | Per-turn model registry, `DurableModelApi` |
| `apps/web/src/lib/pi/durable/durable-loop-settings.ts` | Loop settings and harness key |
| `apps/web/src/lib/pi/durable/durable-events.ts` | View diffing to stream events |
| `apps/web/src/lib/pi/durable/durable-binding.ts` | Object naming |
| `apps/web/src/lib/pi/durable/do-workspace-store.ts` | SQLite workspace fallback and handover |

Related pages: [Systems](systems) · [Chat runtime](systems--chat-runtime) · [Session persistence](systems--session-persistence) · [Sandboxing](systems--sandboxing) · [Workspace store and seeding](systems--workspace-store-and-seeding) · [Durable hosting](apps--web--durable-hosting) · [Session and run](primitives--session-and-run)
