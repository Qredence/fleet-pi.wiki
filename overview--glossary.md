# Glossary

Fleet Pi uses a specific vocabulary for runtime, persistence, and workspace concepts. These definitions match `CONTEXT.md` and the executable contracts in the code.

## Core runtime terms

| Term | Meaning |
| --- | --- |
| **Pi** | The `@earendil-works/pi-coding-agent` runtime that owns the agent loop, tools, sessions, and model resolution. |
| **Pi session** | A persisted conversation identified by a session file and session id. Avoid bare "session" for auth or live runtime objects. |
| **Canonical transcript** | The authoritative conversation record: a Pi JSONL file locally, or the `UserPiDurable` SQLite transcript on Cloudflare. |
| **Live runtime** | The in-memory `AgentSessionRuntime` serving a Pi session. It is transient and recreated from the transcript when needed. |
| **Chat run** | One streamed execution of a user turn inside a Pi session. A session can contain many runs. |
| **Chat turn** | The server-side unit that handles one prompt through completion, including tool calls and the final message. |
| **Durable session** | A hosted session whose id starts with `durable:`. Its transcript lives in the user's Durable Object. |
| **Legacy JSONL session** | A Pi session file served by the local runtime or the Neon Function. |
| **UserPiDurable** | The per-user Durable Object that stores hosted conversations and executes hosted turns. |
| **Neon Function** | The legacy serverless chat runtime in `functions/chat.ts`, used only when `VITE_FLEET_PI_CHAT_RUNTIME_URL` is set. |
| **Session mirror** | The Neon `pi_*` projection of session, run, event, tool, and file-mutation data. Not canonical on Cloudflare. |
| **Projection** | Derived query data that can be regenerated. Includes the Neon mirror and `agent-workspace/indexes/`. |
| **Provenance** | The recorded trail of runs, tool executions, and file mutations, including canonical paths and content digests. |

## Modes

| Term | Meaning |
| --- | --- |
| **Agent mode** | Full coding tool set: read, write, edit, bash, web access, subagents, workspace tools, experiments. |
| **Plan mode** | Read-only exploration and planning. Produces a numbered plan and an Execute / Refine / Stay decision. |
| **Harness mode** | Workspace-improvement mode. Can use `workspace_write` and `resource_install`; excludes general `edit` and `write`. |
| **Plan artifact** | A durable plan file under `agent-workspace/plans/`. |
| **Chat plan state** | Session-level plan state (`enabled`, `executing`, todos, pending decision), not the artifact. |
| **Plan action** | The user's decision: `execute` or `refine`. |
| **Questionnaire** | The Pi tool that pauses a turn to ask the user a structured question. |

## Workspace terms

| Term | Meaning |
| --- | --- |
| **Agent workspace** | The durable `agent-workspace/` directory. Not the project root and not the browser panel. |
| **Canonical adaptive state** | Reviewable workspace files: memory, plans, skills, evals, artifacts, system policy, and installed Pi resources. |
| **Workspace section** | One top-level contract directory: `instructions`, `system`, `memory`, `plans`, `skills`, `evals`, `artifacts`, `scratch`, `pi`, `indexes`. |
| **Canonical section** | A durable source of truth (`instructions`, `system`, `memory`, `plans`, `skills`, `evals`, `artifacts`, `pi`). |
| **Temporary section** | Disposable working space (`scratch`). |
| **Projection section** | Regenerable data (`indexes`). |
| **Workspace manifest** | `agent-workspace/manifest.json`, describing the contract version, sections, policies, and workspace root. |
| **Pi resource** | A skill, prompt, extension, theme, or package understood by Pi. |
| **Workspace-installed Pi resource** | A resource under `agent-workspace/pi/`, installed through chat and reviewable in Git. |
| **Staged / active / reload-required** | Resource lifecycle states. Staged resources are installed but not enabled; active resources load on reload. |
| **Resource install** | The `resource_install` tool that writes a resource into `agent-workspace/pi/`. |
| **Workspace FS** | The filesystem adapter used by workspace APIs and tools. It is local or Daytona-backed. |
| **Sandbox surface** | Which caller is asking for a sandbox: `chat` (agent tools) or `workspace` (tree and file APIs). |

## Providers and models

| Term | Meaning |
| --- | --- |
| **Provider id** | Pi's canonical provider identifier, listed in `packages/pi-protocol/src/provider-catalog.ts`. |
| **BYOK** | Bring your own key. Hosted provider credentials are stored encrypted in `pi_user_providers`. |
| **OCC** | OpenAI Chat Completions. The reserved slot is `openai-chat-completions`; named instances use `openai-chat-completions+<slug>`. |
| **Custom provider** | A user-added native Pi provider with id `custom+<slug>` and one of the supported API families. |
| **Neon AI Gateway** | The platform OpenAI-compatible endpoint used by authenticated hosted users without their own OCC key. |
| **Model selection** | A string (`provider/model`) or object (`{ provider, id, thinkingLevel }`) identifying a model. |
| **Thinking level** | Pi reasoning effort: `off`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max`. |
| **Enabled-model pattern** | A glob or exact pattern matched by `packages/pi-protocol/src/model-patterns.ts`. An empty list denies all models. |
| **Model catalog** | The Settings-only full list of discovered models, versus the composer's smaller list of added models. |

## Auth and deployment terms

| Term | Meaning |
| --- | --- |
| **Neon Managed Auth** | Hosted identity provider. Cookies stay first-party through the `/api/auth` proxy; Bearer JWTs are JWKS-verified. |
| **Local Better Auth** | SQLite-backed auth used when no Neon Auth URL is configured and a local database is enabled. |
| **Anonymous local** | The no-auth mode allowed only outside hosted deployments and with no Neon Auth URL. |
| **Trust zone** | Deployment identity: `local`, `cloudflare-production`, or `cloudflare-preview`. |
| **Hosted deployment** | `FLEET_PI_DEPLOYMENT=cloudflare`, which enables fail-closed auth, mirror ownership, org-key scrubbing, and BYOK-only sandboxes. |
| **RLS** | Postgres row-level security. `pi_*` tables use `FORCE ROW LEVEL SECURITY` and `app.current_user_id`. |
| **Ownership probe** | A restricted SECURITY DEFINER function used to check session or run ownership without leaking rows. |
| **Spike route** | `POST /api/chat/durable-spike`, served only when `FLEET_PI_DURABLE_SPIKE=1`. It is a scripted harness, not production chat. |

## UI and protocol terms

| Term | Meaning |
| --- | --- |
| **hax-design** | `@workspace/hax-design`, the only UI source. Contains the shell, agent chat, OpenUI renderer, and primitives. |
| **agent-elements** | The reusable chat component layer inside hax-design. |
| **fleet-pi** | The product shell layer inside hax-design: layout, panels, Settings, chat composition. |
| **pi-protocol** | `@workspace/pi-protocol`, the browser-safe wire layer. No React. |
| **OpenUI** | The inline generative UI system. The model emits component syntax, and `openui-renderer.tsx` renders it inside a message. |
| **NDJSON** | Newline-delimited JSON. The chat transport, one `ChatStreamEvent` per line. |
| **ChatStreamEvent** | The discriminated union of stream frames in `packages/pi-protocol/src/chat-protocol.ts`. |
| **ChatToolPart** | The normalized tool card payload in `packages/pi-protocol/src/chat-types.ts`. |

## Related pages

- [Agent workspace contract](primitives--agent-workspace-contract)
- [Session and run](primitives--session-and-run)
- [Transcript and events](primitives--transcript-and-events)
- [Provider and model](primitives--provider-and-model)
