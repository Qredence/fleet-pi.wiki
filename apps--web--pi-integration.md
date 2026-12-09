# Pi integration

Active contributors: Zachary Bensalem

The server side of Fleet Pi is a thin orchestration layer over `@earendil-works/pi-coding-agent`. It builds `AgentSessionServices` per request, keeps an `AgentSessionRuntime` warm per session for a short TTL, resolves which JSONL session file to use, and decides which model the session runs. Pi owns the agent loop, tools, provider abstraction, and JSONL format; Fleet Pi owns project root, settings, extensions, per-user credentials, and runtime lifetime.

## Directory layout

```
apps/web/src/lib/pi/
├── server-runtime.ts        Runtime cache, TTL, plan mode, abort, question
├── server-sessions.ts       Session file selection, hydration, listing
├── server-shared.ts         Services re-export, encodeEvent, session dir
├── circuit-breaker.ts       opossum wrapper around session creation
├── plan-mode.ts             Per-mode tool allowlists, plan state
├── runtime/
│   ├── session-factory.ts   createSessionServices, applyRuntimeAuth
│   ├── model-catalog.ts     loadChatModels, applyModelSelection, defaults
│   ├── settings-bridge.ts   loadChatSettings, updateChatSettings
│   ├── hot-reload.ts        Reload live runtimes after a settings save
│   ├── command-catalog.ts   Slash command catalog
│   ├── resource-catalog.ts  Skills, prompts, extensions, themes
│   ├── active-sessions.ts   ActiveSessionRecord map
│   ├── default-chat-model.ts  resolveDefaultChatModel
│   └── fleet-default-project-settings.ts  Fleet base defaults
└── durable/                 Hosted runtime (see durable-hosting.md)
```

## Key abstractions

| Abstraction | File | What it does |
| --- | --- | --- |
| `createPiRuntime` | `apps/web/src/lib/pi/server-runtime.ts` | Returns `{ runtime, workspace, diagnostics, sessionReset }`; reuses a live record when possible |
| `retainPiRuntime` | `apps/web/src/lib/pi/server-runtime.ts` | Clears the disposal timer and returns a release function that reschedules it |
| `ActiveSessionRecord` | `apps/web/src/lib/pi/runtime/active-sessions.ts` | `{ runtime, sessionId, sessionFile, userId, lastUsedAt, disposeTimer }` |
| `createSessionServices` | `apps/web/src/lib/pi/runtime/session-factory.ts` | Builds Pi services with settings, extensions, and workspace health |
| `applyRuntimeAuth` | `apps/web/src/lib/pi/runtime/session-factory.ts` | Pushes BYOK keys into `modelRuntime`, clears removed providers |
| `createSessionManager` | `apps/web/src/lib/pi/server-sessions.ts` | Opens, creates, or resets the JSONL session |
| `resolveModelSelection` / `applyModelSelection` | `apps/web/src/lib/pi/runtime/model-catalog.ts` | Maps a selection to a Pi `Model`; applies it to a live session |
| `resolveServerDefaultChatModel` | `apps/web/src/lib/pi/runtime/model-catalog.ts` | Picks a model when the client sent none |
| `updateChatSettings` | `apps/web/src/lib/pi/runtime/settings-bridge.ts` | Patches overrides and hot-reloads runtimes |
| `createSessionCircuitBreaker` | `apps/web/src/lib/pi/circuit-breaker.ts` | Opens after repeated session-creation failures |

## How it works

```mermaid
graph TD
    Req["POST /api/chat, local path"] --> Create["createPiRuntime"]
    Create --> Reuse{"live record for this session and user?"}
    Reuse -->|yes| Apply["applyModelSelection + applyPlanMode"]
    Reuse -->|no| Daytona["resolveDaytonaWorkspaceForUser"]
    Daytona --> Services["createSessionServices"]
    Services --> Dir["getSessionDir, then createSessionManager"]
    Dir --> Auth["applyRuntimeAuth inside the runtime factory"]
    Auth --> Model["resolveModelSelection or resolveServerDefaultChatModel"]
    Model --> Breaker["circuit breaker around createAgentSessionFromServices"]
    Breaker --> Track["trackRuntime + applyPlanMode"]
    Apply --> Retain["retainPiRuntime clears the disposal timer"]
    Track --> Retain
    Retain --> Prompt["session.prompt + waitForIdle"]
    Prompt --> Release["release schedules disposal"]
```

### Runtime creation

`createPiRuntime(context, metadata, modelSelection)` first looks for a reusable record when the request carries no `sessionFile`. If found, it takes the reuse path. Otherwise it resolves Daytona state (installing a cached sandbox filesystem, or warming one in the background without blocking), builds services, and resolves the session directory. The session file check runs again before reuse: a `sessionFile` failing `isUsableSessionFile` discards the candidate and creates a fresh session, so a stale id yields `sessionReset: true` rather than an error.

Inside the `CreateAgentSessionRuntimeFactory` passed to `createAgentSessionRuntime`, the code resolves the model, calls `applyRuntimeAuth`, and fires the circuit breaker around `createAgentSessionFromServices` with `tools: CHAT_TOOL_ALLOWLIST`. That list is the union of all mode tool sets; `applyPlanMode` narrows it per turn, and `applyWorkspaceToolRestriction` removes file and shell tools when the deployment has no workspace.

### TTL reuse and disposal

`retainPiRuntime` runs right after creation. It clears any pending disposal timer, bumps `lastUsedAt`, and returns a release closure. Release schedules disposal for `RUNTIME_TTL_MS`: 600000 ms by default, overridable with `FLEET_PI_RUNTIME_TTL_MS` when the value is a plain integer string.

The timer callback aborts when the record or the runtime instance was replaced, or when the session is streaming. If less than the TTL has elapsed it reschedules instead. Disposal clears plan-mode state, deletes the record, untracks Daytona ownership, releases the user's sandbox when no other runtime for that user remains, and calls `runtime.dispose()`. `MAX_CONCURRENT_RUNTIMES` caps the map at 50; at the limit, tracking a new runtime disposes the oldest record without a disposal timer.

```mermaid
stateDiagram-v2
    [*] --> Active: createPiRuntime + trackRuntime
    Active --> Retained: retainPiRuntime clears timer
    Retained --> Active: another turn
    Active --> Scheduled: release schedules TTL
    Scheduled --> Active: new turn clears timer
    Scheduled --> Rescheduled: streaming or TTL not elapsed
    Rescheduled --> Scheduled
    Scheduled --> Disposed: replaced, or idle past TTL
    Disposed --> [*]
```

### Session file selection

`createSessionManager` in `apps/web/src/lib/pi/server-sessions.ts` takes the request metadata, repo root, and session directory. `resolveSessionFile` uses `sessionFile` when `isUsableSessionFile` passes, otherwise lists sessions and matches on id; both require the realpath inside the session directory. On a miss, `resolveSessionFileWithRecovery` rebuilds the JSONL from `pi_session_entries` via `recoverOwnedSessionFile` when there is a user id and the mirror is enabled, which is how a hosted isolate restart keeps a session readable. No file creates a fresh session with `sessionReset` set when the caller asked for a specific one, and a file that exists but will not open does the same.

`getSessionDir` picks the directory: `/tmp/.fleet/sessions/<userId>` on a deployed runtime, otherwise `settingsManager.getSessionDir()` or `<projectRoot>/.fleet/sessions`.

### Model selection

Pi never falls back to its own hard-coded provider defaults. When the client sends a model, `resolveModelSelection` accepts a `"provider/id"` string or the structured `{provider, id, thinkingLevel}` object, including Bedrock cross-region prefixes (`us.`, `eu.`, `au.`, `global.`) and inference-profile suffixes. `reconcileOpenAiChatCompletionsModel` remaps an `openai` selection onto the OpenAI-compatible slot when that provider holds the model.

When the client sends nothing, for example a first message racing the model picker, `resolveServerDefaultChatModel` calls `resolveDefaultChatModel`. Its order is: the configured default if its provider has auth, then the first authenticated model the app registered and the user enabled, then the first authenticated enabled model, then the first authenticated model. With no authenticated model it throws `NoChatModelAvailableError` rather than guessing. Sessions with a restorable recorded model skip injection entirely (`sessionHasRestorableModel`), so Pi's restore path stays authoritative.

On the reuse path, `applyModelSelection` only calls `session.setModel` when the key differs, then reconciles the OpenAI-compatible model and applies the thinking level.

### Settings sources

| Layer | Source | Notes |
| --- | --- | --- |
| Fleet base defaults | `apps/web/src/lib/pi/runtime/fleet-default-project-settings.ts` | `packages`, workspace resource paths, `defaultThinkingLevel: "high"`, `enableSkillCommands: true`. Ships no provider or model |
| User overrides, hosted | Neon `pi_user_settings` via `apps/web/src/lib/db/user-settings.ts` | Sanitized for portable paths |
| User overrides, local | `.pi/settings.json` via `apps/web/src/lib/pi/runtime/project-settings-file.ts` | The compatibility bridge file |

`usesDatabaseBackedProjectSettings()` in `apps/web/src/lib/pi/runtime/deployed-chat-runtime.ts` is the switch. Deployed surfaces read Neon and build an isolated `SettingsManager` (`createIsolatedProjectSettings`), so a Worker request never touches the shared checkout. Local runs use `SettingsManager.create` over the real file and apply overrides with `applyProjectSettingsToServices`.

On Workers, `settingsManagerForLoader` wraps the manager in a Proxy that strips `npm:`, `git:`, and `github:` packages from the loader's view, because the resource loader would otherwise spawn `npm` and fail the whole request.

`updateChatSettings` parses a `ChatPiSettingsUpdate`, merges it into persisted overrides, drops absolute machine paths, persists, then hot-reloads. On a deployed surface that is only the calling user's runtimes; locally, and only outside Cloudflare, it is every runtime. `hotReloadActiveRuntimesForUser` reapplies settings, reloads resources when a resource key changed, reasserts the configured default model when one exists, and calls `applyRuntimeAuth`.

### Catalogs and diagnostics

`loadChatModels` builds the picker list from `modelRuntime.getAvailable()`; `scope: "enabled"` keeps only models the app registered and the user enabled, `scope: "all"` returns the full registry for Settings. `loadChatResources` merges the Pi loader with the workspace overlay in `apps/web/src/lib/pi/workspace-resource-catalog.ts`. `loadChatCommands` starts from `WEB_BUILTIN_SLASH_COMMANDS` and adds skill and prompt commands when `enableSkillCommands` is on.

`collectDiagnostics` in `apps/web/src/lib/pi/runtime/diagnostics.ts` merges workspace bootstrap warnings, service diagnostics, settings errors, resource loader errors, mirror failures, and tool drift (a registered tool missing from `CHAT_TOOL_ALLOWLIST`, or an allowlisted tool nothing registers). Those strings reach the browser in the `start` event.

`apps/web/src/lib/pi/circuit-breaker.ts` configures opossum with `errorThresholdPercentage: 50`, `resetTimeout: 30000`, `volumeThreshold: 5`, `timeout: 30000`, and name `session-creation-api`. The breaker is created lazily because opossum starts a stats interval in its constructor and Workers forbid timers at module load.

## Integration points

- **Chat API:** `postChatHandler` calls `handleChatTurn`, which calls `createPiRuntime` and `retainPiRuntime`. See [Chat API](apps--web--chat-api).
- **Hosted path:** `durable:` sessions never touch this code. See [Durable hosting](apps--web--durable-hosting).
- **Daytona:** `resolveDaytonaWorkspaceForUser` sets `context.workspaceFS` and `context.workspaceRoot`. See [Sandboxing](systems--sandboxing).
- **Settings UI:** `GET` and `PATCH /api/chat/settings` wrap `settings-bridge.ts`. See [Settings and providers](features--settings-and-providers).

## Entry points for modification

| Change | File |
| --- | --- |
| TTL or concurrency limits | `apps/web/src/lib/pi/server-runtime.ts` |
| Services and extensions per session | `apps/web/src/lib/pi/runtime/session-factory.ts` |
| Session file lookup and recovery | `apps/web/src/lib/pi/server-sessions.ts` |
| Model resolution rules | `apps/web/src/lib/pi/runtime/model-catalog.ts`, `apps/web/src/lib/pi/runtime/default-chat-model.ts` |
| Settings merge and persistence | `apps/web/src/lib/pi/runtime/durable-project-settings.ts`, `apps/web/src/lib/pi/runtime/settings-bridge.ts` |
| Mode tool sets | `apps/web/src/lib/pi/plan-mode.ts` |
| Breaker thresholds | `apps/web/src/lib/pi/circuit-breaker.ts` |

## Key source files

| File | Role |
| --- | --- |
| `apps/web/src/lib/pi/server-runtime.ts` | Runtime creation, reuse, disposal, abort, question answers |
| `apps/web/src/lib/pi/server-sessions.ts` | Session file resolution, hydration, listing, recovery |
| `apps/web/src/lib/pi/server-shared.ts` | `getSessionDir`, `encodeEvent`, diagnostics re-exports |
| `apps/web/src/lib/pi/runtime/session-factory.ts` | `createSessionServices`, `applyRuntimeAuth` |
| `apps/web/src/lib/pi/runtime/model-catalog.ts` | Model catalog, selection, defaults |
| `apps/web/src/lib/pi/runtime/settings-bridge.ts` | Settings read and write |
| `apps/web/src/lib/pi/runtime/hot-reload.ts` | Live runtime reload after settings or auth changes |
| `apps/web/src/lib/pi/runtime/command-catalog.ts` | Slash command catalog |
| `apps/web/src/lib/pi/runtime/resource-catalog.ts` | Loaded Pi resources plus workspace overlay |
| `apps/web/src/lib/pi/circuit-breaker.ts` | opossum configuration and fallback error |

Related: [Web app](apps--web) · [Chat API](apps--web--chat-api) · [Frontend](apps--web--frontend) · [Chat runtime](systems--chat-runtime) · [Provider and model catalog](systems--provider-model-catalog) · [Session persistence](systems--session-persistence)
