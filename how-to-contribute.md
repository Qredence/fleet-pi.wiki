# How to contribute

Fleet Pi is a single-maintainer repository with heavy automation in place of review redundancy. This page covers how work is picked up, what to clear before you write code, the validation ladder, and what a pull request has to satisfy.

## Purpose

A change is welcome when it is focused, reviewable, and passes the same gates a maintainer runs locally. The constraints below exist because most of this codebase is either security-sensitive (auth, ownership, row-level security) or generated from a source of truth (OpenAPI, route tree, docs). Agreeing on scope first is cheaper than discovering the constraint in review.

## Work pickup

- Start from an open issue or discussion on `https://github.com/Qredence/fleet-pi`. Comment before starting so two people do not build the same thing.
- Small fixes (typos, a single broken assertion, a dependency bump that already passed CI) can go straight to a pull request.
- Anything that changes a contract, a data store, a Worker route, or an environment variable needs an issue first. The relevant background lives in `docs/adr/` and `docs/wiki/`.
- Refactors with no behavior change are cheapest when they touch one subsystem. Cross-subsystem refactors tend to stall because they conflict with everything else in flight.
- Agent-authored work is normal here: commits carry `Amp`, `Cursor Agent`, and `copilot-swe-agent[bot]` authors alongside human ones. The review bar does not change.

## Before you start

| Rule | Why |
| --- | --- |
| Open an issue for large or contract-changing work | Direction is cheaper to fix in prose than in a diff |
| Keep pull requests focused on one concern | A 40-file PR in a one-maintainer repo gets reviewed last |
| Never commit secrets, `.env`, or `.env.local` | `.gitignore` covers them; a committed key cannot be un-leaked |
| Never commit `.fleet/` session data | Local Better Auth SQLite and Pi sessions are machine state |
| Never commit `.pi/settings.json` model defaults | `defaultProvider`, `defaultModel`, and `enabledModels` are per-user choices; `apps/web/src/lib/pi/__tests__/resource-expectations.test.ts` fails if the file is tracked with them |
| Never hand-edit generated files | Fix the generator or its inputs; see [Development workflow](how-to-contribute--development-workflow) |
| Do not add a second lockfile | CI installs with `--frozen-lockfile` against the root `pnpm-lock.yaml` |
| Do not add `.prettierrc` or `eslint.config.*` | `pnpm guard:no-eslint-prettier` fails the `lint` job |

`agent-workspace/` is the exception that needs care rather than avoidance: it is agent-facing durable state and belongs in Git. Update the narrowest canonical file there instead of adding ad-hoc notes. See `docs/agent-workspace.md`.

## Validation ladder

Run the smallest lane that covers your change, and widen it as the blast radius grows.

| Tier | Command | When |
| --- | --- | --- |
| 1 | `pnpm typecheck` | Every change with TypeScript edits |
| 1 | `pnpm lint` | Every change (same `vp check --no-fmt` CI runs) |
| 1 | `pnpm --filter web test` | Any change under `apps/web/src` |
| 1 | `pnpm validate-agents-md` | Any edit to `AGENTS.md` |
| 2 | `pnpm test` | Changes spanning workspaces |
| 2 | `pnpm format:check` | If you did not run `pnpm format` |
| 2 | `pnpm syncpack` | After adding, removing, or bumping a dependency |
| 3 | `pnpm build` | Route, bundling, or Worker-entry changes |
| 3 | `pnpm e2e` | User-visible chat, settings, workspace, or panel behavior |
| 3 | `pnpm generate:docs` | After changing the docs generator or its sources |
| 3 | `pnpm generate:openapi` | After changing `packages/pi-protocol` schemas or route contracts |
| 4 | `pnpm verify-deployment-readiness` | Before promoting a Worker build |

`pnpm validate-agents-md` deserves its own note. It parses every backticked `pnpm` command in `AGENTS.md`, checks that the script exists in the root `package.json`, and executes the ones that are safe to run. That is why `AGENTS.md` commands must stay real: adding a plausible-looking command that does not exist fails the `agents-md-validation` CI job. If you edit `AGENTS.md`, run it locally.

## Pull request expectations

1. Branch from `main` and keep the branch rebased while it is open.
2. Describe the user-facing change, the reasoning, and anything you deliberately left out.
3. Link the issue or discussion.
4. Call out follow-up work instead of smuggling it into the same PR.
5. Update docs when setup, workflows, or public behavior changes. `docs/` is human-facing; `agent-workspace/` is agent-facing.
6. Respond to review, and resolve threads once addressed.

The pipeline itself is described in [Development workflow](how-to-contribute--development-workflow). Coding rules that review will hold you to are in [Patterns and conventions](how-to-contribute--patterns-and-conventions).

## Definition of done

A pull request is mergeable when all of the following are true:

```mermaid
graph TD
    A["Typecheck passes"] --> E["Mergeable"]
    B["Lint and format pass"] --> E
    C["Relevant tests pass"] --> E
    D["No new unused exports (knip)"] --> E
    F["No ESLint/Prettier config added"] --> E
    G["Generated artifacts regenerated"] --> E
    H["Docs updated for behavior changes"] --> E
```

In CI terms that means: `lint`, `typecheck`, `syncpack`, `test`, `build`, `knip`, `jscpd`, `tech-debt` (advisory), `agents-md-validation`, `e2e-smoke`, and `cloudflare-release-gate` in `.github/workflows/ci.yml`, plus the CircleCI `deploy-readiness` gate that owns production deploys. Adding the `e2e:full` label runs the complete Playwright suite; the `cloudflare-preview` label deploys a preview Worker.

## Pages in this section

| Page | Covers |
| --- | --- |
| [Development workflow](how-to-contribute--development-workflow) | Branch to merge, hooks, env precedence, generated files |
| [Testing](how-to-contribute--testing) | Vitest, Workers suites, Playwright, fixtures, adding a route test |
| [Debugging](how-to-contribute--debugging) | Symptom to cause to check, logs, health probes, runbooks |
| [Patterns and conventions](how-to-contribute--patterns-and-conventions) | Package boundaries, naming, errors, database and workspace rules |
| [Tooling](how-to-contribute--tooling) | Turborepo, Vite+, Oxlint/Oxfmt, generators, migrations, scripts |

## Related pages

- [Getting started](overview--getting-started) for install, provider setup, and first-run checks.
- [Architecture](overview--architecture) for where a change lands in the system.
- [Deployment](deployment) for the production gate and environment contract.
- [Security](security) for the trust-zone and secrets model that constrains auth changes.
