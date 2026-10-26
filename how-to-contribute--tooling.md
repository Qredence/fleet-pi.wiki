# Tooling

Fleet Pi uses pnpm workspaces, Turborepo, TypeScript, ESLint, Prettier, Husky, and a set of repository-specific scripts. CI runs the same commands contributors run locally.

## Package and task management

- **pnpm 11.1.3** is pinned in `package.json#packageManager`. Use Corepack.
- **Turborepo** orchestrates `build`, `lint`, `format`, `typecheck`, `test`, `e2e`, and `dev` across the three workspaces.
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

`pnpm typecheck` runs `tsc --noEmit` in each workspace. TypeScript 6 is the current compiler. The web app uses path aliases (`@/lib/...`) resolved by the Vite tsconfig-paths setting and by Vitest.

Protocol types are the source of truth for wire shapes. Do not duplicate them in app code.

## Linting and formatting

- **ESLint 10** with `typescript-eslint`. The root `eslint.config.js` composes the web and hax-design configs and disables type-aware linting for `.pi/extensions` and `functions`.
- `.pi/extensions/vendor/**` is ignored by the root config.
- **Prettier 3** with the Tailwind plugin. `.prettierignore` excludes generated files such as `routeTree.gen.ts`.
- **Husky + lint-staged** runs Prettier and `eslint --fix` on staged files. The hook lives at `.husky/pre-commit`.

```zsh
pnpm lint
pnpm format
```

Do not bypass the hook with `--no-verify`. Fix the lint error or adjust the config with a reason.

## Repository quality scripts

| Command | What it checks |
| --- | --- |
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
| `.github/workflows/ci.yml` | Lint, typecheck, syncpack, tests, build, knip, jscpd, tech-debt, AGENTS validation, E2E smoke, release gate |
| `.github/workflows/e2e.yml` | Full Playwright suite on schedule or `e2e:full` label |
| `.github/workflows/cloudflare.yml` | Wrangler build and deploy; preview isolation checks |
| `.github/workflows/neon_workflow.yml` | Neon branch create/diff/delete per PR |
| `.github/workflows/release.yml` | Tag release checks |
| `.github/workflows/qa.yml` | Manual QA automation |

CI runs on Blacksmith runners. Node comes from `.nvmrc`; pnpm comes from the pinned package manager field.

## Dependency governance

`pnpm-workspace.yaml` holds:

- Security floors and compatibility overrides with a reason and review date.
- `minimumReleaseAgeExclude` for trusted publishers whose releases would otherwise fail the 24-hour freshness guard.
- `allowBuilds` for packages that need install scripts.

`pnpm syncpack` checks direct dependency versions across manifests. Dependabot opens grouped update PRs. Do not remove an override without re-resolving the lockfile and testing the affected path.

## Related pages

- [Development workflow](how-to-contribute--development-workflow)
- [Testing](how-to-contribute--testing)
- [Deployment](deployment)
- [Dependencies reference](reference--dependencies)
