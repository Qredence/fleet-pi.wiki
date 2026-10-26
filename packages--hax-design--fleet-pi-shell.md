# Product shell

Active contributors: Zachary Bensalem

`packages/hax-design/src/components/fleet-pi/` implements the application shell and product chrome for Fleet Pi. It defines the workspace layout grid, floating header chrome, resizable side panels (Resources, Workspace, Artifacts), the tabbed Settings dialog with its configuration sections, and foundational UI primitives.

## Purpose

The Fleet Pi shell wraps the reusable agent chat into a dedicated developer workspace:

- **Calm, unobtrusive chrome.** Adheres to the Quiet Chrome design pattern: floating pill-shaped controls that remain subdued (`bg-sidebar`) until hovered or active (`bg-background`).
- **Responsive workspace canvas.** Features an inline resizable panel on desktop viewports (≥960px) that transforms into a compact sheet overlay on mobile screens (<960px).
- **Integrated workspace context.** Seamlessly connects tool execution cards in the chat transcript with file viewing, artifacts exploration, and live resource inspection.
- **Unified settings interface.** A centralized Settings dialog following the shadcn sidebar-13 pattern to manage LLM providers, model defaults, Daytona sandboxes, and agent loop budgets.

## Directory layout

```text
packages/hax-design/src/components/fleet-pi/
├── chat-command-palette.tsx        # Slash command palette overlay
├── not-found-page.tsx              # Standalone 404 page
├── ui-error-boundary.tsx           # Error boundary for shell surfaces
├── auth/
│   └── login-page.tsx              # Authentication login screen
├── chat/
│   ├── fleet-pi-agent-chat.tsx     # Shell chat wrapper configuring slots
│   ├── fleet-pi-input-bar.tsx      # InputBar wrapper with suggestion styles
│   ├── fleet-pi-tool-renderer.tsx  # Tool card router wiring workspace clicks
│   ├── chat-stop-control.tsx       # Dedicated abort button
│   └── fleet-pi-agent-chat.css     # Shell-specific focus outline overrides
├── icons/
│   └── google-icon.tsx             # Brand icon SVG
├── layout/
│   ├── chat-workspace-layout.tsx   # Top-level CSS grid layout
│   ├── chat-header.tsx             # Floating pill header, account & session menus
│   ├── right-panel-context.tsx     # Contexts: ChatPanelData, WorkspaceTree, SettingsActions
│   ├── right-panel-registry.tsx    # Panel definitions (resources, workspace, artifacts)
│   └── right-panel-shell.tsx       # Orchestrates ResizableCanvas and MobilePanel
├── pi/
│   ├── resizable-canvas.tsx        # Desktop panel with drag-to-resize handle
│   ├── right-panel-launcher.tsx    # TabsSubtle launcher and MobilePanel overlay
│   ├── resources-panel.tsx         # Pi Resources list (skills, prompts, extensions)
│   ├── workspace-panel.tsx         # Workspace directory tree and file viewer
│   ├── artifacts-panel.tsx         # Scoped workspace viewer for agent-workspace/artifacts
│   ├── artifacts-utils.ts          # Path filters and scopes for artifacts
│   ├── shared.tsx                  # Resource grouping and tree search helpers
│   ├── skeleton-loaders.tsx        # Placeholder loading skeletons
│   ├── tool-renderers.tsx          # Custom renderers for workspace_write and Pi extensions
│   ├── settings-dialog.tsx         # Main Settings dialog container
│   ├── settings-sections.ts        # Section manifest and icons
│   ├── config-panel/               # Section view components and credential editors
│   │   ├── sections/               # Providers, models, resources, sandbox, agent-loop
│   │   └── shared/                 # Credential fields, model patterns, brand icons
│   └── settings/                   # Form controllers and tab pane bindings
├── primitives/
│   ├── chrome-pill.tsx             # Floating pill button component
│   ├── discrete-tab.tsx            # Inline pill tabs with CSS grid label expansion
│   ├── discrete-tab.css            # Keyframe animations for tab expansion
│   ├── item-row.tsx                # Standard 3-slot row surface for settings and lists
│   ├── surface.tsx                 # RowSurface component wrapping CVA tokens
│   ├── settings-pane.tsx           # Settings content pane with header actions
│   └── centered-loader.tsx         # Accessible spinner for full-panel loads
└── styles/
    └── tokens.ts                   # Composed Tailwind class strings and CVA definitions
```

## Component tree

```mermaid
graph TD
    Layout[ChatWorkspaceLayout] --> Header[chat-header: Floating Chrome]
    Header --> HeaderLeft[headerLeft: Logo + AccountMenu]
    Header --> HeaderCenter[headerCenter: SessionMenu + NewSessionButton]
    Header --> HeaderRight[headerRight: RightPanelLauncher / TabsSubtle]

    Layout --> ContentRow[Content Row: Grid 1fr auto]
    ContentRow --> ChatColumn[Chat Column: FleetPiAgentChat]
    ChatColumn --> AgentChat[AgentChat Container]
    AgentChat --> MessageList[MessageList]
    AgentChat --> InputBar[FleetPiInputBar]

    ContentRow --> PanelShell[RightPanelShell]
    PanelShell -->|Viewport >= 960px| DesktopCanvas[ResizableCanvas: Desktop Inline]
    PanelShell -->|Viewport < 960px| MobileSheet[MobilePanel: Mobile Fixed Overlay]

    DesktopCanvas --> PanelContent{Active Panel}
    MobileSheet --> PanelContent

    PanelContent -->|resources| Resources[ResourcesPanelContent]
    PanelContent -->|workspace| Workspace[WorkspacePanelContent]
    PanelContent -->|artifacts| Artifacts[ArtifactsPanelContent]

    AccountMenu -.->|Open Settings| Settings[SettingsDialog: Sidebar-13 Layout]
```

## Key abstractions

| Abstraction | File | Role |
| --- | --- | --- |
| `ChatWorkspaceLayout` | `layout/chat-workspace-layout.tsx` | Root shell grid setting `--chat-chrome-top` and `--chat-header-height` |
| `ChatHeader` / `ChromePillButton` | `layout/chat-header.tsx` | Floating pill header row containing account and session controls |
| `RightPanelProvider` | `layout/right-panel-context.tsx` | Composite Context for panel selection, tree navigation, and settings |
| `RIGHT_PANEL_REGISTRY` | `layout/right-panel-registry.tsx` | Map of active panel configurations (`resources`, `workspace`, `artifacts`) |
| `RightPanelShell` | `layout/right-panel-shell.tsx` | Orchestrates switching between `ResizableCanvas` and `MobilePanel` |
| `ResizableCanvas` | `pi/resizable-canvas.tsx` | Desktop panel handling horizontal resize drag and width clamping |
| `MobilePanel` | `pi/right-panel-launcher.tsx` | Mobile overlay sheet with backdrop click-to-close |
| `RightPanelLauncher` | `pi/right-panel-launcher.tsx` | Header launcher rendering `TabsSubtle` with notification badges |
| `WorkspacePanelContent` | `pi/workspace-panel.tsx` | Tree and file preview with 640px split layout |
| `ArtifactsPanelContent` | `pi/artifacts-panel.tsx` | Reuses workspace viewer scoped to `agent-workspace/artifacts/` |
| `SettingsDialog` | `pi/settings-dialog.tsx` | Modal dialog hosting settings sidebar and pane views |
| `ItemRow` | `primitives/item-row.tsx` | Uniform row primitive for toggles, selects, and status displays |
| `DiscreteTabs` | `primitives/discrete-tab.tsx` | Inline tab row with smooth CSS grid label expand transitions |
| `SettingsPane` | `primitives/settings-pane.tsx` | Standard settings header layout with title, description, and commit button |

## How it works

### 1. Layout system and responsive breakpoints

Layout behavior is driven by constants in `packages/hax-design/src/lib/layout-constants.ts`:

| Constant | Value | Purpose |
| --- | --- | --- |
| `CHAT_PANEL_BREAKPOINT_PX` | `960` | Switches right panel between desktop inline and mobile overlay |
| `WORKSPACE_SPLIT_MIN_WIDTH_PX` | `640` | Minimum width required to split workspace tree and file preview |
| `CHAT_HEADER_HEIGHT_PX` | `36` | Height of the floating header pill controls |
| `CHAT_HEADER_OFFSET_PX` | `12` | Top margin placing the floating header over the transcript |
| `CHAT_MOBILE_PANEL_GAP_PX` | `8` | Spacing below header before mobile overlay begins |
| `CHAT_CHROME_TOP_PX` | `56` | Calculated top anchor (`12 + 36 + 8`) for mobile overlays |
| `RESOURCE_CANVAS_VIEWPORT_RATIO` | `0.5` | Default width ratio (50% viewport width) when opening desktop panel |

#### Desktop viewports (≥960px)
The right panel renders inside `ResizableCanvas` directly adjacent to the chat column. It defaults to 50% of viewport width and is resizable via a drag handle on its left border. Resizing logic in `src/lib/canvas-utils.ts` and `src/lib/horizontal-resize.ts` clamps panel width between a minimum of 320px and a maximum of 70% of viewport width (`Math.floor(window.innerWidth * 0.7)`). Width preferences persist in localStorage under the key `fleet-pi-resource-canvas-width`.

#### Mobile viewports (<960px)
`ResizableCanvas` is hidden using Tailwind utility `hidden min-[960px]:flex`. Instead, `RightPanelShell` mounts `MobilePanel`, rendering an overlay dialog sheet anchored at `top-[var(--chat-chrome-top)]` with a width of `min(360px, calc(100vw - 1.5rem))`, elevation `shadow-lg`, and a dimmed backdrop.

### 2. Quiet Chrome rules

The shell avoids marketing gradients, heavy IDE toolbars, and visual noise:
- **Idle vs. active states:** Floating header pills (`ChromePillButton`) and right-panel launchers use `bg-sidebar` and `text-foreground/55` at rest. When active or hovered, they lift to `bg-background` and `text-foreground/75` with `shadow-sm`.
- **Chroma-zero neutral base:** All surfaces adhere to neutral OKLCH values with zero chroma. Warm or cream washes are strictly forbidden.
- **Scoped action blue:** The blue accent (`#3b82f6` light, `#60a5fa` dark) is confined entirely to chat input actions (send button and input focus outline). It never appears in header pills, panel tabs, or settings dialog navigation.
- **Layer stacking:** The header uses `CHAT_HEADER_LAYER_CLASS` (`relative z-10 overflow-visible`), floating above the message transcript so tooltips and dropdown menus extend downward naturally.

### 3. Right panel architecture and context splitting

State is managed by `RightPanelProvider` (`layout/right-panel-context.tsx`), which separates concerns across three sub-contexts:
1. `ChatPanelDataContext`: Active panel selection (`resources`, `workspace`, `artifacts`, or `null`), chat mode, active models, queue state, and resource fetch triggers.
2. `WorkspaceTreeContext`: File tree data, active file preview loading, and path navigation.
3. `SettingsActionsContext`: Provider list, credentials status, settings persistence (`PATCH /api/chat/settings`), and theme preference.

#### Panel registry
`RIGHT_PANEL_REGISTRY` (`layout/right-panel-registry.tsx`) defines the three panels:
- **Pi Resources (`resources`):** Lists installed and active Pi resources grouped into Skills, Prompts, Extensions, Themes, Packages, and committed Agent configurations.
- **Workspace (`workspace`):** Full project file explorer and read-only viewer. On widths ≥640px, it splits into a collapsible file tree and a code viewer.
- **Artifacts (`artifacts`):** Reuses the workspace viewer components but scopes the root node to `agent-workspace/artifacts/` using utilities in `pi/artifacts-utils.ts`, filtering specifically for agent outputs (`reports/`, `datasets/`, `traces/`, `diagrams/`).

#### Cross-surface navigation from chat
When an agent edits or reads a file, `FleetPiToolRenderer` extracts the file path. Clicking the path invokes `openWorkspacePath(rawPath)`. The path normalizer in `src/lib/workspace-path-nav.ts` inspects the destination:
- Paths under `agent-workspace/artifacts/` switch the active panel to `artifacts` and select the target file.
- All other project files switch the active panel to `workspace` and select the target file.

### 4. Settings dialog and configuration sections

`SettingsDialog` (`pi/settings-dialog.tsx`) implements the shadcn sidebar-13 pattern:
- **Sidebar navigation:** Left-hand icon list defined in `SETTINGS_SECTIONS`:
  - `appearance`: Light, dark, or system theme switcher.
  - `sandbox`: Daytona BYOK sandbox key configuration and volume status.
  - `providers`: Configured LLM providers with inline credentials drill-down (`use-provider-credentials-controller.ts`).
  - `llm-models`: Curated model selection, default model assignment, and enabled-model pattern matching.
  - `skills`: View installed and committed skills.
  - `agent-loop`: Execution parameters, turn timeouts, max iterations, and context budgets.
  - `pi-harness`: Evaluation and test harness settings.
- **Auto-save and dirty checking:** Changes are tracked by `useSettingsForm()`. Switching tabs or attempting to close with uncommitted edits triggers an `AlertDialog` confirmation prompt.

### 5. Fleet Pi primitives

- `ItemRow` (`primitives/item-row.tsx`): Consistent 3-slot container (`icon`, `title` + `subtitle`, `trailing` control) used across all settings panes and resource lists.
- `DiscreteTabs` (`primitives/discrete-tab.tsx`): Floating inline tab strip. An active tab smoothly expands its text label via CSS grid interpolation (`0fr -> 1fr` over 220ms) while inactive tabs show icons only with hover tooltips.
- `RowSurface` (`primitives/surface.tsx`): Structural surface component applying `fleetPiRowSurface` CVA tokens with 4px border radius, subtle hairlines, and hover lift.
- `SettingsPane` (`primitives/settings-pane.tsx`): Section layout enforcing standard header typography, descriptive subtext, and aligned commit/revert action buttons (`SettingsCommitActions`).

## Key source files

| File | Responsibility |
| --- | --- |
| `packages/hax-design/src/components/fleet-pi/layout/chat-workspace-layout.tsx` | Outer shell grid and CSS variables |
| `packages/hax-design/src/components/fleet-pi/layout/chat-header.tsx` | Floating pill header chrome and menus |
| `packages/hax-design/src/components/fleet-pi/layout/right-panel-context.tsx` | Split Context architecture for shell data |
| `packages/hax-design/src/components/fleet-pi/layout/right-panel-registry.tsx` | Registry definitions for Resources, Workspace, and Artifacts |
| `packages/hax-design/src/components/fleet-pi/pi/resizable-canvas.tsx` | Drag-to-resize desktop panel |
| `packages/hax-design/src/components/fleet-pi/pi/right-panel-launcher.tsx` | TabsSubtle launcher and mobile overlay sheet |
| `packages/hax-design/src/components/fleet-pi/pi/settings-dialog.tsx` | Multi-section Settings modal dialog |
| `packages/hax-design/src/components/fleet-pi/primitives/item-row.tsx` | Standardized row component |
| `packages/hax-design/src/components/fleet-pi/styles/tokens.ts` | Design token classes and CVA surfaces |

## Entry points for modification

- **Adding a right panel:** Register a new panel key in `RIGHT_PANEL_REGISTRY` (`layout/right-panel-registry.tsx`), add its launcher tab in `right-panel-launcher.tsx`, and export its content component from `src/components/fleet-pi/pi/`.
- **Adding a settings section:** Add an entry to `SETTINGS_SECTIONS` in `pi/settings-sections.ts`, create the pane view in `pi/config-panel/sections/`, and map it in `pi/settings/settings-dialog-panes.tsx`.
- **Modifying layout dimensions:** Update breakpoints or header dimensions in `packages/hax-design/src/lib/layout-constants.ts`.
- **Styling primitives:** Adjust CVA definitions or class tokens in `src/components/fleet-pi/styles/tokens.ts`.

## Related links

- [hax-design](packages--hax-design)
- [Agent elements](packages--hax-design--agent-elements)
- [OpenUI renderer](packages--hax-design--openui)
- [pi-protocol](packages--pi-protocol)
- [Web frontend](apps--web--frontend)
- [Architecture](overview--architecture)
