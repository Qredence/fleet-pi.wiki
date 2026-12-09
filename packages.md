# Packages

Fleet Pi is a pnpm workspace with three members declared in `pnpm-workspace.yaml`: the app `apps/web` and two shared packages, `packages/hax-design` and `packages/pi-protocol`. Both packages are private (`"private": true`), versioned `0.0.0`, and consumed through workspace links (`workspace:*`). Neither is published; they exist to keep the browser UI and the wire contract out of the app source tree.

## Purpose

The split is a dependency-direction rule, not a packaging convenience. Routes in `apps/web` compose UI from `@workspace/hax-design` and never define React components themselves. Server modules import `@workspace/pi-protocol` for types, Zod schemas, and prompts, and never import `agent-elements` or `openui` components. `packages/pi-protocol` has no React dependency at all; its only runtime dependency is `@openuidev/lang-core` (for `generatePrompt`) plus `zod`.

```mermaid
graph TD
    Web["apps/web (TanStack Start)"]
    Web --> Hax["@workspace/hax-design"]
    Web --> Proto["@workspace/pi-protocol"]
    Hax --> Proto
    Proto -.->|no React| LangCore["@openuidev/lang-core"]
    Hax --> BaseUI["@base-ui/react + shadcn primitives"]
    Web --> Routes["routes/ + lib/pi (server runtime)"]
```

## Directory layout

| Package | Path | Role | Key exports |
| --- | --- | --- | --- |
| `web` | `apps/web/` | TanStack Start app on Cloudflare Workers: file routes, `/api/chat` handlers, Pi runtime, Durable Object, workspace APIs, auth, Daytona adapters | Route modules under `apps/web/src/routes/`; server runtime under `apps/web/src/lib/pi/` |
| `@workspace/hax-design` | `packages/hax-design/` | The only UI source. Product shell in `packages/hax-design/src/components/fleet-pi/`, chat surfaces in `packages/hax-design/src/components/agent-elements/`, generative UI in `packages/hax-design/src/components/openui/`, plus shadcn/base-nova primitives, tokens, and motion | `./globals.css`, `./components/fleet-pi/layout/chat-workspace-layout`, `./components/fleet-pi/layout/right-panel-context`, `./components/fleet-pi/pi/settings-dialog`, `./components/fleet-pi/chat/fleet-pi-agent-chat`, `./lib/canvas-utils`, `./lib/pi/chat-helpers`, `./lib/workspace-path-nav` |
| `@workspace/pi-protocol` | `packages/pi-protocol/` | Browser-safe wire layer: chat request/stream types, UI message parts, Zod schemas, provider catalog, model glob patterns, OpenUI prompt builder | `./chat-protocol`, `./chat-types`, `./chat-protocol.zod`, `./provider-catalog`, `./model-patterns`, `./openui-prompt`, `./hosted-resources`, `./session-label` |

Both packages expose a curated `exports` map rather than a barrel file. `apps/web` imports only the entrypoints listed there, so a subpath that is not in `package.json#exports` cannot become an accidental public seam.

## Key abstractions

| Abstraction | Package | Role |
| --- | --- | --- |
| `ChatWorkspaceLayout` | `packages/hax-design` | The two-row shell the app renders |
| `RightPanelProvider` | `packages/hax-design` | Narrowed contexts the routes fill with data |
| `ChatMessage` / `ChatStreamEvent` | `packages/pi-protocol` | The shared vocabulary between server and UI |
| `ChatRequestSchema` | `packages/pi-protocol` | Runtime gate on the `/api/chat` body |

## How it works

`packages/hax-design/package.json` depends on `@workspace/pi-protocol` directly, which makes the chain one-directional:

```
apps/web
  ├── @workspace/hax-design/*      (React)
  └── @workspace/pi-protocol/*     (types + schemas)
        ▲
        └── @workspace/hax-design ─┘
```

Server code paths such as `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts` parse request bodies with `ChatRequestSchema` from `@workspace/pi-protocol/chat-protocol.zod`, while `apps/web/src/routes/index.tsx` renders `ChatWorkspaceLayout` from `@workspace/hax-design/components/fleet-pi/layout/chat-workspace-layout`. The shared vocabulary for both is `ChatStreamEvent` and `ChatMessage` from the protocol package.

Imports inside `packages/hax-design` are relative (`../../button`, `../primitives/surface`). Imports from `apps/web` always go through `@workspace/hax-design/<subpath>`. That asymmetry is what keeps the export map honest: adding a public surface requires editing `packages/hax-design/package.json`, which shows up in review.

## Package tooling

Each package owns its own `lint` (`vp lint`), `format` (`vp fmt`), `typecheck` (`tsc --noEmit`), and `test` (`vitest run`) scripts, invoked with `pnpm --filter <workspace> <script>` or from the root aggregate scripts. Tests live in `__tests__/` directories next to the code they cover, for example `packages/pi-protocol/src/__tests__/model-patterns.test.ts` and `packages/hax-design/src/components/fleet-pi/__tests__/token-hygiene.test.ts`.

Two generated artifacts cross package boundaries:

- `packages/pi-protocol/src/openui-signatures.ts` is generated from the component registry in `packages/hax-design/src/components/openui/openui-library.tsx` by `packages/hax-design/scripts/generate-openui-signatures.ts` (`pnpm generate:openui-signatures`). The prompt builder in `packages/pi-protocol/src/openui-prompt.ts` reads it.
- `apps/web/openapi.json` is generated from the Zod schemas in `packages/pi-protocol/src/schemas/` by `apps/web/scripts/generate-openapi.ts` (`pnpm generate:openapi`).

Both have `--check` modes that CI runs, so a change to a component signature or a schema fails the build until the generated file is refreshed.

## Integration points

| Boundary | Contract | Enforced by |
| --- | --- | --- |
| App to UI package | `package.json#exports` subpaths only | Review; `pnpm knip` for unused exports |
| App to protocol | `@workspace/pi-protocol/*` entrypoints | `pnpm knip` |
| UI package to protocol | Relative imports internally, protocol types for props | `packages/hax-design/ARCHITECTURE.md` |
| Server to UI | Forbidden | `AGENTS.md`, `CONTEXT.md` adapter rule |
| Generated files | `--check` in CI | `.github/workflows/ci.yml` |

## Entry points for modification

- Add a UI primitive: `pnpm dlx shadcn@latest add <name> -c packages/hax-design`, then keep relative imports inside the package.
- Add a wire type or route response: edit `packages/pi-protocol/src/chat-protocol.ts`, mirror it in `packages/pi-protocol/src/schemas/`, run `pnpm generate:openapi`.
- Change an OpenUI component signature: edit `packages/hax-design/src/components/openui/openui-library.tsx`, run `pnpm generate:openui-signatures`.
- Add a product surface: extend `packages/hax-design/src/components/fleet-pi/`, not `apps/web/src/components/` (which does not exist).

## Key source files

| File | What it defines |
| --- | --- |
| `pnpm-workspace.yaml` | Workspace globs and dependency overrides |
| `packages/hax-design/package.json` | UI export map and dependency set |
| `packages/pi-protocol/package.json` | Protocol export map, Zod and OpenAPI dev dependencies |
| `packages/hax-design/ARCHITECTURE.md` | Layer stack, layout system, import conventions |
| `packages/pi-protocol/src/index.ts` | Root barrel: chat types, protocol, model patterns, provider catalog, OpenUI prompt, session label |
| `apps/web/package.json` | Consumer dependencies (`workspace:*` links) and script entrypoints |
| `knip.json` | Per-package entry/project globs and export ignores |

## Related pages

- [hax-design](packages--hax-design) · [agent-elements](packages--hax-design--agent-elements) · [Fleet Pi shell](packages--hax-design--fleet-pi-shell) · [OpenUI](packages--hax-design--openui) · [pi-protocol](packages--pi-protocol)
- [Web app](apps--web) · [Architecture](overview--architecture) · [Patterns and conventions](how-to-contribute--patterns-and-conventions)
