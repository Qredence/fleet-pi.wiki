# Dependencies

Active contributors: Zachary Bensalem

Fleet Pi is a pnpm workspace with three packages and one lockfile. Dependencies are deliberately concentrated: the web app owns runtime integrations, `hax-design` owns UI libraries, and `pi-protocol` stays browser-safe with almost no runtime surface.

## Workspace graph

```mermaid
flowchart LR
  Web["apps/web"] --> Hax["@workspace/hax-design"]
  Web --> Proto["@workspace/pi-protocol"]
  Hax --> Proto
  Web --> Pi["@earendil-works/pi-*"]
  Web --> Neon["@neondatabase/*"]
  Web --> Daytona["@daytona/sdk"]
```

`apps/web` depends on both workspace packages. `hax-design` depends on `pi-protocol` for shared types. `pi-protocol` depends on neither and has no React dependency, which is what keeps it safe to import in the browser and in server code.

## Runtime dependencies

### Agent runtime

| Package | Role |
| --- | --- |
| `@earendil-works/pi-coding-agent` | Pi agent, tools, sessions, model registry |
| `@earendil-works/pi-agent-core` | Agent loop primitives |
| `@earendil-works/pi-ai` | Provider and model abstractions |
| `@earendil-works/pi-durable` | Hosted Durable Object harness and SQLite storage adapter |
| `@earendil-works/pi-tui` | Terminal UI pieces used by Pi |
| `@earendil-works/chord` | Pinned agent support package |

The Pi packages are pinned to the `1.2.0` line in several places. `pi-durable` and `chord` use exact versions, not carets, because their storage contracts are tightly coupled to the app.

### Web framework

| Package | Role |
| --- | --- |
| `@tanstack/react-start` | Full-stack React framework and server routes |
| `@tanstack/react-router` | File-based routing |
| `@tanstack/react-query` | Client data fetching |
| `vite` | Dev server and build |
| `nitro` | Server build target |
| `react`, `react-dom` | React 19 |

The Cloudflare build swaps the server target through `FLEET_PI_TARGET=cloudflare` and `@cloudflare/vite-plugin`. Route generation is owned by `@tanstack/router-plugin`; `src/routeTree.gen.ts` is generated and must not be edited.

### Data and auth

| Package | Role |
| --- | --- |
| `@neondatabase/serverless` | Postgres over HTTP/WebSocket |
| `@neondatabase/auth` | Neon Managed Auth client |
| `better-auth` | Local auth |
| `better-sqlite3` | Local projection and auth SQLite |
| `jose` | JWKS and JWT verification |
| `@electric-sql/pglite` | In-process Postgres for tests |

`better-sqlite3` is a native module. It works locally and in Node, and it is why the Cloudflare build must avoid host SQLite paths on sandbox filesystems.

### Sandbox and providers

| Package | Role |
| --- | --- |
| `@daytona/sdk` | Sandbox, volume, snapshot, and filesystem API |
| `opossum` | Circuit breaker around session creation |
| `zod` | Boundary validation |
| `typebox` | Pi tool schema definitions |

The Daytona SDK is dynamically imported where possible so the Worker bundle does not load it for users without a sandbox key.

### UI

| Package | Role |
| --- | --- |
| `@base-ui/react` | Accessible primitives behind shadcn-style components |
| `shadcn` | Registry CLI and component source |
| `tailwindcss` | Styling, v4 |
| `motion` | Springs and transitions |
| `streamdown` | Streaming Markdown rendering |
| `@pierre/diffs` | Diff rendering |
| `recharts` | Charts inside OpenUI and workspace views |
| `lucide-react`, `@tabler/icons-react` | Icons |
| `cmdk` | Command palette |
| `sonner` | Toasts |
| `next-themes` | Theme switching |
| `@fontsource-variable/inter` | Inter Variable font |

OpenUI uses `@openuidev/lang-core` and `@openuidev/react-lang`. The project deepens its own library in `packages/hax-design/src/components/openui/` rather than adopting `@openuidev/react-ui`.

### Observability

| Package | Role |
| --- | --- |
| `pino`, `pino-pretty` | Structured server logs |
| `posthog-js` | Client analytics |

`pino-pretty` is dev-only in practice; hosted builds skip the transport.

## Development toolchain

| Tool | Role |
| --- | --- |
| `turbo` | Task runner across workspaces |
| `typescript` | Type checking, version 6 |
| `eslint` | Linting, flat config |
| `prettier` + `prettier-plugin-tailwindcss` | Formatting and class sorting |
| `vitest` | Unit and Worker tests |
| `@vitest/coverage-v8` | Coverage |
| `@playwright/test` | End-to-end tests |
| `happy-dom` | DOM environment for component tests |
| `@testing-library/react` | Component testing |
| `syncpack` | Dependency version consistency |
| `knip` | Unused files and exports |
| `jscpd` | Duplicate code detection |
| `husky` + `lint-staged` | Pre-commit formatting and lint |
| `wrangler` | Cloudflare build, dev, deploy |
| `@cloudflare/vitest-plugin` | Worker test environment |
| `rollup-plugin-visualizer` | Bundle report |

`pnpm tech-debt` runs `scripts/scan-tech-debt.sh`. `pnpm validate-agents-md` executes every backticked `pnpm` command in `AGENTS.md` to ensure the instructions still work.

## Dependency overrides

`pnpm-workspace.yaml` carries 15 overrides. Each has a reason and a review date of 2027-01-16. They fall into three groups.

### Security floors

`@anthropic-ai/sdk`, `undici`, `fast-uri`, `uuid`, `protobufjs`, `@hono/node-server`, `@opentelemetry/propagator-jaeger`, `js-yaml`, `katex`, and the `diff@>=5.0.0 <5.2.2` range keep vulnerable transitive versions out. Removing a floor re-resolves the vulnerable version, which is why each line is tested by removal before it is kept.

### Deduplication and compatibility

`esbuild`, `@opentelemetry/core`, `tslib`, and `better-auth` keep a single copy or a compatible major in the tree. `tslib` is pinned to 2.x because the Daytona SDK needs `__esDecorate`, while Neon Auth's passkey dependency pulls 1.x.

`@babel/core` is the unusual one: it is capped below 7.29.7 because the next patch changes the build. Lifting the ceiling requires a build test first.

### Accepted advisory

The `diff` override handles GHSA-73rr-hh4g-fpgx, a low-severity advisory arriving through the `neon` CLI dev dependency. The range override upgrades only the affected 5.x line.

## Version policy

- One lockfile at the root. Nested lockfiles are forbidden.
- pnpm 11 is pinned via `packageManager` in `package.json`.
- pnpm's `minimumReleaseAge` defaults to 24 hours. Freshly published versions cannot be installed unless the publisher is on the `minimumReleaseAgeExclude` list.
- The exclude list is exact-name, not glob-first. `@aws-sdk/*`, `@neon/*`, and `@tabler/*` are deliberate exceptions; `neon` and `neon-init` are listed separately because they are unscoped.
- Dependabot groups UI and tooling updates to keep PR volume manageable.
- `pnpm syncpack` enforces consistent versions across manifests.

## Node and runtime floors

| Runtime | Version |
| --- | --- |
| Node | `>=22.19` |
| pnpm | `11.1.3` |
| Worker compatibility date | `2026-10-09` |
| Worker flag | `nodejs_compat` |

The Cloudflare build must keep `tslib@2` beside traced `@daytona/*` packages. A `tslib@1` copy breaks decorators at runtime.

## Related pages

- [Reference index](reference)
- [Configuration](reference--configuration)
- [Tooling](how-to-contribute--tooling)
- [Deployment](deployment)
- [Fun facts](fun-facts)
