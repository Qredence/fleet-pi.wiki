# Monitoring

Active contributors: Zachary Bensalem

Observability in Fleet Pi is logs, health endpoints, readiness checks, and a small in-process counter set. There is no OpenTelemetry exporter, no Prometheus scrape endpoint, and no tracing backend in this repository. Do not describe a dashboard the code cannot feed.

## Purpose

Explain what you can actually observe, where it comes from, and how to narrow a failing chat turn. The summary is short: structured logs with a request id, two health endpoints, a deployment readiness gate, Cloudflare's built-in Workers Logs, and optional PostHog product analytics.

## What exists

| Signal | Source | Where it surfaces |
| --- | --- | --- |
| Liveness | `GET /api/health` | Any client; returns `{ "status": "ok" }` |
| Workspace health | `GET /api/workspace/health` | Panel and operators; narrowed status object |
| Deployment readiness | `pnpm verify-deployment-readiness` | CI, and a boot assertion on Workers |
| Structured logs | `apps/web/src/lib/logger.ts` | stdout, collected by Workers Logs |
| Request correlation | `x-request-id` header or generated UUID | Pino `requestId` field |
| Mirror counters | `mirrorMetrics` in `apps/web/src/lib/db/pi-session-mirror.ts` | In-process, via diagnostics |
| Sandbox status | `GET /api/sandbox/settings` | Settings and the right panel |
| Product funnel | `apps/web/src/lib/analytics/posthog.ts` | PostHog, only with a key |

The remaining sections cover each of these in turn, plus the pieces that only emit events rather than endpoints: the `opossum` circuit breaker and the optional PostHog client.

## Health endpoints

`GET /api/health` is a literal, dependency-free response: `{ "status": "ok" }` with status 200. `healthHandler()` in `apps/web/src/routes/api/health.ts` touches no database and no provider, so a 200 means the Worker booted, routed, and returned. It says nothing about Neon, the Durable Object, or a model provider. Use it for liveness and CDN checks, never as a readiness signal.

`GET /api/workspace/health` is the readiness signal for the workspace subsystem, and its public shape is deliberately narrow: `status` (`ok` or `degraded`), `workspaceAvailable`, `bootstrapComplete`, `projectionStatus`, and `template` (`{ version, pendingUpdateVersions }` or `null`).

On a thrown error the handler logs `[workspace/health] Error checking workspace health:` with the message and returns 503 with every field false or degraded. The full internal `WorkspaceHealthResponse` from `apps/web/src/lib/workspace/bootstrap-agent-workspace.ts`, which lists missing directories, section state, and diagnostics, stays internal; `toPublicWorkspaceHealth()` in the route file narrows it. That narrowing is intentional, because a local security scan recorded the richer response as operational-state disclosure.

## Structured logging

`apps/web/src/lib/logger.ts` exports a single pino instance and `createRequestLogger(requestId)`. The level comes from `LOG_LEVEL`, default `info`. Redacted paths are `password`, `token`, `apiKey`, `secret`, `authorization`, `Authorization`, `api_key`, and `api-key`, each at depth 0, 1, and 2, censored as `[Redacted]`. Bindings and log formatters also run `redactSensitiveFields()`, which rewrites those key names at any nesting depth inside plain objects. `pino-pretty` is the development transport.

That transport is disabled when `NEON_BRANCH` is set, when `isHostedDeployment()` is true, and when `NODE_ENV` is `production`. Workers cannot use `pino-pretty` because it is not bundled. The transport target also resolves to an absolute path, because pino 10.4 resolves bare targets from its own caller stack and fails under Vite's SSR module runner.

Redaction works at two levels for a reason: the `redact` paths handle pino's own serialization, while `redactSensitiveFields()` handles nested plain objects that pino would otherwise stringify untouched, trimming the map on a `WeakMap` to tolerate cycles. When adding a field, name it on the redaction list, and if it is a new credential reuse an existing key name rather than inventing one. `AGENTS.md` records this as a rule.

Three handlers read `x-request-id` and fall back to `crypto.randomUUID()`: `postChatHandler` in `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts`, `questionChatHandler` in `apps/web/src/lib/pi/chat-runtime/handlers/question.ts`, and `withAuthorizedChatSessionRequest` in `apps/web/src/lib/pi/chat-runtime/session-request.ts`, which covers abort, fork, and resume. The id is attached with `logger.child({ requestId })`, so every line the turn emits carries it.

It is not echoed in a response header and the browser client does not send one, so you correlate by importing a prompt or a `sessionId` rather than by a request id from the network panel. `handleChatTurn()` also creates its own logger from `params.requestId`, which is why a single turn's lines share an id across handler and runtime.

## Mirror metrics and diagnostics

`mirrorMetrics` in `apps/web/src/lib/db/pi-session-mirror.ts` is a module-scope counter object: `attempts`, `successes`, `failures`, `lastFailureReason`. `syncPiSessionMirrorSafely()` increments it on every attempt and logs a `warn` on non-fatal failure or an `error` on a fail-closed deployment.

The counters reach a human only through `collectDiagnostics()` in `apps/web/src/lib/pi/runtime/diagnostics.ts`, which appends `[Mirror Health] Database synchronization has failed N times. Last error: …` to the diagnostics array. That array ships in the `start` frame of the chat stream and in catalog responses, so it appears in the UI. It is per-isolate and resets on cold start.

`collectDiagnostics()` also gathers, deduplicated: workspace bootstrap warnings; service-level diagnostics and model runtime errors; settings manager errors prefixed with their scope; resource loader diagnostics for skills, prompts, and themes plus extension load errors as `path: error`; and tool drift warnings for a registered tool missing from `CHAT_TOOL_ALLOWLIST` or an allowed non-builtin tool that no extension registered. Tool drift is the diagnostic to watch after changing `.pi/extensions` or `apps/web/src/lib/pi/mode-context-prompts.ts`.

## Circuit breaker

`apps/web/src/lib/pi/circuit-breaker.ts` wraps session creation in an `opossum` breaker with `errorThresholdPercentage: 50`, `resetTimeout: 30_000`, `volumeThreshold: 5`, `timeout: 30_000`, and `name: "session-creation-api"`.

When the breaker opens, `createSessionFallbackError()` returns `Session creation is temporarily unavailable due to repeated failures. Please try again later.` `opossum` emits `open`, `halfOpen`, `close`, and `timeout` events; subscribe and log them if you need a signal, because nothing in the current code persists them. The older `docs/runbooks.md` describes a Bedrock-specific breaker with the same thresholds, so read those incident steps as pattern guidance rather than as a description of this instance's name.

## Sandbox status

`GET /api/sandbox/settings` reports `daytonaApiKeyConfigured`, `sandboxReady`, and `volumeName`. On hosted it calls `readHostedSandboxStatus()` in `apps/web/src/lib/pi/durable/durable-sandbox.ts`, which resolves the user's own key, checks the cached sandbox state with a 4-second timeout, and falls back to a lookup by sandbox name with the same timeout. `sandboxReady: false` with `keyPresent: true` means the key exists but no sandbox is in a `started` state. That call also runs on every hosted turn to build workspace status, so a slow Daytona API adds latency to turn start, bounded by those timeouts.

`loadSandboxRuntimeStatus()` in `apps/web/src/lib/pi/sandbox-runtime-status.ts` is the browser reader; it returns `null` for a non-ok response or a missing `volumeName`, so a broken status call degrades the panel instead of throwing.

## Cloudflare observability

`apps/web/wrangler.jsonc` sets `"observability": { "enabled": true }`, which turns on Cloudflare Workers Logs for the `fleet-pi-web` Worker. That is where pino stdout lands and the only durable log sink in the repository. There is no log drain, no tail worker, and no analytics engine binding, so retention and query are whatever the dashboard provides.

## Product analytics

`apps/web/src/lib/analytics/posthog.ts` initializes `posthog-js` in the browser only when `VITE_PUBLIC_POSTHOG_KEY` is set. Without a key every function is a no-op, which is why local runs and CI behave like a build without analytics. The host defaults to `https://eu.i.posthog.com` and can be overridden with `VITE_PUBLIC_POSTHOG_HOST`. Two events exist: `chat_session_started`, with `prompt_length` and `session_id` when the first prompt of a fresh session is sent, and `conversation_saved`, with `message_count` and `session_id` when an assistant turn completes and the session persists.

`identifyAnalyticsUser()` associates events with a user id, email, and name, and `resetAnalytics()` clears identity on sign-out; both call `initAnalytics()` first, so an unconfigured build never throws. This is a client funnel, not server telemetry, so a dropped browser request leaves no trace.

## What does not exist

State the gaps before proposing work. There is no OpenTelemetry SDK, exporter, or collector anywhere in `apps/web` or `packages`; no `/metrics` endpoint and no Prometheus, StatsD, or Datadog client; no distributed tracing, so a request has a `requestId` but no span tree; no error tracker; no alerting rules, because the CircleCI and GitHub workflows gate deploys rather than watch production; no dashboard definitions, since any dashboard lives in the Cloudflare or Neon console outside version control; and no synthetic uptime check, because `/api/health` exists but nothing scheduled calls it. The gap that most affects debugging is the missing error tracker: an unhandled exception in a Worker request becomes a log line and nothing else.

## When a turn fails

Work outward from the narrowest signal.

1. **Read the terminal frame.** A streamed turn always ends with `done` or `error`. An `error` frame carries `message`, the thrown error's message via `getErrorMessage()`.
2. **Check the HTTP status.** 400 `Missing message` means the prompt was empty after trim. 401 means no session. 403 with `Session belongs to another user` is an ownership refusal. 409 `not-live` means the isolate no longer holds a runtime for that session, expected after a restart. 429 comes from `FLEET_PI_CHAT_START` or the reindex limiter. 503 `Hosted agent runtime is unavailable.` means the `USER_PI_DURABLE` binding was not readable.
3. **Check the `start` frame diagnostics.** `[Tool Drift]`, `[Mirror Health]`, settings scope errors, model runtime errors, and model fallback messages all appear there before the first token.
4. **Check `/api/workspace/health`.** `workspaceAvailable: false` explains a missing-tool or empty-context turn; `projectionStatus: "degraded"` explains empty search and item lists.
5. **Check `/api/sandbox/settings`.** `sandboxReady: false` on a hosted deploy means the Durable Object workspace store is in use, so shell tools are unavailable by design; file tools still work.
6. **Check `/api/chat/models`.** `enabledModels: []` is deny-all, and a hosted turn with no resolvable model returns 400 `Choose a model in Settings.`
7. **Check the logs.** Search Workers Logs for the `sessionId` or a distinctive prompt fragment, then pivot on `requestId`. `chat request received`, `chat stream completed`, and `chat stream error` bracket a turn in `post-chat.ts`.
8. **Check readiness.** If several users fail at once, run `pnpm verify-deployment-readiness` with the owner migration URLs. A missing or rotated secret, a revoked `fleet_pi_app` grant, or a lost `FORCE ROW LEVEL SECURITY` shows up as a named failing check.

Two failure classes are silent by design. A missing, outside-root, or corrupt Pi session file starts a fresh project-scoped session with `sessionReset: true` instead of an error. A mirror or projection failure does not fail a turn, except on Cloudflare where `shouldFailClosedOnFunctionMirrorWrite()` makes a missing durable transcript a hard error.

## Integration points

- The env vars these signals depend on are listed in [Deployment](deployment).
- Request id and error shapes are specified in [API](api).
- The readiness checks that double as production monitoring are in `docs/runbooks/deployment-release-gate.md`.
- The circuit breaker's role in the runtime is described in [Chat runtime](systems--chat-runtime).

## Entry points for modification

| Change | Start here |
| --- | --- |
| Log fields or redaction | `apps/web/src/lib/logger.ts` and the naming rule in `AGENTS.md` |
| A diagnostic source | `collectDiagnostics()` in `apps/web/src/lib/pi/runtime/diagnostics.ts` |
| A health signal | `apps/web/src/routes/api/health.ts` or `apps/web/src/routes/api/workspace/health.ts` |
| A readiness check | `validateDeploymentReadiness()` in `apps/web/src/lib/deployment/readiness.ts` |
| An analytics event | `apps/web/src/lib/analytics/posthog.ts` plus its caller in `apps/web/src/lib/pi/use-pi-chat-messaging.ts` |
| Breaker thresholds | `SESSION_CIRCUIT_BREAKER_OPTIONS` in `apps/web/src/lib/pi/circuit-breaker.ts` |

## Key source files

| File | Role |
| --- | --- |
| `apps/web/src/routes/api/health.ts`, `workspace/health.ts` | Dependency-free liveness and narrowed workspace health |
| `apps/web/src/lib/workspace/bootstrap-agent-workspace.ts` | Full health computation |
| `apps/web/src/lib/logger.ts` | Pino instance, redaction, dev transport, `createRequestLogger` |
| `apps/web/src/lib/deployment/readiness.ts`, `boot-check.ts` | Readiness checks and the cold-start assertion |
| `apps/web/src/lib/pi/runtime/diagnostics.ts` | Diagnostic aggregation and tool drift |
| `apps/web/src/lib/db/pi-session-mirror.ts` | `mirrorMetrics` and mirror failure logging |
| `apps/web/src/lib/pi/circuit-breaker.ts` | Breaker options and fallback error |
| `apps/web/src/lib/pi/durable/durable-sandbox.ts` | Hosted sandbox status with timeouts |
| `apps/web/src/lib/analytics/posthog.ts` | Optional client funnel |
| `apps/web/wrangler.jsonc` | `observability.enabled` |

Related pages: [Deployment](deployment) · [API](api) · [Security](security) · [Chat runtime](systems--chat-runtime) · [Workspace system](systems--workspace-system) · [Debugging](how-to-contribute--debugging)
