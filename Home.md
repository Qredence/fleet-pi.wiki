# Fleet Pi

Fleet Pi is a self-hosted web workspace for the Pi coding agent. You bring the model keys and, optionally, a sandbox; the agent gets a durable home in the repository where it keeps memory, plans, skills, and evals as reviewable files.

[Watch the video overview](../video/overview.mp4) (5:18, English captions) · [Poster frame](../video/overview-poster.png)

## What it is

Fleet Pi wraps `@earendil-works/pi-coding-agent` in a full product: a TanStack Start web app with streaming chat, Agent/Plan/Harness modes, a workspace browser, settings for providers and models, and a right-side panel for Pi resources and artifacts. Conversations are backed by Pi sessions; hosted conversations live in a per-user Durable Object on Cloudflare. Model access comes from the user's own provider keys (BYOK) or, on hosted deploys, Neon AI Gateway.

The distinguishing piece is `agent-workspace/`. It is a real directory in the repo (or on a per-user Daytona volume) holding project memory, plans, skills, evals, artifacts, scratch space, and workspace-installed Pi resources. Because it is plain files under version control, every change the agent makes to its own operating context is diffable in a pull request.

## Who uses it

Solo developers and power users running coding agents against their own repositories. They keep chat, repo inspection, Pi resources, workspace files, and provider settings open at once, and they want agent output that is legible and reviewable rather than hidden behind a vendor cloud.

## Repository shape

| Path | Role |
| --- | --- |
| `apps/web/` | TanStack Start app: file routes, chat runtime, workspace APIs, auth, Daytona, Worker entry |
| `packages/hax-design/` | The only UI source: Fleet Pi shell, `agent-elements/` chat UI, `openui/` renderer, shadcn/Base UI primitives |
| `packages/pi-protocol/` | Browser-safe chat wire types, Zod schemas, provider catalog, OpenUI prompt. No React. |
| `agent-workspace/` | Durable adaptive state for this repository's own agent |
| `templates/agent-workspace/` | Neutral seed copied into each user's workspace |
| `.pi/` | Pi compatibility bridge: settings, skills, first-party extensions |
| `docs/` | Hand-written guides, ADRs, runbooks, and generated reference docs |

## Start here

| Page | Why |
| --- | --- |
| [Architecture](overview--architecture) | How a chat turn moves from browser to Pi to storage |
| [Getting started](overview--getting-started) | Install, configure a provider, run locally |
| [Glossary](overview--glossary) | Session vs run, transcript vs mirror, workspace vs project root |
| [Web app](apps--web) | The app's routes, runtime, and surfaces |
| [Chat runtime](systems--chat-runtime) | The local Pi session path in detail |
| [Durable agent runtime](systems--durable-agent-runtime) | The hosted Durable Object path |
| [Agent workspace contract](primitives--agent-workspace-contract) | What counts as canonical durable state |
| [API endpoints](api) | The HTTP surface |

## What it looks like

The chat shell: floating pill header, a single transcript column, and the InputBar with mode and model selectors.

![Fleet Pi chat shell](../images/web-chat.png)

A completed turn with a tool card and streamed Markdown:

![Fleet Pi chat transcript with a tool card](../images/web-chat-transcript.png)

The right panel opens at 50% viewport width and hosts Pi Resources, Workspace, and Artifacts:

![Fleet Pi workspace panel](../images/web-workspace-panel.png)

## How a turn flows

```mermaid
graph LR
    Browser -->|POST /api/chat NDJSON| Route["apps/web/src/routes/api/chat.ts"]
    Route --> Hosted{"FLEET_PI_DEPLOYMENT=cloudflare?"}
    Hosted -->|no| Turn["handleChatTurn"]
    Hosted -->|yes| DO["UserPiDurable Durable Object"]
    Turn --> Pi["Pi AgentSessionRuntime"]
    DO --> Harness["pi-durable Harness"]
    Pi -->|tools| Workspace[("agent-workspace/")]
    Pi -->|optional| Sandbox["Daytona sandbox"]
    Harness -->|tools| Sandbox
    Harness --> Store[("DO SQLite transcript")]
    Pi --> JSONL[("Pi JSONL session")]
```

Local sessions are Pi JSONL files. Hosted sessions are `durable:<id>` conversations stored in the user's Durable Object. Both paths write to `agent-workspace/`, and both stream the same `ChatStreamEvent` NDJSON contract to the browser.

## Conventions worth knowing up front

- UI components live only in `packages/hax-design`; routes compose exports.
- `@workspace/pi-protocol` is the single wire contract; Zod schemas generate `apps/web/openapi.json`.
- `.pi/settings.json` is a compatibility bridge, not the settings store. Hosted per-user settings persist in Neon `pi_user_settings`.
- `agent-workspace/indexes/` and database rows are projections, never canonical state.
- Formatting and linting run through Vite+ (`vp`) with Oxfmt and Oxlint; there is no ESLint or Prettier config.
- CircleCI owns production deploys, and `deploy-production` runs automatically on `main` after the readiness gate. There is no manual approval step.

---

_Generated by [Factory](https://factory.ai)_
