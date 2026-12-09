# Deployment

Active contributors: Zachary Bensalem

Production is a single Cloudflare Worker named `fleet-pi-web`, backed by Neon Postgres, Neon Managed Auth, and optional per-user Daytona sandboxes. GitHub Actions runs validation and preview deploys; CircleCI owns the production deploy.

## Purpose

Explain what gets deployed, which secrets it needs, how readiness is checked, and which pipeline may touch production. The operator procedure lives in `docs/runbooks/deployment-release-gate.md`.

## Deployment topology

```mermaid
graph TB
    Dev["Developer push"] --> GHA["GitHub Actions ci.yml"]
    Dev --> Circle["CircleCI config.yml"]
    GHA --> Prev["cloudflare.yml preview Worker"]
    GHA --> NeonPrev["neon_workflow.yml preview branch"]
    Circle --> Ready["deploy-readiness"]
    Ready --> Prod["deploy-production"]
    Prod --> Worker["fleet-pi-web Worker"]
    Worker --> DO["UserPiDurable DO"]
    Worker --> PG[("Neon Postgres")]
    Worker --> Auth["Neon Managed Auth"]
    Worker --> GW["Neon AI Gateway"]
    DO --> Daytona["Daytona sandbox"]
    Roll["rollback.yml"] --> Worker
```

## Worker configuration

`apps/web/wrangler.jsonc` declares the Worker name `fleet-pi-web`, entry `./src/server.ts`, `compatibility_date` `2026-10-09`, the `nodejs_compat` flag, `observability.enabled: true`, and the `USER_PI_DURABLE` binding to class `UserPiDurable` with `storage: "sqlite"`. Two named rate limits are declared there: `FLEET_PI_SIGN_IN` (namespace `1001`, 10 per 60 s) and `FLEET_PI_CHAT_START` (namespace `1002`, 30 per 60 s). `vars` sets `FLEET_PI_DEPLOYMENT=cloudflare` and `NODE_ENV=production`, and `previews.vars` adds `FLEET_PI_DEPLOYMENT_TRUST_ZONE=preview` on the same DO binding.

`FLEET_PI_DEPLOYMENT=cloudflare` is the switch that makes `isHostedDeployment()` and `isCloudflareDeployment()` true in `apps/web/src/lib/deployment/environment.ts`. Auth required, Durable Object transcripts, Postgres-backed settings, the Durable workspace store, and the Neon AI Gateway all key off it. `FLEET_PI_TARGET=cloudflare` enables the Cloudflare plugin in `vite.config.ts`; the `build:cloudflare`, `preview:cloudflare`, and `deploy:cloudflare` scripts live in `apps/web/package.json`.

`apps/web/src/server.ts` is the entry. Before TanStack Start sees a request it calls `enforceNamedEdgeRateLimit({ request, env })` from `apps/web/src/lib/deployment/edge-rate-limit.ts`, which answers 429 when a binding refuses, then `runInRequestScope()` from `apps/web/src/lib/runtime/request-scope.ts`, which opens an `AsyncLocalStorage` map and stores `env` through `bindWorkerEnv(env)`.

That scope exists because Workers forbid sharing I/O objects across requests: a module-scope Neon `Pool` created for one request hangs or throws on the next. `requestScoped(key, create)` hands out one instance per request, `readBoundWorkerEnv()` reaches `USER_PI_DURABLE` without importing `cloudflare:workers` types, and `runInRequestScope()` is a no-op off Workers. `readDurableNamespace()` in `apps/web/src/lib/pi/durable/durable-namespace.ts` returns `undefined` when the binding is absent, which is why a hosted path can answer 503 `Hosted agent runtime is unavailable.`

## Neon infrastructure as code

`neon.ts` at the repo root uses `defineConfig` from `@neon/config/v1`: `auth: true`, `dataApi: false`, `preview.aiGateway: true`, `preview.buckets` limited to `{ "fleet-pi-spike": {} }`, and `main` protected while other branches get `parent: "main"` and `ttl: "7d"`.

The linked project is `fleet-pi-pg18`. `.github/workflows/neon_workflow.yml` creates `preview/pr-<number>` for same-repo PRs, parents it on `main`, sets `expires_at` 14 days ahead, and deletes it when the PR closes. The 7-day `ttl` and the 14-day `expires_at` are separate declarations; know which applies before relying on an expiry.

AI Gateway needs a paid Neon plan and `aws-us-east-2`. The `fleet-pi-spike` bucket is a proof script only, not storage for transcripts or the workspace. `pnpm neon:deploy` provisions Managed Auth and the gateway, `pnpm auth:migrate` and `pnpm chat:migrate` apply schema, and `pnpm neon:env-pull` writes the `NEON_*` values to `.env.local`.

## Environment and secrets

Required runtime values, checked by `apps/web/src/lib/deployment/readiness.ts`:

| Secret | Purpose |
| --- | --- |
| `FLEET_PI_CHAT_DATABASE_URL` | Pooled `fleet_pi_app` URL for the `pi_*` mirror, settings, and ownership |
| `NEON_AUTH_BASE_URL` or `NEON_AUTH_URL` | Managed Auth base URL |
| `NEON_AUTH_JWKS_URL`, `NEON_AUTH_ISSUER` | JWKS endpoint (HTTPS only) and pinned issuer |
| `NEON_AUTH_COOKIE_SECRET` | Cookie gate, at least 32 characters |
| `BETTER_AUTH_SECRET` | BYOK AES-GCM key material and cookie-secret fallback |
| `BETTER_AUTH_URL`, `BETTER_AUTH_TRUSTED_ORIGINS` | Worker origin and origin allowlist |
| `NEON_AI_GATEWAY_TOKEN`, `NEON_AI_GATEWAY_BASE_URL` | Gateway credential and `*.neon.tech` host |
| `VITE_NEON_AUTH_URL` | Build-time client switch for Managed Auth |

`VITE_NEON_AUTH_URL` is compiled in by Vite, not read at runtime. It is the only switch that turns Managed Auth on in the browser; a build without it ships an app that silently falls back to local anonymous auth. `deploy-production` fails fast when it is missing or looks like `ci.example`, `localhost`, or `127.0.0.1`.

Optional names: `VITE_PUBLIC_POSTHOG_KEY`, `VITE_PUBLIC_POSTHOG_HOST`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `FLEET_PI_APP_ROLE`, the three `DAYTONA_*` values, `FLEET_PI_REPOSITORY_URL`, and `LOG_LEVEL`. `FLEET_PI_APP_ROLE` renames the runtime role while migration SQL still says `fleet_pi_app`; `withAppRole()` in `apps/web/src/lib/db/app-role.ts` rewrites the literals. The two `*_MIGRATION_DATABASE_URL` owner strings are for `pnpm chat:migrate`, `pnpm auth:migrate`, and the readiness probes, and must never be Worker runtime secrets.

Preview Workers get an allowlist enforced by `apps/web/src/lib/deployment/preview-worker-isolation.ts` with exactly 14 names. `buildPreviewWorkerSecrets()` validates them before upload: the preview database must differ from production in host, database, and role, the auth base URL must differ from production and match the preview Postgres endpoint, and both secrets must be at least 32 characters. `assertPreviewSecretAllowlist()` runs after upload and fails on an extra secret, so no production `DAYTONA_*` or org `OPENAI_*` leaks into a preview.

## Migrations

Two forward-only paths, both logged in a ledger table. `pnpm chat:migrate` (`apps/web/scripts/chat-migrate.ts`) applies the `pi_*` schema, RLS strictness, ownership, tombstones, provider auth, user settings, and Data API revokes, then reconciles `fleet_pi_app` grants. `pnpm auth:migrate` (`scripts/auth-migrate.sh` plus `apps/web/scripts/auth-post-migrate.ts`) applies the Better Auth schema, disables RLS on legacy auth tables, grants `fleet_pi_app` DML, and drops legacy `public` auth tables once `neon_auth` exists.

Migration IDs live in `apps/web/src/lib/db/chat-migrations.ts` and are asserted through `CHAT_MIGRATION_IDS`. A migration missing from the ledger fails readiness with `Missing chat migration <id>; run pnpm chat:migrate.` Maintenance: `pnpm chat:purge` applies the 90-day TTL, `pnpm chat:maintain` was retired (`NEON-011`), `pnpm remap-auth-user-ids` remaps ownership after an auth cutover, and `pnpm quarantine-orphan-sessions` parks ownerless rows until `--purge` is approved.

## Readiness

`pnpm verify-deployment-readiness` runs `apps/web/scripts/verify-deployment-readiness.ts`, which assembles a `DeploymentReadinessInput` and calls `validateDeploymentReadiness()`. The families, in order, are trust zone (where `local` short-circuits with one pass), Managed Auth env, legacy env, origins, preview contract, gateway, migrations, database posture, and the auth post-migrate artifact.

Database posture is the largest: auth tables without RLS, `pi_sessions` RLS with `FORCE ROW LEVEL SECURITY`, a tombstone-aware ownership probe, a runtime role that does not bypass RLS, and Data API roles without `pi_*` grants or probe `EXECUTE`. The script adds what the validator cannot see: a live role probe on `FLEET_PI_CHAT_DATABASE_URL` (`chatRuntimeBypassesRls`) and an RLS smoke test needing both the runtime and migration URLs. Both skip themselves for the synthetic CI hostnames `ci-chat` and `preview-neon-host`.

`assertDeploymentReadyOnBoot()` in `apps/web/src/lib/deployment/boot-check.ts` calls the same validator at hosted cold start, but only when `isCloudflareDeployment()` and `globalThis.caches` exist; a missing secret throws during Better Auth initialization, before any auth route can serve. `resolveDeploymentTrustZone()` in `apps/web/src/lib/deployment/trust-zone.ts` maps Cloudflare plus `FLEET_PI_DEPLOYMENT_TRUST_ZONE=preview` to `cloudflare-preview`, otherwise `cloudflare-production`, and everything else to `local`. That file also decides fail-closed behavior: `shouldFailClosedOnMirrorError()` is true on Cloudflare, with a Neon Auth URL, or with `FLEET_PI_CHAT_RUNTIME_REQUIRE_AUTH=1`, while `shouldFailClosedOnFunctionMirrorWrite()` is Cloudflare only, where no durable JSONL exists.

## Pipelines

| Workflow | Trigger | What it does |
| --- | --- | --- |
| `.github/workflows/ci.yml` | PR and `main` push | Lint, typecheck, test, build, `knip`, `jscpd`, tech-debt, agents-md validation, e2e smoke, `cloudflare-release-gate` |
| `.github/workflows/cloudflare.yml` | PR labelled `cloudflare-preview`, same-repo, non-Dependabot | Build, validate isolation, `wrangler preview --name pr-<n>`, upload allowlisted secrets, audit the allowlist |
| `.github/workflows/e2e.yml`, `qa.yml` | `workflow_dispatch`, weekly cron, or PR label `e2e:full` | Full Playwright suite; `qa.yml` runs the `qa` skill through a pinned Droid CLI |
| `.github/workflows/neon_workflow.yml` | PR open, reopen, synchronize, close | Create, migrate, schema-diff, delete the `preview/pr-<n>` branch |
| `.github/workflows/release.yml` | Tag push `v*` | Full gate, then a generated-changelog GitHub Release |

`cloudflare-release-gate` builds the Worker and runs readiness twice, with production-shaped and preview-shaped placeholders, and a third time with `FLEET_PI_READINESS_REQUIRE_MIGRATION_PROBES=1` when a migration URL is configured. `apps/web/src/lib/deployment/__tests__/worker-bundle-guards.test.ts` protects what the gate assumes: `neon.ts` must never contain `dataApi: true` or Object Storage keys beyond `fleet-pi-spike`, `wrangler.jsonc` must not gain `r2_buckets`, and `apps/web/src/lib/db/chat-migrations.ts` must not value-import `chat-postgres-data-api-auth`.

`.circleci/config.yml` mirrors those gates and owns the deploy. `lint`, `typecheck`, `syncpack`, `knip`, `jscpd`, `build`, and `test` repeat per push, and `validate-agents-md` re-runs every backticked `pnpm` command in `AGENTS.md`. `deploy-readiness` builds the Worker and repeats the three readiness invocations without credentials. `deploy-production` runs on `main` only, after `deploy-readiness`: it verifies `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`, and `VITE_NEON_AUTH_URL`, opens a CircleCI deployment record, builds, runs `wrangler deploy` from `apps/web`, and closes the record SUCCESS or FAILED. `cancel-deploy-marker` marks a canceled deploy.

`deploy-production` uses `serial-group: fleet-pi-production-deploy` so two pushes cannot overlap. There is no approval gate; `deploy-readiness` is the safety check and it has already run. The job needs the `fleet-pi-deploy` context. `.circleci/rollback.yml` is trigger-less and started by hand with `target_version` and `reason`; it runs `wrangler rollback <version> --name fleet-pi-web --yes`. List candidates with `pnpm --filter web exec wrangler deployments list --name fleet-pi-web`. The split exists so exactly one pipeline owns the `fleet-pi-web` script.

## Runbooks

`docs/runbooks/deployment-release-gate.md` covers the promotion gate, CircleCI procedure, and rollback. `docs/runbooks/worker-postgres-connections.md` records the per-request Postgres budget: pool `max: 5`, idle 30 s, connect timeout 5 s, one connection per turn. `docs/runbooks/db-role-rotation.md` covers rotating `fleet_pi_app` without downtime, and `docs/runbooks/neon-backup-recovery.md` covers the snapshot schedule, RPO and RTO, and restore for `main`.

The Worker gzip bundle is about 6.6 MB, so the account needs the Workers Paid plan (10 MB limit). Neon Auth needs the `workers.dev` origin on the project's trusted domains or sign-in from the Worker is rejected.

## Integration points

- Secrets and config are also indexed in `docs/wiki/deployment.md`; this page restates the ones the code reads.
- Trust zones and fail-closed behavior are expanded in [Security](security); logs and request ids in [Monitoring](how-to-monitor).
- The hosted runtime the Durable Object serves is documented in [Durable agent runtime](systems--durable-agent-runtime).

## Entry points for modification

| Change | Start here |
| --- | --- |
| A Worker binding or var | `apps/web/wrangler.jsonc`, then `apps/web/src/lib/runtime/request-scope.ts` |
| A required env var | `apps/web/src/lib/deployment/readiness.ts`, then both CI placeholder sets |
| A preview secret | `apps/web/src/lib/deployment/preview-worker-isolation.ts` and `.github/workflows/cloudflare.yml` |
| The production deploy | `.circleci/config.yml` `deploy-production` |
| A migration | `apps/web/src/lib/db/chat-migrations.ts` plus a `chat-postgres-*.ts` module |

## Key source files

| File | Role |
| --- | --- |
| `apps/web/wrangler.jsonc` | Worker name, DO binding, rate limits, vars, previews |
| `apps/web/src/server.ts` | Worker entry: rate limit, request scope, handler |
| `apps/web/src/lib/runtime/request-scope.ts` | Per-request `AsyncLocalStorage` scope and bound env |
| `apps/web/src/lib/deployment/readiness.ts` | Every readiness check |
| `apps/web/src/lib/deployment/trust-zone.ts` | Trust zone resolution and fail-closed policy |
| `apps/web/src/lib/deployment/preview-worker-isolation.ts` | Preview secret allowlist and isolation assertions |
| `apps/web/scripts/verify-deployment-readiness.ts` | CLI checks plus live probes |
| `neon.ts` | Neon IaC: auth, dataApi off, gateway, bucket, branch TTL |
| `.github/workflows/ci.yml`, `cloudflare.yml`, `neon_workflow.yml` | Release gate, preview Worker, preview branch lifecycle |
| `.circleci/config.yml` | Validation parity and the production deploy |

Related pages: [API](api) · [Security](security) · [Monitoring](how-to-monitor) · [Durable agent runtime](systems--durable-agent-runtime) · [Auth and tenancy](systems--auth-and-tenancy) · [Tooling](how-to-contribute--tooling) · [Configuration](reference--configuration)
