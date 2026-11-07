# Packages

Active contributors: Zachary Bensalem

The `pnpm-workspace.yaml` globs cover three workspaces: the `apps/web` application plus two shared packages. The two packages separate browser-safe wire contracts from React UI, which keeps the server from importing components and keeps the UI from depending on server-only code.

| Workspace | Path | Role | Main exports |
| --- | --- | --- | --- |
| `web` | `apps/web` | TanStack Start app on Cloudflare Workers; routes and server Pi integration | Routes, `/api/chat`, server Pi runtime |
| `@workspace/pi-protocol` | `packages/pi-protocol` | Chat wire types, Zod schemas, provider ids, model patterns, OpenUI prompt | `chat-protocol`, `chat-types`, `chat-protocol.zod`, `provider-catalog`, `model-patterns`, `openui-prompt`, `hosted-resources`, `session-label` |
| `@workspace/hax-design` | `packages/hax-design` | All React UI: product shell, agent chat, OpenUI renderer, shadcn-style primitives | A curated set of subpaths under `components/` and `lib/`, plus `globals.css` |

## Why the split exists

The adapter rule is enforced by convention and by review:

- Server code imports `@workspace/pi-protocol` for types, schemas, and prompts. It never imports `agent-elements` or `openui`.
- Routes compose `@workspace/hax-design` exports. They do not add local components under `apps/web/src/components/`.
- `@workspace/pi-protocol` has no React dependency. Its runtime dependencies are `zod` and `@openuidev/lang-core`.

This matters on Workers, where importing a React component tree into a server bundle would bloat the deployment and could pull browser-only code into the isolate.

## Curated export maps

`packages/hax-design/package.json` no longer exposes `./components/*`, `./lib/*`, or `./hooks/*` as wildcards. Each `exports` entry names one file, so an internal module is not public just because it exists. Apps import through those subpaths only, for example `@workspace/hax-design/components/fleet-pi/layout/chat-workspace-layout` and `@workspace/hax-design/lib/utils`.

This is why modules can be deleted without an app-visible deprecation window. `packages/hax-design/src/components/tabs.tsx` (`Tabs`) and `packages/hax-design/src/components/agent-elements/chat-types.ts` (the chat-type re-export) are gone; panel tabs use `TabsSubtle` and chat types come from `@workspace/pi-protocol/chat-types`. Adding a new public subpath is a deliberate edit to `packages/hax-design/package.json`.

`packages/pi-protocol/package.json` keeps one entry per module (`.`, `./chat-types`, `./chat-protocol`, `./chat-protocol.zod`, `./model-patterns`, `./provider-catalog`, `./openui-prompt`, `./hosted-resources`, `./session-label`).

## Dependency direction

```mermaid
graph LR
    Web[apps/web] --> Protocol[@workspace/pi-protocol]
    Web --> Design[@workspace/hax-design]
    Design --> Protocol
    Protocol --> Zod[zod]
    Design --> React[react / base-ui / tailwind]
```

`apps/web/package.json` depends on both workspace packages. `packages/hax-design/package.json` depends on `@workspace/pi-protocol` and several `workspace:*` entries. `packages/pi-protocol` does not depend on either.

## Build and test

Both packages use Turbo task names (`lint`, `format`, `typecheck`, `test`). Lint and format are `vp lint` and `vp fmt`, configured only in the `fmt` and `lint` blocks of the root `vite.config.ts`. There is no ESLint flat config and no Prettier config in either package; `pnpm guard:no-eslint-prettier` fails CI if those files reappear. From the root:

```zsh
pnpm --filter @workspace/pi-protocol test
pnpm --filter @workspace/hax-design test
pnpm --filter @workspace/hax-design generate:openui-signatures
```

Both packages typecheck with `tsc --noEmit` on TypeScript 7 and test with Vitest 4. `hax-design` also owns the OpenUI signature generator. CI runs `pnpm generate:openui-signatures -- --check` through the lint job.

## Related pages

- [pi-protocol](packages--pi-protocol)
- [hax-design](hax-design/index.md)
- [Patterns and conventions](how-to-contribute--patterns-and-conventions)
- [Apps](apps)
