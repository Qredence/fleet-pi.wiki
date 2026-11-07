# Contributing

Fleet Pi is a pnpm monorepo with a production web app, two shared packages, a Pi extension layer, and a durable agent workspace. Contributions should keep those layers separable, keep hosted behavior fail-closed, and leave the repository easy to review.

## Before you start

- Open an issue or discussion before a large change. Small fixes can go straight to a pull request.
- Keep each pull request focused on one problem.
- Do not commit `.env` files, `.fleet/` session data, local `agent-workspace/scratch/` output, or local Pi package installs under `.pi/npm/`.
- Treat changes under `agent-workspace/` as reviewable product data. Update the narrowest canonical file instead of adding ad hoc notes.

## Pick up work

1. Confirm the change is in scope for the current milestone or issue.
2. Read `AGENTS.md` for repository rules and `CONTEXT.md` for vocabulary.
3. Find the owning layer: UI in `packages/hax-design`, protocol in `packages/pi-protocol`, server behavior in `apps/web/src/lib`, routes as adapters.
4. Decide the validation lane before writing code. Most changes need lint, typecheck, and a focused test; hosted or protocol changes need more.

## Definition of done

A change is done when:

- The behavior is implemented in the correct layer, not patched at a route or component boundary.
- Types and Zod schemas agree for any wire change.
- The narrowest relevant test passes, and the full affected workspace test suite passes.
- Hosted behavior is explicit: auth, ownership, RLS, Daytona BYOK, and org-key scrubbing still hold.
- Docs are updated when setup, public behavior, or architecture changes.
- Generated files are regenerated from their sources rather than hand-edited.
- `pnpm format:check`, `pnpm lint`, and `pnpm guard:no-eslint-prettier` pass. Do not add an ESLint or Prettier config; Oxlint and Oxfmt are configured in the root `vite.config.ts`.
- The pre-commit hook passes without `--no-verify`.

## Pull request process

1. Branch from `main`.
2. Make the change with tests.
3. Run the validation lane locally.
4. Push and open a pull request that explains the user-facing change and the reasoning.
5. Link the issue or discussion when one exists.
6. Call out follow-up work that is intentionally out of scope.

Reviewers look for layer boundaries, security regressions, missing tests, stale generated files, and documentation drift. A pull request that changes protocol fields, provider registration, auth, or the workspace contract needs a careful review of the corresponding system page and ADRs.

## Validation lanes

Start with the smallest lane that covers the change:

```zsh
pnpm lint
pnpm format:check
pnpm typecheck
pnpm --filter web test
pnpm validate-agents-md
```

Add these when relevant:

```zsh
pnpm build
pnpm e2e
pnpm syncpack
pnpm knip
pnpm jscpd
pnpm tech-debt
pnpm generate:docs
pnpm generate:openui-signatures
```

CI runs the full set in `.github/workflows/ci.yml`. The Cloudflare release gate additionally builds the Worker and runs `pnpm verify-deployment-readiness`. `.circleci/config.yml` mirrors the same gates on a separate pipeline.

## Review expectations

- **UI changes:** check the 960px breakpoint, Quiet Chrome tokens, reduced motion, focus rings, and that no component was added under `apps/web/src/components/`.
- **Server changes:** check auth gates, ownership checks, RLS, request-scoped resources, and bounded runtime state.
- **Protocol changes:** update TypeScript and Zod together, add a reducer or route test, and regenerate OpenAPI/docs.
- **Workspace changes:** preserve the never-overwrite seeding rule and keep projection data non-canonical.
- **Provider changes:** use Pi's registry and the provider catalog; do not hard-code a model list in the UI.
- **Documentation changes:** use full repository paths in code spans and link to the relevant system or feature page.

## Where to ask

- Runtime and Pi behavior: read [Pi integration](apps--web--pi-integration) and [Chat runtime](systems--chat-runtime).
- Hosted behavior: read [Durable hosting](apps--web--durable-hosting) and [Durable agent runtime](systems--durable-agent-runtime).
- Data and auth: read [Auth and tenancy](systems--auth-and-tenancy) and [Security](security).
- UI conventions: read [hax-design](packages--hax-design), `DESIGN.md`, and `packages/hax-design/ARCHITECTURE.md`.

## Related pages

- [Development workflow](how-to-contribute--development-workflow)
- [Testing](how-to-contribute--testing)
- [Debugging](how-to-contribute--debugging)
- [Patterns and conventions](how-to-contribute--patterns-and-conventions)
- [Tooling](how-to-contribute--tooling)
