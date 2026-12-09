# Transcript and events

Active contributors: Zachary Bensalem

The transcript is an array of `ChatMessage`, each carrying `ChatMessagePart` values. It is not streamed as a whole: a turn emits `ChatStreamEvent` frames, and a pure reducer folds them into the message array. This page fixes both shapes and the path between them.

## Purpose

- Name the message and part types the UI renders.
- List the event union and what each frame does to state.
- Explain server translation and client folding.
- Document the terminal-frame guarantee and the retry and compaction phases.

## Message shape

| Type | Fields | Notes |
| --- | --- | --- |
| `ChatMessage` | `id`, `role`, `parts`, `createdAt?`, `experimental_attachments?` | `role` is only `"user"` or `"assistant"`; tool results are parts, never messages |
| `ChatTextPart` | `{ type: "text", text }` | The model's prose |
| `ChatErrorPart` | `{ type: "error", title?, message }` | An assistant message part, not a banner |
| `ChatToolPart` | `{ type, toolCallId?, state?, input?, output?, result?, ... }` | `type` is `tool-<toolName>`; the open index signature allows per-tool fields |
| `ChatStatus` | `"ready" \| "submitted" \| "streaming" \| "error"` | Drives the composer and the send-versus-queue decision |

`ChatToolPart` deliberately has no closed shape. `toToolPart` in `apps/web/src/lib/pi/server-utils.ts` produces `type: tool-${toolName}` and one of `input-available`, `output-available`, or `output-error`. The plan card uses the same mechanism with a fixed name, `tool-PlanWrite`, built by `createPlanToolPart` in `apps/web/src/lib/pi/plan-state.ts`.

## Event union

`ChatStreamEvent` in `packages/pi-protocol/src/chat-protocol.ts` is a discriminated union. `ChatStreamEventSchema` in `packages/pi-protocol/src/schemas/chat.ts` mirrors it as a `z.union` for validation and OpenAPI generation.

| Frame | Payload | Effect |
| --- | --- | --- |
| `start` | `id`, `runId`, `sessionId`, plus optional `sessionFile`, `sessionReset`, `diagnostics`, `workspace`, `thinkingLevel` | Creates the assistant message and sets the activity label |
| `delta` | `text`, `messageId?` | Appends text to the trailing text part |
| `thinking` | `text`, `messageId?` | Upserts a thinking part |
| `tool` | `part`, `messageId?` | Upserts a tool part by `toolCallId` |
| `plan` | `mode`, `executing`, `completed`, `total`, `message?`, `state` | Sets only `planLabel` from `message`; the client does not store `ChatPlanState` |
| `state` | `name` (`agent_start`, `agent_end`, `agent_settled`, `turn_start`, `turn_end`, `message_start`, `message_end`), `message?` | Sets the activity label via `labelForState` |
| `queue` | `steering`, `followUp` | Replaces the queue state |
| `compaction` | `phase: "start"` with `reason`, or `phase: "end"` with `reason`, `aborted`, `willRetry`, `errorMessage?` | Sets the compaction label |
| `retry` | `phase: "start"` with `attempt`, `maxAttempts`, `delayMs`, `errorMessage`, or `phase: "end"` with `success`, `attempt`, `finalError?` | Sets the retry label |
| `done` | `runId`, `message`, `sessionId`, `sessionFile?`, `sessionReset?`, `stopReason?` | Finalizes the transcript and ends the turn |
| `error` | `message`, `runId?` | Adds an error part; a `done` follows |

`stopReason` is absent on a normal finish, `"aborted"` when the user stopped, and `"error"` when the run failed. Absent is the backward-compatible default because older servers never set it.

## How it works

### Server translation

`handleSessionEvent` in `apps/web/src/lib/pi/server-chat-stream.ts` maps Pi's event bus one-to-one:

- `text_delta` becomes `delta`; `thinking_delta` becomes `thinking`.
- `tool_execution_start`, `tool_execution_update`, and `tool_execution_end` all become `tool`, carrying the full cached input from `toolInputs`.
- `queue_update` becomes `queue`.

Three behaviors are deliberate and easy to break. **Deferred `start`**: `beginAssistantTurn` sends `start` on the first content-bearing event rather than on subscription, then flushes buffered events. **Buffered lifecycle events**: while no assistant turn exists, `emitBufferedTurnEvent` appends `state`, `queue`, `compaction`, and `retry` to `TurnStartContext.pendingEvents` to preserve order. **Held errors**: a `message_end` with `stopReason: "error"` sets `pendingError` and `hadError` without emitting; `auto_retry_start` and a `compaction_end` with `willRetry` clear it, so a recovered run shows only `retry` or `compaction`, and `agent_settled` flushes any survivor.

`encodeEvent` in `apps/web/src/lib/pi/server-shared.ts` writes one JSON line per frame. The route sets `Content-Type: application/x-ndjson`, no-cache, and `X-Content-Type-Options: nosniff`.

### Client folding

`readChatStream` in `apps/web/src/lib/pi/chat-fetch.ts` reads the body and splits on newlines. For `start`, `done`, `error`, `plan`, `state`, `tool`, `queue`, `compaction`, and `retry` it validates against `ChatStreamEventSchema`; for `delta` and `thinking` it skips Zod and casts, because those are the high-frequency frames and a pure JSON parse is several times cheaper. The reader also tracks an optional `sequenceNumber` per session and event type and logs a gap warning. That field is not in the protocol type today, so a future server can add it without a client change.

`applyChatStreamEvent(transition, event)` in `apps/web/src/lib/pi/chat-stream-state.ts` is the only place messages change. It takes `{ assistantId, snapshot }` and returns the same shape, where `snapshot` holds `messages`, `queue`, `planLabel`, `activityLabel`, and `sessionMetadata`. Returning a new snapshot keeps the reducer testable.

Part manipulation lives in `apps/web/src/lib/pi/chat-message-helpers.ts`: `createTextMessage`, `appendTextPart`, `upsertToolPart`, `createThinkingToolPart`, `upsertThinkingPart`, `finalizeThinkingToolParts`, plus assistant-specific wrappers. The `upsert` naming is intentional: a tool may emit several updates with the same `toolCallId`, and each replaces the previous part.

### Terminal frames

Every request ends with `done`. `completeAssistantTurn` picks a `stopReason` from `startContext.aborted`, `hadError`, or neither, and calls `sendTerminalFrame` when the turn produced no content or ended abnormally. `sendTerminalFrame` starts a turn if none exists and calls `finalizeAssistantTurn` with `force: true`, which persists the message-id mapping, runs `finalizePlanTurn`, and emits `done`. The error path matches: `runChatTurn` catches, emits `error` with `runId` only when a turn had started, then attempts `sendTerminalFrame` with `stopReason: signal.aborted ? "aborted" : "error"`. An `error` frame without a following `done` therefore means a dropped connection, not a server bug.

### Durable path

On hosted turns the transcript is the Durable Object, so events are derived rather than emitted live. `apps/web/src/lib/pi/durable/durable-events.ts` compares two `DurableConversationSnapshot` views with `createDurableViewDiff`, then `eventsFromConversationView(view, diff)` produces `delta`, `tool`, and plan frames. `messagesFromEntries` builds a full array for hydration, and `assistantMessageFromDiff` builds one assistant message from changed text keys and tool calls. `compactionEvents` reads `docs["pi.live"]` compactions and emits `compaction` frames with `willRetry` and `errorMessage`, and `normalizeDurableToolName` maps `Read`, `Write`, `Edit`, and `Bash` to their lowercase names so the same renderers apply.

## Event flow

```mermaid
sequenceDiagram
    participant Pi as Pi session
    participant Srv as server-chat-stream
    participant Enc as encodeEvent
    participant Rd as readChatStream
    participant Red as applyChatStreamEvent
    participant UI as Transcript
    Pi->>Srv: text_delta / tool_execution_* / queue_update
    Srv->>Srv: buffer state, retry, compaction
    Srv->>Enc: start then content frames
    Enc-->>Rd: NDJSON lines
    Rd->>Rd: Zod for structural frames, parse for delta
    Rd->>Red: one event at a time
    Red-->>UI: messages, labels, queue
    Srv->>Enc: done with stopReason
    Enc-->>Red: final frame
    Red-->>UI: thinking parts finalized
```

## Integration points

| Direction | Interface |
| --- | --- |
| Protocol out | `ChatStreamEvent`, `ChatMessage`, `ChatMessagePart` |
| Validation | `ChatStreamEventSchema` in `packages/pi-protocol/src/schemas/chat.ts` |
| Server in | `handleSessionEvent` and `finalizeAssistantTurn` in `apps/web/src/lib/pi/server-chat-stream.ts` |
| Client in | `readChatStream` then `applyChatStreamEvent` |
| Render out | `GenerativeTextRenderer` for text parts, `PI_TOOL_RENDERERS` for tool parts |

## Entry points for modification

| Change | File |
| --- | --- |
| Add a frame type | `packages/pi-protocol/src/chat-protocol.ts`, `packages/pi-protocol/src/schemas/chat.ts`, then `applyChatStreamEvent` |
| Change how a frame mutates parts | `apps/web/src/lib/pi/chat-stream-state.ts` |
| Change part construction | `apps/web/src/lib/pi/chat-message-helpers.ts` |
| Change Pi-to-frame mapping | `apps/web/src/lib/pi/server-chat-stream.ts` |
| Change Durable derivation | `apps/web/src/lib/pi/durable/durable-events.ts` |
| Change validation cost | `readChatStream` in `apps/web/src/lib/pi/chat-fetch.ts` |

## Key source files

| File | Role |
| --- | --- |
| `packages/pi-protocol/src/chat-types.ts` | Message and part types |
| `packages/pi-protocol/src/chat-protocol.ts` | Event union |
| `packages/pi-protocol/src/schemas/chat.ts` | Zod mirror |
| `apps/web/src/lib/pi/server-chat-stream.ts` | Translation and finalization |
| `apps/web/src/lib/pi/chat-stream-state.ts` | Client reducer |
| `apps/web/src/lib/pi/chat-fetch.ts` | Stream reader |
| `apps/web/src/lib/pi/chat-message-helpers.ts` | Part builders |
| `apps/web/src/lib/pi/durable/durable-events.ts` | Durable derivation |

Related: [Primitives](primitives) · [Session and run](primitives--session-and-run) · [Chat](features--chat) · [Chat API](apps--web--chat-api) · [Pi protocol](packages--pi-protocol) · [Chat runtime](systems--chat-runtime)
