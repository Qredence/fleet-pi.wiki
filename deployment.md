# Deployment

Cloudflare Workers is the only production host, and `apps/web` is the only deployable unit: `pnpm-workspace.yaml` lists `apps/web`, `packages/hax-design`, and `packages/pi-protocol`. The `fleet-pi-web` Worker serves the UI, Settings, catalog APIs, workspace APIs, and the outer chat route. A new hosted chat turn executes in the signed-in user's `UserPiDurable` Durable Object, whose SQLite storage is the transcript. Neon provides Managed Auth, `pi_user_settings`, encrypted BYOK rows, and an optional session projection. Daytona provides per-user sandboxes.

Vercel was an earlier target and is no longer supported; `docs/adr/0002-vercel-neon-deployment-trust-zones.md` records the change. A separate Neon Function chat runtime also existed until 2026-10-26 (`9757bf98`); it is gone, and no `functions/` directory remains.

## Runtime topology

```mermaid
graph TD
    Client --> Worker[fleet-pi-web Worker]
    Worker --> UI[TanStack Start UI]
    Worker --> Chat[/api/chat/]
    Worker --> Workspace[/api/workspace/*/]
    Worker --> Catalog[Settings and catalogs]
    Chat --> DO[UserPiDurable per user]
    DO --> DOStore[(DO SQLite transcript)]
    DO --> Daytona[Daytona sandbox]
    Worker --> Auth[Neon Managed Auth]
    Worker --> Mirror[(Neon pi_* projection)]
    DO --> Mirror
    Worker --> Gateway[Neon AI Gateway]
```

The Worker also exports `UserPiDurable` and binds it as `USER_PI_DURABLE`. `apps/web/wrangler.jsonc` declares the binding, SQLite storage, compatibility flags (`nodejs_compat`), and two rate limits:

- `FLEET_PI_SIGN_IN`: 10 per 60 seconds.
- `FLEET_PI_CHAT_START`: 30 per 60 seconds.

The Worker sets `FLEET_PI_DEPLOYMENT=cloudflare` and `NODE_ENV=production`.

## Neon provisioning

`neon.ts` declares the managed services:

- `auth: true` for Neon Managed Auth.
- `preview.aiGateway: true` for the branch-scoped AI Gateway.
- `preview.buckets` with one private proof bucket, `fleet-pi-spike`.
- `dataApi: false`. The Data API stays off.

There is no `preview.functions.chat` entry: the chat Function was retired on 2026-10-26 (`9757bf98`), so `neon deploy` provisions Managed Auth and AI Gateway only.

AI Gateway requires a paid Neon plan and `aws-us-east-2`.

From the repository root:

```zsh
neon link
neon checkout main
pnpm neon:deploy
pnpm auth:migrate
pnpm chat:migrate
pnpm neon:env-pull
```

`pnpm neon:deploy` provisions Managed Auth and AI Gateway only. Run both migrations separately. `pnpm chat:migrate` needs `FLEET_PI_CHAT_MIGRATION_DATABASE_URL`; owner URLs are for migrations only.

The private proof bucket `fleet-pi-spike` is declared under `preview.buckets`. It is not for transcripts or the Daytona workspace. `AGENTS.md` limits Neon Object Storage to that bucket; anything more needs an ADR. The `.neon` branch pin is gitignored.

## Environment variables

### Auth and database

| Variable | Required | Notes |
| --- | --- | --- |
| `NEON_AUTH_BASE_URL` or `NEON_AUTH_URL` | Yes | Managed Auth base |
| `NEON_AUTH_COOKIE_SECRET` | Yes | At least 32 characters |
| `VITE_NEON_AUTH_URL` | Yes | Client proxy target; build-time |
| `NEON_AUTH_JWKS_URL` | Yes | Bearer JWT verification |
| `NEON_AUTH_ISSUER` | Yes | Fail-closed issuer check |
| `FLEET_PI_CHAT_DATABASE_URL` | Yes | Runtime role, normally `fleet_pi_app` |
| `BETTER_AUTH_SECRET` | Yes | BYOK AES-GCM encryption |
| `BETTER_AUTH_URL` | Hosted | Worker origin |
| `BETTER_AUTH_TRUSTED_ORIGINS` | Hosted | Explicit origins |
| `FLEET_PI_AUTH_DATABASE_URL` | Legacy Better Auth | Only when used |

`FLEET_PI_CHAT_DATABASE_URL` must use the non-owner `fleet_pi_app` role. The `pi_*` tables enforce `FORCE ROW LEVEL SECURITY`. Do not put an owner URL in the runtime.

### Models and gateway

| Variable | Required | Notes |
| --- | --- | --- |
| `NEON_AI_GATEWAY_TOKEN` | When Gateway enabled | Platform default models |
| `NEON_AI_GATEWAY_BASE_URL` | When Gateway enabled | Branch Gateway host |
| `OPENAI_CHAT_COMPLETIONS_*` | Local/byok | Env path is ignored for hosted org keys |
| `GEMINI_API_KEY`, `ANTHROPIC_API_KEY`, etc. | Local/BYOK | Scrubbed from the hosted process |

Hosted signed-in users use their own encrypted BYOK rows, or the platform Neon AI Gateway for the `openai-chat-completions` default slot. Org LLM keys never back hosted chat.

### Daytona

| Variable | Required | Notes |
| --- | --- | --- |
| `DAYTONA_API_KEY` | Local only | On Workers, user sandboxes require BYOK |
| `DAYTONA_TARGET`, `DAYTONA_API_URL` | Optional | Endpoint selection |
| `DAYTONA_WEBHOOK_SECRET` | For webhook | Unset means webhook returns 503 |

### Runtime and environment

| Variable | Notes |
| --- | --- |
| `FLEET_PI_RUNTIME_TTL_MS` | Live runtime TTL, default 600000 |
| `FLEET_PI_REPO_ROOT` | Project root override |
| `FLEET_PI_CHAT_RUNTIME_REQUIRE_AUTH=1` | Force auth in local mode |
| `FLEET_PI_DEPLOYMENT_TRUST_ZONE` | `preview` for preview Workers |
| `FLEET_PI_PREVIEW_DATABASE_MARKER` | Must distinguish preview from production |

`VITE_FLEET_PI_CHAT_RUNTIME_URL`, `FLEET_PI_CHAT_RUNTIME_CORS_ORIGINS`, and `FLEET_PI_DURABLE_SPIKE` were removed in the 2026-10-26 retirement (`9757bf98`). Do not reintroduce them; nothing reads them.

## Build and deploy

```zsh
pnpm install --frozen-lockfile
pnpm --filter web build:cloudflare
pnpm verify-deployment-readiness
pnpm --filter web deploy:cloudflare
```

`build:cloudflare` sets `FLEET_PI_TARGET=cloudflare`, which enables the Cloudflare Vite plugin and worker-global-scope shims. The gzip bundle is roughly 6.6 MB, so the account needs the Workers Paid plan (10 MB limit). Local workerd preview uses `pnpm --filter web preview:cloudflare` with secrets in `apps/web/.dev.vars` (gitignored).

The Worker entry is `apps/web/src/server.ts`. It wraps TanStack Start's handler in `runInRequestScope`, which creates Neon pools per request because Workers cannot reuse I/O objects across requests. Hyperdrive is not used.

## Preview deployments

PR previews are opt-in with the `cloudflare-preview` label. `.github/workflows/cloudflare.yml` deploys a Worker Preview named `pr-<number>` using only allowlisted secrets scoped to the Neon branch `preview/pr-<number>`.

The preview guard in `apps/web/scripts/cloudflare/assert-preview-worker-secrets.ts` refuses to upload when:

- The preview `fleet_pi_app` URL is missing.
- The preview URL matches `FLEET_PI_PRODUCTION_CHAT_DATABASE_URL`.
- Auth hostnames do not embed the preview endpoint id.

`.github/workflows/neon_workflow.yml` creates and deletes one Neon branch per same-repo PR. It skips Dependabot and fork PRs because they have no secrets. Branches expire after 14 days and are deleted when the PR closes.

```mermaid
sequenceDiagram
    participant PR as Pull request
    participant Neon as Neon API
    participant CI as Cloudflare workflow
    participant Worker as Preview Worker
    PR->>Neon: create preview/pr-N branch
    Neon-->>PR: connection details
    PR->>CI: label cloudflare-preview
    CI->>Neon: read branch credentials
    CI->>Worker: build + upload allowlisted secrets
    PR->>Worker: manual validation
    PR->>Neon: delete branch on close
```

## CircleCI lane

`.circleci/config.yml` is a second CI provider beside GitHub Actions. It adds deployment tracking and a deliberate rollback path; it does not replace the GitHub gates.

The pipeline mirrors the GitHub Actions gates, then adds two jobs:

- `deploy-readiness` runs on every branch push. It builds the Cloudflare Worker with `pnpm --filter web build:cloudflare` and runs `pnpm verify-deployment-readiness` three times: an env-only production-shaped pass, a preview trust-zone pass, and a migration-probe pass that self-skips when `FLEET_PI_CHAT_MIGRATION_DATABASE_URL` is unset. It needs no credentials.
- `deploy-production` is the approved production redeploy. It sits behind an `approval` job that requires `deploy-readiness` and runs only on `main`. It records the deployment in the CircleCI Deploys UI: `circleci run release plan` opens a PENDING record, `circleci run release update ... --status=RUNNING` marks the start, and the job finishes with `SUCCESS`, `FAILED`, or, via `cancel-deploy-marker`, `CANCELED`. It requires the `fleet-pi-deploy` context and uses `serial-group: fleet-pi-production-deploy`.

The split is deliberate. `.github/workflows/cloudflare.yml` keeps auto-deploying `main` on every push; the CircleCI lane never runs unattended, so it cannot race that deploy. `deploy-readiness` runs without `requires` on `test` because the readiness job re-runs most gates itself and gating it would put the whole web suite on the critical path.

The CircleCI images use `cimg/node:24.22.2` and install pnpm 11.1.3 by hand. There are no orbs: corepack and the Node orb conflict with pnpm 11.

**Caveat on approval:** the branch a pipeline runs on is fixed when the pipeline starts. Approving later redeploys the commit that triggered the pipeline, which may not be the current `HEAD` of `main` if other work merged in between. Check `CIRCLE_SHA1` in the approval request before approving a release.

### Rollback

`.circleci/rollback.yml` is trigger-less and runs only by hand:

```zsh
circleci pipeline run --project circleci/SomxVLJYMpo86z6XUrZBUq/<project-id> \
  --definition-id <rollback-definition-id> \
  --branch main \
  --parameters target_version=<cloudflare-worker-version-id> \
  --parameters reason="why" \
  --json
```

The `--definition-id` is required because the pipeline has no trigger to name it. List candidates with `pnpm --filter web exec wrangler deployments list --name fleet-pi-web`. The job validates that `target_version` is non-empty, then runs `wrangler rollback <version> --name fleet-pi-web --message "rollback: <reason>" --yes`.

## Release gate

`pnpm verify-deployment-readiness` checks:

- Required hosted env vars.
- Preview trust-zone markers and a distinct preview database marker.
- Optional owner-connection probes when migration URLs are set.
- Data API privilege posture: `authenticated` and `anonymous` must not hold grants on `pi_*`.

The CI `cloudflare-release-gate` job runs the Cloudflare build and readiness checks for production-shaped and preview-shaped environments. See `docs/runbooks/deployment-release-gate.md` for the operator checklist.

Before promotion:

1. Run `pnpm auth:migrate`.
2. Run `pnpm chat:migrate`.
3. Run readiness with owner URLs.
4. Deploy with `pnpm --filter web deploy:cloudflare`.
5. Record the latest Neon recovery point from the backup runbook.

## Operational limits

- **Workers global scope:** no timers or random values at module load. Known dependency fixes are in `apps/web/scripts/cloudflare/worker-global-scope-shims.ts`; application timers are lazy.
- **Database connections:** the Worker opens one per-request pool with a ceiling of 5 connections. A chat turn normally holds 1. See `docs/runbooks/worker-postgres-connections.md`.
- **Runtime capacity:** 50 live Pi runtimes per isolate, 600-second default TTL.
- **Filesystem:** Workers have no durable local filesystem. Workspace projection and npm package installs degrade; tools run in Daytona.
- **Sandbox keys:** org `DAYTONA_API_KEY` never backs user sandboxes on Workers. Users add their own key in Settings.

## CI workflows

| Workflow | Trigger | Purpose |
| --- | --- | --- |
| `.github/workflows/ci.yml` | PR and `main` | Lint, format check, ESLint/Prettier guard, typecheck, tests, build, E2E smoke, syncpack, knip, jscpd, tech-debt, OpenAPI and OpenUI signature drift checks, release gate |
| `.github/workflows/e2e.yml` | Weekly, manual, or `e2e:full` label | Full Playwright suite |
| `.github/workflows/cloudflare.yml` | `main` push, labeled PR, manual | Deploy production or preview Worker |
| `.github/workflows/neon_workflow.yml` | PR open/sync/close | Create, diff, and delete Neon preview branch |
| `.github/workflows/release.yml` | `v*` tag | Release checks and notes |
| `.github/workflows/qa.yml` | Manual | QA automation |
| `.circleci/config.yml` | Branch push | Mirror of the GitHub gates plus `deploy-readiness` and the approval-gated `deploy-production` |
| `.circleci/rollback.yml` | Manual only | `wrangler rollback` to a named Worker version |
| `.circleci/info.yml` | n/a | Pipeline metadata |

## Related pages

- [Security](security)
- [Durable hosting](apps--web--durable-hosting)
- [Auth and tenancy](systems--auth-and-tenancy)
- [Configuration reference](reference--configuration)
- [Migration context](background--migration-context)
