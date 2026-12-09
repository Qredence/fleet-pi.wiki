# Provenance

Active contributors: Zachary Bensalem

Provenance answers a narrow question: which run, and which tool call inside that run, produced the current contents of a canonical path. It is separate from transcript ownership. The transcript says what the agent said; provenance says what the agent changed on disk while saying it.

## Purpose

An agent turn can call `edit`, `write`, `bash`, or `resource_install` several times, and a reader may later want to know why a file looks the way it does. Provenance records enough to answer that without replaying the session:

- One run row per streamed turn, with mode, plan action, status, and rollup counts.
- One row per streamed event, with a short summary and the full payload.
- One row per tool call, with input, output, state, and the canonical paths it claimed.
- One row per mutated path per run, with mutation kind and, for local runs, SHA-256 digests and byte sizes before and after.

Three properties matter. Writes are best-effort and must never break streaming. Recording happens inside the streaming generator, so ordering matches what the browser saw. Path identity is canonicalised once, at the boundary, so `./agent-workspace/memory/project/x.md` and `/repo/agent-workspace/memory/project/x.md` land in the same row.

## Directory layout

```
apps/web/src/lib/
├── pi/
│   ├── run-provenance.ts        # Recorder: snapshots, attribution, sinks
│   ├── provenance-query.ts      # HTTP response builders and error mapping
│   └── ...
├── db/
│   ├── provenance-sink.ts       # ProvenanceSink, SQLite + Postgres + composite
│   ├── workspace-provenance.ts  # SQLite schema, reads, path normalization
│   └── workspace-projection.ts  # SQLite connection this schema shares
└── ...

apps/web/src/routes/api/chat/
├── provenance.ts   # GET /api/chat/provenance?path=
├── run.ts          # GET /api/chat/run?id=
└── runs.ts         # GET /api/chat/runs?sessionId=|sessionFile=
```

## Key abstractions

| Name | Defined in | Meaning |
| --- | --- | --- |
| `RunProvenanceRecorder` | `apps/web/src/lib/pi/run-provenance.ts` | `{ record(event), close() }`; created per `/api/chat` request |
| `ActiveRunState` | same | `runId`, `sessionId`, `sequence`, `toolCalls`, `beforeSnapshot`, `scopedRoots` |
| `TrackedToolCall` | same | `toolCallId`, `toolName`, `claimedPaths`, sequence range, error and mutation flags |
| `BASE_SNAPSHOT_ROOTS` | same | `["agent-workspace", ".pi"]`; snapshot roots for local runs |
| `mutationsFromToolResults` | same | Mutation derivation for Daytona runs, where no local snapshot exists |
| `ProvenanceSink` | `apps/web/src/lib/db/provenance-sink.ts` | `insertRunStart`, `appendRunEvent`, `upsertToolExecution`, `replaceFileMutations`, `finalizeRun`, `close` |
| `SqliteProvenanceSink` | same | Writes the workspace SQLite projection synchronously |
| `PostgresMirrorSink` | same | Buffers run events per run, enqueues everything else |
| `CompositeProvenanceSink` | same | Ordered fan-out; one sink's throw stops the rest |
| `normalizeCanonicalPath` | `apps/web/src/lib/db/workspace-provenance.ts` | Project-root-relative POSIX path, or `undefined` outside the root |
| `ProvenanceMutationKind` | same | `created`, `updated`, `deleted` |
| `ProvenanceRunStatus` | same | `in_progress`, `completed`, `errored`, `aborted` |
| `listSessionRuns`, `getRunDetail`, `listPathProvenance` | same | The three read shapes |

## How it works

### Capture

`createRunProvenanceRecorder` is constructed in `postChatHandler` in `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts` before the stream starts. It builds two sinks and wraps them:

- `SqliteProvenanceSink(openWorkspaceProvenance(context))`, guarded by try/catch so a missing or unavailable SQLite projection only logs.
- `PostgresMirrorSink(createChatPostgresOperationQueue(), { cwd: context.projectRoot, userId })`.

`handleChatTurn` calls `params.recorder.record(event)` inside its `send` callback, so every event passes through before it is yielded to the HTTP response. `close()` is invoked in the stream's `finally`.

The recorder is stateful across the stream:

```mermaid
graph LR
    Event["ChatStreamEvent"] --> Rec["recorder.record"]
    Rec --> Start{"type=start"}
    Start -->|yes| New["insertRunStart + reset state"]
    Start -->|no| Seq["sequence += 1"]
    Seq --> Append["appendRunEvent"]
    Append --> Tool{"type=tool"}
    Tool -->|yes| Claim["extractClaimedPaths + snapshot + upsertToolExecution"]
    Tool -->|no| Done{"type=done or error"}
    Claim --> Done
    Done -->|yes| Fin["diff or tool-result mutations, replaceFileMutations, finalizeRun"]
```

A `start` event closes any active run as `aborted` with "Run interrupted by a new turn." before opening the new one. A second `start` without a preceding `done` therefore still leaves a consistent ledger.

### Snapshot and attribution

For non-Daytona runs, the first potentially mutating tool call triggers `captureProjectSnapshot` over `BASE_SNAPSHOT_ROOTS` plus every path claimed so far. `isPotentiallyMutatingTool` matches `bash`, `edit`, `resource_install`, `write`, `workspace_edit`, `workspace_write`, and any name containing `write`, `edit`, or `install`.

`captureProjectSnapshot` walks each root with `readdirSync`, skips a fixed set of directories (`.git`, `node_modules`, `dist`, `build`, `.fleet`, and similar), skips the prefixes `agent-workspace/indexes/`, `apps/web/.tanstack/`, `apps/web/.vinxi/`, skips symlinks, and hashes regular files up to 4 MiB with SHA-256.

At finalize, a second snapshot is taken and `diffProjectSnapshots` compares digests: `created` when only the after entry exists, `deleted` when only the before entry exists, `updated` when both differ. Attribution goes through `resolveToolCallAttribution`: a reversed search for a tool call that claimed the path or a parent directory, then the only mutating call if exactly one exists, then the last `bash` call.

Daytona runs skip snapshots entirely. `createRunProvenanceRecorder` sets `isDaytona = Boolean(context.workspaceFS)`, because the agent writes to a remote volume this process cannot see, so a local walk would find nothing and block the stream. Mutations come from `mutationsFromToolResults`, which needs `state === "output-available"` and a non-error result, maps `edit` to `updated` and `write` to `created`, and keeps the first kind while letting the last call win attribution. No digests or sizes are recorded then.

### Path identity

`normalizeProjectRelativePath` in `apps/web/src/lib/db/workspace-provenance.ts` is the whole identity rule. It resolves a candidate against `projectRoot` unless it is already absolute, converts to a `relative` path with forward slashes, and returns `undefined` for empty, `.`, `..`, or anything starting with `../`. Both `normalizeSessionFilePath` and `normalizeCanonicalPath` are thin wrappers over it.

That means a path outside the project root is not a mutation, it is nothing. It cannot be attributed, queried, or silently coerced. `createPathProvenanceResponse` relies on this: an unusable `path` query parameter throws `canonical-path-required` with status 400 rather than matching nothing.

Ownership is a different axis. `enforceRunOwnership` in `apps/web/src/lib/auth/chat-api-auth.ts` calls `verifyRunOwnership`, which joins `pi_runs` to `pi_sessions` and compares `user_id`. `GET /api/chat/provenance` applies a second filter: on hosted deploys it fetches the caller's session ids with `fetchUserSessionIds` and passes them to `createPathProvenanceResponse`, which drops any run whose session is not in the set.

### Sinks and buffering

`SqliteProvenanceSink` writes synchronously to the same SQLite file the workspace projection uses, opened through `openWorkspaceProjection`. It opens and closes a connection per query in `provenance-query.ts`, and the recorder keeps its own for the duration of the stream.

`PostgresMirrorSink` is deliberately different. `appendRunEvent` only buffers into a `Map<runId, Array<ProvenanceRunEventInput>>`. `finalizeRun` drains the buffer, enqueues `appendPiRunEvents` (chunked at 50 rows), then enqueues `finalizePiRun`. The class comment records the reason and the durability tradeoff: one INSERT per event per turn was the last row-by-row writer, so buffering cuts round trips, at the cost of dropping a turn's buffered events if the process dies mid-turn. The local SQLite projection still has them.

`CompositeProvenanceSink` iterates sinks in order and stops on the first throw, preserving the original interleaved call order.

### Tables

| Table | Columns |
| --- | --- |
| `provenance_sessions` | `session_id` PK, `session_file_path`, `created_at`, `updated_at` |
| `provenance_runs` | `id` PK, `assistant_message_id`, `session_id` FK, `session_file_path`, `session_turn_index`, `mode`, `plan_action`, `status`, `assistant_preview`, `error_message`, counts, `started_at`, `completed_at`; `UNIQUE(session_id, session_turn_index)` |
| `provenance_run_events` | `id` PK, `run_id` FK, `sequence`, `event_type`, `summary`, `payload_json`, `recorded_at`; `UNIQUE(run_id, sequence)` |
| `provenance_tool_calls` | `id` PK, `run_id` FK, `tool_call_id`, `tool_name`, `state`, `is_error`, `input_json`, `output_json`, `claimed_paths_json`, `first_sequence`, `last_sequence`; `UNIQUE(run_id, tool_call_id)` |
| `provenance_mutations` | `id` PK, `run_id` FK, `canonical_path`, `kind`, `tool_call_id`, `event_sequence`, `before_digest`, `after_digest`, before/after sizes, `summary`, `recorded_at`; `UNIQUE(run_id, canonical_path)` |

The Postgres mirror uses the parallel `pi_*` tables instead: `pi_runs`, `pi_run_events`, `pi_tool_executions`, `pi_file_mutations`, with matching column names apart from `payload` versus `payload_json`. `pi_file_mutations` is documented in the schema as a write-only audit trail, which is why only its unique key index survives.

`session_turn_index` is assigned by `SELECT MAX(session_turn_index) + 1` inside the insert transaction, so runs are ordered per session without a timestamp tie-break. `getRunDetail` also computes `linkedPlanRunId`: for a run with a `planAction`, it finds the newest earlier run in the same session whose `mode` is `plan`.

### Reads

`listSessionRuns` requires at least one of `sessionId` or `sessionFile` and orders by `session_turn_index`. `getRunDetail` returns events ordered by `sequence`, tool calls by `first_sequence` then id, mutations, and the linked plan run. `listPathProvenance` joins mutations to runs and left-joins tool calls for the tool name, ordered by `started_at` then turn index.

`apps/web/src/lib/pi/provenance-query.ts` turns those into JSON with a uniform error shape. `ProvenanceQueryApiError` extends `RequestContextError` with a `code`, and `respondWithProvenanceError` maps it to `{ ok: false, code, message }` with the error's status; anything else becomes 500 `provenance-query-failed`.

## Integration points

| Direction | Interface |
| --- | --- |
| Chat runtime | `recorder.record` per event; `recorder.close()` in the stream `finally` |
| SQLite | Shares `apps/web/src/lib/db/workspace-projection.ts`'s connection and database file |
| Postgres | Shares `createChatPostgresOperationQueue` with the session mirror, including its swallow-and-log behavior |
| Auth | `enforceRunOwnership`, `enforceChatSessionOwnership`, and the hosted `fetchUserSessionIds` filter |
| API | `GET /api/chat/runs`, `GET /api/chat/run`, `GET /api/chat/provenance` |

## Entry points for modification

| Change | File |
| --- | --- |
| Change what counts as a mutation | `POTENTIALLY_MUTATING_TOOLS` and `isPotentiallyMutatingTool` in `apps/web/src/lib/pi/run-provenance.ts` |
| Change snapshot scope or exclusions | `BASE_SNAPSHOT_ROOTS`, `IGNORED_DIRECTORIES`, `IGNORED_PATH_PREFIXES` in the same file |
| Change path identity | `normalizeProjectRelativePath` in `apps/web/src/lib/db/workspace-provenance.ts` |
| Add a provenance column | `ensureWorkspaceProvenanceSchema` in the same file, and the matching `pi_*` migration |
| Change response shapes | `apps/web/src/lib/pi/provenance-query.ts` |
| Change what is buffered remotely | `PostgresMirrorSink` in `apps/web/src/lib/db/provenance-sink.ts` |

Any change to `pi_*` columns needs a forward migration registered in `apps/web/src/lib/db/chat-migrations.ts` and a `pnpm chat:migrate` run.

## Key source files

| File | Role |
| --- | --- |
| `apps/web/src/lib/pi/run-provenance.ts` | Recorder, snapshotting, attribution, mutation derivation |
| `apps/web/src/lib/pi/provenance-query.ts` | Response builders and error mapping |
| `apps/web/src/lib/db/provenance-sink.ts` | Sink interface and three implementations |
| `apps/web/src/lib/db/workspace-provenance.ts` | SQLite schema, writes, reads, path normalization |
| `apps/web/src/lib/db/workspace-projection.ts` | SQLite connection and projection schema |
| `apps/web/src/routes/api/chat/provenance.ts` | Path provenance route |
| `apps/web/src/lib/pi/chat-runtime/handlers/run.ts` | Run detail handler |
| `apps/web/src/lib/pi/chat-runtime/handlers/runs.ts` | Session runs handler |

Related pages: [Systems](systems) · [Session persistence](systems--session-persistence) · [Chat runtime](systems--chat-runtime) · [Workspace system](systems--workspace-system) · [Transcript and events](primitives--transcript-and-events) · [Data models](reference--data-models)
