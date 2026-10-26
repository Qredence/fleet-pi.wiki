# Features

Active contributors: Zachary Bensalem

Fleet Pi surfaces agentic software engineering capabilities through a focused browser interface. Rather than presenting a generic chat bubble or an overwhelming IDE layout, the feature set is tailored for developers directing an autonomous agent against their local or hosted repositories.

## Purpose

The features subsystem encompasses all user-facing capabilities in Fleet Pi: interactive conversation streaming, operational mode isolation, fine-grained model and BYOK provider configuration, Pi resource discovery, file-backed durable memory, generative UI component rendering, and autonomous subagent execution. Every user action routes through typed wire protocols and updates persistent runtime state without sacrificing local control or Git-verifiable storage.

## User-visible capabilities

### Chat
[Chat](features--chat) provides an end-to-end conversation workspace that pairs an adaptive composer with real-time NDJSON event streaming. Users interact with the agent through rich markdown prose, collapsible tool cards, streaming thinking blocks, transient status indicators, follow-up steering queues, and structured question bars. Conversations persist across browser reloads through scoped localStorage pointers and can be resumed, forked, or aborted on demand.

### Modes and plan mode
[Modes and plan mode](features--modes-and-plan-mode) controls the operational boundary of the coding agent across three dedicated modes: Agent, Plan, and Harness. Plan mode enforces a strictly read-only tool sandbox, parses proposed steps into an interactive Plan Card, and awaits user authorization (Execute, Refine, or Stay) before modifying files. Harness mode allows the agent to modify and expand its own `agent-workspace/` architecture while preventing accidental application edits.

### Settings and providers
[Settings and providers](features--settings-and-providers) delivers a unified configuration surface following the sidebar-13 pattern for managing LLM providers, model catalogs, and environment settings. Developers can supply encrypted Bring-Your-Own-Key (BYOK) credentials for native providers or custom OpenAI-compatible endpoints, leverage the managed Neon AI Gateway fallback, and selectively curate visible models without touching server environment variables.

### Resource browser
[Resource browser](features--resource-browser) gives users immediate visibility into Pi-native resources installed across the project and agent workspace. Accessible via the right panel launcher pills, users can inspect installed skills, prompt templates, TypeScript extensions, UI themes, npm packages, and workspace `AGENTS.md` instructions, tracking staged versus active states and triggering hot reloads when dependencies change.

### Workspace memory
[Workspace memory](features--workspace-memory) manages the agent's durable adaptive knowledge stored as reviewable Markdown files under `agent-workspace/memory/`. By organizing observations into project architecture, recorded decisions, user preferences, open questions, and known issues, Fleet Pi enables the agent to recall past learnings across sessions and continuously refine its domain context through an explicit self-improvement policy.

### OpenUI
[OpenUI](features--openui) integrates generative user interface rendering directly into assistant responses. When prompted to visualize data, mock frontend components, or construct interactive workflows, the agent emits fenced OpenUI blocks that are validated against a component signature registry and rendered client-side using Tailwind and Base UI primitives, maintaining synchronized component state across turns.

### Web access and subagents
[Web access and subagents](features--web-and-subagents) equips the agent with autonomous research and delegation capabilities. The agent can query web search engines, scrape documentation pages, search remote code repositories, and spawn isolated subagent runs using vendored Pi extensions, allowing complex investigative and multi-step tasks to execute without blocking the primary conversation thread.

## Key abstractions

| Abstraction | Wire or domain representation | Primary backing layer | Operational scope |
| --- | --- | --- | --- |
| **Chat Session** | `ChatSessionMetadata`, `ChatSessionInfo` | Pi JSONL (`.fleet/sessions`) or `UserPiDurable` SQLite | Project or User |
| **Stream Event** | `ChatStreamEvent` NDJSON union | HTTP stream (`POST /api/chat`) | Per turn |
| **Chat Mode** | `ChatMode` (`agent` \| `plan` \| `harness`) | `BoundedSessionMap` and session custom entry | Per session / turn |
| **Plan State** | `ChatPlanState`, `PlanModeState` | Session custom entry (`customType: "plan-mode"`) | Per session |
| **Pending Question** | `tool-Question` part, `ChatQuestionAnswer` | Server promise map (`pendingQuestions`) | Per turn / decision |
| **Follow-Up Queue** | `QueueState` (`steering`, `followUp`) | In-memory agent queue / `UserPiDurable` | Live turn |
| **Provider Credential**| `ChatProviderInfo`, BYOK AES-GCM record | Postgres table `pi_user_providers` | Per user |
| **Workspace Resource** | `ChatResourcesResponse` | Filesystem `agent-workspace/pi/` and `.pi/` | Project / Workspace |
| **OpenUI Block** | Fenced ````openui` code block | Inline DOM / hax-design component registry | Per message |

## How it works

The features architecture adheres to a strict separation of concerns across packages:

```mermaid
graph TD
    subgraph UI["Presentation Layer (@workspace/hax-design)"]
        Composer[FleetPiInputBar / Model & Mode Pickers]
        Transcript[AgentChat / MessageList / ToolRenderers]
        PlanCard[PlanTool / Decision Buttons]
        Panels[Resources, Workspace, & Settings Panels]
    end

    subgraph ClientLib["State & Network Layer (apps/web/src/lib/pi)"]
        Hooks[usePiChat / usePiChatMessaging]
        Storage[useChatStorage: scoped localStorage]
        Reducer[applyChatStreamEvent reducer]
        Client[chatClient: fetch / readChatStream]
    end

    subgraph Protocol["Protocol Layer (@workspace/pi-protocol)"]
        WireSchemas[ChatRequestSchema / ChatStreamEventSchema]
        TypeCatalog[ProviderCatalog / ModelPatterns]
    end

    subgraph Server["Execution Runtime (apps/web/src/lib/pi)"]
        ChatRoute[/api/chat handler]
        PlanExt[createPlanModeExtension / commandPolicy]
        LocalRun[handleChatTurn / Pi AgentSessionRuntime]
        HostedRun[streamHostedAgentTurn / UserPiDurable]
    end

    Composer -->|User message & mode| Hooks
    Hooks -->|Send / Abort / Question| Client
    Client -->|Validate & Stream| WireSchemas
    WireSchemas --> ChatRoute
    ChatRoute -->|Local/Legacy| LocalRun
    ChatRoute -->|Cloudflare Hosted| HostedRun
    LocalRun --> PlanExt
    HostedRun --> PlanExt
    LocalRun -->|NDJSON frames| Client
    HostedRun -->|NDJSON frames| Client
    Client -->|Raw events| Reducer
    Reducer -->|Updated snapshot| Hooks
    Hooks -->|Render state| Transcript
    Hooks -->|Pending plan| PlanCard
    Storage -->|Active pointer| Hooks
```

1. **User interaction:** A user enters text or commands into `FleetPiInputBar`. The client hook `usePiChat` validates readiness through `useSendWhenModelReady` and manages request dispatching.
2. **Protocol dispatch:** Messages are posted as `ChatRequest` payloads to `/api/chat`. Requests specify target session pointers, active `ChatMode`, selected model, and optional queue steering behaviors.
3. **Execution routing:** The backend handler resolves user tenancy and routes requests either to a local Pi `AgentSessionRuntime` (local JSONL storage) or to the user's `UserPiDurable` Durable Object on Cloudflare.
4. **Tool and policy enforcement:** Active mode extensions enforce strict tool allowlists (`PLAN_MODE_TOOLS`, `HARNESS_MODE_TOOLS`, `NORMAL_MODE_TOOLS`) and intercept bash executions via `evaluatePlanCommand`.
5. **Event streaming:** Responses stream back to the client as newline-delimited JSON (`application/x-ndjson`). Pure reducers update the message transcript, render tool progress, parse thinking blocks, and surface decision prompts.
6. **Persistence & projection:** State transitions append custom entries into the session history and mirror metadata to Neon Postgres projections for discovery and auditing.

## Integration points

- **Browser UI:** Composed exclusively in `packages/hax-design/src/components/fleet-pi/`. Routes in `apps/web/src/routes/` assemble shell containers without embedding app-local components.
- **Client runtime hooks:** Located in `apps/web/src/lib/pi/`, including `use-pi-chat.ts`, `use-chat-storage.ts`, `use-pending-question-bar.ts`, and `chat-stream-state.ts`.
- **Wire contracts:** Defined in `packages/pi-protocol/src/chat-protocol.ts` and validated via Zod schemas in `packages/pi-protocol/src/chat-protocol.zod.ts`.
- **Server turn orchestration:** Managed in `apps/web/src/lib/pi/handle-chat-turn.ts` and `apps/web/src/lib/pi/server-chat-stream.ts`.
- **Hosted durable runtime:** Implemented in `apps/web/src/lib/pi/durable/hosted-agent-turn.ts` and `apps/web/src/lib/pi/durable/user-pi-durable.ts`.
- **Adaptive workspace:** Seeded and enforced under `agent-workspace/` according to the contract in `apps/web/src/lib/workspace/workspace-contract.ts`.

## Key source files

| File | Purpose |
| --- | --- |
| `packages/pi-protocol/src/chat-protocol.ts` | Wire protocol types, event unions, mode definitions, and settings schemas |
| `packages/pi-protocol/src/chat-protocol.zod.ts` | Runtime validation schemas for chat requests and NDJSON stream events |
| `packages/hax-design/src/components/fleet-pi/chat/fleet-pi-agent-chat.tsx` | Main chat view container wiring the input bar, tool renderers, and transcripts |
| `packages/hax-design/src/components/fleet-pi/chat/fleet-pi-input-bar.tsx` | Interactive composer with mode switchers, model selectors, and stop controls |
| `apps/web/src/lib/pi/use-pi-chat.ts` | Primary React hook governing message state, streaming lifecycle, and session actions |
| `apps/web/src/lib/pi/chat-stream-state.ts` | Pure state reducer processing incoming NDJSON `ChatStreamEvent` frames |
| `apps/web/src/lib/pi/use-chat-storage.ts` | Browser storage coordinator isolating normal and harness session pointers |
| `apps/web/src/lib/pi/plan-mode.ts` | Plan mode extension, tool filtering, state machines, and questionnaire hooks |
| `apps/web/src/lib/pi/handle-chat-turn.ts` | Server turn coordinator managing local agent session lifecycles |
| `apps/web/src/lib/pi/server-chat-stream.ts` | Normalizer translating raw Pi agent events into wire `ChatStreamEvent` frames |

## Entry points for modification

- **Adding a new chat stream event:** Add the type to `ChatStreamEvent` in `packages/pi-protocol/src/chat-protocol.ts`, update `ChatStreamEventSchema` in `packages/pi-protocol/src/chat-protocol.zod.ts`, handle the frame in `apps/web/src/lib/pi/server-chat-stream.ts`, and update `applyChatStreamEvent` in `apps/web/src/lib/pi/chat-stream-state.ts`.
- **Modifying tool sets per mode:** Update `MODE_TOOL_CATALOG` in `apps/web/src/lib/pi/mode-context-prompts.ts` and verify allowlist assertions in `apps/web/src/lib/pi/plan-mode.ts`.
- **Extending slash commands:** Add recognized commands in `apps/web/src/lib/pi/slash-commands.ts` and connect UI triggers in `apps/web/src/lib/pi/use-local-slash-actions.ts`.
- **Adding new tool card renderers:** Register new tool UI components in `packages/hax-design/src/components/fleet-pi/pi/tool-renderers.tsx` and map them into `FleetPiToolRenderer`.

## Related links

- [Chat API](apps--web--chat-api) for complete endpoint signatures, request schemas, and streaming contracts.
- [Chat runtime](systems--chat-runtime) for internal turn orchestration, session caches, and queue mechanics.
- [Agent elements](packages--hax-design--agent-elements) for presentation primitives, message turn layouts, and markdown rendering.
- [Transcript and events](primitives--transcript-and-events) for message models, part representations, and stream frame primitives.
- [Settings and providers](features--settings-and-providers) for provider credentials, model discovery, and settings persistence.
- [Chat](features--chat) for the detailed end-to-end conversation flow.
- [Modes and plan mode](features--modes-and-plan-mode) for mode constraints, plan card decision trees, and command policies.
