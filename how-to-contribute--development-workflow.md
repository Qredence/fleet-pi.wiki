# Development workflow

The loop is: branch from `main`, run the smallest relevant validation, open a pull request, let CI cover the full matrix, then merge and deploy from `main`.

## 1. Prepare the workspace

```zsh
corepack enable
pnpm install
cp .env.example .env
pnpm dev
```

`pnpm dev` runs Turbo's dev task for the `web` workspace and starts Vite on port 3000. The app loads `.env` and `.env.local` from the repository root. `.env.local` wins.

Node is pinned by `.nvmrc` at `24.22.2`; pnpm is pinned in `package.json#packageManager` at 11.1.3. Do not create a nested lockfile.

## 2. Branch and scope the change

Create a branch from `main` with a descriptive name. Keep the change focused. If the work spans UI, protocol, and server layers, split it into commits that keep each layer coherent:

1. Protocol type and schema.
2. Server/runtime behavior.
3. UI consumption.
4. Tests and docs.

This is not a hard rule, but it makes review and rollback easier.

## 3. Implement in the right layer

| Change | Location |
| --- | --- |
| Shared wire type or schema | `packages/pi-protocol/src/` |
| React component or design token | `packages/hax-design/src/` |
| Chat turn or Pi runtime | `apps/web/src/lib/pi/` |
| Database, mirror, or projection | `apps/web/src/lib/db/` |
| Auth or ownership | `apps/web/src/lib/auth/` |
| Sandbox adapter | `apps/web/src/lib/daytona/` |
| Workspace contract or file APIs | `apps/web/src/lib/workspace/` |
| Route adapter | `apps/web/src/routes/` |

Routes authenticate, parse, and pipe. They do not own business logic. Server code never imports `agent-elements` or `openui` components.

## 4. Validate locally

Run the focused checks first:

```zsh
pnpm --filter web test
pnpm --filter @workspace/hax-design test
pnpm --filter @workspace/pi-protocol test
```

Then the repository checks:

```zsh
pnpm lint
pnpm format:check
pnpm typecheck
pnpm validate-agents-md
```

`pnpm lint` runs `vp check --no-fmt` (Oxlint through Vite+) and `pnpm format:check` runs `vp fmt --check` (Oxfmt). Use `pnpm format` to apply Oxfmt instead of checking it. Both are configured in the `fmt` and `lint` blocks of the root `vite.config.ts`; do not add separate ESLint or Prettier configs.

For protocol or docs changes:

```zsh
pnpm generate:docs
pnpm generate:openui-signatures
```

For deployment changes:

```zsh
pnpm build:cloudflare
pnpm verify-deployment-readiness
```

`pnpm validate-agents-md` executes the backticked `pnpm` commands in `AGENTS.md`, so add only commands that are safe to run in CI.

`pnpm guard:no-eslint-prettier` fails if an `eslint.config.*`, `.eslintrc*`, `.eslintignore`, `.prettierrc*`, or `.prettierignore` file reappears anywhere in the tree. The Oxc toolchain replaced both tools, so a reintroduced config is a regression rather than a local preference.

## 5. Commit

The Husky pre-commit hook at `.husky/pre-commit` runs `pnpm exec lint-staged`. lint-staged applies `vp fmt` to staged `ts`, `tsx`, `js`, `jsx`, `json`, `css`, and `md` files and `vp lint --fix` to staged source files in `apps/web`, `packages/hax-design`, `packages/pi-protocol`, and `.pi/extensions`. Fix the resulting errors; do not bypass the hook.

`git config core.hooksPath` must point at `.husky`. If hooks do not run, check that setting before committing.

Keep commit messages specific. The repository uses conventional prefixes such as `feat(web)`, `fix(hax-design)`, `chore(deps)`, and `docs`.

## 6. Open the pull request

A good description covers:

- The user-facing change.
- The reason for it.
- The validation you ran.
- Security or deployment implications.
- Follow-up work that is intentionally excluded.

CI runs on pull requests and on pushes to `main`:

```mermaid
graph TD
    Setup[setup] --> Lint[lint]
    Setup --> Typecheck[typecheck]
    Setup --> Syncpack[syncpack]
    Lint --> Test[test]
    Typecheck --> Test
    Lint --> Build[build]
    Typecheck --> Build
    Setup --> Knip[knip]
    Setup --> Jscpd[jscpd]
    Setup --> TechDebt[tech-debt]
    Setup --> Agents[agents-md-validation]
    Build --> E2ESmoke[e2e-smoke]
    Build --> Gate[cloudflare-release-gate]
```

The full E2E suite runs separately in `.github/workflows/e2e.yml` on a schedule, on manual dispatch, or on PRs labeled `e2e:full`.

`.circleci/config.yml` mirrors the same gate list on a separate pipeline. Its `lint` job covers Oxlint, the Oxfmt check, the retired-config guard, and the generated-file drift checks; `deploy-readiness` proves the Worker builds and deployment readiness holds. A production redeploy on `main` sits behind an `approval` job.

## 7. Merge and deploy

Merges to `main` trigger `.github/workflows/cloudflare.yml`, which deploys the `fleet-pi-web` Worker. Production secrets are managed with `wrangler secret`; preview deployments use allowlisted, branch-scoped secrets.

Release tags matching `v*` trigger `.github/workflows/release.yml`. Follow the release gate in `docs/runbooks/deployment-release-gate.md` before promoting a hosted change.

## Working with generated files

- `apps/web/src/routeTree.gen.ts` is generated by the TanStack router plugin. Never edit it.
- `docs/api.md`, `docs/architecture.md`, and `docs/project-structure.md` are generated by `scripts/generate-docs.js`.
- `packages/pi-protocol/src/openui-signatures.ts` is generated by the hax-design script.
- If generated output changes, commit the source and the regenerated output together.

## Working with agent-workspace

- `agent-workspace/memory/project/` holds canonical project memory.
- `agent-workspace/plans/` holds plan artifacts.
- `agent-workspace/pi/` holds workspace-installed Pi resources.
- `agent-workspace/indexes/` is projection data and may be regenerated.
- `agent-workspace/scratch/` is temporary and should not hold durable decisions.

Do not edit the plan file while executing an attached plan; finish its todos instead.

## Related pages

- [Contributing](how-to-contribute)
- [Testing](how-to-contribute--testing)
- [Debugging](how-to-contribute--debugging)
- [Tooling](how-to-contribute--tooling)
- [Deployment](deployment)
