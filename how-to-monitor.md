# How to monitor

Active contributors: Zachary Bensalem

Fleet Pi has no dedicated metrics pipeline. Monitoring is built from health endpoints, structured logs, PostHog product events, Cloudflare observability, Neon metrics, and the provenance tables. This page covers what to watch and where each signal comes from.

## Health endpoints

| Endpoint | Auth | Returns |
| --- | --- | --- |
| `GET /api/health` | None | `{ "status": "ok" }` with status 200 |
| `GET /api/workspace/health` | Session | Workspace availability, bootstrap completion, projection status |
| `GET /api/sandbox/preview?port=3000` | Session | Preview URL or an error when no sandbox is active |

`/api/health` is a liveness probe only. It does not touch the database, the Durable Object, or Daytona. A 200 means the Worker or Node process is routing requests, nothing more.

`/api/workspace/health` is the useful readiness signal. It returns:

- `status`: `ok` or `degraded`
- `workspaceAvailable`: whether the workspace root resolved
- `bootstrapComplete`: whether required stubs and the manifest exist
- `projectionStatus`: whether the local projection database opened

A failure returns status 503 with all three booleans false and `status: "degraded"`. Daytona permission failures also degrade this endpoint. A degraded workspace does not necessarily fail chat, because chat can run with host-local tools and a fresh workspace.

## Logs

The server logger is Pino, configured in `apps/web/src/lib/logger.ts`.

- Level comes from `LOG_LEVEL`, default `info`.
- Development uses `pino-pretty`, but only when the process is not hosted and `NODE_ENV` is not production.
- Hosted environments emit JSON lines without pretty printing, which is what Cloudflare and Neon log collectors expect.
- Sensitive fields are redacted twice: by key path (`password`, `token`, `apiKey`, `secret`, `authorization`, `api_key`, `api-key`) and by a recursive formatter that replaces matching object keys with `[Redacted]`.

Request handlers use `createRequestLogger(requestId)` to attach a request id to child loggers. When tracing a chat turn, search for the request id, then the session id, then the run id.

### What to look for

| Message or pattern | Meaning |
| --- | --- |
| `[run-provenance] workspace provenance unavailable` | Local SQLite could not open; Postgres mirror still runs, turn continues |
| `[workspace/health] Error checking workspace health` | Workspace or projection failure; endpoint returns 503 |
| `[pi] runtime ...` | Runtime creation, reuse, TTL eviction, or capacity rejection |
| `daytona_sandbox_not_ready` | Sandbox provisioning did not finish before the turn needed tools |
| `daytona_credential_required` | No user BYOK Daytona key on a hosted deployment |
| `[db] ...` mirror errors | Postgres mirror write failed; hosted turns fail open |
| `Chat stream error` | Model or provider failure surfaced to the client |

Cloudflare Workers logs are available through `wrangler tail` and the dashboard's Workers Logs. `observability.enabled` is true in `apps/web/wrangler.jsonc`.

## Product analytics

PostHog is client-side and optional. It activates only when `VITE_PUBLIC_POSTHOG_KEY` is set; otherwise capture calls are no-ops.

`apps/web/src/lib/analytics/posthog.ts` captures a small funnel:

- `chat_session_started`
- `conversation_saved`

It also identifies the signed-in user and resets identity on sign-out. Pageviews are captured by the PostHog browser SDK.

PostHog is not a reliability signal. It shows whether people start and save conversations, not whether a turn completed. Use logs and provenance for correctness.

## Cloudflare signals

| Signal | Where |
| --- | --- |
| Worker requests, errors, CPU time | Cloudflare dashboard, Workers Metrics |
| Structured logs | Workers Logs, `wrangler tail` |
| Rate limit hits | `FLEET_PI_SIGN_IN` and `FLEET_PI_CHAT_START` bindings |
| Durable Object storage and errors | Durable Objects metrics for `UserPiDurable` |
| Deployment health | `pnpm verify-deployment-readiness` before promotion |

The Worker binds two rate limits:

- `FLEET_PI_SIGN_IN`: 10 requests per 60 seconds per key.
- `FLEET_PI_CHAT_START`: 30 requests per 60 seconds per key.

A spike in 429s usually means credential stuffing, a runaway client loop, or a shared NAT. Check which binding rejected before changing limits.

`UserPiDurable` is one SQLite-backed object per user. Watch storage growth and alarm failures. The object owns transcripts, so storage growth tracks conversation length, not workspace files.

## Neon signals

Neon hosts auth, settings, providers, and the optional session/provenance mirror. Useful checks:

- Connection count against the Worker budget. The runtime role is `fleet_pi_app`; migrations use an owner URL separately.
- Slow queries on `pi_session_entries`, `pi_runs`, and `pi_user_settings`.
- RLS policy failures. A query that returns zero rows for a signed-in user often means `app.current_user_id` was not set, not that data is missing.
- Migration drift. `pnpm --filter web chat:migrate` reports applied ids; `pnpm neon:verify` checks the backend shape.

The owner-only probes `pnpm quarantine-orphan-sessions` and `pnpm remap-auth-user-ids` are repair tools, not monitoring. Run them dry first.

Neon's own monitoring covers compute autoscaling, storage, and branch operations. The repository does not ship dashboards or alert rules.

## Provenance

Provenance is the turn-level audit trail. Use it when a user reports "the agent changed a file" or "this run failed".

| Question | Query |
| --- | --- |
| What runs belong to this session? | `GET /api/chat/runs?sessionId=...` |
| What happened in this run? | `GET /api/chat/run?id=...` |
| Which runs touched this file? | `GET /api/chat/provenance?path=...` |

Run summaries carry status, event count, tool call count, mutation count, start and completion times, and an error message. The local SQLite store is the read path. Hosted Postgres mirrors the same records but does not serve the API today.

A run stuck in `in_progress` means the recorder never saw `done` or `error`. That can happen when the process died mid-turn or a new turn interrupted the old one; the latter is finalized as `aborted` at the next start.

## Sandbox monitoring

Daytona sandboxes report state through `daytona_get_status` and the SDK. The host caches health for 30 seconds and re-provisions unhealthy sandboxes on the next request.

Watch for:

- Repeated sandbox recreation for the same user. Usually a failed volume mount, a legacy mount path, or a Secrets fingerprint change.
- Sandboxes stuck in `error`. They are recreated on warm-up with the same volume.
- Volume growth. Volumes are never deleted automatically.
- Secret sync failures. A partial sync falls back to plaintext for the providers that failed.

Daytona auto-stops idle sandboxes per organization policy, and the local cache evicts after 15 minutes. A cold start is expected after idle; the chat stream should not block on it.

## Deployment readiness

Before promotion, run:

```bash
pnpm verify-deployment-readiness
```

The check validates required secrets, database roles, RLS, migrations, trust-zone markers, and preview isolation. It fails closed on missing Cloudflare credentials and on owner-role runtime URLs.

For a release, the sequence is documented in `docs/runbooks/deployment-release-gate.md`. The `cloudflare-release-gate` CI job in `.github/workflows/ci.yml` and the `deploy-readiness` job in `.circleci/config.yml` enforce the same checks. The CircleCI job needs no credentials; its migration probes self-skip unless `FLEET_PI_CHAT_MIGRATION_DATABASE_URL` is set in the CircleCI project.

## What is missing

- No alert definitions, SLOs, or on-call rotation in the repository.
- No server-side error tracker. PostHog captures client events only.
- No metrics export from the Worker or Durable Object.
- No dashboard for rate limit or mirror failures.

These are operational gaps, not hidden features. A production deployment needs to add them outside the codebase.

## Related pages

- [Deployment](deployment)
- [Security](security)
- [Systems: provenance](systems--provenance)
- [Systems: durable agent runtime](systems--durable-agent-runtime)
- [Reference: configuration](reference--configuration)
- [Background: pitfalls](background--pitfalls)
