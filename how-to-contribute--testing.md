# Testing

Fleet Pi uses Vitest for unit and integration tests, a separate Vitest Workers project for Durable Object behavior, and Playwright for browser flows. Most tests live next to the code they cover under `__tests__/`.

## Test layers

| Layer | Runner | Config | Scope |
| --- | --- | --- | --- |
| Web unit/integration | Vitest (Node) | `apps/web/vitest.config.ts` | `src/**/*.{test,spec}.ts(x)` except Workers tests |
| Durable Object | Vitest + Cloudflare plugin | `apps/web/vitest.workers.config.ts` | `src/**/*.workers.test.ts` |
| hax-design | Vitest | `packages/hax-design/vitest.config.ts` | Components and message factories |
| pi-protocol | Vitest | `packages/pi-protocol/vitest.config.ts` | Schemas, catalogs, model patterns |
| End-to-end | Playwright | `apps/web/playwright.config.ts` | `apps/web/e2e/*.e2e.ts` |

The web workspace's `test` script runs both Vitest projects:

```zsh
pnpm --filter web test
```

From the root, `pnpm test` runs the Turbo test task across workspaces.

## Commands

| Command | Purpose |
| --- | --- |
| `pnpm test` | All workspace unit tests |
| `pnpm --filter web test` | Web Node tests plus Workers tests |
| `pnpm --filter web test:watch` | Vitest watch mode |
| `pnpm --filter web test:coverage` | Coverage report |
| `pnpm --filter @workspace/hax-design test` | UI package tests |
| `pnpm --filter @workspace/pi-protocol test` | Protocol tests |
| `pnpm e2e` | Full Playwright suite |
| `pnpm --filter web exec playwright test --headed` | Headed browser run |

## Where tests live

The dominant convention is a `__tests__/` directory next to the implementation. Out of 220 test files in the repository, 204 are under `__tests__/` and 16 are `.spec.ts` files alongside their source. Both patterns work; prefer `__tests__/` for new tests, as `AGENTS.md` requires.

File suffixes carry meaning:

- `*.test.ts` / `*.test.tsx`: standard Vitest.
- `*.spec.ts`: also picked up by the web Vitest config; used for focused policy or contract tests.
- `*.workers.test.ts`: only the Workers project, using Miniflare and the `wrangler.jsonc` config.
- `*.e2e.ts`: only Playwright.

## Coverage

`apps/web/vitest.config.ts` collects coverage for a focused set of chat and workspace modules. The thresholds are:

- Lines: 80%
- Functions: 80%
- Statements: 80%
- Branches: 65%

Coverage includes `chat-fetch`, `chat-message-helpers`, `chat-stream-state`, `command-policy`, `plan-*`, `provenance-query`, `question-pending`, `resource-install-refresh`, `run-provenance`, `runtime/**`, `server-chat-stream`, `server-runtime`, `server-sessions`, `server-shared`, `server-utils`, `use-chat-storage`, `workspace-resource-catalog`, and the provenance/run/workspace routes.

## Patterns that work here

### Pure reducers and factories

`apps/web/src/lib/pi/chat-stream-state.ts` and `packages/hax-design/src/components/agent-elements/message-factories.ts` are pure. Test them directly with event or part fixtures instead of mounting React.

### Dependency injection

Functions that touch external services accept a `deps` object. `resolveUserSandboxContext(params, deps)` in `apps/web/src/lib/daytona/resolve-user-sandbox-context.ts` is the canonical example: tests pass fake `getUserSandbox` and `executeCommand` functions instead of creating a real sandbox.

### Route handlers as functions

Most routes export a handler that takes a `Request`. Tests can call it directly, for example `workspaceReindexHandler(new Request(...))` or `postChatHandler(request)`, without starting a server. Use this for auth, CSRF, and error-mapping tests.

### Fixtures instead of live services

- Pi sessions are JSONL files. Build a minimal session fixture with only the entries the code path needs. See `apps/web/src/lib/db/__tests__/pi-session-mirror-fixtures.ts`.
- Gateway and provider tests use fixtures such as `apps/web/src/lib/pi/runtime/__tests__/gateway-test-fixtures.ts`.
- Postgres behavior is tested with PGlite in tests such as `apps/web/src/lib/db/__tests__/app-role.test.ts` and `apps/web/src/lib/deployment/__tests__/preview-worker-isolation.test.ts`.
- Mock a live Pi runtime at the module boundary, for example with `vi.mock("@/lib/pi/server", ...)`, rather than starting a real agent.

### Environment hygiene

Set environment variables in `beforeEach` and restore them in `afterEach`. Several modules read `process.env` at call time, not import time, so this works without module resets. If a module captures config at import, use `vi.resetModules()` and dynamic import.

### Workers tests

`apps/web/vitest.workers.config.ts` uses `@cloudflare/vitest-plugin` with `wrangler.configPath: "./wrangler.jsonc"` and the dedicated entry `apps/web/src/lib/pi/durable/user-pi-durable.worker.ts`. Tests import `env` from `cloudflare:workers` and call the Durable Object stub. The existing `user-pi-durable.workers.test.ts` covers turn creation, resume, and streaming.

### Playwright

`apps/web/playwright.config.ts` starts the dev server automatically on port 3000 unless one is already running. It runs Chromium only, retries twice in CI, and records trace/video on the first retry.

Shared mocks live in `apps/web/e2e/chat-flows-support.ts`. They intercept `/api/chat/models`, `/api/chat/session`, `/api/chat/resources`, and workspace routes so browser tests do not need a provider key.

Write artifacts with `testInfo.outputPath()`, never a machine path. Assert user-visible behavior, not internal state.

## Manual checks before a chat release

Run these in a local browser:

- Ask `read package.json` and confirm a Read tool card appears.
- Ask to create and edit a temporary file; confirm Write and Edit cards, with a diff for Edit.
- Run `pnpm --version`; confirm Bash renders the command and output.
- Refresh the page; confirm the transcript hydrates from stored session metadata.
- Point stored `sessionFile` at `/etc/hosts`; the app should silently start a fresh project-scoped session.
- Send a follow-up while streaming; confirm the queue label updates.
- In Plan mode, ask for a plan; confirm numbered steps and no mutation tools.
- Ask an ambiguous question in Plan mode; confirm the question bar appears and answering resumes the turn.
- Choose Execute; confirm the mode switches to Agent and `[DONE:n]` updates progress.
- Open the resource browser, workspace panel, and artifacts panel; confirm docking, resizing, and mobile overlay behavior.
- Open Settings; confirm providers, models, skills, and appearance render and save per pane.

## CI

`.github/workflows/ci.yml` runs lint, typecheck, syncpack, the web test suite, build, knip, jscpd, tech-debt, `agents-md-validation`, an E2E smoke job, and the Cloudflare release gate. The full E2E suite runs separately in `.github/workflows/e2e.yml` on a schedule or with the `e2e:full` label.

## Related pages

- [Development workflow](how-to-contribute--development-workflow)
- [Debugging](how-to-contribute--debugging)
- [Tooling](how-to-contribute--tooling)
- [Chat API](apps--web--chat-api)
- [Durable agent runtime](systems--durable-agent-runtime)
