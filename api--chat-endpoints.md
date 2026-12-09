# Chat endpoints

Active contributors: Zachary Bensalem

Everything under `/api/chat` belongs to one conversation surface: starting a turn, reading a transcript, listing sessions, writing provider credentials, and reading run provenance. Routes are thin wrappers; behavior lives in `apps/web/src/lib/pi/chat-runtime/handlers/` and `apps/web/src/lib/pi/runtime/`.

## Purpose

Document each chat route: method, auth, request and response shape, statuses, and behavior worth knowing before a change. Wire types come from `packages/pi-protocol/src/chat-protocol.ts` and are validated by the Zod mirrors in `packages/pi-protocol/src/schemas/`.

## Common mechanics

All handlers run behind `withAuthenticatedChatRequest()` in `apps/web/src/lib/auth/chat-api-auth.ts`, which returns 401 `{ "message": "Unauthorized" }` when `isChatAuthRequired()` is true and no user is present.

Session-scoped handlers add ownership. `enforceChatSessionOwnership()` returns 401 without a user and 403 `Forbidden: Session belongs to another user` when the row belongs to someone else; a `durable:` id with no `sessionFile` passes, because the Durable Object is addressed by the authenticated user id. `withAuthorizedChatSessionRequest()` in `apps/web/src/lib/pi/chat-runtime/session-request.ts` bundles the wrapper, `x-request-id` logging, `ChatSessionMetadataSchema.parse()`, and the ownership call.

`ChatRequestSchema` in `packages/pi-protocol/src/schemas/chat.ts` validates the streaming body:

| Field | Type | Notes |
| --- | --- | --- |
| `sessionFile` | `string?` | Pi JSONL path |
| `sessionId` | `string?` | Pi session id, or `durable:<conversationId>` |
| `message` | `string?` | 400 when empty after trim |
| `model` | `string \| { provider, id, thinkingLevel? }?` | Model key or explicit selection |
| `mode` | `"agent" \| "plan" \| "harness"?` | Chat mode |
| `planAction` | `"execute" \| "refine"?` | Execution choice after a plan |
| `streamingBehavior` | `"steer" \| "followUp"?` | Queue onto a running turn |
| `userId`, `userEmail` | `string?` | Server-injected; never trusted from the body |

`postChatHandler` clears both user fields after parsing, then re-populates them from `authSession.user`, so a client cannot choose an identity.

## POST /api/chat

| Aspect | Detail |
| --- | --- |
| Auth | `withAuthenticatedChatRequest`, then ownership |
| Body | `ChatRequest` |
| Success | 200 `application/x-ndjson`, one `ChatStreamEvent` per line |
| Statuses | 400 missing message, 401, 403 foreign session, 409 not-live, 500 |

Flow: read or generate `x-request-id`; authenticate; parse `ChatRequestSchema`; trim and `sanitizePii()` the prompt; enforce ownership; return 400 `Missing message` when empty; delegate. On Cloudflare with a non-legacy session it calls `streamHostedAgentTurn()`; otherwise `handleChatTurn()`. With `streamingBehavior`, it queues through `queuePromptOnActiveSession()` and returns one `queue` frame, or 409 `not-live` when this isolate holds no runtime. Otherwise it builds a `ReadableStream` that closes with `done` or `error`. `isLegacyChatSession()` in `apps/web/src/lib/pi/durable/durable-session.ts` picks the path: any `sessionFile`, or a `sessionId` that is not prefixed `durable:`.

```mermaid
sequenceDiagram
    participant Browser
    participant Route as "POST /api/chat"
    participant Auth as chat-api-auth
    participant Owner as ownership check
    participant Local as handleChatTurn
    participant DO as UserPiDurable
    Browser->>Route: ChatRequest
    Route->>Auth: withAuthenticatedChatRequest
    Auth-->>Route: userId or 401
    Route->>Route: ChatRequestSchema.parse, sanitizePii
    Route->>Owner: enforceChatSessionOwnership
    Owner-->>Route: ok, or 403
    alt hosted durable session
        Route->>DO: stub.fetch /agent
        DO-->>Browser: NDJSON frames
    else local or legacy
        Route->>Local: handleChatTurn
        Local-->>Route: ChatStreamEvent
        Route-->>Browser: NDJSON frames
    end
```

`streamHostedAgentTurn()` in `apps/web/src/lib/pi/durable/hosted-agent-turn.ts` returns 503 `Hosted agent runtime is unavailable.` without the `USER_PI_DURABLE` binding, and 400 `Choose a model in Settings.` when no model resolves.

## Session lifecycle

| Route | Body or query | Success | Notable statuses |
| --- | --- | --- | --- |
| `POST /api/chat/new` | ignored | `ChatSessionResponse` | 401 |
| `POST /api/chat/resume` | `ChatSessionMetadata` | `{ session, messages, sessionReset? }` | 404 hosted session missing, 401, 403 |
| `GET /api/chat/session` | `sessionFile`, `sessionId` | `ChatSessionResponse` | 404, 401, 403 |
| `GET /api/chat/sessions` | none | `{ sessions: ChatSessionInfo[] }` | 401 |
| `DELETE /api/chat/session` | `sessionId`, `sessionFile` | `{ ok, sessionId?, sessionFile? }` | 404, 501, 503, 401, 403 |
| `POST /api/chat/abort` | `ChatSessionMetadata` | `{ aborted: boolean }` | 409 not-live, 401 |
| `POST /api/chat/fork` | `ChatSessionMetadata` | `{ sessionId, conversationId }` | 400 not hosted, 401 |
| `POST /api/chat/question` | `ChatQuestionAnswerRequest` | `ChatQuestionAnswerResponse` | 404 unknown tool call, 401, 403 |
| `DELETE /api/chat/account` | none | `{ ok, scope, erasedSessions, erasedProviders, erasedHostedTranscripts }` | 401, 500 |

Behavior worth knowing:

- **new** returns an empty stub on Cloudflare (`path`, `id`, and `cwd` are empty strings), because the transcript lives in the Durable Object. Locally it calls `createNewChatSession()`.
- **sessions** merges local JSONL sessions with `listHostedDurableSessions()`; hosted rows carry `path: ""` and set `cwd` to the Daytona volume name, and a failed hosted read yields an empty list.
- **session delete** tombstones a `durable:` conversation on Cloudflare; Pi Durable has no per-conversation delete. A JSONL session goes through `deleteOwnedPiSession()` and needs the Neon mirror, which is why `mirror-disabled` answers 501 rather than claiming success.
- **abort** forwards to `abortHostedAgentTurn(userId)` for a hosted session, otherwise needs `hasLiveSessionRuntime()`; `notLiveSessionResponse()` returns `{ "error": "not-live", "aborted": false }` with 409, expected after an isolate restart.
- **fork** rejects anything that is not a non-legacy hosted session with 400 `Only a hosted conversation can be forked.`
- **question** takes `{ sessionFile?, sessionId?, toolCallId?, answer }` where `answer` is `{ kind: "single" | "multi" | "text" | "skip", questionId?, selectedIds?, text? }`. A stale `toolCallId` is 404, not an error state.
- **account** erases mirrored sessions, BYOK provider rows, and the user's Durable Object storage. `scope` reports whether the object was reachable; Better Auth identity rows are untouched, which the message states.

## Catalog and settings

| Route | Method | Request | Response |
| --- | --- | --- | --- |
| `/api/chat/models` | GET | `scope=enabled` (default) or `all` | `ChatModelsResponse` |
| `/api/chat/models/discover` | POST | `{ providerId }`, 1 to 128 chars | `{ providerId, models }` |
| `/api/chat/providers` | GET, POST, DELETE | `ChatProviderUpdateRequest` / `{ providerId }` | `{ providers }` or `ChatProviderUpdateResponse` |
| `/api/chat/settings` | GET, PATCH | `{ settings: ChatPiSettingsUpdate }` | `ChatSettingsResponse` |
| `/api/chat/commands` | GET | none | `{ commands, diagnostics }` |
| `/api/chat/resources` | GET | none | `{ packages, skills, prompts, extensions, themes, agentsFiles, diagnostics }` |

- **models** reads the Pi `ModelRegistry` through `loadChatModels()`. The composer uses `enabled`; Settings uses `all`. Never a hard-coded list.
- **models/discover** dispatches on provider kind: custom providers are asked for `GET {baseUrl}/models`, the reserved `openai-chat-completions` slot stays on its configured ids, and other providers are answered from the catalog. Unknown provider is 400.
- **providers** validates with `ChatProviderUpdateRequestSchema`, which caps `apiKey` and `baseUrl` at 4096 characters, `displayName` at 256, `models` at 64, and restricts `api` to `openai-completions`, `openai-responses`, `anthropic-messages`, or `google-genai`. A catalog id goes to `handleDefaultProviderUpsert()`: OAuth providers are rejected, and `openai-chat-completions` also needs `baseUrl` and `modelId`. An instance id (`custom+<slug>`, `openai-chat-completions+<slug>`) or `createOccInstance: true` goes to `handleCustomProviderUpsert()`, which requires a display name, a URL validated by `assertCustomProviderBaseUrl()`, and at least one model id for named OCC instances. A `displayName` on the reserved OCC id without the create flag is 400 rather than a silent fork. Every write hot-reloads that user's runtimes.
- **settings** PATCH parses strictly, patches overrides, sanitizes resource paths to portable form, persists, then hot-reloads. `updateImpact` reports `newSessionRecommended` and `resourceReloadRequired`.
- **commands** calls `resolveWorkspaceContext(request, undefined, { requireDaytona: false })`, so a user without a Daytona key still gets a list. `source` is `builtin`, `extension`, `prompt`, or `skill`; web builtins win over a same-named skill or prompt, and disabled skill commands produce a diagnostic.
- **resources** may set `activationStatus` to `active`, `staged`, or `reload-required`, which is how the Resource browser separates installed from loaded.

## Run and provenance

| Route | Query | Response | Statuses |
| --- | --- | --- | --- |
| `GET /api/chat/runs` | `sessionId` and/or `sessionFile` | `{ ok, session, total, runs }` | 400 `session-identifier-required`, 401, 403 |
| `GET /api/chat/run` | `id` | `{ ok, run, linkedPlanRunId, events, toolCalls, mutations }` | 400 `run-id-required`, 404 `run-not-found`, 401, 403 |
| `GET /api/chat/provenance` | `path` | `{ ok, canonicalPath, total, runs }` | 400 `canonical-path-required`, 401 |

These read the SQLite workspace provenance store through `openWorkspaceProvenance()`. On a hosted deploy the provenance route filters results to session ids the caller owns via `fetchUserSessionIds(userId)`.

## Integration points

- The browser reaches these through `apps/web/src/lib/pi/chat-client.ts` and `apps/web/src/lib/pi/chat-fetch.ts`.
- Settings and providers are the only writes the Settings dialog makes; see [Settings and providers](features--settings-and-providers).
- Turn semantics live in [Chat runtime](systems--chat-runtime); hosted turns in [Durable agent runtime](systems--durable-agent-runtime).
- Ownership depends on the Neon mirror in [Session persistence](systems--session-persistence).

## Entry points for modification

| Change | Start here |
| --- | --- |
| Turn behavior | `apps/web/src/lib/pi/handle-chat-turn.ts` |
| Hosted turn behavior | `apps/web/src/lib/pi/durable/user-pi-durable.ts` |
| Auth or ownership | `apps/web/src/lib/auth/chat-api-auth.ts` and `apps/web/src/lib/auth/__tests__/chat-route-matrix.test.ts` |
| A new route | `apps/web/src/routes/api/chat/` plus a handler under `apps/web/src/lib/pi/chat-runtime/handlers/` |
| A wire field | `packages/pi-protocol/src/chat-protocol.ts` and `packages/pi-protocol/src/schemas/chat.ts`, then `pnpm generate:openapi` |

## Key source files

| File | Role |
| --- | --- |
| `apps/web/src/routes/api/chat.ts` | Route definition for `POST /api/chat` |
| `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts` | Chat turn HTTP owner |
| `apps/web/src/lib/pi/chat-runtime/handlers/session.ts` | Session read and delete |
| `apps/web/src/lib/pi/chat-runtime/handlers/sessions.ts` | Session list with Durable merge |
| `apps/web/src/lib/pi/chat-runtime/handlers/abort.ts`, `.../fork.ts` | Hosted and local abort, hosted fork |
| `apps/web/src/lib/pi/chat-runtime/handlers/question.ts` | Questionnaire answers |
| `apps/web/src/lib/pi/chat-runtime/handlers/run.ts`, `.../runs.ts` | Run detail and session run list |
| `apps/web/src/lib/pi/chat-runtime/handlers/new.ts`, `.../resume.ts` | New session with the Cloudflare stub, and resume |
| `apps/web/src/lib/pi/chat-runtime/session-request.ts` | Shared auth, logging, ownership wrapper |
| `apps/web/src/lib/pi/chat-runtime/session-read.ts` | Hosted-or-local session read |
| `apps/web/src/routes/api/chat/providers.ts` | Provider list, upsert, removal |
| `apps/web/src/routes/api/chat/models.ts`, `models.discover.ts` | Model catalog with `scope`, provider discovery |
| `apps/web/src/routes/api/chat/settings.ts`, `commands.ts`, `resources.ts` | Settings patch, slash commands, Pi resources |
| `apps/web/src/routes/api/chat/provenance.ts`, `account.ts` | Path provenance with tenant filtering, account erasure |
| `apps/web/src/lib/pi/durable/hosted-agent-turn.ts` | Durable Object RPC surface |
| `packages/pi-protocol/src/schemas/chat.ts` | Zod source for chat schemas |

Related pages: [API](api) · [Workspace and platform endpoints](api--workspace-and-platform-endpoints) · [Chat runtime](systems--chat-runtime) · [Durable agent runtime](systems--durable-agent-runtime) · [Provider and model catalog](systems--provider-model-catalog) · [Provenance](systems--provenance)
