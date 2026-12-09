# Chat API

Active contributors: Zachary Bensalem

`POST /api/chat` is the single streaming endpoint for every conversation. It authenticates, validates the body, enforces session ownership, chooses between the local Pi path and the hosted Durable Object path, then writes newline-delimited `ChatStreamEvent` frames into a `ReadableStream`.

## Purpose

The route exists to keep HTTP concerns out of turn logic. `apps/web/src/routes/api/chat.ts` declares the `POST` handler and forwards to `postChatHandler`:

```ts
export const Route = createFileRoute("/api/chat")({
  server: {
    handlers: {
      POST: async ({ request }) => postChatHandler(request),
    },
  },
})
```

Everything else lives in `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts`. The agent loop is `apps/web/src/lib/pi/handle-chat-turn.ts` locally, or `apps/web/src/lib/pi/durable/hosted-agent-turn.ts` on hosted.

## Key abstractions

| Abstraction | File | Responsibility |
| --- | --- | --- |
| `postChatHandler` | `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts` | Auth, parse, ownership, branch, NDJSON response, error mapping |
| `withAuthenticatedChatRequest` | `apps/web/src/lib/auth/chat-api-auth.ts` | Resolves the auth session and rejects when auth is required but missing |
| `enforceChatSessionOwnership` | `apps/web/src/lib/auth/chat-api-auth.ts` | Verifies the caller owns the session; fail-closed |
| `ChatRequestSchema` | `packages/pi-protocol/src/chat-protocol.zod.ts` | Runtime validation of the body |
| `handleChatTurn` | `apps/web/src/lib/pi/handle-chat-turn.ts` | Local turn generator |
| `streamHostedAgentTurn` | `apps/web/src/lib/pi/durable/hosted-agent-turn.ts` | Forwards the turn to the user's `UserPiDurable` |
| `queuePromptOnActiveSession` | `apps/web/src/lib/pi/server-runtime.ts` | Queues a steer or follow-up on a live runtime |
| `encodeEvent` | `apps/web/src/lib/pi/server-shared.ts` | `JSON.stringify(event) + "\n"` through a reused `TextEncoder` |
| `createRunProvenanceRecorder` | `apps/web/src/lib/pi/run-provenance.ts` | Records run, tool, and mutation provenance per stream |

## How it works

```mermaid
sequenceDiagram
    participant B as Browser
    participant R as postChatHandler
    participant A as chat-api-auth
    participant H as handleChatTurn
    participant DO as UserPiDurable
    B->>R: POST /api/chat (JSON)
    R->>A: withAuthenticatedChatRequest
    A-->>R: authSession or 401
    R->>R: ChatRequestSchema.parse, sanitizePii
    R->>A: enforceChatSessionOwnership
    A-->>R: ok or 403
    alt empty prompt
        R-->>B: 400 "Missing message"
    else hosted durable: session
        R->>DO: stub.fetch /agent
        DO-->>B: NDJSON ChatStreamEvent
    else local or legacy
        R->>H: handleChatTurn(...)
        H-->>R: yield ChatStreamEvent
        R-->>B: NDJSON ChatStreamEvent
    end
```

### Request validation

The body is parsed with `ChatRequestSchema` from `packages/pi-protocol/src/chat-protocol.zod.ts` (re-exported as `@workspace/pi-protocol/chat-protocol.zod`). The shape is `sessionFile?`, `sessionId?`, `message?`, `model?` (a key string or `{provider, id, thinkingLevel?}`), `mode?` (`agent` | `plan` | `harness`), `planAction?` (`execute` | `refine`), `streamingBehavior?` (`steer` | `followUp`).

Two fields are server-owned. The handler clears `body.userId` and `body.userEmail` first and repopulates them only from the resolved auth session, so a client cannot claim another user. The message is trimmed and passed through `sanitizePii` from `apps/web/src/lib/pii/sanitizer.ts`. An empty prompt after sanitization returns `400` with the plain-text body `Missing message`.

### Auth and ownership

`withAuthenticatedChatRequest` calls `requireHostedChatAuth`, which requires a session when `isChatAuthRequired()` is true: a Cloudflare deployment, a configured Neon Managed Auth URL, or `FLEET_PI_CHAT_RUNTIME_REQUIRE_AUTH=1`. A missing session returns `401 {"message":"Unauthorized"}`. Bearer tokens are verified through `apps/web/src/lib/auth/jwt-verify.ts`; otherwise the Better Auth API resolves the session.

`enforceChatSessionOwnership` then runs before any work:

- No `sessionId` and no `sessionFile` means a new session, so it passes.
- Auth required but no user id returns `401`.
- A `durable:` id with no session file passes; the DO already scopes by user id.
- `sessionFile` only, authenticated: the handler looks up the id, and on a miss accepts the path only when it is user-scoped and ephemeral (`isUserScopedEphemeralSessionFile`); otherwise `403 {"message":"Forbidden: Session belongs to another user"}`.
- Otherwise `verifySessionOwnership` decides, and a false result is `403`.

### Hosted versus local

The branch is `isCloudflareDeployment() && !isLegacyChatSession(body)`. `isLegacyChatSession` in `apps/web/src/lib/pi/durable/durable-session.ts` treats a request as legacy when it carries a `sessionFile`, or a `sessionId` that is not prefixed `durable:`.

- **Hosted:** `streamHostedAgentTurn` requires `body.userId` (else `401`) and forwards prompt, session id, model, mode, busy behavior, and abort signal. It also resolves the BYOK model config and sandbox credentials. A missing binding returns `503 {"message":"Hosted agent runtime is unavailable."}`; no usable model returns `400 {"message":"Choose a model in Settings."}`. See [Durable hosting](apps--web--durable-hosting).
- **Local:** `handleChatTurn` is driven inside `new ReadableStream({ async start(controller) { ... } })`, and each yielded event goes to `controller.enqueue(encodeEvent(event))`. Errors inside the loop are logged, converted to one `{type:"error"}` frame, and the stream still closes in `finally`.

### Queue and steer

`streamingBehavior` short-circuits the normal path. On Cloudflare, a request whose session has no live runtime in this isolate gets `409` from `notLiveSessionResponse()` (`{"error":"not-live","aborted":false,...}`) rather than silently starting a second stream. Otherwise `queuePromptOnActiveSession` calls `session.prompt(prompt, { expandPromptTemplates: true, streamingBehavior })` and returns the current lists. When a prompt was queued, the handler returns a one-frame NDJSON body:

```json
{"type":"queue","steering":["..."],"followUp":[]}
```

If nothing was queued (no live runtime, or the session is idle), the request falls through to the normal turn.

### Streaming and provenance

`createNdjsonResponse` sets `Content-Type: application/x-ndjson; charset=utf-8`, `Cache-Control: no-cache`, and `X-Content-Type-Options: nosniff`. Each frame is one `ChatStreamEvent`: `start`, `delta`, `tool`, `plan`, `state`, `queue`, `thinking`, `compaction`, `retry`, `done`, `error`. The union lives in `packages/pi-protocol/src/chat-protocol.ts`; the browser reducer is `apps/web/src/lib/pi/chat-stream-state.ts`.

`createRunProvenanceRecorder(runtimeContext, { mode, planAction, userId })` is created before the stream and passed into `handleChatTurn`, which calls `recorder.record(event)` for every frame. The recorder opens a SQLite provenance sink under the workspace plus a Postgres mirror sink, tracks tool calls, and diffs project snapshots around mutating tools (`bash`, `edit`, `write`, `workspace_write`, `workspace_edit`, `resource_install`). It closes in the stream's `finally`. See [Provenance](systems--provenance).

### Error statuses

| Status | Cause |
| --- | --- |
| 400 | Empty prompt after sanitize; hosted turn with no resolvable model |
| 401 | Auth required and no session; hosted turn without a user id |
| 403 | Session or file owned by another user; `DaytonaCredentialRequiredError` (status 403, `daytona_credential_required`) |
| 409 | `streamingBehavior` on Cloudflare with no live runtime in this isolate |
| 500 | Unhandled error, including a Zod failure because `getResponseStatus` only maps `RequestContextError` |
| 503 | `USER_PI_DURABLE` binding absent on a hosted turn |

Non-streaming failures return `Response.json({ message }, { status })`. Failures after the stream starts arrive as a terminal `{type:"error"}` frame instead.

## Sibling routes

All live under `apps/web/src/routes/api/chat/` and delegate into `apps/web/src/lib/pi/chat-runtime/handlers/`.

| Route file | Method | Purpose |
| --- | --- | --- |
| `abort.ts` | POST | Hosted goes to the DO `/agent/abort`; local calls `abortActiveSession` (`abortBash`, `abortRetry`, `abortCompaction`, then `abort`) |
| `account.ts` | DELETE | `eraseUserPiData`, then `eraseHostedDurableData` |
| `commands.ts` | GET | Slash command catalog from `runtime/command-catalog.ts` |
| `fork.ts` | POST | Fork a hosted conversation; non-durable sessions get 400 |
| `models.ts` | GET | Model list and selected key; `?scope=all` returns the Settings catalog |
| `models.discover.ts` | POST | Remote `GET /models` for custom providers, registry entries otherwise |
| `new.ts` | POST | Empty shell on Cloudflare, real Pi session locally |
| `provenance.ts` | GET | Path provenance, restricted to the caller's sessions on hosted |
| `providers.ts` | GET, POST, DELETE | BYOK provider rows and custom provider instances |
| `question.ts` | POST | Answer a pending questionnaire or plan decision; 200 resolved, 404 stale |
| `resources.ts` | GET | Skills, prompts, extensions, themes, AGENTS files, diagnostics |
| `resume.ts` | POST | Hydrate a session from body metadata |
| `run.ts` | GET | One run's detail, events, tool calls, mutations |
| `runs.ts` | GET | Runs for a session |
| `session.ts` | GET, DELETE | Read or delete one session; hosted deletes tombstone |
| `sessions.ts` | GET | List sessions, merging JSONL with hosted DO conversations |
| `settings.ts` | GET, PATCH | Read effective settings; patch overrides and hot-reload |

Abort and fork go through `withAuthorizedChatSessionRequest` (`apps/web/src/lib/pi/chat-runtime/session-request.ts`), which wraps `withAuthenticatedChatRequest`, parses `ChatSessionMetadata`, enforces ownership, attaches a request logger, and maps errors. Question, resume, and the two session routes call `withAuthenticatedChatRequest` and `enforceChatSessionOwnership` themselves.

## Integration points

- **Pi runtime:** local turns go through `createPiRuntime` and `retainPiRuntime`. See [Pi integration](apps--web--pi-integration).
- **Hosted runtime:** `durable:` sessions forward to `UserPiDurable`. See [Durable hosting](apps--web--durable-hosting).
- **Protocol package:** request and event types come from `@workspace/pi-protocol`; the Zod module is also the source for `apps/web/openapi.json`.
- **Client:** `apps/web/src/lib/pi/chat-client.ts` calls the endpoint and `apps/web/src/lib/pi/chat-fetch.ts` parses the stream. See [Frontend](apps--web--frontend).
- **Database:** the mirror (`apps/web/src/lib/db/pi-session-mirror.ts`) is fire-and-forget and never fails a turn.

## Entry points for modification

| Change | File |
| --- | --- |
| Add a request field | `packages/pi-protocol/src/schemas/chat.ts`, then `pnpm generate:openapi` |
| Change branch conditions | `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts` |
| Add a stream event | `packages/pi-protocol/src/chat-protocol.ts`, `packages/pi-protocol/src/schemas/chat.ts`, `apps/web/src/lib/pi/chat-stream-state.ts` |
| Change ownership rules | `apps/web/src/lib/auth/chat-api-auth.ts` |
| Change provenance capture | `apps/web/src/lib/pi/run-provenance.ts` |
| Add a sibling route | New file under `apps/web/src/routes/api/chat/` plus a handler |

## Key source files

| File | Role |
| --- | --- |
| `apps/web/src/routes/api/chat.ts` | Route wrapper for `POST /api/chat` |
| `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts` | Chat HTTP owner |
| `apps/web/src/lib/pi/chat-runtime/session-request.ts` | Shared authorization wrapper |
| `apps/web/src/lib/auth/chat-api-auth.ts` | Auth policy, session and run ownership |
| `apps/web/src/lib/pi/handle-chat-turn.ts` | Local turn generator |
| `apps/web/src/lib/pi/server-chat-stream.ts` | Event normalization and turn finalization |
| `apps/web/src/lib/pi/server-shared.ts` | `encodeEvent`, `getErrorMessage`, session dir resolution |
| `apps/web/src/lib/pi/run-provenance.ts` | Per-stream provenance recorder |
| `packages/pi-protocol/src/chat-protocol.zod.ts` | Schema re-exports used for validation |

Related: [Web app](apps--web) · [Pi integration](apps--web--pi-integration) · [Durable hosting](apps--web--durable-hosting) · [Frontend](apps--web--frontend) · [Chat runtime](systems--chat-runtime) · [Chat endpoints](api--chat-endpoints)
