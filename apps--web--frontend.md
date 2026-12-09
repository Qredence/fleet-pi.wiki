# Frontend

Active contributors: Zachary Bensalem

The browser side of Fleet Pi is one route that wires data hooks to a layout. `apps/web/src/routes/index.tsx` owns fetching, session state, model and mode selection, theme, and panel state; `@workspace/hax-design` owns the markup and calls back through props. Two `.tsx` files sit under `lib/`, and neither defines product markup: `apps/web/src/lib/pi/chat-panel.tsx` is a prop adapter around a hax-design export, and `apps/web/src/lib/pi/use-chat-workspace-header.tsx` builds the header slot elements.

## Directory layout

```
apps/web/src/
├── routes/
│   ├── __root.tsx                 QueryClientProvider, initAnalytics, Toaster
│   ├── index.tsx                  ChatWorkspaceShell: the composition seam
│   └── login.tsx                  LoginPage wiring (email, Google, anonymous)
└── lib/
    ├── query-client.ts            Query client factory and browser singleton
    ├── analytics/posthog.ts       initAnalytics, identify, funnel captures
    └── pi/
        ├── use-pi-chat.ts         Session, messages, status, queue, plan labels
        ├── use-pi-chat-messaging.ts       sendMessage, queueFollowUp, stream dispatch
        ├── use-pi-chat-forbidden-session.ts  403 recovery and failure handling
        ├── use-chat-shell-state.ts        Mode, model key, theme, panel, width
        ├── use-chat-storage.ts    localStorage session and mode per scope
        ├── use-chat-view.ts       Active session label, context suggestions
        ├── use-chat-workspace-header.tsx  Header props
        ├── use-pending-question-bar.ts    Detects an unanswered tool-Question
        ├── use-local-slash-actions.ts     Local slash commands as UI actions
        ├── use-resource-install-refresh.ts  Refetch after resource_install
        ├── use-right-panel-context-value.ts  Right panel context value
        ├── use-send-when-model-ready.ts   Holds the first send until models load
        ├── chat-queries.ts        TanStack Query hooks
        ├── chat-client.ts         Typed API client
        ├── chat-fetch.ts          fetchJson, readChatStream, error types
        ├── chat-stream-state.ts   ChatStreamEvent reducer
        ├── slash-commands.ts      Builtins, local actions, suggestions
        └── chat-panel.tsx         Props adapter to FleetPiAgentChat
```

## Key abstractions

| Abstraction | File | Responsibility |
| --- | --- | --- |
| `ChatWorkspaceShell` | `apps/web/src/routes/index.tsx` | Calls every hook and composes header, layout, panel, settings dialog |
| `usePiChat` | `apps/web/src/lib/pi/use-pi-chat.ts` | Messages, status, queue, plan and activity labels, session metadata, session list |
| `usePiChatMessaging` | `apps/web/src/lib/pi/use-pi-chat-messaging.ts` | `sendMessage`, `queueFollowUp`, stream dispatch, analytics captures |
| `useChatShellState` | `apps/web/src/lib/pi/use-chat-shell-state.ts` | Mode, model key, right panel, canvas width, theme |
| `useChatStorage` | `apps/web/src/lib/pi/use-chat-storage.ts` | Per-scope session metadata and mode in `localStorage` |
| `chatClient` | `apps/web/src/lib/pi/chat-client.ts` | One method per endpoint, Zod-validated responses |
| `chat-queries.ts` | `apps/web/src/lib/pi/chat-queries.ts` | Query keys, queries, mutations for models, providers, resources, commands, settings, workspace |
| `applyChatStreamEvent` | `apps/web/src/lib/pi/chat-stream-state.ts` | Pure reducer from stream event to message snapshot |
| `readChatStream` | `apps/web/src/lib/pi/chat-fetch.ts` | Splits the NDJSON body on newlines and parses each frame |
| `buildSlashCommands` | `apps/web/src/lib/pi/slash-commands.ts` | Command catalog or builtins plus skill and prompt commands |
| `useLocalSlashActions` | `apps/web/src/lib/pi/use-local-slash-actions.ts` | Maps local commands to model picker, Settings, new session |
| `useSendWhenModelReady` | `apps/web/src/lib/pi/use-send-when-model-ready.ts` | Holds the first submit until the model picker settles |

## How it works

Typing `/` opens the command listbox fed by `/api/chat/commands`; arrow keys move the active option and Enter runs it.

![Fleet Pi slash command suggestions](../../images/web-slash-commands.png)

```mermaid
graph TD
    Root["__root.tsx: QueryClientProvider + initAnalytics"] --> Shell["routes/index.tsx: ChatWorkspaceShell"]
    Shell --> Queries["chat-queries.ts"]
    Queries --> Client["chat-client.ts"]
    Client --> Fetch["chat-fetch.ts"]
    Shell --> Storage["use-chat-storage.ts"]
    Shell --> ShellState["use-chat-shell-state.ts"]
    Shell --> Chat["use-pi-chat.ts"]
    Chat --> Messaging["use-pi-chat-messaging.ts"]
    Messaging --> Reducer["chat-stream-state.ts"]
    Shell --> Ready["use-send-when-model-ready.ts"]
    Shell --> Panels["use-right-panel-context-value.ts"]
    Panels --> Hax["hax-design: layout, panels, settings"]
    Shell --> Hax
```

### Route orchestration

`apps/web/src/routes/index.tsx` exports a loader reporting `hostedAgentOnly: isCloudflareDeployment()` and a `Chat` component rendering `ChatWorkspaceShell`. Inside the shell, in order:

1. `useOptionalUser()`, plus `identifyAnalyticsUser` in an effect.
2. `useChatProviders`, `useChatModels`, `useChatModelCatalog` (only while Settings is open), `useDiscoverChatModels`.
3. `useChatShellState(modelsData)` for mode, model key, theme, right panel, canvas width, and the persisted session.
4. `useChatResources`, `useChatCommands`, `useChatSettings`, and `useWorkspaceTree` (enabled only when the right panel is resources, workspace, or artifacts).
5. `usePiChat(modelSelection, mode, { initialSessionMetadata, onModeChange, persistSession, hostedAgentOnly, steeringMode })`.
6. `useSendWhenModelReady(sendMessage, isModelPickerReady(...))`, which is what the composer calls.
7. `useResourceInstallRefresh`, `usePendingQuestionBar`, `useActiveSessionLabel`, `useChatSuggestions`, `useLocalSlashActions`, `useRightPanelContextValue`, and `useChatWorkspaceHeader`.

It renders `ChatCommandPalette`, then `RightPanelProvider` wrapping `ChatWorkspaceLayout` (three header slots plus `RightPanelShell`), `ChatPanel` inside the layout, and `SettingsDialog` outside.

### Session and message state

`usePiChat` holds `messages`, `status` (`ready` | `submitted` | `streaming` | `error`), `error`, `sessionMetadata`, `sessions`, `activityLabel`, `planLabel`, and `queue`. Each setter is mirrored in a ref so stream callbacks and memoized children read current values instead of a stale closure.

`usePiChatMessaging` owns both send paths:

- **Idle:** abort any prior controller, set `submitted`, append the user message, call `client.streamMessage`, route each frame through `handleStreamEvent`. That handler throws on an `error` frame; otherwise it passes the frame to `applyChatStreamEvent` and writes the returned snapshot into state. `start` flips status to `streaming`, `done` flips it to `ready` and refreshes the session list.
- **Busy:** when `status === "streaming"`, the message is appended optimistically and sent with `streamingBehavior` from `hostedWhenBusy` (`apps/web/src/lib/pi/hosted-busy-delivery.ts`): `steer` for hosted unless the saved steering mode is `one-at-a-time`, `followUp` otherwise and always locally. Only the `queue` frame's lists are used from that response.

`usePiChatForbiddenSession` recovers from a 403 on another user's session by starting a fresh one; `failChatRequest` sets error state and toasts otherwise.

### Query client and transport

`apps/web/src/lib/query-client.ts` sets `staleTime: 60_000`, `retry: 1`, and `refetchOnWindowFocus: false`. On the server it returns a new client per call; in the browser it memoizes one instance.

`chat-queries.ts` owns the key namespace (`["chat", "models"]`, `["chat", "providers"]`, `["workspace", "tree"]`, and so on) and the invalidation graph: a settings save invalidates models, the catalog, resources, and commands; a provider mutation invalidates models, the catalog, and settings.

`chat-client.ts` is the only place that knows URLs. It validates every JSON response against the matching schema from `@workspace/pi-protocol/chat-protocol.zod` through `fetchValidatedJson`, attaches the auth bearer from `apps/web/src/lib/auth/use-auth.ts`, and retries once on 401 after clearing the cached token. `chat-fetch.ts` supplies `fetchJson`, `readChatStream`, `metadataUrl`, and `ChatRequestError`.

### Login and analytics

`apps/web/src/routes/login.tsx` renders `LoginPage` from hax-design with email sign-in, email sign-up, Google social sign-in, and a "continue without auth" path that appears only when `isLocalAnonymousAuthAllowed()` is true. An existing session redirects to `/`.

Analytics is opt-in by configuration. `apps/web/src/routes/__root.tsx` calls `initAnalytics()` once; `apps/web/src/lib/analytics/posthog.ts` no-ops without `VITE_PUBLIC_POSTHOG_KEY`, identifies the user after sign-in, and resets on sign-out from `use-chat-workspace-header.tsx`. The funnel captures in this app are `chat_session_started` on a session's first message and `conversation_saved` when a stream completes.

### Slash commands

`buildSlashCommands(resources, enableSkillCommands, commandsData)` prefers the `/api/chat/commands` catalog when non-empty, and otherwise falls back to `WEB_BUILTIN_SLASH_COMMANDS` plus active skills and prompts when the setting allows.

Builtins are local UI actions, not prompts: `/model` opens the picker (or sets a known key), `/models` and `/scoped-models` open Settings on LLM Models, `/settings` opens Appearance, `/config` opens Pi Harness, `/new` starts a session, `/session` toasts the current ids. `resolveLocalSlashAction` returns `null` for anything else, and `useLocalSlashActions` returns `false` so the caller sends the input to the agent.

### Theme and panel state

`useChatShellState` reads and writes the stored theme through `@workspace/hax-design/lib/canvas-utils`, applies it on change, and listens to `prefers-color-scheme` while the preference is `system`. The right panel is one value (`null` | resources | workspace | artifacts) plus a selected workspace path and a canvas width clamped on viewport resize. Width is persisted and re-read when the panel opens from closed.

`useRightPanelContextValue` packages resources, workspace tree, providers, settings, and the save and refresh callbacks into the `RightPanelProvider` value, which keeps the panels presentational.

## Integration points

| Direction | Interface |
| --- | --- |
| To the API | `apps/web/src/lib/pi/chat-client.ts` and `apps/web/src/lib/pi/chat-fetch.ts` |
| To protocol types | `@workspace/pi-protocol/chat-protocol` and `chat-types` |
| To UI | `@workspace/hax-design/components/fleet-pi/*` and `lib/pi/chat-helpers` |
| To analytics | `apps/web/src/lib/analytics/posthog.ts` |
| To auth | `apps/web/src/lib/auth/use-auth.ts` |
| To the workspace panel | `apps/web/src/lib/workspace/client.ts` |

## Entry points for modification

| Change | File |
| --- | --- |
| Wire a new endpoint into the UI | `apps/web/src/lib/pi/chat-queries.ts`, then `apps/web/src/routes/index.tsx` |
| Change how a stream frame updates state | `apps/web/src/lib/pi/chat-stream-state.ts` |
| Change send or queue behavior | `apps/web/src/lib/pi/use-pi-chat-messaging.ts` |
| Change session persistence keys | `apps/web/src/lib/pi/use-chat-storage.ts` |
| Change composer readiness | `apps/web/src/lib/pi/use-send-when-model-ready.ts` |
| Add a slash command | `apps/web/src/lib/pi/slash-commands.ts` |
| Change panel props | `apps/web/src/lib/pi/use-right-panel-context-value.ts` |
| Change markup | `packages/hax-design/src/components/fleet-pi/`, never under `apps/web` |

## Key source files

| File | Role |
| --- | --- |
| `apps/web/src/routes/index.tsx` | Composition seam: hooks, header, layout, panels, settings |
| `apps/web/src/routes/__root.tsx` | Query provider, analytics init, toaster, document shell |
| `apps/web/src/routes/login.tsx` | Login page wiring |
| `apps/web/src/lib/query-client.ts` | Query client defaults and browser singleton |
| `apps/web/src/lib/pi/use-pi-chat.ts` | Chat state owner |
| `apps/web/src/lib/pi/use-pi-chat-messaging.ts` | Send, queue, stream dispatch, funnel events |
| `apps/web/src/lib/pi/use-chat-shell-state.ts` | Mode, model, theme, panel, width |
| `apps/web/src/lib/pi/use-chat-storage.ts` | `localStorage` persistence per mode scope |
| `apps/web/src/lib/pi/chat-queries.ts` | Query keys, queries, mutations |
| `apps/web/src/lib/pi/chat-client.ts` | Typed HTTP client |
| `apps/web/src/lib/pi/chat-fetch.ts` | Fetch helpers, NDJSON reader, error mapping |
| `apps/web/src/lib/pi/chat-stream-state.ts` | Stream reducer |
| `apps/web/src/lib/pi/slash-commands.ts` | Builtins, local actions, suggestions |

Related: [Web app](apps--web) · [Chat API](apps--web--chat-api) · [Web app shell](packages--hax-design--fleet-pi-shell) · [Chat feature](features--chat) · [Transcript and events](primitives--transcript-and-events)
