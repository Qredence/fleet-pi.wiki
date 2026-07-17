# Chat

The chat feature is the primary user-facing surface of Fleet Pi. It implements a streaming NDJSON chat protocol between the browser and the Pi AI coding agent runtime, with session persistence, follow-up queuing, abort flow, and memory recall.

## Purpose

Provide a coding-agent chat interface where users send prompts to a Pi agent session and receive streaming responses that include text deltas, thinking blocks, tool executions, plan updates, and compaction events.

## Key source files

| File | Role |
|---|---|
| `apps/web/src/lib/pi/use-pi-chat.ts` | Main React hook orchestrating chat lifecycle |
| `apps/web/src/lib/pi/chat-stream-state.ts` | NDJSON event application to message state |
| `apps/web/src/lib/pi/chat-client.ts` | HTTP client for all `/api/chat/*` endpoints |
| `apps/web/src/lib/pi/use-chat-storage.ts` | Session metadata persistence in localStorage |
| `apps/web/src/lib/pi/use-chat-view.ts` | Computed UI state (session labels, suggestion chips) |
| `apps/web/src/lib/pi/chat-fetch.ts` | Low-level NDJSON stream reader and fetch helpers |
| `apps/web/src/lib/pi/handle-chat-turn.ts` | Server-side stream turn logic |
| `apps/web/src/routes/api/chat.ts` | Server route handler for `/api/chat` |

## How it works

### Streaming NDJSON

When the user sends a message, the browser issues a `POST /api/chat` request with a JSON body containing the message text, optional session metadata, and mode flags. The server responds with a streaming HTTP response where each line is a JSON event.

The `chat-fetch.ts` module's `readChatStream` function reads the response body line by line, parses each line as JSON, and calls the `onEvent` callback. Event types include:

- **`start`**: Signals the beginning of a new assistant turn. Contains the assistant ID, session file path, and session ID. The state transition creates a new empty assistant message.
- **`delta`**: Appends text to the current assistant message. The streaming state machine calls `appendAssistantDelta` to add text to the last assistant message's text part.
- **`thinking`**: Updates or creates a thinking part on the current assistant message. Shows the model's reasoning process.
- **`tool`**: Appends a tool call part to the current assistant message. Tool parts include read, write, edit, bash, and plan operations.
- **`queue`**: Reports steering and follow-up queue states, allowing the UI to display queued follow-up prompts.
- **`plan`**: Carries a plan label string that the UI displays as a plan status indicator.
- **`state`**: Carries the Pi agent's internal state name, translated to a human-readable activity label.
- **`compaction`**: Reports compaction start/finish phases.
- **`retry`**: Reports retry attempts when the agent's generation fails.
- **`done`**: Final event containing the complete assistant message object. Resets queue state and clears activity label.

### State machine

The browser-side state is managed by a `ChatStreamTransition` structure in `chat-stream-state.ts`:

```
ChatStreamTransition = {
  assistantId: string | null   // active assistant message ID
  snapshot: {
    activityLabel: string | undefined
    messages: ChatMessage[]
    planLabel: string | undefined
    queue: QueueState
    sessionMetadata: ChatSessionMetadata
  }
}
```

The `applyChatStreamEvent` function is a pure reducer: given a transition and an event, it returns the next transition. This makes the streaming logic testable and predictable.

### Session persistence

Session state is split between browser and server:

- **Browser**: `use-chat-storage.ts` persists `ChatSessionMetadata` (`sessionFile` and `sessionId`) in localStorage under `fleet-pi-chat-sessions`. The stored metadata survives page refreshes. It also persists the chat mode (`fleet-pi-chat-mode`).
- **Server**: Pi sessions are persistent JSONL files on the server filesystem. The browser stores only enough metadata to resume a session.

On page load, the hook calls `client.loadSession(storedSession)` with the stored metadata. The server looks up the session file and returns the message history. If the session file is invalid, outside the project root, or missing, the server starts a fresh project-scoped session.

### Transcript hydration

After page refresh, the browser:

1. Reads stored session metadata from localStorage.
2. Calls `GET /api/chat/session?sessionFile=<path>&sessionId=<id>`.
3. Receives the full message array and sets it as the initial state.
4. Sets an activity label like "Started a fresh Pi session" if the session was recreated.

This process is handled by the `loadActiveSession` effect in `use-pi-chat.ts`. During hydration, `setStatus("ready")` is set, and any previous abort controller is cancelled.

### Follow-up queuing

The server supports queuing follow-up prompts. When the user sends a new prompt while the assistant is still streaming, the server holds it in a queue. The `queue` NDJSON event reports:

```typescript
queue: {
  steering: string[]    // steering mode prompts
  followUp: string[]    // follow-up prompts
}
```

The `usePiChat` hook tracks queue state via `queueRef` and `setQueueSynced`. The UI displays the queue status as an activity label (e.g. "1 follow-up queued"). When a turn completes (`done` event), the queue resets to `EMPTY_QUEUE_STATE`.

### Abort flow

The user can stop the current generation by clicking a stop button. This calls `client.abortSession()` which POSTs to `/api/chat/abort`, and also calls `abortRef.current.abort()` to cancel the HTTP request. The state transitions back to `ready` with an empty queue.

The abort controller is stored in a ref (`abortRef`) and is also cancelled in the cleanup effect when the component unmounts.

### Memory recall

The chat feature integrates with the agent workspace's memory system. Durable project memory files live in `agent-workspace/memory/project/`:

- `architecture.md`
- `decisions.md`
- `preferences.md`
- `open-questions.md`
- `known-issues.md`

These files are loaded by the Pi runtime as context and are updated through `workspace_write` tool calls during chat. The chat UI itself does not directly manage memory; it flows through the Pi session context system.

### Forbidden session recovery

When the server returns a 403 for a session that is outside the project root or otherwise forbidden, the `usePiChat` hook runs `runForbiddenSessionRecovery` which:

1. Stores the current messages as a fallback.
2. Creates a new session.
3. Resends the last user message.
4. Updates the session metadata.

This ensures the user does not lose their work when session boundaries change.

## Integration points

- **Pi runtime**: The chat endpoint creates `AgentSessionRuntime` instances via `createSessionServices` and `handleChatTurn`.
- **Plan mode**: The `mode` field in the chat request activates plan mode on the server.
- **Daytona sandbox**: The chat client optionally sends `x-daytona-api-key` header for sandbox operations.
- **OpenUI**: The chat client renders OpenUI blocks emitted by the Pi agent within the message stream.
- **Memory**: Chat sessions load workspace memory context through the Pi runtime's resource loader.

## Entry points for modification

- To change the NDJSON protocol or add new event types: edit `@workspace/pi-protocol` schemas and `chat-stream-state.ts`.
- To change session creation or resumption logic: edit `apps/web/src/lib/pi/handle-chat-turn.ts` and `apps/web/src/routes/api/chat.ts`.
- To change the browser-side message rendering: edit the chat components in `packages/hax-design/src/components/agent-elements/`.
- To change session storage behavior: edit `apps/web/src/lib/pi/use-chat-storage.ts`.
- To change suggestion chips: edit `apps/web/src/lib/pi/use-chat-view.ts`.
