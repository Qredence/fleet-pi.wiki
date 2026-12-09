# Fun facts

Small things worth knowing about this codebase that do not fit elsewhere.

## The first commit already had an ESLint config, a Prettier config, and an empty UI package

`8c573595` on 2026-04-25 shipped `apps/web/eslint.config.js`, `.prettierrc`, `.prettierignore`, and a `packages/ui/` with little more than `.gitkeep` files and a `button.tsx`. Seven months later, a guard script (`scripts/guard-no-eslint-prettier.mjs`) fails CI if any of those ESLint and Prettier files come back. The repo spent its life escaping the scaffolding it started with.

## The test-to-code ratio is unusually high

38,366 test lines against 70,060 non-test lines, about 55%. That is not because the product is small. `apps/web/src/lib/db/__tests__/` alone is a small library: ownership, RLS, migrations, tombstones, and recovery each have their own suite. The ratio reflects a decision to test tenancy boundaries rather than to chase coverage.

## There is exactly one TODO in the shipped source

`rg` over `apps` and `packages` finds one marker, and it is a deliberate note in `apps/web/src/lib/pi/__tests__/chat-event-contract.test.ts:12`: `TODO(PR 3: ...)` explaining that some event sequences pin today's behavior. The repo runs `pnpm tech-debt` (`scripts/scan-tech-debt.sh`) in lint, so the near-zero count is a policy outcome, not luck.

## The longest file is an OpenAPI generator

`apps/web/scripts/generate-openapi.ts` is 1,192 lines, longer than any runtime module. The largest runtime file, `apps/web/src/lib/pi/durable/hosted-harness.ts`, is 988 lines. Documentation tooling is the biggest single source file in the repo.

## Nine months of tags, then silence

Ten tags between 2026-04-29 and 2026-07-30, then none through December despite a Workers cutover, a Durable Object runtime, and a seed template. Releases moved to CircleCI deploy records (`deploy-production` on `main` after the readiness gate) rather than git tags. If you are looking for a version number after `v0.5.7`, look in CircleCI, not in `refs/tags`.

## A month with zero commits

September 2026 has no commits. August has 37, October has 116. The gap sits directly before the Cloudflare cutover, which suggests a planning pause rather than abandonment. Nothing in the repository records what happened.

## The most pinned dependency family is Pi

Four `@earendil-works/*` packages are pinned to exact versions (`@earendil-works/chord` 1.2.0, `@earendil-works/pi-durable` 1.2.0, plus `typebox` 1.4.8 which Pi's tool schemas depend on), while most other dependencies float. `opossum`, the circuit breaker, has been a dependency since 2026-04-29, the day of the first tag.

## The workspace has a policy about self-improvement

`templates/agent-workspace/system/self-improvement-policy.md` is four paragraphs long and asks every proposed change to answer four questions: what triggered it, what changed, how future sessions benefit, and how it can be checked. It is the closest thing in the repo to a constitution for the agent, and it is nine lines of Markdown in a seed template.

## Longest plausible path

`packages/hax-design/src/components/fleet-pi/pi/config-panel/sections/__tests__/sandbox-runtime-status.test.ts` is 109 characters. The settings panel nests six directories below the package root, which is the deepest import path in the monorepo.

Related: [Lore](lore) · [By the numbers](by-the-numbers) · [Cleanup opportunities](cleanup-opportunities)
