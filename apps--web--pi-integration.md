# Pi server integration

The Pi server integration layer manages the lifecycle of Pi `AgentSessionRuntime` instances, models, settings, providers, and resources. It is the bridge between the HTTP API routes and the `@earendil-works/pi-coding-agent` SDK.

## Purpose

Translate HTTP requests into Pi runtime operations: create or reuse sessions, apply model selections, load project-local resources, persist settings to `.pi/settings.json`, manage provider credentials, and hot-reload changes into active runtimes.

## Directory layout

```
apps/web/src/lib/pi/
├── runtime/                         Pi runtime management
│   ├── index.ts                     Barrel exports
│   ├── types.ts                     Constants and type aliases
│   ├── session-factory.ts           Creates Pi AgentSessionServices
│   ├── model-catalog.ts             Model registry queries and selection
│   ├── settings-bridge.ts           Read/write .pi/settings.json
│   ├── provider-catalog.ts          Provider configuration status
│   ├── resource-catalog.ts          Loaded resource listing
│   ├── command-catalog.ts           Slash command listing
│   ├── hot-reload.ts                Hot-reload settings into active runtimes
│   ├── diagnostics.ts               Collect diagnostics from services
│   ├── active-sessions.ts           In-memory session record map
│   ├── openai-chat-completions-provider.ts  Dynamic OCC provider registration
│   ├── ensure-openai-chat-completions-model.ts  Ensure OCC model is enabled
│   └── user-provider-secrets.ts     Load BYOK credentials
├── server.ts                        Barrel for server-side exports
├── server-runtime.ts                Runtime creation, retention, disposal
├── server-sessions.ts               Session file management
├── server-chat-stream.ts            NDJSON event stream processing
├── server-shared.ts                 Shared utilities (encodeEvent, getErrorMessage, session dir)
├── server-utils.ts                  Chat message ID mapping utilities
├── handle-chat-turn.ts              Orchestrates a single chat turn
├── plan-mode.ts                     Plan mode extension and tool allowlist
├── plan-state.ts                    Plan state machine
├── plan-parser.ts                   Plan step extraction from assistant text
├── plan-questionnaire.ts            Questionnaire tool for plan mode
├── chat-client.ts                   Browser-side NDJSON stream processor
├── use-pi-chat.ts                   React hook wrapping chat client
└── ... (other hooks and utilities)
```

## Key abstractions

| Abstraction | File | Role |
|---|---|---|
| `createSessionServices` | `runtime/session-factory.ts` | Creates Pi `AgentSessionServices` with project-local resources and workspace bootstrap |
| `createPiRuntime` | `server-runtime.ts` | Creates or reuses an `AgentSessionRuntime` for a chat request |
| `handleChatTurn` | `handle-chat-turn.ts` | Async generator that orchestrates one full chat turn |
| `server-chat-stream.ts` | `server-chat-stream.ts` | NDJSON event normalization from Pi `AgentSessionEvent` to `ChatStreamEvent` |
| `loadChatModels` | `runtime/model-catalog.ts` | Queries Pi's model registry for available and enabled models |
| `loadChatSettings` | `runtime/settings-bridge.ts` | Reads project Pi settings from `.pi/settings.json` |
| `updateChatSettings` | `runtime/settings-bridge.ts` | Writes settings, triggers hot-reload on active runtimes |
| `loadChatResources` | `runtime/resource-catalog.ts` | Lists loaded skills, prompts, extensions, themes |
| `hotReloadActiveRuntimes` | `runtime/hot-reload.ts` | Applies settings/model/provider changes to in-memory runtimes |
| `createPlanModeExtension` | `plan-mode.ts` | Pi extension factory for plan mode hooks |
| `getProviderConfigStatus` | `runtime/provider-catalog.ts` | Returns provider configuration status (env var or BYOK) |

## How it works

### Session lifecycle

The server maintains an in-memory map of active Pi sessions (`runtime/active-sessions.ts`), keyed by session ID. Each entry has an `AgentSessionRuntime`, metadata, and a dispose timer.

**Creation flow** (`createPiRuntime` in `server-runtime.ts`):

1. Resolve the runtime context (project root, workspace FS, optional Daytona sandbox).
2. Create session services via `createSessionServices`, which loads project-local resources from `.pi/` and `agent-workspace/pi/`.
3. If an existing runtime is found for the same session file and user, reuse it (apply model selection and plan mode without re-creating).
4. Otherwise, create a new runtime via `createAgentSessionRuntime` with a session factory that includes the plan mode extension.
5. Track the runtime in the active records map.

**Disposal**: Each runtime has a TTL (default 10 minutes, configurable via `FLEET_PI_RUNTIME_TTL_MS`). After the TTL expires without activity, the runtime is disposed (calls `runtime.dispose()`, clears plan state, releases Daytona sandbox).

### Chat turn orchestration

`handleChatTurn` is an async generator that:

1. Calls `createPiRuntime` to get or create a runtime.
2. Subscribes to Pi session events via `session.subscribe()`.
3. Normalizes Pi events into `ChatStreamEvent` objects via `handleSessionEvent` in `server-chat-stream.ts`.
4. Calls `session.prompt(prompt)` to send the user's message.
5. On completion, calls `completeAssistantTurn` to emit the `done` event with the final message.
6. Optionally syncs the session to Neon Postgres mirror.

### Event normalization (`server-chat-stream.ts`)

Pi emits `AgentSessionEvent` types. The server normalizes these into wire-format `ChatStreamEvent`:

| Pi event | Mapped to |
|---|---|
| `message_update` with `text_delta` | `delta` |
| `message_update` with `thinking_delta` | `thinking` |
| `tool_execution_start/update/end` | `tool` |
| `queue_update` | `queue` |
| `compaction_start/end` | `compaction` |
| `auto_retry_start/end` | `retry` |
| `message_end` with error | `error` |
| Agent lifecycle events | `state` |

The `AssistantTurnState` object tracks the current turn's parts (text, thinking, tool calls) and finalizes into a `ChatMessage` on the `done` event.

### Model catalog

`loadChatModels` queries the Pi model registry. It:

1. Creates session services to access Pi's `modelRegistry`.
2. Gets available (loaded) and all (registered) models.
3. Filters against `enabledModels` patterns from settings.
4. Resolves the default provider/model/settings.
5. Returns `ChatModelInfo` objects with availability status.

`applyModelSelection` sets the model on an existing runtime session, used when the user switches models mid-conversation.

### Settings bridge

`settings-bridge.ts` handles reading and writing `.pi/settings.json`:

- **Read**: Loads the JSON file, parses into `ChatPiSettings` through Pi's `SettingsManager`.
- **Write**: Merges the update into current settings, writes back, and calls `hotReloadActiveRuntimes` so all in-memory runtimes pick up changes.
- On Vercel read-only filesystems, writes silently fail with EROFS handling; settings must be pre-configured.

### Provider management

`provider-catalog.ts` checks if each known provider is configured (env variable set or runtime API key available). `user-provider-secrets.ts` loads BYOK credentials from `pi_user_providers` (Neon Postgres) for Vercel deployments or from environment variables locally.

`openai-chat-completions-provider.ts` dynamically registers the OpenAI Chat Completions provider when credentials are provided, since the base URL and model are user-configurable.

### Hot-reload

`hot-reload.ts` iterates all active runtime records and calls `settingsManager.reload()`, optionally `resourceLoader.reload()`, and `applyModelSelection` for each. This allows settings changes to take effect without restarting the server.

### Daytona sandbox integration

When Daytona is enabled, `createPiRuntime` resolves a user sandbox context and sets `workspaceFS` to a sandbox-backed filesystem. The Fleet adapter extension (`apps/web/src/lib/daytona/`) registers sandbox tools. Daytona creation is non-blocking: if the sandbox is cold, the runtime falls back to the local filesystem until the sandbox is ready.

## Integration points

- **`@earendil-works/pi-coding-agent`** -- The primary Pi SDK dependency providing `AgentSessionRuntime`, `AgentSessionServices`, `SessionManager`, `createAgentSessionServices`, `createAgentSessionRuntime`.
- **`@earendil-works/pi-ai`** -- Lower-level Pi AI primitives (Model, AssistantMessage, TextContent).
- **`@earendil-works/pi-agent-core`** -- Agent runtime primitives (AgentMessage).
- **`@workspace/pi-protocol`** -- Wire types for ChatModelInfo, ChatPiSettings, ChatProviderInfo, etc.
- **Neon Postgres** -- Session mirroring, ownership verification, provider credential storage.
- **Daytona** -- Per-user sandbox for isolated tool execution.

## Entry points for modification

| Task | File(s) |
|---|---|
| Change Pi runtime creation | `runtime/session-factory.ts`, `server-runtime.ts` |
| Add new model selection logic | `runtime/model-catalog.ts` |
| Modify settings persistence | `runtime/settings-bridge.ts` |
| Add provider type | `runtime/provider-catalog.ts`, `packages/pi-protocol/provider-catalog.ts` |
| Change event normalization | `server-chat-stream.ts` |
| Modify chat turn orchestration | `handle-chat-turn.ts` |
| Change hot-reload behavior | `runtime/hot-reload.ts` |
| Modify session directory logic | `server-shared.ts`, `session-paths.ts` |

## Key source files

| File | Purpose |
|---|---|
| `apps/web/src/lib/pi/server.ts` | Barrel for server-side exports |
| `apps/web/src/lib/pi/server-runtime.ts` | Runtime creation, reuse, retention, disposal |
| `apps/web/src/lib/pi/server-sessions.ts` | Session file management and hydration |
| `apps/web/src/lib/pi/server-chat-stream.ts` | NDJSON event normalization |
| `apps/web/src/lib/pi/server-shared.ts` | Shared utilities |
| `apps/web/src/lib/pi/handle-chat-turn.ts` | Chat turn orchestration |
| `apps/web/src/lib/pi/runtime/session-factory.ts` | AgentSessionServices creation |
| `apps/web/src/lib/pi/runtime/model-catalog.ts` | Model registry queries |
| `apps/web/src/lib/pi/runtime/settings-bridge.ts` | Settings read/write |
| `apps/web/src/lib/pi/runtime/provider-catalog.ts` | Provider status |
| `apps/web/src/lib/pi/runtime/resource-catalog.ts` | Resource listing |
| `apps/web/src/lib/pi/runtime/hot-reload.ts` | Hot-reload logic |
| `apps/web/src/lib/pi/runtime/diagnostics.ts` | Diagnostics collection |
| `apps/web/src/lib/pi/runtime/active-sessions.ts` | In-memory runtime record map |
| `apps/web/src/lib/pi/runtime/user-provider-secrets.ts` | BYOK credential loading |

## See also

- [Web application](apps--web) -- Overview of the web app
- [Chat API](apps--web--chat-api) -- HTTP API layer
- [Plan mode](apps--web--plan-mode) -- Plan mode extension and tool allowlist
