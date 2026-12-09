# Tooling

Fleet Pi runs on pnpm workspaces with Turborepo for task orchestration, Vite+ (`vp`) as the single host for formatting and linting, and small Node and shell scripts for checks that do not fit a plugin. This page is the reference for what each command checks and when CI runs it.

## Purpose

Two constraints shape the toolchain. First, there is exactly one formatter and one linter, configured in one file, so a local run and a CI run cannot disagree. Second, every generated artifact has a regeneration command and, where cheap, a `--check` mode so staleness fails a job instead of landing in `main`.

## Workspaces and task graph

`pnpm-workspace.yaml` lists three packages: `apps/web` (name `web`), `packages/hax-design` (name `@workspace/hax-design`), and `packages/pi-protocol` (name `@workspace/pi-protocol`). Dependencies use the `workspace:*` protocol, enforced by syncpack's `pinVersion` rule.

`turbo.json` defines the task graph:

| Task | Depends on | Notes |
| --- | --- | --- |
| `build` | `^build` | Outputs `dist/**`, inputs include `.env*`, env includes `FLEET_PI_TARGET` |
| `lint`, `format`, `typecheck`, `test` | same task in dependencies | |
| `e2e` | `^build` | Playwright needs the built app |
| `dev` | none | `cache: false`, `persistent: true` |

`globalEnv` carries `FLEET_PI_TARGET`, which switches the web build between the local Node target and `FLEET_PI_TARGET=cloudflare` for the Worker bundle.

## Vite+ host: Oxfmt and Oxlint

`vite.config.ts` at the repo root is the static-analysis host. It is not an app config; the TanStack Start build lives in `apps/web/vite.config.ts`. The header comment states the important invariant: a `fmt` or `lint` block added to a nested `vite.config.ts` replaces the root block instead of merging, so all policy stays in the root file.

### Oxfmt (`fmt` block)

`printWidth: 80`, `semi: false`, `singleQuote: false` (double quotes), `trailingComma: "es5"`, `tabWidth: 2`, `endOfLine: "lf"`, `sortPackageJson: false` for byte parity with Prettier, and Tailwind class sorting against `packages/hax-design/src/styles/globals.css` with `cn` and `cva` as the recognized functions.

`sortImports` uses seven groups in order (`builtin`, `external`, `internal`, `parent`, `sibling`, `index`, `type`) with `@workspace/`, `~/`, `@/`, and `#` treated as internal. Import ordering and Tailwind sorting are Oxfmt features, which is why there is no `import/order` rule and no `prettier-plugin-tailwindcss`.

`ignorePatterns` excludes build output, generated files (`**/routeTree.gen.ts`, `packages/pi-protocol/src/openui-signatures.ts`), `pnpm-lock.yaml`, prose and agent-owned trees (`agent-workspace/**`, `docs/**`, `.pi/settings.json`, `.pi/skills/**`, `.pi/prompts/**`, `.pi/packages/**`, `.pi/themes/**`, `.pi/*.md`), plus `.pi/extensions/vendor/**` so an upstream refresh stays a clean diff. First-party code in `.pi/extensions/` is deliberately not ignored.

### Oxlint (`lint` block)

Categories: `correctness: error`, `suspicious: warn`. Plugins: `typescript`, `import`, `unicorn`, `react`, `oxc`. `typeAware: true` with `typeCheck: false` feeds the nursery rules from each file's own `tsconfig` while `tsc --noEmit` remains the type gate.

Rules with repo history behind them:

| Rule | Setting | Origin |
| --- | --- | --- |
| `complexity` | `error`, 85 | Ported from the retired ESLint configs |
| `max-lines` / `max-lines-per-function` | `error`, 1200 / 460 | Same |
| `unicorn/prefer-node-protocol` | `error` | Replaces `node/prefer-node-protocol` |
| `typescript/no-unnecessary-condition` | `error` | Ported; off in `agent-elements/**` and `.pi/extensions/**` |
| `react/set-state-in-effect`, `react/refs`, `react-hooks/exhaustive-deps` | `warn` | 60 pre-existing findings need behavioral refactors |
| `typescript/unbound-method` | off in tests | Fires only on `vi.mocked(...)` spy assertions |
| `typescript/no-unsafe-type-assertion` | off in tests | Test doubles narrow `unknown` payloads by design |
| `no-restricted-imports` | `error` | `@/components/*` banned in `apps/web/**`; `@workspace/hax-design/*` banned inside that package |

`check` sets both `fmt: true` and `lint: true`, so `pnpm exec vp check` runs format then lint.

### The guard against ESLint and Prettier

`scripts/guard-no-eslint-prettier.mjs` walks the repo (skipping `node_modules`, `dist`, `.turbo`, `.output`, `.nitro`, `.tanstack`, `.vinxi`, `coverage`, `.git`, `bundle-report`) and fails when any file starts with `eslint.config.`, `.eslintrc`, `.eslintignore`, `.prettierrc`, or `.prettierignore`. `.syncpackrc` backs it up, marking `eslint`, `prettier`, `prettier-plugin-tailwindcss`, `@tanstack/eslint-config`, and `typescript-eslint` as `isBanned` so the dependency cannot return either.

## Commands and what CI runs

| Command | What it checks | CI job |
| --- | --- | --- |
| `pnpm lint` | `vp check --no-fmt` (Oxlint over the repo) | `lint` in `.github/workflows/ci.yml`; `lint` in `.circleci/config.yml` |
| `pnpm format` / `pnpm format:check` | Oxfmt write / check | `vp fmt --check` in the `lint` job |
| `pnpm guard:no-eslint-prettier` | No retired config files | `lint` job |
| `pnpm typecheck` | `tsc --noEmit` per workspace | `typecheck` |
| `pnpm test` | Vitest across workspaces | `test` runs `pnpm --filter web test` |
| `pnpm build` | Turborepo build | `build` |
| `pnpm e2e` | Playwright | `e2e-smoke` runs only `smoke.e2e.ts`; full suite in `e2e.yml` |
| `pnpm syncpack` | Dependency version drift | `syncpack` |
| `pnpm knip` | Unused files, exports, dependencies | `knip` |
| `pnpm jscpd` | Copy-paste duplication | `jscpd` |
| `pnpm tech-debt` | TODO/FIXME/HACK/XXX/BUG markers | `tech-debt`, `continue-on-error: true` |
| `pnpm validate-agents-md` | Every backticked `pnpm` command in `AGENTS.md` exists and runs | `agents-md-validation` |
| `pnpm generate:openapi -- --check` | `apps/web/openapi.json` matches the schemas | `lint` job |
| `pnpm generate:openui-signatures -- --check` | `packages/pi-protocol/src/openui-signatures.ts` matches hax-design exports | `lint` job |
| `pnpm verify-deployment-readiness` | Env contract, trust zone, migration probes | `cloudflare-release-gate`; `deploy-readiness` in CircleCI |
| `pnpm check-design-drift` | Design token and pattern violations | Not wired into either pipeline; run manually |

`pnpm generate:docs` regenerates `docs/api.md`, `docs/architecture.md`, `docs/architecture.mmd`, and `docs/project-structure.md`. It is not a CI gate, so run it when you change the generator or the OpenAPI document.

## Quality scripts

**syncpack.** `pnpm syncpack` is `syncpack lint --dependency-types prod,dev,peer`; `syncpack:fix` applies fixes. `.syncpackrc` declares three version groups: workspace dependencies pinned to `workspace:*`, `nitro` and `tempo-sdk` ignored (tag-based versions), and the retired ESLint/Prettier packages banned.

**knip.** `knip.json` declares per-workspace `entry` and `project` globs. Entry points define public surface: for `apps/web` that includes routes, `scripts/**/*.ts`, `user-pi-durable.worker.ts`, and tests; for `packages/hax-design` it includes tests. `ignoreIssues` whitelists export counts in eleven shadcn primitives that intentionally export more than one symbol.

**jscpd.** `.jscpd.json` sets `threshold: 5`, `minTokens: 50`, `minLines: 5`, and ignores tests, `routeTree.gen.ts`, and build output. Reports land in `report/`; CI uploads them.

**Tech debt.** `scripts/scan-tech-debt.sh` runs ripgrep for `TODO|FIXME|HACK|XXX|BUG` in comment position across `apps/web/src` and `packages/hax-design/src`, writes `tech-debt-report.json`, and exits 1 on any hit. CI marks the step `continue-on-error: true`.

**Design drift.** `pnpm check-design-drift` (`scripts/check-design-drift.js`) scans `packages/hax-design/src` for five violation classes: `--an-*` tokens in `components/fleet-pi`, raw Tailwind palette colors in fleet-pi, `rounded-[100px]` instead of `rounded-full`, inline `style` props, and CSS with animation or transition but no `prefers-reduced-motion` guard. It is a manual gate.

**AGENTS.md validator.** `scripts/validate-agents-md.js` extracts every backticked `pnpm ...` command from `AGENTS.md`, resolves the script name against the root `package.json`, and executes the safe ones. Three sets skip execution: `EXISTENCE_ONLY_SCRIPTS` (mutating or credential-dependent, such as `e2e`, `chat:migrate`, and the `neon:*` commands), `CI_JOB_COVERED_SCRIPTS` (each already has its own job), and skip patterns for Pi tool commands and placeholders. In CI it also skips `pnpm test` so it runs in parallel with the test job.

## Generators

| Generator | Script | Output |
| --- | --- | --- |
| OpenAPI document | `apps/web/scripts/generate-openapi.ts` | `apps/web/openapi.json`, formatted through the `vp` CLI so it inherits the root `fmt` block |
| OpenUI signatures | `packages/hax-design/scripts/generate-openui-signatures.ts` | `packages/pi-protocol/src/openui-signatures.ts` |
| Reference docs | `scripts/generate-docs.js` | `docs/api.md`, `docs/architecture.md`, `docs/architecture.mmd`, `docs/project-structure.md` |
| Route tree | `@tanstack/router-plugin` | `apps/web/src/routeTree.gen.ts`, regenerated on dev/build |

## Database and repair scripts

| Command | Script | Requires |
| --- | --- | --- |
| `pnpm chat:migrate` | `apps/web/scripts/chat-migrate.ts` | `FLEET_PI_CHAT_MIGRATION_DATABASE_URL` (owner) |
| `pnpm auth:migrate` | `scripts/auth-migrate.sh` → `auth-migrate.ts`, `auth-post-migrate.ts` | `FLEET_PI_AUTH_MIGRATION_DATABASE_URL` (owner) |
| `pnpm --filter web chat:purge` | `apps/web/scripts/purge-chat-mirror.ts` | Owner connection |
| `pnpm quarantine-orphan-sessions` | `apps/web/scripts/quarantine-orphan-sessions.ts` | Owner; `--dry-run` first, `--purge` after approval |
| `pnpm remap-auth-user-ids -- --file=remap.csv` | `apps/web/scripts/remap-auth-user-ids.ts` | Owner; supports `--dry-run` |
| `pnpm verify-deployment-readiness` | `apps/web/scripts/verify-deployment-readiness.ts` | Deployment env; migration URLs enable live probes |

`chat:migrate` resolves the app role (default `fleet_pi_app`, overridable with `FLEET_PI_APP_ROLE`), applies registered migrations in one transaction, then grants runtime privileges. `quarantine-orphan-sessions` copies `user_id IS NULL` rows into `pi_sessions_quarantine` and only deletes with `--purge`. `remap-auth-user-ids` rewrites `user_id` in `pi_user_providers`, `pi_user_settings`, `pi_sessions`, and `pi_session_tombstones` after verifying the new id against `neon_auth."user"`.

## Neon infrastructure

| Command | What it does |
| --- | --- |
| `pnpm neon:plan` | `neon config plan` with `NEON_API_KEY` unset |
| `pnpm neon:deploy` | `neon deploy --env .env.local --update-existing --allow-protected` |
| `pnpm neon:env-pull` | `neon env pull` into local env |
| `pnpm neon:verify` | `node scripts/verify-neon-backend.mjs` |
| `pnpm build:cloudflare` | `FLEET_PI_TARGET=cloudflare vite build` in `apps/web` |

The declarative source is `neon.ts` (Managed Auth, AI Gateway, preview branches, `dataApi: false`). `neon deploy` provisions services only; run both migrations separately.

## shadcn registry

Primitives come from the registry into `packages/hax-design`, never into the app:

```zsh
pnpm dlx shadcn@latest add <name> -c packages/hax-design
```

`packages/hax-design/components.json` uses style `base-nova`, `src/styles/globals.css` for variables, `lucide` icons, and two remote registries (`@fluid`, `@agent-elements`). Export the component through the package `exports` map if a route needs it; knip will flag it otherwise.

Related: [Development workflow](how-to-contribute--development-workflow) · [Testing](how-to-contribute--testing) · [Patterns and conventions](how-to-contribute--patterns-and-conventions) · [Deployment](deployment) · [Configuration](reference--configuration)
