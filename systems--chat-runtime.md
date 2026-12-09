# Chat runtime

Active contributors: Zachary Bensalem

The chat runtime is the local Pi path: it turns an HTTP request into one streamed agent turn inside a live `AgentSessionRuntime`, keeps that runtime warm for later turns, and translates Pi's event bus into the browser's `ChatStreamEvent` stream. This page covers the local path; the hosted Durable Object path is documented in [Durable agent runtime](systems--durable-agent-runtime).

## Purpose

Three responsibilities are split across three modules:

- `apps/web/src/lib/pi/handle-chat-turn.ts` owns turn semantics: sanitize the prompt, resolve a runtime, subscribe to Pi events, prompt, wait for idle, mirror, and finalize.
- `apps/web/src/lib/pi/server-runtime.ts` owns runtime lifetime: create or reuse, retain against the disposal timer, cap concurrency, evict on deletion, and release the per-user sandbox.
- `apps/web/src/lib/pi/server-chat-stream.ts` owns event shape: convert `AgentSessionEvent` values into `ChatStreamEvent` values and build the terminal frames.

`apps/web/src/lib/pi/server.ts` re-exports the subset that route handlers may use, so `chat-runtime/handlers/*` never import `server-runtime.ts` directly.

## Directory layout

```
apps/web/src/lib/pi/
├── handle-chat-turn.ts        # Async generator for one turn
├── server-runtime.ts          # Runtime cache, TTL, eviction, queueing
├── server-chat-stream.ts      # Event translation and turn finalization
├── server-sessions.ts         # Session manager creation and hydration
├── server-shared.ts           # Session dir, diagnostics, encodeEvent
├── server-utils.ts            # toToolPart, message id mapping
├── server.ts                  # Route-facing barrel
├── circuit-breaker.ts         # opossum breaker around session creation
├── context-filter.ts          # keepLastCustomType for mode context messages
├── session-paths.ts           # Hosted ephemeral session dir
├── chat-runtime/
│   ├── handlers/              # post-chat, abort, fork, new, resume, session...
│   ├── session-read.ts        # Durable-or-JSONL hydration switch
│   └── session-request.ts     # Auth + ownership wrapper
├── runtime/
│   ├── active-sessions.ts     # ActiveSessionRecord registry
│   ├── session-factory.ts     # createSessionServices
│   ├── model-catalog.ts       # Model resolution and apply
│   ├── hot-reload.ts          # Settings and credential reload
│   └── command-catalog.ts     # Slash command list
└── plan-mode.ts               # CHAT_TOOL_ALLOWLIST, applyPlanMode
```

## Key abstractions

| Name | Defined in | Meaning |
| --- | --- | --- |
| `handleChatTurn(params)` | `apps/web/src/lib/pi/handle-chat-turn.ts` | `AsyncGenerator<ChatStreamEvent>` for one local turn |
| `createPiRuntime(context, metadata, modelSelection)` | `apps/web/src/lib/pi/server-runtime.ts` | Returns `{ runtime, workspace, diagnostics, sessionReset }` |
| `retainPiRuntime(runtime, userId)` | `apps/web/src/lib/pi/server-runtime.ts` | Clears the disposal timer and returns a release function |
| `ActiveSessionRecord` | `apps/web/src/lib/pi/runtime/active-sessions.ts` | `runtime`, `sessionFile`, `sessionId`, `userId`, `lastUsedAt`, `disposeTimer` |
| `AssistantTurnState` | `apps/web/src/lib/pi/server-chat-stream.ts` | Accumulated parts, `thinkingText`, `toolInputs`, `hadError`, `runId` |
| `TurnStartContext` | `apps/web/src/lib/pi/server-chat-stream.ts` | Deferred `start` emission, buffered `state`/`queue`/`compaction`/`retry` events, pending error |
| `queuePromptOnActiveSession` | `apps/web/src/lib/pi/server-runtime.ts` | Submits a `steer` or `followUp` prompt on a streaming session |
| `RUNTIME_TTL_MS` | `apps/web/src/lib/pi/server-runtime.ts` | 600,000 ms default, overridable via `FLEET_PI_RUNTIME_TTL_MS` |
| `MAX_CONCURRENT_RUNTIMES` | `apps/web/src/lib/pi/server-runtime.ts` | 50 live runtimes per isolate |
| `SESSION_CIRCUIT_BREAKER_OPTIONS` | `apps/web/src/lib/pi/circuit-breaker.ts` | 50% error threshold, 30 s reset, 5-call volume threshold, 30 s timeout |

## How it works

### Turn orchestration

`handleChatTurn` is an async generator with an internal queue. It accepts a `send` callback wired by `runChatTurn`, pushes each emitted event into `pending`, and yields from that array. This decoupling lets Pi's callback-based subscription drive a generator.

The prompt is trimmed and passed through `sanitizePii` from `apps/web/src/lib/pii/sanitizer.ts`. An empty prompt throws `Missing message`. `runChatTurn` then calls `createPiRuntime` and keeps the runtime as `terminalRuntime`, calls `retainPiRuntime` for `releaseRuntime`, registers an `abort` listener that calls `currentSession.abort()`, emits an initial `plan` event when `shouldEmitInitialPlanEvent` is true, and builds a `TurnStartContext`.

It then subscribes `handleSessionEvent`, tracking `queue_update` counts: when the queued prompt count drops and the turn had no error, it calls `finalizeAssistantTurn` so the preceding message closes before the queued follow-up starts. Next it calls `assertProviderCredentialsUsable` from `apps/web/src/lib/pi/runtime/provider-preflight.ts`, which rejects a Neon AI Gateway token used against a non-Gateway host. Finally it awaits `currentSession.prompt(prompt, { expandPromptTemplates: true })`, then `waitForIdle()`, then `syncPiSessionMirrorSafely`, then `completeAssistantTurn`, and marks `terminalSent`.

The `finally` block removes the abort listener, unsubscribes, releases the runtime, and logs `chat turn teardown complete`.

### Runtime creation and reuse

```mermaid
sequenceDiagram
    participant Post as post-chat
    participant Turn as handleChatTurn
    participant Rt as createPiRuntime
    participant Cache as runtimeRecords
    participant Pi as AgentSessionRuntime
    Post->>Turn: body, prompt, recorder
    Turn->>Rt: createPiRuntime(context, body, model)
    Rt->>Cache: findRuntimeRecord(metadata)
    alt live runtime and usable file
        Cache-->>Rt: ActiveSessionRecord
        Rt->>Pi: applyModelSelection, applyPlanMode
    else no runtime
        Rt->>Rt: resolveDaytonaWorkspaceForUser
        Rt->>Rt: createSessionServices
        Rt->>Rt: createSessionManager (JSONL open or create)
        Rt->>Pi: createAgentSessionRuntime(factory)
        Rt->>Cache: trackRuntime
    end
    Rt-->>Turn: runtime, workspace, diagnostics, sessionReset
    Turn->>Turn: retainPiRuntime(runtime, userId)
    Turn->>Pi: prompt + waitForIdle
    Turn->>Turn: completeAssistantTurn
    Turn->>Turn: releaseRuntime() => scheduleRuntimeDisposal
```

`createPiRuntime` first short-circuits when `metadata.sessionFile` is absent and a record already matches, because a session id alone is enough for reuse. Otherwise it resolves Daytona, creates services, computes the session directory with `getSessionDir`, and only reuses an existing record when `isUsableSessionFile` accepts the requested file.

New runtimes are created through `createAgentSessionRuntime` with a factory that resolves the model, applies runtime auth, falls back to `resolveServerDefaultChatModel` when the client sent no model and the session has no restorable one, and fires the session creation circuit breaker around `createAgentSessionFromServices` with `tools: CHAT_TOOL_ALLOWLIST`.

After creation, `trackRuntime` enforces the 50-runtime cap by disposing the oldest idle record, `reconcileRuntimeOccModel` fixes stale `openai` selections, `applyPlanMode` narrows the active tool set, and `applyWorkspaceToolRestriction` removes file and shell tools when the workspace reports `toolsAvailable: false`.

### TTL, retention, and eviction

The cache is a module-scope `Map<string, ActiveSessionRecord>` from `apps/web/src/lib/pi/runtime/active-sessions.ts`. `scheduleRuntimeDisposal` captures the runtime instance at scheduling time and refuses to dispose when the record was reassigned, a newer runtime is in place, the session is streaming, or less than `RUNTIME_TTL_MS` has elapsed since last use. In the last case it reschedules.

`disposeRuntimeRecord` clears the plan-mode session, deletes the registry entry, untracks the Daytona tool session, releases the user sandbox only when no other session for that user is active, and disposes the runtime. `disposeReplacedRuntime` skips sandbox release because the replacement still needs it.

### Event translation

`handleSessionEvent` maps Pi events one-to-one, with three deliberate behaviors:

- **Deferred `start`.** `beginAssistantTurn` sends `start` on the first content-bearing event, not on subscription, and flushes buffered `state`, `queue`, `compaction`, and `retry` events immediately after.
- **Buffered lifecycle events.** `emitBufferedTurnEvent` pushes these into `TurnStartContext.pendingEvents` while no assistant turn exists, so ordering is preserved.
- **Held errors.** A `message_end` with `stopReason: "error"` sets `pendingError` and `hadError` but emits nothing. `auto_retry_start` and a `compaction_end` with `willRetry` clear it, so a recovered run shows only `retry` or `compaction` frames. `agent_settled` flushes the error if it survived.

Text and thinking deltas accumulate into `parts` through `appendTextPart` and `upsertThinkingPart`; tool events go through `toToolPart` and are cached in `toolInputs` so updates carry the full input. When `queue_update` reports fewer queued prompts, `handle-chat-turn.ts` finalizes the active turn.

### Terminal frames

`completeAssistantTurn` picks a `stopReason` from `startContext.aborted`, `hadError`, or neither, and calls `sendTerminalFrame` when the turn has no content or ended abnormally. `sendTerminalFrame` begins a turn if needed and calls `finalizeAssistantTurn` with `force: true`, which persists the message-id mapping, runs `finalizePlanTurn`, and emits `done`.

Error handling follows the same rule: `runChatTurn` catches, emits `error` (with `runId` only when a turn had started), and then attempts `sendTerminalFrame` with `stopReason: signal.aborted ? "aborted" : "error"`. Every request therefore ends with a `done` frame.

### Follow-up, steering, abort, fork

`queuePromptOnActiveSession` is called from `post-chat.ts` when `streamingBehavior` is set. It finds the live record, checks `session.isStreaming`, prompts with `{ streamingBehavior }`, and returns the current `steering` and `followUp` arrays. The route then streams a single `queue` event and closes, so the original stream keeps ownership of the turn.

`abortActiveSession` calls `abortBash()`, `abortRetry()`, and `abortCompaction()` before `abort()`, and returns `false` when the session is not streaming. `hasLiveSessionRuntime` and `notLiveSessionResponse` back the 409 `not-live` response that hosted deploys use when an isolate has no matching runtime.

Forking exists only on the hosted path: `forkChatHandler` in `apps/web/src/lib/pi/chat-runtime/handlers/fork.ts` rejects non-`durable:` sessions with 400. Local history is linear; a new session is how you branch it.

### Supporting modules

- `apps/web/src/lib/pi/circuit-breaker.ts` wraps `createAgentSessionFromServices`. The breaker is created lazily because `opossum` starts a stats interval in its constructor and Workers forbid timers at module scope. Its fallback logs and throws a "temporarily unavailable" error.
- `apps/web/src/lib/pi/context-filter.ts` exposes `keepLastCustomType`, which the plan-mode extension uses to drop stale mode context messages so only the newest for the active mode survives.
- `apps/web/src/lib/pi/session-paths.ts` defines `HOSTED_EPHEMERAL_SESSION_BASE = "/tmp/.fleet/sessions"` and `resolveHostedUserSessionDir(userId)`. Deployed runtimes write JSONL there because the Worker filesystem is ephemeral.
- `apps/web/src/lib/pi/runtime/command-catalog.ts` builds the slash-command list from `WEB_BUILTIN_SLASH_COMMANDS` in `apps/web/src/lib/pi/slash-commands.ts` plus skill and prompt commands.

## Integration points

| Direction | Interface |
| --- | --- |
| Route in | `postChatHandler` calls `handleChatTurn` with `{ body, signal, recorder, runtimeContext, prompt, requestId }` |
| Persistence out | `syncPiSessionMirrorSafely` after `waitForIdle`; `releaseRuntime` triggers disposal |
| Policy in | `applyPlanMode` and `applyWorkspaceToolRestriction` per request; `CHAT_TOOL_ALLOWLIST` at creation |
| Sandbox in | `resolveDaytonaWorkspaceForUser` mutates `AppRuntimeContext.workspaceFS` and `workspaceRoot` |
| Stream out | `encodeEvent` in `apps/web/src/lib/pi/server-shared.ts` writes one JSON line per event |
| Provenance out | `params.recorder.record(event)` inside the generator's `send` |

## Entry points for modification

| Change | File |
| --- | --- |
| Turn order (mirror before finalize, plan event before prompt) | `apps/web/src/lib/pi/handle-chat-turn.ts` |
| Runtime reuse rules, TTL, concurrency cap | `apps/web/src/lib/pi/server-runtime.ts` |
| New streamed event or field | `apps/web/src/lib/pi/server-chat-stream.ts` plus `packages/pi-protocol/src/chat-protocol.ts` and `chat-protocol.zod.ts` |
| Error and retry semantics | `handleSessionEvent` in `apps/web/src/lib/pi/server-chat-stream.ts` |
| Session directory choice | `getSessionDir` in `apps/web/src/lib/pi/server-shared.ts` |
| Circuit-breaker thresholds | `apps/web/src/lib/pi/circuit-breaker.ts` |

## Key source files

| File | Role |
| --- | --- |
| `apps/web/src/lib/pi/handle-chat-turn.ts` | Turn generator and teardown |
| `apps/web/src/lib/pi/server-runtime.ts` | Creation, reuse, retention, eviction, queueing, question answers |
| `apps/web/src/lib/pi/server-chat-stream.ts` | Event translation, turn begin/complete/finalize, terminal frame |
| `apps/web/src/lib/pi/runtime/active-sessions.ts` | `ActiveSessionRecord` registry |
| `apps/web/src/lib/pi/server.ts` | Route-facing barrel |
| `apps/web/src/lib/pi/circuit-breaker.ts` | Session creation breaker |
| `apps/web/src/lib/pi/context-filter.ts` | Mode-context filtering helper |
| `apps/web/src/lib/pi/session-paths.ts` | Hosted ephemeral session paths |

Related pages: [Systems](systems) · [Durable agent runtime](systems--durable-agent-runtime) · [Session persistence](systems--session-persistence) · [Chat API](apps--web--chat-api) · [Pi integration](apps--web--pi-integration) · [Modes and plan mode](features--modes-and-plan-mode)
