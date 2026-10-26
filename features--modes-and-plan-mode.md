# Modes and plan mode

Active contributors: Zachary Bensalem

Fleet Pi governs autonomous coding through explicit operational modes. Rather than granting unrestricted tool execution to every prompt, the workspace segregates agent interactions into three distinct modes: **Agent**, **Plan**, and **Harness**. Each mode enforces a dedicated tool allowlist, injects specific architectural constraints into the model context, and enforces strict boundary policies on filesystem mutations and shell commands.

## Purpose

Unrestricted coding agents risk introducing unintended file edits, executing destructive shell commands, or modifying their own durable configuration without human review. Fleet Pi solves this by:

- Restricting exploratory and architectural analysis to read-only tool sets in **Plan** mode.
- Formatting proposed architectural changes into a structured **Plan Card** with an explicit user decision gate (**Execute**, **Refine**, or **Stay in plan mode**).
- Tracking plan execution progress through automatic `[DONE:n]` step extraction as the agent implements code.
- Providing human-in-the-loop clarification at any point using the asynchronous **Questionnaire** tool.
- Securing the agent's durable memory and self-improvement layer in **Harness** mode, enforcing mutation tiers and prohibiting general repository file overwrites.

## Key abstractions

| Abstraction | Wire or domain representation | Primary location | Purpose |
| --- | --- | --- | --- |
| **`ChatMode`** | `"agent"` \| `"plan"` \| `"harness"` | `packages/pi-protocol/src/chat-protocol.ts` | The active operational mode governing the turn |
| **`PlanModeState`** | `{ enabled, executing, todos, pendingDecision, pendingDecisionToolCallId }` | `apps/web/src/lib/pi/plan-state.ts` | Internal state machine tracking active plan steps and decision status |
| **`ChatPlanTodo`** | `{ step: number, text: string, completed: boolean }` | `packages/pi-protocol/src/chat-protocol.ts` | Individual numbered todo item extracted from the plan |
| **`ChatPlanAction`** | `"execute"` \| `"refine"` | `packages/pi-protocol/src/chat-protocol.ts` | Action payload dispatched when resolving a pending plan decision |
| **`CommandPolicyResult`**| `{ allowed: boolean, reason?: string }` | `apps/web/src/lib/pi/command-policy.ts` | Decision record approving or rejecting a bash shell command |
| **`MutationTier`** | `"free"` \| `"rationale-required"` \| `"protected"` | `apps/web/src/lib/pi/mutation-tier.ts` | Classification of workspace paths controlling write permissions |
| **`PendingQuestion`** | `{ resolve, reject, toolCallId }` | `apps/web/src/lib/pi/plan-questionnaire.ts` | Server-side promise pausing the agent turn until human feedback arrives |

## How it works

### The three operational modes

```mermaid
graph TD
    subgraph Modes["Operational Modes"]
        AgentMode["Agent Mode<br/>(Normal Implementation)"]
        PlanMode["Plan Mode<br/>(Read-Only Exploration)"]
        HarnessMode["Harness Mode<br/>(Workspace & Pi Adaptation)"]
    end

    subgraph Boundaries["Tool and System Boundaries"]
        AgentTools["Full Repository Tools:<br/>edit, write, read, bash,<br/>subagents, experiments"]
        PlanTools["Read-Only Tools:<br/>read, grep, find, ls,<br/>read-only bash, questionnaire"]
        HarnessTools["Workspace-Scoped Tools:<br/>workspace_write, resource_install,<br/>read, read-only bash, web fetch"]
    end

    subgraph State["Plan Lifecycle"]
        PlanDraft["Agent proposes Plan: steps"]
        DecisionGate{"Plan Card Review<br/>(Execute / Refine / Stay)"}
        Execution["Execute: Switch to Agent Mode<br/>Track [DONE:n] progress"]
    end

    AgentMode --> AgentTools
    PlanMode --> PlanTools
    HarnessMode --> HarnessTools

    PlanMode --> PlanDraft
    PlanDraft --> DecisionGate
    DecisionGate -->|Execute| Execution
    Execution --> AgentMode
    DecisionGate -->|Refine| PlanMode
    DecisionGate -->|Stay| PlanMode
```

1. **Agent mode:** The standard development mode. The agent has access to all repository tools (`edit`, `write`, `read`, full `bash`, `subagent`, `init_experiment`, `run_experiment`). Mutations targeting `agent-workspace/` are checked against mutation tiers to prevent accidental corruption of system prompts or benchmark evaluations.
2. **Plan mode:** A strictly non-mutating mode. The agent cannot use `edit` or `write` tools. Bash execution is filtered through an allowlist of read-only utilities. The agent explores the repository, identifies dependencies, and writes a numbered implementation plan.
3. **Harness mode:** Dedicated to configuring Fleet Pi's own adaptive layer in `agent-workspace/`. General repository mutation tools (`edit`, `write`) are disabled to prevent accidental code changes. The agent uses `workspace_write` (with mandatory rationales for protected paths) and `resource_install` to install skills, prompt templates, and TypeScript extensions.

### Per-mode tool allowlists

The tool set is configured dynamically at runtime using `session.setActiveToolsByName()` in `apps/web/src/lib/pi/plan-mode.ts`. Tool names are filtered from the master catalog defined in `apps/web/src/lib/pi/mode-context-prompts.ts`:

| Tool | Plan Mode | Harness Mode | Agent Mode | Description |
| --- | :---: | :---: | :---: | --- |
| `read` | Yes | Yes | Yes | Reads file contents across repository and workspace |
| `bash` | Filtered | Filtered | Allowed | Executes shell commands (strictly read-only in Plan/Harness) |
| `edit` / `write` | **Blocked** | **Blocked** | Yes | Mutates repository files (never available in Plan or Harness) |
| `grep` / `find` / `ls` | Yes | Yes | Yes | File inspection and pattern matching |
| `questionnaire` | Yes | Yes | Yes | Prompts user for interactive clarification or plan decisions |
| `workspace_write` | No | Yes | Yes | Writes files into `agent-workspace/` with tier enforcement |
| `resource_install` | No | Yes | Yes | Installs Pi skills, prompts, extensions, or packages |
| `web_search` / `code_search` | Yes | Yes | Yes | Queries remote search engines and public code |
| `fetch_content` | **Blocked** | Yes | Yes | Fetches remote web pages and repositories (can clone to `/tmp`) |
| `subagent` | No | No | Yes | Spawns background worker agents |
| `project_inventory` / `workspace_index` | Yes | Yes | Yes | Inspects indexed project metadata and workspace symbols |

`fetch_content` is deliberately blocked in Plan mode because it can clone Git repositories into `/tmp/`, violating Plan mode's zero-side-effect guarantee.

### Bash command policy

In Plan and Harness modes, every shell execution is intercepted by the plan mode extension and evaluated by `evaluatePlanCommand` in `apps/web/src/lib/pi/command-policy.ts`:

- **Blocked syntax:** Command chaining (`;`, `&&`, `||`), shell execution wrappers (`bash -c`, `sh -c`), language runtime eval (`node -e`, `python -c`), process substitution (`<()`, `>()`), command substitution (`$()`, backticks), and redirects (`>`, `>>`) are strictly blocked.
- **Blocked mutating binaries:** Commands such as `rm`, `mv`, `cp`, `mkdir`, `touch`, `chmod`, `chown`, `kill`, `sudo`, `dd`, `systemctl`, and editor launchers (`vim`, `nano`, `code`) are rejected.
- **Blocked network utilities:** `curl`, `wget`, `nc`, `ssh`, `rsync`, and `scp` are blocked to prevent external exfiltration or unverified asset downloading.
- **Restricted Git commands:** Git is permitted only with read-only subcommands: `status`, `log`, `diff`, `show`, `branch`, `remote`, `ls-files`, `ls-tree`, and `config --get`. Any write operation (`commit`, `checkout`, `push`, `clean`) is blocked.
- **Restricted package managers:** `pnpm`, `npm`, `yarn`, and `cargo` are permitted only for inspect actions (`list`, `ls`, `why`). Install and run subcommands are blocked.
- **Allowed inspection binaries:** Standard POSIX read tools pass: `cat`, `head`, `tail`, `grep`, `find`, `ls`, `pwd`, `echo`, `wc`, `sort`, `uniq`, `diff`, `stat`, `du`, `df`, `tree`, `which`, `env`, `ps`, `jq`, `rg`, `fd`, `bat`, `eza`.

When a command is blocked, the extension returns a detailed diagnostic reason directly to the model as a tool error rather than throwing an unhandled exception, allowing the model to correct its approach gracefully.

### Mode context injection

To ensure models understand their operational boundaries across multi-turn sessions, the plan mode extension listens to the `before_agent_start` hook and injects an invisible system message:

1. **`plan-mode-context`:** Injected when `enabled === true`. Explains the read-only sandbox, lists allowed tools, and instructs the agent to structure its response with a `Plan:` header followed by numbered steps.
2. **`plan-execution-context`:** Injected when `executing === true`. Injects the remaining uncompleted todo items and instructs the model to include `[DONE:n]` tags upon completing each step.
3. **`harness-mode-context`:** Injected when `mode === "harness"`. Provides guidelines for aligning durable state with `@earendil-works/pi-coding-agent`, emphasizes using `workspace_write` with rationales, and forbids general repository file mutations.
4. **`agent-mode-context`:** Injected for standard implementation turns, reminding the model to consult `agent-workspace/system/constraints.md` before making architectural workspace changes.

To prevent token exhaustion from stacked context frames, the extension's `context` hook uses `filterModeContextMessages` (`apps/web/src/lib/pi/context-filter.ts`) to retain only the single most recent mode context message in the conversation history.

### Plan extraction and parsing

When the agent responds in Plan mode, `apps/web/src/lib/pi/plan-parser.ts` scans the output text:

- `extractTodoItems` looks for a case-insensitive `Plan:` header (supporting markdown formatting like `**Plan:**`) followed by numbered steps (`1. First step`, `2. Second step`).
- `cleanStepText` formats each step by stripping bold asterisks and backticks, trimming leading imperative verbs (`Run`, `Use`, `Execute`), capitalizing the initial letter, and capping length to 50 characters for clean UI rendering.
- The parsed steps are converted into `ChatPlanTodo` items (`{ step, text, completed: false }`) and saved into `PlanModeState`.

### The Plan Card UI and decision flow

At the conclusion of a Plan mode turn, `finalizePlanTurn` in `apps/web/src/lib/pi/plan-mode.ts` assigns a stable decision ID (`plan-mode-decision-<assistantId>`), marks `pendingDecision: true`, and emits a `tool-PlanWrite` tool part alongside a `plan` event.

The browser renders `PlanTool` (`packages/hax-design/src/components/agent-elements/tools/plan-tool.tsx`):

- **Header & summary:** Displays the plan title, file name (`plan-working.md`), completion badge (`0/N complete`), and an expandable markdown summary.
- **Todo checklist:** Renders each numbered step with interactive status checkboxes.
- **Decision actions:** When awaiting review, the card presents three action buttons:
  - **Execute:** Dispatches `POST /api/chat/question` with `selectedIds: ["execute"]`. The server updates `PlanModeState` to `executing: true`, switches the mode to `agent`, re-enables `NORMAL_MODE_TOOLS`, and prompts the session to begin implementation.
  - **Refine:** Opens an inline text area where the user provides feedback. The server keeps `enabled: true`, updates the prompt with the user's instructions, and re-invokes the agent in Plan mode.
  - **Stay in plan mode:** Sets `approved: true` on the card without switching modes or dispatching implementation turns, leaving the developer in Plan mode for further exploration.

### Execution progress tracking with `[DONE:n]`

When a plan is approved for execution:

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Browser
    participant QuestionRoute as /api/chat/question
    participant PlanExt as Plan Mode Extension
    participant ChatRoute as /api/chat
    participant Model as Pi LLM

    User->>Browser: Clicks "Execute" on Plan Card
    Browser->>QuestionRoute: POST {toolCallId, answer: {selectedIds:["execute"]}}
    QuestionRoute->>PlanExt: answerPlanDecision()
    Note over PlanExt: sets executing=true, mode="agent"<br/>applies NORMAL_MODE_TOOLS
    QuestionRoute-->>Browser: {ok:true, mode:"agent", planAction:"execute"}

    Browser->>ChatRoute: POST /api/chat {message: "Execute the plan", mode:"agent", planAction:"execute"}
    ChatRoute->>Model: Injects [EXECUTING PLAN] context with todo items
    Model-->>ChatRoute: Generates edits & outputs "...completed step 1 [DONE:1]"
    PlanExt->>PlanExt: turn_end hook calls derivePlanExecutionProgress()
    Note over PlanExt: Marks step 1 complete<br/>Appends "plan-mode" custom entry
    ChatRoute-->>Browser: Emits "plan" event {completed: 1, total: 3}
    Browser->>Browser: Checkbox for step 1 updates to checked
```

- During plan execution, the agent emits `[DONE:n]` tags in its responses after finishing corresponding steps.
- The `turn_end` extension hook runs `derivePlanExecutionProgress`, matching tags with regular expressions (`/\[DONE:(\d+)\]/gi`).
- Matching todos are marked `completed: true`. The server emits a `plan` stream event, dynamically checking off items in the browser's Plan Card.
- When all steps are marked complete, `executing` transitions to `false`, and the plan card reflects a 100% completion state.

### Questionnaire flow

The `questionnaire` tool in `apps/web/src/lib/pi/plan-questionnaire.ts` provides a structured channel for agent-initiated queries:

1. When the agent calls `questionnaire`, execution halts and creates a deferred Promise stored in `pendingQuestions: Map<string, PendingQuestion>`.
2. The turn stream emits a `tool-Question` part containing questions, predefined option chips, and free-text inputs.
3. The browser's `usePendingQuestionBar` detects the pending question and presents an interactive bar above the composer.
4. When the user responds, `POST /api/chat/question` routes the answer to `resolveQuestionnaireAnswer`.
5. The promise resolves with the answer data, and the agent continues its execution stream.

### Plan persistence and session recovery

Plan state is durable across browser restarts:

- Whenever `PlanModeState` changes (plan extraction, decision resolution, or step completion), `persistPlanState` appends a custom entry to the Pi JSONL session log (`customType: "plan-mode"`).
- When a user refreshes the page or reopens a session, `restorePersistedPlanState` reads the last `plan-mode` custom entry from the session manager.
- The restored state hydrates the transcript, reconstructing the Plan Card with all previously completed checkboxes and approval states intact.

### Harness mode and workspace constraints

Harness mode is specialized for modifying Fleet Pi's internal `agent-workspace/` architecture. To maintain workspace integrity:

- General repository mutations via `edit` or `write` are blocked.
- Workspace writes must use `workspace_write`, which validates against `classifyTier` in `apps/web/src/lib/pi/mutation-tier.ts`:
  - **`free` tier:** `scratch/`, `artifacts/traces/`, `artifacts/reports/`, and `memory/daily/` can be written freely.
  - **`rationale-required` tier:** `memory/project/`, `plans/`, `skills/`, and `pi/` require an explicit `rationale` parameter explaining the modification.
  - **`protected` tier:** `system/` and `evals/` require both a rationale and an explicit `override: true` flag.
- Bash commands attempting to bypass tools (e.g. `rm -rf agent-workspace/system/`) are caught and blocked by `blockProtectedBashMutation` in `apps/web/src/lib/pi/command-policy.ts`.

## Integration points

- **Mode switching UI:** `ModeSelector` in `packages/hax-design/src/components/agent-elements/input/mode-selector.tsx` embedded in `FleetPiInputBar`.
- **Plan card rendering:** `PlanTool` in `packages/hax-design/src/components/agent-elements/tools/plan-tool.tsx`.
- **Questionnaire bar:** `InputQuestionBar` in `packages/hax-design/src/components/agent-elements/input/question-bar.tsx` powered by `usePendingQuestionBar`.
- **Plan mode extension:** Registered with Pi runtime via `createPlanModeExtension` in `apps/web/src/lib/pi/plan-mode.ts`.
- **Turn finalization:** `finalizePlanTurn` in `apps/web/src/lib/pi/server-chat-stream.ts`.
- **API routes:** `POST /api/chat` and `POST /api/chat/question`.

## Key source files

| File | Purpose |
| --- | --- |
| `apps/web/src/lib/pi/plan-mode.ts` | Plan mode extension, tool filtering, state persistence, and turn finalizers |
| `apps/web/src/lib/pi/plan-state.ts` | State machine definitions, transitions, and decision resolution handlers |
| `apps/web/src/lib/pi/plan-parser.ts` | String parsing for `Plan:` headers, numbered todos, and `[DONE:n]` tags |
| `apps/web/src/lib/pi/plan-questionnaire.ts` | Asynchronous questionnaire tool and pending question promise map |
| `apps/web/src/lib/pi/command-policy.ts` | Strict allowlist and regex safety policy for bash commands |
| `apps/web/src/lib/pi/mode-context-prompts.ts` | System prompts and tool catalogs injected per operational mode |
| `apps/web/src/lib/pi/mutation-tier.ts` | Path classification for `agent-workspace/` write governance |
| `apps/web/src/lib/pi/context-filter.ts` | Context deduplication keeping only the latest mode context message |
| `packages/hax-design/src/components/agent-elements/tools/plan-tool.tsx` | Interactive Plan Card rendering todos, summaries, and action buttons |
| `apps/web/src/lib/pi/use-pi-chat-plan-decisions.ts` | Client message transformer binding action handlers to plan parts |

## Entry points for modification

- **Adding a new read-only bash command:** Add the binary name to `READ_ONLY_COMMANDS` in `apps/web/src/lib/pi/command-policy.ts`.
- **Adding tools to a mode:** Update the tool's `modes` list in `MODE_TOOL_CATALOG` (`apps/web/src/lib/pi/mode-context-prompts.ts`).
- **Modifying the plan prompt format:** Adjust `buildModeContextMessage` in `apps/web/src/lib/pi/mode-context-prompts.ts` and update parsing expressions in `apps/web/src/lib/pi/plan-parser.ts`.
- **Customizing mutation tiers:** Add path patterns to `FREELY_MUTABLE`, `RATIONALE_REQUIRED`, or `PROTECTED` in `apps/web/src/lib/pi/mutation-tier.ts`.

## Related links

- [Chat API](apps--web--chat-api) for `/api/chat` and `/api/chat/question` endpoint parameters.
- [Chat runtime](systems--chat-runtime) for runtime session lifecycle and turn orchestration.
- [Agent elements](packages--hax-design--agent-elements) for plan card and question bar presentation primitives.
- [Transcript and events](primitives--transcript-and-events) for custom entry session storage and plan event schemas.
- [Settings and providers](features--settings-and-providers) for configuring models and tool settings.
- [Chat](features--chat) for the end-to-end conversation flow and streaming UI.
