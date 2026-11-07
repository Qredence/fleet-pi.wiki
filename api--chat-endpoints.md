# Chat endpoints

The chat API owns conversations, runs, settings, providers, and catalogs. Most routes require ownership when auth is enabled, and all session-scoped paths validate that the caller owns the session or run.

Every chat endpoint is a TanStack Start file route under `apps/web/src/routes/api/chat/`. Each file exports a `Route` and forwards to a plain handler function; there is no HTTP router, dispatcher, or CORS layer between the route file and the handler. NDJSON responses are produced by `postChatHandler` itself with `Cache-Control: no-cache`, `Content-Type: application/x-ndjson; charset=utf-8`, and `X-Content-Type-Options: nosniff`.

The canonical schemas live in `packages/pi-protocol/src/chat-protocol.ts` and `packages/pi-protocol/src/chat-protocol.zod.ts`. Field-level generated documentation is in `docs/api.md`.

## Route inventory

This table matches the files in `apps/web/src/routes/api/chat/`.

| Route file | Methods | Handler origin |
| --- | --- | --- |
| `apps/web/src/routes/api/chat.ts` | `POST` | `postChatHandler` from `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts` |
| `apps/web/src/routes/api/chat/abort.ts` | `POST` | `abortChatHandler` from `apps/web/src/lib/pi/chat-runtime/handlers/abort.ts` |
| `apps/web/src/routes/api/chat/account.ts` | `DELETE` | Inline handler in the route file, using `eraseUserPiData` and `eraseHostedDurableData` |
| `apps/web/src/routes/api/chat/commands.ts` | `GET` | `chatCommandsHandler` in the route file |
| `apps/web/src/routes/api/chat/fork.ts` | `POST` | `forkChatHandler` from `apps/web/src/lib/pi/chat-runtime/handlers/fork.ts` |
| `apps/web/src/routes/api/chat/models.ts` | `GET` | `chatModelsHandler` in the route file |
| `apps/web/src/routes/api/chat/models.discover.ts` | `POST` | `chatModelsDiscoverHandler` in the route file |
| `apps/web/src/routes/api/chat/new.ts` | `POST` | `newChatHandler` from `apps/web/src/lib/pi/chat-runtime/handlers/new.ts` |
| `apps/web/src/routes/api/chat/provenance.ts` | `GET` | `chatProvenanceHandler` in the route file |
| `apps/web/src/routes/api/chat/providers.ts` | `GET`, `POST`, `DELETE` | Inline handlers in the route file |
| `apps/web/src/routes/api/chat/question.ts` | `POST` | `questionChatHandler` from `apps/web/src/lib/pi/chat-runtime/handlers/question.ts` |
| `apps/web/src/routes/api/chat/resources.ts` | `GET` | `chatResourcesHandler` in the route file |
| `apps/web/src/routes/api/chat/resume.ts` | `POST` | `resumeChatHandler` from `apps/web/src/lib/pi/chat-runtime/handlers/resume.ts` |
| `apps/web/src/routes/api/chat/run.ts` | `GET` | `getChatRunHandler` from `apps/web/src/lib/pi/chat-runtime/handlers/run.ts` |
| `apps/web/src/routes/api/chat/runs.ts` | `GET` | `listChatRunsHandler` from `apps/web/src/lib/pi/chat-runtime/handlers/runs.ts` |
| `apps/web/src/routes/api/chat/session.ts` | `GET`, `DELETE` | `getChatSessionHandler` and `deleteChatSessionHandler` from `apps/web/src/lib/pi/chat-runtime/handlers/session.ts` |
| `apps/web/src/routes/api/chat/sessions.ts` | `GET` | `listChatSessionsHandler` from `apps/web/src/lib/pi/chat-runtime/handlers/sessions.ts` |
| `apps/web/src/routes/api/chat/settings.ts` | `GET`, `PATCH` | `chatSettingsGetHandler` and `chatSettingsPatchHandler` in the route file |

## POST /api/chat

Send one user turn. The request body is `ChatRequest`:

| Field | Type | Notes |
| --- | --- | --- |
| `message` | string | Required. PII-sanitized before use. |
| `sessionFile` | string | Resume a JSONL session by path |
| `sessionId` | string | Resume by id; `durable:` ids use the hosted runtime |
| `model` | string or object | `"provider/model"` or `{ provider, id, thinkingLevel }` |
| `mode` | `agent` \| `plan` \| `harness` | Active tool policy |
| `planAction` | `execute` \| `refine` | Plan decision continuation |
| `streamingBehavior` | `steer` \| `followUp` | Queue on the live runtime instead of starting a second turn |

The handler in `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts`:

1. Resolves auth and parses the body.
2. Strips client-supplied `userId` and `userEmail`, then injects the authenticated values.
3. Sanitizes the prompt with `apps/web/src/lib/pii/sanitizer.ts`.
4. Enforces session ownership.
5. Routes to `streamHostedAgentTurn` on Cloudflare when the request is not a legacy JSONL session, or to `handleChatTurn` for local and legacy JSONL sessions.
6. Returns NDJSON with `Cache-Control: no-cache`, `Content-Type: application/x-ndjson; charset=utf-8`, and `X-Content-Type-Options: nosniff`.

### Response events

Each line is a `ChatStreamEvent`:

| Type | Meaning |
| --- | --- |
| `start` | Turn started; carries `sessionId`, optional `sessionFile`, `runId`, diagnostics, workspace status, thinking level |
| `delta` | Assistant text chunk |
| `thinking` | Extended-thinking chunk |
| `tool` | Tool card start/update/end, payload is `ChatToolPart` |
| `plan` | Plan state snapshot |
| `state` | Agent lifecycle state label |
| `queue` | Steering/follow-up queue counts |
| `compaction` | Context compaction phase |
| `retry` | Provider retry progress |
| `done` | Terminal success with the final `ChatMessage` |
| `error` | Terminal or turn error |

`apps/web/src/lib/pi/chat-stream-state.ts` is the browser reducer for these frames. The server-side normalization lives in `apps/web/src/lib/pi/server-chat-stream.ts`; hosted events are converted in `apps/web/src/lib/pi/durable/durable-events.ts`.

### Queue behavior

When `streamingBehavior` is set and a live runtime is already streaming, `postChatHandler` calls `queuePromptOnActiveSession` and returns a single `queue` frame. On Cloudflare, a request with no live runtime for a legacy session returns `409` with `error: "not-live"`. Hosted sessions are always routed to the Durable Object, which owns its own queue.

### Abort and questions

- `POST /api/chat/abort` calls `abortActiveSession`, which aborts bash, retry, compaction, and the main stream.
- `POST /api/chat/question` resolves a pending `questionnaire` tool call or a plan Execute/Refine decision through `answerChatQuestion`.

## Session endpoints

| Method and path | Behavior |
| --- | --- |
| `GET /api/chat/session?sessionFile=&sessionId=` | Hydrates metadata and messages. An invalid, outside, or missing file creates a fresh session with `sessionReset: true` rather than returning an error. |
| `DELETE /api/chat/session?sessionFile=&sessionId=` | Deletes the owned mirror row and best-effort ephemeral JSONL. Hosted sessions are tombstoned. |
| `GET /api/chat/sessions` | Lists sessions for the user. Hosted sessions come from the Durable Object; JSONL sessions come from the mirror or filesystem. |
| `POST /api/chat/new` | Creates a new session. On Cloudflare it returns a `durable:` id. |
| `POST /api/chat/resume` | Body-based hydration equivalent to the GET route. |
| `POST /api/chat/fork` | Forks a hosted Durable Object conversation. Returns `400` for a non-hosted conversation. |

Session hydration logic is in `apps/web/src/lib/pi/chat-runtime/session-read.ts` and `apps/web/src/lib/pi/server-sessions.ts`. Hosted session access is in `apps/web/src/lib/pi/durable/hosted-agent-turn.ts`.

## Runs and provenance

| Method and path | Behavior |
| --- | --- |
| `GET /api/chat/run?runId=` | Read one run, its events, tool executions, and mutations |
| `GET /api/chat/runs?sessionId=` | List runs for a session |
| `GET /api/chat/provenance?sessionId=` | Query provenance rows, optionally filtered by path, tool, or mutation kind |

The recorder is `apps/web/src/lib/pi/run-provenance.ts`; the database sinks are `apps/web/src/lib/db/provenance-sink.ts` and `apps/web/src/lib/db/workspace-provenance.ts`. On Cloudflare these reads are owner-scoped. See [Provenance](systems--provenance).

`apps/web/src/routes/api/chat/provenance.ts` is a file route with an inline `chatProvenanceHandler`; when `isHostedDeployment()` is true it restricts results to session ids returned by `fetchUserSessionIds(userId)` before running the query.

## Settings

`GET /api/chat/settings` returns:

- `effective`: the merged settings Pi will use.
- `project`: the project-scoped override layer.
- `projectPath`: where the project settings live.
- `updateImpact`: whether a new session or resource reload is recommended.
- `diagnostics`: startup and resource warnings.

`PATCH /api/chat/settings` accepts `{ settings: ChatPiSettingsUpdate }` and auto-saves. On hosted deployments, project settings persist in Neon `pi_user_settings`; on local runs they go through the Pi settings bridge. The route is `apps/web/src/routes/api/chat/settings.ts`; the merge logic is in `apps/web/src/lib/pi/runtime/project-settings-merge.ts` and `settings-bridge.ts`.

An empty `enabledModels` array means deny all. The Settings UI surfaces that state rather than silently falling back to every discovered model.

## Providers

| Method | Body or query | Behavior |
| --- | --- | --- |
| `GET /api/chat/providers` | none | List configured providers and custom instances |
| `POST /api/chat/providers` | provider id, API key, optional base URL/model/API family | Validate, encrypt, store, and hot-reload |
| `DELETE /api/chat/providers` | provider id | Remove the credential bundle and related settings |

On hosted deployments credentials are encrypted into `pi_user_providers` via `apps/web/src/lib/db/user-providers.ts` using AES-GCM from `apps/web/src/lib/auth/crypto.ts`. Locally the route can update `.env.local` through `apps/web/src/lib/env-manager.ts` or the gitignored local provider store. Active runtimes are hot-reloaded by `apps/web/src/lib/pi/runtime/hot-reload.ts`.

Custom providers use ids `custom+<slug>`; named OpenAI Chat Completions instances use `openai-chat-completions+<slug>`. The route validates base URLs with `assertSafeOpenAiCompatibleBaseUrl` or `assertCustomProviderBaseUrl`.

## Catalogs

| Method and path | Behavior |
| --- | --- |
| `GET /api/chat/models` | List models available to the user, the selected key, defaults, thinking level, and diagnostics |
| `POST /api/chat/models/discover` | Discover models from a provider without registering them |
| `GET /api/chat/resources` | List packages, skills, prompts, extensions, themes, agents files, diagnostics |
| `GET /api/chat/commands` | List slash commands and local UI actions |

The model catalog is built in `apps/web/src/lib/pi/runtime/model-catalog.ts`; discovery is in `apps/web/src/lib/pi/runtime/discover-provider-models.ts`. The full catalog is Settings-only; the composer lists only models the user added. See [Provider and model catalog](systems--provider-model-catalog).

## Account erasure

`DELETE /api/chat/account` calls `eraseUserPiData` and `eraseHostedDurableData`:

- Deletes mirrored `pi_sessions` rows and BYOK providers for the user.
- Calls `DELETE /data` on the user's Durable Object, aborting any in-flight turn and clearing storage.
- Does not delete Neon Managed Auth identity rows.

A single hosted session delete is only a tombstone. The distinction is recorded in `docs/adr/0004-user-controlled-transcript-deletion.md`.

## Related pages

- [Chat API](apps--web--chat-api) for implementation flow.
- [Chat](features--chat) for the user experience.
- [Provider and model catalog](systems--provider-model-catalog).
- [Session persistence](systems--session-persistence).
