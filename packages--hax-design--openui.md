# OpenUI renderer

Active contributors: Zachary Bensalem

`packages/hax-design/src/components/openui/` is Fleet Pi's generative user interface runtime. It inspects agent message streams, parses fenced or bare OpenUI programs, and renders dynamic, interactive React component trees inline within conversational turns.

## Purpose

The OpenUI renderer provides a structured visual output channel for AI agents beyond static markdown:

- **Interactive generative surfaces.** Enables agents to construct interactive forms, comparative metric cards, data tables, and charts rather than verbose text.
- **Bi-directional conversational feedback.** Buttons and actions in generated UI components can submit follow-up prompts back to the active chat session.
- **Architectural separation.** The component library is declared once in `hax-design`, while component signatures are extracted at build time into `packages/pi-protocol` for agent system prompts without introducing React dependencies into the wire layer.

## Directory layout

```text
packages/hax-design/
├── scripts/
│   └── generate-openui-signatures.ts   # Extracts component specs into pi-protocol
└── src/components/openui/
    ├── inline-renderer.tsx             # Re-exports GenerativeTextRenderer
    ├── openui-renderer.tsx             # Core parsing, state tracking, and error handling
    ├── openui-library.tsx              # Registry of 22 OpenUI component definitions
    ├── openui-utils.ts                 # Fenced block detection and content segmentation
    ├── tones.ts                        # Semantic status tone mappings (OKLCH tokens)
    └── __tests__/                      # Parser and component library unit tests
```

## Language version

The renderer targets OpenUI lang 1.1. `@openuidev/react-lang` is `^1.1.0` in `packages/hax-design/package.json`, and `@openuidev/lang-core` is `^1.1.0` in `packages/pi-protocol/package.json` (plus a dev dependency in `hax-design` for `PromptSpec`). The upgrade replaced the older single "Action Compositions" guidance with the explicit `ACTION_RULES` block in `packages/pi-protocol/src/openui-prompt.ts`.

### Action rules

`ACTION_RULES` in `packages/pi-protocol/src/openui-prompt.ts` states three rules that shape every generated `Button`:

| Rule | Meaning |
| --- | --- |
| One action is a bare step | `Button("Explain", @ToAssistant("Explain this chart"))` or `Button("Clear", @Set($searchQuery, ""))` |
| Several actions run in order inside `Action([...])` | `Button("Apply Filters", Action([@Set($searchQuery, ""), @ToAssistant("Applying search filters")]))` |
| Generated UI cannot call host tools | Buttons may change `$variables` or send a follow-up message only |

`@OpenUrl` is not supported: the prompt tells the model not to use it, and the host ignores link actions. In Plan mode, `PLAN_RULES` replaces `ACTION_RULES` entirely: keep the plan in Markdown and do not use OpenUI actions.

The prompt also covers reactive state (`$name = defaultValue` bound through `Input` and `Select`), the `@`-prefixed builtin functions (`@Count`, `@Sum`, `@Avg`, `@Filter`), positional arguments, and the requirement that an OpenUI block starts with `root = Root(...)`. `buildOpenUIPrompt(mode)` assembles these rule sets and examples per mode (`agent`, `harness`, `plan`, `plan-execution`).

### Button action dispatch

`openui-library.tsx` exports `triggerButtonAction(triggerAction, label, action)`, the single place where a `Button` click becomes an action. It receives the `useTriggerAction()` handle and normalizes three shapes:

| `action` value | Behavior |
| --- | --- |
| String | Trims it and triggers it as a message, falling back to `label` when empty |
| `null` or `undefined` | Triggers `label` as a message |
| Parsed action object (including `Action([...])`) | Passes the action to the trigger as the third argument |

`ButtonDef` calls it from `onClick` after reading `action: actionSchema()` from `@openuidev/react-lang`, where `actionSchema` is imported as `action as actionSchema`.

## Key abstractions

| Abstraction | File | Responsibility |
| --- | --- | --- |
| `GenerativeTextRenderer` | `openui-renderer.tsx` | High-level text slot segmenting content into markdown and OpenUI blocks |
| `OpenUIBlock` | `openui-renderer.tsx` | Renders a single OpenUI block with `@openuidev/react-lang` and error fallback |
| `openUILibrary` | `openui-library.tsx` | Canonical registry of 22 component definitions with Zod property schemas |
| `triggerButtonAction` | `openui-library.tsx` | Normalizes a `Button` action (string, `null`, or parsed `Action([...])`) into a trigger call |
| `segmentOpenUIContent` | `openui-utils.ts` | Regex tokenizer splitting messages into markdown and OpenUI segments |
| `isOpenUIProgram` | `openui-utils.ts` | Detects whether a string begins with the OpenUI declaration `root =` |
| `stripOpenUIWrapper` | `openui-utils.ts` | Unwraps ` ```openui ` and ` ```openui-lang ` markdown fences |
| `OpenUIDiagnostics` | `openui-renderer.tsx` | Expandable error disclosure surfacing syntax and runtime errors |
| `toneClasses` | `tones.ts` | Maps OpenUI tone identifiers to Fleet Pi's semantic OKLCH status tokens |

## How it works

### 1. Component registry (`openui-library.tsx`)

The registry is built using `createLibrary` and `defineComponent` from `@openuidev/react-lang`. Every component exposes an explicit Zod schema defining its supported props:

```mermaid
graph TD
    openUILibrary[openUILibrary: 22 Components] --> Layout[Layout & Structure]
    openUILibrary --> Content[Content & Typography]
    openUILibrary --> Data[Data & Feedback]
    openUILibrary --> Form[Forms & Actions]

    Layout --> Root[Root, Stack, Group, Grid, Card, Modal, Divider]
    Content --> Typography[Text, Heading, List, CodeBlock, KeyValue]
    Data --> Metrics[Badge, Callout, Metric, ProgressBar, BarChart, Table]
    Form --> Controls[Button, Input, Select, Switch]
```

#### Supported components
1. **Layout & Structure:**
   - `Root`: Top-level canvas container. Must be the first line (`root = Root(...)`).
   - `Stack`: Flex layout with `direction` (`row`, `column`) and gap (`sm`, `md`, `lg`, `xl`).
   - `Group`: Wrapping horizontal group for badges, buttons, or short items.
   - `Grid`: CSS grid with `cols` from 1 to 12 (default 2).
   - `Card`: Surface with `title`, children `content`, `tone`, and `width` (`compact`, `normal`, `wide`, `full`).
   - `Modal`: Dialog overlay bound to a boolean reactive state.
   - `Divider`: Separator rule with an optional label.
2. **Content & Typography:**
   - `Text`: Body prose with `tone` (`default`, `muted`, `success`, `warning`, `danger`) and `size` (`sm`, `md`, `lg`).
   - `Heading`: Section titles for levels 1 through 4.
   - `List`: Bulleted or ordered list from a string array (`ordered` flag).
   - `CodeBlock`: Preformatted code with an optional language tag.
   - `KeyValue`: Compact label/value row.
3. **Data & Feedback:**
   - `Badge`: Status pill mapped to semantic tones.
   - `Callout`: Alert with title and content, using `tone` for the variant.
   - `Metric`: KPI card with `label`, `value`, optional `trend`, and `tone`.
   - `ProgressBar`: Horizontal progress indicator (0 to 100) with label and value readout.
   - `Table`: Column headings plus rows of string cells.
   - `BarChart`: Recharts bar chart from `title`, optional `description`, `xAxisKey`, `series`, and `data`.
4. **Interactive Controls:**
   - `Button`: Trigger with `label`, `variant`, and an optional action (see action rules above).
   - `Input`: Text input bound to a reactive string via `useStateField`.
   - `Select`: Dropdown bound to a reactive string with `options`.
   - `Switch`: Toggle bound to a reactive boolean.

### 2. Block detection, segmentation, and rendering

When assistant messages arrive, `GenerativeTextRenderer` evaluates the text content:

```mermaid
sequenceDiagram
    participant Stream as Assistant Turn
    participant Renderer as GenerativeTextRenderer
    participant Utils as segmentOpenUIContent
    participant MD as Markdown
    participant Block as OpenUIBlock
    participant Engine as @openuidev/react-lang

    Stream->>Renderer: Content string
    Renderer->>Utils: segmentOpenUIContent(content)
    Utils-->>Renderer: Array of segments

    loop For each segment
        alt segment.type === "markdown"
            Renderer->>MD: Render Streamdown markdown
        else segment.type === "openui"
            Renderer->>Block: Render OpenUIBlock(content, blockId)
            Block->>Engine: Renderer(library=openUILibrary, response=content)
            Engine-->>Block: Rendered React UI
        end
    end
```

#### Parsing steps:
1. **Wrapper stripping:** `segmentOpenUIContent` scans for fenced blocks matching:
   ```text
   ```openui
   root = Card(...)
   ```
   ```
   or bare programs starting directly with `root =`.
2. **Segmentation:** Content is split into an array of `{ type: "markdown", content }` and `{ type: "openui", content }`. If no OpenUI syntax is detected, the renderer bypasses OpenUI logic and mounts standard `Markdown`.
3. **State retention:** `GenerativeTextRenderer` maintains a persistent `stateByBlock` dictionary keyed by message and block index (`${messageId}:${index}`). As the agent streams additional tokens or as the user interacts with form inputs, component state is preserved across re-renders.
4. **Action dispatch:** A `Button` click runs through `triggerButtonAction` (described above), which calls the `useTriggerAction()` handle from `@openuidev/react-lang`. `OpenUIBlock` then receives the resulting `ActionEvent`:
   - `BuiltinActionType.ContinueConversation` extracts the human-friendly message and invokes `onOpenUIAction(message)`.
   - `FleetPiAgentChat` submits this message as the user's next turn in the conversation.
   - `@Set` actions update reactive `$variables` without producing a message, and link actions (`@OpenUrl`) are ignored by the host.
5. **Diagnostics and error handling:** If the generated OpenUI syntax contains errors or references variables that were never defined (`meta.unresolved`), `OpenUIDiagnostics` displays an error banner with an expandable details drawer showing the parse error and the raw model output.

### 3. Theme and tonal handling (`tones.ts`)

OpenUI components accept semantic tone props (`default`, `info`, `success`, `warning`, `danger`) rather than ad-hoc color classes:

```typescript
export const toneClasses: Record<OpenUITone, string> = {
  default: "border-border bg-card text-card-foreground",
  info: "border-info/30 bg-info/10 text-info-foreground",
  success: "border-success/30 bg-success/10 text-success-foreground",
  warning: "border-warning/30 bg-warning/10 text-warning-foreground",
  danger: "border-destructive/30 bg-destructive/10 text-destructive",
}
```

This guarantees that:
- Generated interfaces respect active light or dark mode seamlessly.
- Colors stay synchronized with Fleet Pi's OKLCH status tokens (`--success`, `--warning`, `--info`, `--destructive`).
- Agents are prevented from outputting unvetted Tailwind palette classes (such as `emerald-500` or `amber-500`).

### 4. Signature generation and contract synchronization

The OpenUI component catalog is communicated to the LLM via its system prompt. To prevent `@workspace/pi-protocol` from depending on React or `@openuidev/react-lang`, component specifications are compiled into static TypeScript:

1. **Extraction script:** `packages/hax-design/scripts/generate-openui-signatures.ts` invokes `openUILibrary.toSpec()`.
2. **Output file:** Writes the JSON specification to `packages/pi-protocol/src/openui-signatures.ts`:
   ```typescript
   // @generated — do not edit
   import type { PromptSpec } from "@openuidev/lang-core"

   export const openUIPromptSpec = { ... } as PromptSpec
   ```
3. **Prompt construction:** In `packages/pi-protocol/src/openui-prompt.ts`, `buildOpenUIPrompt()` converts `openUIPromptSpec` into system instructions guiding the model on how to declare valid `root = ...` programs.
4. **Continuous Integration validation:** Running:
   ```bash
   pnpm generate:openui-signatures -- --check
   ```
   verifies that `openui-signatures.ts` matches `openUILibrary`. If a developer modifies a component prop in `openui-library.tsx` without regenerating the protocol file, CI fails. The generated file is excluded from the Sonar duplication gate through `sonar.cpd.exclusions` in `sonar-project.properties`, and the script drops `schema` from `toSpec()` so only the prompt spec is written.

## Integration points

- **Chat transcript:** Injected into `FleetPiAgentChat` via `fleetPiAgentChatSlots.TextRenderer = GenerativeTextRenderer` (`packages/hax-design/src/components/fleet-pi/chat/fleet-pi-agent-chat.tsx`).
- **Prompt generator:** Consumed by `packages/pi-protocol/src/openui-prompt.ts` to instruct LLMs during conversation initialization.
- **User-facing documentation:** For user interaction guidelines and examples, see [OpenUI feature](features--openui).

## Key source files

| File | Purpose |
| --- | --- |
| `packages/hax-design/src/components/openui/openui-library.tsx` | Definition of 22 supported components, their Zod schemas, and `triggerButtonAction` |
| `packages/hax-design/src/components/openui/openui-renderer.tsx` | Core React renderer, state manager, and error diagnostic views |
| `packages/hax-design/src/components/openui/openui-utils.ts` | Regex tokenization and fenced block segmenter |
| `packages/hax-design/src/components/openui/tones.ts` | Semantic OKLCH status token bindings for UI components |
| `packages/hax-design/scripts/generate-openui-signatures.ts` | Code generator emitting `openui-signatures.ts` for pi-protocol |
| `packages/pi-protocol/src/openui-signatures.ts` | Generated static component specifications |
| `packages/pi-protocol/src/openui-prompt.ts` | System prompt builder embedding the OpenUI language manual |

## Entry points for modification

- **Adding a new OpenUI component:**
  1. Define the component in `src/components/openui/openui-library.tsx` using `defineComponent({ name, description, props, component })`.
  2. Add it to `openUILibrary = createLibrary({ components: [...] })`.
  3. Run `pnpm generate:openui-signatures` to update `packages/pi-protocol/src/openui-signatures.ts`.
  4. Run `pnpm --filter @workspace/hax-design test` to verify library tests pass.
- **Modifying component props:** Update the Zod schema in `openui-library.tsx` and run `pnpm generate:openui-signatures`.
- **Adjusting block detection syntax:** Modify regex patterns in `src/components/openui/openui-utils.ts`.
- **Changing tone colors:** Adjust mappings in `src/components/openui/tones.ts`.

## Related links

- [hax-design](packages--hax-design)
- [Agent elements](packages--hax-design--agent-elements)
- [Product shell](packages--hax-design--fleet-pi-shell)
- [OpenUI feature](features--openui)
- [pi-protocol](packages--pi-protocol)
- [Web frontend](apps--web--frontend)
- [Architecture](overview--architecture)
