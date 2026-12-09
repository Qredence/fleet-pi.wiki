# Session persistence

Active contributors: Zachary Bensalem

Fleet Pi persists conversations twice, with one of the two always derived. The canonical transcript is a Pi JSONL file locally, or the user's Durable Object when hosted. Neon Postgres holds an optional mirror that makes session lists, ownership checks, and recovery possible after a Worker isolate disappears. This page covers the transcript side plus the `pi_*` schema that supports it.

## Purpose

The mirror solves three problems on hosted deploys: a Worker isolate has no durable disk, so a user's session list cannot come from the filesystem; deciding whether a request may open a session needs an authoritative owner record rather than a file path; and a session opened after an isolate restart needs its JSONL rebuilt from somewhere.

Everything else stays canonical in Pi sessions or the Durable Object. `apps/web/src/lib/db/pi-session-mirror.ts` states it in code: the mirror is derived, writes are fail-open by default, and the JSONL file remains the source of truth locally.

## Directory layout

```
apps/web/src/lib/db/
├── chat-postgres-schema.ts              # Base tables, policies, grants
├── chat-migrations.ts                   # Ordered runner used by pnpm chat:migrate
├── chat-postgres-force-rls.ts           # FORCE ROW LEVEL SECURITY
├── chat-postgres-rls-strict.ts          # Policy definitions
├── chat-postgres-jwt-user-policies.ts   # fleet_pi_current_user_id()
├── chat-postgres-app-role-grants.ts     # fleet_pi_app grant reconciliation
├── chat-postgres-session-owner-fn.ts    # fleet_pi_check_session_owner
├── chat-postgres-session-tombstones.ts  # pi_session_tombstones
├── chat-postgres-mirror-watermark.ts    # last_synced_entry_* columns
├── chat-postgres-user-id-uuid.ts        # UUID conversion, orphan quarantine
├── app-role.ts                          # DEFAULT_APP_ROLE, withAppRole
├── pi-session-mirror.ts                 # sync, extract, safe wrapper
├── pi-session-mirror-writes.ts          # upserts, run events, mutations
├── pi-session-mirror-entries.ts         # incremental entry sync, watermark
├── pi-session-mirror-reads.ts           # session summaries
├── pi-session-postgres.ts               # Operation queue, transactions
├── pi-session-ownership-db.ts           # Pool, role check, ownership
├── pi-session-recovery.ts               # JSONL reconstruction
├── pi-session-deletion.ts               # Tombstone, delete, user erase
├── pi-session-tombstones.ts             # In-process deleted id set
└── postgres-batch.ts                    # Chunked multi-row INSERT

apps/web/src/lib/pi/
├── server-sessions.ts     # SessionManager create/open, hydration, recovery
├── session-paths.ts       # /tmp/.fleet/sessions/<userId>
└── server-shared.ts       # getSessionDir
```

## Key abstractions

| Name | Defined in | Meaning |
| --- | --- | --- |
| `SessionManager` | `@earendil-works/pi-coding-agent` | Owns one JSONL file; `create`, `open`, `list` |
| `isUsableSessionFile(file, dir)` | `apps/web/src/lib/pi/server-sessions.ts` | Exists, and its realpath is inside the session dir realpath |
| `resolveSessionFileWithRecovery` | same | Falls back to `recoverOwnedSessionFile` when the file is missing |
| `hydrateChatSession` | same | Opens JSONL, maps entries to `ChatMessage[]`, restores plan state |
| `syncPiSessionMirrorSafely` | `apps/web/src/lib/db/pi-session-mirror.ts` | Counts attempts and never throws unless fail-closed is on |
| `readPiSessionSyncState` | `apps/web/src/lib/db/pi-session-mirror-entries.ts` | Watermark plus prior entry count |
| `recoverOwnedSessionFile` | `apps/web/src/lib/db/pi-session-recovery.ts` | Rebuilds JSONL under the user's session dir |
| `verifySessionOwnership` | `apps/web/src/lib/db/pi-session-ownership-db.ts` | Retries, then applies fail-closed policy |
| `withUserContext(pool, userId, op)` | same | `BEGIN`, `set_config('app.current_user_id')`, `COMMIT` |
| `assertChatRuntimeRole` | same | Rejects a role with `rolbypassrls` or `rolsuper` when fail-closed |
| `runChatMigrations` | `apps/web/src/lib/db/chat-migrations.ts` | Base schema, ledger-gated migrations, then reconciliation |
| `DEFAULT_APP_ROLE` | `apps/web/src/lib/db/app-role.ts` | `fleet_pi_app`; `FLEET_PI_APP_ROLE` can rotate it |

## Tables

```mermaid
erDiagram
    pi_sessions ||--o{ pi_session_entries : "session_id"
    pi_sessions ||--o{ pi_runs : "session_id"
    pi_runs ||--o{ pi_run_events : "run_id"
    pi_sessions ||--o{ pi_tool_executions : "session_id"
    pi_runs ||--o{ pi_tool_executions : "run_id"
    pi_runs ||--o{ pi_file_mutations : "run_id"
    pi_sessions ||--o| pi_session_tombstones : "session_id"
```

| Table | Key columns |
| --- | --- |
| `pi_sessions` | `id` PK, `user_id`, `session_file_path` UNIQUE, `cwd`, `version` (`CHECK >= 3`), counts and first-message preview, plus the `last_synced_entry_*` watermark. Indexed on `(user_id, updated_at DESC)`. |
| `pi_session_entries` | `(session_id, entry_id)` PK, `parent_entry_id`, `entry_type`, `role`, `content_text`, `is_error`, `raw_entry` JSONB as the source of truth. |
| `pi_runs` | `id` PK, `session_id`, `assistant_message_id`, `session_turn_index`, `mode`, `plan_action`, `status`, counts, `started_at`, `completed_at`. |
| `pi_run_events` | `(run_id, sequence)` PK, `event_type`, `summary`, `payload` JSONB. Batched at finalize. |
| `pi_tool_executions` | `id` PK, `(run_id, tool_call_id)` UNIQUE, `tool_name`, `state`, `is_error`, `input`, `output`, `claimed_paths` TEXT[]. |
| `pi_file_mutations` | `id` PK, `(run_id, canonical_path)` UNIQUE, `kind`, digests and sizes. Delete-then-insert per run. |
| `pi_session_tombstones` | `session_id` PK, `user_id`, `deleted_at`. The app role gets `SELECT, INSERT` only. |
| `pi_user_providers` | `(user_id, provider_id)` PK, `encrypted_key`, `auth_type`, `encrypted_payload`. BYOK, not transcript. |
| `pi_user_settings` | `user_id` PK, `settings` JSONB. Per-user Pi settings overlay. |
| `fleet_pi_chat_migrations` | `id` PK, `applied_at`. Migration ledger. |

Several indexes were dropped by later migrations, and the schema file warns not to recreate them because the base SQL runs before the ledger-gated migrations on every `chat:migrate`.

## How it works

### Session creation and directory resolution

`getSessionDir` in `apps/web/src/lib/pi/server-shared.ts` branches on `isDeployedChatRuntimeSurface()`. Deployed runtimes always use `resolveHostedUserSessionDir(userId)` (`/tmp/.fleet/sessions/<userId>`); local runtimes use `settingsManager.getSessionDir()` resolved against the project root, defaulting to `<projectRoot>/.fleet/sessions`.

`createSessionManager` in `apps/web/src/lib/pi/server-sessions.ts` resolves the requested file, then opens it or creates a fresh session. `sessionReset` is true whenever a requested identifier did not resolve. A missing, outside-root, or unreadable file never surfaces an error. `hydrateChatSession` also refuses a `durable:` id with no `sessionFile` (`"Durable sessions are not JSONL transcripts"`), because those go through `readOrHydrateSession` in `apps/web/src/lib/pi/chat-runtime/session-read.ts`.

`listChatSessions` maps `SessionManager.list` results to `ChatSessionInfo` and, when a user id and the mirror are both available, merges mirrored summaries through `mergeChatSessionLists`. The merge keeps only sessions present in the mirror, prefers the local entry when both exist, skips mirror-only sessions with zero messages, and sorts by `modified` descending.

### Mirror write

```mermaid
sequenceDiagram
    participant Turn as handleChatTurn
    participant Safe as syncPiSessionMirrorSafely
    participant Tx as withChatPostgresTransaction
    participant W as upsertPiSessionMirror
    participant Rec as pi-session-recovery
    Turn->>Safe: sessionManager, userId
    Safe->>Tx: BEGIN + set_config(app.current_user_id)
    Tx->>W: INSERT pi_sessions ON CONFLICT
    W->>W: readPiSessionSyncState (before upsert)
    W->>W: upsertPiSessionEntriesIncremental
    W->>W: UPDATE last_synced_entry_* in same tx
    Tx-->>Safe: COMMIT
    Note over Rec: Later, after an isolate restart
    Turn->>Rec: recoverOwnedSessionFile(sessionId, userId, sessionDir)
    Rec->>Rec: resolveOwnedMirrorSession
    Rec->>Rec: SELECT entries ORDER BY entry_timestamp, entry_id
    Rec->>Rec: write header + entries as JSONL (0600)
```

`syncPiSessionMirror` runs inside `withChatPostgresTransaction`, which asserts the runtime role, opens a client, begins a transaction, sets `app.current_user_id` when a user id exists, runs the operation, and commits. `syncPiSessionMirrorSafely` wraps it with counters (`mirrorMetrics`) and either logs or rethrows depending on `shouldFailClosedOnFunctionMirrorWrite()`, true only for `FLEET_PI_DEPLOYMENT=cloudflare`.

The write is watermark-driven. `readPiSessionSyncState` is called before the session upsert because the upsert overwrites `entry_count`. A full sync happens when no watermark exists or the incoming entry count is smaller than the stored one, which covers compaction and rollback reordering. Otherwise only entries after the watermark in `(entry_timestamp, entry_id)` order are upserted, and the new watermark is written in the same transaction so a failed sync cannot skip entries.

The entry upsert uses `insertRowsChunked` with 50 rows per statement, an `ON CONFLICT ... WHERE pi_session_entries.raw_entry IS DISTINCT FROM EXCLUDED.raw_entry` guard, and `sanitizeForMirror` on the raw JSON.

### Ownership

`enforceChatSessionOwnership` in `apps/web/src/lib/auth/chat-api-auth.ts` short-circuits for `durable:` ids with no `sessionFile`. Otherwise it resolves a session id (from `sessionFile` via `fleet_pi_lookup_session_id_by_file` when necessary) and calls `verifySessionOwnership`.

Ownership status comes from `fleet_pi_check_session_owner(text, text)` in `apps/web/src/lib/db/chat-postgres-session-owner-fn.ts`, a `SECURITY DEFINER` SQL function returning `deleted`, `missing`, `orphan`, `owned`, or `foreign`. `apps/web/src/lib/db/session-ownership.ts` maps those to allow or deny: `missing` is allowed unless `denyMissing` is set; `foreign`, `orphan`, and `deleted` always deny.

`verifySessionOwnership` retries three times with 100/200/400 ms backoff. Under fail-closed it allows one special case: `missing` status plus a request session file that `isUserScopedEphemeralSessionFile` recognizes as an existing `.jsonl` under the caller's `/tmp/.fleet/sessions/<userId>/`, the path for a transcript the mirror has not recorded yet.

### Recovery after isolate restart

`recoverOwnedSessionFile` checks `isPiSessionMirrorEnabled()` and the pool, resolves the owned session row, then calls `resolveRecoveredSessionPath`. If the mirrored `session_file_path` resolves inside the current session directory and exists on disk, the result is `{ recovered: true, reason: "existing-jsonl" }`. Otherwise the target is `<sessionDir>/<sessionId>.jsonl`, rebuilt from entries in `(entry_timestamp ASC, entry_id ASC)` order as a `SessionHeader` carrying the stored `version`, `id`, `cwd`, and `parent_session_file_path`.

The write uses `openSync(file, "wx", 0o600)` after `mkdirSync(dir, { recursive: true, mode: 0o700 })`, so an existing file is never clobbered and the file is owner-only. Failures return `reason: "recovery-failed"` under fail-closed or `"recovery-skipped"` otherwise, and the caller creates a fresh session. Because `/tmp` is per-isolate, this is the only mechanism that lets a hosted user reopen a local-style session after the isolate is recycled.

### Deletion

`deleteOwnedPiSession` resolves the owned row, marks the id in the in-process set from `apps/web/src/lib/db/pi-session-tombstones.ts`, then inserts `pi_session_tombstones` and deletes `pi_sessions` in one transaction. Foreign-key cascades remove entries, runs, events, tool executions, and mutations. `finalizeLocalSessionCleanup` unlinks the JSONL, re-marks the id, and evicts the runtime.

`eraseUserPiData` does the same for every session of a user, plus `pi_user_providers` and `pi_user_settings`, then evicts all runtimes, clears the sandbox cache, and clears the sandbox auth fingerprint. Hosted transcripts need the separate Durable Object erase described in [Durable agent runtime](systems--durable-agent-runtime). The in-process tombstone set exists because mirror sync and ownership checks run during the window before the transaction commits.

### Schema, RLS, and roles

`runChatMigrations` applies the base schema, records it, applies seventeen ledger-gated migrations in order, then runs five un-gated reconciliation statements: the `pi_*` user-id UUID conversion (quarantining orphans into `pi_orphan_quarantine`), the tombstone-aware ownership function, `FORCE ROW LEVEL SECURITY` on all nine `pi_*` tables, the `fleet_pi_app` grant set, and the Neon Data API revoke.

Reconciliation exists because a ledger-gated migration is skipped after its first apply. If the `fleet_pi_app` role was created later its grants would never land, and Neon's Data API re-grants `authenticated` on every new table.

Every statement passes through `withAppRole`, which rewrites the literal `fleet_pi_app` when `FLEET_PI_APP_ROLE` is set. `assertSafeAppRole` enforces `^[a-z_][a-z0-9_]{0,62}$` and rejects `pg_` prefixes.

Policies key on `fleet_pi_current_user_id()`, which prefers the Neon Auth JWT subject and falls back to `current_setting('app.current_user_id', true)`. `pi_session_entries`, `pi_runs`, `pi_run_events`, `pi_tool_executions`, and `pi_file_mutations` have no `user_id` column and use `EXISTS` subqueries against `pi_sessions`.

At runtime `assertChatRuntimeRole` throws when the connected role has `rolbypassrls` or `rolsuper`, but only when `shouldFailClosedOnMirrorError()` agrees. The pool is module-scoped on Node and per-request on Workers through `requestScoped(REQUEST_POOL_KEY, …)`, because Workers cannot share I/O objects across requests.

## Integration points

| Direction | Interface |
| --- | --- |
| Chat runtime | `syncPiSessionMirrorSafely` after `waitForIdle`; `createSessionManager` before runtime creation |
| Session routes | `GET/POST /api/chat/session`, `/resume`, `/sessions`, `DELETE /api/chat/session` via `apps/web/src/lib/pi/chat-runtime/handlers/session.ts` |
| Auth | `enforceChatSessionOwnership` and `enforceRunOwnership` in `apps/web/src/lib/auth/chat-api-auth.ts` |
| Provenance | Shares the queue and pool; see [Provenance](systems--provenance) |
| Migration command | `pnpm chat:migrate` needs `FLEET_PI_CHAT_MIGRATION_DATABASE_URL` |
| Runtime URL | `FLEET_PI_CHAT_DATABASE_URL`, which must be the non-owner role |

## Entry points for modification

| Change | File |
| --- | --- |
| Add a mirrored column | `apps/web/src/lib/db/chat-postgres-schema.ts` plus a new migration registered in `chat-migrations.ts` |
| Change incremental sync rules | `apps/web/src/lib/db/pi-session-mirror-entries.ts` |
| Change ownership decisions | `apps/web/src/lib/db/session-ownership.ts`, `apps/web/src/lib/db/chat-postgres-session-owner-fn.ts` |
| Change recovery ordering or file mode | `apps/web/src/lib/db/pi-session-recovery.ts` |
| Change session directory rules | `getSessionDir` in `apps/web/src/lib/pi/server-shared.ts` |
| Change fail-open versus fail-closed | `apps/web/src/lib/deployment/trust-zone.ts` |

## Key source files

| File | Role |
| --- | --- |
| `apps/web/src/lib/pi/server-sessions.ts` | Session manager creation, hydration, recovery handoff, list merge |
| `apps/web/src/lib/pi/session-paths.ts` | Hosted ephemeral session directory |
| `apps/web/src/lib/db/pi-session-mirror.ts` | Sync entry point and safe wrapper |
| `apps/web/src/lib/db/pi-session-mirror-writes.ts` | Session, run, event, tool, and mutation writes |
| `apps/web/src/lib/db/pi-session-mirror-entries.ts` | Watermark-driven incremental entry sync |
| `apps/web/src/lib/db/pi-session-ownership-db.ts` | Pool, role check, ownership probes |
| `apps/web/src/lib/db/pi-session-recovery.ts` | JSONL reconstruction |
| `apps/web/src/lib/db/pi-session-deletion.ts` | Tombstone, delete, user erase |
| `apps/web/src/lib/db/chat-postgres-schema.ts` | Base schema and policies |
| `apps/web/src/lib/db/chat-migrations.ts` | Migration runner |

Related pages: [Systems](systems) · [Chat runtime](systems--chat-runtime) · [Durable agent runtime](systems--durable-agent-runtime) · [Provenance](systems--provenance) · [Auth and tenancy](systems--auth-and-tenancy) · [Data models](reference--data-models) · [Session and run](primitives--session-and-run)
