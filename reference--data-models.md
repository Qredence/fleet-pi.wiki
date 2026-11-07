# Data models

Active contributors: Zachary Bensalem

Fleet Pi stores data in four places: Pi session JSONL files, hosted Durable Object SQLite, Neon Postgres, and the local workspace projection SQLite database. The workspace files themselves are canonical for agent content. This page describes the persisted shapes and their identities.

## Identity keys

| Entity | Key | Notes |
| --- | --- | --- |
| User | Auth subject id | Neon Managed Auth `sub` or local Better Auth user id |
| Session | `sessionId` | `durable:` prefix for hosted Durable Object sessions |
| Session file | Repository-relative path | Local JSONL under `.fleet/sessions/<userId>/` |
| Run | `runId` | One agent turn; also used as assistant message id |
| Tool call | `toolCallId` | Unique within a run |
| Conversation | Durable Object conversation id | Owned by the per-user object |
| Workspace item | Canonical repo-relative path | Normalized by `normalizeCanonicalPath` |
| Provider row | `(user_id, provider_id)` | Provider id includes custom slugs |

User ids are stored as `TEXT` in `pi_*` tables. The schema tests enforce that id columns remain text-compatible so legacy ids can be remapped without a type change.

## Pi session JSONL

Local sessions are Pi JSONL files. Each line is a session entry. Entries form a tree through parent ids, which is what allows branches and plan decisions without rewriting earlier history.

Session preview labels are normalized by `normalizeSessionLabel` in `packages/pi-protocol/src/session-label.ts` before display or persistence. It trims whitespace and collapses exact half-string duplication, so `"abcabc"` becomes `"abc"`. Callers are `apps/web/src/lib/pi/server-sessions.ts` (when building `firstMessage`) and `apps/web/src/lib/pi/use-chat-view.ts` (with an empty result falling back to `"Session"`). `packages/hax-design/src/lib/pi/chat-helpers.ts` re-exports it for UI code.

Fields observed in the mirror schema and session code:

| Field | Meaning |
| --- | --- |
| `id` | Entry id, unique within the session |
| `parentId` | Previous entry id; null for the root |
| `timestamp` | Entry time |
| `type` | Entry type such as message, custom, or compaction |
| `role` | `user` or `assistant` for message entries |
| `content` | Message content or tool payload |
| `customType` | Namespaced custom entry, for example `plan-mode` |
| `provider` / `modelId` | Model used for an assistant message |
| `thinkingLevel` | Thinking level for the turn |
| `usage` | Token and cost totals when present |
| `isError` | Error marker for failed tool results |

Plan state is a custom entry with `customType: "plan-mode"`. A plan decision uses the prefix `plan-mode-decision` on its id. The tree shape means a plan approval can branch without deleting earlier messages.

An invalid, outside, or missing session file starts a fresh project-scoped session rather than surfacing an error. That is a deliberate fail-open behavior for chat continuity.

## Hosted Durable Object

Hosted sessions use `UserPiDurable`, one SQLite-backed Durable Object addressed as `user:{userId}`. The object owns:

- Conversations and their transcript entries
- Turn gate state (active claim, queued follow-ups)
- Conversation metadata such as title and timestamps
- Tombstones for deleted conversations

The transcript is the source of truth for hosted chat. Neon receives a projection that must never fail a turn. Deleting one hosted conversation writes a tombstone in the KV key `fleet-pi:deleted-conversations`; Pi Durable has no per-conversation delete. Deleting the account calls `ctx.storage.deleteAll()`.

A turn claim is either `TurnClaim` or `{ kind: "fork" }`. A busy object returns 409 with a prompt to steer or follow up. `whenBusy` accepts `"steer"` or `"followUp"`.

## Postgres tables

The schema lives in `apps/web/src/lib/db/chat-postgres-schema.ts`. Every `pi_*` table uses `FORCE ROW LEVEL SECURITY` with an owner policy keyed on `app.current_user_id`.

### `pi_sessions`

One row per mirrored session.

| Column | Type | Notes |
| --- | --- | --- |
| `id` | text | Primary key |
| `user_id` | text, nullable | Owner; legacy rows can be null |
| `session_file_path` | text, unique | Repository-relative path |
| `cwd` | text | Project root used by the session |
| `version` | integer | Session format version, at least 3 |
| `parent_session_file_path` | text | Fork parent |
| `name` | text | Display name |
| `first_message_preview` | text | List-view excerpt |
| `leaf_entry_id` | text | Current leaf of the entry tree |
| `entry_count`, `message_count` | integer | Denormalized counts |
| `created_at`, `updated_at` | timestamptz | Session times |
| `last_synced_at`, `last_synced_entry_id`, `last_synced_entry_timestamp` | mixed | Incremental sync cursor |

### `pi_session_entries`

One row per JSONL entry, keyed by `(session_id, entry_id)`.

The table keeps the normalized fields needed for listing and search, plus the full `raw_entry` JSONB. Cascades from `pi_sessions`. This is the only table that stores raw transcript payloads in Postgres.

### `pi_runs`

One row per agent turn. Columns match the provenance summary: run id, assistant message id, session turn index, mode, plan action, status, preview, error, counts, start and completion times. Cascades from `pi_sessions`.

### `pi_run_events`

Ordered stream events keyed by `(run_id, sequence)`. Stores event type, summary, full payload JSONB, and time. Cascades from `pi_runs`.

### `pi_tool_executions`

Tool calls keyed by id, linked to both session and run. Stores tool name, state, error flag, input and output JSONB, claimed paths, and first/last sequence. Cascades from session and run.

### `pi_file_mutations`

Path-level audit rows linked to a run. Stores canonical path, kind (`created`, `updated`, `deleted`), optional tool call and event sequence, before/after digests and sizes, summary, and time. The table is documented as write-only: aggregate counts are read, detail is not.

### `pi_user_providers`

Per-user provider credentials keyed by `(user_id, provider_id)`.

| Column | Purpose |
| --- | --- |
| `encrypted_key` | AES-256-GCM ciphertext for the primary key |
| `auth_type` | `apiKey` by default; OAuth and other types use payload |
| `encrypted_payload` | Additional encrypted material such as OAuth tokens |
| `updated_at` | Last write |

Custom providers reuse this table. There is no separate custom-provider table.

### `pi_user_settings`

One row per user: `user_id`, `settings` JSONB, `updated_at`. Settings hold model selection, thinking level, enabled models, and other Pi preferences. They are not a copy of `.pi/settings.json`.

### Supporting tables

| Table | Purpose |
| --- | --- |
| `fleet_pi_chat_migrations` | Applied migration ids |
| `pi_session_tombstones` | Deleted hosted conversations |
| `pi_orphan_quarantine` | Ownerless legacy rows awaiting repair; owner-only access |

## Local projection database

`workspace-projection.sqlite` (opened by `openWorkspaceProjection`) holds two families:

### Workspace index

| Table | Purpose |
| --- | --- |
| `projects` | Workspace roots |
| `workspace_roots` | Root metadata |
| `workspace_items` | One row per file, with kind and digest |
| `workspace_item_versions` | Version history per item |
| `workspace_semantic_records` | Parsed headings, JSON keys, JSONL records |

### Provenance

| Table | Purpose |
| --- | --- |
| `provenance_sessions` | Session identity |
| `provenance_runs` | Turn summaries |
| `provenance_run_events` | Ordered stream events |
| `provenance_tool_calls` | Tool inputs, outputs, claimed paths |
| `provenance_mutations` | File mutation rows |

The projection is disposable. Deleting it loses search and local provenance, not workspace content. Reindexing rebuilds the workspace tables.

## Workspace manifest

`agent-workspace/manifest.json` is validated by `workspaceManifestSchema`. It is not a free-form file.

```json
{
  "version": 1,
  "generatedBy": "fleet-pi",
  "workspaceRoot": "agent-workspace",
  "sections": [{ "name": "memory", "kind": "canonical", "path": "memory" }],
  "policies": [{ "key": "AGENTS", "path": "AGENTS.md" }],
  "scratch": {
    "path": "scratch",
    "temporary": true,
    "ttlDays": 7,
    "protectionPaths": []
  },
  "projection": { "path": "indexes", "canonical": false }
}
```

The `sections` array is generated from `WORKSPACE_SECTION_DEFINITIONS`. Section kinds are `canonical`, `temporary`, and `projection`. The schema pins `version` to 1, `generatedBy` to `fleet-pi`, and `workspaceRoot` to `agent-workspace`. Bumping the contract requires a migration and a schema change, not an ad hoc manifest edit.

The root allowlist is `manifest.json`, `README.md`, `AGENTS.md`, `ARCHITECTURE.md`, and `index.md`. Any other root file is outside the contract.

## Chat protocol types

`packages/pi-protocol/src/chat-types.ts` defines the browser-facing shapes:

- `ChatStatus`: `ready`, `submitted`, `streaming`, `error`
- `ChatMessageRole`: `user`, `assistant`
- `ChatMessage`: id, role, parts, timestamp, metadata
- `ChatMessagePart`: text, error, or tool part
- `ChatToolPart`: tool call id, name, state, input, output, error text

`packages/pi-protocol/src/chat-protocol.ts` defines the request and stream event schemas. The stream event union is the contract the reducer consumes: `start`, `delta`, `thinking`, `tool`, `plan`, `state`, `queue`, `compaction`, `retry`, `done`, `error`.

Zod versions of the same shapes live in `packages/pi-protocol/src/chat-protocol.zod.ts` and `schemas/chat.ts`. The Zod schema is the boundary validator; the TypeScript types are the compile-time view.

## Retention

| Store | Retention |
| --- | --- |
| Local JSONL | Until the user or operator deletes the file |
| Local projection | Until the SQLite file is deleted |
| Durable Object transcript | Until conversation tombstone or account deletion |
| `pi_sessions` and children | Cascades from session deletion; `chat:purge` removes expired rows |
| `pi_user_providers` and settings | Until account erasure |
| Daytona volume | Until explicit volume deletion; not removed with the sandbox |

## Related pages

- [Reference index](reference)
- [Primitives: session and run](primitives--session-and-run)
- [Primitives: transcript and events](primitives--transcript-and-events)
- [Systems: session persistence](systems--session-persistence)
- [Systems: provenance](systems--provenance)
- [Systems: workspace system](systems--workspace-system)
