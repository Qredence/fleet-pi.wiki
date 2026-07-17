# Hax-design UI library

`@workspace/hax-design` is the single source of truth for Fleet Pi UI components. It lives at `packages/hax-design/` and follows a shadcn-style registry pattern: primitives (Base UI), agent chat surfaces (agent-elements), Fleet Pi layout and panels (fleet-pi), generative OpenUI components (openui), and Tailwind theme assets.

## Purpose

Keep all user interface code in one package so the application at `apps/web` merely composes exports. This prevents UI drift between surfaces, enforces the design system documented in `DESIGN.md`, and makes it straightforward to verify that every visual element follows the Quiet Chrome and Focused Studio principles.

## Directory layout

```
packages/hax-design/src/
├── components/
│   ├── agent-elements/     Generic agent chat components
│   │   ├── agent-chat.tsx       Root AgentChat shell
│   │   ├── message-list.tsx     Scrollable message transcript
│   │   ├── input-bar.tsx        Message composer with actions
│   │   ├── input/               Sub-components: mode-selector, model-picker, suggestions, popover
│   │   ├── tools/               Tool part renderers
│   │   ├── question/            Question prompt renderer
│   │   ├── user-message.tsx     User message bubble
│   │   ├── markdown.tsx         Markdown renderer
│   │   ├── error-message.tsx    Error state card
│   │   ├── spiral-loader.tsx    Streaming indicator
│   │   └── types.ts             Shared types
│   ├── fleet-pi/            Fleet Pi-specific surfaces
│   │   ├── chat/                FleetPiAgentChat, FleetPiInputBar, tool renderer, stop control
│   │   ├── layout/              ChatHeader, ChatWorkspaceLayout, right-panel context/registry/shell
│   │   ├── pi/                  SettingsDialog, resources-panel, workspace-panel, right-panel-launcher
│   │   ├── primitives/          ChromePillButton, DiscreteTabs, ItemRow, SettingsPane, Surface
│   │   └── styles/              Token constants, CSS module files
│   ├── openui/              Generative UI (OpenUI Lang)
│   │   ├── openui-renderer.tsx  Stream-aware renderer that splits markdown + OpenUI blocks
│   │   ├── openui-library.tsx   All OpenUI component implementations
│   │   ├── openui-utils.ts      Content segmenter
│   │   └── tones.ts             Shared tone/color tokens for OpenUI components
│   ├── primitives/           shadcn-style base components
│   │   ├── button.tsx           Button variants
│   │   ├── card.tsx             Card container
│   │   ├── dialog.tsx           Modal dialog
│   │   ├── select.tsx           Select menu
│   │   ├── input.tsx            Text input
│   │   ├── tabs.tsx             Tab triggers and panels
│   │   ├── tabs-subtle.tsx      Quiet-chrome tab variant
│   │   ├── badge.tsx            Status badge
│   │   ├── switch.tsx           Toggle switch
│   │   ├── command.tsx          Command palette (cmdk)
│   │   ├── field.tsx            Form field with label and error
│   │   ├── table.tsx            Data table
│   │   ├── scroll-area.tsx      Scrollable container
│   │   ├── separator.tsx        Visual divider
│   │   ├── skeleton.tsx         Loading placeholder
│   │   ├── chart.tsx            Recharts wrapper
│   │   └── ...
│   └── ui/                   Additional Base UI primitives (breadcrumb, sidebar, tabs-primitive)
├── hooks/                   React hooks (use-mobile, use-right-panel, etc.)
├── lib/
│   ├── pi/                     Pi protocol helpers (chat-helpers, chat-protocol re-exports)
│   ├── canvas-utils.ts         Right-panel canvas state (RightPanel type, panel IDs)
│   ├── layout-constants.ts     Breakpoints, dimensions, CSS class constants
│   ├── horizontal-resize.ts    Drag-to-resize logic
│   ├── workspace-path-nav.ts   Workspace tree path utilities
│   ├── springs.ts              Framer Motion spring configs
│   ├── utils.ts                cn() and general utilities
│   └── shape-context.tsx       Shape context provider
└── styles/
    └── globals.css             Tailwind v4 setup, theme variables, CSS imports
```

## Key abstractions

### Agent-elements

Generic, reusable agent chat components that are not Fleet Pi-specific. The `AgentChat` component at `agent-chat.tsx` is the root shell that composes `MessageList`, `InputBar`, suggestion pills, and slot overrides. `MessageList` renders a scrollable transcript with tool part rendering, streaming indicators, and copy toolbars. `InputBar` provides the composer with textarea, attachment support, and action slots. These components are designed to be usable by any agent chat surface, not just Fleet Pi.

### Fleet Pi components

Fleet Pi-specific layer that wraps agent-elements with Fleet Pi chrome. `FleetPiAgentChat` (`fleet-pi/chat/fleet-pi-agent-chat.tsx`) passes a custom InputBar slot (`FleetPiInputBar`), a custom ToolRenderer (`FleetPiToolRenderer`), and the generative text renderer. The InputBar adds mode selector (Agent/Plan/Harness), model picker, stop control, and Fleet Pi suggestion styling.

The layout layer provides `ChatWorkspaceLayout` (grid layout with header row and content + panel columns) and `ChatHeader` (account menu, sessions, new session, documentation link). The right-panel system uses `DiscreteTabs` launcher buttons backed by `RightPanelProvider` context, with panels for Pi Resources, Workspace tree, and Artifacts.

### Settings dialog

`packages/hax-design/src/components/fleet-pi/pi/settings-dialog.tsx` implements the full Settings UI with a sidebar-13 shadcn layout. Sections include Appearance, Sandbox, Providers, LLM Models, Skills, and Pi Harness. Settings state is managed through the `RightPanelContext` provider. It composes sub-sections from `config-panel/sections/` (personalization, provider credentials, model defaults, resources, sandbox provider).

### OpenUI (generative UI)

The `openui/` directory implements the OpenUI Lang runtime for Fleet Pi. `openui-renderer.tsx` handles an agent response that may contain interleaved Markdown and fenced ````openui code blocks. It segments the content and renders each block through the `Renderer` component from `@openuidev/react-lang`, using the component library defined in `openui-library.tsx`. Component signatures are generated at `packages/pi-protocol/src/openui-signatures.ts`.

### Design tokens

- **`globals.css`** -- Tailwind v4 setup with `@theme inline` block defining Inter Variable font tokens, radius scale, and CSS custom properties for light/dark color palettes.
- **`styles/tokens.ts`** -- Fleet Pi-specific CSS class constants for chrome pills, discrete tabs, suggestion items, panel overlays, field controls, and hit-area expanders. Also `fleetPiSectionSurface` and `fleetPiRowSurface` CVA variants for configuration surfaces.

## Integration points

- **`apps/web/src/routes/`** composes Fleet Pi components (e.g., `index.tsx` uses `FleetPiAgentChat`, `ChatWorkspaceLayout`, `ChatHeader`, `RightPanelLauncherFromContext`).
- **`agent-elements/`** components are generic and could be extracted for use in other projects.
- **`fleet-pi/primitives/DiscreteTabs`** is the main tab control for the right-panel launcher and Settings mobile nav.
- **`fleet-pi/styles/tokens.ts`** is referenced by all Fleet Pi components for consistent chrome styling.
- **RightPanelContext** (`layout/right-panel-context.tsx`) is consumed by `settings-dialog.tsx`, `workspace-panel.tsx`, and `resources-panel.tsx`.

## Entry points for modification

| File | Purpose |
|---|---|
| `components/agent-elements/agent-chat.tsx` | Root chat shell -- modify message list / input bar orchestration |
| `components/agent-elements/message-list.tsx` | Message rendering -- tool parts, streaming, scroll behavior |
| `components/agent-elements/input-bar.tsx` | Composer -- text input, attachments, suggestions |
| `components/fleet-pi/chat/fleet-pi-agent-chat.tsx` | Fleet Pi chat shell wrapping AgentChat |
| `components/fleet-pi/chat/fleet-pi-input-bar.tsx` | Fleet Pi InputBar with mode/model/stop controls |
| `components/fleet-pi/pi/settings-dialog.tsx` | Full Settings dialog with nav and sections |
| `components/fleet-pi/pi/workspace-panel.tsx` | Workspace tree and file preview panel |
| `components/fleet-pi/pi/right-panel-launcher.tsx` | Right panel launcher and mobile overlay |
| `components/fleet-pi/layout/chat-header.tsx` | Header chrome (account menu, sessions) |
| `components/fleet-pi/layout/chat-workspace-layout.tsx` | Shell grid layout |
| `components/fleet-pi/primitives/discrete-tab.tsx` | Pill-shaped tab triggers |
| `components/fleet-pi/primitives/chrome-pill.tsx` | Header pill buttons |
| `components/openui/openui-renderer.tsx` | OpenUI Lang rendering pipeline |
| `styles/globals.css` | Theme variables and Tailwind config |
| `lib/pi/chat-helpers.ts` | Mode definitions, model option mapping, session label utilities |

## See also

- [Package overview](packages)
- [Primitives](primitives)
- [pi-protocol](packages--pi-protocol)
- [Architecture](overview--architecture)
- [DESIGN.md](../../DESIGN.md) -- full design system specification
- [Glossary](overview--glossary)
