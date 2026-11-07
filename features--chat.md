# Chat

Active contributors: Zachary Bensalem

The Chat subsystem is the primary interactive surface of Fleet Pi. It coordinates the end-to-end conversation flow between the developer and the coding agent: capturing user prompts in an adaptive composer, streaming real-time execution events over HTTP, rendering interactive tool cards and thinking blocks, managing pending questionnaires, and hydrating persistent transcripts across browser reloads.

## Purpose

Fleet Pi's chat architecture provides high-transparency agent interaction without the overhead of heavy IDE panels or the opacity of basic conversational LLM wrappers. The chat subsystem is designed to:

- Deliver low-latency, real-time feedback via typed newline-delimited JSON (NDJSON) streaming.
- Make tool execution, file edits, thinking traces, and background retries visually legible and interactive.
- Preserve full conversation continuity and plan state across page reloads and network interruptions.
- Support runtime steering and follow-up queuing when users send prompts during active turns.
- Provide clean session boundaries, including scoped localStorage hydration, session forking, and graceful aborts.

![Fleet Pi chat shell with header pills, composer, and empty transcript](../images/web-chat.png)

## Key abstractions

| Abstraction | Wire or domain representation | Primary location | Purpose |
| --- | --- | --- | --- |
| **`ChatMessage`** | `{ id, role, parts }` | `packages/pi-protocol/src/chat-types.ts` | Transcript message holding polymorphic parts (text, thinking, tools, plan) |
| **`ChatMessagePart`** | Union of `text`, `thinking`, `tool-*` | `packages/pi-protocol/src/chat-types.ts` | Discrete content or execution block within an assistant or user message |
| **`ChatStreamEvent`** | Discriminated union of NDJSON frames | `packages/pi-protocol/src/chat-protocol.ts` | Wire frame emitted during a turn (`start`, `delta`, `tool`, `done`, etc.) |
| **`ChatStreamSnapshot`** | `{ messages, activityLabel, planLabel, queue, sessionMetadata }` | `apps/web/src/lib/pi/chat-stream-state.ts` | Client reducer state holding active transcript and operational status |
| **`QueueState`** | `{ steering: string[], followUp: string[] }` | `packages/pi-protocol/src/chat-protocol.ts` | Queued prompts held by the runtime while an agent turn is actively executing |
| **`ChatWorkspaceStatus`** | `{ toolsAvailable: boolean, reason?: string }` | `packages/pi-protocol/src/chat-protocol.ts` | Tool readiness status sent on turn start (e.g. sandbox warming) |
| **`PendingQuestion`** | In-flight questionnaire prompt (module-local type plus the `pendingQuestions` map) | `apps/web/src/lib/pi/plan-questionnaire.ts` | Awaiting promise blocking agent execution until user provides input |
| **`StoredChatSessions`** | `Record<"normal" \| "harness", ChatSessionMetadata>` | `apps/web/src/lib/pi/use-chat-storage.ts` | Browser localStorage session pointers segregated by operational scope |
| **`normalizeSessionLabel`** | `(label: string) => string` | `packages/pi-protocol/src/session-label.ts` | Trims whitespace and collapses exact half-string duplication, so `"abcabc"` becomes `"abc"` |

## How it works

### Two runtimes behind one route

`apps/web/src/routes/api/chat.ts` is a TanStack Start file route whose `POST` handler calls `postChatHandler` from `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts` directly. There is no intermediate runtime router and no separate deployable unit: `apps/web` is the only Worker, and every API endpoint is a file route under `apps/web/src/routes/`.

`postChatHandler` picks one of two turn runtimes. On Cloudflare, a session that is not addressed by a local `sessionFile` and not carrying a non-`durable:` id goes to the hosted runtime; everything else stays local. The predicate is `isLegacyChatSession` in `apps/web/src/lib/pi/durable/durable-session.ts`.

- **Local JSONL.** `handleChatTurn` in `apps/web/src/lib/pi/handle-chat-turn.ts` runs the Pi session in the Worker, appends to Pi JSONL session files, and maps Pi events to NDJSON frames through `apps/web/src/lib/pi/server-chat-stream.ts`. This is the path for local development and for any session addressed by `sessionFile` or a non-`durable:` id.
- **Hosted.** `streamHostedAgentTurn` in `apps/web/src/lib/pi/durable/hosted-agent-turn.ts` forwards the turn to the user's `UserPiDurable` Durable Object, which owns the transcript in SQLite. This is the path on Cloudflare for `durable:` session ids.

The other chat handlers are plain functions in the same directory, `abort`, `fork`, `new`, `post-chat`, `question`, `resume`, `run`, `runs`, and `session`, mounted by their own routes under `apps/web/src/routes/api/chat/`.

### Sequence diagram: from browser to transcript

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Composer as FleetPiInputBar
    participant Hooks as usePiChat / Messaging
    participant Reducer as applyChatStreamEvent
    participant Client as chatClient (HTTP)
    participant Route as POST /api/chat
    participant Runtime as postChatHandler / handleChatTurn or UserPiDurable
    participant Transcript as AgentChat / MessageList

    User->>Composer: Types prompt & submits
    Composer->>Hooks: onSend({ role: "user", content })
    Hooks->>Hooks: Append optimistic user message
    Hooks->>Transcript: Render user bubble
    Hooks->>Client: streamMessage(ChatRequest, onEvent, signal)
    Client->>Route: POST /api/chat (JSON payload)
    Route->>Runtime: Authenticate & start agent turn
    Runtime-->>Route: Raw AgentSessionEvents

    loop NDJSON Stream (application/x-ndjson)
        Route-->>Client: {"type":"start", "id":"...", "sessionId":"..."}
        Client->>Hooks: onEvent(event)
        Hooks->>Reducer: applyChatStreamEvent(snapshot, event)
        Reducer-->>Hooks: Updated snapshot (new assistant placeholder)
        Hooks->>Transcript: Update UI (activity label, spinner)

        opt Thinking trace
            Route-->>Client: {"type":"thinking", "text":"..."}
            Client->>Hooks: onEvent(event)
            Hooks->>Reducer: Upsert thinking part
            Hooks->>Transcript: Render / update collapsible thinking block
        end

        opt Tool execution
            Route-->>Client: {"type":"tool", "part":{...}}
            Client->>Hooks: onEvent(event)
            Hooks->>Reducer: Upsert tool part (pending/running)
            Hooks->>Transcript: Render FleetPiToolRenderer (bash/edit/read)
        end

        Route-->>Client: {"type":"delta", "text":"..."}
        Client->>Hooks: onEvent(event)
        Hooks->>Reducer: Append text delta
        Hooks->>Transcript: Stream markdown text

        opt Queue / Compaction / Retry / Plan
            Route-->>Client: {"type":"queue"|"compaction"|"retry"|"plan", ...}
            Client->>Hooks: onEvent(event)
            Hooks->>Reducer: Update queue indicators / plan card / state labels
            Hooks->>Transcript: Display status badges & progress
        end
    end

    Route-->>Client: {"type":"done", "message":{...}, "stopReason":...}
    Client->>Hooks: onEvent(event)
    Hooks->>Reducer: Replace assistant message with canonical message
    Hooks->>Hooks: setStatus("ready"), store updated session pointer
    Hooks->>Transcript: Final settled render
```

### The composer and input bar

The chat input interface is anchored by `FleetPiInputBar` in `packages/hax-design/src/components/fleet-pi/chat/fleet-pi-input-bar.tsx`, which wraps the generic `InputBar` primitive from `agent-elements`. The composer incorporates:

- **Mode selector:** An inline pill trigger (`ModeSelector`) allowing users to switch between `agent`, `plan`, and `harness` modes. Switching modes immediately changes tool allowlists and context injection rules for subsequent messages.
- **Model picker:** An inline dropdown (`ModelPicker`) displaying user-curated models. The hook `useSendWhenModelReady` in `apps/web/src/lib/pi/use-send-when-model-ready.ts` buffers input if the user submits while the model catalog is still resolving, dispatching the turn only when selection state settles.
- **Slash command engine:** When a prompt starts with `/`, `useLocalSlashActions` (`apps/web/src/lib/pi/use-local-slash-actions.ts`) checks against client-handled slash commands:
  - `/model` opens the model picker dropdown.
  - `/models`, `/settings`, and `/config` trigger the Settings dialog focused on specific tabs.
  - `/new` or `/session` reset or inspect the active session pointer.
  Local slash commands are consumed in the browser without dispatching a network turn to the LLM. Server-side skills and prompts trigger slash autocompletions sourced from `/api/chat/commands`.
- **Suggestion chips:** Context-sensitive pills rendered above the input via `useChatSuggestions` in `apps/web/src/lib/pi/use-chat-view.ts`. These suggest common next steps (e.g. "Plan a codebase walkthrough" in plan mode, or "Review agent-workspace architecture" in harness mode).
- **Attachment handling:** The `InputBar` supports image and file attachments via `attachedImages` and `attachedFiles` props, clipboard paste events, and drag-and-drop file regions. Staged images include a fullscreen lightbox preview before dispatch.

### Streaming and frame protocol

Chat turns stream from `POST /api/chat` as `application/x-ndjson`. The client consumes the stream using `readChatStream` in `apps/web/src/lib/pi/chat-fetch.ts`, parsing lines against `ChatStreamEventSchema` (`packages/pi-protocol/src/chat-protocol.zod.ts`).

Every frame is reduced into state by `applyChatStreamEvent` in `apps/web/src/lib/pi/chat-stream-state.ts`:

1. **`start`:** Allocates a new empty assistant message with the assigned `id`, captures `sessionId` and `sessionFile`, and sets initial activity labels or sandbox status.
2. **`delta`:** Appends text chunks to the active assistant text part.
3. **`thinking`:** Upserts reasoning tokens into a dedicated thinking part, keeping reasoning separated from conversational text.
4. **`tool`:** Inserts or updates a `ChatToolPart` reflecting execution phase (`running`, `complete`, `error`), command inputs, and tool outputs.
5. **`plan`:** Updates plan summary labels and propagates structured plan items to the active `PlanTool` card.
6. **`state`:** Tracks Pi lifecycle transitions (`agent_start`, `agent_settled`, `turn_start`, `turn_end`).
7. **`queue`:** Updates in-flight steering and follow-up queues.
8. **`compaction`:** Emits start and end phases when session token limits trigger context compaction.
9. **`retry`:** Emits attempt counts and delay intervals when transient provider errors trigger exponential backoff retries.
10. **`done`:** Finalizes the turn by replacing the in-flight assistant message with the canonical, fully-resolved `ChatMessage` object, resetting queue indicators, and persisting session metadata.
11. **`error`:** Surfaces fatal turn errors to the UI.

### Tool cards and thinking blocks

Tool calls are rendered as distinct interactive surfaces rather than raw text logs:

- **Thinking blocks:** Reasoning traces emitted by reasoning-capable models (e.g. Gemini 2.5 Flash Thinking, Claude 3.7 Sonnet) render inside collapsible containers. The UI displays live streaming text with an active spinner, collapsing into a compact summary once the thinking phase settles.
- **Tool renderers:** `FleetPiToolRenderer` in `packages/hax-design/src/components/fleet-pi/chat/fleet-pi-tool-renderer.tsx` inspects `part.toolName` and delegates to specialized components:
  - `BashTool`: Formatted terminal command output with copy actions and exit code badges.
  - `ReadTool` / `EditTool` / `WriteTool`: File path headers with syntax-highlighted diffs and line numbers.
  - `SearchTool`: Glob/grep match previews.
  - `PlanTool`: Numbered steps with completion checkboxes and decision controls.
  - `QuestionTool`: Interactive forms for user input.
  - Generic fallback cards for third-party MCP or experimental tools.

### Activity and state labels

Transient progress is communicated through `activityLabel`, displayed in the chat header and status chrome. Labels reflect:

- Standard agent states (`"Thinking..."`, `"Running bash..."`, `"Applying edit..."`).
- Context management (`"Compacting session"`, `"Compaction finished"`).
- Resiliency events (`"Retrying request 1/3"`).
- Sandbox availability: If a hosted deployment detects that a user has no Daytona credential, `workspaceUnavailableLabel` displays `"Workspace features need a Daytona API key..."`. If a sandbox is still provisioning, it surfaces `"Daytona workspace is still starting..."`.

### Follow-up and steering queue

When a user submits a prompt while a turn is already streaming (`status === "streaming"`), Fleet Pi does not block the user or abort the running turn. Instead, `usePiChatMessaging` routes the input through `queueFollowUp`:

- The message is optimistically appended to the transcript as a user bubble.
- The request is dispatched with `streamingBehavior: "steer"` or `"followUp"`.
- In hosted environments, `hostedWhenBusy` checks user settings (`steeringMode`) to decide whether the turn should steer the active model or append to the follow-up queue.
- The server updates the agent session's queue and emits a `queue` frame (`{ steering: [...], followUp: [...] }`).
- When the current turn completes, the server automatically processes queued items in sequence without requiring further browser roundtrips.

### Abort flow

Users can halt an active turn at any time using `ChatStopControl`:

1. The user clicks the stop button in the composer.
2. `usePiChat.stop()` immediately cancels the client-side `AbortController` (`abortRef.current?.abort()`), closing the HTTP fetch stream.
3. Concurrently, a beacon request is posted to `POST /api/chat/abort` via `client.abortSession(sessionMetadata)`.
4. The server signals the active session's abort controller (`currentSession.abort()`), which halts tool execution and subagent processes.
5. On the local JSONL runtime, `sendTerminalFrame` in `apps/web/src/lib/pi/server-chat-stream.ts` sends a terminal `done` frame with `stopReason: "aborted"` containing partial text generated prior to the interrupt, ensuring no work is lost from the transcript.

### Question bar

When an agent needs human clarification, it calls the `questionnaire` tool. Execution pauses server-side, awaiting human input:

1. The server emits a `tool` frame with a `tool-Question` part containing question metadata (prompts, options, single/multi select flags, custom text allowance).
2. `usePendingQuestionBar` in `apps/web/src/lib/pi/use-pending-question-bar.ts` scans the transcript for the most recent unanswered `tool-Question`.
3. If found, it renders `InputQuestionBar` above the composer text area.
4. The user selects options or types a custom response and clicks "Continue".
5. The client posts the selection to `POST /api/chat/question` with `{ toolCallId, answer }`.
6. The server resolves the pending promise in `pendingQuestions` (`apps/web/src/lib/pi/plan-questionnaire.ts`), and the agent resumes execution.

### Session persistence, hydration, and scope isolation

Fleet Pi maintains resilient session continuity across browser reloads:

- **Scoped localStorage:** `useChatStorage` (`apps/web/src/lib/pi/use-chat-storage.ts`) isolates session pointers into two separate scopes: `normal` (shared by `agent` and `plan` modes) and `harness` (dedicated to workspace architecture). This guarantees that switching to Harness mode will not pollute general repository coding sessions.
- **Hydration on mount:** On initial load, `usePiChat` reads the stored pointer from `localStorage` (`fleet-pi-chat-sessions`) and invokes `client.loadSession(storedSession)`.
- **Self-healing reset:** If a referenced session file is deleted, missing, or belongs to another user, `hydrateChatSession` silently recovers by initializing a fresh session (`sessionReset: true`), avoiding modal error states.
- **Session listing & switching:** The sessions menu queries `GET /api/chat/sessions`, allowing users to switch between previous conversations via `resumeSession`. Each row's `firstMessage` runs through `normalizeSessionLabel` from `packages/pi-protocol/src/session-label.ts` in `apps/web/src/lib/pi/server-sessions.ts`, and the active label in `apps/web/src/lib/pi/use-chat-view.ts` uses the same helper.
- **Session forking:** Users can duplicate an existing conversation using `forkSession`. The client posts to `POST /api/chat/fork`, duplicating the conversation history up to the active turn and continuing in a new branched session ID.
- **Runtime split:** Local sessions round-trip through Pi JSONL files served by `apps/web/src/lib/pi/server-sessions.ts`. Hosted sessions carry a `durable:` id, and their transcript lives only in `apps/web/src/lib/pi/durable/user-pi-durable.ts`.

## Integration points

- **Composer and styling:** `FleetPiInputBar` in `packages/hax-design/src/components/fleet-pi/chat/fleet-pi-input-bar.tsx` and tokens in `packages/hax-design/src/components/fleet-pi/styles/tokens.ts`.
- **Transcript presentation:** `FleetPiAgentChat` and `AgentChat` in `packages/hax-design/src/components/agent-elements/agent-chat.tsx`.
- **Client state orchestration:** `usePiChat` (`apps/web/src/lib/pi/use-pi-chat.ts`) and messaging loop `usePiChatMessaging` (`apps/web/src/lib/pi/use-pi-chat-messaging.ts`).
- **Wire schemas:** `packages/pi-protocol/src/chat-protocol.ts` and `packages/pi-protocol/src/chat-protocol.zod.ts`.
- **API route:** `apps/web/src/routes/api/chat.ts`, which calls `postChatHandler` in `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts`. Sibling handlers for abort, fork, new, question, resume, run, runs, and session live in the same directory.
- **Durable Objects:** `apps/web/src/lib/pi/durable/user-pi-durable.ts` and the turn entry point `apps/web/src/lib/pi/durable/hosted-agent-turn.ts` on Cloudflare Workers.

## Key source files

| File | Purpose |
| --- | --- |
| `packages/pi-protocol/src/chat-protocol.ts` | Wire schemas for `ChatRequest`, `ChatStreamEvent`, and session metadata |
| `packages/pi-protocol/src/chat-types.ts` | Presentation types for `ChatMessage`, `ChatMessagePart`, and tool parts |
| `apps/web/src/lib/pi/use-pi-chat.ts` | Top-level React hook managing transcript state, session hydration, and action handlers |
| `apps/web/src/lib/pi/use-pi-chat-messaging.ts` | Streaming loop handler, follow-up queueing, and stream error recovery |
| `apps/web/src/lib/pi/chat-stream-state.ts` | Pure functional reducer (`applyChatStreamEvent`) mapping NDJSON frames into transcript snapshots |
| `apps/web/src/lib/pi/handle-chat-turn.ts` | Local JSONL turn runtime: session lifecycle, Pi event translation, terminal frames |
| `apps/web/src/lib/pi/durable/hosted-agent-turn.ts` | Hosted turn runtime: forwards the turn to `UserPiDurable` and streams its NDJSON |
| `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts` | `POST /api/chat` orchestration: auth, validation, runtime selection, provenance recorder |
| `packages/pi-protocol/src/session-label.ts` | `normalizeSessionLabel` used for session list and active-session labels |
| `apps/web/src/lib/pi/use-chat-storage.ts` | Scoped localStorage manager separating normal and harness session keys |
| `apps/web/src/lib/pi/use-pending-question-bar.ts` | Inspector hook extracting pending questionnaire parts for the composer |
| `apps/web/src/lib/pi/use-send-when-model-ready.ts` | Submission buffer preventing prompt dispatch prior to model catalog readiness |
| `packages/hax-design/src/components/fleet-pi/chat/fleet-pi-input-bar.tsx` | Composed input bar integrating mode, model, stop controls, and suggestions |
| `packages/hax-design/src/components/agent-elements/tools/plan-tool.tsx` | Plan Card UI rendering progress, todos, and Execute/Refine/Stay controls |

## Entry points for modification

- **Adding a new slash command:** Add the command pattern to `apps/web/src/lib/pi/slash-commands.ts` and implement client-side navigation or action handling in `apps/web/src/lib/pi/use-local-slash-actions.ts`.
- **Customizing stream event reduction:** Modify `applyChatStreamEvent` in `apps/web/src/lib/pi/chat-stream-state.ts` to transform or filter incoming NDJSON frames before they reach component state.
- **Adding new tool card designs:** Implement the UI component under `packages/hax-design/src/components/agent-elements/tools/` and bind it into `PI_TOOL_RENDERERS` in `packages/hax-design/src/components/fleet-pi/pi/tool-renderers.tsx`.
- **Modifying attachment behavior:** Extend `AttachedFile` / `AttachedImage` types and handlers in `packages/hax-design/src/components/agent-elements/input-bar.tsx`.

## Related links

- [Chat API](apps--web--chat-api) for HTTP request formats, NDJSON stream specifications, and status codes.
- [Chat runtime](systems--chat-runtime) for server-side runtime caches, turn concurrency limits, and event translation.
- [Agent elements](packages--hax-design--agent-elements) for low-level message list, bubble, and markdown primitives.
- [Transcript and events](primitives--transcript-and-events) for underlying session file structures and event schema definitions.
- [Settings and providers](features--settings-and-providers) for model availability and provider credential configuration.
- [Modes and plan mode](features--modes-and-plan-mode) for operational restrictions and interactive plan execution flows.
