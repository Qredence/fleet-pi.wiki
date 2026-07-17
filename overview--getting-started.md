# Getting started

## Prerequisites

- Node.js 22+
- pnpm 10.33.3 (install via Corepack: `corepack enable`)
- LLM credentials through Pi's normal provider auth flow (Google Gemini is the default)

## Quick start

```zsh
git clone https://github.com/Qredence/fleet-pi.git
cd fleet-pi
corepack enable
pnpm install
cp .env.example .env
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000).

## Verify the server

```zsh
curl http://localhost:3000/api/health
# -> {"status":"ok"}
```

In the chat UI, try `read package.json` and confirm a Read tool card appears.

## Provider setup

The default LLM provider is Google Gemini. Set `GEMINI_API_KEY` in `.env` to use it. For other providers (Bedrock, OpenAI Chat Completions), see `docs/quickstart.md`.

## Validation commands

```zsh
pnpm lint          # ESLint
pnpm typecheck     # TypeScript
pnpm test          # Unit tests
pnpm build         # Full build
pnpm e2e           # End-to-end tests
pnpm syncpack      # Dependency version consistency
```
