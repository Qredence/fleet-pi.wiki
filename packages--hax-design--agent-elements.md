# agent-elements

Active contributors: Zachary Bensalem

`packages/hax-design/src/components/agent-elements/` is the chat UI kit. It renders a transcript from the protocol's `ChatMessage` shape, owns the composer, and dispatches tool parts to specialized renderers. It is deliberately domain-agnostic: Fleet Pi wraps it (`FleetPiAgentChat`) rather than forking it, and nothing in the kit imports from `fleet-pi/`.

## Purpose

The kit answers four questions for a chat surface:

1. How does a `ChatMessage[]` become a list of turns, tool cards, and markdown blocks?
2. How does the composer collect text, attachments, slash commands, and answers to a pending question?
3. How does a tool part get a card appropriate to its type (bash, edit, search, plan, todo, MCP, question)?
4. How does streamed assistant text render as markdown, with an extension point for richer content?

That last extension point is the `TextRenderer` slot, which Fleet Pi fills with `GenerativeTextRenderer` for OpenUI blocks (see [OpenUI](packages--hax-design--openui)).

## Component tree

```mermaid
graph TD
    AgentChat["AgentChat (agent-chat.tsx)"]
    AgentChat --> EmptyState["Centered empty state + Suggestions"]
    AgentChat --> MessageList["MessageList (message-list.tsx)"]
    AgentChat --> InputBarSlot["InputBar slot (default InputBar)"]

    MessageList --> AutoScroll["useChatAutoScroll"]
    MessageList --> UserTurn["UserTurn"]
    MessageList --> AssistantTurn["AssistantTurn"]
    MessageList --> Planning["ToolRowBase planning row + SpiralLoader"]

    UserTurn --> UserMessage["UserMessage + ImageLightbox + MessageToolbar"]
    AssistantTurn --> BuildElements["buildAssistantElements()"]
    BuildElements --> TextRenderer["TextRenderer slot (Markdown default)"]
    BuildElements --> ToolRenderer["ToolRenderer"]
    BuildElements --> ErrorMessage["ErrorMessage"]

    ToolRenderer --> ToolCards["Bash / Edit / Search / Plan / Todo / Mcp / Question / Generic"]
```

## Directory layout

```
packages/hax-design/src/components/agent-elements/
├── agent-chat.tsx        # drop-in AgentChat (slots, suggestions, question injection)
├── agent-ui.css          # --an-* token namespace, keyframes, markdown/code overrides
├── input-bar.tsx         # composer: attachments, slash commands, question bar
├── message-list.tsx      # scroll container, turn grouping, planning row
├── message-turns.tsx     # UserTurn, AssistantTurn, buildAssistantElements()
├── message-toolbar.tsx   # copy button + timestamp formatting
├── message-factories.ts  # createAssistantMessage(id, parts)
├── markdown.tsx          # Streamdown wrapper with normalized fences
├── types.ts              # AgentChatProps, ChatSlots, CustomToolRendererProps
├── user-message.tsx      # bubble + attachment thumbs + lightbox trigger
├── image-lightbox.tsx    # portal fullscreen gallery
├── error-message.tsx, text-shimmer.tsx, icons.tsx
├── spiral-loader.tsx     # Lottie wait state (spiral-loader-data.ts, -lottie.tsx)
├── hooks/                # use-chat-auto-scroll, use-question-bar-navigation
├── input/                # suggestions, attachments, info-bar, mode-selector,
│                         # model-picker, question-bar, send-button
├── question/             # question-prompt.tsx (form), question-tool.tsx (card)
├── tools/                # tool-renderer, tool-registry, tool-group, row-base,
│                         # per-tool cards, tool-approval-footer
├── types/timeline.ts     # TimelineStep union for demo/typing timelines
├── utils/                # chat-message-parts, cn, format-tool, tool-adapters
└── __tests__/            # message-factories, message-turns
```

## Key abstractions

| Abstraction | File | Role |
| --- | --- | --- |
| `AgentChat` | `packages/hax-design/src/components/agent-elements/agent-chat.tsx` | Root component. Resolves slots, injects question callbacks into `tool-Question` parts, positions suggestions |
| `AgentChatProps` | `packages/hax-design/src/components/agent-elements/types.ts` | Props contract: messages, status, error, classNames, slots, toolRenderers, attachments, suggestions, questionTool |
| `ChatSlots` | same | `InputBar`, `UserMessage`, `ToolRenderer`, `TextRenderer` overrides |
| `MessageList` | `packages/hax-design/src/components/agent-elements/message-list.tsx` | Scroll container, turn grouping, planning indicator |
| `buildAssistantElements` | `packages/hax-design/src/components/agent-elements/message-turns.tsx` | Pure walk over assistant parts producing ordered elements |
| `InputBar` | `packages/hax-design/src/components/agent-elements/input-bar.tsx` | Composer with `leftActions`/`rightActions`, `slashCommands`, `questionBar` |
| `ToolRenderer` | `packages/hax-design/src/components/agent-elements/tools/tool-renderer.tsx` | Switch over `part.type` to specialized tool cards |
| `toolRegistry` | `packages/hax-design/src/components/agent-elements/tools/tool-registry.ts` | `ToolMeta` per tool type: icon, title, subtitle, variant |
| `createAssistantMessage` | `packages/hax-design/src/components/agent-elements/message-factories.ts` | Builds a typed `ChatMessage` with a collision-free id |
| `--an-*` tokens | `packages/hax-design/src/components/agent-elements/agent-ui.css` | The kit's private visual namespace |

## How it works

### Turn grouping and rendering

`MessageList` first normalizes legacy messages (a bare `content`/`text` string becomes a single `text` part), then groups messages into turns with a `user` message followed by zero or more assistant messages. `useChatAutoScroll` (`packages/hax-design/src/components/agent-elements/hooks/use-chat-auto-scroll.ts`) owns the container and content refs, a `ResizeObserver` pair that keeps the scroll pinned while content grows, and a `SCROLL_THRESHOLD` of 80px for releasing the pin when the user scrolls up. A "planning" row (`ToolRowBase` with `SpiralLoader`) shows while the last user message has no assistant content yet.

`AssistantTurn` calls `buildAssistantElements`, which walks parts in order and:

- suppresses `tool-TaskOutput` parts,
- groups nested `toolCallId` children (`parent:child`) onto their parent `tool-Task` or `tool-Agent` card,
- renders error parts as `ErrorMessage`,
- collects all remaining text parts into one trailing text block rendered by the `TextRenderer` slot.

### Tool rendering

`ToolRenderer` (`packages/hax-design/src/components/agent-elements/tools/tool-renderer.tsx`) switches on `part.type` for `tool-Bash`, `tool-Edit`/`tool-Write`, `tool-WebSearch`/`tool-Grep`/`tool-Glob`, `tool-PlanWrite`, `tool-TodoWrite`, `tool-Question`, and MCP-prefixed names parsed by `parseMcpToolType`. Anything else falls through to `GenericTool` using metadata from `toolRegistry`. `getToolStatus` in `packages/hax-design/src/components/agent-elements/utils/format-tool.ts` distinguishes pending during streaming from interrupted after the stream ends. Custom renderers can be injected per tool name through the `toolRenderers` prop (`Record<string, ComponentType<CustomToolRendererProps>>`); Fleet Pi uses this for its own runtime tools (see [Fleet Pi shell](packages--hax-design--fleet-pi-shell)).

### Composer behavior

`InputBar` composes the composer from `input/` pieces: `AttachmentButton`, `FileAttachment` chips and thumbnails, `InputInfoBar`, `Suggestions` (plain suggestions and `slashCommands`), `InputQuestionBar`, `SendButton`, plus whatever the caller passes as `leftActions` and `rightActions`. `InputQuestionBar` uses `useQuestionBarNavigation` and supports dismissing a question by id so the same question is not shown twice; the message-stream copy is suppressed through `suppressQuestionTool`.

### Question prompts

`packages/hax-design/src/components/agent-elements/question/question-prompt.tsx` exports `QuestionConfig`, `QuestionOption`, `QuestionAnswer`, and `QuestionPrompt`. `AgentChat` injects `onSubmitAnswer`, labels, and skip behavior into matching `tool-Question` parts before they reach the list; `packages/hax-design/src/components/agent-elements/question/question-tool.tsx` renders the answered or skipped state.

### Attachments and markdown

`packages/hax-design/src/components/agent-elements/image-lightbox.tsx` is a portal fullscreen gallery with keyboard navigation and Esc to close, triggered from `packages/hax-design/src/components/agent-elements/user-message.tsx` for message images and from `packages/hax-design/src/components/agent-elements/input/file-attachment.tsx` for staged attachments. `enableImagePreview` (default true) turns it off so thumbnails render static. `packages/hax-design/src/components/agent-elements/markdown.tsx` wraps `Streamdown` with `@streamdown/code` (GitHub light/dark themes) and normalizes two things first: numbered-list breaks (`1.\n\n` collapses to `1. `) and code-fence languages (unknown languages become `text`). All node overrides use `--an-*` utilities (`text-an-foreground/80`, `border-an-border-color`, `rounded-an-tool-border-radius`).

## The `--an-*` token namespace

`packages/hax-design/src/components/agent-elements/agent-ui.css` declares the kit's own tokens in `:root` and `.dark`, then maps them to Tailwind utilities in an `@theme inline` block:

| Token group | Examples |
| --- | --- |
| Geometry | `--an-border-radius` (16px), `--an-message-border-radius`, `--an-input-border-radius`, `--an-tool-border-radius` (10px), `--an-max-width` (768px) |
| Surfaces | `--an-background`, `--an-background-secondary`, `--an-background-tertiary`, `--an-foreground`, `--an-border-color` |
| User message | `--an-user-message-bg`, `--an-user-message-text` |
| Input | `--an-input-background`, `--an-input-border-color`, `--an-input-placeholder-color`, `--an-input-focus-outline` |
| Actions | `--an-primary-color`, `--an-send-button-bg`, `--an-send-button-color` |
| Tools | `--an-tool-background`, `--an-tool-border-color`, `--an-tool-color`, `--an-tool-color-muted` |
| Code and diff | `--an-code-background`, `--an-diff-added-*`, `--an-diff-removed-*` |

The `@theme inline` mapping produces utilities such as `bg-an-background`, `text-an-foreground-muted`, `border-an-border-color`, `rounded-an-tool-border-radius`, and `max-w-an`.

**Scoping rule.** These tokens belong to `agent-elements/` only. Fleet Pi chrome, settings, and navigation use the core semantic tokens from `packages/hax-design/src/styles/globals.css` (`bg-background`, `text-muted-foreground`, `border-border`, `text-label`). `packages/hax-design/src/components/fleet-pi/chat/fleet-pi-agent-chat.css` is the single documented bridge: it sets `--an-input-focus-outline` on `.fleet-pi-agent-chat` for light and dark. The reverse direction (Fleet Pi chrome reading `--an-*`) is forbidden by `DESIGN.md` under "The Scoped Blue Rule" and the dark-mode seam rule.

Two consequences follow. Dark mode has two backgrounds (`--background` at `oklch(0.145 0 0)` and `--an-background` at `#0a0a0a`) that should never be composed side by side as separate surfaces. And the blue action accent (`#3b82f6` light, `#60a5fa` dark) stays inside the chat layer; it is not a brand color.

## Motion

`agent-ui.css` defines `an-shimmer`, `an-blink`, `loading-dots`, and `an-ellipsis` keyframes plus the `an-text-shimmer` and `an-ellipsis` classes. A `@media (prefers-reduced-motion: reduce)` block disables the shimmer and ellipsis animations and clamps all animation/transition durations. `message-list.tsx` uses `useReducedMotion()` from `motion/react` to skip the per-turn opacity/translate entrance. `TextShimmer` accepts `duration`, `spread`, and `delay` and writes them as CSS custom properties plus animation properties; `TextShimmer` and `spiral-loader.tsx` are the only looping visual elements, both tied to waiting states.

## Integration points

| Consumer | What it uses |
| --- | --- |
| `apps/web/src/lib/pi/chat-panel.tsx` | `FleetPiAgentChat` with `questionTool` wiring and `UiErrorBoundary` |
| `apps/web/src/routes/index.tsx` | Passes `onOpenUIAction` down to `sendWhenModelReady`, so OpenUI buttons send messages |
| `apps/web/src/lib/pi/use-chat-view.ts` | Builds `SuggestionItem[]` for the empty-state suggestions |
| `apps/web/src/lib/pi/use-pending-question-bar.ts` | Feeds `questionBar` into the composer |

Server code never imports this directory.

## Entry points for modification

- New tool card: add a component under `packages/hax-design/src/components/agent-elements/tools/`, register metadata in `packages/hax-design/src/components/agent-elements/tools/tool-registry.ts`, and add the case in `packages/hax-design/src/components/agent-elements/tools/tool-renderer.tsx`. Prefer extending the registry over special-casing in Fleet Pi.
- New composer control: add to `packages/hax-design/src/components/agent-elements/input/` and thread it through `InputBar`'s `leftActions`/`rightActions` rather than growing `InputBarProps` per feature.
- New markdown element style: extend the `components` map in `packages/hax-design/src/components/agent-elements/markdown.tsx`; keep `--an-*` classes.
- New token: add it to `packages/hax-design/src/components/agent-elements/agent-ui.css` `:root`/`.dark` and to the `@theme inline` block, then use the generated utility.

## Key source files

| File | Contents |
| --- | --- |
| `packages/hax-design/src/components/agent-elements/agent-chat.tsx` | `AgentChat`, slot resolution, question injection, suggestion placement |
| `packages/hax-design/src/components/agent-elements/types.ts` | `AgentChatProps`, `ChatSlots`, `ModelOption`, `InputSuggestions` |
| `packages/hax-design/src/components/agent-elements/message-list.tsx` | Turn grouping, auto-scroll mount, planning row |
| `packages/hax-design/src/components/agent-elements/message-turns.tsx` | `UserTurn`, `AssistantTurn`, `buildAssistantElements` |
| `packages/hax-design/src/components/agent-elements/input-bar.tsx` | Composer with attachments, slash commands, question bar |
| `packages/hax-design/src/components/agent-elements/markdown.tsx` | Streamdown wrapper and node overrides |
| `packages/hax-design/src/components/agent-elements/tools/tool-registry.ts` | Per-tool icon/title/subtitle metadata |
| `packages/hax-design/src/components/agent-elements/agent-ui.css` | `--an-*` tokens, keyframes, markdown/code CSS, reduced-motion block |
| `packages/hax-design/src/components/agent-elements/message-factories.ts` | `createAssistantMessage` |
| `packages/hax-design/src/components/agent-elements/__tests__/message-turns.test.tsx` | Turn-building behavior |

## Related pages

- [hax-design](packages--hax-design) · [Fleet Pi shell](packages--hax-design--fleet-pi-shell) · [OpenUI](packages--hax-design--openui)
- [Chat feature](features--chat) · [Chat runtime](systems--chat-runtime) · [Session and run](primitives--session-and-run)
