# Apps

Active contributors: Zachary Bensalem

Fleet Pi ships one deployable application. Everything else in the repository is a library, a data directory, or tooling.

| Path | Package name | Role |
| --- | --- | --- |
| `apps/web/` | `web` | TanStack Start app: file routes, streaming chat API, Pi runtime integration, hosted Durable Object, workspace and sandbox APIs, Cloudflare Worker entry |
| `packages/hax-design/` | `@workspace/hax-design` | Every React component in the product |
| `packages/pi-protocol/` | `@workspace/pi-protocol` | Wire types, Zod schemas, provider catalog, OpenUI prompt. No React |

`pnpm-workspace.yaml` lists exactly three workspaces: `apps/web`, `packages/hax-design`, and `packages/pi-protocol`. Adding a new app means adding it there and giving it its own build target.

## The one app

`apps/web` is both the browser bundle and the server. Its routes serve the chat shell, the `/api/chat` stream, the settings and provider catalogs, and the workspace browser. On Cloudflare it also exports the `UserPiDurable` Durable Object class, so the same Worker script owns both the HTTP surface and each user's transcript storage.

```mermaid
graph LR
    Web["apps/web"]
    Hax["@workspace/hax-design"]
    Protocol["@workspace/pi-protocol"]
    Pi["@earendil-works/pi-coding-agent"]
    Durable["@earendil-works/pi-durable"]
    Web --> Hax
    Web --> Protocol
    Hax --> Protocol
    Web --> Pi
    Web --> Durable
```

The dependency arrows only point one way for UI: `apps/web` imports `@workspace/hax-design` through its export map, and `hax-design` imports `@workspace/pi-protocol`. Server code in `apps/web/src/lib` imports the protocol package but never the component package.

## Not an app: `apps/codex-security`

`apps/codex-security/` exists in a working checkout but is not tracked. `.gitignore` ignores `codex-security/`, `git ls-files apps/codex-security` returns nothing, and its contents (`findings.json`, `coverage.json`, `report.md`, `scan-manifest.json`, `artifacts/`, `exports/`) are local security-scan output. Treat it as build residue: never import from it, never add it to `pnpm-workspace.yaml`, and never cite it as product code. If it shows up in a diff, something wrote scan artifacts into the tree.

## Running and building

| Command | Scope |
| --- | --- |
| `pnpm --filter web dev` | Vite dev server on port 3000 (root `pnpm dev` proxies through Turborepo) |
| `pnpm --filter web build` | `vite build`, Node-oriented SSR |
| `pnpm build:cloudflare` | `FLEET_PI_TARGET=cloudflare vite build` for the Worker |
| `pnpm --filter web test` | Vitest, then the Workers-runtime suite (`vitest.workers.config.ts`) |
| `pnpm --filter web e2e` | Playwright specs under `apps/web/e2e/` |

Root scripts wrap the same targets, so `pnpm build`, `pnpm test`, and `pnpm e2e` run the whole monorepo through Turborepo and currently resolve to `apps/web`.

## Pages

| Page | Covers |
| --- | --- |
| [Web app](web/index.md) | Route layout, `lib/` layout, Worker entry, Wrangler config, build targets, state boundary |
| [Chat API](web/chat-api.md) | `POST /api/chat`, request validation, ownership, NDJSON streaming, sibling routes |
| [Pi integration](web/pi-integration.md) | Runtime creation and TTL reuse, session files, settings sources, model selection |
| [Durable hosting](web/durable-hosting.md) | `UserPiDurable`, hosted harness, sandbox port, tombstones, account erasure |
| [Frontend](web/frontend.md) | Client composition, hooks, query client, slash commands, theme and panel state |

Related: [Architecture](overview--architecture) · [Chat runtime](systems--chat-runtime) · [Durable agent runtime](systems--durable-agent-runtime) · [hax-design](packages--hax-design) · [pi-protocol](packages--pi-protocol)
