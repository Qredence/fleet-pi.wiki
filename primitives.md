# Core domain primitives

Fleet Pi's architecture rests on a small set of domain primitives that appear across the browser chat client, the server runtime, the UI layer, and the data store. These types are defined in `@workspace/pi-protocol` (`packages/pi-protocol/src/`) and imported wherever chat data flows.

## Purpose

Establish a shared vocabulary for the core objects that every subsystem manipulates: messages in a conversation, streamed events from the agent, the server-side runtime that owns Pi sessions, tool execution parts that trigger filesystem operations, and session metadata that links browser state to server-side session files.

## ChatMessage

Defined in `packages/pi-protocol/src/chat-types.ts`. A `ChatMessage` is a single turn in a conversation:

```typescript
type ChatMessage = {
  id: string
  role: "user" | "assistant"
  parts: Array<ChatTextPart | ChatErrorPart | ChatToolPart>
  createdAt?: Date | string | number
  experimental_attachments?: Array<{ contentType?: string; url?: string }>
  [key: string]: unknown    // passthrough for future fields
}
```

Each message contains one or more `parts`. A user message typically has a single `ChatTextPart` with the user's prompt. An assistant message may have interleaved text, tool execution, thinking, and error parts.

### Message parts

| Part type | Discriminator | Fields | Purpose |
|---|---|---|---|
| `ChatTextPart` | `type: "text"` | `text: string` | Prose or markdown content |
| `ChatErrorPart` | `type: "error"` | `title?: string`, `message: string` | Error state display |
| `ChatToolPart` | `type: string` | `toolCallId?`, `state?`, `input?`, `output?`, `result?`, plus passthrough | Tool invocation and result |

`ChatToolPart` uses a string discriminator for the type field (e.g., `"tool-Read"`, `"tool-Write"`, `"tool-Edit"`, `"tool-Bash"`) and carries tool-specific `input` and `output` payloads. The `state` field tracks lifecycle: `"pending"`, `"streaming"`, `"success"`, or `"error"`.

## ChatStreamEvent

Defined in `packages/pi-protocol/src/chat-protocol.ts`. The server delivers a streaming NDJSON response where each line is one of these discriminated union events:

```typescript
type ChatStreamEvent =
  | { type: "start"; id: string; runId: string; sessionId: string; sessionFile?: string; sessionReset?: boolean; diagnostics?: string[] }
  | { type: "delta"; text: string; messageId?: string }
  | { type: "tool"; part: ChatToolPart; messageId?: string }
  | { type: "plan"; mode: ChatMode; executing: boolean; completed: number; total: number; message?: string; state: ChatPlanState }
  | { type: "state"; state: { name: "agent_start" | "agent_end" | "turn_start" | "turn_end" | "message_start" | "message_end"; message?: string } }
  | { type: "queue"; steering: string[]; followUp: string[] }
  | { type: "thinking"; text: string; messageId?: string }
  | { type: "compaction"; phase: "start" | "end"; reason: string; aborted?: boolean; willRetry?: boolean; errorMessage?: string }
  | { type: "retry"; phase: "start" | "end"; attempt: number; maxAttempts: number; delayMs: number; errorMessage: string }
  | { type: "done"; runId: string; message: ChatMessage; sessionFile?: string; sessionId: string; sessionReset?: boolean }
  | { type: "error"; message: string; runId?: string }
```

The browser-side `chat-stream-state.ts` module implements `applyChatStreamEvent`, a pure reducer that transforms a `ChatStreamTransition` (containing the current assistant ID, messages, activity label, plan state, and queue) into the next state after applying one event.

### Event flow

A typical assistant turn emits events in this order:

1. `start` -- signals the start of a new assistant turn; the state machine creates a new empty assistant message.
2. Zero or more `delta` events -- incremental text appended to the assistant message.
3. Zero or more `thinking` events -- reasoning tokens from the model.
4. Zero or more `tool` events -- tool call parts appended to the message.
5. Zero or more `state` events -- lifecycle state transitions.
6. Zero or more `queue` events -- updates to the steering/follow-up queue.
7. Zero or more `compaction` / `retry` events -- session management lifecycle.
8. `done` -- final event with the complete assistant message; resets queue and activity state.

On error the stream emits `error` instead of `done`.

## AgentSessionRuntime

Defined in `@earendil-works/pi-coding-agent` (external package, not in pi-protocol). The `AgentSessionRuntime` is the server-side Pi agent instance that owns a session. It is created through `createPiRuntime` in `apps/web/src/lib/pi/server-runtime.ts` and managed by the server runtime layer:

```typescript
// From @earendil-works/pi-coding-agent
interface AgentSessionRuntime {
  session: {
    sessionId: string
    sessionFile: string | undefined
    isStreaming: boolean
    abort(): Promise<void>
    prompt(text: string, options?: { expandPromptTemplates?: boolean; streamingBehavior?: "steer" | "followUp" }): Promise<void>
    getSteeringMessages(): string[]
    getFollowUpMessages(): string[]
    abortBash(): void
    abortRetry(): void
    abortCompaction(): void
  }
  services: { diagnostics: string[] }
  modelFallbackMessage?: string
  dispose(): Promise<void>
}
```

The server holds `AgentSessionRuntime` instances in memory across requests via `runtimeRecords` (a `Map<string, ActiveSessionRecord>`). Each record has a configurable TTL (default 10 minutes) after which the runtime is disposed. Settings saves and provider credential updates hot-reload active runtimes for the affected user.

### Lifetime

1. A user sends a chat request to `/api/chat`.
2. `createPiRuntime` either finds a reusable runtime in the active-records map or creates a new one via `createAgentSessionRuntime`.
3. The runtime processes the prompt and streams NDJSON events back.
4. After the stream ends, `retainPiRuntime` schedules disposal after the TTL.
5. If the same user sends another request before the TTL expires, the runtime is reused (model selection and plan mode are reapplied).

## Tool parts

Pi tool executions are normalized into `ChatToolPart` objects with type discriminators. The four standard Pi tools used by Fleet Pi are:

| Tool part type | Purpose | `input` shape | `output` shape |
|---|---|---|---|
| `tool-Read` | Read file contents | `{ path: string }` | `{ content: string }` |
| `tool-Write` | Write file contents | `{ path: string; content: string }` | `{ ok: boolean }` |
| `tool-Edit` | Apply a diff to a file | `{ path: string; oldStr: string; newStr: string }` | `{ ok: boolean }` |
| `tool-Bash` | Execute a shell command | `{ command: string; cwd?: string }` | `{ stdout: string; stderr: string; exitCode: number }` |

Additional tool types include `tool-Question` (for the Plan mode questionnaire), `tool-Error` (for tool execution failures), and any Pi extension-defined tools (e.g., `subagent`, `web_search`, `daytona_get_status`).

The UI renders tool parts through the `FleetPiToolRenderer` (`packages/hax-design/src/components/fleet-pi/chat/fleet-pi-tool-renderer.tsx`), which delegates to `PI_TOOL_RENDERERS` (`packages/hax-design/src/components/fleet-pi/pi/tool-renderers.tsx`). Each tool type gets a dedicated card component showing input, output, status transitions, and execution metadata.

## Session metadata

`ChatSessionMetadata` (defined in `packages/pi-protocol/src/chat-protocol.ts`) links the browser's local state to the server's JSONL session file:

```typescript
type ChatSessionMetadata = {
  sessionFile?: string   // Path to the JSONL file on the server filesystem
  sessionId?: string     // Pi session ID (UUID)
}
```

The browser persists these two fields in localStorage (via `use-chat-storage.ts`) and sends them with every chat request. The server uses them to:

- Resume an existing Pi session (`sessionFile` points to the JSONL file).
- Find a reusable `AgentSessionRuntime` in memory (matched by `sessionId` or resolved `sessionFile` path).
- Create a fresh session when the metadata is missing, stale, or points outside the project root.

After a successful turn, the `done` event carries updated `sessionFile` and `sessionId` values that the browser stores back to localStorage. This ensures the browser always has the latest session metadata even after compaction or session migration.

## Key source files

| File | What it defines |
|---|---|
| `packages/pi-protocol/src/chat-types.ts` | `ChatMessage`, `ChatMessagePart`, `ChatTextPart`, `ChatErrorPart`, `ChatToolPart` |
| `packages/pi-protocol/src/chat-protocol.ts` | `ChatStreamEvent`, `ChatSessionMetadata`, `ChatPlanState`, `ChatPlanTodo`, `ChatMode`, `ChatThinkingLevel`, all request/response types |
| `packages/pi-protocol/src/chat-protocol.zod.ts` | Zod schemas for every primitive (used for runtime validation and OpenAPI docs) |
| `apps/web/src/lib/pi/server-runtime.ts` | `createPiRuntime`, `retainPiRuntime`, `abortActiveSession`, runtime record management |
| `apps/web/src/lib/pi/chat-stream-state.ts` | `ChatStreamTransition`, `applyChatStreamEvent` pure reducer |
| `packages/hax-design/src/components/fleet-pi/pi/tool-renderers.tsx` | `PI_TOOL_RENDERERS` -- mapping from tool type to React component |

## See also

- [pi-protocol](packages--pi-protocol) -- full type reference
- [Chat feature](features--chat) -- how primitives flow through the chat system
- [Architecture](overview--architecture) -- system design
- [Glossary](overview--glossary) -- terminology
