# OpenUI

Active contributors: Zachary Bensalem

OpenUI lets an assistant response contain a small interactive program in a fenced ```openui block. Fleet Pi segments the message, renders each program with a fixed component library, and keeps per-block reactive state in memory. Buttons can change that state or send a follow-up message, but they cannot call host tools.

## Purpose

- Turn structured answers into cards, tables, metrics, bar charts, and forms inside the transcript.
- Keep generative UI declarative and safe: a fixed component set, positional arguments, no host tool access.
- Survive streaming: a partially written program renders progressively, and errors appear only when the stream ends.
- Preserve block state across re-renders so a user's typed input or toggled switch is not lost when new text arrives.

## Key abstractions

| Name | Defined in | Meaning |
| --- | --- | --- |
| `buildOpenUIPrompt(mode)` | `packages/pi-protocol/src/openui-prompt.ts` | Returns the full OpenUI instructions for `agent`, `harness`, `plan`, or `plan-execution` |
| `openUIPromptSpec` | `packages/pi-protocol/src/openui-signatures.ts` | Generated signatures; regenerate with `pnpm generate:openui-signatures` |
| `segmentOpenUIContent(content)` | `packages/hax-design/src/components/openui/openui-utils.ts` | Splits a message into `markdown` and `openui` segments |
| `stripOpenUIWrapper(content)` | same file | Removes an outer ```openui fence |
| `isOpenUIProgram(content)` | same file | True when content starts with `root =` |
| `GenerativeTextRenderer` | `packages/hax-design/src/components/openui/openui-renderer.tsx` | The `TextRenderer` slot; renders segments |
| `OpenUIBlock` | same file | One `Renderer` plus diagnostics and state plumbing |
| `openUILibrary` | `packages/hax-design/src/components/openui/openui-library.tsx` | `createLibrary({ components: [...] })` |
| `getActionMessage(event)` | `packages/hax-design/src/components/openui/openui-renderer.tsx` | Extracts `humanFriendlyMessage` from a `ContinueConversation` action |
| `OpenUITone` | `packages/hax-design/src/components/openui/tones.ts` | `default`, `info`, `success`, `warning`, `danger` |

## Block format

The prompt in `packages/pi-protocol/src/openui-prompt.ts` defines the contract:

- Wrap the program in a fenced ```openui block. Do not make the entire response OpenUI unless the user asked for only UI.
- Every program starts with `root = Root(...)` as its first line.
- Use only components from the generated signatures. Never invent a component or a named argument.
- Arguments are positional: `Card("Title", child)`, not `Card(title: "Title", content: child)`.
- Declare reactive state with `$name = defaultValue`, then bind it: `Input("search", $searchQuery)`, `Switch("advanced", $advanced, "Show advanced diagnostics")`.
- Use `@`-prefixed built-ins only: `@Count`, `@Sum`, `@Avg`, `@Filter`.
- Actions are bare steps (`@ToAssistant("...")`, `@Set($x, "")`) or an `Action([...])` sequence.
- Generated UI cannot call host tools, and `@OpenUrl` is ignored.

Plan mode gets a reduced rule set: keep the numbered plan in Markdown, use OpenUI only for optional summaries or decision aids, and do not use actions at all.

## The component library

`openUILibrary` registers 22 definitions. The signatures that matter most:

| Component | Signature |
| --- | --- |
| `Root` | `Root(children)` |
| `Stack`, `Grid`, `Group` | Layout containers with direction or column controls |
| `Card` | `Card(title, content, tone?, width?)` |
| `Text` | `Text(text, tone?, size?)` |
| `Heading` | `Heading(text, level?)` |
| `Button` | `Button(label, action?, variant?)` |
| `Input` | `Input(name, value: $binding<string>, placeholder?, type?, disabled?)` |
| `Select` | `Select(name, value: $binding<string>, options, placeholder?)` |
| `Switch` | `Switch(name, checked: $binding<boolean>, label?, disabled?)` |
| `Modal` | `Modal(name, open: $binding<boolean>, title, content?)` |
| `Badge`, `Callout` | Tone-carrying status surfaces |
| `KeyValue`, `Metric`, `ProgressBar` | Small data displays |
| `List`, `CodeBlock`, `Table`, `BarChart` | Structured content |
| `Divider` | Separator |

Tones map to semantic tokens through `toneClasses` and `textToneClasses` in `packages/hax-design/src/components/openui/tones.ts`, which use `--info`, `--success`, `--warning`, and `--destructive` rather than raw palette colors. This matches the design rule that status color comes from semantic tokens.

## How it works

### Render flow

```mermaid
graph TD
    Stream["Assistant text parts"] --> Gen["GenerativeTextRenderer"]
    Gen --> Seg["segmentOpenUIContent"]
    Seg --> Md["Markdown segment"]
    Seg --> Block["OpenUIBlock"]
    Block --> Renderer["@openuidev/react-lang Renderer"]
    Renderer --> Library["openUILibrary"]
    Library --> Tokens["tone classes"]
    Renderer --> Parse["onParseResult"]
    Renderer --> Err["onError"]
    Parse --> Diag["OpenUIDiagnostics"]
    Err --> Diag
    Block --> Action["onAction"]
    Action --> Shell["onOpenUIAction in routes/index.tsx"]
```

`GenerativeTextRenderer` runs `segmentOpenUIContent` on every content change. A message that is pure Markdown short-circuits to `Markdown`. Otherwise it maps segments in order, giving each OpenUI block a stable id of `${messageId}:${index}`.

`OpenUIBlock` holds two pieces of state: `parseResult` (for diagnostics) and `runtimeErrors`. It calls `Renderer` with `library={openUILibrary}`, `isStreaming`, `initialState`, and an `onStateUpdate` callback that lifts block state into `stateByBlock` in the parent. Because state lives in the parent keyed by block id, a new text delta does not reset a half-filled form.

Fenced blocks that do not start with `root =` are left as Markdown, so an ordinary code fence labelled `openui` does not vanish or error.

### Streaming behavior

While `isStreaming` is true, `getFinalErrors` returns an empty array: unresolved references and parser errors are suppressed so a partially written program does not flash red. Once the stream ends, `result.meta.errors` plus synthesized `unresolved-reference` errors for each `result.meta.unresolved` entry become the diagnostics payload. Referencing a component that never gets defined therefore surfaces only after the last delta.

### Actions

`getActionMessage` accepts only `BuiltinActionType.ContinueConversation` and returns the trimmed `humanFriendlyMessage`. Anything else, including link actions, is ignored. `OpenUIBlock` forwards that string to `onAction`, and `GenerativeTextRenderer` passes it to `onOpenUIAction`.

The shell wires `onOpenUIAction={(message) => sendWhenModelReady({ text: message })}` in `apps/web/src/routes/index.tsx`, so clicking a card button is exactly a user message: it goes through the same send path, respects the model-ready hold, and appears in the transcript as a user turn. `@Set` actions mutate local block state without a round trip.

### Error diagnostics

`OpenUIDiagnostics` renders a bordered red panel with a summary line, a collapsed "Technical details" section containing `JSON.stringify(errors, null, 2)`, and the raw generated program. It appears below the block, not instead of it, so a partially valid program stays visible next to its explanation. Errors are also logged with `console.warn` for browser debugging.

## Integration points

| Direction | Interface |
| --- | --- |
| Renderer slot in | `fleetPiAgentChatSlots.TextRenderer = GenerativeTextRenderer` in `packages/hax-design/src/components/fleet-pi/chat/fleet-pi-agent-chat.tsx` |
| Action out | `onOpenUIAction` prop threaded through `ChatPanel` and `packages/hax-design/src/components/agent-elements/agent-chat.tsx` |
| Prompt in | `buildOpenUIPrompt(mode)` called from `buildModeContextMessage` in `apps/web/src/lib/pi/mode-context-prompts.ts` |
| Signature source | `pnpm generate:openui-signatures` writes `packages/pi-protocol/src/openui-signatures.ts` |
| Design tokens | `toneClasses` and `textToneClasses` in `packages/hax-design/src/components/openui/tones.ts` |

## Entry points for modification

| Change | File |
| --- | --- |
| Add or change a component | `packages/hax-design/src/components/openui/openui-library.tsx`, then regenerate `packages/pi-protocol/src/openui-signatures.ts` |
| Change prompt rules or examples | `packages/pi-protocol/src/openui-prompt.ts` |
| Change segmentation or fence detection | `packages/hax-design/src/components/openui/openui-utils.ts` |
| Change diagnostics or action handling | `packages/hax-design/src/components/openui/openui-renderer.tsx` |
| Change tone mapping | `packages/hax-design/src/components/openui/tones.ts` |

## Key source files

| File | Role |
| --- | --- |
| `packages/pi-protocol/src/openui-prompt.ts` | Instruction builder |
| `packages/pi-protocol/src/openui-signatures.ts` | Generated signature spec |
| `packages/hax-design/src/components/openui/openui-renderer.tsx` | Renderer and diagnostics |
| `packages/hax-design/src/components/openui/openui-library.tsx` | Component library |
| `packages/hax-design/src/components/openui/openui-utils.ts` | Segmentation |
| `packages/hax-design/src/components/openui/tones.ts` | Tone class maps |
| `packages/hax-design/src/components/fleet-pi/chat/fleet-pi-agent-chat.tsx` | Slot wiring |

Related: [Features](features) · [Chat](features--chat) · [Modes and plan mode](features--modes-and-plan-mode) · [OpenUI package](packages--hax-design--openui) · [Agent elements](packages--hax-design--agent-elements) · [Pi protocol](packages--pi-protocol)
