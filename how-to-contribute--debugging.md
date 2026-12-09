# Debugging

Most Fleet Pi failures are one of five shapes: an auth gate rejecting the request, a model or provider that was never chosen, an optional dependency (mirror or sandbox) that is not configured, a session that silently reset, or a Worker that lost request-scoped state.

## Purpose

Use this as a lookup. Start from the symptom you can see (a status code, a toast, a missing tool card), follow the cause, run the check. Every entry traces to code that returns the message or status in question, so the error string is a reliable search key.

## Where the evidence lives

| Surface | What it shows |
| --- | --- |
| `createRequestLogger(requestId)` in `apps/web/src/lib/logger.ts` | Pino child logger; every turn logs under one `requestId` from the `x-request-id` header or a generated UUID |
| Pino redaction | `password`, `token`, `apiKey`, `secret`, `authorization`, `api_key`, `api-key` paths and one nesting level are censored as `[Redacted]` |
| `GET /api/health` | `{ "status": "ok" }` with 200. Proves the router and Worker are up, nothing else |
| `GET /api/workspace/health` | `status`, `workspaceAvailable`, `bootstrapComplete`, `projectionStatus`, `template`; 503 with `status: "degraded"` on failure |
| NDJSON stream | `curl -sN` the endpoint and read each line as a `ChatStreamEvent`; the terminal frame is `done` or `{type:"error"}` |
| `pnpm verify-deployment-readiness` | Env contract, trust-zone markers, migration probes, Data API revoke state |
| `docs/runbooks/*.md` | `deployment-release-gate.md`, `db-role-rotation.md`, `worker-postgres-connections.md`, `neon-backup-recovery.md` |

`LOG_LEVEL=debug pnpm dev` raises verbosity. On Workers the logger skips `pino-pretty` because it is not bundled, so hosted logs are raw JSON.

## Symptom, cause, check

| Symptom | Likely cause | Check |
| --- | --- | --- |
| 401 `{"message":"Unauthorized"}` on `/api/chat` | No session, and `isChatAuthRequired()` is true (Cloudflare deploy, `NEON_AUTH_BASE_URL` set, or `FLEET_PI_CHAT_RUNTIME_REQUIRE_AUTH=1`) | Sign in; then confirm the auth mode and cookie or bearer token. `requireHostedChatAuth` returns this before any turn logic runs |
| 403 `Forbidden: Session belongs to another user` | `enforceChatSessionOwnership` found a session id whose ownership probe says no | Inspect the `sessionId` in `localStorage`; the probe is `fleet_pi_check_session_owner` and fails closed on hosted |
| 403 `daytona_credential_required` | No Daytona key resolved for this user, and the route needs a sandbox filesystem | `DaytonaCredentialRequiredError` in `apps/web/src/lib/app-runtime.ts`; add a Daytona key under Settings → Providers or unset the hosted sandbox expectation |
| Workspace routes all 403 at once | Same as above; the workspace API short-circuits before reading files | `apps/web/src/routes/api/workspace/__tests__/daytona-403.test.ts` enumerates the affected routes |
| 400 `Choose a model in Settings.` | Hosted turn with no model resolved for the user (`resolveDurableAgentModel` returned nothing) | Pick a model in Settings → LLM Models. Providers with no configured key do not count |
| 400 `Missing message` | Empty or whitespace-only `message` after PII sanitize | Check the request body; the route trims then rejects |
| 501 on `DELETE /api/chat/session` | Mirror disabled (`mirror-disabled`), so deletion cannot be verified | Set `FLEET_PI_CHAT_DATABASE_URL`; see `deleteStatusForReason` in `apps/web/src/lib/pi/chat-runtime/handlers/session.ts` |
| 503 `reason: "mirror-unavailable"` on session delete | Database URL is set but the pool could not be created | Check `FLEET_PI_CHAT_DATABASE_URL` shape and Neon reachability |
| 503 `Hosted agent runtime is unavailable.` | `readDurableNamespace()` returned nothing; the `USER_PI_DURABLE` binding is missing | Confirm the binding in `apps/web/wrangler.jsonc` exists in the deployed environment |
| Chat works but no tools | `ChatWorkspaceStatus` is `{toolsAvailable:false}` with `daytona_credential_required` or `daytona_sandbox_not_ready` | `hostedWorkspaceStatus` in `apps/web/src/lib/pi/durable/hosted-agent-turn.ts`; the second reason means the key exists but the sandbox is not warm |
| First sandbox turn slow, later turns fast | Cold start. The stream must never block on sandbox creation | Warm-up path in `apps/web/src/lib/pi/server-runtime.ts`; see `docs/daytona.md` |
| Transcript empty after refresh, toast "Started a fresh Pi session" | `sessionReset: true` because the session file was missing, outside the project root, or unreadable | Set in `apps/web/src/lib/pi/server-sessions.ts`; intended behavior, not an error |
| 429 on a chat start or sign-in | Worker rate limit `FLEET_PI_CHAT_START` (30/60s) or `FLEET_PI_SIGN_IN` (10/60s) | `apps/web/src/lib/deployment/edge-rate-limit.ts`; wait out the window |
| `not-live` JSON from a streaming follow-up | The isolate has no live runtime for that session (`notLiveSessionResponse()`) | Expected when a follow-up lands on a fresh isolate after eviction |
| Requests hang on Workers | Module-scope I/O such as a Neon pool reused across requests | Confirm `runInRequestScope` wraps the request in `apps/web/src/server.ts` and the pool comes from `requestScoped` |
| Settings saved locally do not apply on hosted | Hosted reads `pi_user_settings`, not `.pi/settings.json` | `usesDatabaseBackedProjectSettings()` is true whenever `FLEET_PI_DEPLOYMENT=cloudflare` |
| `.pi/settings.json` shows model defaults in a diff | File must stay gitignored; model choice is per user | `apps/web/src/lib/pi/__tests__/resource-expectations.test.ts` asserts it is untracked without `defaultProvider`/`defaultModel`/`enabledModels` |
| Wrong project root; stray `apps/web/agent-workspace/` | `findRepoRoot` stopped early, or `FLEET_PI_REPO_ROOT` is empty or wrong | `getDefaultProjectRoot()` treats an empty override as unset and realpaths the result |
| `pi` CLI reports duplicate tool names | A global `npm:@daytona/pi` install collides with `.pi/extensions/daytona-sandbox.ts` | Fleet Pi filters the stock extension at load (`exclude-stock-daytona-pi.ts`); remove the global package for CLI use |
| `permission denied for table pi_*` (42501) | Runtime is connected as owner, or grants were not applied after a migration | Use `fleet_pi_app`. Re-run `pnpm chat:migrate` and see `docs/runbooks/db-role-rotation.md` |
| `Chat runtime role "..." bypasses row-level security` | `FLEET_PI_CHAT_DATABASE_URL` points at a `BYPASSRLS` or superuser role | `assertChatRuntimeRole` probes `rolbypassrls` and `rolsuper`; switch to `fleet_pi_app` |
| Readiness failure about Data API grants | `authenticated` or `anonymous` still hold privileges on `pi_*` | `pnpm verify-deployment-readiness` names the check; re-run the revoke migrations |
| Preview deploy fails on secrets | A secret outside the preview allowlist was uploaded | `findDisallowedPreviewSecretNames` in `apps/web/src/lib/deployment/preview-worker-isolation.ts` |

## Auth and mode resolution

```mermaid
graph TD
    Req["Request to /api/chat"] --> Gate["withAuthenticatedChatRequest"]
    Gate --> Required{"isChatAuthRequired?"}
    Required -->|yes, no session| R401["401 Unauthorized"]
    Required -->|session or not required| Own["enforceChatSessionOwnership"]
    Own --> Foreign{"owned by user?"}
    Foreign -->|no| R403["403 Forbidden"]
    Foreign -->|yes| Hosted{"FLEET_PI_DEPLOYMENT=cloudflare<br/>and not legacy session?"}
    Hosted -->|yes| DO["streamHostedAgentTurn"]
    Hosted -->|no| Local["handleChatTurn"]
```

`isChatAuthRequired()` is true when any of three things hold: a Cloudflare deployment, Neon Managed Auth configured, or `FLEET_PI_CHAT_RUNTIME_REQUIRE_AUTH=1`. Locally with none of those, anonymous chat is allowed and ownership checks are skipped for users without an id. That asymmetry is the first thing to check when a hosted-only 401 appears and local works.

## Mirror and session deletion

`isPiSessionMirrorEnabled()` is `Boolean(resolveChatDatabaseUrl())`, and `resolveChatDatabaseUrl()` prefers `FLEET_PI_CHAT_DATABASE_URL` with `DATABASE_URL` as a local-only fallback, so a shell with `DATABASE_URL` exported can silently turn the mirror on. Deletion returns 501 when neither is set and 503 when the URL is set but the pool did not come up.

The mirror is derived data. A mirror write error must not fail a local turn, but does fail the turn on Cloudflare when the transcript has no other durable copy (`shouldFailClosedOnMirrorError` and `shouldFailClosedOnFunctionMirrorWrite` in `apps/web/src/lib/deployment/trust-zone.ts`).

## Session resets

A missing, outside-root, or corrupt Pi JSONL file starts a fresh project-scoped session. The UI never shows an "invalid session file" error, by design. Reproduce it by setting the browser's `localStorage` session file to `/etc/hosts`; the app should start clean. Frequent resets usually mean the project root is wrong, not the session.

## Worker isolate problems

Workers reuses isolates but not request-scoped I/O. `apps/web/src/server.ts` wraps each request in `runInRequestScope`; `apps/web/src/lib/runtime/request-scope.ts` hands out one instance per request via `requestScoped`. A pool, socket, or stream cached at module scope works in the first request and hangs or throws in the second. `docs/runbooks/worker-postgres-connections.md` covers the pool budget after the Durable Object cutover.

When a stream behaves differently on the second turn in an isolate, suspect request scoping before suspecting Pi.

## Provider and credential confusion

| Surface | Source of truth |
| --- | --- |
| Local, anonymous | Repo-root `.env` / `.env.local`, or Settings writing `.env.local` |
| Local, signed in with a chat database | `pi_user_settings` / `pi_user_providers` take precedence over env |
| Cloudflare | `pi_user_settings` and encrypted `pi_user_providers` only; org LLM env keys are scrubbed, chat falls back to Neon AI Gateway |

A key that works in `curl` but not in hosted chat is expected: org keys never back hosted chat. See `docs/wiki/apps/web/pi-integration.md` and [Provider and model](primitives--provider-and-model).

## Before you escalate

```zsh
curl -sf http://localhost:3000/api/health
curl -s http://localhost:3000/api/workspace/health | jq .
LOG_LEVEL=debug pnpm dev
pnpm verify-deployment-readiness
```

Then read the relevant runbook: `docs/runbooks/db-role-rotation.md` for role and ownership problems, `docs/runbooks/deployment-release-gate.md` for a failing deploy gate check.

Related: [Development workflow](how-to-contribute--development-workflow) · [Testing](how-to-contribute--testing) · [Patterns and conventions](how-to-contribute--patterns-and-conventions) · [Auth and tenancy](systems--auth-and-tenancy) · [Sandboxing](systems--sandboxing) · [Deployment](deployment)
