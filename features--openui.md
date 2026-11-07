# OpenUI

Active contributors: Zachary Bensalem

## Purpose

OpenUI lets a Pi model return live React components inside a normal chat
response. The model writes a small declarative program in a fenced
```` ```openui ```` block; the browser splits the message into Markdown and
OpenUI segments and renders each OpenUI segment through
`@openuidev/react-lang`. The feature is user-facing generative UI, not a
separate page, route, or stored artifact.

The wire contract stays simple: the assistant message remains a text part. The
renderer derives structure from the fenced source, so transcripts, session
mirrors, and hosted Durable storage need no new part type. Component
definitions and rendering internals are documented in
[openui](../packages/hax-design/openui.md).

## Key abstractions

| Abstraction | Role |
| --- | --- |
| `buildOpenUIPrompt(mode)` | Builds the system prompt fragment that teaches the model OpenUI Lang |
| Prompt mode | `agent`, `harness`, `plan`, or `plan-execution`; controls rules and action availability |
| Component signatures | Generated list of names, positional parameters, and descriptions in `packages/pi-protocol/src/openui-signatures.ts` |
| OpenUI program | A sequence of assignments, always starting with `root = Root(...)` |
| Fence | A ```` ```openui ```` or ```` ```openui-lang ```` code block |
| Segment | A Markdown or OpenUI slice produced from one assistant text part |
| Block id | Stable key `${messageId}:${segmentIndex}` used to retain per-block state |
| Renderer library | The Zod-validated component registry in `packages/hax-design/src/components/openui/openui-library.tsx` |
| `triggerButtonAction(triggerAction, label, action)` | Shared button handler in `packages/hax-design/src/components/openui/openui-library.tsx` that maps a declared action onto the host trigger |
| Action event | A renderer event that becomes a follow-up chat message |

## How it works

### Prompt construction

`packages/pi-protocol/src/openui-prompt.ts` calls `generatePrompt` from
`@openuidev/lang-core` (^1.1.0) with `openUIPromptSpec`. The generated prompt
contains a preamble, base rules, mode rules, examples, reactive bindings, and no
tool calls. Plan mode receives the status example only; the other modes receive
the status example plus a single-follow-up-button example and an interactive
form example.

Base rules:

- Wrap generative UI in a fenced ```` ```openui ```` block. Do not make the
  entire response OpenUI unless the user asks for only UI.
- Start every block with `root = Root(...)`.
- Use only listed components and never invent names or named arguments.
- Pass arguments positionally: `Card("Title", child)`, not
  `Card(title: "Title")`.
- Prefer Markdown for prose, explanation, and code.
- Keep blocks compact enough for a chat message.
- Declare reactive state as `$name = defaultValue` and bind it to inputs.
- Use `@Count`, `@Sum`, `@Avg`, and `@Filter` for transformations.

Action rules (`ACTION_RULES` in the same module), applied to every mode except
`plan`:

- One action is a bare step, for example
  `Button("Explain", @ToAssistant("Explain this chart"))` or
  `Button("Clear", @Set($searchQuery, ""))`.
- Several actions run in order inside `Action([...])`, for example
  `Button("Apply Filters", Action([@Set($searchQuery, ""), @ToAssistant("Applying search filters")]))`.
- Generated UI cannot call host tools. Buttons may change `$variables` or send
  a follow-up message only.
- `@OpenUrl` is not supported and the host ignores link actions.

Mode rules:

- `plan`: keep the numbered plan in Markdown; OpenUI is only for optional
  visual summaries, status cards, or small decision aids. Actions are
  prohibited.
- `agent`, `harness`, and `plan-execution`: use OpenUI for dashboards,
  comparisons, progress summaries, result cards, metrics, and interactive
  forms. Buttons may send conversational messages or action compositions, but
  not destructive operations.

`bindings: true` enables reactive state, and `toolCalls: false` keeps generated
UI out of the tool surface in every mode. `buildOpenUIPrompt` itself accepts
four modes, but the current call sites use three: agent mode uses `"agent"`,
plan mode without execution uses `"plan"`, and plan execution uses
`"plan-execution"`. Harness mode returns a workspace-management prompt before
the OpenUI fragment is appended, so it does not use the `"harness"` variant
today.

The signatures come from `packages/pi-protocol/src/openui-signatures.ts`, which
is generated with `pnpm generate:openui-signatures`. The prompt module imports
only that data and `lang-core`, never React or Recharts, so server-side plan
mode stays lightweight.

### How the model emits a program

The model responds with prose plus a fenced program. A minimal program:

````text
```openui
root = Root([summary])
summary = Card("Status", Stack([ok, next]))
ok = Badge("Renderer wired", "success")
next = Text("Next: validate streamed fenced blocks.", "muted")
```
````

Programs are variable assignments. `root` is the entry node. Children can be a
single node or an array. Reactive variables begin with `$`, and an input such
as `Input("search", $query)` updates every dependent expression. Actions are
values passed to `Button`, for example
`Button("Apply", Action([@Set($query, ""), @ToAssistant("Applied")]))`.

### Fence detection and segmentation

`segmentOpenUIContent` in
`packages/hax-design/src/components/openui/openui-utils.ts` handles the text:

1. If the trimmed message is a single fenced wrapper, `stripOpenUIWrapper`
   removes the fence.
2. If the stripped text starts with `root =`, the whole message is one OpenUI
   segment.
3. Otherwise, scan for ```` ```openui ```` or ```` ```openui-lang ```` fences with
   a case-insensitive regular expression.
4. Text between fences becomes Markdown segments.
5. A fenced body that does not start with `root =` remains a Markdown code
   fence rather than an OpenUI block.
6. Empty output falls back to one Markdown segment.

This ordering matters during streaming. A partly written program still starts
with `root =`, so it renders as an OpenUI block while incomplete; a normal code
fence with an `openui` label but unrelated content stays readable as code.

### Inline rendering and state

`GenerativeTextRenderer` in
`packages/hax-design/src/components/openui/openui-renderer.tsx` renders the
segments. If there is exactly one Markdown segment, it returns the existing
`<Markdown>` component directly. Otherwise it maps segments in order, rendering
Markdown with `<Markdown>` and OpenUI with `<OpenUIBlock>`.

`<OpenUIBlock>` wraps the `@openuidev/react-lang` `<Renderer>` with:

- `library={openUILibrary}`
- `response={segment.content}`
- `isStreaming` passed from the chat message
- `onAction`, `onStateUpdate`, `onError`, and `onParseResult` callbacks

State is local to the renderer. `GenerativeTextRenderer` keeps a
`Record<blockId, state>` map, where `blockId` is the message id plus the segment
index. `Renderer.onStateUpdate` writes into that map, and the stored state is
passed back as `initialState` on later renders. This preserves an open switch, a
typed input, or a selected option when the parent message list re-renders. The
source program remains the only persisted representation; there is no separate
OpenUI message part in `@workspace/pi-protocol`.

### Actions and fallback behavior

`ButtonDef` in `packages/hax-design/src/components/openui/openui-library.tsx`
accepts either one action or `Action([...])` and delegates clicks to
`triggerButtonAction(triggerAction, label, action)`. That helper resolves the
three cases:

- A string action becomes the follow-up message, trimmed, falling back to the
  button label when empty.
- A missing action sends the button label.
- A structured action is passed through to the host trigger unchanged.

When the renderer receives the resulting event, `getActionMessage` in
`packages/hax-design/src/components/openui/openui-renderer.tsx` decides what
reaches chat:

- `BuiltinActionType.ContinueConversation` produces its trimmed
  `humanFriendlyMessage` when that string is non-empty.
- Every other action type returns `null`, so no chat message is sent.

`@OpenUrl` is not supported: the prompt tells the model not to emit it, and the
host ignores link actions rather than rendering a link. The resulting string is
passed to `onOpenUIAction`. In the app route that is wired to the same send path
as a typed message, so a button can ask for a follow-up turn without user
typing. Destructive actions are discouraged at the prompt level rather than
blocked by the renderer.

Failure handling is layered:

- No OpenUI fence: plain Markdown, no parser involvement.
- Fence body without `root =`: Markdown code block.
- Unknown component, wrong arity, or bad prop type: parser or runtime error.
- Unresolved reference: reported after streaming ends.
- During streaming: unresolved-reference errors are suppressed so partial
  programs do not flash an error panel.
- Any final error: `<OpenUIDiagnostics>` shows a summary, the JSON error list,
  and the raw model output.

If OpenUI is unavailable or a message is entirely prose, the message still
renders through the normal Markdown path. The feature degrades to text, not to a
broken message.

```mermaid
flowchart LR
    Mode["Turn mode"] --> Prompt["buildOpenUIPrompt(mode)"]
    Prompt --> Model["Pi model"]
    Model -->|"assistant text part"| Text["Message text with fenced block"]
    Text --> Segment["segmentOpenUIContent()"]
    Segment -->|"markdown"| Markdown["Markdown renderer"]
    Segment -->|"openui"| Block["OpenUIBlock"]
    Block --> Renderer["@openuidev/react-lang Renderer"]
    Renderer --> Library["openUILibrary (Zod components)"]
    Renderer -->|"state update"| State["stateByBlock[messageId:index]"]
    Renderer -->|"action event"| Action["onOpenUIAction(message)"]
    Action --> Send["Send follow-up chat turn"]
    Renderer -->|"parse or runtime error"| Diagnostics["OpenUIDiagnostics"]
```

### Supported components

The library maps OpenUI names to hax-design primitives. Names and signatures
must match `packages/pi-protocol/src/openui-signatures.ts`.

| Group | Components |
| --- | --- |
| Layout | `Root`, `Stack`, `Grid`, `Group`, `Divider` |
| Text | `Heading`, `Text`, `List`, `CodeBlock`, `KeyValue` |
| Status and data | `Badge`, `Metric`, `ProgressBar`, `Table`, `BarChart` |
| Containers | `Card`, `Callout` |
| Interactive | `Button`, `Input`, `Select`, `Switch`, `Modal` |

Component props are validated with Zod at parse time. `BarChart` uses Recharts
through the hax-design chart primitives. Exact signatures and rendering details
live in [openui](../packages/hax-design/openui.md).

### Tests

| Test | Coverage |
| --- | --- |
| `packages/pi-protocol/src/__tests__/openui-prompt.test.ts` | Fence rule, `Root`, `Button`, reactive-state rules, plan-mode Markdown-first rule |
| `packages/hax-design/src/components/openui/__tests__/openui-utils.test.ts` | Wrapper stripping, `root =` detection, mixed segmentation |
| `packages/hax-design/src/components/openui/__tests__/openui-library.test.tsx` | Library parsing and component rendering |
| `packages/hax-design/src/components/openui/__tests__/openui-renderer.test.tsx` | Mixed Markdown and OpenUI static rendering |
| `apps/web/e2e/openui-state-sync.e2e.ts` | Streamed dashboard, switch toggling, reactive metric visibility |

The E2E test mocks model, session, resource, and chat endpoints, streams an
OpenUI dashboard with a `Switch` bound to a reactive variable, verifies that two
metrics are visible, toggles the switch, and verifies that both metrics
disappear. Screenshots are written through `testInfo.outputPath()`.

## Integration points

- `apps/web/src/lib/pi/mode-context-prompts.ts` appends the OpenUI prompt to the
  agent and plan-execution mode context, and appends the plan variant when plan
  mode is active without execution. Mode behavior is described in
  [modes-and-plan-mode](modes-and-plan-mode.md).
- `packages/hax-design/src/components/fleet-pi/chat/fleet-pi-agent-chat.tsx`
  passes `GenerativeTextRenderer` as the chat `TextRenderer`.
- `apps/web/src/routes/index.tsx` wires `onOpenUIAction` to the normal message
  send path.
- `apps/web/src/lib/pi/server-chat-stream.ts` and the NDJSON chat API deliver
  the assistant text that contains the fenced block. No server-side OpenUI
  parsing exists.
- `packages/pi-protocol/src/openui-signatures.ts` must be regenerated when the
  library changes; the generated file is not hand-edited.

## Key source files

| File | Role |
| --- | --- |
| `packages/pi-protocol/src/openui-prompt.ts` | Prompt modes, rules, examples, `buildOpenUIPrompt` |
| `packages/pi-protocol/src/openui-signatures.ts` | Generated component signatures used by the prompt |
| `packages/pi-protocol/src/index.ts` | Public export of the prompt builder and mode type |
| `packages/hax-design/src/components/openui/openui-utils.ts` | Fence stripping, program detection, segmentation |
| `packages/hax-design/src/components/openui/openui-renderer.tsx` | `GenerativeTextRenderer`, `OpenUIBlock`, diagnostics |
| `packages/hax-design/src/components/openui/openui-library.tsx` | Component definitions, Zod schemas, `triggerButtonAction`, library instance |
| `packages/hax-design/src/components/openui/inline-renderer.tsx` | Re-export used by the product shell |
| `packages/hax-design/src/components/fleet-pi/chat/fleet-pi-agent-chat.tsx` | Wiring of the renderer into chat |
| `apps/web/src/lib/pi/mode-context-prompts.ts` | Mode-specific prompt injection |
| `apps/web/e2e/openui-state-sync.e2e.ts` | Reactive state end-to-end check |

## Entry points for modification

- Add or change prompt rules in
  `packages/pi-protocol/src/openui-prompt.ts`; update the prompt test.
- Add a component in
  `packages/hax-design/src/components/openui/openui-library.tsx`, then run
  `pnpm generate:openui-signatures` and update the library tests.
- Change fence syntax or fallback behavior in
  `packages/hax-design/src/components/openui/openui-utils.ts`.
- Change state retention or diagnostics in
  `packages/hax-design/src/components/openui/openui-renderer.tsx`.
- Change mode routing in `apps/web/src/lib/pi/mode-context-prompts.ts`.

## Related links

- [OpenUI renderer](../packages/hax-design/openui.md)
- [Modes and plan mode](./modes-and-plan-mode.md)
- [Chat](./chat.md)
- [Agent elements](../packages/hax-design/agent-elements.md)
- [Transcript and events](../primitives/transcript-and-events.md)
