# Chat runtime

Active contributors: Zachary Bensalem

The chat runtime is the local and legacy execution path for one chat turn. It turns an HTTP request into a Pi `AgentSessionRuntime`, streams normalized NDJSON events to the browser, and keeps a warm runtime alive for follow-up turns. The hosted path that bypasses it is described in [Durable agent runtime](systems--durable-agent-runtime).

## Purpose

- Execute one user prompt against a Pi coding-agent session.
- Reuse live runtimes across turns instead of rebuilding Pi services.
- Normalize Pi's raw `AgentSessionEvent` stream into the browser-facing `ChatStreamEvent` union.
- Provide abort, follow-up steering, question resolution, and a bounded failure mode.
- Persist the canonical JSONL transcript and mirror it to Neon best effort.

## Directory layout

| Path | Role |
| --- | --- |
| `apps/web/src/lib/pi/handle-chat-turn.ts` | Turn orchestrator and async event generator |
| `apps/web/src/lib/pi/server-runtime.ts` | Runtime cache, creation, retention, abort, questions |
| `apps/web/src/lib/pi/server-chat-stream.ts` | Pi event to `ChatStreamEvent` normalization |
| `apps/web/src/lib/pi/server-shared.ts` | Session directory, diagnostics, NDJSON encoding |
| `apps/web/src/lib/pi/server-sessions.ts` | JSONL open/create/list/hydrate |
| `apps/web/src/lib/pi/circuit-breaker.ts` | Session creation breaker options |
| `apps/web/src/lib/pi/plan-mode.ts` | Mode tool sets and plan extension |
| `apps/web/src/lib/pi/runtime/active-sessions.ts` | Process-local active session record map |

## Key abstractions

| Abstraction | Owner | Meaning |
| --- | --- | --- |
| `AgentSessionRuntime` | Pi | Live session, services, model, tool set |
| `ActiveSessionRecord` | `runtime/active-sessions.ts` | Cached runtime plus last-used time and disposal timer |
| `AssistantTurnState` | `server-chat-stream.ts` | Accumulated parts, tool inputs, run id, thinking text |
| `TurnStartContext` | `server-chat-stream.ts` | Buffered events, diagnostics, first-start flag, abort state |
| `ChatStreamEvent` | `@workspace/pi-protocol` | `start`, `delta`, `thinking`, `tool`, `queue`, `compaction`, `retry`, `state`, `plan`, `error`, `done` |
| `ChatRuntimeMetadata` | `server-runtime.ts` | Session identity, mode, plan action, user |

## How it works

### Turn orchestration

`handleChatTurn` is an async generator. It resolves `AppRuntimeContext`, takes the prompt from `params.prompt` or `body.message`, trims it, and runs it through `sanitizePii`. An empty prompt throws `Missing message`.

The generator starts `runChatTurn` as a promise and bridges it to the consumer with a `pending` array plus a `notify` resolver. Every event is recorded with the provenance recorder before being queued. The generator drains the queue, waits for a notification when empty, and exits only after the turn promise settles. This preserves backpressure without buffering the whole turn.

### Runtime creation

`createPiRuntime` first checks `runtimeRecords` for a usable runtime matching the request. With no `sessionFile`, any matching record is reused. With a session file, reuse requires `isUsableSessionFile`, which checks existence and that the real path stays inside the resolved session directory.

On a miss it:

1. Resolves Daytona state (`resolveDaytonaWorkspaceForUser`) and derives `ChatWorkspaceStatus`.
2. Calls `createSessionServices`, which scrubs org provider keys on deployed surfaces, bootstraps the workspace, builds `SettingsManager`, and registers OCC plus custom providers.
3. Creates or opens the `SessionManager` and tracks Daytona sessions when enabled.
4. Calls `createAgentSessionRuntime` with a factory that resolves model and thinking level, applies runtime auth, and fires `createAgentSessionFromServices` through the circuit breaker.
5. Tracks the runtime, reconciles OCC models, stores workspace status, applies plan mode, and applies the workspace tool restriction.

### Runtime records and TTL

`trackRuntime` inserts or updates an `ActiveSessionRecord` keyed by Pi session id. Records hold `lastUsedAt`, `sessionFile`, optional `userId`, and a disposal timer.

- `MAX_CONCURRENT_RUNTIMES` is 50. At the cap, `getOldestIdleRuntime` evicts the least recently used record that has no disposal timer.
- `RUNTIME_TTL_MS` defaults to 600,000 ms and is overridable with `FLEET_PI_RUNTIME_TTL_MS`.
- `retainPiRuntime` cancels a pending disposal and returns a release function that reschedules it.
- Disposal clears plan state, deletes the record, untracks Daytona, releases the user sandbox when no session remains, and disposes the runtime.
- Replacing a runtime for the same session uses `disposeReplacedRuntime`, which keeps the record and sandbox.

### Event normalization

`handleSessionEvent` is a pure reducer over `AssistantTurnState`. It maps:

- `message_update.text_delta` to accumulated text plus a `delta` event.
- `message_update.thinking_delta` to a thinking part plus a `thinking` event.
- tool execution start/update/end to a tool part plus a `tool` event.
- `queue_update`, `compaction_*`, and `auto_retry_*` to their buffered events.
- `agent_settled` to a `state` event and, if held, an `error` event.
- assistant `stopReason: "error"` to `pendingError`, held until settlement so a retry or compaction can recover the run.

`beginAssistantTurn` emits the `start` frame lazily on the first content event and flushes buffered state. `finalizeAssistantTurn` persists the chat message-id mapping, finalizes the plan turn, and emits `done` with the assembled `ChatMessage`. `sendTerminalFrame` guarantees every request ends with `done`, even on abort or early error.

### Queue, abort, and questions

- `queuePromptOnActiveSession` sends a prompt with `streamingBehavior: "steer"` or `"followUp"` while the session is streaming, returning the current queue contents.
- Abort listeners call `session.abort()`; `abortActiveSession` additionally aborts bash, retries, and compaction.
- `answerChatQuestion` resolves plan decisions against the live runtime and questionnaire answers against the bounded plan-state map. Missing runtime or stale tool call ids return `ok: false` rather than throwing.

### Circuit breaker

`circuit-breaker.ts` wraps session creation in `opossum` with a 50% error threshold, five-request volume threshold, 30-second reset and timeout. It is created lazily because Workers forbid timers in module scope. Trips are logged and surface as a "temporarily unavailable" error.

### Runtime capacity

The process owns one runtime map. Capacity is enforced per isolate, not globally. On hosted Workers this means each isolate can hold up to 50 runtimes and the browser may land on an isolate without a live session; `notLiveSessionResponse` returns HTTP 409 with `error: "not-live"`. The client treats that as a cold start, not a failure.

## Turn sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant R as /api/chat
    participant H as handleChatTurn
    participant S as createPiRuntime
    participant P as Pi session
    C->>R: POST ChatRequest (NDJSON expected)
    R->>H: prompt + signal + recorder
    H->>H: sanitizePii, reject empty
    H->>S: createPiRuntime(context, body, model)
    S->>S: reuse record or build services
    S->>P: createAgentSessionRuntime
    S-->>H: runtime + diagnostics + workspace
    H->>P: subscribe(events)
    H->>P: prompt(text)
    loop stream
        P-->>H: AgentSessionEvent
        H->>H: handleSessionEvent -> ChatStreamEvent
        H-->>C: yield frame
    end
    P-->>H: agent_settled
    H->>P: waitForIdle
    H->>H: mirror JSONL, completeAssistantTurn
    H-->>C: done
    H->>S: release runtime (TTL disposal)
```

## Integration points

- `/api/chat` authenticates and routes; see [Chat API](apps--web--chat-api).
- `createSessionServices` is shared with model listing, settings, and resources; see [Pi integration](apps--web--pi-integration).
- Plan and harness tool sets come from `plan-mode.ts`; see [Modes and plan mode](features--modes-and-plan-mode).
- Model resolution is described in [Provider and model catalog](systems--provider-model-catalog).
- Transcript persistence and mirroring are described in [Session persistence](systems--session-persistence).

## Key source files

| File | Responsibility |
| --- | --- |
| `apps/web/src/lib/pi/handle-chat-turn.ts` | Generator bridge, turn lifecycle, abort and error paths |
| `apps/web/src/lib/pi/server-runtime.ts` | Cache, creation, reuse, capacity, questions, plan application |
| `apps/web/src/lib/pi/server-chat-stream.ts` | Event reducer, buffering, terminal frames |
| `apps/web/src/lib/pi/server-shared.ts` | Session directory, diagnostics, encoder |
| `apps/web/src/lib/pi/server-sessions.ts` | JSONL session lifecycle |
| `apps/web/src/lib/pi/circuit-breaker.ts` | `opossum` configuration |
| `apps/web/src/lib/pi/runtime/active-sessions.ts` | Record map and per-user lookup |
| `apps/web/src/lib/pi/runtime/session-factory.ts` | Services, auth, provider registration |
| `apps/web/src/lib/pi/runtime/model-catalog.ts` | Selection and defaults |

## Entry points for modification

- Change turn semantics in `handle-chat-turn.ts`; keep the terminal-frame guarantee.
- Change stream shape in `server-chat-stream.ts` and `packages/pi-protocol/src/chat-protocol.ts` together.
- Change capacity or TTL through `server-runtime.ts` and `FLEET_PI_RUNTIME_TTL_MS`.
- Change abort behavior in `abortActiveSession` or the signal listener.
- Add a new cached field to `ActiveSessionRecord` in `runtime/active-sessions.ts`, then clean it up in `disposeRuntimeRecord`.

## Related links

[Chat](features--chat) · [Chat API](apps--web--chat-api) · [Pi integration](apps--web--pi-integration) · [Durable agent runtime](systems--durable-agent-runtime) · [Provider and model catalog](systems--provider-model-catalog) · [Session persistence](systems--session-persistence)
