# hax-design

Active contributors: Zachary Bensalem

`@workspace/hax-design` is Fleet Pi's dedicated UI package. It contains all user interface code for the application: base primitives built on Base UI and shadcn, a reusable agent chat layer (`agent-elements`), the Fleet Pi product shell and configuration panes (`fleet-pi`), and the generative UI engine (`openui`).

## Purpose

The package isolates visual presentation from server-side execution and wire protocols:

- **Single UI authority.** All React components live here. Web routes under `apps/web/src/routes/` only compose exports from this package; no React components are allowed in `apps/web/src/components/`.
- **Wire contract isolation.** Wire schemas and types live in `packages/pi-protocol`. Server code in `apps/web/src/lib/pi/` imports from `packages/pi-protocol` and never imports `agent-elements` or `openui` components.
- **Visual consistency.** A unified design token architecture based on OKLCH and Tailwind CSS v4 enforces consistent spacing, typography (Inter Variable), surface lift, and theme transitions across light and dark modes.

## Directory layout

```text
packages/hax-design/
├── package.json
├── ARCHITECTURE.md
├── scripts/
│   └── generate-openui-signatures.ts      # OpenUI prompt contract generator
└── src/
    ├── styles/
    │   └── globals.css                    # Core OKLCH semantic tokens & Tailwind v4
    ├── lib/
    │   ├── canvas-utils.ts                # Canvas width clamping and theme preferences
    │   ├── font-weight.ts                 # Optical size and weight utilities
    │   ├── horizontal-resize.ts           # Pointer-drag horizontal resizing logic
    │   ├── layout-constants.ts            # Breakpoints (960px, 640px) and heights
    │   ├── springs.ts                     # Motion spring curves and durations
    │   ├── stored-width.ts                # LocalStorage width persistence
    │   ├── utils.ts                       # clsx and tailwind-merge helper
    │   ├── workspace-path-nav.ts          # Path resolution between workspace/artifacts
    │   ├── workspace-tree-width.ts        # Split view width boundaries
    │   └── pi/
    │       └── chat-helpers.ts            # Client model and session helper types
    ├── hooks/
    │   ├── use-mobile.ts                  # Media query hook for mobile viewports
    │   └── use-proximity-hover.ts         # Hover boundary detection
    └── components/
        ├── [primitives]                   # Base UI / shadcn primitives (button, dialog, tabs-subtle, …)
        ├── agent-elements/                # Reusable agent chat UI (messages, tools, input)
        ├── fleet-pi/                      # Fleet Pi product shell, panels, and settings
        └── openui/                        # Generative UI renderer and component library
```

Model pattern helpers now live only in `packages/pi-protocol/src/model-patterns.ts`; the former `packages/hax-design/src/lib/pi/model-patterns.ts` re-export was deleted. Panel tabs use `tabs-subtle.tsx` (`TabsSubtle`); the earlier `packages/hax-design/src/components/tabs.tsx` was deleted and is not exported.

## Export map

`packages/hax-design/package.json` declares a small, curated set of explicit subpaths. There are no `./components/*`, `./lib/*`, or `./hooks/*` wildcards, so only the entries below are reachable from outside the package:

| Export path | Internal file |
| --- | --- |
| `./globals.css` | `./src/styles/globals.css` |
| `./components/button` | `./src/components/button.tsx` |
| `./components/sonner` | `./src/components/sonner.tsx` |
| `./components/agent-elements/input/suggestions` | `./src/components/agent-elements/input/suggestions.tsx` |
| `./components/agent-elements/question/question-prompt` | `./src/components/agent-elements/question/question-prompt.tsx` |
| `./components/fleet-pi/auth/login-page` | `./src/components/fleet-pi/auth/login-page.tsx` |
| `./components/fleet-pi/chat-command-palette` | `./src/components/fleet-pi/chat-command-palette.tsx` |
| `./components/fleet-pi/chat/fleet-pi-agent-chat` | `./src/components/fleet-pi/chat/fleet-pi-agent-chat.tsx` |
| `./components/fleet-pi/layout/chat-header` | `./src/components/fleet-pi/layout/chat-header.tsx` |
| `./components/fleet-pi/layout/chat-workspace-layout` | `./src/components/fleet-pi/layout/chat-workspace-layout.tsx` |
| `./components/fleet-pi/layout/right-panel-context` | `./src/components/fleet-pi/layout/right-panel-context.tsx` |
| `./components/fleet-pi/layout/right-panel-shell` | `./src/components/fleet-pi/layout/right-panel-shell.tsx` |
| `./components/fleet-pi/not-found-page` | `./src/components/fleet-pi/not-found-page.tsx` |
| `./components/fleet-pi/pi/config-panel/shared/provider-metadata` | `./src/components/fleet-pi/pi/config-panel/shared/provider-metadata.ts` |
| `./components/fleet-pi/pi/right-panel-launcher` | `./src/components/fleet-pi/pi/right-panel-launcher.tsx` |
| `./components/fleet-pi/pi/settings-dialog` | `./src/components/fleet-pi/pi/settings-dialog.tsx` |
| `./components/fleet-pi/ui-error-boundary` | `./src/components/fleet-pi/ui-error-boundary.tsx` |
| `./lib/canvas-utils` | `./src/lib/canvas-utils.ts` |
| `./lib/horizontal-resize` | `./src/lib/horizontal-resize.ts` |
| `./lib/pi/chat-helpers` | `./src/lib/pi/chat-helpers.ts` |
| `./lib/utils` | `./src/lib/utils.ts` |
| `./lib/workspace-path-nav` | `./src/lib/workspace-path-nav.ts` |

The OpenUI component library has no public subpath. It is reachable only through `FleetPiAgentChat` and through `openUILibrary.toSpec()`, which the signature generator writes into `packages/pi-protocol/src/openui-signatures.ts`.

`packages/hax-design/components.json` still names `@workspace/hax-design/components`, `hooks`, and `lib` as aliases. That file only drives the shadcn CLI write target; those bare paths are not resolvable at runtime and are not in the export map.

### Import rules

- **Apps import subpaths only.** External consumers use `@workspace/hax-design/*`, for example `@workspace/hax-design/components/fleet-pi/layout/chat-workspace-layout` or `@workspace/hax-design/lib/utils`. A module that is not in the export map is private.
- **Relative imports inside the package.** Files under `packages/hax-design` import each other relatively (`import { Button } from "../../button"`). Never import `@workspace/hax-design` from inside itself.
- **Adding a public entry is an export-map change.** Create the module, then add the subpath to `packages/hax-design/package.json` in the same change.

## Key abstractions

| Abstraction | Layer | Description |
| --- | --- | --- |
| `ChatWorkspaceLayout` | `fleet-pi/layout` | Root application grid managing floating header, chat column, and right panel |
| `AgentChat` | `agent-elements` | Domain-agnostic chat conversation container and message stream manager |
| `FleetPiAgentChat` | `fleet-pi/chat` | Fleet Pi chat wrapper configuring tool renderers and input slots |
| `GenerativeTextRenderer` | `openui` | Text renderer detecting and rendering inline OpenUI generative blocks |
| `SettingsDialog` | `fleet-pi/pi` | Sidebar-13 styled settings dialog with tabbed configuration panes |
| `ResizableCanvas` | `fleet-pi/pi` | Desktop panel supporting horizontal drag-resizing with width clamping |
| `RightPanelProvider` | `fleet-pi/layout` | Composite React Context managing panel tabs, workspace tree, and settings |
| `ItemRow` | `fleet-pi/primitives` | Standardized row component for list items, settings rows, and controls |

## Layer model

`hax-design` follows a four-tier visual and functional layering architecture:

```mermaid
graph TD
    AppsWeb[apps/web routes] --> FleetPi[Layer 3: fleet-pi Product Shell]
    FleetPi --> AgentElements[Layer 2: agent-elements Chat UI]
    FleetPi --> OpenUI[Layer 4: openui Generative UI]
    AgentElements --> OpenUI
    FleetPi --> Primitives[Layer 1: Base Primitives]
    AgentElements --> Primitives
    OpenUI --> Primitives
    Primitives --> DesignTokens[globals.css / tokens.ts]
    FleetPi --> Protocol[packages/pi-protocol Wire Types]
```

1. **Layer 1: Base Primitives (`src/components/`).** Accessible headless UI primitives built with `@base-ui/react` and styled via shadcn conventions. Components include `Button`, `Dialog`, `Sidebar`, `TabsSubtle`, `Input`, `Select`, `Table`, and `Card`. They have no dependency on chat or agent concepts.
2. **Layer 2: Reusable Agent Chat (`src/components/agent-elements/`).** A domain-agnostic agent chat interface. It implements transcript virtualization, auto-scrolling, tool call rendering, status indicators, markdown streaming, and composer mechanics.
3. **Layer 3: Product Shell (`src/components/fleet-pi/`).** The Fleet Pi environment wrapper. It adds the floating pill header, the responsive 960px layout grid, right-panel tab registries (Resources, Workspace, Artifacts), the multi-section Settings dialog, and file navigation adapters.
4. **Layer 4: Generative UI (`src/components/openui/`).** An embedded runtime UI engine powered by `@openuidev/react-lang` 1.1 (with `@openuidev/lang-core` 1.1 as a dev dependency for prompt spec types). It allows the agent to stream interactive React components inline within the chat stream.

### Notable dependencies

| Dependency | Version | Role |
| --- | --- | --- |
| `@base-ui/react` | `^1.9.0` | Headless primitives behind the shadcn/base-nova layer |
| `@openuidev/react-lang` | `^1.1.0` | OpenUI renderer, `createLibrary`, `defineComponent`, action helpers |
| `@openuidev/lang-core` | `^1.1.0` (dev) | `PromptSpec` type in the signature generator and `isReactiveSchema` in library tests |
| `react` | `^19.3.1` | UI runtime |
| `motion` | `^12.42.0` | Spring tiers in `src/lib/springs.ts` |
| `recharts` | `3.10.1` | `BarChart` inside the OpenUI library |
| `zod` | `^4.6.7` | Prop schemas for every OpenUI component |
| `typescript` | `^7.0.2` (dev) | `tsc --noEmit` typecheck |
| `tailwindcss` | `^4.3.3` (dev) | Tailwind v4 theme in `globals.css` |
| `vitest` | `^4.1.11` (dev) | Test runner |

ESLint and Prettier are not dependencies. Lint and format come from `vp` via the root `vite.config.ts`.

## Token and CSS architecture

The design system uses a strict hierarchical token model:

### 1. Core semantic tokens (`src/styles/globals.css`)
Defined in OKLCH using a chroma-zero neutral palette (true off-white in light mode, near-black in dark mode):
- Surfaces: `--background`, `--foreground`, `--card`, `--popover`, `--sidebar`.
- Status: `--success`, `--warning`, `--info`, `--destructive` (and matching `*-foreground` tokens).
- Radii: Base `--radius: 0.625rem` (10px), generating `--radius-sm` through `--radius-4xl` and `--radius-pill` (9999px).

### 2. Agent elements bridge (`src/components/agent-elements/agent-ui.css`)
Defines the `--an-*` CSS variable namespace using hex codes for tool card backgrounds, borders, and user message bubbles. Scoped action blue (`#3b82f6` light, `#60a5fa` dark) is restricted strictly to chat actions (send button and input focus outlines).

### 3. Semantic class tokens (`src/components/fleet-pi/styles/tokens.ts`)
Composed Tailwind utility strings and Class Variance Authority (CVA) instances:
- `CHROME_PILL_CLASS`: Shared base styling for header pills and panel launchers.
- `CHROME_PILL_INACTIVE_CLASS` / `CHROME_PILL_ACTIVE_CLASS`: Implements Quiet Chrome rules.
- `fleetPiRowSurface`: CVA defining concentric row borders, backgrounds, and hover lift.
- `HIT_AREA_EXPAND_CLASS` / `HIT_AREA_EXPAND_DENSE_CLASS`: Expands small icon hitboxes to 40×40px.

### 4. Motion tokens (`src/lib/springs.ts`)
Three standardized animation tiers pairing critically damped enter springs with fast exit tweens:
- `fast`: enter 80ms (bounce 0), exit 60ms (micro-feedback, button toggles).
- `moderate`: enter 160ms (bounce 0), exit 120ms (panel expansion, tab swaps).
- `slow`: enter 240ms (bounce 0.12), exit 160ms (modal overlays, canvas docking).

All animations honor `prefers-reduced-motion: reduce`.

## Import and development rules

- **Relative imports internally.** Inside `packages/hax-design`, all imports between modules must be relative (e.g. `import { Button } from "../../button"`). Never import from `@workspace/hax-design` inside itself.
- **External package imports.** External consumers import through package exports, e.g. `import { ChatWorkspaceLayout } from "@workspace/hax-design/components/fleet-pi/layout/chat-workspace-layout"`.
- **No app-local components.** `apps/web/src/components/` is prohibited. Any component needed by routes must be declared in `hax-design`.
- **Wire types come from pi-protocol.** Chat wire types and Zod validation schemas belong in `packages/pi-protocol`. The old `packages/hax-design/src/components/agent-elements/chat-types.ts` re-export was deleted; import `@workspace/pi-protocol/chat-types` instead.
- **No inline styles for static properties.** Inline `style` props are permitted only for dynamic CSS variables (such as `--chat-chrome-top`) or real-time measured dimensions (such as resize widths).

## Build and test scripts

The package provides standard monorepo scripts invoked via `pnpm`:

```bash
# Typecheck TypeScript declarations with tsc --noEmit (TypeScript 7)
pnpm --filter @workspace/hax-design typecheck

# Lint source code with vp lint (Oxlint via the root vite.config.ts)
pnpm --filter @workspace/hax-design lint

# Format code with vp fmt (Oxfmt via the root vite.config.ts)
pnpm --filter @workspace/hax-design format

# Run Vitest 4 test suite
pnpm --filter @workspace/hax-design test

# Run Vitest with coverage report
pnpm --filter @workspace/hax-design test:coverage

# Regenerate OpenUI prompt signatures for pi-protocol
pnpm --filter @workspace/hax-design generate:openui-signatures
```

There is no `packages/hax-design/eslint.config.ts` and no Prettier config. Lint and format rules live only in the `fmt` and `lint` blocks of the root `vite.config.ts`; `pnpm guard:no-eslint-prettier` fails CI if a local config reappears.

In continuous integration, `pnpm generate:openui-signatures -- --check` verifies that `packages/pi-protocol/src/openui-signatures.ts` matches the component definitions in `openui-library.tsx`. The generated file is listed in `sonar.cpd.exclusions` (`sonar-project.properties`) so repeated component entries do not trip the duplication gate.

## Key source files

| File | Role |
| --- | --- |
| `packages/hax-design/package.json` | Package dependencies, metadata, and export definitions |
| `packages/hax-design/src/styles/globals.css` | OKLCH root tokens, Tailwind layers, and typography utilities |
| `packages/hax-design/src/lib/layout-constants.ts` | Layout dimensions, breakpoints, and header height constants |
| `packages/hax-design/src/components/fleet-pi/styles/tokens.ts` | CVA surfaces and design tokens for the Fleet Pi shell |
| `packages/hax-design/src/components/agent-elements/agent-chat.tsx` | Main conversation stream renderer and controller |
| `packages/hax-design/src/components/fleet-pi/layout/chat-workspace-layout.tsx` | Top-level grid container for the web workspace |
| `packages/hax-design/src/components/openui/openui-renderer.tsx` | Inline generative UI parser and component dispatcher |

## Entry points for modification

- **Adding shadcn primitives:** Run `pnpm dlx shadcn@latest add <name> -c packages/hax-design`. The primitive is installed in `packages/hax-design/src/components/`. Use relative imports inside the package. A primitive is private until an `apps/web` consumer needs it, at which point add a subpath such as `./components/<name>` to `packages/hax-design/package.json`.
- **Adding new tool cards:** Add the tool view in `src/components/agent-elements/tools/`, register its metadata in `tool-registry.ts`, and update dispatch in `tool-renderer.tsx`. If it links to workspace files, wrap it in `fleet-pi-tool-renderer.tsx`.
- **Adding Settings sections:** Add the section definition to `src/components/fleet-pi/pi/settings-sections.ts`, create the pane component under `src/components/fleet-pi/pi/config-panel/sections/`, and bind it in `settings-dialog-panes.tsx`.
- **Extending OpenUI components:** Define new component schemas in `src/components/openui/openui-library.tsx` using `defineComponent()`, add them to `openUILibrary`, and run `pnpm generate:openui-signatures` to update the protocol package.

## Related links

- [Agent elements](packages--hax-design--agent-elements)
- [Product shell](packages--hax-design--fleet-pi-shell)
- [OpenUI renderer](packages--hax-design--openui)
- [pi-protocol](packages--pi-protocol)
- [Web frontend](apps--web--frontend)
- [Architecture](overview--architecture)
- [OpenUI feature](features--openui)
