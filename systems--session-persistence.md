# Session persistence

Active contributors: Zachary Bensalem

Fleet Pi implements a tiered session persistence architecture. Chat sessions originate as local newline-delimited JSON (JSONL) files managed by `@earendil-works/pi-coding-agent`. In hosted and multi-tenant environments, these sessions synchronize into a relational Postgres schema on Neon with strict row-level security (RLS). Hosted Agent sessions on Cloudflare Workers instead keep their canonical transcript in SQLite-backed Durable Objects (`UserPiDurable`); Neon then serves only the Worker mirror, ownership checks, and cold-start recovery for local sessions.

## Purpose

Fleet Pi's persistence layer solves several distinct operational requirements across development and production environments:

- **Pi SDK native format**: Preserves compatibility with `@earendil-works/pi-coding-agent`'s native tree-structured JSONL format on disk.
- **Stateless edge recovery**: Reconstructs ephemeral JSONL working copies on container cold starts from the Postgres mirror (`recoverOwnedSessionFile`).
- **Multi-tenant isolation and security**: Enforces tenant boundaries via Postgres RLS policies and database-level ownership functions (`fleet_pi_check_session_owner`).
- **Searchable relational projection**: Extracts normalized message previews, token usages, costs, tool execution states, and file mutation audit trails for UI queries and analytics.
- **Comprehensive deletion and privacy**: Implements single-session tombstoning and complete account erasure (`DELETE /api/chat/account`) across Postgres, local disk, and Durable Objects.
- **Storage lifecycle management**: Retains lightweight session trees permanently while pruning high-churn streaming events via a 90-day TTL purge.

## Directory layout

Session persistence and database synchronization modules span both the Pi runtime and database directories:

```text
apps/web/src/lib/
├── pi/
│   ├── server-sessions.ts           # SessionManager factory, listing, hydration, and plan restoration
│   ├── session-paths.ts             # Ephemeral hosted path routing (/tmp/.fleet/sessions/<userId>)
│   ├── plan-state.ts                # Plan mode custom entry parser and serializer
│   ├── use-chat-storage.ts          # Client-side localStorage persistence by session scope
│   └── server-shared.ts             # Path resolution and safe realpath confinement helpers
└── db/
    ├── chat-postgres-schema.ts      # Core DDL for pi_sessions, entries, runs, and RLS policies
    ├── pi-session-mirror.ts         # Top-level sync orchestration and mirror metrics
    ├── pi-session-mirror-entries.ts # Normalization of raw Pi entries into relational columns
    ├── pi-session-mirror-reads.ts   # Query helpers for session summaries and metadata
    ├── pi-session-mirror-writes.ts  # Transactional upserts for sessions, runs, and events
    ├── pi-session-ownership-db.ts   # Ownership verification, connection pooling, and RLS context
    ├── pi-session-recovery.ts       # Cold-start JSONL reconstruction from Neon mirror
    ├── pi-session-tombstones.ts     # In-memory tombstone tracker
    └── pi-session-deletion.ts       # Cascading session deletion and full account erasure
apps/web/scripts/
└── purge-chat-mirror.ts             # 90-day TTL purge script for aged pi_run_events
```

## Key abstractions

| Abstraction | Description |
| --- | --- |
| `SessionManager` | The `@earendil-works/pi-coding-agent` manager handling disk I/O, branching, and message history within a single `.jsonl` file. |
| `SessionHeader` | The first line of a session file defining `id`, `cwd`, `timestamp`, `version`, and optional `parentSession`. |
| `SessionEntry` | An individual entry line in JSONL representing a user message, assistant turn, custom payload, or compaction point. |
| `PiSessionMirrorInput` | Extracted session metadata and normalized entries prepared for Postgres transaction commit. |
| `pi_sessions` | Primary Postgres table tracking session ownership, paths, entry counts, previews, and timestamps. |
| `pi_session_entries` | Relational table storing individual entry records and full `raw_entry` JSONB blobs. |
| `pi_session_tombstones` | Postgres table recording deleted session IDs to prevent resurrection or stale re-indexing. |
| `StoredChatSessions` | Client localStorage object mapping active session metadata separately for `normal` and `harness` scopes. |

## How it works

### Local JSONL layout and directory resolution

On local filesystems, sessions are stored as `.jsonl` files where each line is an independent JSON object:

- **Line 0 (`SessionHeader`)**: `{ type: "session", version: 3, id: "<uuid>", timestamp: "...", cwd: "..." }`.
- **Subsequent lines (`SessionEntry`)**: User messages, model responses with tool call arrays, tool results, and custom extension events.
- **Local development path**: `.fleet/sessions/` within the repository root.
- **Hosted ephemeral path**: In hosted environments, `resolveHostedUserSessionDir` scopes sessions under `/tmp/.fleet/sessions/<userId>/`. Hosted Agent sessions never use this path, because their transcript lives in the Durable Object.

### SessionManager lifecycle and path confinement

`apps/web/src/lib/pi/server-sessions.ts` manages file lifecycle via `SessionManager`:

1. **Creation**: `createNewChatSession` invokes `SessionManager.create(projectRoot, sessionDir)`. It synchronizes session metadata to the mirror without writing empty message blobs to avoid poisoning cold-start hydration.
2. **Opening**: `openSessionManager` opens an existing `.jsonl` file.
3. **Listing**: `listChatSessions` calls `SessionManager.list(projectRoot, sessionDir)` and merges local files with mirrored records via `mergeChatSessionLists`.
4. **Path security**: Before opening or listing, `isUsableSessionFile` resolves symlinks via `safeRealpath` and verifies that the resolved path is strictly contained inside `sessionDir` via `isPathInside`. Requests containing path traversal characters (`../`) or referencing external files fail validation.

### Transcript conversion and hydration

When an existing session is loaded into the web UI, `hydrateChatSession` reads entries from `sessionManager.getBranch()`:

- **Message mapping**: `sessionEntriesToChatMessages` converts branch entries into `ChatMessage` wire structures.
- **ID stability**: Client-generated optimistic message UUIDs are preserved across reloads via `applyChatMessageIdMap` and `restoreChatMessageIdMap`.
- **Graceful reset**: If a requested `sessionId` or `sessionFile` cannot be found on disk or in the mirror, `didRequestedSessionReset` marks `sessionReset: true` and yields an empty session rather than throwing a user-facing error.

### Plan-state custom entries

Fleet Pi's Plan mode persists intermediate progress directly into the session JSONL rather than maintaining separate metadata files:

- **Storage**: Persisted as a custom entry: `{ type: "custom", customType: "plan-mode", data: { enabled, executing, todos, pendingDecision, pendingDecisionToolCallId } }`.
- **Restoration**: During hydration, `restorePersistedPlanState` reads the latest `plan-mode` custom entry from `sessionManager.getEntries()`.
- **UI synthesis**: `attachPersistedPlanPart` checks if active todos exist. If present, it creates a synthetic `tool-PlanWrite` tool part (`createPlanToolPart`) and appends it to the last assistant message so the web interface displays the interactive plan card seamlessly.

### Browser client storage pointers

The frontend maintains current session pointers in browser `localStorage` through `apps/web/src/lib/pi/use-chat-storage.ts`:

- **Scope separation**: To avoid collisions between standard chats and evaluation benchmarks, `StoredChatSessions` maintains two isolated pointers:
  - `normal`: Active session for `agent` and `plan` modes.
  - `harness`: Active session for evaluation and benchmark runs.
- **Storage keys**:
  - `fleet-pi-chat-sessions`: JSON object holding `{ normal: ChatSessionMetadata, harness: ChatSessionMetadata }`.
  - `fleet-pi-chat-mode`: Active mode string (`"agent"`, `"plan"`, or `"harness"`).
  - `fleet-pi-chat-session`: Fallback key maintained for backward compatibility.
- **SSR hydration**: Defaults to `"agent"` on initial render to prevent SSR hydration mismatches, then applies stored values during `useEffect`.

### Neon Postgres relational mirror

When `FLEET_PI_CHAT_DATABASE_URL` is set, `syncPiSessionMirror` captures session history in Neon Postgres.

#### Schema architecture

The mirror schema (`apps/web/src/lib/db/chat-postgres-schema.ts`) decomposes sessions into relational tables:

- `pi_sessions`: Session metadata, cwd, message counts, first message preview, and sync timestamps.
- `pi_session_entries`: Normalized entry fields (`role`, `provider`, `model_id`, `tokens_total`, `cost_total`) and complete `raw_entry` JSONB.
- `pi_runs`: Execution turns initiated by user prompts (`started_at`, `completed_at`, `status`, `mutation_count`).
- `pi_run_events`: Stream events emitted during a run.
- `pi_tool_executions`: Tool calls, arguments, outputs, and claimed paths.
- `pi_file_mutations`: Audit trail of created, modified, or deleted workspace files.
- `pi_session_tombstones`: Records deleted session IDs.

#### Mirror synchronization and trust zones

`syncPiSessionMirrorSafely` orchestrates writes using `withChatPostgresTransaction`:

- **Entry extraction**: `extractPiSessionMirrorInput` parses the session header and entries, determines `createdAt`/`updatedAt` bounds, and extracts previews via `findFirstMessagePreview`.
- **Normalization**: `mapSessionEntryToMirrorRow` normalizes entries via `normalizeEntry`.
- **Trust zone behavior**: On Cloudflare Workers, `shouldFailClosedOnFunctionMirrorWrite()` returns true, so a failed mirror write throws and fails the turn, preventing unpersisted state loss on ephemeral containers. In local development the same guard returns false, so failures log a warning and allow the turn to proceed.
- **Metrics**: `mirrorMetrics` increments `attempts`, `successes`, and `failures` for diagnostics.

### Cold-start recovery from mirror

Serverless runtimes frequently destroy local `/tmp` directories between invocations. When a user requests a session that is absent from local disk, `recoverOwnedSessionFile` in `apps/web/src/lib/db/pi-session-recovery.ts` transparently reconstructs it:

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant Server as Server (server-sessions)
    participant FS as Local Disk (/tmp/.fleet/sessions)
    participant Neon as Neon Postgres

    Client->>Server: hydrateChatSession(sessionId)
    Server->>FS: Check if file exists on disk
    FS-->>Server: File missing (cold start)
    Server->>Neon: resolveOwnedMirrorSession(sessionId, userId)
    Neon-->>Server: Session metadata row
    Server->>Neon: SELECT * FROM pi_session_entries WHERE session_id = $1 ORDER BY timestamp
    Neon-->>Server: Array of raw_entry JSONB rows
    Server->>FS: Reconstruct JSONL file (SessionHeader + raw entries)
    Note over FS: Written with secure 0o600 file / 0o700 dir permissions
    Server->>FS: SessionManager.open(reconstructedPath)
    FS-->>Server: SessionManager handle
    Server-->>Client: 200 OK (Hydrated ChatSessionResponse)
```

1. **Ownership verification**: Resolves the session row within the caller's RLS scope via `resolveOwnedMirrorSession`.
2. **Entry retrieval**: Loads all matching entries from `pi_session_entries` sorted by `entry_timestamp ASC, entry_id ASC`.
3. **Reconstruction**: Synthesizes a valid `SessionHeader` as Line 0 and appends each `raw_entry` object sequentially.
4. **Secure file creation**: Writes the recovered `.jsonl` file under `sessionDir` using restrictive permissions (`0o700` parent directory, `0o600` file mode).
5. **Resume**: Hands the reconstructed file to `SessionManager.open`, completely transparent to the user.

### Ownership probes and RLS enforcement

Multi-tenant security is enforced at the database level:

- **Non-owner database role**: The application connects using the `fleet_pi_app` Postgres role. `assertChatRuntimeRole` checks that the connection role does not possess `rolsuper` or `rolbypassrls`, failing closed if misconfigured.
- **Transaction-scoped user context**: All queries run inside transactions where `app.current_user_id` is set via `SELECT set_config('app.current_user_id', $1, true)`.
- **Table policies**: Tables enforce `FORCE ROW LEVEL SECURITY`. Policies permit access only when `user_id = current_setting('app.current_user_id', true)` or via foreign-key subqueries against owned `pi_sessions`.
- **Database ownership function**: `fleet_pi_check_session_owner(sessionId, userId)` returns one of four statuses:
  - `owned`: The user owns the active session.
  - `unowned`: The session belongs to another tenant (access denied).
  - `tombstoned`: The session was previously deleted.
  - `missing`: The session ID does not exist.
- **Probe verification**: `verifySessionOwnership` executes with 3-attempt exponential backoff (100ms, 200ms, 400ms) to withstand transient network drops.

### Chat mirror pool

`createChatPostgresPool()` in `apps/web/src/lib/db/pi-session-ownership-db.ts` caps the pool at 5 connections (`max: 5`), with a 30-second idle timeout and a 5-second connection timeout. `getChatPostgresPool()` returns a request-scoped pool inside a Cloudflare Worker request and a module-scope pool elsewhere.

The pool now serves three consumers only: the Worker mirror, session ownership checks, and cold-start recovery. The retired Neon Function chat runtime was a fourth consumer and is gone. `docs/runbooks/deployment-release-gate.md` records the scoped-down reading under "Chat mirror Postgres pool (NEON-013)".

### Deletion and account erasure

Fleet Pi guarantees that deleted transcripts cannot leak or be restored from mirror caches:

#### Single session deletion (`deleteOwnedPiSession`)

1. Validates ownership via `resolveOwnedMirrorSession`.
2. Registers an in-memory tombstone via `markPiSessionDeleted(sessionId)`.
3. Inserts a record into `pi_session_tombstones` to block future sync or recovery.
4. Issues `DELETE FROM pi_sessions WHERE id = $1 AND user_id = $2`, which cascades across `pi_session_entries`, `pi_runs`, `pi_run_events`, `pi_tool_executions`, and `pi_file_mutations`.
5. Deletes local `.jsonl` files via `unlinkSync` and purges the runtime cache via `evictPiRuntimeForDeletedSession`.

#### Account erasure (`eraseUserPiData`)

Invoked when a user calls `DELETE /api/chat/account`:

1. Queries all session IDs belonging to `userId`.
2. Inserts tombstones into `pi_session_tombstones` for all owned sessions.
3. Deletes all user rows from `pi_sessions`, `pi_user_providers` (wiping encrypted BYOK keys), and `pi_user_settings`.
4. Evicts all active runtime instances and Daytona sandbox authorizations for the user.
5. In hosted environments, triggers `eraseHostedDurableData` to execute `DELETE /data` (`ctx.storage.deleteAll()`) on the user's `UserPiDurable` instance.
6. Per ADR 0004, identity rows in Better Auth are left intact; only conversation transcripts, settings, and BYOK secrets are destroyed.

### Purge TTL and database maintenance

High-frequency token and delta streaming makes `pi_run_events` the fastest-growing table in the database (~1 MB/day per active developer).

The purge maintenance script `apps/web/scripts/purge-chat-mirror.ts` enforces a 90-day time-to-live:

- **Schedule & execution**: Run via `pnpm --filter web chat:purge` (supports `--dry-run`).
- **Targeted deletion**: Deletes rows where `recorded_at < now() - INTERVAL '90 days'` leveraging the `pi_run_events(recorded_at)` index.
- **Safety guarantee**: Pi JSONL files and primary `pi_sessions` / `pi_session_entries` records remain untouched; only granular stream events are purged.
- **RLS handling**: Runs under `FLEET_PI_CHAT_MIGRATION_DATABASE_URL`. If the owner connection lacks `rolbypassrls`, it wraps the purge in transactional `DISABLE` and `ENABLE ROW LEVEL SECURITY` commands so cross-user maintenance is not silently filtered.

## Data flow across persistence layers

```mermaid
graph TD
    subgraph Browser["Client (Browser)"]
        LocalStorage["localStorage\n(fleet-pi-chat-sessions)"]
        ChatState["Chat Stream Reducer"]
    end

    subgraph LocalEngine["Local runtime"]
        SessionMgr["SessionManager\n(@earendil-works/pi-coding-agent)"]
        JSONLFiles["Local /tmp JSONL\n(.fleet/sessions/*.jsonl)"]
        Recovery["Session Recovery\n(pi-session-recovery.ts)"]
    end

    subgraph RelationalDB["Neon Postgres (RLS fleet_pi_app)"]
        PiSessions["pi_sessions"]
        PiEntries["pi_session_entries"]
        PiRuns["pi_runs & events"]
        Tombstones["pi_session_tombstones"]
    end

    subgraph HostedRuntime["Cloudflare Workers (Hosted)"]
        UserDO["UserPiDurable\n(Durable Object)"]
        DOSQLite[("DO SQLite Storage\n(pi-durable)")]
    end

    LocalStorage -.->|Pointers: sessionId / scope| ChatState
    ChatState -->|Local turn| SessionMgr
    SessionMgr <-->|Read / Append| JSONLFiles
    SessionMgr -->|syncPiSessionMirror| RelationalDB

    ChatState -->|Hosted turn| UserDO
    UserDO <-->|Transcripts & Views| DOSQLite

    JSONLFiles -.->|Missing on cold start| Recovery
    Recovery -->|Query owned entries| RelationalDB
    Recovery -->|Rebuild JSONL| JSONLFiles

    RelationalDB -->|Check tombstones| Tombstones
```

## Integration points

- **Chat Turn Execution**: `apps/web/src/lib/pi/handle-chat-turn.ts` triggers `syncPiSessionMirrorSafely` at the completion of local turns.
- **Route Handlers**: `apps/web/src/lib/pi/chat-runtime/handlers/session.ts` gates `/api/chat/session` GET and DELETE requests through `enforceChatSessionOwnership`.
- **Account Deletion**: `apps/web/src/routes/api/chat/account.ts` invokes both `eraseUserPiData` and `eraseHostedDurableData`.
- **Runtime Cache**: `apps/web/src/lib/pi/server-runtime.ts` coordinates eviction when sessions are deleted or invalidated.

## Key source files

| File | Purpose |
| --- | --- |
| `apps/web/src/lib/pi/server-sessions.ts` | Session file resolution, `SessionManager` lifecycle, transcript hydration, and plan-state attachment. |
| `apps/web/src/lib/pi/session-paths.ts` | Configures ephemeral user-isolated paths (`/tmp/.fleet/sessions/<userId>`). |
| `apps/web/src/lib/pi/plan-state.ts` | Serializes and restores `plan-mode` custom entries within session transcripts. |
| `apps/web/src/lib/pi/use-chat-storage.ts` | Manages client-side session pointers across normal and harness scopes in `localStorage`. |
| `apps/web/src/lib/db/pi-session-mirror.ts` | Orchestrates transactional synchronization of session trees and run events to Neon Postgres. |
| `apps/web/src/lib/db/pi-session-recovery.ts` | Transparently reconstructs missing JSONL files from Postgres entries on cold starts. |
| `apps/web/src/lib/db/pi-session-ownership-db.ts` | Enforces Postgres RLS policies, connection roles, and ownership verification queries. |
| `apps/web/src/lib/db/pi-session-deletion.ts` | Implements single-session cascading deletes and multi-table account data wipes. |
| `apps/web/src/lib/db/chat-postgres-schema.ts` | Postgres migration schema definitions, table constraints, and RLS policies. |
| `apps/web/scripts/purge-chat-mirror.ts` | Scheduled script executing 90-day TTL data retention purges on `pi_run_events`. |

## Entry points for modification

- **Adding new session entry types**: Update `normalizeEntry` in `apps/web/src/lib/db/pi-session-mirror-entries.ts` and adjust `mapSessionEntryToMirrorRow` in `apps/web/src/lib/db/pi-session-mirror.ts`.
- **Adjusting session file locations**: Modify `HOSTED_EPHEMERAL_SESSION_BASE` in `apps/web/src/lib/pi/session-paths.ts`.
- **Tuning stream retention policy**: Modify `TTL_DAYS` in `apps/web/scripts/purge-chat-mirror.ts`.
- **Extending ownership policies**: Update database rules in `apps/web/src/lib/db/chat-postgres-schema.ts` and ownership status checks in `apps/web/src/lib/db/session-ownership.ts`.

## Related links

- [Durable agent runtime](systems--durable-agent-runtime)
- [Durable hosting](apps--web--durable-hosting)
- [Chat runtime](systems--chat-runtime)
- [Session and run](primitives--session-and-run)
- [Security](security)
