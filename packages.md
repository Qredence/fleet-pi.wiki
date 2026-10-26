# Packages

Active contributors: Zachary Bensalem

Fleet Pi has two shared workspace packages. They separate browser-safe wire contracts from React UI, which keeps the server from importing components and keeps the UI from depending on server-only code.

| Package | Path | Role | Main exports |
| --- | --- | --- | --- |
| `@workspace/pi-protocol` | `packages/pi-protocol` | Chat wire types, Zod schemas, provider ids, model patterns, OpenUI prompt | `chat-protocol`, `chat-types`, `chat-protocol.zod`, `provider-catalog`, `model-patterns`, `openui-prompt`, `hosted-resources` |
| `@workspace/hax-design` | `packages/hax-design` | All React UI: product shell, agent chat, OpenUI renderer, shadcn-style primitives | `components/fleet-pi/*`, `components/agent-elements/*`, `components/openui/*`, `lib/*`, `globals.css` |

## Why the split exists

The adapter rule is enforced by convention and by review:

- Server code imports `@workspace/pi-protocol` for types, schemas, and prompts. It never imports `agent-elements` or `openui`.
- Routes compose `@workspace/hax-design` exports. They do not add local components under `apps/web/src/components/`.
- `@workspace/pi-protocol` has no React dependency. Its only runtime dependency is `zod` plus the OpenUI language package.

This matters on Workers, where importing a React component tree into a server bundle would bloat the deployment and could pull browser-only code into the isolate.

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

Both packages use Turbo task names (`lint`, `format`, `typecheck`, `test`). From the root:

```zsh
pnpm --filter @workspace/pi-protocol test
pnpm --filter @workspace/hax-design test
pnpm --filter @workspace/hax-design generate:openui-signatures
```

`hax-design` also owns the OpenUI signature generator. CI runs `pnpm generate:openui-signatures -- --check` through the lint job.

## Related pages

- [pi-protocol](packages--pi-protocol)
- [hax-design](hax-design/index.md)
- [Patterns and conventions](how-to-contribute--patterns-and-conventions)
- [Apps](apps)
