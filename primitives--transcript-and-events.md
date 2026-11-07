# Transcript and events

Active contributors: Zachary Bensalem

A transcript is the ordered set of messages in a session. An event is a frame emitted while a run is in progress. Fleet Pi maps Pi's native session and runtime events into two wire contracts, both defined in `packages/pi-protocol`. There are exactly two turn runtimes: the local JSONL path owned by `apps/web/src/lib/pi/handle-chat-turn.ts`, and the hosted path owned by the user's `UserPiDurable` Durable Object.

## The two contracts

| Contract | File | Purpose |
| --- | --- | --- |
| `ChatMessage` and parts | `packages/pi-protocol/src/chat-types.ts` | Persisted conversation content, hydrated on refresh |
| `ChatStreamEvent` | `packages/pi-protocol/src/chat-protocol.ts` | Live NDJSON frames during a run |

These are the only definitions. `packages/hax-design` has no local `chat-types.ts`; agent-elements components import `ChatMessage`, `ChatStatus`, and `ChatToolPart` from `@workspace/pi-protocol/chat-types` directly.

`ChatMessage` is intentionally loose to accommodate tool-specific fields:

```ts
type ChatMessage = {
  id: string
  role: "user" | "assistant"
  parts: Array<ChatMessagePart>
  createdAt?: Date | string | number
  experimental_attachments?: Array<{ contentType?: string; url?: string }>
  [key: string]: unknown
}
```

`ChatMessagePart` is either `ChatTextPart`, `ChatErrorPart`, or `ChatToolPart`. A tool part has a `type`, optional `toolCallId`, `state`, `input`, `output`, and `result`, plus tool-specific fields. The UI dispatches by `type`; see [Agent elements](packages--hax-design--agent-elements).

## Event union

`ChatStreamEvent` is discriminated by `type`:

| Type | Payload highlights |
| --- | --- |
| `start` | `id`, `runId`, `sessionId`, optional `sessionFile`, `sessionReset`, `diagnostics`, `workspace`, `thinkingLevel` |
| `delta` | `text`, optional `messageId` |
| `thinking` | `text`, optional `messageId` |
| `tool` | `part: ChatToolPart`, optional `messageId` |
| `plan` | `mode`, `executing`, `completed`, `total`, `message`, `state: ChatPlanState` |
| `state` | `state.name` among agent/turn/message lifecycle names |
| `queue` | `steering[]`, `followUp[]` |
| `compaction` | `start` with `reason`; `end` with `aborted`, `willRetry`, optional error |
| `retry` | `start` with attempt/delay; `end` with success and optional final error |
| `done` | `runId`, final `message`, `sessionId`, optional `sessionFile`, `sessionReset`, `stopReason` |
| `error` | `message`, optional `runId` |

A turn starts with `start`, streams content, and ends with `done` or `error`. `handleChatTurn` in `apps/web/src/lib/pi/handle-chat-turn.ts` guarantees a terminal frame best effort, even when the client disconnects.

## Mapping Pi events

`apps/web/src/lib/pi/server-chat-stream.ts` subscribes to the Pi session and maps raw events. This mapping serves the local JSONL runtime only; the hosted runtime maps its own frames in `apps/web/src/lib/pi/durable/durable-events.ts`.

- `message_update` text deltas become `delta`.
- Thinking deltas become `thinking`.
- `tool_execution_start`, `_update`, and `_end` become `tool` frames. Inputs are cached by `toolCallId` so updates carry the full input.
- `queue_update` becomes `queue`.
- Compaction and retry lifecycle events map to their frames.
- `turn_end` finalizes the assistant message and emits `done`.
- Errors become `error`.

`AssistantTurnState` holds the assistant id (used as message id), parts, thinking text, tool inputs, run id, and an error flag. Queue, compaction, and retry frames that arrive before the first assistant turn are buffered so they never precede `start`.

For hosted sessions, `apps/web/src/lib/pi/durable/durable-events.ts` converts Durable conversation views into the same message and event shapes. The Durable Object emits NDJSON frames directly and the Worker forwards them, so `handleChatTurn` in `apps/web/src/lib/pi/handle-chat-turn.ts` is never in the hosted path.

## Event ordering

```mermaid
sequenceDiagram
    participant Pi as Pi session
    participant Server as server-chat-stream
    participant Client as chat-stream-state
    Pi->>Server: message_update (text)
    Server->>Client: start
    Server->>Client: delta
    Pi->>Server: tool_execution_start
    Server->>Client: tool (pending)
    Pi->>Server: tool_execution_end
    Server->>Client: tool (output-available)
    Pi->>Server: turn_end
    Server->>Client: plan (if active)
    Server->>Client: done (final ChatMessage)
```

`apps/web/src/lib/pi/chat-stream-state.ts` is a pure reducer. It appends deltas, upserts tool parts by `toolCallId`, replaces the optimistic message on `done`, and marks the stream errored on `error`. Keeping it pure makes the entire stream behavior testable without a browser.

## Plan state in the transcript

Plan state is stored as a custom JSONL entry with `customType: "plan-mode"`. On hydration, `restorePersistedPlanState` in `apps/web/src/lib/pi/server-sessions.ts` reads the last entry and `attachPersistedPlanPart` in the same file synthesizes a `tool-PlanWrite` part for the last assistant message. That is why the plan card survives a refresh even though it was not part of the original assistant text.

`createPlanToolPart` in `apps/web/src/lib/pi/plan-state.ts` produces the card payload:

- `type: "tool-PlanWrite"`.
- A stable `toolCallId`, either the pending decision id or `plan-mode-decision-<assistantId>`.
- `input.plan` with title, summary, status, and todos.
- Status `awaiting_approval`, `approved`, or `completed`.

## Transcript hydration

`sessionEntriesToChatMessages` in `apps/web/src/lib/pi/server-sessions.ts` converts JSONL entries to `ChatMessage[]`. It preserves message ids across reloads with a restored id map, so tool cards and plan decisions can be matched after hydration.

The browser calls `GET /api/chat/session` or `POST /api/chat/resume` with the stored pointer. A valid local session returns metadata and messages; an invalid one returns a fresh session and `sessionReset: true`. Session list labels pass through `normalizeSessionLabel` from `packages/pi-protocol/src/session-label.ts` in the same file.

## Hosted transcript specifics

`UserPiDurable` stores entries in SQLite through `@earendil-works/pi-durable`. `apps/web/src/lib/pi/durable/durable-events.ts` provides:

- `eventsFromConversationView` for run events.
- `messagesFromEntries` for resting-state transcript reads.
- `createDurableViewDiff` for incremental views.

The live stream and the persisted transcript therefore share the same wire shapes, even though the storage engine differs. `postChatHandler` in `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts` chooses between the two runtimes: `streamHostedAgentTurn` for `durable:` session ids on Cloudflare, and `handleChatTurn` otherwise. There is no third transcript backend.

## Entry points for modification

To add an event, update the union in `packages/pi-protocol/src/chat-protocol.ts` and `packages/pi-protocol/src/chat-protocol.zod.ts`, map it in `apps/web/src/lib/pi/server-chat-stream.ts` (and `apps/web/src/lib/pi/durable/durable-events.ts` for the hosted runtime), add a reducer branch, and update the UI tool or message renderer. To add a message part, update `packages/pi-protocol/src/chat-types.ts`, the normalization helper under `packages/hax-design/src/components/agent-elements/utils/`, and the renderer.

## Key source files

| File | Purpose |
| --- | --- |
| `packages/pi-protocol/src/chat-types.ts` | Message and part types, including `ChatToolPart` |
| `packages/pi-protocol/src/chat-protocol.ts` | Event union and plan state |
| `packages/pi-protocol/src/session-label.ts` | `normalizeSessionLabel` for session labels |
| `apps/web/src/lib/pi/server-chat-stream.ts` | Local Pi event mapping |
| `apps/web/src/lib/pi/handle-chat-turn.ts` | Local JSONL turn runtime |
| `apps/web/src/lib/pi/durable/durable-events.ts` | Hosted event and transcript conversion |
| `apps/web/src/lib/pi/durable/hosted-agent-turn.ts` | Hosted turn entry point |
| `apps/web/src/lib/pi/chat-stream-state.ts` | Browser reducer |
| `apps/web/src/lib/pi/server-sessions.ts` | JSONL to messages |
| `apps/web/src/lib/pi/plan-state.ts` | Plan card and state transitions |

## Related pages

- [Session and run](primitives--session-and-run)
- [Chat API](apps--web--chat-api)
- [Agent elements](packages--hax-design--agent-elements)
- [Modes and plan mode](features--modes-and-plan-mode)
