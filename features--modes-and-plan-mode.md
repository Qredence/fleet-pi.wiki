# Modes and plan mode

Active contributors: Zachary Bensalem

A chat session runs in Agent, Plan, or Harness. The mode decides which tools are active, which context message is injected before each turn, and whether a numbered plan gates the work. Plan is read-only exploration; Harness is agent-workspace maintenance.

## Purpose

- Narrow the active tool set so Plan mode cannot mutate files or reach the network.
- Inject a mode-specific message stating constraints and output format.
- Turn a `Plan:` list into a `tool-PlanWrite` card with Execute, Refine, and Stay.
- Re-ask through `questionnaire` when intent is unclear.

## Mode tool policy

Agent is the default and carries full tool access; Plan is read-only; Harness is workspace architecture work.

![Fleet Pi mode selector](../images/web-mode-switcher.png)

Derived from `MODE_TOOL_CATALOG` in `apps/web/src/lib/pi/mode-context-prompts.ts`, where each entry lists the modes allowed to call it.

| Tool group | Agent | Plan | Harness |
| --- | --- | --- | --- |
| `read`, `bash` | yes, tier-guarded | read-only bash | read-only bash |
| `edit`, `write` | yes | no | no |
| `grep`, `find`, `ls` | no (use `bash`) | yes | yes |
| `workspace_write`, `resource_install` | yes | no | yes |
| `web_fetch`, `fetch_content` | yes | no | yes |
| `questionnaire`, `web_search`, `code_search`, `get_search_content`, `project_inventory`, `workspace_index`, `workspace_improver`, `autocontext_status`, `autocontext_scenarios`, `autocontext_runtime_snapshot` | yes | yes | yes |
| `autocontext_judge`, `autocontext_improve`, `autocontext_queue` | yes | no | no |
| `init_experiment`, `run_experiment`, `log_experiment` | yes | no | no |
| `subagent` | yes | no | no |
| `daytona_get_status`, `preview_url` | yes | no | yes |

`CHAT_TOOL_ALLOWLIST` in `apps/web/src/lib/pi/plan-mode.ts` is the creation-time set: `NORMAL_MODE_TOOLS` plus `grep`, `find`, `ls`, and `questionnaire`. Plan and Harness narrow it per turn and never add a tool the runtime was not built with.

## Key abstractions

| Name | Defined in | Meaning |
| --- | --- | --- |
| `PLAN_MODE_TOOLS`, `HARNESS_MODE_TOOLS`, `NORMAL_MODE_TOOLS` | `apps/web/src/lib/pi/mode-context-prompts.ts` | Filtered name lists, not copies of the catalog |
| `buildModeContextMessage(state, mode)` | same file | `{ customType, content }` for the active mode |
| `PlanModeState` | `apps/web/src/lib/pi/plan-state.ts` | `{ enabled, executing, todos, pendingDecision?, pendingDecisionToolCallId? }` |
| `applyPlanMode(runtime, mode, planAction)` | `apps/web/src/lib/pi/plan-mode.ts` | Applies selection, sets active tools, persists state |
| `createPlanModeExtension()` | same file | Registers `questionnaire`, blocking, filtering, turn hooks |
| `evaluatePlanCommand(command)` | `apps/web/src/lib/pi/command-policy.ts` | `{ allowed, reason }` for Plan and Harness bash |

## How it works

### Mode selection and state transitions

```mermaid
stateDiagram-v2
    [*] --> Agent
    Agent --> Plan: mode switch
    Plan --> Plan: assistant emits "Plan:" list
    Plan --> Agent: execute decision
    Plan --> Plan: refine or stay decision
    Agent --> Harness: mode switch
    Harness --> Agent: mode switch
    Plan --> Harness: mode switch
    Agent --> [*]: session disposed
```

`applyPlanMode` runs on every request that carries a mode: it reads the requested mode or falls back to `getChatMode(runtime)`, computes the next `PlanModeState` with `applyPlanModeSelection`, records the mode in a `BoundedSessionMap` capped at 1000 sessions, sets active tools with `setActiveToolsForState`, then calls `persistPlanState`, which appends a `plan-mode` custom entry through `runtime.session.sessionManager.appendCustomEntry`. `execute` clears `enabled` and sets `executing` when todos remain; `refine` and `plan` restore `enabled: true`; anything else is idle.

### What the model is told

`buildModeContextMessage` produces one of four custom messages named by `MODE_CONTEXT_CUSTOM_TYPES`: `agent-mode-context`, `plan-mode-context`, `plan-execution-context`, `harness-mode-context`. The extension appends the current one before `before_agent_start` and prunes older ones with `filterModeContextMessages` through `keepLastCustomType`, so a long session does not accumulate stale instructions.

The Plan message states the allowlist, that `edit` and `write` are unavailable, that bash is read-only, that `questionnaire` covers unclear intent, and that `agent-workspace/` architecture changes belong to Harness. It also fixes the format as a numbered list under a `Plan:` header. The plan-execution message lists remaining todos and asks for `[DONE:n]` after each.

### Read-only guarantees

Plan mode is enforced at three layers, not just by prompt. `setActiveToolsForState` replaces the active tools with `PLAN_MODE_TOOLS` for Plan and `HARNESS_MODE_TOOLS` for Harness. The `tool_call` hook then returns `{ block: true, reason }` for `edit` and `write` in Harness (`isGeneralMutationTool`, pointing at `workspace_write` and `resource_install`) and evaluates bash with `evaluatePlanCommand` in Plan and Harness. In Agent mode with plan idle, the same hook calls `enforceAgentWorkspaceMutation`, blocking `edit` and `write` through `rawWorkspaceMutationBlock` and bash through `blockProtectedBashMutation`, so raw tools stay out of `system/**` and `evals/**` even with full access.

`evaluatePlanCommand` in `apps/web/src/lib/pi/command-policy.ts` denies empty or non-string input, control characters other than tab, and commands over 10,000 characters. It rejects separators (`;`, `&&`, `||`), command substitution, redirects, process substitution, `bash -c`, `node -e`, mutating and network commands, mutating `find` actions, in-place `sed`, and `awk` with `system()`. Otherwise only a `READ_ONLY_COMMANDS` entry passes, `git` needs a `GIT_READ_ONLY_SUBCOMMANDS` entry with its extra checks, and a protected workspace path is denied.

### Plan events and the decision card

`finalizePlanTurn` branches on `planAction`. With `execute` it calls `updateExecutionProgress`, which marks `[DONE:n]` steps and clears `executing` once every todo is done. In `plan` mode it calls `updatePlanFromAssistantText`, extracting the `Plan:` items and setting `pendingDecision: true`, then `bindPlanDecisionToolCall` records the owning tool call id. Both branches return `{ state, planPart }` from `createPlanToolPart`. The `turn_end` hook also re-derives execution progress, so a plan that never reaches finalization still persists.

`createPlanEvent` turns state into a `plan` frame carrying `mode`, `executing`, `completed`, `total`, and the full `state`. `createPlanToolPart` builds the matching `tool-PlanWrite` part with `state: "output-available"` and a nested `plan.status`, rendered by `packages/hax-design/src/components/agent-elements/tools/tool-registry.ts`.

`bindPendingPlanDecisionToolCallId` derives the tool call id that owns the decision; the client shows Execute, Refine, and Stay. Those buttons post to `/api/chat/question`, and `answerChatQuestion` in `apps/web/src/lib/pi/server-runtime.ts` branches on `isPlanDecisionToolCall(request.toolCallId)`. A plan decision finds the live runtime, verifies it with `matchesPendingPlanDecisionToolCall`, and calls `answerPlanDecision`; otherwise it falls through to `resolveQuestionnaireAnswer`. A dead session returns `ok: false` with "Plan session is no longer active."

Generic questions use the same endpoint. `registerPlanQuestionnaireTool` defines `questionnaire` with a TypeBox schema; a model call defers an entry in `pendingQuestions` keyed by tool call id and awaits `waitForQuestionAnswer`. `apps/web/src/lib/pi/use-pending-question-bar.ts` builds the bar, `answerQuestion` posts `{ toolCallId, answer }`, `resolveQuestionnaireAnswer` settles the promise, and the stream continues. Aborting rejects the waiter.

## Integration points

| Direction | Interface |
| --- | --- |
| Per-turn application | `applyPlanMode` from runtime creation in `apps/web/src/lib/pi/server-runtime.ts`; hosted turns pass `mode` and `planAction` in the `/agent` body |
| Protocol in | `ChatMode`, `ChatPlanState`, `ChatPlanAction`, `ChatPlanTodo` in `packages/pi-protocol/src/chat-protocol.ts` |
| Stream out | `plan` frames from `apps/web/src/lib/pi/server-chat-stream.ts` |
| Client in | Mode selector in `packages/hax-design/src/components/fleet-pi/chat-command-palette.tsx`; plan buttons from `apps/web/src/lib/pi/use-pi-chat-plan-decisions.ts` |

## Entry points for modification

| Change | File |
| --- | --- |
| Tool membership in a mode | `MODE_TOOL_CATALOG` in `apps/web/src/lib/pi/mode-context-prompts.ts` |
| Creation-time allowlist | `CHAT_TOOL_ALLOWLIST` in `apps/web/src/lib/pi/plan-mode.ts` |
| A blocked command or flag | `apps/web/src/lib/pi/command-policy.ts` |
| Decision semantics or parsing | `apps/web/src/lib/pi/plan-state.ts`, `apps/web/src/lib/pi/plan-parser.ts` |
| Plan card UI | `packages/hax-design/src/components/agent-elements/tools/tool-renderer.tsx` and `packages/hax-design/src/components/agent-elements/tools/tool-registry.ts` |

## Key source files

| File | Role |
| --- | --- |
| `apps/web/src/lib/pi/mode-context-prompts.ts` | Catalog and mode messages |
| `apps/web/src/lib/pi/plan-mode.ts` | Extension, allowlist, enforcement |
| `apps/web/src/lib/pi/plan-state.ts` | Plan state and decisions |
| `apps/web/src/lib/pi/plan-parser.ts` | Todo extraction and `[DONE:n]` |
| `apps/web/src/lib/pi/plan-questionnaire.ts` | Questionnaire tool |
| `apps/web/src/lib/pi/command-policy.ts` | Bash policy |
| `apps/web/src/lib/pi/mutation-tier.ts` | Mutation tiers and blocking |
| `apps/web/src/routes/api/chat/question.ts` | Answer endpoint |

Related: [Features](features) · [Chat](features--chat) · [Web access and subagents](features--web-and-subagents) · [Agent workspace contract](primitives--agent-workspace-contract) · [Pi protocol](packages--pi-protocol) · [Chat runtime](systems--chat-runtime)
