# Fleet Pi shell

Active contributors: Zachary Bensalem

`packages/hax-design/src/components/fleet-pi/` is the product shell. It composes `agent-elements` chat surfaces into a two-column workspace, owns the floating header, the resizable right panel with its three tabs, and the settings dialog. `apps/web` routes supply data and callbacks; layout, chrome, and panel wiring live here.

## Purpose

The shell exists so the app can stay a data layer. `apps/web/src/routes/index.tsx` builds one context value and renders `RightPanelProvider` around `ChatWorkspaceLayout` (header slots plus the chat column and `RightPanelShell`), then `SettingsDialog` beside it. Everything below that seam is the package's responsibility: per `packages/hax-design/ARCHITECTURE.md`, `apps/web` owns data fetch, `rightPanel`, canvas width, and theme, while `hax-design` owns `ChatWorkspaceLayout`, the header, `RightPanelProvider`, `RIGHT_PANEL_REGISTRY`, `ResizableCanvas`, and `MobilePanel`.

## Directory layout

```
packages/hax-design/src/components/fleet-pi/
├── layout/                  # chat-workspace-layout, chat-header,
│                            # right-panel-shell, -context, -registry
├── chat/                    # fleet-pi-agent-chat, -input-bar,
│                            # fleet-pi-tool-renderer, chat-stop-control, .css
├── pi/
│   ├── resources-panel.tsx / workspace-panel.tsx / artifacts-panel.tsx
│   ├── resizable-canvas.tsx        # desktop panel + resize handle
│   ├── right-panel-launcher.tsx    # TabsSubtle launcher + MobilePanel
│   ├── settings-dialog.tsx         # sidebar-13 settings dialog
│   ├── settings-sections.ts        # SETTINGS_SECTIONS
│   ├── settings/                   # form hooks, settings-dialog-panes
│   ├── config-panel/sections/      # one file per settings pane
│   ├── config-panel/shared/        # settings-mappers, provider-metadata
│   ├── tool-renderers.tsx          # PI_TOOL_RENDERERS
│   ├── shared.tsx                  # getResourceGroups, ResourceChipSection
│   ├── skeleton-loaders.tsx
│   └── hooks/use-workspace-split-layout.ts
├── primitives/              # chrome-pill, discrete-tab, item-row,
│                            # settings-pane, surface, centered-loader
├── styles/tokens.ts         # chrome, panel, hit-area, suggestion classes
├── auth/login-page.tsx, icons/, chat-command-palette.tsx,
├── not-found-page.tsx, ui-error-boundary.tsx
```

## How it works

### Shell layout

The rendered shell: floating header pills, the transcript column, and the right panel with its three discrete tabs.

![Fleet Pi shell with Pi Resources panel open](../../images/web-resources-panel.png)

`ChatWorkspaceLayout` is a two-row CSS grid (`grid-rows-[auto_1fr]`, `h-svh`, `overflow-hidden`). The header is its own row with three columns (`grid-cols-[auto_1fr_auto]`), which lets tab tooltips extend downward over the content row without clipping: the header carries `CHAT_HEADER_LAYER_CLASS` (`relative z-10 overflow-visible`).

```
┌──────────────────────────────────────────────────────────────────┐
│ AccountMenu        SessionControls          RightPanelLauncher   │  header row
├───────────────────────────────────┬──────────────────────────────┤
│ Chat column                       │ Right panel (resizable)      │
│  MessageList (transcript)         │  header: icon + title + ⟳ ×  │
│  InputBar (mode, model, send)     │  Pi Resources / Workspace /  │
│                                   │  Artifacts                   │
└───────────────────────────────────┴──────────────────────────────┘
```

The root sets three CSS variables so fixed-position mobile surfaces align to the header: `--chat-chrome-top` (`CHAT_CHROME_TOP_PX` = 12 + 36 + 8 = 56), `--chat-header-height` (36), `--chat-header-top` (12). Test hooks: `data-testid="chat-shell"`, `"chat-header"`, `"chat-column"`.

```mermaid
graph TD
    Route["apps/web routes/index.tsx"]
    Route --> Provider["RightPanelProvider"]
    Provider --> Layout["ChatWorkspaceLayout"]
    Layout --> Header["header: AccountMenu / SessionControls / RightPanelLauncherFromContext"]
    Layout --> Column["chat column: FleetPiAgentChat"]
    Layout --> Shell["RightPanelShell"]
    Shell --> Mobile["MobilePanel (below 960px)"]
    Shell --> Canvas["ResizableCanvas (960px and up)"]
    Mobile --> Registry["getRightPanelDefinition"]
    Canvas --> Registry
    Registry --> Panels["Resources / Workspace / Artifacts content"]
```

### Breakpoint and panel width

Two media-query constants in `packages/hax-design/src/lib/layout-constants.ts` split desktop from mobile at 960px: `DESKTOP_PANEL_HIDDEN_FLEX` (`hidden min-[960px]:flex`) on `ResizableCanvas`, and `DESKTOP_PANEL_ONLY` (`min-[960px]:hidden`) on `MobilePanel` and its backdrop. Below 960px the panel becomes a fixed overlay anchored at `top-[var(--chat-chrome-top)] right-3 bottom-3` with `PANEL_OVERLAY_CLASS`.

Width comes from `apps/web/src/lib/pi/use-chat-shell-state.ts`, seeded by `readStoredResourceCanvasWidth()` and clamped through `packages/hax-design/src/lib/canvas-utils.ts`. `getResourceCanvasMaxWidth()` is `max(320, floor(innerWidth × RESOURCE_CANVAS_VIEWPORT_RATIO))`, `clampResourceCanvasWidth()` bounds 320 to that maximum, and the value persists in `localStorage` under `fleet-pi-resource-canvas-width`. Dragging uses `startHorizontalResize` from `packages/hax-design/src/lib/horizontal-resize.ts`; a viewport resize re-clamps the stored width.

`RESOURCE_CANVAS_VIEWPORT_RATIO` is `0.5`, so the panel opens at half the viewport and cannot be dragged wider than half. `DESIGN.md` and `packages/hax-design/ARCHITECTURE.md` describe 50% default with a 70% maximum; the code implements one 0.5 ratio for both. Treat the code as authoritative.

`ResizableCanvas` animates `x` from `width` to 0 over 0.2s ease-in-out and becomes instant under `useReducedMotion()`. Its resize handle is a 2px button (`data-testid="pi-resources-resize-handle"`); header refresh and close buttons use `PANEL_HEADER_ICON_BUTTON_CLASS` plus `HIT_AREA_EXPAND_DENSE_CLASS`.

## Right panel tabs

Tabs live in `RIGHT_PANEL_REGISTRY` (`packages/hax-design/src/components/fleet-pi/layout/right-panel-registry.tsx`). `RightPanelLauncher` renders them through `TabsSubtle` with `variant="pill"`; clicking the active tab closes the panel.

| Panel id | Title | Icon | `data-testid` (canvas / mobile) | Loading flag | Refresh |
| --- | --- | --- | --- | --- | --- |
| `resources` | Pi Resources | `Library` | `pi-resources-canvas` / `pi-resources-mobile-panel` | `resourcesLoading` | `refreshResources` |
| `workspace` | Workspace | `Folder` | `pi-workspace-canvas` / `pi-workspace-mobile-panel` | `workspaceLoading` | `refreshWorkspace` |
| `artifacts` | Artifacts | `Package` | `pi-artifacts-canvas` / `pi-artifacts-mobile-panel` | `workspaceLoading` | `refreshWorkspace` |

The launcher badges `resources` with the total Pi resource count and `artifacts` with a recursive file count under `agent-workspace/artifacts` (`findWorkspaceNode` and `countWorkspaceFiles` in `packages/hax-design/src/components/fleet-pi/pi/shared.tsx`). `ArtifactsPanelContent` is a thin wrapper: it computes `getArtifactsScopePath(workspace.root)` and passes `scopePath`, `scopeLabel="artifacts"`, `treeTestId="artifacts-tree"`, and empty-state copy into the same `WorkspacePanelContent` the Workspace tab uses. There is no separate artifacts API.

**Pi Resources** renders `ResourceChipSection` groups from `getResourceGroups(resources, workspace)` (skills, prompts, extensions, packages, themes, agents files), each chip carrying activation state (`active`, `staged`, `reload-required`). **Workspace** renders a tree plus a Markdown preview: above 640px (`WORKSPACE_SPLIT_MIN_WIDTH_PX`) a two-column grid with a draggable split persisted under `fleet-pi-workspace-tree-width`, below that a stack; a Daytona 403 detected by `isDaytonaNotConnectedError` renders a "Daytona not connected" notice instead of the raw error.

### Right panel context

`RightPanelProvider` wraps three separate contexts so a consumer re-renders only for the slice it reads. `useChatPanelDataContext()` carries chat state (`mode`, `models`, `queue`, `resources*`, `selectedModelKey`, `status`, `activityLabel`, `planLabel`, `rightPanel`/`setRightPanel`). `useWorkspaceTreeContext()` carries the tree, loading and error state, `loadWorkspaceFile`, `selectedWorkspacePath`, `openWorkspacePath`, and `refreshWorkspace`. `useSettingsActionsContext()` carries `settings`, `saveSettings`, providers and their mutation callbacks, `modelCatalog`, `onDiscoverModels`, `themePreference`, and `loadSandboxStatus`. `useRightPanelContext()` merges all three and is documented in the file as a compatibility shim; `apps/web/src/lib/pi/use-right-panel-context-value.ts` builds the slices from route state.

## Chat wrappers

`FleetPiAgentChat` (`packages/hax-design/src/components/fleet-pi/chat/fleet-pi-agent-chat.tsx`) overrides three `AgentChat` slots: `TextRenderer` becomes `GenerativeTextRenderer` from `packages/hax-design/src/components/openui/inline-renderer.tsx`, `InputBar` becomes `StableInputBarSlot` (a context-backed adapter that keeps composer identity stable across renders), and `ToolRenderer` becomes `FleetPiToolRenderer`.

`FleetPiInputBar` adds `ModeSelector` (from `CHAT_MODES`: Agent, Plan, Harness) and `ModelPicker` as `leftActions`, and `ChatStopControl` as `rightActions`. It maps `"streaming"` to `"ready"` for the composer so the composer does not disable itself mid-stream, honors `onLocalSlashSubmit` (returning `true` skips the agent), and forwards `onSlashCommandSelect`. `withFleetPiSuggestionStyles` normalizes array or object suggestions and applies `SUGGESTION_LIST_CLASS` / `SUGGESTION_ITEM_CLASS`.

`FleetPiToolRenderer` intercepts four cases before delegating to the generic `ToolRenderer`: `tool-Edit`/`tool-Write` render `EditTool` with `onFilePathClick` wired to `openWorkspacePath`; `tool-workspace_write` renders `WorkspaceWriteToolRenderer` with `onOpenPath`; `tool-Read` with a resolvable path renders `GenericTool` with a clickable subtitle; everything else falls through. Path resolution lives in `packages/hax-design/src/lib/workspace-path-nav.ts`, which also decides whether a path belongs to the `artifacts` or `workspace` tab.

## Settings dialog model

`SettingsDialog` follows shadcn sidebar-13: a `SidebarProvider`/`Sidebar` nav with icon+label items, a breadcrumb header, a `DiscreteTabs` strip that replaces the sidebar on small screens, and a `ScrollArea` holding one pane.

| id | Title | Pane |
| --- | --- | --- |
| `appearance` | Appearance | `PersonalizationSection` (theme preference) |
| `sandbox` | Sandbox | `SandboxProviderSection` (Daytona key, runtime status) |
| `providers` | Providers | `ProviderCredentialsSection` (search, inline add-provider drill-down) |
| `llm-models` | LLM Models | `ModelDefaultsSection` (curated list, discovery) |
| `skills` | Skills | `ResourcesSection` with `scope="skills"` |
| `agent-loop` | Agent loop | `AgentLoopSection` (compaction, retry, delivery) |
| `pi-harness` | Pi Harness | `ResourcesSection` with `scope="harness"` |

`settingsSectionPanes(form)` in `packages/hax-design/src/components/fleet-pi/pi/settings/settings-dialog-panes.tsx` maps each id to its pane factory. `useSettingsForm` composes `useResourcesForm` (package source rows, parse errors, dirty detection, revert) and `useModelDefaultsForm` (filter, discovered models, `enabledModels` edits, `commitModelSettings`).

**Saving.** Saves go through `saveSettings(update)` from the settings-actions context, wired by `apps/web` to `PATCH /api/chat/settings` (`apps/web/src/routes/api/chat/settings.ts`; body validated by `ChatSettingsUpdateRequestSchema`). Resource and model panes show `SettingsCommitActions` (revert + Commit) only while dirty, and `saveSection` sends the narrowed update from `modelSettings()` or `resourceSettings()`. `AgentLoopSection` auto-saves per switch or select, and model enable/disable plus add/remove commit through `commitModelSettings` without pressing Commit. Providers and Sandbox call `onUpdateProvider` / `onRemoveProvider`, which hit the provider APIs rather than the settings PATCH.

**Closing with unsaved work.** `handleOpenChange` calls `form.requestCloseSettings()`. The result is `"wait"` while a model save is in flight, `"close"` when nothing is dirty or the silent model commit succeeded, and `"discard-prompt"` when a resource draft is dirty, opening the nested `AlertDialog`, which nests under `Dialog` so Base UI tracks the topmost dialog for Esc.

## Key abstractions

`packages/hax-design/src/components/fleet-pi/primitives/` holds `ChromePillButton` (chrome pill classes plus active/inactive variant), `DiscreteTabs`/`DiscreteTabTrigger` (controlled or uncontrolled, `size` `default`/`compact`, icon, optional badge, arrow-key nav, label expansion via `packages/hax-design/src/components/fleet-pi/primitives/discrete-tab.css` grid `0fr → 1fr`), `ItemRow` and `RowSurface` (`tone` default/muted/inset/dashed, `padding` sm/md/lg, `interactive` true/lift/false), `SettingsPane` and `SettingsCommitActions`, and `CenteredLoader`. `packages/hax-design/src/components/fleet-pi/ui-error-boundary.tsx` exports `UiErrorBoundary`; routes wrap the chat column and the right panel separately.

## Integration points

`apps/web` supplies every value the shell renders. `apps/web/src/routes/index.tsx` mounts the shell and the settings dialog; `apps/web/src/lib/pi/use-chat-shell-state.ts` owns panel width and the open tab; `apps/web/src/lib/pi/use-right-panel-context-value.ts` builds the three context slices; `apps/web/src/lib/pi/use-chat-workspace-header.tsx` composes the header controls. The shell exports no data-fetching code of its own.

## Entry points for modification

- New right-panel tab: add the id to `RightPanel` in `packages/hax-design/src/lib/canvas-utils.ts`, then to `RIGHT_PANEL_REGISTRY` in `packages/hax-design/src/components/fleet-pi/layout/right-panel-registry.tsx`, then to the `tabs` array in `packages/hax-design/src/components/fleet-pi/pi/right-panel-launcher.tsx`.
- New settings section: add an id and icon to `SETTINGS_SECTIONS` in `packages/hax-design/src/components/fleet-pi/pi/settings-sections.ts`, add a pane factory to `settingsSectionPanes`, extend `SettingsSectionId`.
- New header control: extend `packages/hax-design/src/components/fleet-pi/layout/chat-header.tsx` and compose it in `apps/web/src/lib/pi/use-chat-workspace-header.tsx`.
- Chrome change: edit the class strings in `packages/hax-design/src/components/fleet-pi/styles/tokens.ts` rather than individual components.

## Key source files

| File | Contents |
| --- | --- |
| `packages/hax-design/src/components/fleet-pi/layout/chat-workspace-layout.tsx` | Shell grid and CSS variables |
| `packages/hax-design/src/components/fleet-pi/layout/right-panel-context.tsx` | Provider and narrowed hooks |
| `packages/hax-design/src/components/fleet-pi/layout/right-panel-registry.tsx` | Tab definitions and renderers |
| `packages/hax-design/src/components/fleet-pi/pi/resizable-canvas.tsx` | Desktop panel frame, resize handle, refresh/close |
| `packages/hax-design/src/components/fleet-pi/pi/right-panel-launcher.tsx` | `TabsSubtle` launcher, badges, `MobilePanel` |
| `packages/hax-design/src/components/fleet-pi/pi/settings-dialog.tsx` | Dialog shell and discard flow |
| `packages/hax-design/src/components/fleet-pi/pi/settings/use-settings-form.ts` | Draft, tabs, save orchestration |
| `packages/hax-design/src/components/fleet-pi/chat/fleet-pi-agent-chat.tsx` | Slot overrides into `AgentChat` |
| `packages/hax-design/src/components/fleet-pi/styles/tokens.ts` | Chrome, panel, suggestion, hit-area tokens |

## Related pages

- [hax-design](packages--hax-design) · [agent-elements](packages--hax-design--agent-elements) · [OpenUI](packages--hax-design--openui)
- [Settings and providers](features--settings-and-providers) · [Resource browser](features--resource-browser) · [Workspace memory](features--workspace-memory)
