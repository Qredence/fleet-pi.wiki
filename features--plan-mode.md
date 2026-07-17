# Plan mode

Plan mode is a read-only exploration mode for safe code analysis. When activated, the Pi agent receives restricted tools and a context prompt that instructs it to create structured numbered plans. Users can review, execute, or refine plans before committing to changes.

## Purpose

Provide a safe environment where users can ask the agent to explore code, analyze architecture, and produce structured plans -- without risk of unintended file mutations or destructive commands.

## Key source files

| File | Role |
|---|---|
| `apps/web/src/lib/pi/plan-mode.ts` | Pi extension registration, mode context injection, tool allowlisting |
| `apps/web/src/lib/pi/plan-state.ts` | Plan state machine: enable/disable, execute, resolve decisions |
| `apps/web/src/lib/pi/plan-parser.ts` | Parses numbered plan steps and `[DONE:n]` tags from assistant text |
| `apps/web/src/lib/pi/plan-questionnaire.ts` | Questionnaire tool that asks users clarifying questions |
| `apps/web/src/lib/pi/command-policy.ts` | Bash command safety evaluation for plan/harness mode |

## How it works

### Mode activation

The browser sends a chat message with `mode: "plan"`. On the server, `applyPlanMode()` is called with the session runtime. This function:

1. Sets the chat mode for the session in a `BoundedSessionMap<ChatMode>`.
2. Calls `applyPlanModeSelection()` to update the `PlanModeState` state machine.
3. Calls `setActiveToolsForState()` to restrict the Pi agent's tool set.
4. Injects a `before_agent_start` context message with the plan mode instructions.

### Tool allowlisting

Plan mode restricts the agent to read-only tools:

```
PLAN_MODE_TOOLS = [
  "read", "bash", "grep", "find", "ls", "questionnaire",
  "project_inventory", "workspace_index",
  "autocontext_status", "autocontext_scenarios", "autocontext_runtime_snapshot",
  "web_search", "code_search", "get_search_content",
]
```

Bash commands are further constrained by a command policy evaluator (`evaluatePlanCommand`) that blocks network access, shell execution, command substitution, redirection, and file/process mutation.

### Plan state machine

Plan state is tracked per session in a `PlanModeState` structure:

```typescript
type PlanModeState = {
  enabled: boolean         // plan mode is active
  executing: boolean       // plan is being executed
  todos: TodoItem[]        // parsed plan steps
  pendingDecision: boolean // awaiting user decision on the plan
  pendingDecisionToolCallId?: string
}
```

The state machine transitions through these states:

1. **Refine** (`planAction === "refine"` or `mode === "plan"`): `enabled = true`, `executing = false`. The agent reads-only and can update the plan.
2. **Awaiting approval** (`pendingDecision = true`): After the agent produces a plan, the state enters pending decision. The UI shows the plan with execute/stay/refine buttons.
3. **Execute** (`planAction === "execute"`): `enabled = false`, `executing = true`. Full agent tools are enabled. The agent executes the plan step by step.
4. **Complete**: All todos marked completed. `executing` becomes false.

### Plan parsing

When the assistant produces text containing a `Plan:` header followed by numbered items, `plan-parser.ts` extracts them:

```markdown
Plan:
1. First step description
2. Second step description
```

The `extractTodoItems()` function finds the `Plan:` header via regex, then parses numbered items (`^\s*(\d+)[.)]\s+`). Each step is cleaned with `cleanStepText()` which strips bold markers, backticks, and leading action verbs, then truncates to 50 characters.

### Question/answer flow

Plan mode includes a `questionnaire` tool that allows the agent to ask the user clarifying questions before producing a plan. The tool:

1. Registers via `registerPlanQuestionnaireTool()` in `plan-questionnaire.ts`.
2. Accepts one or more questions with options, labels, and optional custom answers.
3. Suspends execution until the user answers through the InputBar Question bar.
4. Returns the answer as tool output to the agent.

The `pendingQuestions` map tracks in-flight questions per tool call ID. Answers are resolved via `resolveQuestionnaireAnswer()` which is called from the `/api/chat/question` endpoint.

### Execute/refine/stay decisions

When the agent produces a plan, the state enters `pendingDecision = true`. The browser receives a `tool-PlanWrite` part with:

```typescript
{
  action: "create",
  pendingDecision: true,
  plan: {
    id: assistantId,
    title: "Execution plan",
    status: "awaiting_approval",
    todos: [...]
  }
}
```

The UI renders plan action buttons:

- **Execute**: Calls `answerQuestion()` with `selectedIds: ["execute"]`. The server transitions to executing mode, switches to agent mode, and returns an instruction to execute the first step.
- **Refine**: Calls `answerQuestion()` with `selectedIds: ["refine"]` and optional free-form text. The server stays in plan mode and sends the refinement text back to the agent.
- **Stay**: Simply keeps the plan in place without action.

### Plan execution progress

During execution, the agent emits `[DONE:n]` tags as it completes steps. The `extractDoneSteps()` function parses these tags, and `markCompletedSteps()` updates the todos array. When all steps are complete, `executing` becomes false.

The `turn_end` Pi extension event calls `derivePlanExecutionProgress()` to detect `[DONE:n]` tags and persist updated state back to the Pi session entry.

### Harness mode

A related mode called "harness" is designed for managing the agent workspace architecture. It uses `HARNESS_MODE_TOOLS` which falls between plan and agent: it allows `workspace_write` and `resource_install` but blocks general mutation tools like `edit` and `write`.

### Pi extension design

The entire plan mode is implemented as a Pi extension registered via `createPlanModeExtension()`. It hooks into four Pi lifecycle events:

- **`tool_call`**: Intercepts bash commands to enforce read-only policy.
- **`context`**: Filters mode context messages so only the active mode's context is injected.
- **`before_agent_start`**: Injects the mode-specific system prompt (plan, execute, harness, or agent).
- **`turn_end`**: Detects completion progress and persists plan state.

## Integration points

- **Chat mode selector**: The browser InputBar includes an Agent/Plan mode toggle that sends `mode: "plan"` with each message.
- **Plan UI component**: The plan renderer in `packages/hax-design/src/components/agent-elements/` processes `tool-PlanWrite` parts and shows actionable plan cards.
- **Question bar**: The `/api/chat/question` endpoint bridges the questionnaire tool's pending questions with the InputBar's question input mode.
- **Pi runtime**: Plan state is persisted in Pi session entries as custom entries with `customType: "plan-mode"`.

## Entry points for modification

- To add or remove tools from a mode's allowlist: edit the tool arrays in `apps/web/src/lib/pi/plan-mode.ts`.
- To change plan parsing logic: edit `apps/web/src/lib/pi/plan-parser.ts`.
- To modify the plan state machine transitions: edit `apps/web/src/lib/pi/plan-state.ts`.
- To change the questionnaire tool behavior: edit `apps/web/src/lib/pi/plan-questionnaire.ts`.
- To adjust bash command safety rules: edit `apps/web/src/lib/pi/command-policy.ts`.
