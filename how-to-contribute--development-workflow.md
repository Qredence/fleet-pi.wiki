# Development workflow

## Branch, code, test, PR, merge

The standard contribution flow matches typical GitHub workflows:

1. Create a branch from `main` for your change.
2. Make focused, reviewable commits.
3. Run the smallest relevant validation lane: `pnpm lint`, `pnpm typecheck`, `pnpm --filter web test`, `pnpm validate-agents-md`.
4. Push and open a pull request. Explain the user-facing change and the reasoning behind it.
5. Address review feedback.
6. Merge once CI passes.

## Validation

Run these before pushing:

```zsh
pnpm lint
pnpm typecheck
pnpm test
pnpm build
```

Additional checks: `pnpm e2e`, `pnpm syncpack`, `pnpm generate:docs`, `pnpm knip`.

## Pre-commit hooks

Husky + lint-staged runs Prettier and ESLint before every commit. Staged files are automatically formatted. Commits are blocked if ESLint reports errors that cannot be auto-fixed.
