# Getting started

Fleet Pi runs as a normal pnpm workspace. You need Node.js 24.22 or newer, pnpm 11.1.3, and an LLM provider before the agent can answer.

## Prerequisites

- Node.js 24.22+ (`.nvmrc` pins `24.22.2`, the version used in CI).
- pnpm 11.1.3 via Corepack. The version is pinned in `package.json#packageManager`.
- An LLM provider key: set one in Settings after launch, or place provider env vars in `.env`.
- Optional: a Daytona API key if you want file and shell tools on hosted Fleet Pi, or an isolated sandbox locally.

```zsh
corepack enable
git clone https://github.com/Qredence/fleet-pi.git
cd fleet-pi
pnpm install
cp .env.example .env
pnpm dev
```

Open `http://localhost:3000`.

`apps/web/vite.config.ts` loads `.env` and then `.env.local` from the repository root, with `.env.local` taking precedence. The Vite dev server runs on port 3000.

## Choose a model path

Fleet Pi does not ship a model. Pick one of these:

1. **Settings UI, recommended.** Start the app, open Settings › Providers, add a provider and key, then choose a model under Settings › LLM Models. Locally, provider settings persist through Pi's settings bridge.
2. **OpenAI Chat Completions BYOK.** Set all three variables in `.env`:

   ```zsh
   OPENAI_CHAT_COMPLETIONS_API_KEY=...
   OPENAI_CHAT_COMPLETIONS_BASE_URL=https://your-endpoint.example/v1
   OPENAI_CHAT_COMPLETIONS_MODEL=your-model-id
   ```

   The base URL must be HTTPS; `http://localhost` is allowed only in local development. A trailing `/chat/completions` is normalized away. Only the configured model id is registered, under provider `openai-chat-completions`.
3. **A native Pi provider.** For Google Gemini, set `GEMINI_API_KEY` and use provider id `google`. Other providers such as OpenAI, Anthropic, Bedrock, Groq, Mistral, OpenRouter, and Ollama are listed in `packages/pi-protocol/src/provider-catalog.ts`.

`OPENAI_API_KEY` is not the same as the Chat Completions variables. It backs Pi's built-in `openai` provider and always points at `https://api.openai.com/v1`; `OPENAI_BASE_URL` and `OPENAI_MODEL` are ignored for that provider.

On a deployed instance with Neon Managed Auth, signed-in users without their own OpenAI-compatible key use the platform Neon AI Gateway models (`qwen35-122b-a10b` and `gpt-oss-120b`). Those credentials are injected from `NEON_AI_GATEWAY_*` and are not editable in Settings.

## Smoke check

```zsh
curl http://localhost:3000/api/health
```

The health route returns a small JSON payload. Then send `read package.json` in the chat UI. A Read tool card should appear and the agent should quote the file.

If the composer says tools are unavailable, the workspace status emitted on the first `start` event will say either `daytona_credential_required` or `daytona_sandbox_not_ready`. See [Sandboxing](systems--sandboxing).

## Common commands

Run from the repository root:

| Command | What it does |
| --- | --- |
| `pnpm dev` | Start the web app on port 3000 |
| `pnpm build` | Turbo build for all packages |
| `pnpm typecheck` | TypeScript across the workspace |
| `pnpm lint` | Oxlint for apps, packages, scripts, and `.pi/extensions` |
| `pnpm format` | Oxfmt write pass; `pnpm format:check` is the CI gate |
| `pnpm test` | Vitest unit tests |
| `pnpm e2e` | Playwright suite |
| `pnpm syncpack` | Check dependency version consistency |
| `pnpm knip` | Find unused files and exports |
| `pnpm jscpd` | Duplicate-code scan |
| `pnpm tech-debt` | Repository debt scan |
| `pnpm guard:no-eslint-prettier` | Fail if a retired ESLint or Prettier config reappears |
| `pnpm generate:docs` | Regenerate `docs/api.md`, `docs/architecture.md`, `docs/project-structure.md` |
| `pnpm validate-agents-md` | Verify commands documented in `AGENTS.md` still run |

For a single workspace package, use `pnpm --filter <workspace> <script>`, for example `pnpm --filter web test`.

## Project layout after install

- `.pi/settings.json` points Pi at workspace-native resources. It ships no provider or model choice.
- `agent-workspace/` is created or completed on first use. Existing files are never overwritten.
- Pi JSONL sessions are stored under `.fleet/sessions` locally. The directory is resolved by `apps/web/src/lib/pi/server-sessions.ts`.
- `agent-workspace/indexes/` holds projection data and can be regenerated.

## Local auth modes

| Condition | Behavior |
| --- | --- |
| No Neon Auth URL, not a hosted deployment | Anonymous local chat and workspace access |
| `NEON_AUTH_BASE_URL` or `NEON_AUTH_URL` set | Neon Managed Auth through the same-origin `/api/auth` proxy |
| Database-backed local setup | Better Auth with SQLite under `.fleet/auth.sqlite` |
| `FLEET_PI_CHAT_RUNTIME_REQUIRE_AUTH=1` | Force auth even in local mode |

`BETTER_AUTH_SECRET` is still required on hosted deployments for BYOK encryption, even when Neon Managed Auth handles sign-in. See [Authentication and tenancy](systems--auth-and-tenancy).

## Running the hosted stack

The full path needs a Neon project and Cloudflare account:

```zsh
neon link
neon checkout main
pnpm neon:deploy
pnpm auth:migrate
pnpm chat:migrate
pnpm neon:env-pull
pnpm --filter web build:cloudflare
pnpm verify-deployment-readiness
pnpm --filter web deploy:cloudflare
```

`pnpm neon:deploy` provisions services; it does not run the two migrations. `pnpm chat:migrate` needs `FLEET_PI_CHAT_MIGRATION_DATABASE_URL` for owner-level schema changes. Details are in [Deployment](deployment) and the release gate runbook referenced there.

## Troubleshooting first run

**Chat returns 401.** Auth is required because a Neon Auth URL or hosted deployment is configured. Sign in, or unset the Neon Auth variables for local anonymous use.

**No models in the picker.** Settings has no configured provider, or `enabledModels` is an empty array. An empty array means deny-all by design.

**Model responds but file tools are missing.** On hosted, add a Daytona key in Settings › Providers. Locally, tools use the repository filesystem directly.

**Port 3000 is busy.** Stop the other process or run `pnpm --filter web dev -- --port <port>`.

**A session looks empty after a cold start.** Hosted sessions live in the Durable Object; local JSONL sessions may be recovered from the Neon mirror. See [Session persistence](systems--session-persistence).

## Related pages

- [Architecture](overview--architecture)
- [Glossary](overview--glossary)
- [Testing](how-to-contribute--testing)
- [Configuration reference](reference--configuration)
