# Development workflow

This page follows a change from branch to merge: local loop, pre-commit hook, generated-file rules, environment precedence, and the CI pipeline that decides whether a pull request lands.

## Purpose

The repository runs one package manager, one formatter, one linter, and one test stack. If you stay inside those, the local loop and CI agree. Most workflow surprises come from three places: the pre-commit hook not being registered, editing a generated file, or expecting `.env` to win over `.env.local`.

## The cycle

```mermaid
graph LR
    Branch["git checkout -b"] --> Code["Edit apps/ or packages/"]
    Code --> Dev["pnpm dev :3000"]
    Dev --> Check["typecheck + lint + test"]
    Check --> Commit["git commit"]
    Commit --> Hook["Husky pre-commit"]
    Hook --> Push["git push"]
    Push --> CI["CI: lint, typecheck, test, build, knip, jscpd"]
    CI --> Review["Review"]
    Review --> Merge["Merge to main"]
```

## Branching and the local loop

```zsh
git checkout -b fix-session-hydration-on-reload
pnpm install
cp .env.example .env
pnpm dev
```

`pnpm dev` is `turbo dev --filter=web`, which starts `vite dev --port 3000` in `apps/web`. Open `http://localhost:3000`. Hot module replacement is Vite's; you do not restart for ordinary edits.

`apps/web/vite.config.ts` deliberately ignores `.env` and `.env.local` in the file watcher. Settings → Providers writes `.env.local` at runtime, and restarting mid-POST aborts the browser fetch even when the credential saved. The in-memory `process.env` is updated by `updateEnvVars`, so nothing needs a restart.

Runtime state lives in `.fleet/` (sessions, local auth SQLite) and is gitignored. A warm Pi runtime stays cached between turns; `FLEET_PI_RUNTIME_TTL_MS` controls for how long (default 600000, see `apps/web/src/lib/pi/server-runtime.ts`).

## Pre-commit hook

`.husky/pre-commit` runs one command: `pnpm exec lint-staged`. The `lint-staged` block in the root `package.json` then applies four rules:

| Staged files | Command |
| --- | --- |
| `*.{ts,tsx,js,jsx,json,css,md}` | `vp fmt --no-error-on-unmatched-pattern` |
| `apps/web/**/*.{ts,tsx,js,jsx}` | `pnpm --filter web exec vp lint --fix` |
| `packages/hax-design/**/*.{ts,tsx,js,jsx}` | `pnpm --filter @workspace/hax-design exec vp lint --fix` |
| `packages/pi-protocol/**/*.{ts,tsx,js,jsx}` | `pnpm --filter @workspace/pi-protocol exec vp lint --fix --no-error-on-unmatched-pattern` |
| `.pi/extensions/**/*.ts` | `vp lint --fix .pi/extensions` |

Formatting runs once over the whole staged set; lint runs per workspace so each package resolves its own `tsconfig`. A commit is blocked when Oxlint reports an error it cannot auto-fix.

`git config core.hooksPath` must point at `.husky`. `pnpm install` triggers the root `prepare` script (`husky`), and `.agents/setup` sets the config explicitly. If hooks never run, check it:

```zsh
git config --get core.hooksPath   # expect: .husky
```

Do not bypass the hook with `--no-verify`. Fix the finding.

## Environment precedence

`apps/web/vite.config.ts` loads repo-root env files for server-side routes:

1. `.env` with `override: false`
2. `.env.local` with `override: true` (so `.env.local` wins)

`envDir` is set to the monorepo root, so `VITE_`-prefixed client variables also come from there rather than `apps/web`. One escape hatch exists: when `FLEET_PI_VALIDATION_PRESERVE_ENV=1`, `.env.local` does not override process env, which lets validation launches pin auth or mirror variables to empty.

`FLEET_PI_REPO_ROOT` is set to the repo root by the Vite config when unset. Server code resolves the project root through `getDefaultProjectRoot()` in `apps/web/src/lib/app-runtime.ts`, which prefers `FLEET_PI_REPO_ROOT` and otherwise calls `findRepoRoot` looking for `pnpm-workspace.yaml`.

## Generated files

These are outputs. Do not edit them by hand; change the generator or its inputs and re-run the command.

| Generated file | Regenerate with | Source |
| --- | --- | --- |
| `apps/web/src/routeTree.gen.ts` | automatic on `pnpm dev` / `pnpm build` | files under `apps/web/src/routes/` |
| `apps/web/openapi.json` | `pnpm generate:openapi` | Zod schemas in `packages/pi-protocol/src/schemas/` and `apps/web/scripts/generate-openapi.ts` |
| `packages/pi-protocol/src/openui-signatures.ts` | `pnpm generate:openui-signatures` | `packages/hax-design/scripts/generate-openui-signatures.ts` |
| `docs/api.md` | `pnpm generate:docs` | `apps/web/openapi.json` |
| `docs/architecture.md` | `pnpm generate:docs` | `scripts/generate-docs.js` |
| `docs/architecture.mmd` | `pnpm generate:docs` | `scripts/generate-docs.js` |
| `docs/project-structure.md` | `pnpm generate:docs` | `scripts/generate-docs.js` |

`routeTree.gen.ts` and `openui-signatures.ts` are also in the `fmt` and `lint` ignore lists in the root `vite.config.ts`, so formatting churn cannot make a generated file disagree with its generator.

CI checks two of these for drift rather than regenerating them: `pnpm generate:openapi -- --check` and `pnpm generate:openui-signatures -- --check`. Both print a line diff and exit non-zero when the committed artifact is stale.

## PR pipeline

```mermaid
graph TD
    PR["Pull request"] --> Setup["setup: pnpm install --frozen-lockfile"]
    Setup --> Lint["lint: vp check, vp fmt --check, guards, drift checks"]
    Setup --> TC["typecheck: turbo typecheck"]
    Setup --> SP["syncpack"]
    Setup --> Knip["knip"]
    Setup --> Jscpd["jscpd"]
    Setup --> Debt["tech-debt (advisory)"]
    Lint --> Test["test: pnpm --filter web test"]
    TC --> Test
    Lint --> Build["build: turbo build"]
    TC --> Build
    Test --> AMV["agents-md-validation"]
    Lint --> E2E["e2e-smoke: smoke.e2e.ts"]
    TC --> E2E
    Lint --> CF["cloudflare-release-gate"]
    TC --> CF
```

Jobs come from `.github/workflows/ci.yml`. Two more sit alongside it: `.github/workflows/e2e.yml` runs the full Playwright suite on a schedule, on manual dispatch, or on a PR labeled `e2e:full`; `.github/workflows/cloudflare.yml` deploys a preview Worker for PRs labeled `cloudflare-preview`. CircleCI (`.circleci/config.yml`) runs a parallel gate set plus the approval-free `deploy-production` job on `main` only, gated by `deploy-readiness`.

Locally, `pnpm lint` is `vp check --no-fmt`, identical to the CI `lint` step. That is intentional: an earlier `turbo lint` spelling never saw `scripts/`, `vite.config.ts`, or root `.mjs` files, so a contributor could pass locally and fail CI. See `agent-workspace/memory/project/known-issues.md`.

## Review expectations

- One concern per PR; split a refactor away from a behavior change.
- Explain the user-facing effect, not just the mechanics.
- Generated artifacts belong in the same commit as the source change that produced them; a stale `openapi.json` fails CI.
- New Worker code must not import from `.pi/`. Helpers belong under `apps/web/src/lib/pi/`; existing exceptions are tracked in `agent-workspace/memory/project/known-issues.md` and guarded by a bundle test.
- Changes to `apps/web/src/lib/auth/`, `apps/web/src/lib/deployment/trust-zone.ts`, `apps/web/src/lib/pi/runtime/session-factory.ts`, and `.github/` are security-sensitive even though one owner reviews everything. Say explicitly what you verified.
- When a change alters a deploy contract, update `docs/wiki/deployment.md` and re-run `pnpm verify-deployment-readiness`.

## Common tasks

| Task | Command |
| --- | --- |
| Add a route or page | Create a file under `apps/web/src/routes/`; `routeTree.gen.ts` regenerates |
| Add a UI component | `pnpm dlx shadcn@latest add <name> -c packages/hax-design`, then compose from a route |
| Change the wire contract | Edit `packages/pi-protocol/src/chat-protocol.ts` and `chat-protocol.zod.ts`, then `pnpm generate:openapi` |
| Add a migration | New module under `apps/web/src/lib/db/`, register in `chat-migrations.ts`, then `pnpm chat:migrate` |
| Refresh dependencies | `pnpm install`, then `pnpm syncpack` (and `pnpm syncpack:fix` if it reports drift) |
| Bypass a stale Turborepo cache | `pnpm typecheck -- --force`, or delete `.turbo/` |

## Key source files

| File | Role |
| --- | --- |
| `package.json` | Root scripts, `lint-staged` block, `packageManager` pin |
| `turbo.json` | Task graph, `e2e` depends on `^build`, `dev` is uncached |
| `vite.config.ts` | Root `fmt` and `lint` policy for `vp` |
| `apps/web/vite.config.ts` | App bundler config, env loading, `FLEET_PI_REPO_ROOT` |
| `.husky/pre-commit` | Single `lint-staged` invocation |
| `.github/workflows/ci.yml` | Pull-request and `main` gate set |
| `scripts/validate-agents-md.js` | Verifies documented commands exist and run |

Related: [Testing](how-to-contribute--testing) · [Tooling](how-to-contribute--tooling) · [Patterns and conventions](how-to-contribute--patterns-and-conventions) · [Getting started](overview--getting-started) · [Deployment](deployment)
