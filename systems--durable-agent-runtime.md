# Durable agent runtime

Active contributors: Zachary Bensalem

Fleet Pi provides hosted agent execution on Cloudflare Workers through a dedicated Cloudflare Durable Object class named `UserPiDurable`. The runtime eliminates reliance on ephemeral local disks or worker container filesystems by anchoring conversational history, agent loop scheduling, and tool coordination inside per-user SQLite databases managed by `@earendil-works/pi-durable`.

## Purpose

On serverless Cloudflare Workers, requests are short-lived, stateless, and lack persistent POSIX filesystem access. The Durable agent runtime resolves this by providing:

- **Single-tenant isolation**: Exactly one `UserPiDurable` instance exists per user ID (`USER_PI_DURABLE.getByName(userId)`), ensuring private SQLite storage and serialized execution.
- **Durable transcripts**: Complete transcripts and tool calls persist directly to DO SQLite via `@earendil-works/pi-durable/storage/sqlite/cloudflare`.
- **Concurrency control and queueing**: An internal turn gate serializes turns and forks while enabling live steering and follow-up prompts to queue during active turns.
- **Isolated sandbox execution**: Tools run against remote Daytona sandboxes over an abstracted port, leaving worker memory untouched.
- **Fail-open projection**: Background relational projections (e.g. Neon Postgres) run asynchronously without blocking or failing the turn stream.

## Directory layout

The Durable agent runtime subsystem is implemented under `apps/web/src/lib/pi/durable/`:

```text
apps/web/src/lib/pi/durable/
├── user-pi-durable.ts          # Core Durable Object class, turn gate, SQLite lifecycle, HTTP router
├── user-pi-durable.worker.ts   # Worker export wrapper for Cloudflare deployment
├── hosted-agent-turn.ts        # Worker-side adapter; resolves config, formats payload, proxies to DO
├── durable-session.ts          # Session ID prefixing ('durable:') and conversion helpers
├── durable-events.ts           # Translates Pi Durable conversation views to protocol ChatStreamEvents
├── durable-projection.ts       # Fail-open projection wrapper for asynchronous sinks
├── durable-model.ts            # Pi AI model factory, provider configuration, gateway compat
├── durable-model-resolve.ts    # Resolves user BYOK keys, custom providers, and OCC/Neon Gateway
├── durable-loop-settings.ts    # Loop config (compaction, retry, queueing, thinking levels)
├── durable-sandbox.ts          # Evaluates Daytona sandbox readiness and user volume context
├── durable-sandbox-port.ts     # Constructs SpikeSandboxPort from Daytona SDK connection details
├── durable-mcp.ts              # MCP HTTPS validation, SSRF checks, and tool namespacing
├── hosted-tool-registry.ts     # Per-mode tool allowlists, path validation, mutation guardrails
├── hosted-extensions.ts        # Filters and exports approved hosted agent extensions
├── spike-harness.ts            # In-memory and test harness for Pi Durable execution
├── spike-daytona.ts            # Daytona filesystem and process adapter for tool execution
├── spike-route.ts              # Opt-in diagnostic endpoint (/api/chat/durable-spike)
└── durable-binding.ts          # Type-safe client stubs for Durable Object bindings
```

## Key abstractions

| Abstraction | Description |
| --- | --- |
| `UserPiDurable` | The Cloudflare Durable Object class (`apps/web/src/lib/pi/durable/user-pi-durable.ts`) mapped 1:1 to each user ID via `USER_PI_DURABLE.getByName(userId)`. |
| `PiDurableStorage` | SQLite storage backend created by `openDurableObjectSqliteStorage(ctx.storage)` from `@earendil-works/pi-durable/storage/sqlite/cloudflare`. |
| `AgentGate` | Concurrency lock protecting the DO state. Holds either an active `TurnClaim` or a `{ kind: "fork" }` claim. |
| `TurnClaim` | State tracking an in-flight turn, containing lifecycle phase (`pending` or `active`), `conversationId`, `handedOff` boolean, `abortController`, and `settled` promise. |
| `DurableAgentModelConfig` | Resolved configuration for the model provider (`provider`, `modelId`, `apiKey`, `baseUrl`, `api`). |
| `DurableViewDiff` | In-memory diff accumulator tracking streamed text chunks, tool call lifecycle states, and compaction tokens during a turn. |
| `SpikeSandboxPort` | Abstract execution surface defining `read(path)`, `write(path, content)`, and `exec(command)` implemented by `daytonaSandboxPort`. |
| `DurableLoopSettings` | Configuration extracted from project settings governing compaction token limits, exponential retry thresholds, queue modes, and thinking levels. |
| `HostedMcpServer` | Schema for user-defined Model Context Protocol endpoints verified for HTTPS and public routability. |

## How it works

### Lifecycle and SQLite storage

When a `UserPiDurable` instance initializes, its constructor registers a concurrency lock using Cloudflare's storage API:

```typescript
constructor(ctx: DurableObjectState, env: unknown) {
  super(ctx, env)
  void ctx.blockConcurrencyWhile(() => this.#open("sandbox"))
}
```

The `#open` method opens the SQLite database through `@earendil-works/pi-durable/storage/sqlite/cloudflare` (`openDurableObjectSqliteStorage`). It then initializes an instance of `Harness` from `@earendil-works/pi-durable` configured with the active sandbox port and model definitions. 

Subsequent turns reuse the cached harness. If the sandbox connection parameters, model credentials, or loop options change between turns, `#ensureHarness` detects the configuration shift and reopens the harness with the updated configuration.

### Concurrency control and turn gating

The Durable Object enforces single-turn execution per user to guarantee consistency within the SQLite database. Gating is managed via `#gate`:

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Pending: POST /agent (TurnClaim created)
    Pending --> Active: Body parsed & validated
    Active --> Streaming: ReadableStream returned (handedOff = true)
    Streaming --> Idle: Stream closed / Turn settled
    Idle --> Forking: POST /fork
    Forking --> Idle: Fork completed
    Active --> Active: POST /agent with whenBusy (steer / followUp)
```

1. **Gate reservation**: `startAgentTurn` synchronously acquires `#gate` with `phase: "pending"` before awaiting the request JSON, preventing race conditions with `/fork`.
2. **Busy turn handling**:
   - If an active turn exists on the same conversation and `whenBusy` is `"steer"` or `"followUp"`, the DO calls `harness.submitBusy(...)`, updates `#queue`, and yields an NDJSON `queue` event.
   - Otherwise, the DO returns `409 Conflict` (`"An agent turn is already in progress."`).
3. **Turn release**: Responses return to the Worker as a `ReadableStream` (`claim.handedOff = true`). Stream termination or abort triggers `#releaseTurn`, settling the claim and clearing `#gate`.
4. **Abort**: `POST /agent/abort` signals `claim.abortController.abort()`.

### Conversation and session identity

Pi Durable identifies threads with UUID `conversationId` values. The outer protocol maps these:

- **Format**: `durable:${conversationId}` (e.g. `durable:4f5a3b2c-...`).
- **Helpers**: `durable-session.ts` supplies `isDurableSessionId()`, `durableSessionId()`, and `conversationIdFromDurableSession()`.
- **Pending state**: Unflushed new conversations temporarily report `durable:pending`.
- **Legacy check**: Any session with a `sessionFile` or missing the prefix is treated as a legacy JSONL session.

### Agent turn request body

The Worker communicates with `UserPiDurable` by issuing a `POST /agent` request containing an `AgentTurnBody` JSON payload:

| Field | Type | Description |
| --- | --- | --- |
| `prompt` | `string` | The user's input prompt (PII-sanitized). |
| `create` | `boolean` | When `true`, instructs the harness to spawn a new root conversation. |
| `conversationId` | `string?` | The target conversation UUID when continuing an existing session. |
| `model` | `DurableAgentModelConfig` | Fully resolved model configuration (`provider`, `modelId`, `apiKey`, `baseUrl`, `api`). |
| `sandbox` | `DurableSandboxConnection?` | Daytona connection credentials (`apiKey`, `sandboxId`, `apiUrl`, `target`). |
| `workspace` | `ChatWorkspaceStatus?` | Fallback workspace capability information if sandbox is absent. |
| `whenBusy` | `"steer" \| "followUp"?` | Handling strategy if a turn is actively executing. |
| `mode` | `ChatMode?` | Execution mode: `"agent"`, `"plan"`, or `"harness"`. |
| `loop` | `DurableLoopSettings?` | Token limits, retry parameters, and thinking level preferences. |
| `extensions` | `string[]?` | IDs of approved hosted extensions to activate. |
| `codemode` | `boolean?` | Flag enabling codemode tool evaluation. |
| `mcpServers` | `HostedMcpServer[]?` | Validated HTTPS MCP server configurations. |

### Event conversion and streaming

`apps/web/src/lib/pi/durable/durable-events.ts` translates internal `ConversationView` structures to `ChatStreamEvent` NDJSON frames:

1. **Diff tracking (`DurableViewDiff`)**: Accumulates streamed assistant deltas, active tool calls, and updated tool states (`input-available`, `output-available`, `output-error`).
2. **Start frame**: Emits `{ type: "start", id, runId, sessionId, workspace, thinkingLevel }` on first view.
3. **Delta and tool frames**: Emits `{ type: "delta", text }` for text tokens and `{ type: "tool", part }` for tool lifecycle updates.
4. **Compaction notifications**: Emits `{ type: "compaction", ... }` if history compacts to respect token limits.
5. **Completion frame**: Emits `{ type: "done", runId, sessionId, message }` packing the full reconstructed `ChatMessage`, or flags `stopReason: "aborted"` if cancelled.
6. **Transcript reconstruction**: For resting-state reads (`/session`), `messagesFromEntries` converts stored SQLite entries into `ChatMessage` lists directly.

### Fail-open projection

Transcripts and runs can mirror to Neon Postgres for indexing and search. Because DO SQLite is canonical on Workers, `apps/web/src/lib/pi/durable/durable-projection.ts` wraps mirror synchronization fail-open:

```typescript
export async function projectDurableTurn(
  project: () => Promise<void>
): Promise<void> {
  try {
    await project()
  } catch {
    return
  }
}
```

Postgres connection hiccups, timeouts, or RLS errors are absorbed without failing the live chat turn.

### Sandbox port and Daytona execution

Tools run inside Daytona sandboxes rather than the Worker runtime. `apps/web/src/lib/pi/durable/durable-sandbox-port.ts` constructs a `SpikeSandboxPort` using the Daytona SDK:

- **Readiness check**: `readHostedSandboxStatus` checks cache and API to confirm sandbox state is `started`.
- **Port abstraction**: `openDaytonaSandboxPort` connects to Daytona and wraps it with `daytonaSandboxPort` (`apps/web/src/lib/pi/durable/spike-daytona.ts`).
- **Path confinement**: Operations anchor to `USER_VOLUME_ROOT` (`/home/daytona/agent-workspace`). `resolveHostedSandboxPath` blocks directory traversal.

### Model resolution

`apps/web/src/lib/pi/durable/durable-model-resolve.ts` resolves model configuration before turn dispatch:

1. **Custom providers**: Checks `listCustomProviderRegistrations` for matching registered endpoints.
2. **Built-in providers**: Resolves BYOK secrets via `resolveUserProviderSecret` against `BUILTIN_DURABLE_PROVIDER_ENDPOINTS` (Anthropic, Google, Groq, Mistral, OpenAI, OpenRouter, Vercel AI Gateway).
3. **OpenAI Chat Completions & Neon Gateway**: Falls back to `resolveOpenAiChatCompletionsConfig`. For Neon Gateway (`neon.tech`), `usesGatewayCap` limits `maxTokens` to 25,000 (standard providers allow 32,000) and sets `supportsDeveloperRole: false`.
4. **Allowlists**: Enforces user-configured `enabledModels`.

### Loop settings and MCP integration

- **Loop settings (`durable-loop-settings.ts`)**: Maps project configuration into `HarnessSettings`, setting token thresholds (`reserveTokens`, `keepRecentTokens`, `backgroundTokens`), retry counts, queue execution modes (`"all"` vs `"one-at-a-time"`), and reasoning levels (`"off"` through `"max"`).
- **Model Context Protocol (`durable-mcp.ts`)**: Validates outbound MCP connections. `assertHttpsMcpServer` enforces that all server URLs use `https:` and rejects private or loopback IP ranges via `assertSafeCustomProviderBaseUrl`. Server tool names are sanitized and prefixed using `hostedMcpToolName` (`${server}_${tool}`).

### Hosted tool registry and safety guardrails

Tool permissions are enforced in `apps/web/src/lib/pi/durable/hosted-tool-registry.ts`:

- **Mode allowlists**: `read` and `search` are allowed in all modes (`agent`, `plan`, `harness`). Mutating tools (`write`, `edit`, `bash`, `codemode`, `workspace_status`) are disallowed in `plan` mode.
- **Path confinement**: `hostedPathBlock` ensures all tool paths remain strictly inside the active workspace volume.
- **Protected path verification**: In `harness` mode, writes or bash commands touching sensitive folders (`system/` or `evals/`) require explicit confirmation (`confirm === true`).

### Deletion and account erasure

Because Pi Durable 1.2 lacks native per-conversation delete APIs in its SQLite layer, Fleet Pi implements a two-tier deletion strategy:

```mermaid
graph TD
    subgraph SingleSessionDelete["DELETE /session?id=..."]
        CheckGate[Check Turn Gate]
        AbortTurn[Abort if Active]
        RecordTombstone[Write to KV: fleet-pi:deleted-conversations]
        FilterRead[Filter from /sessions and /session]
    end

    subgraph AccountErasure["DELETE /data"]
        AbortAll[Abort Active Turn]
        WaitSettled[Wait for Turn Settled]
        DropHarness[Drop Harness & Cache]
        DeleteAll[ctx.storage.deleteAll()]
        Reopen[Reopen Empty SQLite DB]
    end

    SingleSessionDelete --> RecordTombstone
    AccountErasure --> DeleteAll
```

1. **Per-session tombstoning (`DELETE /session`)**: If a session is actively executing, the turn is aborted and settled. The conversation UUID is appended to a JSON array under the DO KV key `fleet-pi:deleted-conversations`. Listings (`GET /sessions`) and reads (`GET /session`) consult `#readDeletedConversations` and hide or return 404 for tombstoned sessions.
2. **Account erasure (`DELETE /data`)**: Invoked by `DELETE /api/chat/account`. Aborts any active turn, waits for completion, discards the in-memory harness, and calls `ctx.storage.deleteAll()`. It then re-executes `#open("sandbox")` to re-initialize a completely clean, empty SQLite instance.

### Diagnostic spike harness

When `FLEET_PI_DURABLE_SPIKE=1` is configured on a Cloudflare Worker deployment, `apps/web/src/lib/pi/durable/spike-route.ts` mounts `POST /api/chat/durable-spike`. This authenticated diagnostic route allows verifying DO lifecycle events and simulated Daytona executions using pre-canned actions:

- `echo`: Runs a scripted bash command (`echo fleet-pi-spike`) against the harness.
- `model`: Sends a prompt to the model and verifies assistant responses without running bash tools.
- `restart`: Reopens the harness to simulate a Durable Object restart and validates transcript replay.

## Sequence diagram: hosted agent turn

```mermaid
sequenceDiagram
    autonumber
    participant Browser
    participant Worker as Worker (/api/chat)
    participant DO as UserPiDurable (DO)
    participant Daytona as Daytona Sandbox
    participant Provider as Model Provider

    Browser->>Worker: POST /api/chat (prompt, model, durable sessionId)
    Note over Worker: Authenticate user & resolve BYOK credentials
    Worker->>DO: POST /agent (AgentTurnBody)
    Note over DO: Synchronously reserve TurnClaim (pending -> active)
    DO->>Daytona: Connect sandbox port (verify /home/daytona/agent-workspace)
    DO-->>Worker: 200 OK (ReadableStream application/x-ndjson)
    Worker-->>Browser: Pipe NDJSON stream

    loop Turn Execution Loop
        DO->>Provider: Stream completion request
        Provider-->>DO: Token stream deltas
        DO-->>Browser: { type: "delta", text: "..." }
        opt Model calls tool
            DO-->>Browser: { type: "tool", state: "input-available", ... }
            DO->>Daytona: Execute command / read file
            Daytona-->>DO: Tool result
            DO-->>Browser: { type: "tool", state: "output-available", ... }
        end
    end

    DO-->>Browser: { type: "done", message: { ... } }
    Note over DO: Release TurnClaim (settled)
    Note over Worker: Async projectDurableTurn (fail-open to Neon)
```

## Durable Object routes and operations

The `UserPiDurable.fetch` handler routes incoming requests based on path and method:

| Method | Path | Request body | Gate behavior | Response |
| --- | --- | --- | --- | --- |
| `POST` | `/agent` | `AgentTurnBody` JSON | Reserves `TurnClaim`. If busy with same session and `whenBusy` set, enqueues prompt. | NDJSON stream of `ChatStreamEvent` frames, or `409 Conflict`. |
| `POST` | `/agent/abort` | Empty | Inspects `#gate`; if `TurnClaim`, triggers abort. | JSON: `{ aborted: boolean }` |
| `GET` | `/sessions` | Empty | None | JSON: `{ sessions: Array<DurableSessionSummary> }` (tombstoned sessions filtered out). |
| `GET` | `/session?id=<id>` | Empty | None | JSON: `{ id, messages: Array<ChatMessage> }` or `404 Not Found`. |
| `DELETE` | `/session?id=<id>` | Empty | Aborts turn if targeted session is active. | JSON: `{ deleted: true }` (adds conversation ID to tombstone KV). |
| `POST` | `/fork` | `{ conversationId: string }` | Claims `{ kind: "fork" }`. Fails if turn is busy. | JSON: `{ sessionId: "durable:...", conversationId }` or `409 Conflict`. |
| `DELETE` | `/data` | Empty | Aborts turn, waits for settle, wipes SQLite via `storage.deleteAll()`. | JSON: `{ erased: true }` |

## Integration points

- **Worker entry point**: `apps/web/src/server.ts` exports `UserPiDurable` so Cloudflare Workers can bind and route to it.
- **Chat handler**: `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts` detects `durable:` sessions and routes execution to `streamHostedAgentTurn`.
- **Session endpoints**: `apps/web/src/lib/pi/chat-runtime/handlers/session.ts` forwards reads and single-session deletes to `readHostedDurableSession` and `deleteHostedDurableSession`.
- **Account endpoint**: `apps/web/src/routes/api/chat/account.ts` calls `eraseHostedDurableData` to trigger `DELETE /data` on the user's DO.
- **Daytona client**: Connects via `apps/web/src/lib/daytona/user-sandbox.ts` to attach user-specific compute sandboxes.

## Key source files

| File | Purpose |
| --- | --- |
| `apps/web/src/lib/pi/durable/user-pi-durable.ts` | The primary Durable Object implementation containing SQLite initialization, turn gating, and route handlers. |
| `apps/web/src/lib/pi/durable/hosted-agent-turn.ts` | Worker-to-DO client interface for streaming turns, reading sessions, and deleting data. |
| `apps/web/src/lib/pi/durable/durable-events.ts` | Transformation logic translating Pi Durable conversation entries into standardized wire protocol events. |
| `apps/web/src/lib/pi/durable/durable-session.ts` | Core string manipulation utilities for `durable:` prefix identification. |
| `apps/web/src/lib/pi/durable/durable-projection.ts` | Error-tolerant asynchronous wrapper for optional relational projections. |
| `apps/web/src/lib/pi/durable/durable-model-resolve.ts` | Resolves BYOK provider secrets and configures model endpoints for DO execution. |
| `apps/web/src/lib/pi/durable/durable-loop-settings.ts` | Parses and normalizes project loop settings into `HarnessSettings`. |
| `apps/web/src/lib/pi/durable/hosted-tool-registry.ts` | Enforces tool mode constraints and workspace boundary validation. |
| `apps/web/src/lib/pi/durable/spike-route.ts` | Diagnostic HTTP handler for verifying Durable Object mechanics. |

## Entry points for modification

- **Adding or modifying hosted tools**: Adjust `hostedModes` and parameter validation in `apps/web/src/lib/pi/durable/hosted-tool-registry.ts`.
- **Customizing streaming events**: Modify diff accumulation and mapping logic in `apps/web/src/lib/pi/durable/durable-events.ts`.
- **Updating model compatibility**: Adjust provider endpoints in `apps/web/src/lib/pi/durable/durable-model-resolve.ts` or provider stream adapters in `apps/web/src/lib/pi/durable/durable-model.ts`.
- **Adjusting concurrency/queue policy**: Modify `TurnClaim` lifecycle or `whenBusy` queue resolution in `apps/web/src/lib/pi/durable/user-pi-durable.ts`.

## Related links

- [Durable hosting](apps--web--durable-hosting)
- [Chat runtime](systems--chat-runtime)
- [Session persistence](systems--session-persistence)
- [Session and run](primitives--session-and-run)
- [Security](security)
