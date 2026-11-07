# Configuration

Active contributors: Zachary Bensalem

Fleet Pi reads configuration from environment variables, Cloudflare bindings, Pi settings, and per-user database rows. This page lists the names and meanings without reproducing secret values.

## Precedence

For chat model selection and provider credentials, the order is:

1. Values saved by the signed-in user in Settings (`pi_user_settings`, `pi_user_providers`).
2. Environment credentials for local development.
3. Fleet base defaults merged from code (`fleet-default-project-settings.ts`).
4. Pi defaults.

On hosted deployments, organization LLM keys are scrubbed from the process before a session starts. Chat uses the user's BYOK credentials or the platform Neon AI Gateway. There is no org-key fallback for chat.

Fleet base defaults ship no provider or model. Users choose models in Settings, and the repository forbids committing `defaultProvider`, `defaultModel`, or `enabledModels` to `.pi/settings.json`.

## Core runtime

| Variable | Required | Purpose |
| --- | --- | --- |
| `FLEET_PI_DEPLOYMENT` | Hosted | Set to `cloudflare` by `wrangler.jsonc` |
| `FLEET_PI_DEPLOYMENT_TRUST_ZONE` | Preview | `preview` for Worker previews; production leaves it unset |
| `NODE_ENV` | No | Standard Node environment; `production` disables pretty logs |
| `LOG_LEVEL` | No | Pino level, default `info` |
| `FLEET_PI_RUNTIME_TTL_MS` | No | Runtime reuse window, default `600000` (10 minutes) |
| `PI_AGENT_DIR` | No | Override the Pi agent resource directory |
| `FLEET_PI_REPOSITORY_URL` | No | HTTPS repository used to sparse-seed empty Daytona volumes |

Runtime capacity is capped at 50 concurrent sessions (`MAX_CONCURRENT_RUNTIMES`). That cap is code, not an environment variable.

## Authentication

| Variable | Required | Purpose |
| --- | --- | --- |
| `NEON_AUTH_BASE_URL` | Hosted | Neon Managed Auth base URL |
| `NEON_AUTH_URL` | Hosted | Accepted fallback for the same value |
| `VITE_NEON_AUTH_URL` | Hosted | Browser-visible Managed Auth URL |
| `NEON_AUTH_JWKS_URL` | Hosted | JWKS endpoint for bearer token verification |
| `NEON_AUTH_ISSUER` | Hosted | Expected issuer; verification fails closed without it |
| `NEON_AUTH_AUDIENCE` | No | Optional JWT audience check |
| `NEON_AUTH_COOKIE_SECRET` | Hosted | Cookie secret, at least 32 characters |
| `BETTER_AUTH_SECRET` | Yes | Local auth secret and BYOK encryption key material |
| `BETTER_AUTH_URL` | No | OAuth callback base URL, default `http://localhost:3000` |
| `AUTH_DATABASE_PATH` | No | Local Better Auth SQLite path |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | No | Google login; hidden when absent |
| `FLEET_PI_CHAT_RUNTIME_REQUIRE_AUTH` | No | Force auth on the chat runtime without other hosted markers |

`BETTER_AUTH_SECRET` remains required under Managed Auth because BYOK provider keys are encrypted with AES-256-GCM derived from it. Losing the secret makes stored provider keys unreadable.

Anonymous chat is allowed only in local development when no Managed Auth URL is configured and the deployment is not hosted.

## Databases

| Variable | Required | Purpose |
| --- | --- | --- |
| `FLEET_PI_AUTH_DATABASE_URL` | No | App-role auth database; SQLite when unset |
| `FLEET_PI_AUTH_MIGRATION_DATABASE_URL` | Migrations | Owner connection for auth migrations |
| `FLEET_PI_CHAT_DATABASE_URL` | No | App-role chat mirror and settings database |
| `FLEET_PI_CHAT_MIGRATION_DATABASE_URL` | Migrations | Owner connection for chat migrations |
| `FLEET_PI_APP_ROLE` | No | Runtime role name, default `fleet_pi_app` |
| `NEON_DATA_API_URL` | No | Neon Data API URL; not used for chat runtime |

The runtime URL must connect as `fleet_pi_app`, not the owner. `assertChatRuntimeRole` aborts when the connection is a superuser or a role that bypasses RLS. Migrations grant table privileges to the app role and keep `FORCE ROW LEVEL SECURITY` on every `pi_*` table.

## Providers

| Variable | Required | Purpose |
| --- | --- | --- |
| `GEMINI_API_KEY` | No | Google provider key for local development |
| `OPENAI_API_KEY` | No | Pi's built-in OpenAI provider; always uses `api.openai.com` |
| `OPENAI_CHAT_COMPLETIONS_API_KEY` | No | OCC provider key; local only |
| `OPENAI_CHAT_COMPLETIONS_BASE_URL` | No | OCC base URL; HTTPS required outside localhost |
| `OPENAI_CHAT_COMPLETIONS_MODEL` | No | The single model id OCC registers |
| `AWS_REGION` | No | Bedrock region, default `us-east-1` |
| `AWS_PROFILE` | No | Named AWS profile instead of static credentials |
| `AWS_BEARER_TOKEN_BEDROCK` | No | Bedrock bearer-token auth |
| `NEON_AI_GATEWAY_TOKEN` | Hosted | Platform gateway token injected by `neon deploy` |
| `NEON_AI_GATEWAY_BASE_URL` | Hosted | Gateway base URL injected by `neon deploy` |

The `OPENAI_CHAT_COMPLETIONS_*` trio must be set together. The base URL is normalized to an API root, with or without a trailing `/chat/completions`. Only the configured model id is registered; Fleet Pi never fetches a remote `/models` catalog for OCC.

Gateway requests cap `max_tokens` at 25,000. BYOK requests allow up to 32,000.

## Daytona

| Variable | Required | Purpose |
| --- | --- | --- |
| `DAYTONA_API_KEY` | Local only | Local fallback; ignored as the sole key source on Workers |
| `DAYTONA_API_URL` | No | Daytona API URL; SDK default when unset |
| `DAYTONA_TARGET` | No | Region, `us` or `eu` |
| `DAYTONA_WEBHOOK_SECRET` | Webhooks | Expected `x-daytona-signature` secret |
| `FLEET_PI_REPOSITORY_URL` | No | HTTPS repo for sparse workspace seeding |

Hosted sandboxes require each user's `daytona` BYOK key stored in `pi_user_providers`. Never configure an organization Daytona key for end-user sandbox access on Workers.

## Analytics

| Variable | Required | Purpose |
| --- | --- | --- |
| `VITE_PUBLIC_POSTHOG_KEY` | No | Enables client-side PostHog capture |
| `VITE_PUBLIC_POSTHOG_HOST` | No | Defaults to `https://eu.i.posthog.com` |

Without the key, capture calls are no-ops. Analytics is browser-only.

## Cloudflare bindings

`apps/web/wrangler.jsonc` defines:

| Binding | Type | Purpose |
| --- | --- | --- |
| `USER_PI_DURABLE` | Durable Object | Per-user SQLite transcript store |
| `FLEET_PI_SIGN_IN` | Rate limit | 10 requests per 60 seconds |
| `FLEET_PI_CHAT_START` | Rate limit | 30 requests per 60 seconds |

The Worker is named `fleet-pi-web` and runs with `nodejs_compat` on compatibility date `2026-10-09`. The Durable Object class `UserPiDurable` is exported with SQLite storage. Preview deployments bind the same class but use a separate trust zone and an allowlisted secret set.

There is no R2 binding. Neon Object Storage is limited to the private `fleet-pi-spike` proof bucket declared in `neon.ts` (`preview.buckets`) and is not used for transcripts or `agent-workspace`. The bucket name is historical; it has nothing to do with the removed Durable Object spike route.

## Pi settings

Pi settings live in `.pi/settings.json` for the repository and in `pi_user_settings` for hosted users. Fleet base defaults merge from `fleet-default-project-settings.ts`.

Common keys:

| Key | Meaning |
| --- | --- |
| `defaultProvider` | Provider id used for new sessions |
| `defaultModel` | Model id used for new sessions |
| `enabledModels` | Glob patterns; `undefined` allows all, `[]` denies all |
| `thinkingLevel` | `off`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max` |
| `packages` | Pi resource packages, including `npm:` sources |
| `extensions` | Extension paths or package names |
| `skills` | Skill paths |
| `prompts` | Prompt paths |
| `mcpServers` | MCP server definitions, when configured |

Provider ids are native ids from `packages/pi-protocol/src/provider-catalog.ts`. Named OCC instances use `openai-chat-completions+<slug>`. Custom providers use `custom+<slug>`.

Hosted settings paths must be portable. A path containing `/Users/...` is invalid on Workers.

## Workspace configuration

The workspace contract is code, not environment. Its top-level sections are `instructions`, `system`, `memory`, `plans`, `skills`, `evals`, `artifacts`, `scratch`, `pi`, and `indexes`; the manifest version is `1`. The root allowlist is `manifest.json`, `README.md`, `AGENTS.md`, `ARCHITECTURE.md`, and `index.md`.

`workspace_install` and resource installs land under `agent-workspace/pi/{skills,prompts,extensions,packages}`. Skills and prompts apply after reload; extensions and packages stay staged until activated.

## Commands

| Command | Purpose |
| --- | --- |
| `pnpm install` | Install the single root lockfile |
| `pnpm dev` | Start the web app on port 3000 |
| `pnpm build:cloudflare` | Build the Worker bundle |
| `pnpm verify-deployment-readiness` | Validate deployment shape before promotion |
| `pnpm neon:deploy` | Provision Neon services |
| `pnpm neon:env-pull` | Pull Neon environment values |
| `pnpm neon:verify` | Verify backend shape |
| `pnpm auth:migrate` | Apply auth migrations |
| `pnpm chat:migrate` | Apply chat schema, grants, and RLS |
| `pnpm chat:purge` | Purge expired mirror rows |
| `pnpm quarantine-orphan-sessions` | Quarantine ownerless sessions, dry-run first |
| `pnpm remap-auth-user-ids -- --file=remap.csv` | Remap legacy user ids |

## Related pages

- [Reference index](reference)
- [Dependencies](reference--dependencies)
- [Deployment](deployment)
- [Security](security)
- [Provider and model](primitives--provider-and-model)
- [Settings and providers](features--settings-and-providers)
