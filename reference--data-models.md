# Data models

Active contributors: Zachary Bensalem

Fleet Pi persists data in five stores with different guarantees. Only two are authoritative: Pi JSONL files (local and legacy transcripts) and the per-user Durable Object (hosted transcripts). The rest is configuration, a derived projection, or an audit trail.

## Store inventory

| Store | Medium | Authority | Activated when |
| --- | --- | --- | --- |
| `pi_*` Postgres tables | Neon Postgres | Derived projection plus the settings and provider store | `FLEET_PI_CHAT_DATABASE_URL` is set |
| `workspace-projection.sqlite` | SQLite file under `agent-workspace/indexes/` | Derived | Local or any host with a real filesystem |
| Durable Object SQLite (pi-durable) | Cloudflare DO SQLite | Canonical for `durable:` sessions | Hosted new conversations |
| Durable Object SQLite (workspace store) | Same object, `fleet_workspace_*` tables | Canonical until a Daytona volume takes over | Hosted user with no Daytona key |
| `.fleet/auth.sqlite` | Local SQLite | Canonical for local Better Auth | No Neon Auth and no Postgres |

## Postgres `pi_*` tables

Defined in `apps/web/src/lib/db/chat-postgres-schema.ts` (`CHAT_POSTGRES_SCHEMA_SQL`) and extended by 24 modules registered in `apps/web/src/lib/db/chat-migrations.ts`. Every table carries `FORCE ROW LEVEL SECURITY` and a policy keyed to the transaction setting `app.current_user_id`.

| Table | Key columns | Purpose |
| --- | --- | --- |
| `fleet_pi_chat_migrations` | `id`, `applied_at` | Ledger that makes numbered migrations idempotent |
| `pi_sessions` | `id`, `user_id`, `session_file_path` (unique), `cwd`, `version`, `leaf_entry_id`, counters, `last_synced_entry_*` | One row per mirrored Pi session plus the incremental-sync watermark |
| `pi_session_entries` | `(session_id, entry_id)`, `parent_entry_id`, `entry_type`, `role`, `raw_entry` (JSONB), `entry_timestamp` | Append-only transcript entries; the recovery source for a lost JSONL file |
| `pi_runs` | `id`, `session_id`, `session_turn_index`, `mode`, `plan_action`, `status` | One row per streamed user turn |
| `pi_run_events` | `(run_id, sequence)`, `event_type`, `payload` (JSONB) | Every `ChatStreamEvent` in order |
| `pi_tool_executions` | `id`, `(run_id, tool_call_id)`, `tool_name`, `state`, `input`/`output` (JSONB), `claimed_paths` | One row per tool call, with the paths it claimed |
| `pi_file_mutations` | `id`, `(run_id, canonical_path)`, `kind`, `before_digest`/`after_digest`, sizes | Write-only audit of workspace file changes |
| `pi_user_providers` | `(user_id, provider_id)`, `encrypted_key`, `auth_type`, `encrypted_payload` | BYOK credentials; `auth_type` is `apiKey` or `oauth` |
| `pi_user_settings` | `user_id`, `settings` (JSONB) | Per-user `ChatPiSettings` overlay |
| `pi_session_tombstones` | `session_id`, `user_id`, `deleted_at` | Hides a deleted hosted session without erasing entries |
| `pi_orphan_quarantine` | `id`, `source_table`, `source_column`, `reason`, `row_data` (JSONB) | Owner-only holding area for rows the UUID conversion could not keep |

`pi_runs.status` is constrained to `in_progress`, `completed`, `errored`, `aborted`; `pi_file_mutations.kind` to `created`, `updated`, `deleted`.

### Relationships

```mermaid
erDiagram
    pi_sessions ||--o{ pi_session_entries : "has entries"
    pi_sessions ||--o{ pi_runs : "has runs"
    pi_sessions ||--o{ pi_tool_executions : "has tool calls"
    pi_runs ||--o{ pi_run_events : "has events"
    pi_runs ||--o{ pi_tool_executions : "spawned"
    pi_runs ||--o{ pi_file_mutations : "mutated"
    pi_sessions ||--o| pi_session_tombstones : "hidden by"
    pi_user_providers }o--|| pi_sessions : "owner (user_id)"
    pi_user_settings }o--|| pi_sessions : "owner (user_id)"

    pi_sessions {
        text id PK
        text user_id FK
        text session_file_path UK
        text cwd
        text leaf_entry_id
        text last_synced_entry_id
    }
    pi_session_entries {
        text session_id PK
        text entry_id PK
        text parent_entry_id
        jsonb raw_entry
    }
    pi_runs {
        text id PK
        text session_id FK
        int session_turn_index
        text status
    }
    pi_run_events {
        text run_id PK
        int sequence PK
        text event_type
        jsonb payload
    }
    pi_tool_executions {
        text id PK
        text run_id FK
        text tool_call_id
        text_array claimed_paths
    }
    pi_file_mutations {
        text id PK
        text run_id FK
        text canonical_path
        text kind
    }
    pi_session_tombstones {
        text session_id PK
        text user_id
    }
    pi_user_providers {
        text user_id PK
        text provider_id PK
        text encrypted_key
    }
    pi_user_settings {
        text user_id PK
        jsonb settings
    }
```

The `user_id` foreign key is added by `apps/web/src/lib/db/chat-postgres-user-id-uuid.ts`, which converts every `pi_*` user column to `UUID` with an `ON DELETE CASCADE` reference to `neon_auth."user"(id)`. It runs on every `chat:migrate`, skips itself when nothing is pending, and quarantines rows it cannot convert.

### Access model

| Actor | Role | Reaches |
| --- | --- | --- |
| Runtime | `fleet_pi_app` (or `FLEET_PI_APP_ROLE`) | DML on every `pi_*` table except the migration ledger; `SELECT`/`INSERT` only on tombstones; `EXECUTE` on three helper functions |
| Migrations | Owner (`neondb_owner`) | DDL, grants, policies |
| Neon Data API | `authenticated`, `anonymous` | Nothing; grants are revoked on every migrate |
| Quarantine | Owner only | `pi_orphan_quarantine` has RLS on, no policies, and no grants |

Three helper functions carry the ownership checks: `fleet_pi_check_session_owner(session_id, user_id)` returns `deleted`, `missing`, `orphan`, `owned`, or `foreign`; `fleet_pi_lookup_session_id_by_file(path)`; and `fleet_pi_current_user_uuid()`, a UUID-typed wrapper that returns NULL for a non-UUID subject so policies fail closed rather than error.

```mermaid
graph LR
    App["fleet_pi_app"] -->|"BEGIN + set_config(app.current_user_id)"| SQL["withUserContext"]
    SQL --> S["pi_sessions"]
    SQL --> E["pi_session_entries"]
    SQL --> R["pi_runs"]
    Owner["Migration owner"] -->|DDL + GRANT| S
    Owner --> GRANTS["fleet_pi_app grants"]
    DataAPI["authenticated / anonymous"] -.->|revoked every migrate| S
    FN["fleet_pi_check_session_owner"] --> T["pi_session_tombstones"]
    FN --> S
```

## SQLite projection and provenance

Both live in one file: `openWorkspaceProvenance` calls `openWorkspaceProjection`, so provenance tables share `agent-workspace/indexes/workspace-projection.sqlite`. `WORKSPACE_PROJECTION_SCHEMA_VERSION` is `2`. `openWorkspaceProjection` throws `WorkspaceProjectionUnavailableError` on Cloudflare, where `better-sqlite3` cannot load.

### Projection tables

Defined by `WORKSPACE_PROJECTION_MIGRATIONS` in `apps/web/src/lib/db/workspace-projection.ts`. Every table declares `source_of_truth = 'canonical-files'`, which is the schema's way of stating ADR-0001.

| Table | Key columns | Purpose |
| --- | --- | --- |
| `projects` | `id`, `project_root` (unique), `workspace_root`, `display_name` | One row per project root seen |
| `workspace_roots` | `id`, `project_id`, `workspace_root` (unique) | One row per `agent-workspace/` directory |
| `workspace_items` | `(workspace_root_id, canonical_path)`, `category`, `parser_kind`, `current_content_hash`, `current_version_id`, `deleted_at` | Indexed file identity with soft delete |
| `workspace_item_versions` | `(item_id, version_number)`, `content_hash`, `parser_version`, `content_text`, `metadata_json` | Immutable content snapshots |
| `workspace_semantic_records` | `(item_version_id, stable_key)`, `record_type`, `search_text`, `sort_order` | Section- and entry-level records for search |
| `projection_migrations` | `version`, `name`, `applied_at` | Local ledger for the two projection migrations |

`category` is one of `manifest`, `memory`, `plan`, `skill`, `eval`, `artifact`, `policy`, `pi-resource`, `scratch`, `unknown`. `record_type` is one of `document`, `section`, `manifest-section`, `manifest-policy`, `json-entry`. Both are declared in `apps/web/src/lib/workspace/workspace-index-types.ts`.

### Provenance tables

Defined in `apps/web/src/lib/db/workspace-provenance.ts`, created lazily by `ensureWorkspaceProvenanceSchema`.

| Table | Key columns | Purpose |
| --- | --- | --- |
| `provenance_sessions` | `session_id`, `session_file_path` | Local session registry |
| `provenance_runs` | `id`, `(session_id, session_turn_index)`, `mode`, `plan_action`, `status`, counters | One row per turn |
| `provenance_run_events` | `(run_id, sequence)`, `event_type`, `payload_json` | Stream events |
| `provenance_tool_calls` | `(run_id, tool_call_id)`, `tool_name`, `is_error`, `input_json`, `output_json`, `claimed_paths_json` | Tool audit |
| `provenance_mutations` | `(run_id, canonical_path)`, `kind`, `before_digest`, `after_digest` | File changes with content digests |

`apps/web/src/lib/db/provenance-sink.ts` writes to both the SQLite store and the Postgres mirror from the same input shapes, so the schemas stay deliberately parallel even though column names differ (`payload_json` versus `payload`).

## Durable Object transcript storage

`apps/web/src/lib/pi/durable/user-pi-durable.ts` opens `@earendil-works/pi-durable` storage with `openDurableObjectSqliteStorage`. The schema belongs to the package, not to this repository; version 1.2.0 creates these tables.

| Table | Key columns | Purpose |
| --- | --- | --- |
| `durable_metadata` | `singleton`, `next_id`, `next_seq` | Id and sequence allocator |
| `record_ids` | `id`, `record_type` (`conversation`, `entry`, `task`, `submission`, `document`) | Shared id space |
| `conversations` | `id`, `owner_conversation_id`, `owner_task_id`, `record` (JSON) | Conversation headers |
| `entries` | `id`, `conversation_id`, `head`, `commit_seq`, `record` (JSON) | Transcript entries; `head` marks the branch tip |
| `tasks` | `id`, `conversation_id`, `kind`, `status`, `abort_requested`, `background` | In-flight and background tasks |
| `submissions` | `id`, `conversation_id`, `request_id`, `status` | Queued prompts |
| `documents` | `id`, `kind`, `family`, `key_value`, `scope_kind`, `owner_id`, `retired_at` | Conversation-scoped documents |
| `document_revisions` | `(document_id, seq)`, `kind` (`base`/`delta`), `content` | Document history |
| `durable_schema` | `singleton`, `version` | Package-local migration version |

Deletion is handled here, on top of the package. `DELETE /data` calls `ctx.storage.deleteAll()`. A single session delete writes the id into a KV entry under `fleet-pi:deleted-conversations`, which reads and listings consult; that key is the tombstone.

## DO workspace store

`apps/web/src/lib/pi/durable/do-workspace-store.ts` keeps a text-only workspace in the object's own SQLite for users without a Daytona key. Four tables, prefixed `fleet_workspace_`.

| Table | Key columns | Purpose |
| --- | --- | --- |
| `fleet_workspace_files` | `path`, `content`, `origin`, `synced`, `synced_content`, `updated_at` | The workspace files. `origin` is `template`, `user`, or `fleet`; `synced_content` records what was last copied to a volume |
| `fleet_workspace_dirs` | `path` | Explicit directories, since SQLite has no filesystem |
| `fleet_workspace_template` | `path`, `content` | Pristine copy of the applied seed template, the basis for 3-way update checks |
| `fleet_workspace_meta` | `key`, `value` | `template-version`, `volume-canonical`, and other state |

Limits are constants: 64 KiB per file, 2 MiB total, 500 files, 500 directories, 1024 bytes per path. `DO_WORKSPACE_WRITABLE_*` defines the agent's allowlist; `DO_WORKSPACE_INTERNAL_PREFIXES` (`.fleet/`, `indexes/`) is denied to the panel. Files are text only: `.md`, `.txt`, `.json`, `.yaml`, `.yml`.

```mermaid
stateDiagram-v2
    [*] --> StoreOnly: hosted user without Daytona key
    StoreOnly --> HandingOver: first sandbox turn
    HandingOver --> VolumeCanonical: files copied or conflicts moved to .fleet/do-import
    HandingOver --> StoreOnly: read unconfirmed, entry stays pending
    VolumeCanonical --> StoreReadOnly: sandbox unavailable
    VolumeCanonical --> [*]: account deletion erases the object
```

## Local auth database

`apps/web/src/lib/auth/legacy-better-auth-server.ts` creates `.fleet/auth.sqlite` when neither Neon Managed Auth nor Postgres auth is configured. Path override: `AUTH_DATABASE_PATH`; default is `<repo>/.fleet/auth.sqlite`. `.fleet/` is gitignored.

| Table | Key columns | Purpose |
| --- | --- | --- |
| `user` | `id`, `email` (unique), `emailVerified`, `name`, `image` | Local accounts |
| `session` | `id`, `token` (unique), `expiresAt`, `userId`, `ipAddress`, `userAgent` | Browser sessions |
| `account` | `id`, `accountId`, `providerId`, `userId`, `accessToken`, `refreshToken`, `password` | OAuth and password credentials |
| `verification` | `id`, `identifier`, `value`, `expiresAt` | Verification and reset tokens |

The four tables use camelCase column names quoted in SQL, which is Better Auth's convention. When `neon_auth."user"` exists, `AUTH_POSTGRES_POST_MIGRATE_SQL` drops the public `user`, `session`, `account`, and `verification` tables rather than leaving them beside the managed identity store.

## Pi JSONL sessions

Local and legacy sessions are Pi session files. Each line is one entry with a `timestamp`, an `id`, and a `raw_entry` payload. The mirror reads them through `extractPiSessionMirrorInput` and replays them through `recoverOwnedSessionFile`, which writes a user-scoped file under `/tmp/.fleet/sessions/<userId>/` on a hosted deploy. Pi owns the format; there is no schema of ours.

## Related pages

- [Configuration](reference--configuration) for the environment variables that select each store.
- [Session persistence](systems--session-persistence) and [Durable agent runtime](systems--durable-agent-runtime) for the runtime behavior around these tables.
- [Provenance](systems--provenance) for what the audit tables are for.
- [Workspace store and seeding](systems--workspace-store-and-seeding) for the handover in detail.
- [Security](security) for the RLS and grant model.
