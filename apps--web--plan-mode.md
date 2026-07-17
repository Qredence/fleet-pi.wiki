# Plan mode

Plan mode is a read-only exploration mode for safe code analysis. It restricts Pi to a set of read-only tools and injects a system prompt that instructs the agent to produce numbered plans before making changes. Plan mode is separate from Agent mode (full tool access) and Harness mode (agent-workspace management).

## Purpose

Plan mode lets users explore code, ask questions, and get structured plans without the risk of unintended file mutations. Plans are surfaced as `tool-PlanWrite` cards in the chat transcript with approve/execute/refine options.

## Directory layout

```
apps/web/src/lib/pi/
├── plan-mode.ts             Pi extension factory, mode switching, tool allowlist
├── plan-state.ts            Plan mode state machine (PlanModeState)
├── plan-parser.ts           Extracts todo items and [DONE:n] tags from assistant text
├── plan-questionnaire.ts    Questionnaire tool registration for plan mode
├── context-filter.ts        Mode context message filtering
└── command-policy.ts        Bash command safety evaluator for plan mode
```

## Key abstractions

| Abstraction | File | Role |
|---|---|---|
| `PlanModeState` | `plan-state.ts` | State machine: `enabled`, `executing`, `todos`, `pendingDecision` |
| `createPlanModeExtension` | `plan-mode.ts` | Pi extension factory that registers plan mode hooks |
| `applyPlanMode` | `plan-mode.ts` | Applies mode to an existing runtime (switches tool allowlist and context) |
| `CHAT_TOOL_ALLOWLIST` | `plan-mode.ts` | Complete list of tools allowed in Agent mode |
| `PLAN_MODE_TOOLS` | `plan-mode.ts` | Read-only tools allowed in Plan mode |
| `isSafeCommand` | `plan-mode.ts` | Delegates to `command-policy.ts` for bash safety checks |
| `extractTodoItems` | `plan-parser.ts` | Parses numbered steps from assistant text after a "Plan:" header |
| `extractDoneSteps` | `plan-parser.ts` | Parses `[DONE:n]` tags from execution text |
| `registerPlanQuestionnaireTool` | `plan-questionnaire.ts` | Registers the `questionnaire` tool for asking clarifying questions |

## How it works

### Tool allowlist

Three tool sets are defined in `plan-mode.ts`:

```
PLAN_MODE_TOOLS = [
  "read", "bash", "grep", "find", "ls",
  "questionnaire",
  "project_inventory", "workspace_index", "workspace_improver",
  "autocontext_status", "autocontext_scenarios", "autocontext_runtime_snapshot",
  "web_search", "code_search", "get_search_content",
]

HARNESS_MODE_TOOLS = [
  ...PLAN_MODE_TOOLS,
  "workspace_write", "resource_install", "web_fetch",
  "daytona_get_status", "preview_url",
  "fetch_content",
]

NORMAL_MODE_TOOLS = [
  ...HARNESS_MODE_TOOLS,
  "edit", "write",
  "init_experiment", "run_experiment", "log_experiment",
  "autocontext_judge", "autocontext_improve", "autocontext_queue",
  "subagent",
]
```

`CHAT_TOOL_ALLOWLIST` is the full super-set used as the registry for tool drift detection. Individual modes restrict which subset the agent can call.

### Pi extension hooks

`createPlanModeExtension()` registers a Pi extension factory that hooks into four Pi events:

1. **`tool_call`** -- Blocks `edit`/`write` in Harness mode and unsafe bash commands in Plan/Harness modes by delegating to `command-policy.ts`.
2. **`context`** -- Filters mode-context messages to keep only the active mode's custom-type message (plan-mode-context, plan-execution-context, harness-mode-context, or agent-mode-context) using `keepLastCustomType`.
3. **`before_agent_start`** -- Injects a mode-specific system message before each agent turn:
   - **Plan mode**: Read-only instructions, lists allowed tools, asks for a numbered "Plan:".
   - **Execute mode**: Lists remaining plan steps, instructs the agent to execute them in order, includes `[DONE:n]` tagging.
   - **Harness mode**: Agent-workspace management instructions with allowed tools.
   - **Agent mode**: Normal coding instructions with OpenUI prompt.
4. **`turn_end`** -- If executing a plan, parses `[DONE:n]` tags from the assistant's response and updates plan progress.

### State machine (`PlanModeState`)

Defined in `plan-state.ts`, the state tracks:

```
PlanModeState {
  enabled: boolean           // Plan mode active (read-only)
  executing: boolean         // Executing an approved plan (full tools)
  todos: TodoItem[]          // Numbered step items
  pendingDecision: boolean   // Awaiting user approve/refine/execute
  pendingDecisionToolCallId: string | undefined
}
```

Transitions:

| Action | From | To | Effect |
|---|---|---|---|
| Switch to plan mode | Any | `enabled=true` | Read-only tools, plan instruction injected |
| Agent creates plan | Plan mode | `pendingDecision=true` | Plan extracted, decision tool card shown |
| User selects "Execute" | `pendingDecision` | `executing=true, enabled=false` | Full tools, plan context injected |
| User selects "Refine" | `pendingDecision` | `enabled=true` | Stay in plan mode, refine prompt sent |
| User selects "Stay" | `pendingDecision` | `enabled=true` | Stay in plan mode, no changes |
| All steps done | `executing` | `executing=false` | Plan marked complete |
| Switch to agent mode | Any | `enabled=false, executing=false` | Full tools, normal agent context |

### Plan extraction (`plan-parser.ts`)

When the assistant responds in plan mode, `extractTodoItems` looks for a "Plan:" header and parses numbered items:

```
Plan:
1. First step
2. Second step
```

Each item is cleaned (strip markdown, remove leading verbs) and stored as a `TodoItem` with `step`, `text`, and `completed` boolean.

During execution, `extractDoneSteps` parses `[DONE:n]` tags from the assistant's response to mark steps as completed. `markCompletedSteps` mutates the todo list in place.

### Plan decision tool card

When `pendingDecision` is true, `createPlanToolPart` generates a `tool-PlanWrite` part with:

- `status: "awaiting_approval"` -- Shows approve/execute/refine/stay buttons.
- `plan.todos` -- The numbered steps.
- `plan.summary` -- Formatted checklist for display.

The client renders this as a plan card. User actions are sent via `POST /api/chat/question` with the tool call ID prefixed by `plan-mode-decision-`.

### Question answering

The questionnaire tool (`plan-questionnaire.ts`) registers a Pi tool called `questionnaire` that presents the user with structured questions (multiple choice with optional free text). The server uses the `pendingQuestions` map to correlate Pi's question with the user's answer via `POST /api/chat/question`.

Plan decisions (approve/execute/refine) are handled separately via `isPlanDecisionToolCall` which checks for the `plan-mode-decision-` prefix. Both flows converge at `answerChatQuestion` in `server-runtime.ts`.

### Bash command safety (`command-policy.ts`)

The `evaluatePlanCommand` function checks bash commands against a read-only policy. Commands that mutate files, access networks, or execute arbitrary code are blocked. The exact rules are defined in `command-policy.ts` (not shown here, but the plan mode extension calls `isSafeCommand` which delegates to it).

### Plan persistence

Plan state is persisted to the Pi session file as custom entries with type `plan-mode`. On session resume, `restorePlanState` reads the most recent plan-mode entry and reattaches a `tool-PlanWrite` part to the last assistant message. This ensures plan cards survive page refresh.

## Integration points

- **`@earendil-works/pi-coding-agent`** -- Pi's `ExtensionAPI` for hooking into Pi events (tool_call, context, before_agent_start, turn_end).
- **`apps/web/src/lib/pi/server-runtime.ts`** -- `answerChatQuestion` dispatches plan decisions to `answerPlanDecision`.
- **`apps/web/src/lib/pi/server-chat-stream.ts`** -- `finalizeAssistantTurn` calls `finalizePlanTurn` to attach plan parts to the done event.
- **`apps/web/src/lib/pi/handle-chat-turn.ts`** -- Orchestration loop emits initial plan events and calls `createPlanEvent` for plan state changes.
- **`apps/web/src/routes/api/chat/question.ts`** -- HTTP endpoint that bridges user answers to `answerChatQuestion`.
- **`packages/hax-design/`** -- Chat components render `tool-PlanWrite` parts as plan cards with decision buttons.

## Entry points for modification

| Task | File(s) |
|---|---|
| Add/modify plan mode tools | `plan-mode.ts` (tool allowlist constants) |
| Change plan state transitions | `plan-state.ts` |
| Modify plan extraction logic | `plan-parser.ts` |
| Change questionnaire behavior | `plan-questionnaire.ts` |
| Modify bash command policy | `command-policy.ts` |
| Change mode context injection | `plan-mode.ts` (before_agent_start handler) |
| Modify plan card rendering | `packages/hax-design/src/components/agent-elements/` |
| Change plan persistence format | `plan-state.ts` (persistPlanState/restorePlanState) |

## Key source files

| File | Purpose |
|---|---|
| `apps/web/src/lib/pi/plan-mode.ts` | Extension factory, tool allowlist, mode switching |
| `apps/web/src/lib/pi/plan-state.ts` | State machine, plan event/part creation |
| `apps/web/src/lib/pi/plan-parser.ts` | Todo extraction from text and `[DONE:n]` tagging |
| `apps/web/src/lib/pi/plan-questionnaire.ts` | Questionnaire tool for clarifying questions |
| `apps/web/src/lib/pi/command-policy.ts` | Bash command safety evaluation |
| `apps/web/src/lib/pi/context-filter.ts` | Mode context message filtering |

## See also

- [Web application](apps--web) -- Overview of the web app
- [Chat API](apps--web--chat-api) -- Question endpoint and plan decision flow
- [Pi integration](apps--web--pi-integration) -- Runtime lifecycle and plan mode extension registration
