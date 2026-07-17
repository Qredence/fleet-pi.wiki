# OpenUI

OpenUI is the inline generative UI system in Fleet Pi. The Pi agent can emit programs written in OpenUI Lang (a declarative DSL), and the chat client renders them as interactive React components using the `@openuidev/react-lang` renderer with a custom component library.

## Purpose

Allow the Pi agent to generate interactive UI components -- cards, forms, charts, tables, dialogs, and more -- directly within the chat transcript, without requiring pre-built templates or manual React component authoring.

## Key source files

| File | Role |
|---|---|
| `packages/hax-design/src/components/openui/openui-renderer.tsx` | Main renderer: segments content, renders OpenUI blocks with error diagnostics |
| `packages/hax-design/src/components/openui/openui-library.tsx` | Custom component library with 23 registered components |
| `packages/hax-design/src/components/openui/openui-utils.ts` | Content segmentation and fence detection utilities |
| `packages/hax-design/src/components/openui/tones.ts` | Tone classes (default, info, success, warning, danger) for OpenUI components |

## How it works

### Content segmentation

The Pi agent emits OpenUI programs inside fenced code blocks:

````markdown
Some explanatory text.

```openui
root = Stack(
  children: [
    Heading(text: "Results", level: 2),
    Card(title: "Analysis", content: ...)
  ]
)
```

More text.
````

The `segmentOpenUIContent()` function in `openui-utils.ts` splits the assistant's text into alternating markdown and OpenUI segments:

1. Detects fenced blocks with `openui` or `openui-lang` language tags.
2. Strips the fence markers and passes only the program content.
3. If the entire content is a single OpenUI program, returns a single segment.
4. Returns an array of `{ type: "markdown" | "openui", content: string }` segments.

The `stripOpenUIWrapper()` function removes fence markers, and `isOpenUIProgram()` checks if the content starts with `root =`.

### Rendering pipeline

The `GenerativeTextRenderer` component in `openui-renderer.tsx` handles rendering:

1. Calls `segmentOpenUIContent()` to split content into segments.
2. For markdown segments: renders with the standard `Markdown` component.
3. For OpenUI segments: renders with `OpenUIBlock`, which wraps `@openuidev/react-lang`'s `Renderer` component.
4. Each OpenUI block maintains its own state via `stateByBlock`, keyed by `{messageId}:{index}`.
5. Action events (button clicks, interactions) trigger `onOpenUIAction` callbacks that send messages back to the chat.

### Component library

The OpenUI component library (`openui-library.tsx`) is created via `@openuidev/react-lang`'s `createLibrary()`. It includes 23 components:

| Component | Description |
|---|---|
| `Root` | Top-level container (required root component) |
| `Stack` | Flexbox layout for children (row or column) |
| `Grid` | CSS grid layout with configurable columns |
| `Group` | Wrapping horizontal group for items |
| `Heading` | Section heading (levels 1-4) |
| `Text` | Body text with tone and size variants |
| `Button` | Interactive button that triggers actions or messages |
| `Input` | State-bound text input with reactive value |
| `Select` | Dropdown selector with reactive state binding |
| `Switch` | Toggle switch bound to boolean reactive state |
| `Card` | Chat-sized card container with tone and width variants |
| `Badge` | Small status badge with tone variants |
| `Callout` | Highlighted note with Alert styling and tone variants |
| `KeyValue` | Single label/value row |
| `Metric` | Compact KPI metric card |
| `ProgressBar` | Progress indicator with label |
| `List` | Bulleted or numbered text list |
| `CodeBlock` | Preformatted code or command output |
| `Table` | Data table with columns and rows |
| `BarChart` | Bar chart using Recharts for data visualization |
| `Divider` | Horizontal divider with optional label |
| `Modal` | Overlay dialog bound to boolean reactive state |

### Tone system

The tone system (`tones.ts`) provides semantic status coloring for components:

- **Default**: Neutral card/background styling.
- **Info**: Blue-tinted border and background.
- **Success**: Green-tinted border and background.
- **Warning**: Yellow/amber-tinted border and background.
- **Danger**: Red-tinted border and background (uses destructive variants).

Each component accepts a `tone` prop with appropriate styling applied through `toneClasses`, `textToneClasses`, and `badgeToneClasses` maps.

### Reactive state

OpenUI supports reactive state binding through `@openuidev/react-lang`'s `reactive()` and `useStateField()`:

```openui
root = Stack(children: [
  Input(name: "query", value: searchQuery, placeholder: "Search..."),
  Button(label: "Submit", action: "Search for {searchQuery}")
])
```

The `useStateField` hook creates a two-way binding between the UI component and a named state variable. Changes propagate automatically.

### Error handling

The `OpenUIBlock` component catches and displays errors at two levels:

1. **Parse/validation errors**: Reported via `onError` callback from the Renderer (warnings about unresolved references, etc.).
2. **Runtime errors**: Set via `runtimeErrors` state.

The `OpenUIDiagnostics` component renders error summaries in a collapsible red-bordered section with the raw AI-generated output for debugging.

### Action callbacks

When a user interacts with an OpenUI component (e.g., clicks a button), the `onAction` handler extracts the action message:

- `OpenUrl` actions: ignored (no automatic URL opening).
- `ContinueConversation` actions: uses the message parameter.
- All other actions: uses `humanFriendlyMessage` as the message.

The extracted message is passed to the parent `onOpenUIAction` callback, which sends it back to the chat as a new user message.

## Integration points

- **Pi runtime**: The Pi agent's system prompt includes an OpenUI prompt constructed via `buildOpenUIPrompt()` from `@workspace/pi-protocol/openui-prompt`. This instructs the agent on when and how to emit OpenUI programs.
- **Chat streaming**: OpenUI blocks are rendered within the chat message stream. The `GenerativeTextRenderer` replaces the standard markdown renderer for assistant messages.
- **Plan execution**: The execution context prompt includes an OpenUI prompt for plan progress visualization.
- **Signature generation**: OpenUI prompt signatures are regenerated with `pnpm generate:openui-signatures`, which writes to `packages/pi-protocol/src/openui-signatures.ts`.

## Entry points for modification

- To add a new OpenUI component: define it with `defineComponent()` and register it in the library array in `packages/hax-design/src/components/openui/openui-library.tsx`.
- To change the rendering pipeline or error display: edit `packages/hax-design/src/components/openui/openui-renderer.tsx`.
- To change content segmentation logic: edit `packages/hax-design/src/components/openui/openui-utils.ts`.
- To add or modify tone classes: edit `packages/hax-design/src/components/openui/tones.ts`.
- To change the Pi agent's OpenUI prompt: edit `packages/pi-protocol/src/openui-prompt.ts`.
