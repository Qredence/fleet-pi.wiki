# Configuration

Active contributors: Zachary Bensalem

Fleet Pi reads configuration from six surfaces.

| Surface | File | Scope |
| --- | --- | --- |
| Environment | `.env.example` (template), `.env` and `.env.local` (local), `wrangler secret` (hosted) | Credentials and flags |
| Worker manifest | `apps/web/wrangler.jsonc` | Bindings, rate limits, vars, previews |
| Neon IaC | `neon.ts` | Managed Auth, AI Gateway, branches, proof bucket |
| Build tasks | `turbo.json`, both `vite.config.ts` files | Task graph, bundler, static analysis |
| Application settings | `.pi/settings.json` (local), `pi_user_settings.settings` (hosted) | Providers, models, resources |
| Agent policy | `templates/agent-workspace/system/*.md`, `manifest.json` | Agent behavior inside a workspace |

```mermaid
graph TD
    ENV["/.env.example + .env.local"] --> VITE["apps/web/vite.config.ts"]
    VITE --> RT["Runtime env on Workers"]
    WR["wrangler.jsonc<br/>vars + secrets"] --> RT
    NEON["neon.ts<br/>auth + gateway"] --> WR
    RT --> PI[".pi/settings.json<br/>local only"]
    RT --> US["pi_user_settings<br/>hosted"]
    PI --> MERGE["fleet-default-project-settings.ts"]
    US --> MERGE
    MERGE --> CAT["Pi ModelRegistry + catalogs"]
    CFG["root vite.config.ts<br/>Oxfmt + Oxlint"] --> CI["pnpm typecheck / lint / test"]
    TPL["templates/agent-workspace<br/>system/*.md"] --> POL["mutation-tier.ts"]
```

## Environment variables

`apps/web/vite.config.ts` loads the root `.env`, then `.env.local` with `override` enabled. Both are gitignored; `.env.example` is the only tracked copy. `FLEET_PI_VALIDATION_PRESERVE_ENV=1` stops `.env.local` re-injecting values a validation run pinned empty.

### Model providers

| Variable | Host | Purpose | Default |
| --- | --- | --- | --- |
| `GEMINI_API_KEY`, `OPENAI_API_KEY` | Local | Pi's `google` and `openai` providers; OpenAI always uses `https://api.openai.com/v1` | unset |
| `OPENAI_CHAT_COMPLETIONS_API_KEY`, `_BASE_URL`, `_MODEL` | Local | OCC; all three required, HTTPS except on localhost | unset |
| `AWS_REGION`, `AWS_PROFILE`, `AWS_BEARER_TOKEN_BEDROCK` | Local | Bedrock region, profile, or bearer auth | `us-east-1` |
| `NEON_AI_GATEWAY_TOKEN`, `_BASE_URL` | Hosted | Platform inference for signed-in users without OCC BYOK | unset |

On Workers, `captureAndScrubNeonAiGatewayEnv()` keeps the gateway pair in memory and every name in `PROVIDER_ENV_SCRUB_VAR_NAMES` is deleted from `process.env` before tools run, so org keys are unreachable from a shell.

### Runtime, auth, Postgres, Daytona

| Variable | Purpose | Default |
| --- | --- | --- |
| `PI_AGENT_DIR`, `FLEET_PI_RUNTIME_TTL_MS`, `LOG_LEVEL`, `FLEET_PI_REPO_ROOT` | Pi resource directory; `AgentSessionRuntime` retention; pino level; project root | Pi default, `600000`, `info`, nearest `pnpm-workspace.yaml` ancestor |
| `BETTER_AUTH_SECRET` | BYOK encryption key material (AES-256-GCM) | unset; required for provider storage |
| `BETTER_AUTH_URL`, `BETTER_AUTH_TRUSTED_ORIGINS` | OAuth callback origin; CSRF allowlist | `http://localhost:3000`; derived, required on preview |
| `FLEET_PI_AUTH_DATABASE_URL`, `_MIGRATION_DATABASE_URL`, `AUTH_DATABASE_PATH`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Postgres auth store (app role), owner URL for `pnpm auth:migrate`, local SQLite file, OAuth login (hidden when absent) | unset; `<repo>/.fleet/auth.sqlite` |
| `NEON_AUTH_BASE_URL` (or `NEON_AUTH_URL`), `VITE_NEON_AUTH_URL` | Enables Managed Auth; the `VITE_` form is the only client signal | unset |
| `NEON_AUTH_JWKS_URL` (or `NEON_AUTH_JWKS`), `NEON_AUTH_ISSUER`, `NEON_AUTH_AUDIENCE`, `NEON_AUTH_COOKIE_SECRET` | JWT keys, issuer, optional audience (verification fails closed), cookie gate at 32+ characters | unset; cookie falls back to `BETTER_AUTH_SECRET` |
| `FLEET_PI_CHAT_RUNTIME_REQUIRE_AUTH` | Forces auth on chat routes with no other markers | unset |
| `FLEET_PI_CHAT_DATABASE_URL`, `_MIGRATION_DATABASE_URL`, `FLEET_PI_APP_ROLE` | Runtime connection (non-owner app role); owner URL for `pnpm chat:migrate`; role the migration grants to | unset, unset, `fleet_pi_app` |

| `DAYTONA_API_KEY`, `DAYTONA_API_URL`, `DAYTONA_TARGET`, `DAYTONA_WEBHOOK_SECRET`, `ORG_DAYTONA_API_KEY` | Local-development sandbox only; the secret gates webhook cache mutations; the org key is ignored for user sandboxes | SDK default; org key never set |
| `FLEET_PI_REPOSITORY_URL` | HTTPS repo the seed template is sparse-cloned from | `https://github.com/Qredence/fleet-pi.git` |

Two rules bite. `FLEET_PI_APP_ROLE` must match `[a-z_][a-z0-9_]{0,62}` and not start with `pg_`; `assertSafeAppRole` in `apps/web/src/lib/db/app-role.ts` throws otherwise. `resolveRepositoryUrl` rejects non-HTTPS URLs.

### Deployment markers and analytics

| Variable | Purpose | Default |
| --- | --- | --- |
| `FLEET_PI_DEPLOYMENT`, `NEON_BRANCH` | `cloudflare` selects the hosted runtime and settings store; branch marker forcing non-dev log formatting | unset means local |
| `FLEET_PI_DEPLOYMENT_TRUST_ZONE` | `preview` marks a preview Worker | `cloudflare-production` when `FLEET_PI_DEPLOYMENT` is `cloudflare` |
| `FLEET_PI_TARGET` | Build target for `turbo.json` and `apps/web/vite.config.ts` | unset; `build:cloudflare` sets it |
| `FLEET_PI_PREVIEW_DATABASE_MARKER`, `FLEET_PI_PRODUCTION_DATABASE_MARKER` | Identity strings that must (preview) or must not (production) appear in URLs | `preview-neon`, `prod-neon` |
| `FLEET_PI_PRODUCTION_CHAT_DATABASE_URL`, `_AUTH_DATABASE_URL`, `_NEON_AUTH_BASE_URL` | Production values a preview must not match | required for previews |
| `VITE_APP_ORIGIN` | SSR fallback with no request origin | unset |
| `VITE_PUBLIC_POSTHOG_KEY`, `VITE_PUBLIC_POSTHOG_HOST` | Client funnel capture; no-op without the key | unset; `https://eu.i.posthog.com` |

The unset default on `FLEET_PI_DEPLOYMENT_TRUST_ZONE` is why a misconfigured preview behaves as production: `resolveDeploymentTrustZone()` returns `cloudflare-production` unless the value is exactly `preview`. `VITE_NEON_AUTH_URL` compiles in at build time, so `deploy-production` in `.circleci/config.yml` fails when it is missing or placeholder-like.

## Worker manifest

`apps/web/wrangler.jsonc` names the Worker `fleet-pi-web`, sets compatibility date `2026-10-09` with `nodejs_compat`, and points `main` at `./src/server.ts`. It binds `USER_PI_DURABLE` to the `UserPiDurable` class exported with `type: durable-object` and `storage: sqlite`, and sets two rate limits: `FLEET_PI_SIGN_IN` at 10 per 60 seconds (namespace `1001`) and `FLEET_PI_CHAT_START` at 30 per 60 seconds (`1002`). Vars are `FLEET_PI_DEPLOYMENT=cloudflare` and `NODE_ENV=production`. The `previews` block repeats both, adds `FLEET_PI_DEPLOYMENT_TRUST_ZONE=preview`, and repeats the binding because the spike route reads it.

Secrets go through `wrangler secret`. Preview Workers receive only `PREVIEW_WORKER_SECRET_ALLOWLIST` from `apps/web/src/lib/deployment/preview-worker-isolation.ts`: both database URLs, both markers, four `NEON_AUTH_*`, three `BETTER_AUTH_*`, `VITE_NEON_AUTH_URL`, and two `NEON_AI_GATEWAY_*` values.

## `neon.ts`

Five settings carry the infrastructure contract. `auth: true` provisions Managed Auth. `dataApi: false` keeps the Data API off, and the release gate fails if that flips. `preview.aiGateway: true` injects the `NEON_AI_GATEWAY_*` values on deploy. `preview.buckets` holds one private bucket, `fleet-pi-spike`, a proof only and not for transcripts or the workspace. `branch` protects `main` and gives every other branch `parent: main` and `ttl: "7d"`.

The gateway registers two curated model ids, `qwen35-122b-a10b` (default) and `gpt-oss-120b`, and requires a paid Neon plan in `aws-us-east-2`.

## Task graph

`turbo.json` defines six cached tasks and one persistent one. `build` depends on `^build`, takes `$TURBO_DEFAULT$` and `.env*` as inputs, uses `FLEET_PI_TARGET`, and emits `dist/**`. `lint`, `format`, `typecheck`, and `test` depend on their own `^` form; `e2e` on `^build`; `dev` is uncached and persistent. `globalEnv` is `["FLEET_PI_TARGET"]`.

## Static analysis

Both tools are configured only in the root `vite.config.ts`, whose header states why: a `fmt` or `lint` block in a nested `vite.config.ts` replaces the root block rather than merging.

| Oxfmt | Value |
| --- | --- |
| Shape | `printWidth` 80, `semi` false, `trailingComma` `es5`, `singleQuote` false, `endOfLine` `lf`, `tabWidth` 2 |
| Tailwind, packages, imports | `sortTailwindcss` against `packages/hax-design/src/styles/globals.css` with `cn` and `cva`; `sortPackageJson` false; `sortImports` in seven groups with internal patterns `@workspace/`, `~/`, `@/`, `#` |
| `ignorePatterns` | build output, `routeTree.gen.ts`, `openui-signatures.ts`, `pnpm-lock.yaml`, `agent-workspace/**`, `docs/**`, `.pi/settings.json`, the `.pi` resource trees, `.pi/extensions/vendor/**` |

| Oxlint | Value |
| --- | --- |
| Categories, plugins | `correctness: error`, `suspicious: warn`; `typescript`, `import`, `unicorn`, `react`, `oxc` |
| Options, size rules | `typeAware: true`, `typeCheck: false`; `complexity` 85, `max-lines` 1200, `max-lines-per-function` 460 |
| Rules, overrides | Ported `unicorn/prefer-node-protocol`, `typescript/no-unnecessary-condition`; advisory `react/set-state-in-effect`, `react/refs`, `react-hooks/exhaustive-deps`. `apps/web` may not import `@/components/*`; `hax-design` may not import `@workspace/hax-design/*`; tests drop `unbound-method` and `no-unsafe-type-assertion`; `agent-elements` drops `no-unnecessary-condition`; `.pi/extensions` drops `no-console` |

## pnpm workspace

`pnpm-workspace.yaml` lists the three workspaces, then carries three policy blocks. `overrides` holds security and compatibility floors, each annotated with its introducing commit and `Review 2027-01-16`. `allowBuilds` names the only packages permitted to run install scripts: `@google/genai`, `better-sqlite3`, `esbuild`, `koffi`, `msw`, `protobufjs`, `unrs-resolver`, `workerd`; `@openuidev/lang-core` and `core-js` are `false`. `minimumReleaseAgeExclude` waives pnpm 11's 24-hour guard for trusted, high-churn publishers, without which a Dependabot PR pinning a version published hours ago fails with `ERR_PNPM_MINIMUM_RELEASE_AGE_VIOLATION`.

[Dependencies](reference--dependencies) lists every override and the reason recorded for it.

## `.pi/settings.json`

The Pi compatibility bridge, gitignored at `.gitignore` line 79 and untracked in `72c17520`.

- **Location and contents.** `.pi/settings.json` at the project root, resolved by `projectSettingsPath` in `apps/web/src/lib/pi/runtime/project-settings-file.ts`. It holds overrides only: `defaultProvider`, `defaultModel`, `defaultThinkingLevel`, `enabledModels`, and the `skills`, `prompts`, `extensions`, `packages`, and `codemode` entries.
- **Merge order.** Fleet base from `apps/web/src/lib/pi/runtime/fleet-default-project-settings.ts`, then persisted overrides from `pi_user_settings` when `usesDatabaseBackedProjectSettings()` is true, otherwise from this file.
- **Never commit** `defaultProvider`, `defaultModel`, or `enabledModels`; `apps/web/src/lib/pi/__tests__/resource-expectations.test.ts` fails if the file is tracked.
- **Portability.** `sanitizePortableResourcePaths` drops `/Users/`, `/home/`, and Windows drive paths; a hosted settings row cannot reference a machine path.

The Fleet base record ships no provider and no model. It carries four packages (`npm:pi-autoresearch`, `npm:pi-skill-palette`, `npm:pi-autocontext`, `npm:pi-web-access`), three workspace resource directories, `defaultThinkingLevel: "high"`, and `enableSkillCommands: true`. On Workers, `omitRemoteInstallPackages` hides `npm:`, `git:`, and `github:` sources from the loader view only; Pi would otherwise spawn a package manager that cannot exist there.

## Per-user settings keys

Hosted settings persist as JSONB in `pi_user_settings.settings`, typed as `ChatPiSettings` in `packages/pi-protocol/src/chat-protocol.ts`.

| Key | Type | Meaning |
| --- | --- | --- |
| `compaction` | `{ enabled, reserveTokens, keepRecentTokens, backgroundTokens? }` | Compaction; `backgroundTokens: 0` disables |
| `defaultModel`, `defaultProvider`, `defaultThinkingLevel` | `string`, `ChatThinkingLevel` | Model, provider, `off` through `max` |
| `enabledModels` | `string[]` | Absent allows all; `[]` denies all; `["/*"]` allows all |
| `extensions`, `prompts`, `skills`, `themes`, `packages` | `string[]`, `ChatPackageSource[]` | Resource paths, `npm:` sources, Pi packages |
| `enableSkillCommands`, `followUpMode`, `steeringMode`, `transport`, `retry`, `codemode`, `mcpServers` | `boolean`, `"all"`/`"one-at-a-time"`, `"auto"`/`"sse"`/`"websocket"`, retry policy, `{ enabled, inlineBudget? }`, `{ name, url, headers? }[]` | Slash commands, queues, transport, retry, hosted code mode, HTTPS-only MCP (stdio rejected) |

`ChatPiSettingsUpdate` is the partial write shape. `enabledModels: null` clears the key rather than storing an empty array, keeping allow-all representable.

## Seed template policy files

`templates/agent-workspace/manifest.json` declares ten sections and four policies. Six files under `templates/agent-workspace/system/` carry the rules.

| File | Enforces |
| --- | --- |
| `identity.md` | One user's coding agent; visible work over hidden state |
| `behavior.md` | Read before editing, reversible changes, nothing durable in `scratch/` |
| `constraints.md` | Scope limits, secret handling, generated files, modes |
| `workspace-policy.md` | Mutation tiers and the 7-day `scratch/` sweep |
| `tool-policy.md` | Read before write, narrowest tool, summaries over raw logs |
| `self-improvement-policy.md` | Four questions every self-modification answers |


`apps/web/src/lib/pi/mutation-tier.ts` enforces the tiers: `scratch/`, `artifacts/traces/`, `artifacts/reports/`, and `memory/daily/` are free; `memory/summaries/`, `memory/project/`, `memory/research/`, `plans/`, `skills/`, `pi/skills/`, and `pi/prompts/` need a rationale; `system/` and `evals/` are protected.

## Related pages

- [Data models](reference--data-models) for the tables settings and providers live in.
- [Dependencies](reference--dependencies) for versions of the packages named here.
- [Deployment](deployment) for the order configuration is applied during promotion.
- [Security](security) for the reasoning behind trust-zone markers and BYOK rules.
- [Pitfalls](background--pitfalls) for what breaks when a value here is wrong.
