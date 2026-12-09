# Chat

Active contributors: Zachary Bensalem

The chat column is the product: one transcript of `ChatMessage` parts, a composer that can hold a model-aware send until the picker settles, and a stream that survives panel changes. This page covers the client behavior and the server contract behind `POST /api/chat`.

## Purpose

Chat does four things:

- renders assistant text, thinking blocks, and tool cards from a single parts array;
- streams one turn as newline-delimited JSON, applying each frame to a pure reducer;
- keeps the session alive across reloads with `fleet-pi-chat-session` in `localStorage`;
- lets a user stop, queue a follow-up, or fork a hosted conversation without losing the transcript.

## Key abstractions

| Name | Defined in | Meaning |
| --- | --- | --- |
| `usePiChat(model, mode, options)` | `apps/web/src/lib/pi/use-pi-chat.ts` | Returns `messages`, `status`, `error`, `queue`, `planLabel`, `activityLabel`, `sessions`, `sendMessage`, `stop`, `resumeSession`, `startNewSession`, `forkSession`, `answerQuestion` |
| `applyChatStreamEvent(transition, event)` | `apps/web/src/lib/pi/chat-stream-state.ts` | Pure reducer from one `ChatStreamEvent` to a new snapshot |
| `ChatTransition` | `apps/web/src/lib/pi/chat-stream-state.ts` | `{ assistantId, snapshot }`; `snapshot` holds `messages`, `queue`, `planLabel`, `activityLabel`, `sessionMetadata` |
| `ChatPanel` | `apps/web/src/lib/pi/chat-panel.tsx` | `UiErrorBoundary` around `FleetPiAgentChat` with `onSend`, `onStop`, `onQuestionAnswer`, `onOpenUIAction` |
| `readChatStream` | `apps/web/src/lib/pi/chat-fetch.ts` | Reads NDJSON, fast-paths `delta`/`thinking` JSON, Zod-validates the rest |
| `queueFollowUp` | `apps/web/src/lib/pi/use-pi-chat-messaging.ts` | Sends `steeringBehavior` while streaming instead of starting a turn |
| `useSendWhenModelReady` | `apps/web/src/lib/pi/use-send-when-model-ready.ts` | Holds a submit until `isModelPickerReady` is true |
| `chatClient` | `apps/web/src/lib/pi/chat-client.ts` | One method per route: `streamMessage`, `abortSession`, `loadSession`, `listSessions`, `forkSession`, and the rest |

## How it works

A completed turn: the user message, a tool card for `read`, and the streamed Markdown answer, with follow-up suggestion pills below.

![Fleet Pi transcript with a tool card](../images/web-chat-transcript.png)

### From keystroke to transcript

```mermaid
sequenceDiagram
    participant U as User
    participant IB as InputBar
    participant H as usePiChat
    participant C as chatClient
    participant R as /api/chat
    participant Red as applyChatStreamEvent
    U->>IB: type and submit
    IB->>H: onSend → sendWhenModelReady
    H->>H: status streaming? queueFollowUp
    H->>C: streamMessage(body)
    C->>R: POST NDJSON
    R-->>C: start, delta, tool, plan, done
    C->>Red: one event per frame
    Red-->>H: messages, queue, planLabel
    H-->>IB: status back to ready
```

`sendMessage` checks `status`. A `submitted` status returns early so a double submit cannot start two runs. A `streaming` status calls `queueFollowUp`, which posts the same body with a `steeringBehavior`; the server replies with a single `queue` frame and the original stream keeps ownership. Otherwise it calls `chatClient.streamMessage` and iterates the frames.

Every frame goes through `handleStreamEvent`, which wraps `applyChatStreamEvent`. The reducer is pure: it takes the previous snapshot and returns a new one, rebuilding only the assistant message identified by `transition.assistantId`. A `start` frame creates that message. `delta` appends to the trailing text part and `thinking` upserts a thinking part. `tool` upserts a `tool-<name>` part. `queue` replaces the queue state, `plan` sets `planLabel` from `event.message`, and `state`, `compaction`, and `retry` set `activityLabel`. `done` replaces or appends the final message, resets the queue, stores the new `sessionMetadata`, and clears the activity label unless `stopReason` is `"aborted"`, in which case it reads "Stopped".

### Sending before models load

The composer may render before `GET /api/chat/models` resolves. `useSendWhenModelReady` holds the first submit in a ref and dispatches it once `isModelPickerReady` is true, using the then-current model selection. Subsequent submits during the hold resolve without sending, so the first message is the one that goes out. A failed models request counts as ready because the server resolves a default model itself.

### Session lifecycle

| Stage | What happens |
| --- | --- |
| First load | `apps/web/src/lib/pi/use-chat-storage.ts` reads `fleet-pi-chat-session`; the mount effect calls `client.loadSession` with the stored metadata |
| Stale pointer | A `403` triggers `runForbiddenSessionRecovery`, which starts a new session and toasts "Started a fresh session"; other recoverable errors start fresh silently |
| New session | `startNewSession` clears state and sets the message "Started a fresh Pi session" |
| Resume | `resumeSession({ sessionFile, sessionId })` loads messages and rehydrates metadata |
| Reload | The pointer in `fleet-pi-chat-session` survives; `fleet-pi-chat-sessions` holds the list for the header menu |
| Fork | `forkSession` is offered only when `isDurableSessionId(sessionMetadata.sessionId)` is true |

`getChatSessionScope(mode)` splits stored pointers by mode: `harness` sessions use the `harness` scope, everything else uses `normal`. Switching modes therefore does not silently adopt a Harness session as an Agent session.

### Stop, follow-up, and questions

`stop` calls `client.abortSession`, which reaches `abortActiveSession` on a local runtime (aborting bash, retry, and compaction before the run) or `abortHostedAgentTurn` on a durable conversation. The stream still ends with a `done` frame carrying `stopReason: "aborted"`.

The delivery mode comes from settings. `hostedWhenBusy` in `apps/web/src/lib/pi/hosted-busy-delivery.ts` returns `followUp` for every local session, and for a hosted session returns `followUp` when `steeringMode` is `one-at-a-time` and `steer` otherwise.

When a tool result comes back as a `question`, `apps/web/src/lib/pi/use-pending-question-bar.ts` builds a question bar and `assistantMessageHasPendingQuestion` hides the inline tool. `answerQuestion` posts to `/api/chat/question` with `{ toolCallId, answer }`, resuming the same stream.

### Empty and error states

`packages/hax-design/src/components/agent-elements/agent-chat.tsx` computes `isEmpty = !error && messages.length === 0` and renders an empty state. `ChatPanel` passes `emptyStatePosition: "default"`, and the suggestions it forwards come from `useChatSuggestions`, which switches on mode (Plan and Harness each get their own three) and, in Agent mode, on whether the transcript has any turns yet. An error is rendered as an assistant message with an error part rather than replacing the transcript, so the last successful turn stays readable, and an error suppresses the empty state entirely.

## Integration points

| Direction | Interface |
| --- | --- |
| Shell in | `apps/web/src/routes/index.tsx` passes `messages`, `status`, `error`, `inputBar`, `onSend`, `onOpenUIAction` |
| Server in | `postChatHandler` in `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts`; `handleChatTurn` in `apps/web/src/lib/pi/handle-chat-turn.ts` |
| Protocol | `ChatStreamEvent`, `ChatRequest`, `ChatQuestionAnswer` in `packages/pi-protocol/src/chat-protocol.ts`; `ChatStreamEventSchema` in `packages/pi-protocol/src/schemas/chat.ts` |
| Panels | `RightPanelProvider` reads `chatPanelData` from the same shell state, so a panel cannot fork chat state |
| Analytics | `captureChatSessionStarted` and `captureConversationSaved` in `apps/web/src/lib/pi/use-pi-chat-messaging.ts` |

## Entry points for modification

| Change | File |
| --- | --- |
| How a stream frame mutates the transcript | `apps/web/src/lib/pi/chat-stream-state.ts` |
| Send, queue, or abort semantics | `apps/web/src/lib/pi/use-pi-chat-messaging.ts` |
| Composer slots, model picker, question bar | `packages/hax-design/src/components/fleet-pi/chat/fleet-pi-input-bar.tsx` |
| Transcript layout and empty state | `packages/hax-design/src/components/agent-elements/agent-chat.tsx` |
| Slash command catalog | `apps/web/src/lib/pi/slash-commands.ts` |
| Command palette groups | `packages/hax-design/src/components/fleet-pi/chat-command-palette.tsx` |

## Key source files

| File | Role |
| --- | --- |
| `apps/web/src/lib/pi/use-pi-chat.ts` | Hook composition and lifecycle |
| `apps/web/src/lib/pi/chat-stream-state.ts` | Reducer over `ChatStreamEvent` |
| `apps/web/src/lib/pi/chat-fetch.ts` | Stream reader, validation, error classes |
| `apps/web/src/lib/pi/chat-client.ts` | Route client |
| `apps/web/src/lib/pi/handle-chat-turn.ts` | Server turn generator |
| `apps/web/src/lib/pi/server-chat-stream.ts` | Pi event to `ChatStreamEvent` translation |
| `packages/pi-protocol/src/chat-protocol.ts` | Wire types |
| `packages/hax-design/src/components/fleet-pi/chat/fleet-pi-agent-chat.tsx` | Renderer slots |

Related: [Features](features) · [Modes and plan mode](features--modes-and-plan-mode) · [OpenUI](features--openui) · [Session and run](primitives--session-and-run) · [Transcript and events](primitives--transcript-and-events) · [Chat API](apps--web--chat-api) · [Chat runtime](systems--chat-runtime)
