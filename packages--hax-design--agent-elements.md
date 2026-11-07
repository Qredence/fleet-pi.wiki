# Agent elements

Active contributors: Zachary Bensalem

`packages/hax-design/src/components/agent-elements/` is Fleet Pi's reusable agent conversation interface. It provides message list virtualization, tool execution cards, auto-scrolling streaming output, markdown formatting, user interactive questionnaires, and an expandable composer input bar.

## Purpose

The agent-elements module decouples agent chat interaction mechanics from Fleet Pi's specific application shell:

- **Universal agent chat.** Built without dependencies on Fleet Pi workspace paths, routes, or backend APIs. It can render any standard agent stream following the message/part protocol.
- **Rich tool execution displays.** Dedicated visual cards for command execution, file reading, unified diffs, search queries, reasoning traces, and nested subagent runs.
- **Streaming and interaction ergonomics.** Smooth auto-scrolling with interruption detection, copy toolbars, image preview lightboxes, and keyboard-navigable question prompts.

## Directory layout

```text
packages/hax-design/src/components/agent-elements/
├── agent-chat.tsx                 # Top-level chat orchestrator and suggestions
├── message-list.tsx               # Virtualized turn list and auto-scroll container
├── message-turns.tsx              # UserTurn, AssistantTurn, and buildAssistantElements
├── input-bar.tsx                  # Textarea composer, send button, mode/model selectors
├── markdown.tsx                   # Streamdown renderer with syntax highlighting
├── user-message.tsx               # User message bubble and attachment cards
├── message-factories.ts           # Pure factories for constructing local messages
├── error-message.tsx              # Error display card
├── message-toolbar.tsx            # Copy and timestamp hover toolbar
├── image-lightbox.tsx             # Fullscreen image preview modal
├── spiral-loader.tsx              # Animated SVG turn loading spinner
├── text-shimmer.tsx               # Animated text placeholder for streaming turns
├── types.ts                       # AgentChatProps, slot overrides, and theme definitions
├── agent-ui.css                   # Scoped --an-* CSS custom properties
├── hooks/
│   ├── use-chat-auto-scroll.ts    # Auto-scroll and scroll pinning
│   ├── use-elapsed-time.ts        # Live timer for running tool cards
│   ├── use-question-bar-navigation.ts # Keyboard navigation for question options
│   └── use-tool-complete.ts       # Completion transitions for tool cards
├── input/
│   ├── send-button.tsx            # Pill send button with action accent
│   ├── mode-selector.tsx          # Agent / Plan / Harness dropdown
│   ├── model-picker.tsx           # Pill model selection dropdown
│   ├── question-bar.tsx           # Inline question prompt overlay
│   ├── suggestions.tsx            # Suggested prompt chip carousel
│   ├── attachment-button.tsx      # File attachment trigger
│   └── file-attachment.tsx        # File chip preview inside composer
├── question/
│   ├── question-prompt.tsx        # Multiple-choice questionnaire renderer
│   └── question-tool.tsx          # Tool card wrapper for agent questions
├── tools/
│   ├── tool-renderer.tsx          # Primary tool part dispatcher
│   ├── tool-registry.ts           # Tool metadata registry (icons, titles, subtitles)
│   ├── tool-row-base.tsx          # Shared tool card header, timing, and collapse
│   ├── tool-group.tsx             # Collapsible container for subagent tasks
│   ├── bash-tool.tsx              # Command execution card with terminal output
│   ├── edit-tool.tsx              # File edit card with diff line stats and viewer
│   ├── search-tool.tsx            # Grep, Glob, and WebSearch card
│   ├── plan-tool.tsx              # Plan state and approval action card
│   ├── todo-tool.tsx              # Checklist task status card
│   ├── thinking-tool.tsx          # Collapsible model reasoning block
│   ├── mcp-tool.tsx               # Model Context Protocol tool card
│   └── generic-tool.tsx           # Fallback tool card for unknown tools
└── utils/
    ├── chat-message-parts.ts      # Type guards for message parts
    ├── format-tool.ts             # Status extractors and output formatting
    ├── tool-adapters.ts           # Step state mapping and diff calculation
    └── tool-part-normalizer.ts    # Stringified JSON parser for tool inputs/outputs
```

## Key abstractions

| Abstraction | Source file | Responsibility |
| --- | --- | --- |
| `AgentChat` | `agent-chat.tsx` | Main conversation container combining message list, empty states, and input bar |
| `MessageList` | `message-list.tsx` | Scroll container managing turn grouping, scroll pinning, and loader animations |
| `UserTurn` | `message-turns.tsx` | Renders user bubbles, attachments, timestamps, and hover copy buttons |
| `AssistantTurn` | `message-turns.tsx` | Renders assistant tool cards, errors, thinking blocks, and trailing markdown |
| `buildAssistantElements` | `message-turns.tsx` | Pure function walking message parts to assemble React nodes and group subtasks |
| `ToolRenderer` | `tools/tool-renderer.tsx` | Dispatches tool parts to specialized cards (`BashTool`, `EditTool`, etc.) |
| `toolRegistry` | `tools/tool-registry.ts` | Map of icons, title formatters, and subtitles for built-in tools |
| `InputBar` | `input-bar.tsx` | Multi-action prompt composer supporting attachments, modes, and model picking |
| `Markdown` | `markdown.tsx` | Streamdown wrapper with normalized code fences and GitHub syntax highlighting |
| `QuestionTool` | `question/question-tool.tsx` | Interactive card prompting the user to answer structured questions |
| `normalizeAssistantToolParts` | `utils/tool-part-normalizer.ts` | Parses stringified JSON inside tool inputs and outputs |

## How it works

### 1. Message and part model

The chat model represents conversations as an array of `ChatMessage` objects:

```typescript
export type ChatMessage = {
  id: string
  role: "user" | "assistant"
  parts: Array<ChatMessagePart>
  createdAt?: Date | string | number
  experimental_attachments?: Array<{ contentType?: string; url?: string }>
}

export type ChatMessagePart = ChatTextPart | ChatErrorPart | ChatToolPart
```

> **Wire type location:** Chat types come only from `@workspace/pi-protocol/chat-types`. The former local re-export `packages/hax-design/src/components/agent-elements/chat-types.ts` was deleted, so `ChatMessage`, `ChatMessagePart`, and `ChatToolPart` resolve to `packages/pi-protocol/src/chat-types.ts`, and runtime Zod schemas to `packages/pi-protocol/src/chat-protocol.ts`.

Before rendering, messages undergo normalization:
- `normalizeMessages` in `message-list.tsx` checks if a message contains legacy flat string `content` or `text` fields and converts them into structured `{ type: "text", text }` parts.
- `normalizeAssistantToolParts` in `utils/tool-part-normalizer.ts` traverses assistant parts. If an upstream agent delivered JSON arguments or results as stringified text inside `input`, `output`, or `result`, it safely parses them into JavaScript objects.
- `groupMessagesIntoTurns` organizes flat chronological messages into logical conversational turns consisting of one `userMsg` followed by an array of `assistantMsgs`.

### 2. Tool card dispatch and rendering

When an assistant message contains parts where `isV5ToolPart(part)` is true (types prefixed with `tool-`), rendering delegates to `ToolRenderer` (`tools/tool-renderer.tsx`):

```mermaid
graph TD
    Part[ChatMessagePart] --> CheckType{Part Type}
    CheckType -->|tool-Bash| Bash[BashTool]
    CheckType -->|tool-Edit / tool-Write| Edit[EditTool]
    CheckType -->|tool-WebSearch / tool-Grep / tool-Glob| Search[SearchTool]
    CheckType -->|tool-PlanWrite| Plan[PlanTool]
    CheckType -->|tool-TodoWrite| Todo[TodoTool]
    CheckType -->|tool-Question| Question[QuestionTool]
    CheckType -->|tool-Task / tool-Agent| Group[ToolGroup with Nested Tools]
    CheckType -->|tool-Thinking| Thinking[ThinkingTool]
    CheckType -->|tool-mcp__*| MCP[parseMcpToolType -> McpTool or Custom]
    CheckType -->|Custom Registry Match| Custom[toolRenderers prop]
    CheckType -->|Fallback| Generic[GenericTool using toolRegistry]
```

Specific tool behaviors:
- **Bash execution (`BashTool`):** Strips system path prefixes (such as `/Users/...` or `/project/sandbox/`), formats the executed command, displays elapsed execution time, and provides an expandable ANSI terminal output surface.
- **File editing and diffs (`EditTool`):** Calculates diff statistics (`+added -removed`) using patch lines or string comparison, displays the target file path, and shows unified diff additions/deletions. When configured, clicking the file path invokes the workspace navigator.
- **Search and exploration (`SearchTool`):** Collapses search queries, patterns, and path locations into compact badge rows showing the count of matched files.
- **Subagent tasks (`ToolGroup`):** When agents spawn subtasks (`tool-Task` or `tool-Agent`), child tool calls carry composite `toolCallId` values formatted as `parentId:childId`. `buildAssistantElements` identifies child tools, filters them out of the top-level transcript, and nests them inside the parent `ToolGroup` accordion.
- **Model reasoning (`ThinkingTool`):** Collapses extensive chain-of-thought output into an unobtrusive block showing an active timer during generation and total reasoning duration upon completion.
- **Model Context Protocol (`McpTool`):** `parseMcpToolType` extracts server and tool names from `tool-mcp__<server>__<tool>` and unrolls output payloads.

### 3. Assistant turn assembly

`buildAssistantElements` in `message-turns.tsx` processes assistant parts sequentially:
1. Filters out transient `tool-TaskOutput` parts.
2. Identifies subtask tool calls and maps them to parent `ToolGroup` instances.
3. Maps `ChatErrorPart` entries to `ErrorMessage` cards.
4. Renders tool calls through `ToolRendererComponent`.
5. Accumulates all `ChatTextPart` content across the turn and merges them into a single trailing markdown container (`TextRendererComponent`).

This prevents tool cards from fragmenting adjacent text responses while keeping tool outputs in strict chronological execution order.

### 4. Interactive questions

When the agent uses the `tool-Question` capability, `QuestionTool` renders `QuestionPrompt`:
- Renders multiple-choice questions with keyboard-driven arrow navigation (`useQuestionBarNavigation`).
- Supports free-form custom input when predefined options do not fit.
- Disables interaction once submitted or when the chat stream is aborted.
- Emits answers back to the active session turn.

### 5. Composer: InputBar

`InputBar` (`input-bar.tsx`) manages turn authoring:
- **Textarea auto-resize:** Expands dynamically up to 200px maxHeight. Enter submits the draft; Shift+Enter creates a new line.
- **Mode switcher:** Changes chat execution mode between `Agent`, `Plan`, and `Harness`.
- **Model picker:** Displays the active model name with quick switching through `ModelPicker` (`input/model-picker.tsx`). It is driven by `ModelOption` (`id`, `name`, optional `version`) and renders no provider badge. The former package-level `ModelBadge` and `ProviderSummary` exports were removed as dead code and are not part of the public export map.
- **Action accent:** The send button uses `--an-send-button-bg` (`#3b82f6` light, `#60a5fa` dark with `#0a0a0a` text for contrast), isolated to the interactive chat layer.
- **Suggestion chips:** Renders actionable suggestion pills below the composer via `Suggestions`.

### 6. Markdown formatting

`Markdown` (`markdown.tsx`) uses `Streamdown` and `@streamdown/code`:
- Standardizes code fence languages via `normalizeCodeFenceLanguages` (converting unknown dialects to `text`).
- Corrects streaming numbered list breaks with `fixNumberedListBreaks`.
- Applies syntax highlighting for both light and dark backgrounds using GitHub themes.
- Renders tables, blockquotes, links, and code blocks matching the `--an-*` styling tokens.

## Design tokens: `agent-ui.css`

`agent-elements` encapsulates its visual styling within `agent-ui.css` using the `--an-*` variable prefix:

- **Geometry:** Base radius `--an-border-radius: 16px`, tool card radius `--an-tool-border-radius: 10px`, message bubble radius `--an-message-border-radius: 16px`.
- **Surfaces:** `--an-background` (`#ffffff` light, `#0a0a0a` dark), `--an-tool-background` (`#f5f5f5` light, `#141414` dark), `--an-border-color` (`#e4e4e7` light, `#2a2a2a` dark).
- **Action blue accent:** Scoped to `--an-primary-color` and `--an-send-button-bg` (`#3b82f6` light, `#60a5fa` dark). In dark mode, `--an-send-button-color` is set to `#0a0a0a` to guarantee WCAG contrast against the light blue button background.

## Integration points

`agent-elements` is consumed by `FleetPiAgentChat` (`packages/hax-design/src/components/fleet-pi/chat/fleet-pi-agent-chat.tsx`), which overrides default slots:
- Injects `GenerativeTextRenderer` from `openui` as `slots.TextRenderer` to support inline generative UI blocks.
- Injects `FleetPiToolRenderer` as `slots.ToolRenderer` to wire file clicks directly into the right-panel workspace viewer.
- Injects `FleetPiInputBar` as `slots.InputBar` to inject Fleet Pi suggestion styling and command palette triggers.

## Key source files

| File | Role |
| --- | --- |
| `packages/hax-design/src/components/agent-elements/agent-chat.tsx` | Chat view container handling empty states and suggestions |
| `packages/hax-design/src/components/agent-elements/message-list.tsx` | Message list scroll area and turn grouping logic |
| `packages/hax-design/src/components/agent-elements/message-turns.tsx` | Part processing and turn element builder |
| `packages/hax-design/src/components/agent-elements/tools/tool-renderer.tsx` | Tool card dispatch switch |
| `packages/hax-design/src/components/agent-elements/tools/tool-registry.ts` | Built-in tool metadata definitions and MCP parser |
| `packages/hax-design/src/components/agent-elements/input-bar.tsx` | Multi-action composer and attachment handler |
| `packages/hax-design/src/components/agent-elements/markdown.tsx` | Streamdown markdown formatting component |
| `packages/hax-design/src/components/agent-elements/agent-ui.css` | Scoped CSS variable definitions |

## Entry points for modification

- **Adding a built-in tool card:** Create `src/components/agent-elements/tools/<name>-tool.tsx`, add its metadata to `toolRegistry` in `tool-registry.ts`, and add a case to the switch statement in `tool-renderer.tsx`.
- **Customizing composer actions:** Modify `input-bar.tsx` or inject a custom `slots.InputBar` via `AgentChatProps`.
- **Adjusting auto-scroll mechanics:** Update thresholds and scroll-settle behavior in `hooks/use-chat-auto-scroll.ts`.
- **Styling chat elements:** Adjust CSS variables in `agent-ui.css` or pass custom classes via `AgentChatProps.classNames`.

## Related links

- [hax-design](packages--hax-design)
- [Product shell](packages--hax-design--fleet-pi-shell)
- [OpenUI renderer](packages--hax-design--openui)
- [pi-protocol](packages--pi-protocol)
- [Web frontend](apps--web--frontend)
- [Architecture](overview--architecture)
- [OpenUI feature](features--openui)
