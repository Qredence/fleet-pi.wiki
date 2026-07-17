# Fleet Pi overview

Fleet Pi is a browser-based coding-agent workspace built on Qredence's Pi AI coding agent. It pairs a streaming chat UI with a persistent agent session, letting you have a full conversation with an AI that can read, write, and run code inside your repository. A durable `agent-workspace/` directory accumulates skills, memory, plans, and artifacts across sessions.

The project is a pnpm monorepo with one application (`apps/web`), two shared packages (`@workspace/hax-design` for UI, `@workspace/pi-protocol` for wire types), and a set of Pi runtime resources under `.pi/`.

## What it does

- Streams responses from Pi, backed by Google Gemini (default) or other providers
- Runs Pi's built-in tools (read, write, edit, bash) scoped to your project root
- Supports Agent mode (full tools) and Plan mode (read-only planning with numbered steps)
- Maintains persistent Pi JSONL sessions and restores transcript on page refresh
- Optionally mirrors sessions to Neon Postgres and provisions Daytona sandboxes per user

## Quick links

| Topic | Page |
|---|---|
| Getting started | [Getting started](overview--getting-started) |
| Architecture overview | [Architecture](overview--architecture) |
| Glossary | [Glossary](overview--glossary) |
| Chat API | [API](api) |
| How to contribute | [How to contribute](how-to-contribute) |

## Repository layout

```
fleet-pi/
├── apps/web/              TanStack Start app (React 19 + Vite + Nitro)
├── packages/hax-design/   Shared UI library (@workspace/hax-design)
├── packages/pi-protocol/  Chat wire types and Zod schemas
├── agent-workspace/       Durable agent home (skills, memory, plans)
├── .pi/                   Pi runtime configuration and extensions
├── docs/                  Human-facing documentation
└── scripts/               Tooling scripts
```
