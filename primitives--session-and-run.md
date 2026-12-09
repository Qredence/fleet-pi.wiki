# Session and run

Active contributors: Zachary Bensalem

A session is the durable identity of a conversation. A run is one streamed turn inside it. A live runtime is the in-memory `AgentSessionRuntime` that a session borrows while a turn or a queued follow-up is in flight. Confusing the three causes most of the bugs in this area, so this page keeps them separate.

## Purpose

- Name identifiers precisely: `sessionId`, `sessionFile`, and `durable:<conversationId>`.
- Explain when a runtime is reused, disposed, or evicted.
- Show where session files live locally, in a hosted isolate, and on a Durable Object.
- Describe how a stale pointer becomes a fresh session without surfacing an error.

## Identifier table

| Identifier | Shape | Produced by | Means |
| --- | --- | --- | --- |
| `sessionId` | Pi session UUID | `toSessionMetadata` in `apps/web/src/lib/pi/server-sessions.ts` | The key into the runtime registry and Pi's own storage |
| `sessionFile` | Absolute path to a `.jsonl` file | Session manager | Where the local transcript lives; never set for `durable:` sessions |
| `durable:` id | `durable:<conversationId>` | `durableSessionId` in `apps/web/src/lib/pi/durable/durable-session.ts` | A hosted transcript owned by a `UserPiDurable` instance |
| `runId` | Per-turn id | `createTurnStartContext` in `apps/web/src/lib/pi/server-chat-stream.ts` | Groups every frame of one run; the local path sets it to the assistant message id |
| `assistantId` | Message id | `beginAssistantTurn` | The assistant message a stream is building |

`isDurableSessionId` requires the prefix and at least one character after it, so the bare string `durable:` is not an id. `conversationIdFromDurableSession` strips the prefix. `isLegacyChatSession` returns true when a `sessionFile` is present, or when a `sessionId` exists and is not durable; that predicate decides whether `/api/chat` takes the hosted path.

## Key abstractions

| Name | Defined in | Meaning |
| --- | --- | --- |
| `ActiveSessionRecord` | `apps/web/src/lib/pi/runtime/active-sessions.ts` | `{ runtime, sessionFile?, sessionId, userId?, lastUsedAt, disposeTimer? }` |
| `getActiveSessionRecords()` | same file | The module-scope `Map<string, ActiveSessionRecord>` |
| `hasOtherActiveSessionForUser(userId, exclude?)` | same file | Guards sandbox release so one user's dispose does not kill another session's sandbox |
| `RUNTIME_TTL_MS` | `apps/web/src/lib/pi/server-runtime.ts` | 600,000 ms, overridable with `FLEET_PI_RUNTIME_TTL_MS` |
| `MAX_CONCURRENT_RUNTIMES` | same file | 50 live runtimes per isolate |
| `retainPiRuntime(runtime, userId)` | same file | Clears the disposal timer and returns a release function |
| `scheduleRuntimeDisposal(record)` | same file | Arms the TTL timer with reassignment checks |
| `hydrateChatSession(context, metadata, options)` | `apps/web/src/lib/pi/server-sessions.ts` | Loads messages from JSONL; rejects durable ids |
| `readOrHydrateSession` | `apps/web/src/lib/pi/chat-runtime/session-read.ts` | Durable-or-JSONL switch for read routes |
| `HOSTED_EPHEMERAL_SESSION_BASE` | `apps/web/src/lib/pi/session-paths.ts` | `/tmp/.fleet/sessions` |

## How it works

### Session location

`getSessionDir` in `apps/web/src/lib/pi/server-shared.ts` picks the directory in this order:

1. On a deployed chat runtime surface, `resolveHostedUserSessionDir(userId)` gives `/tmp/.fleet/sessions/<userId>`, or the bare base when no user is known. This is ephemeral Worker storage, created with `mkdirSync({ recursive: true })`.
2. Locally, the Pi settings session directory resolved against the repo root.
3. Otherwise `<repoRoot>/.fleet/sessions`.

Every branch creates the directory before returning. `safeRealpath` returns `undefined` instead of throwing when the path does not exist, which lets the runtime create a new session instead of failing a request.

### Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Absent
    Absent --> Creating: first turn
    Creating --> Live: createAgentSessionRuntime
    Live --> Retained: retainPiRuntime
    Retained --> Live: next turn reuse
    Retained --> Disposing: TTL elapsed
    Disposing --> Absent: disposeRuntimeRecord
    Live --> Evicted: cap exceeded or delete
    Evicted --> Absent
    Live --> Aborted: abortActiveSession
    Aborted --> Live: same runtime, next turn
```

A new session goes through `createPiRuntime`, which resolves the Daytona workspace, builds services, and creates the runtime through `createAgentSessionRuntime` with `tools: CHAT_TOOL_ALLOWLIST`. `trackRuntime` stores the record and enforces the 50-runtime cap by disposing the oldest idle record.

`retainPiRuntime` clears the pending disposal timer and returns a release function that the turn's `finally` block calls, which leads to `scheduleRuntimeDisposal`. That refuses to dispose when the record was reassigned, a newer runtime is in place, the session is streaming, or less than `RUNTIME_TTL_MS` has elapsed; the last case reschedules. Disposal clears plan mode, removes the registry entry, untracks the Daytona tool session, releases the user sandbox only when `hasOtherActiveSessionForUser` is false, and disposes the runtime. `disposeReplacedRuntime` skips the sandbox release because the replacement needs it.

### Reuse rules

`createPiRuntime` can reuse a record in two situations:

- `metadata.sessionFile` is absent and a record matches the `sessionId`. A session id alone is enough, because the registry is keyed on it.
- A record exists and `isUsableSessionFile` accepts the requested file.

If neither holds, a fresh runtime is created. This is also the recovery path: an invalid, outside, or missing session file starts a new project-scoped session and sets `sessionReset: true` on the next `start` frame. The client shows "Started a fresh Pi session" for that flag. No error is surfaced, by design.

### Local versus hosted

| Dimension | Local or legacy | Hosted |
| --- | --- | --- |
| Transcript | Pi JSONL on disk | `UserPiDurable` Durable Object |
| `sessionId` | Pi UUID | `durable:<conversationId>` |
| `sessionFile` | Set | Unset |
| Hydration | `hydrateChatSession` | `apps/web/src/lib/pi/durable/durable-events.ts` |
| Abort | `abortActiveSession` | `abortHostedAgentTurn` |
| Fork | Not supported, returns 400 | `forkHostedConversation` |

`hydrateChatSession` rejects a `durable:` id without a `sessionFile` with "Durable sessions are not JSONL transcripts", so a caller cannot accidentally read a Durable conversation through the filesystem path. `readOrHydrateSession` picks the right branch for read routes.

### Registry and concurrency

The registry is a module-scope `Map`, not a `globalThis` global. On Cloudflare Workers that makes it per isolate, so a request landing on another isolate finds no runtime. `hasLiveSessionRuntime` and `notLiveSessionResponse` (409 `not-live`) exist for exactly that case. Turn entry is guarded by an opossum circuit breaker in `apps/web/src/lib/pi/circuit-breaker.ts`, created lazily because `opossum` starts a timer in its constructor and Workers forbid module-scope timers.

## Integration points

| Direction | Interface |
| --- | --- |
| Route in | `authorizeChatSessionRequest`, `withAuthorizedChatSessionRequest` in `apps/web/src/lib/pi/chat-runtime/session-request.ts` |
| Protocol | `ChatSessionMetadata`, `ChatSessionResponse`, `ChatSessionInfo` in `packages/pi-protocol/src/chat-protocol.ts` |
| Runtime out | `evictPiRuntimeForDeletedSession`, `evictAllPiRuntimesForUser` in `apps/web/src/lib/pi/server-runtime.ts` |
| Durable out | `deleteHostedDurableSession`, `forkHostedConversation` in `apps/web/src/lib/pi/durable/hosted-agent-turn.ts` |
| Client in | `apps/web/src/lib/pi/use-chat-storage.ts` keys `fleet-pi-chat-session`, `fleet-pi-chat-sessions` |

## Entry points for modification

| Change | File |
| --- | --- |
| TTL or concurrency cap | `RUNTIME_TTL_MS`, `MAX_CONCURRENT_RUNTIMES` in `apps/web/src/lib/pi/server-runtime.ts` |
| Session directory policy | `getSessionDir` in `apps/web/src/lib/pi/server-shared.ts` |
| Reuse conditions | `createPiRuntime` in `apps/web/src/lib/pi/server-runtime.ts` |
| Durable id format | `apps/web/src/lib/pi/durable/durable-session.ts` |
| Hydration and reset behavior | `hydrateChatSession` in `apps/web/src/lib/pi/server-sessions.ts` |
| Registry record shape | `apps/web/src/lib/pi/runtime/active-sessions.ts` |

## Key source files

| File | Role |
| --- | --- |
| `apps/web/src/lib/pi/server-runtime.ts` | Registry, TTL, reuse, eviction |
| `apps/web/src/lib/pi/runtime/active-sessions.ts` | Record map |
| `apps/web/src/lib/pi/server-sessions.ts` | Create and hydrate JSONL sessions |
| `apps/web/src/lib/pi/session-paths.ts` | Hosted ephemeral paths |
| `apps/web/src/lib/pi/server-shared.ts` | `getSessionDir`, `safeRealpath` |
| `apps/web/src/lib/pi/durable/durable-session.ts` | `durable:` helpers |
| `apps/web/src/lib/pi/durable/user-pi-durable.ts` | Durable Object class |

Related: [Primitives](primitives) · [Transcript and events](primitives--transcript-and-events) · [Chat](features--chat) · [Session persistence](systems--session-persistence) · [Durable agent runtime](systems--durable-agent-runtime) · [Chat runtime](systems--chat-runtime)
