# Getting started

This page covers prerequisites, local setup, provider configuration, and the checks that prove the app works. For the fuller walkthrough see `docs/quickstart.md`.

## Prerequisites

- Node.js 24.22.2 is pinned in `.nvmrc`; `package.json` accepts `^22.18.0 || ^24.11.0 || >=26.0.0`.
- pnpm 11.1.3 via Corepack (`packageManager` in `package.json`).
- An LLM provider: either a key in `.env` or a BYOK credential added in Settings after first launch.

## Install and run

```zsh
git clone https://github.com/Qredence/fleet-pi.git
cd fleet-pi
corepack enable
pnpm install
cp .env.example .env
pnpm dev
```

`pnpm dev` runs `turbo dev --filter=web`, which starts `vite dev --port 3000` in `apps/web`. Open http://localhost:3000.

The Vite config loads `.env`, then `.env.local` from the repo root (`.env.local` wins). A devcontainer is available in `.devcontainer/devcontainer.json` and forwards port 3000.

## Provider options for local chat

| Path | Configuration | Notes |
| --- | --- | --- |
| Settings UI | Settings → Providers | Stored in `pi_user_providers` when a chat database is configured; encrypted with `BETTER_AUTH_SECRET` |
| OpenAI-compatible | `OPENAI_CHAT_COMPLETIONS_API_KEY`, `_BASE_URL`, `_MODEL` | All three required. Base URL must be HTTPS except `localhost` during local dev |
| OpenAI | `OPENAI_API_KEY` | Always sent to `https://api.openai.com/v1`; `OPENAI_BASE_URL` is ignored |
| Google | `GEMINI_API_KEY` | Pi `google` provider |
| Bedrock | `AWS_REGION` + static credentials or `AWS_PROFILE` | `AWS_BEARER_TOKEN_BEDROCK` for bearer-token setups |

On a hosted deploy, org LLM env keys are scrubbed from the Worker process. Chat then uses the signed-in user's BYOK rows or Neon AI Gateway.

## First screen

After `pnpm dev`, the shell loads with a floating header, an empty transcript, and the InputBar. The mode selector defaults to Agent and the model selector shows the default model once one is configured.

![Fleet Pi first load](../images/web-chat.png)

## Verify the app works

1. Open http://localhost:3000 and send `read package.json`. The agent should stream a tool card and a summary.
2. Reload the page. The transcript should rehydrate from the session.
3. Open Settings and confirm the model picker lists the models you configured.
4. Optionally open the right panel and browse files under `agent-workspace/`.

## Database and auth variants

Local defaults need no database:

- Auth falls back to Better Auth with SQLite at `.fleet/auth.sqlite` when `NEON_AUTH_BASE_URL`/`NEON_AUTH_URL` are unset.
- Chat works anonymously.
- The Neon mirror is skipped when `FLEET_PI_CHAT_DATABASE_URL` is unset.

To approximate production locally, set `NEON_AUTH_BASE_URL`, `VITE_NEON_AUTH_URL`, and `FLEET_PI_CHAT_DATABASE_URL` (the non-owner `fleet_pi_app` role). Run migrations separately:

```zsh
pnpm auth:migrate   # Better Auth tables; needs FLEET_PI_AUTH_MIGRATION_DATABASE_URL
pnpm chat:migrate   # pi_* tables; needs FLEET_PI_CHAT_MIGRATION_DATABASE_URL
```

## Common commands

| Command | What it does |
| --- | --- |
| `pnpm dev` | Start the web app on port 3000 |
| `pnpm typecheck` | `turbo typecheck` across workspaces |
| `pnpm lint` | `vp check --no-fmt` (Oxlint) |
| `pnpm test` | `turbo test` (Vitest, including the Workers config) |
| `pnpm build` | `turbo build` |
| `pnpm e2e` | Playwright suite |
| `pnpm format` / `pnpm format:check` | Oxfmt write / CI check |
| `pnpm syncpack` | Dependency version consistency |
| `pnpm knip` | Unused exports and files |
| `pnpm generate:docs` | Regenerate `docs/api.md`, `docs/architecture.md`, `docs/project-structure.md` |
| `pnpm generate:openapi` | Regenerate `apps/web/openapi.json` |

## Optional: Daytona sandbox

Add a Daytona API key in Settings → Providers → Daytona. Chat tools then run inside a per-user sandbox with a volume named `fleet-pi-ws-{userId}` mounted at `/home/daytona/agent-workspace`. Without a key, tools run against the local project and `agent-workspace/`. See [Sandboxing](systems--sandboxing).

## Troubleshooting first run

| Symptom | Likely cause |
| --- | --- |
| Chat returns 400 "Choose a model in Settings" | Hosted mode with no default model resolved for the user |
| Chat returns 401 on hosted | Signed out, or session id not owned by the user |
| `pi` CLI reports tool conflicts | Global `@daytona/pi` package collides with `.pi/extensions/daytona-sandbox.ts`; remove it while working in this repo |
| Wrong project root | Set `FLEET_PI_REPO_ROOT`; otherwise `findRepoRoot` walks up for `pnpm-workspace.yaml` |

Next: [Architecture](overview--architecture) · [Glossary](overview--glossary) · [Development workflow](how-to-contribute--development-workflow)
