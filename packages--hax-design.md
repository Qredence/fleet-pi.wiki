# hax-design

Active contributors: Zachary Bensalem

`packages/hax-design` is the only UI source in Fleet Pi. `apps/web/src` contains no React components of its own; routes and hooks compose exports from this package. Its internal layering is documented in `packages/hax-design/ARCHITECTURE.md` and the visual spec lives in `DESIGN.md` at the repo root.

## Purpose

The package holds four things that would otherwise sprawl through the app:

- shadcn/base-nova primitives on top of `@base-ui/react`, one file each in `packages/hax-design/src/components/`.
- The Fleet Pi product shell in `packages/hax-design/src/components/fleet-pi/`: floating header, resizable right panel, resource/workspace/artifact panels, settings dialog.
- A domain-agnostic agent chat kit in `packages/hax-design/src/components/agent-elements/`.
- A generative UI renderer and component registry in `packages/hax-design/src/components/openui/`.

The package also owns the token layer: `packages/hax-design/src/styles/globals.css`, `packages/hax-design/src/components/fleet-pi/styles/tokens.ts`, `packages/hax-design/src/lib/springs.ts`, `packages/hax-design/src/lib/layout-constants.ts`, and `packages/hax-design/src/lib/font-weight.ts`.

## Directory layout

```
packages/hax-design/
├── package.json                 # curated exports map, private 0.0.0
├── components.json              # shadcn config (style base-nova, baseColor neutral)
├── ARCHITECTURE.md
├── scripts/
│   └── generate-openui-signatures.ts
└── src/
    ├── components/
    │   ├── agent-elements/      # chat kit, tools/, input/, question/, agent-ui.css
    │   ├── fleet-pi/            # layout/, chat/, pi/, primitives/, styles/, auth/, icons/
    │   ├── openui/              # renderer, library, tones, segmentation utils
    │   └── *.tsx                # shadcn primitives (button, dialog, sidebar, …)
    ├── hooks/                   # use-mobile, use-proximity-hover
    ├── lib/                     # canvas-utils, layout-constants, springs, workspace-path-nav, pi/chat-helpers
    └── styles/
        └── globals.css          # Tailwind v4 entry, OKLCH tokens, @theme inline
```

The shadcn primitives present today are `alert-dialog`, `alert`, `badge`, `breadcrumb`, `button`, `card`, `chart`, `collapsible`, `command`, `dialog`, `field`, `input-group`, `input`, `label`, `progress`, `scroll-area`, `select`, `separator`, `sheet`, `sidebar`, `skeleton`, `sonner`, `spinner`, `switch`, `table`, `tabs-subtle`, `textarea`, and `tooltip`, all under `packages/hax-design/src/components/`. `tabs-subtle` and `packages/hax-design/src/components/fleet-pi/primitives/discrete-tab.tsx` are Fluid-derived interaction upgrades rather than stock shadcn output.

## How it works

### Layer stack

```mermaid
graph TD
    Routes["apps/web routes (compose only)"]
    FleetPi["components/fleet-pi/ shell, panels, settings"]
    AgentElements["components/agent-elements/ chat surfaces"]
    OpenUI["components/openui/ renderer + registry"]
    Primitives["shadcn / base-nova primitives"]
    Tokens["components/fleet-pi/styles/tokens.ts + lib/springs + lib/layout-constants"]
    CSS["src/styles/globals.css (OKLCH + @theme inline)"]
    Protocol["@workspace/pi-protocol (no React)"]

    Routes --> FleetPi
    Routes --> Primitives
    FleetPi --> AgentElements
    FleetPi --> Primitives
    FleetPi --> Tokens
    AgentElements --> OpenUI
    FleetPi --> Protocol
    AgentElements --> Protocol
    Tokens --> CSS
    Primitives --> CSS
```

`packages/hax-design/package.json` lists `@workspace/pi-protocol` as a normal dependency, so protocol types (`ChatMessage`, `ChatStreamEvent`, `ChatPiSettings`) flow into component props without the app mediating. The reverse never happens: `pi-protocol` has no React.

## Export map philosophy

The package publishes a hand-maintained `exports` map instead of a barrel. Each entry maps a subpath to one file:

```json
"./components/fleet-pi/layout/chat-workspace-layout": "./src/components/fleet-pi/layout/chat-workspace-layout.tsx",
"./lib/pi/chat-helpers": "./src/lib/pi/chat-helpers.ts",
"./globals.css": "./src/styles/globals.css"
```

Two consequences matter:

1. **Relative imports inside, subpath imports outside.** A file in `packages/hax-design` imports its siblings as `../../button` or `../primitives/surface`. `apps/web` imports `@workspace/hax-design/components/button`. Making a component importable by the app is a deliberate edit to `package.json`, visible in review.
2. **No accidental public seam.** `packages/hax-design/ARCHITECTURE.md` states that internals under `packages/hax-design/src/components/fleet-pi/pi/config-panel/` are not a supported public seam; callers compose through `SettingsDialog` and the right-panel surfaces. Only `packages/hax-design/src/components/fleet-pi/pi/config-panel/shared/provider-metadata.ts` is exported from that subtree.

`knip.json` mirrors the arrangement: the `packages/hax-design` block sets entries to `scripts/**/*.ts` and the test globs, and carries per-file `exports` ignores for primitives that keep unused upstream subcomponents (e.g. `packages/hax-design/src/components/dialog.tsx`, `packages/hax-design/src/components/sidebar.tsx`).

The app resolves the subpaths through TypeScript `paths` in `apps/web/tsconfig.json`:

```json
"@workspace/hax-design/*": ["../../packages/hax-design/src/*"],
"@workspace/pi-protocol/*": ["../../packages/pi-protocol/src/*"]
```

## Styles and tokens

`packages/hax-design/src/styles/globals.css` is the single Tailwind v4 entry point. `apps/web/src/routes/__root.tsx` imports it as a URL (`import appCss from "@workspace/hax-design/globals.css?url"`). The file:

- Imports `tailwindcss`, `tw-animate-css`, `shadcn/tailwind.css`, `@fontsource-variable/inter`, then the package's own CSS layers: `packages/hax-design/src/components/agent-elements/agent-ui.css`, `packages/hax-design/src/components/fleet-pi/chat/fleet-pi-agent-chat.css`, and `packages/hax-design/src/components/fleet-pi/primitives/discrete-tab.css`.
- Declares `@custom-variant dark (&:is(.dark *))` and three `@source` globs so Tailwind scans `apps/**`, `components/**`, and `../**`.
- Maps CSS variables to utilities in `@theme inline`: colors (`--color-background`, `--color-success`, `--color-warning`, `--color-info`, `--color-sidebar*`), the radius scale derived from `--radius: 0.625rem` (`--radius-sm` = 0.6x, `--radius-md` = 0.8x, `--radius-lg` = 1x, plus `--radius-pill: 9999px`), typography sizes (`--text-label`, `--text-body`, `--text-title`, `--text-headline`, `--text-display`), and tracking (`--tracking-display`, `--tracking-headline`).
- Defines `:root` and `.dark` values in OKLCH at chroma 0, with `--destructive`, `--success`, `--warning`, and `--info` as the only chromatic tokens.

`packages/hax-design/src/components/fleet-pi/styles/tokens.ts` layers class-string tokens on top: `CHROME_PILL_CLASS`, `CHROME_PILL_INACTIVE_CLASS`, `CHROME_PILL_ACTIVE_CLASS`, `DISCRETE_TAB_INACTIVE_CLASS`/`DISCRETE_TAB_ACTIVE_CLASS`, `CHAT_HEADER_LAYER_CLASS`, `SUGGESTION_LIST_CLASS`, `SUGGESTION_ITEM_CLASS`, `PANEL_OVERLAY_CLASS`, `PANEL_HEADER_ICON_BUTTON_CLASS`, `COMPACT_ACTION_BUTTON_CLASS`, `HIT_AREA_EXPAND_CLASS`, `HIT_AREA_EXPAND_DENSE_CLASS`, and the `fleetPiRowSurface` CVA (`tone`: default/muted/inset/dashed, `padding`: sm/md/lg, `interactive`: true/lift/false).

`packages/hax-design/src/components/fleet-pi/__tests__/token-hygiene.test.ts` enforces the first level of that hierarchy: inside `fleet-pi/**`, `text-[12px]`, `text-[14px]`, `rounded-[6px]`, `rounded-[8px]`, and `rounded-[10px]` are banned in favor of `text-label`, `text-body`, `rounded-sm`, `rounded-md`, `rounded-lg`.

## Motion and layout constants

`packages/hax-design/src/lib/springs.ts` exports three tiers, each with an `enter` spring and a paired `exit` tween:

| Tier | Enter | Exit |
| --- | --- | --- |
| `spring.fast` | spring, 0.08s, bounce 0 | 0.06s |
| `spring.moderate` | spring, 0.16s, bounce 0 | 0.12s |
| `spring.slow` | spring, 0.24s, bounce 0.12 | 0.16s |

`packages/hax-design/src/lib/layout-constants.ts` holds the spatial numbers and the Tailwind strings that must stay in sync with them:

| Constant | Value | Use |
| --- | --- | --- |
| `CHAT_PANEL_BREAKPOINT_PX` | 960 | Desktop inline panel vs mobile overlay |
| `WORKSPACE_SPLIT_MIN_WIDTH_PX` | 640 | Workspace tree/preview split |
| `CHAT_HEADER_OFFSET_PX` | 12 | Top padding above the header pill row |
| `CHAT_HEADER_HEIGHT_PX` | 36 | Header pill height |
| `CHAT_MOBILE_PANEL_GAP_PX` | 8 | Gap under the header for mobile panels |
| `CHAT_CHROME_TOP_PX` | 12 + 36 + 8 = 56 | Offset used by `--chat-chrome-top` |
| `RESOURCE_CANVAS_VIEWPORT_RATIO` | 0.5 | Right panel max width as a viewport fraction |

The same file exports `DESKTOP_PANEL_HIDDEN_FLEX` (`hidden min-[960px]:flex`), `DESKTOP_PANEL_ONLY` (`min-[960px]:hidden`), `WORKSPACE_SPLIT_HIDDEN_BLOCK`, and `WORKSPACE_SPLIT_GAP_RESET`.

`packages/hax-design/src/lib/font-weight.ts` exports `fontWeights` with the Inter Variable `fontVariationSettings` strings (`'wght' 400, 'opsz' 14` through `'wght' 700, 'opsz' 25`).

## Key abstractions

| Abstraction | File | Role |
| --- | --- | --- |
| `ChatWorkspaceLayout` | `packages/hax-design/src/components/fleet-pi/layout/chat-workspace-layout.tsx` | Header-above-content grid; sets `--chat-chrome-top`, `--chat-header-height`, `--chat-header-top` |
| `RightPanelProvider` | `packages/hax-design/src/components/fleet-pi/layout/right-panel-context.tsx` | Three narrowed contexts (chat data, workspace tree, settings actions) plus a merged compatibility hook |
| `RIGHT_PANEL_REGISTRY` | `packages/hax-design/src/components/fleet-pi/layout/right-panel-registry.tsx` | Tab definitions for `resources`, `workspace`, `artifacts` |
| `SettingsDialog` | `packages/hax-design/src/components/fleet-pi/pi/settings-dialog.tsx` | Sidebar-13 dialog with per-section panes and a discard flow |
| `AgentChat` | `packages/hax-design/src/components/agent-elements/agent-chat.tsx` | Slot-based chat shell (see [agent-elements](packages--hax-design--agent-elements)) |
| `openUILibrary` | `packages/hax-design/src/components/openui/openui-library.tsx` | `createLibrary` registry for OpenUI Lang (see [OpenUI](packages--hax-design--openui)) |
| `fleetPiRowSurface` | `packages/hax-design/src/components/fleet-pi/styles/tokens.ts` | CVA for row surfaces used by `ItemRow` and list UIs |

## Import conventions

```tsx
// apps/web
import { ChatWorkspaceLayout } from "@workspace/hax-design/components/fleet-pi/layout/chat-workspace-layout"
import { Button } from "@workspace/hax-design/components/button"

// inside packages/hax-design
import { Button } from "../../button"
import { RowSurface } from "../primitives/surface"
import { CHROME_PILL_CLASS } from "../styles/tokens"
```

## Integration points

The package boundary is one-directional: `apps/web` imports subpaths from `@workspace/hax-design`, and `packages/hax-design` imports `@workspace/pi-protocol` for types. Nothing in the package fetches data; routes pass props and callbacks in. `packages/hax-design/src/components/fleet-pi/styles/tokens.ts` and `packages/hax-design/src/styles/globals.css` are consumed by Fleet Pi components only, never by `apps/web` directly.

## Entry points for modification

- New shadcn primitive: `pnpm dlx shadcn@latest add <name> -c packages/hax-design`; `apps/web/components.json` is kept mirrored for app-cwd tooling.
- New product surface: add under `packages/hax-design/src/components/fleet-pi/`, reusing `packages/hax-design/src/components/fleet-pi/primitives/` and `packages/hax-design/src/components/fleet-pi/styles/tokens.ts` before inventing class strings.
- New chat or tool rendering: extend `packages/hax-design/src/components/agent-elements/` and its tool registry first.
- New OpenUI component: add a `defineComponent` in `packages/hax-design/src/components/openui/openui-library.tsx`, register it in `openUILibrary`, then run `pnpm generate:openui-signatures`.
- New token: add the CSS variable to `packages/hax-design/src/styles/globals.css` (`:root` and `.dark`), map it in `@theme inline`, and only then use the utility.

## Key source files

| File | Contents |
| --- | --- |
| `packages/hax-design/package.json` | Exports map, dependencies (`@base-ui/react`, `motion`, `streamdown`, `recharts`, `zod`) |
| `packages/hax-design/ARCHITECTURE.md` | Layer stack, `fleet-pi/` path table, state boundary, registry layering |
| `packages/hax-design/src/styles/globals.css` | Tailwind entry, `@theme inline`, OKLCH `:root`/`.dark` |
| `packages/hax-design/src/components/fleet-pi/styles/tokens.ts` | Chrome pills, panel chrome, row surface CVA |
| `packages/hax-design/src/lib/springs.ts` | Motion tiers |
| `packages/hax-design/src/lib/layout-constants.ts` | Breakpoints, header geometry, canvas ratio |
| `packages/hax-design/src/lib/font-weight.ts` | Inter variable font settings |
| `packages/hax-design/src/lib/canvas-utils.ts` | `RightPanel`, `ThemePreference`, canvas width clamp/persist, theme application |
| `packages/hax-design/src/lib/workspace-path-nav.ts` | Tool-path to panel routing (`artifacts` vs `workspace`) |
| `packages/hax-design/scripts/generate-openui-signatures.ts` | Emits `packages/pi-protocol/src/openui-signatures.ts` |

## Related pages

- [agent-elements](packages--hax-design--agent-elements) · [Fleet Pi shell](packages--hax-design--fleet-pi-shell) · [OpenUI](packages--hax-design--openui) · [pi-protocol](packages--pi-protocol)
- [Packages index](packages) · [Architecture](overview--architecture) · [OpenUI feature](features--openui)
