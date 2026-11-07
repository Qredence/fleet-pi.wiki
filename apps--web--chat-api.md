# Chat API

Active contributors: Zachary Bensalem

The Chat API provides the core HTTP and streaming endpoints for Fleet Pi, centered on `POST /api/chat`. It enables real-time interaction with the Pi agent using newline-delimited JSON (NDJSON) streaming. The endpoint coordinates request authentication, session ownership validation, PII scrubbing, turn queuing, and execution routing between the hosted Cloudflare Durable Object and the local Pi runtime. Every endpoint is a TanStack Start file route that calls a handler directly, so there is no shared HTTP router, dispatcher, or CORS layer between the route and the handler.

## Purpose

The Chat API abstracts conversational turn execution for web and programmatic clients. It streams incremental text tokens, thinking output, tool invocations, plan execution states, and terminal canonical messages, while offering supporting endpoints for session persistence, runtime abortion, interactive question responses, and model configuration.

## Directory and Layout

Chat API routes are TanStack Start file routes. Each route file declares `createFileRoute` with a `server.handlers` block and calls the handler for that endpoint: usually a shared function in `apps/web/src/lib/pi/chat-runtime/handlers/`, and for models, commands, resources, settings, and providers a module-local handler defined in the route file. There is no router or dispatcher layer.

```text
apps/web/
├── src/routes/api/
│   ├── chat.ts               # POST /api/chat (entry route)
│   └── chat/                 # Sub-resource route definitions
│       ├── abort.ts          # POST /api/chat/abort
│       ├── account.ts        # DELETE /api/chat/account
│       ├── commands.ts       # GET /api/chat/commands
│       ├── fork.ts           # POST /api/chat/fork
│       ├── models.ts         # GET /api/chat/models
│       ├── models.discover.ts# POST /api/chat/models/discover
│       ├── new.ts            # POST /api/chat/new
│       ├── provenance.ts     # GET /api/chat/provenance
│       ├── providers.ts      # GET, POST, DELETE /api/chat/providers
│       ├── question.ts       # POST /api/chat/question
│       ├── resources.ts      # GET /api/chat/resources
│       ├── resume.ts         # POST /api/chat/resume
│       ├── run.ts            # GET /api/chat/run
│       ├── runs.ts           # GET /api/chat/runs
│       ├── session.ts        # GET, DELETE /api/chat/session
│       ├── sessions.ts       # GET /api/chat/sessions
│       └── settings.ts       # GET, PATCH /api/chat/settings
└── src/lib/pi/
    ├── chat-runtime/
    │   ├── handlers/         # Plain handler functions called by route files
    │   │   ├── post-chat.ts  # POST /api/chat handler logic
    │   │   ├── abort.ts      # Abort turn handler
    │   │   ├── fork.ts       # Conversation fork handler
    │   │   ├── new.ts        # New session handler
    │   │   ├── question.ts   # Interactive question handler
    │   │   ├── resume.ts     # Session resume handler
    │   │   ├── run.ts        # Single run provenance handler
    │   │   ├── runs.ts       # Run list handler
    │   │   ├── session.ts    # Single session get/delete
    │   │   └── sessions.ts   # List sessions handler
    │   ├── session-read.ts   # Hosted-first session read and local hydration
    │   └── session-request.ts # Session body parsing and ownership checks
    ├── handle-chat-turn.ts   # Local JSONL turn orchestrator
    ├── server-chat-stream.ts # Pi event translation to ChatStreamEvent
    ├── provenance-query.ts   # Provenance response builders
    ├── run-provenance.ts     # Run provenance recording
    └── durable/
        ├── hosted-agent-turn.ts # Worker-to-Durable Object dispatcher
        └── user-pi-durable.ts   # The Durable Object itself
```

## Route Inventory

| Method | Path | Source File |
| --- | --- | --- |
| `POST` | `/api/chat` | `apps/web/src/routes/api/chat.ts` |
| `POST` | `/api/chat/abort` | `apps/web/src/routes/api/chat/abort.ts` |
| `DELETE` | `/api/chat/account` | `apps/web/src/routes/api/chat/account.ts` |
| `GET` | `/api/chat/commands` | `apps/web/src/routes/api/chat/commands.ts` |
| `POST` | `/api/chat/fork` | `apps/web/src/routes/api/chat/fork.ts` |
| `GET` | `/api/chat/models` | `apps/web/src/routes/api/chat/models.ts` |
| `POST` | `/api/chat/models/discover` | `apps/web/src/routes/api/chat/models.discover.ts` |
| `POST` | `/api/chat/new` | `apps/web/src/routes/api/chat/new.ts` |
| `GET` | `/api/chat/provenance` | `apps/web/src/routes/api/chat/provenance.ts` |
| `GET`, `POST`, `DELETE` | `/api/chat/providers` | `apps/web/src/routes/api/chat/providers.ts` |
| `POST` | `/api/chat/question` | `apps/web/src/routes/api/chat/question.ts` |
| `GET` | `/api/chat/resources` | `apps/web/src/routes/api/chat/resources.ts` |
| `POST` | `/api/chat/resume` | `apps/web/src/routes/api/chat/resume.ts` |
| `GET` | `/api/chat/run` | `apps/web/src/routes/api/chat/run.ts` |
| `GET` | `/api/chat/runs` | `apps/web/src/routes/api/chat/runs.ts` |
| `GET`, `DELETE` | `/api/chat/session` | `apps/web/src/routes/api/chat/session.ts` |
| `GET` | `/api/chat/sessions` | `apps/web/src/routes/api/chat/sessions.ts` |
| `GET`, `PATCH` | `/api/chat/settings` | `apps/web/src/routes/api/chat/settings.ts` |

## `POST /api/chat` Request Contract

Chat turns are initiated by sending a JSON payload to `POST /api/chat`. The payload is validated at runtime against `ChatRequestSchema` from `@workspace/pi-protocol/chat-protocol.zod`:

```typescript
export type ChatRequest = {
  message?: string                     // User prompt text (required for new turn)
  sessionId?: string                  // Target session ID (durable:* or local UUID)
  sessionFile?: string                // Optional local session file path
  model?: ChatModelSelection          // Model override (provider + model id)
  mode?: "agent" | "plan" | "harness" // Agent operating mode
  planAction?: "execute" | "refine"   // Action to take on active plan
  streamingBehavior?: "steer" | "followUp" // Queue mode if turn is active
  userId?: string                     // Injected by server; stripped if sent by client
  userEmail?: string                  // Injected by server; stripped if sent by client
}
```

### Security & Sanitization

1. **Identity Sanitization**: Any client-supplied `userId` or `userEmail` in the JSON body is unconditionally deleted. The authenticated identity resolved by `withAuthenticatedChatRequest` (`apps/web/src/lib/auth/chat-api-auth.ts`) is assigned to the body.
2. **PII Sanitization**: Prompt strings pass through `sanitizePii` (`apps/web/src/lib/pii/sanitizer.ts`), masking sensitive email addresses and phone numbers before dispatching to model providers or logging.
3. **Ownership Verification**: `enforceChatSessionOwnership` confirms that the requesting user owns the session referenced by `sessionId` or `sessionFile`. If ownership fails, the request immediately terminates with `403 Forbidden` or `404 Not Found`.
4. **Auth Gate**: `isChatAuthRequired` (`apps/web/src/lib/auth/chat-api-auth.ts`) requires auth on Cloudflare deployments, when Neon Managed Auth is configured, or when `FLEET_PI_CHAT_RUNTIME_REQUIRE_AUTH=1` is set explicitly.

## NDJSON Event Framing

Responses are streamed using `Content-Type: application/x-ndjson; charset=utf-8` with `Cache-Control: no-cache` and `X-Content-Type-Options: nosniff`. Every line is a JSON-encoded `ChatStreamEvent` followed by a newline:

| Event `type` | Primary Payload Fields | Description |
| --- | --- | --- |
| `start` | `id`, `runId`, `sessionId`, `sessionFile`, `workspace`, `diagnostics` | Emitted when turn processing begins. Declares session identifiers, tool availability status, and initial diagnostic notices. |
| `delta` | `text`, `messageId` | Incremental assistant text chunk streamed from the model. |
| `thinking` | `text`, `messageId` | Cumulative reasoning/thinking text chunk emitted when using reasoning models. |
| `tool` | `part: ChatToolPart` | Emitted on tool lifecycle transitions: execution start, progress updates, and completion with output. |
| `plan` | `mode`, `executing`, `completed`, `total`, `state` | Updates on plan generation or step execution progress in Plan mode. |
| `state` | `state: { name: string }` | Lifecycle signals from the underlying engine (`agent_start`, `turn_start`, `agent_settled`). |
| `queue` | `steering: string[]`, `followUp: string[]` | Reflects queued prompts waiting to interrupt (`steer`) or append after (`followUp`) the active turn. |
| `compaction` | `phase: "start" \| "end"`, `reason`, `willRetry` | Signals automated transcript context compaction to prevent window overflow. |
| `retry` | `phase: "start" \| "end"`, `attempt`, `delayMs`, `errorMessage` | Signals transient API failure and automatic exponential backoff retry. |
| `done` | `runId`, `message: ChatMessage`, `stopReason` | Terminal success event carrying the fully assembled, canonical `ChatMessage`. `stopReason` reflects `"aborted"` or `"error"` if interrupted. |
| `error` | `message: string`, `runId` | Terminal failure event emitted when an unrecoverable exception occurs. |

## Sequence Diagram: Chat Turn Execution

```mermaid
sequenceDiagram
    autonumber
    actor Client as Web Browser
    participant API as /api/chat (postChatHandler)
    participant Auth as chat-api-auth
    participant Durable as UserPiDurable (DO)
    participant Local as handleChatTurn
    participant Engine as Pi Coding Agent

    Client->>API: POST /api/chat { message, sessionId, mode }
    API->>Auth: withAuthenticatedChatRequest(request)
    Auth-->>API: Validated authSession (userId)
    API->>API: Sanitize PII & enforce ownership

    alt Hosted Cloudflare & Durable Session
        API->>Durable: streamHostedAgentTurn(stub.fetch /agent)
        Durable->>Engine: Run turn in DO
        Engine-->>Durable: Pi events (text, tool, thinking)
        Durable-->>Client: Stream NDJSON frames (start, delta, tool, done)
    else Local JSONL Session
        API->>Local: handleChatTurn()
        Local->>Engine: currentSession.prompt()
        Engine-->>Local: Pi events
        Local->>Local: Translate via server-chat-stream
        Local-->>Client: Stream NDJSON frames (start, delta, tool, done)
    end
```

## Turn Queuing and Abortion

### Follow-Up & Steering Queues

Clients can dispatch prompts while a turn is already executing by including `streamingBehavior: "steer" | "followUp"`.
- `"steer"` inserts the message immediately into the agent's attention to redirect ongoing work.
- `"followUp"` appends the message to execute as a subsequent turn once the current turn settles.
- In `postChatHandler`, if `streamingBehavior` is present, `queuePromptOnActiveSession` queues the prompt and returns a lightweight NDJSON response containing a single `queue` event frame without creating a secondary streaming turn.

### Aborting Active Turns

`POST /api/chat/abort` allows users to stop generation immediately:
- **Hosted Runtime**: `abortHostedAgentTurn` (`apps/web/src/lib/pi/durable/hosted-agent-turn.ts`) posts `/agent/abort` to the user's `UserPiDurable` object. The DO aborts its internal `AbortController` and releases the turn lock.
- **Local Runtime**: `abortActiveSession` (`apps/web/src/lib/pi/server-runtime.ts`) locates the in-memory runtime and calls `session.abortBash()`, `session.abortRetry()`, `session.abortCompaction()`, and `session.abort()`.

## Interactive Question Endpoint

When the agent uses the `questionnaire` tool or reaches a plan decision point, user feedback is submitted via `POST /api/chat/question`.

The request body conforms to `ChatQuestionAnswerRequestSchema`:

```typescript
export type ChatQuestionAnswerRequest = {
  sessionId?: string
  sessionFile?: string
  toolCallId?: string
  answer: {
    kind: "single" | "multi" | "text" | "skip"
    questionId?: string
    selectedIds?: Array<string>
    text?: string
  }
}
```

The handler `questionChatHandler` (`apps/web/src/lib/pi/chat-runtime/handlers/question.ts`) validates session ownership and resolves the waiting promise:
- For plan mode decisions (Execute, Refine, Stay), it invokes `answerPlanDecision`.
- For interactive questionnaire tool calls, it invokes `resolveQuestionnaireAnswer`.

## Supporting APIs

| Group | Route | Methods | Functionality |
| --- | --- | --- | --- |
| **Sessions** | `/api/chat/sessions` | `GET` | Lists recent chat sessions with summary metadata and message counts. |
| | `/api/chat/session` | `GET`, `DELETE` | Retrieves transcript history for a session or marks it as deleted via tombstone. |
| | `/api/chat/new` | `POST` | Explicitly creates a blank session and returns initialized metadata. |
| | `/api/chat/resume` | `POST` | Hydrates transcript history and plan state for an existing session. |
| | `/api/chat/fork` | `POST` | Duplicates conversation history into a new branch (DO fork or JSONL fork). |
| **Models** | `/api/chat/models` | `GET` | Returns list of configured and available models across all active providers. |
| | `/api/chat/models/discover`| `POST` | Triggers live remote model discovery against a specific provider API. |
| **Providers**| `/api/chat/providers` | `GET`, `POST`, `DELETE`| Manages BYOK provider credentials, custom endpoints, and base URLs. |
| **Settings** | `/api/chat/settings` | `GET`, `PATCH` | Reads and updates user-specific and project-level Pi settings. |
| **Commands** | `/api/chat/commands` | `GET` | Returns slash commands combining local UI builtins and discovered skill commands. |
| **Resources**| `/api/chat/resources`| `GET` | Returns available skills, prompts, extensions, and themes. |
| **Provenance**| `/api/chat/provenance`| `GET` | Exposes audit records of tool executions and file mutations for a run. |
| **Account** | `/api/chat/account` | `DELETE` | Purges all session transcripts, BYOK keys, and Durable Object storage. |

## Key Abstractions

| Abstraction | Path | Purpose |
| --- | --- | --- |
| `postChatHandler` | `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts` | Entry point for `POST /api/chat`, validating input and dispatching turns. |
| `handleChatTurn` | `apps/web/src/lib/pi/handle-chat-turn.ts` | Turn orchestrator yielding `ChatStreamEvent` frames for local/JSONL sessions. |
| `streamHostedAgentTurn` | `apps/web/src/lib/pi/durable/hosted-agent-turn.ts` | Connects Worker requests to the `UserPiDurable` Durable Object. |
| `createNdjsonResponse` | `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts` | Module-private helper that builds the streaming NDJSON response with its headers. |
| `readOrHydrateSession` | `apps/web/src/lib/pi/chat-runtime/session-read.ts` | Reads a hosted durable session, or hydrates the local Pi session otherwise. |
| `answerChatQuestion` | `apps/web/src/lib/pi/server-runtime.ts` | Resolves interactive user answers to agent questionnaires and plan prompts. |

## Key Source Files

| File | Purpose |
| --- | --- |
| `apps/web/src/routes/api/chat.ts` | TanStack Start route definition for `POST /api/chat`. |
| `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts` | Core turn processing, security filtering, and streaming response generator. |
| `apps/web/src/lib/pi/server-chat-stream.ts` | Translates raw Pi agent events into wire-format `ChatStreamEvent` frames. |
| `packages/pi-protocol/src/chat-protocol.ts` | TypeScript type declarations for requests, responses, and stream frames. |
| `packages/pi-protocol/src/chat-protocol.zod.ts` | Runtime validation schemas for wire payloads. |

## Entry Points for Modification

- **Adding a New Stream Frame Type**: Declare the type in `packages/pi-protocol/src/chat-protocol.ts`, update `ChatStreamEventSchema` in `packages/pi-protocol/src/chat-protocol.zod.ts`, map the event in `apps/web/src/lib/pi/server-chat-stream.ts`, and handle the frame in the client reducer `apps/web/src/lib/pi/chat-stream-state.ts`.
- **Modifying Turn Abort Logic**: Update `abortChatHandler` in `apps/web/src/lib/pi/chat-runtime/handlers/abort.ts` or the Durable Object handler `#abortAgentTurn` in `apps/web/src/lib/pi/durable/user-pi-durable.ts`.
- **Adding Chat Sub-Resources**: Add a route file in `apps/web/src/routes/api/chat/` that calls a handler in `apps/web/src/lib/pi/chat-runtime/handlers/`. Route files are the only mount point; nothing else needs registering.

## Related Links

- [Web app](apps--web)
- [Pi integration](apps--web--pi-integration)
- [Durable hosting](apps--web--durable-hosting)
- [Frontend](apps--web--frontend)
- [Chat runtime system](systems--chat-runtime)
- [Wire protocol package](packages--pi-protocol)
