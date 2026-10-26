# Frontend

Active contributors: Zachary Bensalem

The frontend of Fleet Pi is built on React 19, TanStack Router, and TanStack Query within `apps/web`. It coordinates client-side chat streaming, session storage, panel layouts, and model configuration. A foundational architectural invariant governs the application: all visual UI components live inside `@workspace/hax-design`, while `apps/web` focuses entirely on state management, hooks, and routing composition.

## Purpose

The frontend delivers a streamlined developer workspace for interacting with Pi coding agents. It provides smooth, low-latency streaming of model responses, reasoning traces, tool outputs, and plan progress cards. It also manages conversational forks, slash command auto-completions, responsive panel resizing, and theme synchronization.

## Directory and Layout

Frontend state logic, hooks, and route views are located in `apps/web/src/`:

```text
apps/web/src/
├── router.tsx                # TanStack Router instance & configuration
├── routeTree.gen.ts          # Auto-generated route tree
├── routes/
│   ├── __root.tsx            # HTML document shell, head metadata, TanStack Query provider
│   ├── index.tsx             # Main chat workspace view & component wiring
│   └── login.tsx             # Authentication interface
└── lib/
    ├── query-client.ts       # TanStack QueryClient singleton configuration
    ├── analytics/
    │   └── posthog.ts        # PostHog tracking, user identification, and reset
    └── pi/
        ├── use-pi-chat.ts    # Central chat lifecycle and streaming hook
        ├── use-chat-shell-state.ts     # Workspace UI state (model, panels, theme)
        ├── use-chat-storage.ts         # LocalStorage persistence for sessions & mode
        ├── use-chat-workspace-header.tsx # Header slot composition (Account, Sessions, Panels)
        ├── use-send-when-model-ready.ts # Submission gating during model loading
        ├── chat-stream-state.ts        # Pure reducer for NDJSON stream events
        ├── chat-queries.ts   # TanStack Query hooks for models, providers, resources
        ├── chat-client.ts    # HTTP client for REST & streaming chat endpoints
        └── slash-commands.ts # Slash command parsing and UI action resolution
```

## UI Architectural Invariant: `@workspace/hax-design`

The web application strictly adheres to the **Adapter Rule**:

- There is no `apps/web/src/components/` directory.
- All presentation layers, layout primitives, dialogs, buttons, discrete tabs, and agent tool cards live in the shared UI package `packages/hax-design`.
- `apps/web/src/routes/index.tsx` acts as an orchestrator: it invokes hooks from `apps/web/src/lib/pi/`, queries data via TanStack Query, and binds the resulting state to components imported from `@workspace/hax-design/components/fleet-pi/*`.

## Core Composition: React 19, Router, and Query

### Root Document and Shell

`apps/web/src/routes/__root.tsx` defines the document root. It mounts the HTML `<head>`, injects global stylesheets (`@workspace/hax-design/globals.css`), initializes PostHog analytics, and provides the `QueryClientProvider` containing the shared query client from `apps/web/src/lib/query-client.ts`.

### Main Workspace Shell

The primary workspace view in `apps/web/src/routes/index.tsx` renders `ChatWorkspaceLayout`, which structures the desktop and mobile views:

1. **Floating Pill Header**: Rendered via `useChatWorkspaceHeader`, placing the account menu on the left, session navigation and fork controls in the center, and panel launchers on the right.
2. **Chat Column**: Renders `FleetPiAgentChat` containing the message transcript, tool executions, plan decision cards, and the `InputBar` composer.
3. **Right Canvas Panel**: Hosts a resizable container for Workspace files, Pi Resources, or Artifacts, controlled by `RightPanelProvider` and `RightPanelShell`.
4. **Settings Dialog**: Houses settings tabs for appearance, providers, models, skills, sandbox, and the agent loop.

## Key Frontend Hooks

### 1. `usePiChat` (`apps/web/src/lib/pi/use-pi-chat.ts`)

The primary hook managing conversational state:
- **State**: Tracks `messages` (`ChatMessage[]`), execution `status` (`"ready"`, `"submitted"`, `"streaming"`, `"error"`), active `sessionMetadata`, session lists, activity labels, and steering/follow-up queues.
- **Turn Execution**: Dispatches turns via `sendMessage`, reading streamed NDJSON chunks through `chatClient.streamChat`.
- **Event Reduction**: Accumulates incremental chunks into messages using the pure reducer `applyChatStreamEvent`.
- **Abortion**: Exposes `abort()`, which cancels the client `AbortController` and signals the backend via `POST /api/chat/abort`.
- **Branch Forking**: Calls `forkSession()`, copying transcript state on the server and transitioning the browser to the new branched session ID.

### 2. `useChatShellState` (`apps/web/src/lib/pi/use-chat-shell-state.ts`)

Coordinates workspace-level UI interactions:
- **Model Resolution**: Resolves the user's preferred model via `resolvePreferredModelKey`, ensuring fallback to available models if a saved choice becomes unavailable.
- **Operating Modes**: Synchronizes agent operating modes (`"agent"`, `"plan"`, `"harness"`).
- **Panel Visibility**: Manages right panel selection (`"resources"`, `"workspace"`, `"artifacts"`, or `null`).
- **Canvas Sizing**: Tracks resizable canvas widths with `startHorizontalResize`, enforcing limits (default 50% viewport, clamped to 70% maximum).
- **Theme**: Manages dark, light, and system themes via `applyThemePreference` and CSS class toggling.

### 3. `useChatStorage` (`apps/web/src/lib/pi/use-chat-storage.ts`)

Handles client-side persistence in `localStorage`:
- **Scoped Session Pointers**: Preserves active session IDs separately by scope using `fleet-pi-chat-sessions`. Normal mode (`agent` and `plan`) shares one session pointer, while `harness` mode maintains an independent session pointer (`getChatSessionScope`).
- **SSR Hydration Safety**: Prevents React hydration mismatches by initializing state to deterministic defaults during SSR and reading `localStorage` values inside `useEffect` after mount.

### 4. `useSendWhenModelReady` (`apps/web/src/lib/pi/use-send-when-model-ready.ts`)

Eliminates race conditions when a user sends a prompt before the model catalog has loaded:
- Evaluates `isModelPickerReady` based on React Query status.
- If a message is submitted while models are loading, the hook intercepts and holds the promise.
- As soon as models settle, it dispatches the queued message with the selected model, preventing messages from inadvertently executing against hard-coded server defaults.

### 5. `useChatWorkspaceHeader` (`apps/web/src/lib/pi/use-chat-workspace-header.tsx`)

Constructs the floating pill header components:
- `left`: `AccountMenu` displaying authentication state, sign-in/out triggers, and settings shortcut.
- `center`: `SessionControls` rendering the active session name, fork button, new session button, and session history switcher.
- `right`: `RightPanelLauncherFromContext` providing discrete tab triggers to toggle side panels.

## Stream Reducer: `applyChatStreamEvent`

The stream reducer (`apps/web/src/lib/pi/chat-stream-state.ts`) is a pure function that applies incoming `ChatStreamEvent` frames to the active `ChatStreamSnapshot`:

```typescript
export function applyChatStreamEvent(
  transition: ChatStreamTransition,
  event: ChatStreamEvent
): ChatStreamTransition
```

Event handling rules:
- `start`: Initializes a new assistant `ChatMessage` and updates session metadata and activity labels.
- `delta`: Appends incremental text chunks to the current assistant message.
- `thinking`: Updates cumulative reasoning text in the message's thinking block.
- `tool`: Upserts tool execution parts, updating inputs, running states, and execution output.
- `plan`: Updates plan step counters, execution flags, and plan mode state.
- `queue`: Updates pending steering and follow-up message arrays.
- `compaction` / `retry`: Displays non-blocking activity indicators for context compaction or automatic API retries.
- `done`: Finalizes the message with canonical server-verified content and stop reasons.
- `error`: Attaches error notifications and marks turn completion.

## Slash Commands and Local UI Actions

The InputBar supports interactive slash commands (`apps/web/src/lib/pi/slash-commands.ts`). Commands are divided into two categories:

### Local UI Builtins

Commands starting with standard keywords are resolved by `resolveLocalSlashAction` directly in the browser and do not generate agent prompts:

| Command | Action Type | Result |
| --- | --- | --- |
| `/model [key]` | `open-model-picker` | Opens the model picker dropdown, optionally filtering by key. |
| `/models`, `/scoped-models` | `open-settings` (`tab: llm-models`) | Opens the Settings dialog directly to the LLM Models tab. |
| `/settings` | `open-settings` (`tab: appearance`) | Opens the Settings dialog to the Appearance tab. |
| `/config` | `open-settings` (`tab: pi-harness`) | Opens Settings to the Pi Harness configuration tab. |
| `/new` | `new-session` | Resets current session and initializes a clean conversation. |
| `/session` | `show-session` | Displays session identifier and storage metadata toast. |

### Discovered Skill Commands

Skill and resource commands (e.g. `/commit`, `/review`) are fetched dynamically from `GET /api/chat/commands` via `useChatCommands`. When selected, these commands pass through to the agent prompt with their required arguments.

## Right-Panel Wiring and Resizing

The right-hand side of the workspace provides contextual tooling:
- **Panels**: Includes `WorkspacePanel` (file tree and markdown preview), `ResourcesPanel` (installed skills, prompts, and extensions), and `ArtifactsPanel`.
- **Context Value**: `useRightPanelContextValue` (`apps/web/src/lib/pi/use-right-panel-context-value.ts`) aggregates file selection, directory navigation, and resource installation refreshes.
- **Resize Mechanics**: Uses `startHorizontalResize` from `@workspace/hax-design/lib/horizontal-resize`. Dragging the split handle smoothly adjusts panel widths while preserving user preference in `localStorage`.

## Analytics: PostHog Integration

Fleet Pi integrates PostHog for telemetry via `apps/web/src/lib/analytics/posthog.ts`:
- **Initialization**: Triggered on mount in `apps/web/src/routes/__root.tsx`.
- **Identity Tracking**: When an authenticated user signs in, `identifyAnalyticsUser` binds their user ID and email.
- **Privacy & Reset**: When signing out, `resetAnalytics` immediately clears stored person profiles and session recordings.

## Key Abstractions

| Abstraction | Path | Purpose |
| --- | --- | --- |
| `usePiChat` | `apps/web/src/lib/pi/use-pi-chat.ts` | Complete chat turn lifecycle, message history, and streaming state hook. |
| `useChatShellState` | `apps/web/src/lib/pi/use-chat-shell-state.ts` | Controls model selections, panel visibility, themes, and canvas dimensions. |
| `useChatStorage` | `apps/web/src/lib/pi/use-chat-storage.ts` | Manages scoped session pointers and mode preferences in `localStorage`. |
| `applyChatStreamEvent` | `apps/web/src/lib/pi/chat-stream-state.ts` | Pure event reducer translating NDJSON stream frames into immutable message state. |
| `resolveLocalSlashAction` | `apps/web/src/lib/pi/slash-commands.ts` | Maps slash commands to client-side UI actions. |

## Key Source Files

| File | Purpose |
| --- | --- |
| `apps/web/src/routes/index.tsx` | Main application route wiring shell hooks to hax-design components. |
| `apps/web/src/routes/__root.tsx` | Application HTML root, global CSS import, and QueryClient provider. |
| `apps/web/src/lib/pi/use-pi-chat.ts` | Primary hook managing streaming NDJSON chat turns. |
| `apps/web/src/lib/pi/chat-stream-state.ts` | Pure reducer for incremental message and tool state updates. |
| `apps/web/src/lib/pi/slash-commands.ts` | Slash command definitions and local action resolution. |
| `apps/web/src/lib/pi/chat-queries.ts` | TanStack Query definitions for chat models, providers, and settings. |

## Entry Points for Modification

- **Adding a Local Slash Command**: Declare the command in `WEB_BUILTIN_SLASH_COMMANDS` and handle its action in `resolveLocalSlashAction` in `apps/web/src/lib/pi/slash-commands.ts`.
- **Modifying Stream Event Handling**: Update `applyChatStreamEvent` in `apps/web/src/lib/pi/chat-stream-state.ts` to support new event types or alter how tools/thinking render.
- **Customizing Header Controls**: Modify `useChatWorkspaceHeader` in `apps/web/src/lib/pi/use-chat-workspace-header.tsx`.

## Related Links

- [Web app](apps--web)
- [Chat API](apps--web--chat-api)
- [Pi integration](apps--web--pi-integration)
- [Durable hosting](apps--web--durable-hosting)
- [hax-design UI package](packages--hax-design)
- [Agent elements](packages--hax-design--agent-elements)
- [Fleet Pi shell](packages--hax-design--fleet-pi-shell)
