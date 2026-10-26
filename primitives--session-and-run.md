# Session and run

Active contributors: Zachary Bensalem

A **session** is a persisted conversation. A **run** is one streamed execution of a user turn inside that session. Fleet Pi keeps the two separate because a session can contain many runs, and a run can fail, abort, or be retried without replacing the conversation.

## Session identity

A session has two identifiers:

- **Session file:** an absolute path to a Pi JSONL file. Locally this is under `.fleet/sessions`; hosted legacy sessions may live under `/tmp/.fleet/sessions/<userId>/`.
- **Session id:** the id stored in the JSONL header and used by the mirror and API.

`ChatSessionMetadata` in `packages/pi-protocol/src/chat-protocol.ts` allows either field. At least one is normally supplied to continue a session; omitting both starts a new one.

Hosted sessions add a third form:

```ts
export const DURABLE_SESSION_PREFIX = "durable:"

export function durableSessionId(conversationId: string): string {
  return `${DURABLE_SESSION_PREFIX}${conversationId}`
}
```

`isDurableSessionId` and `conversationIdFromDurableSession` live in `apps/web/src/lib/pi/durable/durable-session.ts`. `isLegacyChatSession` returns true when a session file is present or when the id is not durable. The chat handler uses that distinction to choose the Durable Object runtime.

## Session lifecycle

```mermaid
stateDiagram-v2
    [*] --> New: no session or invalid file
    [*] --> Hydrated: valid sessionFile or durable id
    New --> Streaming: first prompt
    Hydrated --> Streaming: next prompt
    Streaming --> Idle: done or aborted
    Idle --> Streaming: follow-up
    Idle --> Hydrated: page refresh
    Idle --> Tombstoned: delete hosted session
    Tombstoned --> [*]
    Idle --> Erased: account deletion
    Erased --> [*]
```

Local sessions are created by `createSessionManager` in `apps/web/src/lib/pi/server-sessions.ts`. Before opening a file, `isUsableSessionFile` checks that the realpath is inside the configured session directory. An invalid, outside, or missing file is not an error: the server creates a fresh project-scoped session and sets `sessionReset: true`.

Hosted sessions are created by `POST /api/chat/new` or the first agent turn with `create: true`. The Durable Object returns a `durable:<conversationId>` id. Reads, forks, and deletes go through the object.

## Runtime records

A live Pi runtime is an in-memory `AgentSessionRuntime` attached to a user and session. `apps/web/src/lib/pi/server-runtime.ts` keeps runtime records and applies:

- `MAX_CONCURRENT_RUNTIMES = 50`.
- A default TTL of 600,000 ms, configurable with `FLEET_PI_RUNTIME_TTL_MS`.
- `retainPiRuntime` to cancel a pending disposal while a request is active.
- `scheduleRuntimeDisposal` to release the runtime after the TTL.

A live runtime is an optimization, not state. If the isolate restarts or the TTL expires, the next request recreates it from the canonical transcript. On Cloudflare, legacy JSONL requests that need a live runtime in the same isolate can return `409` with `error: "not-live"`; hosted requests avoid this because the Durable Object owns its runtime.

## Run identity

A run is identified by a `runId`. The server creates it at the start of an assistant turn and includes it on `start`, `tool`, `done`, and error frames. The recorder in `apps/web/src/lib/pi/run-provenance.ts` maps the run to:

- A `pi_runs` row with session id, assistant message id, turn index, mode, plan action, status, counts, and timestamps.
- `pi_run_events` rows with a monotonically increasing sequence.
- Tool executions and file mutations tied to the run.

Run status is one of `in_progress`, `completed`, `errored`, or `aborted`. `ChatRunStopReason` distinguishes a normal `done` (no reason) from `aborted` or `error`. The browser reducer uses it to keep the partial message on abort and to mark failures.

## Ownership and deletion

Session-scoped requests enforce ownership before reading or writing:

- `enforceChatSessionOwnership` checks the mirror by session id or file. A durable id bypasses the file lookup but still requires a signed-in user on hosted deployments.
- `enforceRunOwnership` checks `pi_runs` for run-scoped reads.
- Mirror writes on Workers require an authenticated owner through `assertMirrorOwnerForPersistence`.

Deletion has three scopes:

| Action | Effect |
| --- | --- |
| Delete one local/mirrored session | Removes the mirror row and best-effort ephemeral JSONL |
| Delete one hosted session | Writes a tombstone; reads and listings hide it, but Pi Durable 1.2 has no per-conversation delete |
| Delete the account | Removes mirror rows and BYOK providers, and calls `DELETE /data` on the Durable Object |

Tombstones live under the Durable Object KV key `fleet-pi:deleted-conversations`. The rules are recorded in `docs/adr/0004-user-controlled-transcript-deletion.md`.

## Where sessions are stored

| Path or store | Use |
| --- | --- |
| `.fleet/sessions/*.jsonl` | Local Pi sessions |
| `/tmp/.fleet/sessions/<userId>/` | Hosted legacy JSONL recovery |
| `pi_sessions` and related tables | Neon mirror and query projection |
| `UserPiDurable` SQLite | Canonical hosted transcript |
| Browser `localStorage` | Session pointer (`sessionFile`, `sessionId`) and mode |

The browser never stores the transcript. `apps/web/src/lib/pi/use-chat-storage.ts` stores only the pointer, scoped separately for normal chat and harness runs.

## Entry points for modification

To change session resolution, start in `apps/web/src/lib/pi/server-sessions.ts` and `apps/web/src/lib/pi/chat-runtime/session-request.ts`. To change hosted identity, start in `apps/web/src/lib/pi/durable/durable-session.ts`. To change run records, start in `apps/web/src/lib/pi/run-provenance.ts` and `apps/web/src/lib/db/provenance-sink.ts`.

## Key source files

| File | Purpose |
| --- | --- |
| `packages/pi-protocol/src/chat-protocol.ts` | `ChatSessionMetadata`, `ChatRunStopReason` |
| `apps/web/src/lib/pi/durable/durable-session.ts` | `durable:` id helpers and legacy detection |
| `apps/web/src/lib/pi/server-sessions.ts` | JSONL create/open/list, path containment, hydration |
| `apps/web/src/lib/pi/server-runtime.ts` | Runtime records, TTL, capacity |
| `apps/web/src/lib/pi/run-provenance.ts` | Run recorder |
| `apps/web/src/lib/db/pi-session-ownership-db.ts` | Ownership probes |
| `apps/web/src/lib/db/pi-session-tombstones.ts` | Hosted tombstones |

## Related pages

- [Transcript and events](primitives--transcript-and-events)
- [Session persistence](systems--session-persistence)
- [Durable agent runtime](systems--durable-agent-runtime)
- [Chat API](apps--web--chat-api)
