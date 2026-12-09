# Dependencies

Active contributors: Zachary Bensalem

Four workspaces share one lockfile at `pnpm-lock.yaml`. Root `package.json` holds cross-cutting tooling and the Pi packages the repository's own agent uses; `apps/web` holds the runtime; `packages/hax-design` holds the UI; `packages/pi-protocol` holds two runtime dependencies by design.

In the tables below a caret range floats within a major (`^1.2.0`) and a bare version is an exact pin. `workspace:*` is a local link resolved by pnpm.

## Exact pins

Eight package names are pinned exactly, across nine declarations because `typebox` appears in both the root manifest and `apps/web`.

| Package | Version | Workspace | Why exact |
| --- | --- | --- | --- |
| `@earendil-works/pi-durable` | `1.2.0` | `apps/web` | The Durable Object storage schema is package-owned; `docs/adr/0004-user-controlled-transcript-deletion.md` names 1.2 explicitly as lacking per-conversation delete |
| `@earendil-works/chord` | `1.2.0` | `apps/web` | Provides `Context` and `BACKGROUND_CONTEXT` for hosted sandbox work; must match `pi-durable`'s own `^1.2.0` dependency |
| `typebox` | `1.4.8` | root and `apps/web` | Tool input schemas for the hosted harness and plan questionnaire; two workspaces must agree |
| `@neondatabase/auth` | `0.7.0-beta` | `apps/web` | Prerelease; a caret range on a prerelease would float unpredictably |
| `lucide-react` | `1.88.0` | `packages/hax-design` | Primary icon set; exact pin avoids glyph drift in reviewed diffs |
| `recharts` | `3.10.1` | `packages/hax-design` | Chart rendering in generative UI; layout shifts between minors |
| `@cloudflare/vitest-plugin` | `1.6.0` | `apps/web` dev | Must match the Workers runtime `vitest.workers.config.ts` targets |
| `vite-plus` | `1.9.0` | root dev | Hosts Oxfmt and Oxlint; the whole static-analysis policy is written against this version |

`@earendil-works/pi-coding-agent`, `-pi-ai`, `-pi-agent-core`, and `-pi-tui` float at `^1.2.0`. The `minimumReleaseAgeExclude` list in `pnpm-workspace.yaml` names them so a fresh patch installs immediately, and also names `chord`, `pi-codemode`, `pi-durable`, and `pi-telemetry` at exact `1.2.0` because pnpm matches that list as literal names, not scopes.

## Root

| Package | Version | Purpose |
| --- | --- | --- |
| `@earendil-works/pi-coding-agent` | `^1.2.0` | The agent runtime; used by `.pi/extensions` and repo scripts |
| `@earendil-works/pi-tui` | `^1.2.0` | Terminal UI primitives; imported by the vendored `filechanges` and `subagents` extensions |
| `diff` | `^9.0.0` | Patch rendering in `.pi/extensions/vendor/filechanges/index.ts` |
| `typebox` | `1.4.8` | Shared schema types |
| `undici` | `^8.14.1` | HTTP client; also a lockfile floor |
| `@neon/config` | `^1.14.0` (dev) | Types for `neon.ts` |
| `@neondatabase/serverless` | `^1.2.2` (dev) | Pool used by `scripts/verify-neon-backend.mjs` |
| `husky` / `lint-staged` | `^9.1.7` / `^17.6.3` (dev) | Pre-commit hook running `vp fmt` and `vp lint --fix` |
| `jscpd` / `knip` / `syncpack` | `^5.4.3` / `^6.52.0` / `^15.4.0` (dev) | Copy-paste detection, unused-export detection, version consistency |
| `neon` | `^9.3.2` (dev) | Neon CLI for `neon:deploy`, `neon:plan`, `neon:env-pull` |
| `turbo` | `^2.11.13` (dev) | Task graph |
| `typescript` | `^7.0.2` (dev) | Type checker across workspaces |
| `vite-plus` | `1.9.0` (dev) | `vp` binary: Oxfmt, Oxlint, `vp check` |

Root also declares `engines.node` as `^22.18.0 || ^24.11.0 || >=26.0.0` and pins the package manager to `pnpm@11.1.3`.

## `apps/web`

| Package | Version | Purpose |
| --- | --- | --- |
| `@earendil-works/pi-coding-agent` | `^1.2.0` | `AgentSessionRuntime`, `SessionManager`, `SettingsManager`, resource loading |
| `@earendil-works/pi-ai` | `^1.2.0` | Provider and model types, faux provider for tests |
| `@earendil-works/pi-agent-core` | `^1.2.0` | Core agent loop types |
| `@earendil-works/pi-durable` | `1.2.0` | Durable Object harness plus SQLite adapter (`/storage/sqlite/cloudflare`) |
| `@tanstack/react-start` / `react-router` / `router-plugin` | `^1.169.4` / `^1.170.46` / `^1.168.48` | Server-rendered app, file-based routing, `routeTree.gen.ts` generation |
| `@tanstack/react-query` | `^5.106.1` | Client fetching for session and workspace APIs |
| `react` / `react-dom` | `^19.3.1` | UI runtime |
| `@tailwindcss/vite` / `tailwindcss` | `^4.3.5` | Tailwind v4 as a Vite plugin |
| `@workspace/hax-design` / `pi-protocol` | `workspace:*` | All UI components; wire types and schemas |
| `@neondatabase/serverless` | `^1.2.2` | Postgres over WebSockets; pooled per request on Workers |
| `better-auth` | `^1.7.29` | Local auth fallback; also the lockfile floor for the transitive copy |
| `better-sqlite3` | `^13.2.0` | Local auth database and the workspace projection store |
| `jose` | `^6.2.15` (dev) | JWKS retrieval and JWT verification in `apps/web/src/lib/auth/jwt-verify.ts`, declared under `devDependencies` although production code imports it |
| `zod` / `@asteasolutions/zod-to-openapi` | `^4.6.7` / `^9.1.0` | Request validation; generates `apps/web/openapi.json` |
| `dotenv` | `^18.0.10` | Root `.env` and `.env.local` loading |
| `@daytona/sdk` | `^0.230.0` | Sandbox provisioning, volumes, and file operations |
| `opossum` | `^10.0.0` | Circuit breaker around workspace bootstrap |
| `pino` / `pino-pretty` | `^10.4.0` / `^13.2.0` | Structured logging with redaction; dev formatting never loaded on Workers |
| `posthog-js` | `^1.447.7` | Client funnel analytics; no-op without a key |
| `@cloudflare/vite-plugin` / `wrangler` | `^1.67.0` / `^4.158.0` (dev) | Worker build, preview, deploy, and secrets |
| `vitest` / `@vitest/coverage-v8` / `@playwright/test` | `^5.1.2` / `^5.1.2` / `^1.65.0` (dev) | Unit, coverage, and E2E suites |
| `@testing-library/react` / `happy-dom` | `^16.3.3` / `^21.0.4` (dev) | Component testing |
| `@electric-sql/pglite` | `^0.5.15` (dev) | In-process Postgres for migration tests |
| `vite` / `@vitejs/plugin-react` | `^8.3.6` / `^6.2.1` (dev) | Bundler and React transform |
| `rollup-plugin-visualizer` | `^7.3.0` (dev) | `apps/web/bundle-report/stats.html` |
| `tempo-sdk` | `^0.0.52` (dev) | Design-time tooling plugin |

`sonner`, `typebox`, `zod`, and React are also present here; `sonner` and `typebox` are pinned the same as in their other workspaces.

## `packages/hax-design`

| Package | Version | Purpose |
| --- | --- | --- |
| `@base-ui/react` | `^1.9.0` | Accessible primitives underlying the shadcn layer |
| `@openuidev/react-lang` / `@openuidev/lang-core` | `^1.1.0` (`lang-core` dev) | OpenUI renderer; language core for the generator |
| `@pierre/diffs` | `^1.6.4` | Diff rendering in tool output |
| `streamdown` / `@streamdown/code` | `^2.7.1` / `^2.0.1` | Streaming Markdown with code blocks |
| `lucide-react` / `@tabler/icons-react` | `1.88.0` / `^3.55.0` | Primary and secondary icon sets |
| `motion` | `^15.0.1` | Spring animations from `springs.ts` tiers |
| `class-variance-authority` / `clsx` / `tailwind-merge` | `^0.7.1` / `^2.1.1` / `^3.7.0` | Variants and class composition |
| `tw-animate-css` / `@fontsource-variable/inter` | `^1.4.0` / `^5.3.0` | Animation utilities; Inter Variable, the single type family |
| `cmdk` / `next-themes` / `sonner` | `^1.1.1` / `^0.4.6` / `^2.0.8` | Command palette, theme switching, toasts |
| `react-error-boundary` / `lottie-react` / `recharts` | `^6.1.6` / `^2.4.1` / `3.10.1` | Panel error boundaries, Lottie playback, charts in generative UI |
| `zod` / `react` / `react-dom` / `tailwindcss` | `^4.6.7` / `^19.3.1` / `^4.3.5` | Schema validation and the UI runtime |
| `shadcn` / `typescript` / `vitest` | `^4.23.0` / `^7.0.2` / `^5.1.2` (dev) | Registry CLI, type checker, tests |

## `packages/pi-protocol`

Two runtime dependencies, by design: `@openuidev/lang-core ^1.1.0` for the OpenUI prompt builder and `zod ^4.6.7` for the schemas. `@asteasolutions/zod-to-openapi` is a dev dependency because the OpenAPI generator lives in `apps/web`.

There is no React dependency here, and that absence is the package's contract. Server modules can import the protocol package without pulling UI code into a Worker bundle.

```mermaid
graph TD
    ROOT["root package.json<br/>pi-coding-agent, typebox, vite-plus"] --> LOCK["pnpm-lock.yaml"]
    WEB["apps/web<br/>TanStack, Daytona, Neon"] --> LOCK
    HAX["packages/hax-design<br/>Base UI, motion, recharts"] --> LOCK
    PROTO["packages/pi-protocol<br/>lang-core, zod"] --> LOCK
    WS["pnpm-workspace.yaml"] --> LOCK
    OV["overrides<br/>security floors"] --> WS
    AB["allowBuilds<br/>8 packages"] --> WS
    AGE["minimumReleaseAgeExclude<br/>trusted publishers"] --> WS
    LOCK --> RESOLVE["resolved node_modules"]
    PROTO -->|"workspace:*"| WEB
    HAX -->|"workspace:*"| WEB
    RESOLVE --> BUILD["vite + wrangler build"]
```

## Lockfile policy

`pnpm-workspace.yaml` carries three policy blocks.

### Overrides

Every entry is a security or compatibility floor with the commit that introduced it and a `Review 2027-01-16` date. Removing one has been observed to resolve a lower or vulnerable version, an unwanted major bump, or a broken build.

| Override | Reason recorded in the file |
| --- | --- |
| `@anthropic-ai/sdk >=0.91.1`, `undici ^8.14.1`, `fast-uri ^4.1.5`, `uuid >=11.1.1`, `js-yaml ^5.4.1`, `katex ^0.18.2`, `protobufjs >=8.6.6`, `@hono/node-server ^2.1.6`, `@opentelemetry/propagator-jaeger >=2.9.0` | Security floors |
| `@opentelemetry/core >=2.8.0` | Keeps OpenTelemetry 2.x deduped |
| `better-auth ^1.7.29` | Keeps the transitive copy aligned with `apps/web` |
| `esbuild >=0.28.1` | Keeps one esbuild copy |
| `tslib >=2.8.1` | `@daytona/sdk` ESM needs `__esDecorate`; Neon Auth passkey pulls `tslib@1` |
| `@babel/core >=7.29.6 <7.29.7` | Pinned below a version that breaks the build |
| `diff@>=5.0.0 <5.2.2 ^5.2.2` | GHSA-73rr-hh4g-fpgx via the Neon CLI |
| `dompurify ^3.5.0`, `hono ^4.13.16`, `zod@<4.6.6 ^4.6.6` | Dependabot floors |
| `tar@>=7 <8.0.2 ^8.0.2`, `glob@>=13 <14.0.6 ^14.0.6`, `minimatch@>=7 <11.0.8 ^11.0.8` | Major bumps required by fixes |
| `cross-spawn@>=7 <7.1.1 ^7.1.1`, `ws@>=8 <8.23.0 ^8.23.0` | Newly reported alerts |

### allowBuilds

Only eight packages may run install scripts: `@google/genai`, `better-sqlite3`, `esbuild`, `koffi`, `msw`, `protobufjs`, `unrs-resolver`, `workerd`. `@openuidev/lang-core` is `false` because its postinstall is optional telemetry and the published dist is complete; `core-js` is also `false`.

### minimumReleaseAgeExclude

pnpm 11 defaults `minimumReleaseAge` to 1440 minutes, so a version published less than 24 hours ago cannot be installed, which breaks Dependabot PRs. The exclude list names trusted, high-churn publishers only: the four Pi packages, `@aws-sdk/*`, the motion family, `neon`, `neon-init`, `@neon/*`, `shadcn`, `@tabler/*`, `posthog-js`, `@posthog/*`, `typescript`, `@types/node`, `better-sqlite3`, `jscpd`, and three exact `@earendil-works/*@1.2.0` names. pnpm emits no warning for an entry that matches nothing, so the list is pruned when a package stops being bumped.

## Retired packages

`syncpack` fails on these names if they reappear in any manifest: `eslint`, `prettier`, `prettier-plugin-tailwindcss`, `@tanstack/eslint-config`, `typescript-eslint`.

Also gone but not banned by name: `@vercel/nft`, removed in `385aa2c5` with the Vercel trust-zone cleanup; `@aws-sdk/client-s3`, removed with the session blob client; and the two modules that used it, `object-storage.ts` and `session-blob-store.ts`.

No dependency in any manifest uses a `file:`, `link:`, or `portal:` specifier, and none points at an absolute filesystem path. Local packages resolve through `workspace:*` only.

## Related pages

- [Configuration](reference--configuration) for environment variables, Wrangler bindings, and settings keys.
- [Data models](reference--data-models) for the schemas the persistence packages create.
- [Tooling](how-to-contribute--tooling) for how the dev dependencies are wired into commands.
- [By the numbers](by-the-numbers) for workspace sizes and test counts.
- [Security](security) for the advisories behind the override floors.
