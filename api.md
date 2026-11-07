# API

Every endpoint is a TanStack Start file route under `apps/web/src/routes/api/`. There is no separate function host and no shared HTTP router: each route file exports a `Route` and calls a plain handler function directly. The chat group streams newline-delimited JSON; the workspace group returns JSON documents over the canonical `agent-workspace/`; the platform group covers sandbox configuration, webhooks, auth session lookup, and health.

The generated reference is `docs/api.md`, produced from `apps/web/openapi.json` by `pnpm generate:docs`. This wiki page explains the surface and the conventions; the generated file has the field-level schemas.

## Base and content types

- Base URL locally: `http://localhost:3000`.
- Chat stream: `application/x-ndjson; charset=utf-8`, one JSON object per line.
- Other endpoints: `application/json`.
- Health: `GET /api/health` returns `{ "status": "ok" }` from `apps/web/src/routes/api/health.ts`.

The route files are thin adapters. Logic lives under `apps/web/src/lib/`; for example `apps/web/src/routes/api/chat.ts` only delegates to `postChatHandler` in `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts`.

## Authentication model

`isChatAuthRequired` in `apps/web/src/lib/auth/chat-api-auth.ts` requires auth when any of these is true:

- The app is a hosted Cloudflare deployment (`isHostedDeployment()`).
- Neon Managed Auth is configured (`NEON_AUTH_BASE_URL` or `NEON_AUTH_URL`).
- `FLEET_PI_CHAT_RUNTIME_REQUIRE_AUTH=1`.

Requests authenticate with a same-origin session cookie or an `Authorization: Bearer <JWT>` header. Bearer tokens are verified against Neon Auth JWKS in `apps/web/src/lib/auth/jwt-verify.ts`. Local anonymous requests are allowed only when auth is not required.

Session-scoped routes call `enforceChatSessionOwnership` or `enforceRunOwnership`; cross-user access returns `403`. Missing auth on a protected deployment returns `401`.

## Endpoint groups

| Group | Endpoints | Purpose |
| --- | --- | --- |
| Chat | `POST /api/chat`, `GET` and `DELETE /api/chat/session`, `GET /api/chat/sessions`, `POST /api/chat/new`, `POST /api/chat/resume`, `POST /api/chat/fork`, `POST /api/chat/abort`, `POST /api/chat/question` | Run and manage conversations |
| Chat data | `GET /api/chat/run`, `GET /api/chat/runs`, `GET /api/chat/provenance` | Read runs and provenance |
| Catalogs | `GET /api/chat/models`, `POST /api/chat/models/discover`, `GET /api/chat/resources`, `GET /api/chat/commands` | Model, resource, and slash-command discovery |
| Configuration | `GET` and `PATCH /api/chat/settings`, `GET`/`POST`/`DELETE /api/chat/providers`, `DELETE /api/chat/account` | Pi settings, BYOK providers, account erasure |
| Workspace | `/api/workspace/tree`, `/file`, `/items`, `/item`, `/search`, `/health`, `/reindex` | Browse, read, search, and index `agent-workspace/` |
| Sandbox | `GET` and `POST /api/sandbox/settings`, `/api/sandbox/preview` | Local Daytona config and preview links |
| Platform | `/api/webhooks/daytona`, `/api/auth/session`, `/api/auth/*`, `/api/health` | Webhook, auth session, health |

## Chat endpoint summary

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/chat` | Send a turn; returns an NDJSON event stream |
| GET | `/api/chat/session` | Hydrate a session by `sessionFile` or `sessionId` |
| DELETE | `/api/chat/session` | Delete an owned mirror row and ephemeral JSONL |
| GET | `/api/chat/sessions` | List sessions visible to the caller |
| POST | `/api/chat/new` | Create an empty session |
| POST | `/api/chat/resume` | Hydrate by body instead of query |
| POST | `/api/chat/fork` | Fork a hosted Durable conversation |
| POST | `/api/chat/abort` | Abort the active turn |
| POST | `/api/chat/question` | Answer a pending questionnaire or plan decision |
| GET | `/api/chat/run` | Read one run by `runId` |
| GET | `/api/chat/runs` | List runs for a session |
| GET | `/api/chat/provenance` | Query recorded mutations and tool executions |
| GET | `/api/chat/settings` | Read effective and project Pi settings |
| PATCH | `/api/chat/settings` | Update Pi settings |
| GET/POST/DELETE | `/api/chat/providers` | List, save, or remove provider credentials |
| GET | `/api/chat/models` | List selectable models |
| POST | `/api/chat/models/discover` | Discover models from a configured provider |
| GET | `/api/chat/resources` | List skills, prompts, extensions, themes, packages |
| GET | `/api/chat/commands` | List slash commands |
| DELETE | `/api/chat/account` | Erase mirror data and Durable Object transcript |

Details are on [Chat endpoints](api--chat-endpoints).

## Workspace endpoint summary

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/workspace/tree` | Full workspace tree |
| GET | `/api/workspace/file?path=` | Read a file |
| GET | `/api/workspace/items` | Projection item list |
| GET | `/api/workspace/item?id=` | One projection item |
| GET | `/api/workspace/search?q=` | Search workspace items |
| GET | `/api/workspace/health` | Workspace and projection health |
| GET | `/api/workspace/reindex` | Issue a CSRF token for reindex |
| POST | `/api/workspace/reindex` | Rebuild the workspace projection |

Details are on [Workspace and platform endpoints](api--workspace-and-platform-endpoints).

## Errors

Errors are JSON objects with a `message` field. Known request-context failures use an explicit status (`RequestContextError` in `apps/web/src/lib/app-runtime.ts`); unexpected failures return `500`.

| Status | Meaning |
| --- | --- |
| 400 | Invalid body, missing message, or invalid parameter |
| 401 | Auth required and missing or invalid |
| 403 | Session or run belongs to another user, or CSRF failed |
| 404 | Session, run, item, or sandbox not found |
| 409 | No live runtime in this isolate for a legacy session on Cloudflare |
| 429 | Workspace reindex rate limit exceeded |
| 503 | Durable namespace unavailable, sandbox unavailable, or webhook secret unset |

The chat stream is different: errors after the stream starts arrive as an `error` frame, and every turn ends with a terminal `done` or `error` frame when possible.

## Related pages

- [Chat API](apps--web--chat-api) for the deep streaming contract.
- [Workspace system](systems--workspace-system) for workspace semantics.
- [Auth and tenancy](systems--auth-and-tenancy) for identity and RLS.
- [Security](security) for trust boundaries.
