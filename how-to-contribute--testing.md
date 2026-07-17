# Testing

## Test framework

Fleet Pi uses Vitest for unit tests. Tests are colocated with source files (`.test.ts` or `.spec.ts`) or in `__tests__/` directories.

## Running tests

```zsh
pnpm test                    # All tests
pnpm --filter web test       # Web app tests only
pnpm e2e                     # End-to-end tests
```

## Test patterns

- Unit tests cover server logic (Pi runtime, plan mode, workspace operations, session management, auth).
- React component testing is minimal -- the project focuses on server-side logic.
- E2E tests use Playwright. Use `testInfo.outputPath()` for screenshots and artifacts.

## Coverage

Test files account for roughly 13,584 lines of TypeScript out of roughly 65,625 total TS/TSX source lines.
