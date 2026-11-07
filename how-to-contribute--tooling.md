# Tooling

Fleet Pi uses pnpm workspaces, Turborepo, TypeScript, Oxlint and Oxfmt (through Vite+), Husky, and a set of repository-specific scripts. CI runs the same commands contributors run locally.

## Package and task management

- **pnpm 11.1.3** is pinned in `package.json#packageManager`. Use Corepack.
- **Turborepo** orchestrates `build`, `typecheck`, `test`, `e2e`, and `dev` across the three workspaces. Root `pnpm lint` and `pnpm format` call `vp` directly and cover the whole repository; per-workspace `lint` and `format` scripts exist for `pnpm --filter` runs.
- The workspace list is in `pnpm-workspace.yaml`: `apps/web`, `packages/hax-design`, `packages/pi-protocol`.
- One lockfile only: the root `pnpm-lock.yaml`.

Useful filters:

```zsh
pnpm --filter web dev
pnpm --filter web test
pnpm --filter @workspace/hax-design typecheck
pnpm --filter @workspace/pi-protocol test
```

## TypeScript

`pnpm typecheck` runs `tsc --noEmit` in each workspace through Turborepo. TypeScript 7 (`^7.0.2`) is the current compiler across all three workspaces. The web app uses path aliases (`@/lib/...`) resolved by the Vite `resolve.tsconfigPaths` setting and by Vitest.

`tsc --noEmit` remains the authoritative type gate. Oxlint's `typeAware: true` option only feeds the type-aware nursery rules; it is not a second compiler gate.

Protocol types are the source of truth for wire shapes. Do not duplicate them in app code.

TypeScript scripts run through `vpx`, the Vite+ script runner that replaced `tsx`. Examples live in `apps/web/package.json` and `packages/hax-design/package.json`:

```zsh
pnpm --filter web exec vpx scripts/generate-openapi.ts
pnpm --filter web chat:migrate
```

## Linting and formatting

Formatting and linting run through **Vite+** (`vite-plus`, the `vp` CLI), which hosts **Oxlint** and **Oxfmt**. ESLint and Prettier are retired.

All configuration lives in the `fmt` and `lint` blocks of the root `vite.config.ts`. A `fmt` or `lint` block added to a nested `vite.config.ts` replaces the root block instead of merging, so every static-analysis policy belongs at the root. `apps/web/vite.config.ts` deliberately holds only build configuration.

### Oxfmt

| Setting | Value |
| --- | --- |
| Print width | 80 |
| Indent | 2 spaces |
| Semicolons | off |
| Trailing commas | ES5 |
| Quotes | double |
| End of line | LF |

Oxfmt also sorts imports, replacing the retired ESLint `import/order` rule. The groups are `builtin`, `external`, `internal`, `parent`, `sibling`, `index`, `type`, with `@workspace/`, `~/`, `@/`, and `#` treated as internal prefixes. Tailwind class strings are sorted against `packages/hax-design/src/styles/globals.css`, including class strings passed to `cn` and `cva`.

`sortPackageJson` is off so `package.json` files keep byte parity with the Prettier era.

Ignored: build output (`dist`, `.turbo`, `.output`, `.nitro`, `.tanstack`, `.vinxi`, `coverage`, `.pnpm-store`), generated files (`**/routeTree.gen.ts`, `packages/pi-protocol/src/openui-signatures.ts`), `pnpm-lock.yaml`, the prose trees (`agent-workspace/**`, `docs/**`, `.pi/settings.json`, `.pi/*.md`, `.pi/skills/**`, `.pi/prompts/**`, `.pi/packages/**`, `.pi/themes/**`), and vendored extensions under `.pi/extensions/vendor/**`.

`.pi/extensions` outside `vendor/` is deliberately not ignored: it is first-party code and must be formatted.

### Oxlint

The lint posture mirrors the retired ESLint configuration:

- `correctness` rules are errors, `suspicious` rules are warnings. `--deny-warnings` is not used, so warnings stay advisory.
- Active plugins: `typescript`, `import`, `unicorn`, `react`, `oxc`.
- `options.typeAware` is on and `options.typeCheck` is off. tsgolint reads each file's own tsconfig.

Rules of note in `vite.config.ts`:

| Rule | Setting |
| --- | --- |
| `complexity` | error at 85 |
| `max-lines` | error at 1200 |
| `max-lines-per-function` | error at 460 |
| `unicorn/prefer-node-protocol` | error |
| `typescript/no-unnecessary-condition` | error, disabled for `agent-elements` and `.pi/extensions` |
| `typescript/no-unsafe-type-assertion` | error in source, off in `__tests__` |
| `react/set-state-in-effect`, `react/refs`, `react-hooks/exhaustive-deps` | warn |
| `no-restricted-imports` | error in `apps/web` for `@/components/*`; error in `packages/hax-design` for `@workspace/hax-design/*` |

Tests additionally load the `vitest` plugin. `.pi/extensions` disables `no-console` because console output is intentional CLI behavior.

Naming is no longer a lint rule. `@typescript-eslint/naming-convention` was retired; naming conventions are documented in `AGENTS.md` and enforced in review. See [Patterns and conventions](how-to-contribute--patterns-and-conventions).

### Retired-config guard

`pnpm guard:no-eslint-prettier` runs `scripts/guard-no-eslint-prettier.mjs`. It walks the repository and fails if any file starts with `eslint.config.`, `.eslintrc`, `.eslintignore`, `.prettierrc`, or `.prettierignore`. CI runs it in the `lint` job.

`.syncpackrc` separately bans the packages `eslint`, `prettier`, `prettier-plugin-tailwindcss`, `@tanstack/eslint-config`, and `typescript-eslint`, so `pnpm syncpack` fails if any reappears in a manifest.

Never add `.prettierrc`, `.prettierignore`, or an `eslint.config.*`. The guard exists because both toolchains were removed on purpose.

### Husky and lint-staged

`.husky/pre-commit` runs `pnpm exec lint-staged`, which applies `vp fmt` to staged `ts,tsx,js,jsx,json,css,md` files and `vp lint --fix` to staged source files in `apps/web`, `packages/hax-design`, `packages/pi-protocol`, and `.pi/extensions`. `git config core.hooksPath` must point at `.husky`.

```zsh
pnpm lint
pnpm format
pnpm format:check
```

Do not bypass the hook with `--no-verify`. Fix the lint error or adjust the root `vite.config.ts` block with a reason.

## Repository quality scripts

| Command | What it checks |
| --- | --- |
| `pnpm format` | Rewrite files with Oxfmt |
| `pnpm format:check` | Fail if Oxfmt would change any file |
| `pnpm guard:no-eslint-prettier` | Fail if a retired ESLint/Prettier config file reappears |
| `pnpm syncpack` | Dependency version consistency across workspaces |
| `pnpm syncpack:fix` | Apply consistent versions |
| `pnpm knip` | Unused files, exports, and dependencies |
| `pnpm jscpd` | Duplicate code with a 5% threshold |
| `pnpm tech-debt` | TODO/FIXME/HACK/XXX/BUG markers |
| `pnpm validate-agents-md` | Runs backticked `pnpm` commands in `AGENTS.md` |

`knip.json` defines entry points per workspace, including routes, scripts, Workers tests, and the Durable Object worker entry. When adding a new entry point, update `knip.json` or knip will report it as unused.

`jscpd` scans `apps/web/src` and `packages/hax-design/src` with a 50-token, 5-line minimum. The configured threshold is 5%.

`scripts/scan-tech-debt.sh` scans source comments and writes `tech-debt-report.json`. CI treats findings as informational rather than a hard failure.

## Documentation generation

`pnpm generate:docs` runs `scripts/generate-docs.js`:

1. Regenerates `apps/web/openapi.json` with `pnpm --filter web generate:openapi`.
2. Writes `docs/api.md` from the OpenAPI document.
3. Writes `docs/architecture.mmd` and `docs/architecture.md`.
4. Writes `docs/project-structure.md`.

Never edit those outputs by hand. Change the generator or the source schemas.

`pnpm generate:openui-signatures` regenerates `packages/pi-protocol/src/openui-signatures.ts` from the hax-design OpenUI library. CI runs the generator with `-- --check` to catch drift.

## Build and bundle analysis

```zsh
pnpm build
pnpm --filter web build
```

The web build writes `apps/web/bundle-report/stats.html` through `rollup-plugin-visualizer`. Open it after a build to inspect bundle composition. The Cloudflare build uses `pnpm --filter web build:cloudflare`, which enables the Cloudflare Vite plugin and worker-global-scope shims.

## Test and QA tooling

- Vitest for unit and integration tests; see [Testing](how-to-contribute--testing).
- Playwright for browser flows, with a dev server started by the config.
- `.github/workflows/qa.yml` runs a manual QA automation job with the Droid CLI and ImageMagick installed.
- `.factory/skills/qa/` contains the QA skill configuration when present.

## CI and release tooling

| Workflow | Tooling |
| --- | --- |
| `.github/workflows/ci.yml` | Lint and format checks, retired-config guard, typecheck, syncpack, tests, build, knip, jscpd, tech-debt, AGENTS validation, E2E smoke, release gate |
| `.circleci/config.yml` | Mirrors the GitHub gates and adds `deploy-readiness` plus an approval-gated production redeploy |
| `.github/workflows/e2e.yml` | Full Playwright suite on schedule or `e2e:full` label |
| `.github/workflows/cloudflare.yml` | Wrangler build and deploy; preview isolation checks |
| `.github/workflows/neon_workflow.yml` | Neon branch create/diff/delete per PR |
| `.github/workflows/release.yml` | Tag release checks |
| `.github/workflows/qa.yml` | Manual QA automation |

CI runs on Blacksmith runners. Node comes from `.nvmrc` (`24.22.2`); pnpm comes from the pinned package manager field.

### CircleCI lane

`.circleci/config.yml` mirrors the GitHub Actions gate list so a branch can be validated in either system. It runs `lint` (which includes `pnpm exec vp check --no-fmt`, `pnpm exec vp fmt --check`, `pnpm guard:no-eslint-prettier`, the OpenUI signature check, and the OpenAPI drift check), `typecheck`, `syncpack`, `knip`, `jscpd`, `tech-debt`, `test`, `build`, `validate-agents-md`, and `deploy-readiness`.

On `main`, an `approval` job holds the production path before `deploy-production` runs, so the CircleCI redeploy cannot race the GitHub Actions deploy on push. `deploy-production` records a CircleCI deployment through `circleci run release` for tracking and rollback.

CircleCI uses the `cimg/node:24.22.2` image and installs pnpm by hand at the pinned version. There are no orbs: corepack and the node orb conflict with pnpm 11. `.circleci/info.yml` and `.circleci/rollback.yml` support the pipeline.

## Dependency governance

`pnpm-workspace.yaml` holds:

- Security floors and compatibility overrides with a reason and review date.
- `minimumReleaseAgeExclude` for trusted publishers whose releases would otherwise fail the 24-hour freshness guard.
- `allowBuilds` for packages that need install scripts.

`pnpm syncpack` checks direct dependency versions across manifests. Dependabot opens grouped update PRs. Do not remove an override without re-resolving the lockfile and testing the affected path.

`.syncpackrc` also carries an `isBanned` group for the retired ESLint/Prettier packages, so syncpack fails if one is reintroduced.

## Related pages

- [Development workflow](how-to-contribute--development-workflow)
- [Testing](how-to-contribute--testing)
- [Deployment](deployment)
- [Dependencies reference](reference--dependencies)
