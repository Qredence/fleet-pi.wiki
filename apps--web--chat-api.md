# Chat API

All chat API endpoints live under `apps/web/src/routes/api/chat/`. The main route is the NDJSON streaming endpoint at `POST /api/chat`. Supporting routes provide models, settings, providers, sessions, and session lifecycle management.

## Purpose

The chat API layer translates HTTP requests into Pi session interactions. It handles authentication, session resolution, streaming responses, and hot-reload of settings and provider credentials.

## Directory layout

```
apps/web/src/routes/api/chat/
├── chat.ts           Main NDJSON streaming endpoint (POST)
├── models.ts         Model catalog (GET)
├── settings.ts       Project settings (GET, PATCH)
├── providers.ts      Provider credential status (GET, POST)
├── resources.ts      Pi resource listing (GET)
├── commands.ts       Slash command listing (GET)
├── session.ts        Session hydrate and delete (GET, DELETE)
├── sessions.ts       List all sessions (GET)
├── new.ts            Create new session (POST)
├── resume.ts         Resume existing session (POST)
├── abort.ts          Abort streaming session (POST)
├── question.ts       Answer Pi questionnaire/plan decision (POST)
├── run.ts            Run detail by ID (GET)
├── runs.ts           Run list for a session (GET)
├── provenance.ts     File provenance across sessions (GET)
└── account.ts        Erase user's Pi mirror data (DELETE)
```

## Key abstractions

| Abstraction | File | Role |
|---|---|---|
| Main chat route | `routes/api/chat.ts` | Auth, parse request, stream Pi turn via `handleChatTurn` |
| Model catalog | `routes/api/chat/models.ts` | Returns available and enabled models from Pi's model registry |
| Settings bridge | `routes/api/chat/settings.ts` | Read/write project Pi settings to `.pi/settings.json` |
| Providers | `routes/api/chat/providers.ts` | Provider credential status and BYOK API key management |
| Resources | `routes/api/chat/resources.ts` | Lists loaded skills, prompts, extensions, themes |
| Commands | `routes/api/chat/commands.ts` | Lists built-in and skill/prompt slash commands |
| Session lifecycle | `routes/api/chat/{session,sessions,new,resume}.ts` | Create, list, hydrate, and delete sessions |
| Abort | `routes/api/chat/abort.ts` | Abort an actively streaming session |
| Question | `routes/api/chat/question.ts` | Answer Pi's questionnaire or plan decision tool |
| Run provenance | `routes/api/chat/{run,runs,provenance}.ts` | Query run details and file provenance |
| Account | `routes/api/chat/account.ts` | Erase user's mirrored Pi data from Neon |

## How it works

### NDJSON streaming protocol

The main chat endpoint (`POST /api/chat`) accepts a JSON body with a `message`, optional `sessionFile`/`sessionId`, `mode`, `model`, and `streamingBehavior`. It returns a newline-delimited JSON (NDJSON) stream:

```
Content-Type: application/x-ndjson; charset=utf-8
Cache-Control: no-cache
```

Each line is a `ChatStreamEvent` with a `type` field:

| Event type | When emitted | Payload |
|---|---|---|
| `start` | Turn begins | `id`, `runId`, `sessionFile`, `sessionId`, optional `diagnostics`, `sessionReset` |
| `delta` | Assistant text token | `text` |
| `thinking` | Thinking token | `text` |
| `tool` | Tool execution | `part` (tool call/result part) |
| `plan` | Plan state change | `mode`, `executing`, `completed`, `total`, `message`, `state` |
| `queue` | Follow-up queued | `steering`, `followUp` arrays |
| `compaction` | Context compaction | `phase`, `reason`, optional `aborted`, `willRetry`, `errorMessage` |
| `retry` | Auto-retry | `phase`, `attempt`, `maxAttempts`, optional `finalError` |
| `state` | Agent lifecycle event | `state.name` |
| `error` | Error occurred | `message`, optional `runId` |
| `done` | Turn complete | `runId`, `message`, `sessionFile`, `sessionId`, `sessionReset` |

The stream ends when the Pi turn completes or an unrecoverable error occurs.

### Auth middleware

Routes use the `withAuthenticatedChatRequest` wrapper from `apps/web/src/lib/auth/chat-api-auth.ts`. On Vercel (`VERCEL=1`), this requires a valid Better Auth session; in local development, anonymous access is allowed for non-mutating endpoints. Session ownership is verified against the Neon Postgres mirror via `enforceChatSessionOwnership`.

### Session resolution

Each chat request can include a `sessionFile` (path to a JSONL session file) or `sessionId`. The server resolves the session through this flow:

1. **Reuse existing runtime** -- If an in-memory `AgentSessionRuntime` is already active for the given session, it is reused (model selection and plan mode are applied).
2. **Open existing session file** -- If the session file exists on disk, it is opened via `SessionManager.open()`.
3. **Create fresh session** -- If no session identifier is provided or the file does not exist, a new session is created.

The session file path is scoped to a user-specific subdirectory on Vercel (via `resolveVercelUserSessionDir`) or the `.fleet/sessions/` directory in local development.

### Queue and steering

When the client includes a `streamingBehavior` of `"steer"` or `"followUp"` and the target session is already streaming, the server queues the prompt on the active session instead of starting a new turn. The response is a short NDJSON stream with a `queue` event indicating the queue state.

### Provider credential management

The `POST /api/chat/providers` endpoint stores API keys either as environment variables (local dev, via `updateEnvVars`) or in Neon Postgres `pi_user_providers` (Vercel, via `storeUserProviderApiKey`). After saving, it hot-reloads active runtimes so new credentials take effect without restarting the server.

### Settings persistence

Settings updates (`PATCH /api/chat/settings`) write to `.pi/settings.json` and trigger `hotReloadActiveRuntimes` so all in-memory Pi sessions pick up the change. Resource-setting changes (packages, extensions, skills, prompts, themes) trigger a resource loader reload.

## Integration points

- **`@workspace/pi-protocol`** -- All request/response types and Zod schemas are defined in `packages/pi-protocol`.
- **`@earendil-works/pi-coding-agent`** -- Pi's `AgentSessionRuntime`, `SessionManager`, and resource loader.
- **`apps/web/src/lib/pi/handle-chat-turn.ts`** -- The async generator that orchestrates a single chat turn (see [Pi integration](apps--web--pi-integration)).
- **Neon Postgres** (optional) -- Session mirroring, ownership verification, and provider credential storage.
- **Better Auth** -- Session-based authentication for Vercel deployments.

## Entry points for modification

| Task | File(s) |
|---|---|
| Add a new chat event type | Edit `@workspace/pi-protocol` types, then `server-chat-stream.ts` |
| Modify auth logic | `apps/web/src/lib/auth/chat-api-auth.ts` |
| Add a new API route | Create file in `routes/api/chat/` |
| Change settings persistence | `apps/web/src/lib/pi/runtime/settings-bridge.ts` |
| Change provider management | `apps/web/src/lib/pi/runtime/provider-catalog.ts` and `routes/api/chat/providers.ts` |
| Modify session resolution | `apps/web/src/lib/pi/server-sessions.ts` |

## Key source files

| File | Purpose |
|---|---|
| `apps/web/src/routes/api/chat.ts` | Main NDJSON streaming endpoint |
| `apps/web/src/routes/api/chat/models.ts` | Model catalog GET |
| `apps/web/src/routes/api/chat/settings.ts` | Settings GET/PATCH |
| `apps/web/src/routes/api/chat/providers.ts` | Providers GET/POST |
| `apps/web/src/routes/api/chat/resources.ts` | Pi resources GET |
| `apps/web/src/routes/api/chat/commands.ts` | Slash commands GET |
| `apps/web/src/routes/api/chat/session.ts` | Session GET/DELETE |
| `apps/web/src/routes/api/chat/sessions.ts` | Session list GET |
| `apps/web/src/routes/api/chat/new.ts` | New session POST |
| `apps/web/src/routes/api/chat/resume.ts` | Resume session POST |
| `apps/web/src/routes/api/chat/abort.ts` | Abort session POST |
| `apps/web/src/routes/api/chat/question.ts` | Answer question POST |
| `apps/web/src/routes/api/chat/run.ts` | Run detail GET |
| `apps/web/src/routes/api/chat/runs.ts` | Run list GET |
| `apps/web/src/routes/api/chat/provenance.ts` | File provenance GET |
| `apps/web/src/routes/api/chat/account.ts` | Account data DELETE |
| `apps/web/src/lib/auth/chat-api-auth.ts` | Auth middleware and session ownership |

## See also

- [Web application](apps--web) -- Overview of the web app
- [Pi integration](apps--web--pi-integration) -- Server-side Pi runtime management
- [Plan mode](apps--web--plan-mode) -- Plan mode API interactions
