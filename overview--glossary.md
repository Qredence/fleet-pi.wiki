# Glossary

Fleet Pi reuses common words for different things. This glossary qualifies them. Executable types and accepted ADRs are the authority for current behavior; this page explains vocabulary.

## Core state terms

| Term | Definition |
| --- | --- |
| **canonical adaptive state** | Durable, reviewable state under `agent-workspace/`: memory, plans, skills, evals, artifacts, workspace-installed Pi resources. Indexes, databases, and live runtime objects are not part of it. |
| **canonical transcript** | The persisted conversation: a Pi JSONL session file for local and legacy sessions, or the `UserPiDurable` Durable Object for hosted `durable:` sessions. The Neon mirror is derived and never becomes a second canonical transcript. |
| **Pi session** | A persisted conversation identified by a session file and session id. One session contains many runs. |
| **live runtime** | The in-memory `AgentSessionRuntime` serving a session. Kept for a short TTL (`FLEET_PI_RUNTIME_TTL_MS`, 10 minutes by default) and rebuilt from the transcript when missing. |
| **chat run** | One streamed execution of a user turn inside a session. A run is not a session. |
| **agent workspace** | The durable `agent-workspace/` directory. Do not call the project root, the sandbox root, or the browser panel a "workspace" without a qualifier. |
| **workspace projection / index** | Regenerable derived data over workspace files (SQLite projection, search index). Not canonical. |
| **workspace section kind** | `canonical` (durable source of truth), `temporary` (disposable, e.g. `scratch/`), or `projection` (regenerable, e.g. `indexes/`). |

## Chat and modes

| Term | Definition |
| --- | --- |
| **NDJSON** | Newline-delimited JSON: the `/api/chat` stream format. Each line is one `ChatStreamEvent`. |
| **ChatStreamEvent** | The union of stream frames: `start`, `delta`, `tool`, `plan`, `state`, `queue`, `thinking`, `compaction`, `retry`, `done`, `error`. |
| **Agent mode** | Chat mode with normal coding tools (`read`, `write`, `edit`, `bash`) plus approved external tools and extensions. |
| **Plan mode** | Read-only mode for inspection and planning. Mutating tools, subagents, and `fetch_content` are blocked; bash goes through `command-policy.ts`. |
| **Harness mode** | Evaluation-oriented mode. Allows governed workspace writes and resource management while blocking general edit/write mutation. |
| **plan artifact** | A durable plan file under `agent-workspace/plans/`. Distinct from Plan mode, plan state, and plan actions. |
| **plan action** | Session-level execution choice emitted after a plan: `execute` or `refine`. |
| **questionnaire** | Plan-mode `questionnaire` tool flow that asks the user structured questions through the InputBar. |

## Pi resources

| Term | Definition |
| --- | --- |
| **Pi resource** | A skill, prompt, extension, theme, or package that Pi loads. |
| **workspace-installed Pi resource** | A resource under `agent-workspace/pi/{skills,prompts,extensions,packages}/`. |
| **staged / active / reload-required** | Lifecycle for executable workspace resources. Extension and package installs stay staged until the user activates them or a reload applies skills/prompts. |
| **resource_install** | The tool the agent calls to install a Pi resource into the workspace. |
| **`.pi/settings.json`** | Pi compatibility bridge holding overrides. Not the canonical settings store on hosted deploys. |

## Hosted runtime

| Term | Definition |
| --- | --- |
| **UserPiDurable** | The per-user Durable Object class (`apps/web/src/lib/pi/durable/user-pi-durable.ts`) that owns hosted transcripts, the pi-durable Harness, and (without Daytona) the text-only workspace store. |
| **durable session id** | A session id prefixed `durable:`. Its transcript lives in the Durable Object, not a JSONL file. |
| **pi-durable Harness** | The `@earendil-works/pi-durable` runtime the DO opens per conversation, providing the agent loop, tools, and storage. |
| **DO workspace store** | A small text-only agent workspace in the DO's SQLite (`do-workspace-store.ts`), used when the user has no Daytona key. Handed over to the volume on the first sandbox turn. |
| **seed template** | `templates/agent-workspace/`, the neutral workspace copied into new user volumes. Never overwritten once the user edits it; newer copies land under `.fleet/template-updates/<version>/`. |
| **tombstone** | A deletion record for one hosted session. Pi Durable has no per-conversation delete, so the session is hidden rather than erased. Account deletion erases the whole DO. |

## Identity and providers

| Term | Definition |
| --- | --- |
| **Neon Managed Auth** | Deployed identity provider: first-party cookies plus JWKS-verified Bearer JWTs through a same-origin `/api/auth` proxy. |
| **Better Auth** | Local fallback auth backed by SQLite (`.fleet/auth.sqlite`). |
| **auth session** | An authentication session. Not a Pi session and not a live runtime. |
| **trust zone** | `local`, `cloudflare-preview`, or `cloudflare-production`. Drives readiness, auth policy, and mirror fail-closed behavior. |
| **BYOK** | Bring your own key. User provider credentials stored in `pi_user_providers`, encrypted with AES-GCM derived from `BETTER_AUTH_SECRET`. |
| **Neon AI Gateway** | Branch-scoped OpenAI-compatible inference configured by `neon.ts`. Backs the `openai-chat-completions` slot for signed-in hosted users without their own key. |
| **OCC** | Shorthand for `openai-chat-completions`, Pi's OpenAI-compatible provider family. |
| **custom provider** | A native Pi provider registered as `custom+<slug>` from Settings; reuses `pi_user_providers`. |
| **provider catalog** | `packages/pi-protocol/src/provider-catalog.ts`: provider ids, env var names, auth type, custom-provider API families. |

## Persistence and provenance

| Term | Definition |
| --- | --- |
| **session mirror** | Optional Neon Postgres copy of sessions, runs, events, and tool executions. Derived; fail-open; owner-scoped. |
| **recovery source** | The authenticated mirror used to reconstruct an ephemeral JSONL copy after a Worker isolate restart. |
| **provenance** | Records of which run or tool execution mutated which canonical filesystem path. Separate from transcript ownership. |
| **mutation tier** | The workspace policy tier that decides whether a write is free, needs a rationale, or is protected. |
| **RLS** | Row-level security. `pi_*` tables use `FORCE ROW LEVEL SECURITY`; the runtime role is `fleet_pi_app`. |

## External systems

| Term | Definition |
| --- | --- |
| **Daytona** | Sandbox provider. One sandbox per authenticated user, volume `fleet-pi-ws-{userId}`, snapshot `fleet-pi-v{version}`. |
| **Autocontext** | The `npm:pi-autocontext` Pi package offering workspace context tools (`autoctx` CLI). |
| **OpenUI** | Structured generative UI rendered inline in assistant messages, backed by `@openuidev/*` and `packages/hax-design/src/components/openui/`. |
| **FLEET_PI_REPO_ROOT** | Env var overriding the project root Fleet Pi operates in. |

Related: [Architecture](overview--architecture) · [Agent workspace contract](primitives--agent-workspace-contract) · [Session and run](primitives--session-and-run)
