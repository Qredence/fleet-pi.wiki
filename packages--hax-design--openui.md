# OpenUI

Active contributors: Zachary Bensalem

OpenUI is Fleet Pi's generative UI layer: a language model emits an OpenUI Lang program inside a fenced ` ```openui ` block, and the browser renders live React components in place of that block. The renderer and component registry live in `packages/hax-design/src/components/openui/`; the prompt that teaches the model the language lives in `packages/pi-protocol/src/openui-prompt.ts`, reading generated signatures from `packages/pi-protocol/src/openui-signatures.ts`.

## Purpose

Two separate problems are solved here:

1. **A safe, small render target.** The model can only use the 22 components registered in `openUILibrary`. It cannot call host tools, cannot open URLs, and cannot invent component names: unknown names produce parser errors that the diagnostics panel surfaces.
2. **Inline placement.** OpenUI output sits inside a normal assistant message. Prose stays Markdown; only fenced OpenUI programs are replaced by rendered UI, in document order.

## Directory layout

```
packages/hax-design/src/components/openui/
├── openui-renderer.tsx     # GenerativeTextRenderer, OpenUIBlock, OpenUIDiagnostics
├── inline-renderer.tsx     # re-export: GenerativeTextRenderer
├── openui-library.tsx      # defineComponent definitions + openUILibrary
├── openui-utils.ts         # stripOpenUIWrapper, isOpenUIProgram, segmentOpenUIContent
├── tones.ts                # OpenUITone / OpenUITextTone maps to semantic tokens
└── __tests__/              # openui-renderer, openui-library, openui-utils

packages/pi-protocol/src/
├── openui-prompt.ts        # buildOpenUIPrompt(mode)
└── openui-signatures.ts    # @generated PromptSpec from openUILibrary.toSpec()
```

## Flow

```mermaid
graph TD
    Prompt["buildOpenUIPrompt(mode)"] --> Model["LLM"]
    Model --> Segment["segmentOpenUIContent()"]
    Segment -->|markdown| Markdown["Markdown (Streamdown)"]
    Segment -->|openui| Block["OpenUIBlock"]
    Block --> Renderer["@openuidev/react-lang Renderer"]
    Renderer --> Library["openUILibrary (22 components)"]
    Renderer --> Diag["OpenUIDiagnostics"]
    Renderer --> Action["onOpenUIAction → sendWhenModelReady"]
    Gen["packages/hax-design/scripts/generate-openui-signatures.ts"] --> Signatures["packages/pi-protocol/src/openui-signatures.ts"]
    Signatures --> Prompt
```

## How it works

### Segmentation

`segmentOpenUIContent` in `packages/hax-design/src/components/openui/openui-utils.ts` splits a message into ordered `{ type: "markdown" | "openui", content }` segments:

- `stripOpenUIWrapper` removes an outer fence only when the fence tag is `openui` or `openui-lang`; a `ts` fence containing `root = ...` stays untouched.
- If the stripped content starts with `root =`, the entire message is one `openui` segment.
- Otherwise the function walks every ` ```openui ` / ` ```openui-lang ` fence, emitting markdown before and between them. A fence whose body does not start with `root =` degrades back to markdown, fence markers included.
- An empty result falls back to a single markdown segment.

Behavior is pinned by `packages/hax-design/src/components/openui/__tests__/openui-utils.test.ts`, including the case where a `ts` fence holds `root = path.resolve('.')` and must remain markdown.

### Rendering

`GenerativeTextRenderer` (`openui-renderer.tsx`) is the `TextRenderer` slot value that Fleet Pi injects through `FleetPiAgentChat`. It takes `content`, `className`, `isStreaming`, `messageId`, and `onOpenUIAction`. When segmentation yields a single markdown segment it renders `<Markdown content={content} />` directly with no wrapper. Otherwise it maps segments: markdown goes to `<Markdown>`, OpenUI goes to `<OpenUIBlock>` with a `blockId` of `${messageId}:${index}`.

`OpenUIBlock` wraps the `@openuidev/react-lang` `<Renderer>` and wires five callbacks:

| Callback | Handling |
| --- | --- |
| `onParseResult` | Stores the `ParseResult` so unresolved references can be reported after streaming ends |
| `onError` | Logs to `console.warn` when non-empty, then stores errors in state via a `setTimeout(..., 0)` to avoid a render-phase update loop |
| `onAction` | Converts an `ActionEvent` to a follow-up message (see below) |
| `onStateUpdate` | Bubbles block state up to `GenerativeTextRenderer`'s `stateByBlock` map |
| `initialState` | Re-hydrates the block from `stateByBlock[blockId]` on re-render |

Per-block state is keyed by `blockId`, so an interactive control (a `Switch`, a `Select` bound to `$variable`) survives parent re-renders. State does not persist across sessions or across message-list remounts; it is component state only.

### Streaming

`isStreaming` is threaded from `ChatStatus` down through `MessageList` and `AgentChat` into the text renderer. While streaming, `getFinalErrors` returns an empty array, suppressing unresolved-reference noise from half-written programs. Once streaming stops, unresolved references become errors of code `unresolved-reference` with a human-readable message naming the missing symbol.

### Action events

The library's `Button` component emits an `ActionEvent`. `getActionMessage` accepts only `BuiltinActionType.ContinueConversation`, trims its `humanFriendlyMessage`, and returns it; everything else returns `null` and is dropped. The message is passed to `onOpenUIAction`, which `apps/web/src/routes/index.tsx` wires to `sendWhenModelReady({ text: message })`, so a generated button sends a real chat turn.

What the model is allowed to express is constrained by the prompt, not only by the renderer:

- `@ToAssistant("...")` sends a follow-up; several steps run in order inside `Action([...])`, combined with `@Set` for reactive state.
- `@OpenUrl` is explicitly forbidden; the host ignores link actions.
- The prompt forbids `Query()`, `Mutation()`, and `@Run`, and the renderer is constructed with no `toolProvider`, so generated UI cannot call host tools.
- Plan mode gets a status example only, plus the rule to keep the numbered plan in Markdown and not use OpenUI actions.

`packages/pi-protocol/src/__tests__/openui-prompt.test.ts` asserts those strings appear (or do not appear) for the `"agent"` and `"plan"` modes, which is what keeps the prompt and the renderer constraints aligned.

### Diagnostics

`OpenUIDiagnostics` renders only when the combined error list is non-empty. It shows a red panel with the first error message as a summary, then a collapsed "Technical details" section containing the serialized errors and the raw model output. This is the escape hatch for a model producing invalid OpenUI Lang; it never throws into the message list, and the block itself stays mounted without UI.

## Key abstractions

Three pieces carry the layer: `segmentOpenUIContent` decides where UI may appear, `GenerativeTextRenderer` is the slot Fleet Pi installs, and `openUILibrary` is the registry the renderer is allowed to resolve names against.

`openUILibrary` is built with `createLibrary({ components: [...] })` from 22 `defineComponent` definitions in `packages/hax-design/src/components/openui/openui-library.tsx`. The full signatures are in `packages/pi-protocol/src/openui-signatures.ts`; this table maps each component to the primitive it renders:

| Component | Maps to |
| --- | --- |
| `Root` | Full-width flex column |
| `Stack` | Flex row/column with `gap` sm/md/lg/xl |
| `Grid`, `Group` | CSS grid; wrapping horizontal group |
| `Divider`, `Heading` | `Separator` with optional label; h1-h4 |
| `Text` | Paragraph with tone and size |
| `Button` | `Button` + `useTriggerAction` |
| `Input` | `Field` + `Input` bound via `useStateField` |
| `Card`, `Callout` | `Card` with tone/width classes; `Alert` variants |
| `Badge`, `KeyValue`, `Metric`, `ProgressBar` | Badge, label/value row, KPI card, `Progress` |
| `List`, `CodeBlock`, `Table` | Bulleted/numbered list, preformatted block, `Table` |
| `BarChart` | Recharts `BarChart` inside `ChartContainer` |
| `Select`, `Switch`, `Modal` | Bound `Select`, `Switch`, and `Dialog` state |

`tones.ts` keeps colour decisions out of the component bodies. `openUIToneSchema` is `default | info | success | warning | danger`; `openUITextToneSchema` drops `info`; each maps to semantic token classes (`border-success/30 bg-success/10 text-success-foreground`, `text-destructive`, and so on) plus a `Badge` variant in `badgeVariantsByTone` and extra classes in `badgeToneClasses`. No raw Tailwind palette colors are used.

### Prompt generation

`buildOpenUIPrompt(mode)` in `packages/pi-protocol/src/openui-prompt.ts` calls `generatePrompt` from `@openuidev/lang-core` with `openUIPromptSpec` (the generated signature catalog), a fixed preamble, a fence rule, `BASE_RULES`, and mode-dependent rules and examples. `mode` is `"agent" | "harness" | "plan" | "plan-execution"`; only `"plan"` takes the read-only branch. Callers are `apps/web/src/lib/pi/mode-context-prompts.ts`, which appends the prompt to the mode context for Agent, Harness, and plan-execution turns.

`openUIPromptSpec` is generated, never hand-edited. `packages/hax-design/scripts/generate-openui-signatures.ts` imports `openUILibrary`, calls `toSpec()`, strips the `schema` key, and writes `packages/pi-protocol/src/openui-signatures.ts` with a `// @generated — do not edit` header. `pnpm generate:openui-signatures` writes it; `--check` compares byte-for-byte and exits non-zero when stale, and CI runs the check.

## Integration points

`FleetPiAgentChat` sets `slots.TextRenderer = GenerativeTextRenderer` (`packages/hax-design/src/components/fleet-pi/chat/fleet-pi-agent-chat.tsx`). Every assistant text block therefore goes through segmentation, not only messages that happen to contain OpenUI. Because `MessageList` joins all text parts of an assistant turn into one trailing block before rendering, OpenUI fences interleaved with prose in the same turn render in order.

| Layer | File |
| --- | --- |
| Prompt | `packages/pi-protocol/src/openui-prompt.ts` |
| Signatures | `packages/pi-protocol/src/openui-signatures.ts` |
| Renderer | `packages/hax-design/src/components/openui/openui-renderer.tsx` |
| Registry | `packages/hax-design/src/components/openui/openui-library.tsx` |
| Tones | `packages/hax-design/src/components/openui/tones.ts` |
| Slot wiring | `packages/hax-design/src/components/fleet-pi/chat/fleet-pi-agent-chat.tsx` |
| Action sink | `apps/web/src/routes/index.tsx` |

## Entry points for modification

- Add a component: write a `defineComponent` in `packages/hax-design/src/components/openui/openui-library.tsx`, add it to the `createLibrary` list, run `pnpm generate:openui-signatures`, then mention it in the prompt rules if it needs guidance.
- Change what the model may do: edit `BASE_RULES`, `ACTION_RULES`, `PLAN_RULES`, or `AGENT_RULES` in `packages/pi-protocol/src/openui-prompt.ts`. Keep `packages/pi-protocol/src/__tests__/openui-prompt.test.ts` in step.
- Change placement rules: edit `packages/hax-design/src/components/openui/openui-utils.ts` and its test; do not fork segmentation in the renderer.
- Change diagnostics: `OpenUIDiagnostics` in `packages/hax-design/src/components/openui/openui-renderer.tsx`.

## Key source files

| File | Contents |
| --- | --- |
| `packages/hax-design/src/components/openui/openui-renderer.tsx` | `GenerativeTextRenderer`, `OpenUIBlock`, `OpenUIDiagnostics`, action conversion |
| `packages/hax-design/src/components/openui/openui-library.tsx` | 22 `defineComponent` definitions and `openUILibrary` |
| `packages/hax-design/src/components/openui/openui-utils.ts` | Fence stripping, program detection, segmentation |
| `packages/hax-design/src/components/openui/tones.ts` | Tone to semantic-token class maps |
| `packages/pi-protocol/src/openui-prompt.ts` | `buildOpenUIPrompt` and rule sets |
| `packages/pi-protocol/src/openui-signatures.ts` | Generated `openUIPromptSpec` |
| `packages/hax-design/scripts/generate-openui-signatures.ts` | Generator with `--check` |
| `apps/web/src/lib/pi/mode-context-prompts.ts` | Where the prompt enters a turn |

## Related pages

- [hax-design](packages--hax-design) · [agent-elements](packages--hax-design--agent-elements) · [Fleet Pi shell](packages--hax-design--fleet-pi-shell) · [pi-protocol](packages--pi-protocol)
- [OpenUI feature](features--openui) · [Chat runtime](systems--chat-runtime)
