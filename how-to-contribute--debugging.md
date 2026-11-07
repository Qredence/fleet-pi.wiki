# Debugging

Fleet Pi fails in a few recurring places: provider credentials, auth and ownership, sandbox availability, session hydration, and the Neon mirror. Most failures surface as an NDJSON `error` frame or a JSON response with a status.

## First stops

| Tool | What it tells you |
| --- | --- |
| `GET /api/health` | Process is up |
| `GET /api/chat/models` | Models the runtime can actually resolve |
| `GET /api/chat/providers` | Provider configuration status (never the secret) |
| `GET /api/chat/settings` | Effective settings, project overrides, diagnostics |
| `GET /api/workspace/health` | Workspace and projection status |
| Browser DevTools | Local storage session pointer, network stream frames |

`createRequestLogger` in `apps/web/src/lib/logger.ts` attaches a request id. Every log line for one chat request shares it. Pass `x-request-id` to correlate an external request with logs.

```zsh
LOG_LEVEL=debug pnpm dev
```

## Inspect the raw stream

```zsh
curl -sN -X POST http://localhost:3000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"message":"say hello","mode":"agent"}' \
  | while IFS= read -r line; do echo "$line" | jq .; done
```

The first frame should be `start`, followed by `delta`/`tool`/`state` frames, then `done` or `error`. If `start` never arrives, the failure happened before the runtime began: check auth, request validation, ownership, or runtime creation.

## Common failures

### 401 Unauthorized

Auth is required because one of these is true: the app is on Cloudflare, a Neon Auth URL is configured, or `FLEET_PI_CHAT_RUNTIME_REQUIRE_AUTH=1` is set. `isChatAuthRequired` in `apps/web/src/lib/auth/chat-api-auth.ts` is the single policy.

- Verify the session cookie or `Authorization: Bearer` token.
- For Bearer tokens, check `NEON_AUTH_JWKS_URL` and `NEON_AUTH_ISSUER`.
- For local anonymous use, unset the Neon Auth variables and do not run as a hosted deployment.

### 403 Forbidden: session belongs to another user

`enforceChatSessionOwnership` found a mirror row owned by a different user, or the session file is not a user-scoped ephemeral path.

- Clear the browser's `fleet-pi-chat-sessions` local storage and start a new session.
- Check the mirror row's `user_id` for the session id.
- Do not "fix" this by weakening ownership. Ownerless legacy rows are quarantined separately.

### No models in the picker

- No provider is configured. Add one in Settings › Providers.
- `enabledModels` is `[]`, which means deny all. Set patterns or remove the restriction.
- The provider is configured but model discovery failed. Check `/api/chat/models` diagnostics and the provider base URL.
- On hosted without OCC BYOK, the Neon AI Gateway must be configured (`NEON_AI_GATEWAY_TOKEN`, `NEON_AI_GATEWAY_BASE_URL`).

### Provider authentication errors

Google Gemini: the key must be an AI Studio key (`AIza...`), not an OAuth client secret. Test it directly:

```zsh
curl "https://generativelanguage.googleapis.com/v1beta/models?key=$GEMINI_API_KEY"
```

Bedrock: check `AWS_REGION`, standard AWS credential resolution, and `AWS_BEARER_TOKEN_BEDROCK` when using bearer auth.

OpenAI Chat Completions: the base URL must be HTTPS (localhost allowed locally), public, and not point at a private host. A trailing `/chat/completions` is removed. Only the configured model id is registered.

### Sandbox unavailable

`ChatWorkspaceStatus` on the first `start` frame explains the state:

- `daytona_credential_required`: the hosted user has no Daytona BYOK key.
- `daytona_sandbox_not_ready`: a key exists but the sandbox is still warming.

`GET /api/sandbox/preview` returns `503` when Daytona is disabled, `404` when no sandbox is cached, and `400` for an invalid port. On Workers, org `DAYTONA_API_KEY` is not a fallback for user sandboxes. Use Settings › Providers or wait for warm-up.

### Session resets to a fresh conversation

The stored `sessionFile` is missing, outside the session directory, or not readable. `isUsableSessionFile` in `apps/web/src/lib/pi/server-sessions.ts` checks realpath containment, and a failed check starts a fresh project-scoped session without surfacing an error.

- Inspect `localStorage` keys `fleet-pi-chat-sessions` and `fleet-pi-chat-mode`.
- Confirm `FLEET_PI_REPO_ROOT` points at the expected project.
- On hosted, legacy JSONL sessions may be recoverable from the Neon mirror; hosted sessions live in the Durable Object.

### Mirror write failures

When `FLEET_PI_CHAT_DATABASE_URL` is set, session data is mirrored asynchronously. A mirror failure is logged and, on the local JSONL path, does not fail the turn. On Cloudflare the Durable Object transcript is the source of truth, so a mirror failure is logged and does not fail the turn either; ownership and RLS errors fail closed there instead.

- Check the pooled `fleet_pi_app` URL and the Neon project status.
- Confirm the role is not the owner and RLS is enabled.
- Run `pnpm verify-deployment-readiness` if hosted.

### Circuit breaker open

`apps/web/src/lib/pi/circuit-breaker.ts` wraps session creation with Opossum. After repeated failures it opens and rejects requests immediately. Look for `[pi-runtime] session circuit breaker triggered` in the logs, fix the upstream error, and restart the dev server to reset it.

### Durable Object unavailable

`streamHostedAgentTurn` returns `503` when the `USER_PI_DURABLE` binding is missing, and `400` when no model is configured. Check the Worker binding in `apps/web/wrangler.jsonc` and the Settings model choice. For local workerd preview, run with the Cloudflare target so the binding exists.

### Runtime not live in this isolate

A legacy session request with `streamingBehavior` on Cloudflare can return `409` with `error: "not-live"`. Hosted sessions avoid this because the Durable Object owns the runtime. For legacy sessions, start a new stream instead of queueing on an isolate that no longer holds the runtime.

### Reindex rejected

`POST /api/workspace/reindex` returns `403` for a bad CSRF token and `429` after 5 requests in 60 seconds. Fetch a token with `GET /api/workspace/reindex` first. Bearer-authenticated requests skip CSRF.

## Logs and diagnostics

- Use `LOG_LEVEL=debug` for verbose Pino output.
- `diagnostics` arrays in settings, models, and resources responses explain missing credentials or resource collisions without failing the request.
- Hosted readiness problems fail at boot through `assertDeploymentReadyOnBoot()`; read the thrown message for the missing variable.
- PostHog is optional and browser-only; it is not a debugging backend.

## Database inspection

For the mirror, inspect `pi_sessions`, `pi_runs`, `pi_run_events`, `pi_tool_executions`, and `pi_file_mutations`. The runtime role must be `fleet_pi_app`. RLS policies read `app.current_user_id`; a manual query without that setting returns no rows, which is expected.

Ownership probes are SECURITY DEFINER functions restricted to `fleet_pi_app`. Do not grant them to `authenticated` or `anonymous`.

## Playwright failures

- Trace and video are recorded on the first retry. Open the trace from the test output directory.
- The dev server is reused if port 3000 is already running. A stale server with different env vars can cause confusing failures; stop it and rerun.
- Shared network mocks are in `apps/web/e2e/chat-flows-support.ts`. If a route changed, update the mock rather than weakening the assertion.

## Related pages

- [Testing](how-to-contribute--testing)
- [Chat API](apps--web--chat-api)
- [Session persistence](systems--session-persistence)
- [Sandboxing](systems--sandboxing)
- [Security](security)
