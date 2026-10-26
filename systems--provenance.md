# Provenance

Active contributors: Zachary Bensalem

Fleet Pi records what each agent run did: stream events, tool calls, and file mutations. The record answers "which run changed this file?" and "what happened during this turn?". It is an audit trail, not a source of truth for chat transcripts.

Two sinks receive the same events:

- A local SQLite store in `workspace-projection.sqlite` (`provenance_*` tables).
- A Postgres mirror in `pi_runs`, `pi_run_events`, `pi_tool_executions`, and `pi_file_mutations`.

A `CompositeProvenanceSink` fans out to both. A failure in one sink does not abort the other, and neither failure aborts the chat turn.

## Recording

`createRunProvenanceRecorder` in `apps/web/src/lib/pi/run-provenance.ts` wraps the chat stream. It opens local SQLite when possible, always opens the Postgres mirror, and then observes `ChatStreamEvent` values.

On `start`, it creates a run row keyed by the stream's `runId` and records the session id, session file, mode, plan action, and start time. Every later event increments a sequence and is appended with a summary and the full payload.

Tool events are tracked as `TrackedToolCall` records. Each one keeps:

- tool call id and tool name
- last seen state
- claimed paths
- first and last sequence number
- error flag
- whether the tool can mutate files

Potentially mutating tools are `bash`, `edit`, `resource_install`, `write`, `workspace_edit`, and `workspace_write`.

On `done` or `error`, the recorder finalizes the run, computes the mutation diff, and updates aggregates. A new turn that starts while a run is active finalizes the old run as `aborted` with "Run interrupted by a new turn."

## File mutation detection

Local runs snapshot the filesystem before tools execute and compare it afterward. The snapshot walks:

- `agent-workspace/`
- `.pi/`
- any path claimed by a tool call

It ignores VCS, build, cache, and generated directories: `.git`, `.turbo`, `.tanstack`, `.vinxi`, `.vite`, `.factory`, `.fleet`, `node_modules`, `dist`, `build`, `coverage`. It also ignores `agent-workspace/indexes/`, `apps/web/.tanstack/`, and `apps/web/.vinxi/`.

Each entry stores a SHA-256 digest and size. After the run, the recorder compares before and after maps:

| Change | Mutation kind |
| --- | --- |
| Path only in after | `created` |
| Path only in before | `deleted` |
| Both, different digest | `updated` |

The recorder normalizes paths against the project root, rejects paths outside it, and records the tool call that claimed the path when one exists. Bash mutations can be attributed to the command's `claimedPaths`; unclaimed bash writes may appear as path mutations without a tool name.

Daytona sessions skip local snapshots. The agent writes to the remote volume, which the host process cannot see, so snapshotting would walk the local project and detect nothing while blocking the stream. Hosted Daytona runs still record events and tool calls; file mutation rows come from whatever paths the tools claim, not from a host-side diff.

## Data model

### SQLite

`apps/web/src/lib/db/workspace-provenance.ts` creates six tables in the projection database:

| Table | Purpose |
| --- | --- |
| `provenance_sessions` | Session identity and file path |
| `provenance_runs` | One row per turn with status, mode, counts, preview, error |
| `provenance_run_events` | Ordered stream events with payload JSON |
| `provenance_tool_calls` | Tool input, output, claimed paths, sequence range |
| `provenance_mutations` | Path-level created/updated/deleted rows with digests and sizes |
| Projection tables | Shared with the workspace indexer in the same database |

Run statuses are `in_progress`, `completed`, `errored`, and `aborted`. Mutation kinds are `created`, `updated`, and `deleted`.

### Postgres

The hosted mirror uses the same shape under different names. All four tables are owner-scoped and protected by `FORCE ROW LEVEL SECURITY`, like every other `pi_*` table. The runtime role `fleet_pi_app` can read and write its own rows but cannot bypass policies.

`pi_file_mutations` is documented as a write-only audit trail. It records each mutation for forensics and aggregate counts; no product query reads mutation detail from Postgres today. Local SQLite is the read path for the API.

## Query API

Three authenticated endpoints read the local store:

| Endpoint | Parameters | Returns |
| --- | --- | --- |
| `GET /api/chat/runs` | `sessionId` or `sessionFile` | Run summaries for a session, newest turn first |
| `GET /api/chat/run` | `id` | One run with events, tool calls, mutations, and linked plan run |
| `GET /api/chat/provenance` | `path` | Runs and mutations that touched a canonical path |

`GET /api/chat/runs` requires a session identifier; without one it returns `session-identifier-required` with status 400. `GET /api/chat/run` requires an id and enforces run ownership. `GET /api/chat/provenance` normalizes the path and enforces session ownership for hosted users by filtering to session ids owned by the caller.

Error responses use `{ ok: false, code, message }`. Codes come from `ProvenanceQueryApiError`; unexpected failures return `provenance-query-failed` with status 500.

The run detail response includes `linkedPlanRunId` when a plan decision points at a prior run, so a UI can connect a plan approval to the run that produced it.

## Run summaries

A `ProvenanceRunSummary` carries:

- `runId`, `assistantMessageId`, `sessionId`, `sessionFile`
- `sessionTurnIndex`, `mode`, `planAction`
- `status`, `assistantPreview`, `errorMessage`
- `eventCount`, `toolCallCount`, `mutationCount`
- `startedAt`, `completedAt`

The assistant preview is a short text excerpt for list views. The error message is populated for `errored` runs. Counts are aggregates maintained at finalize time, so list queries do not need to join event tables.

## Path canonicalization

`normalizeCanonicalPath` resolves a path against the project root and converts it to a repo-relative POSIX path. `normalizeSessionFilePath` does the same for session files, rejecting paths outside the project.

Canonical paths are what the provenance API accepts and returns. This keeps `/Users/...`, relative paths, and sandbox paths from creating duplicate identities for the same file.

## Retention and failure behavior

- Local provenance lives as long as the local projection database. `chat:purge` removes expired mirror rows, not the local SQLite file.
- Postgres provenance cascades from `pi_sessions`; deleting a session removes its runs, events, tool calls, and mutations.
- Account erasure removes the user's Postgres rows and the hosted Durable Object. Local SQLite belongs to the machine, not the account.
- If the local store cannot open, the recorder logs a warning and continues with Postgres only.
- Postgres writes go through the chat operation queue and fail open for the stream. A mirror failure is logged, not surfaced as a chat error.

The design bias is clear: provenance must never break a turn. That makes it useful for investigation, not suitable as a billing or compliance ledger without additional guarantees.

## Key files

| File | Purpose |
| --- | --- |
| `apps/web/src/lib/pi/run-provenance.ts` | Stream recorder, snapshots, diffing, finalize |
| `apps/web/src/lib/db/workspace-provenance.ts` | SQLite schema and queries |
| `apps/web/src/lib/db/provenance-sink.ts` | SQLite, Postgres, and composite sinks |
| `apps/web/src/lib/pi/provenance-query.ts` | Response builders and error mapping |
| `apps/web/src/routes/api/chat/provenance.ts` | Path provenance endpoint |
| `apps/web/src/lib/pi/chat-runtime/handlers/runs.ts` | Session run list handler |
| `apps/web/src/lib/pi/chat-runtime/handlers/run.ts` | Run detail handler |
| `apps/web/src/lib/db/chat-postgres-schema.ts` | Hosted `pi_*` provenance tables and policies |

## Related pages

- [Systems index](systems)
- [Session persistence](systems--session-persistence)
- [Chat runtime](systems--chat-runtime)
- [Workspace system](systems--workspace-system)
- [Data models](reference--data-models)
- [Chat endpoints](api--chat-endpoints)
