# Testing

Fleet Pi tests in three places: Vitest suites inside each workspace, a separate Vitest configuration that runs inside the Workers runtime, and Playwright against a real dev server. This page covers the layout, the commands, and the patterns that make a new test fit.

## Purpose

Test code is roughly a third of the audited TypeScript in this repo. That ratio exists because auth gates, ownership probes, row-level security, sandbox paths, and stream contracts are all easy to get subtly wrong and expensive to debug in production. When you change one of those, a test is the deliverable, not an afterthought.

## Directory layout

```
apps/web/
├── src/lib/**/__tests__/                  unit + integration (node)
├── src/lib/pi/durable/__tests__/*.workers.test.ts   Workers runtime
├── src/routes/api/**/__tests__/           route handler tests
└── e2e/                                   Playwright specs
    ├── __tests__/tool-card-error.e2e.ts
    ├── chat-flows-support.ts              shared route mocks
    ├── smoke.e2e.ts
    ├── chat-plan.e2e.ts
    ├── chat-resources.e2e.ts
    ├── chat-session.e2e.ts
    ├── chat-settings.e2e.ts
    ├── chat-workspace.e2e.ts
    ├── openui-state-sync.e2e.ts
    └── settings-dialog.e2e.ts
packages/hax-design/src/**/__tests__/      component and token tests
packages/pi-protocol/src/__tests__/        protocol and schema tests
```

There are 28 `__tests__` directories across the three workspaces. Test files use `*.test.ts` / `*.test.tsx` for Vitest and `*.e2e.ts` for Playwright. A file named `*.workers.test.ts` is picked up only by the Workers config.

## Commands

| Command | Runs | Notes |
| --- | --- | --- |
| `pnpm test` | `turbo test` across all workspaces | Includes each package's Vitest script |
| `pnpm --filter web test` | `vitest run && vitest run --config vitest.workers.config.ts` | Node suites, then Workers suites |
| `pnpm --filter web test:watch` | `vitest` | Watch mode, node suites only |
| `pnpm --filter web test:coverage` | `vitest run --coverage` | v8 coverage, thresholds enforced |
| `pnpm --filter @workspace/hax-design test` | `vitest run` | Component and token tests |
| `pnpm --filter @workspace/pi-protocol test` | `vitest run` | Protocol and schema tests |
| `pnpm e2e` | `turbo e2e` → Playwright in `apps/web` | Requires Chromium |
| `pnpm --filter web e2e -- --headed` | Playwright headed | Local debugging |
| `pnpm --filter web exec playwright test e2e/smoke.e2e.ts` | Single spec | Same command CI uses for the smoke job |

## Configuration files

| Config | Scope |
| --- | --- |
| `apps/web/vitest.config.ts` | Node environment, `src/**/*.{test,spec}.ts(x)`, excludes `*.workers.test.ts`, 15s timeout, one retry on CI, v8 coverage with 80/80/65/80 thresholds over a curated include list |
| `apps/web/vitest.workers.config.ts` | `@cloudflare/vitest-plugin` with `wrangler.jsonc` and `src/lib/pi/durable/user-pi-durable.worker.ts` as the entry; includes `src/**/*.workers.test.ts` |
| `apps/web/vitest.testsuite.config.ts` | Merges the node config and adds a JUnit reporter when `FLEET_PI_JUNIT_OUTPUT` is set |
| `apps/web/vitest.testsuite.workers.config.ts` | Same merge for the Workers config |
| `apps/web/playwright.config.ts` | `testDir: ./e2e`, `testMatch: **/*.e2e.ts`, port 43171, chromium only, trace and video on first retry, `webServer` boots `vite dev` with `NODE_ENV=test` |
| `packages/hax-design/vitest.config.ts` | Node environment, coverage over `src/**/*.{ts,tsx}` |
| `packages/pi-protocol/vitest.config.ts` | Node environment, `globals: true` |

The `*.testsuite.config.ts` files exist for CircleCI Smarter Testing. `.circleci/test-suites.yml` defines four suites (`web-unit`, `web-workers`, `pi-protocol`, `hax-design`), each of which discovers atoms with `vitest list --filesOnly` and runs the testsuite config with a JUnit output path. GitHub Actions runs raw Vitest and does not use them.

## How the two Vitest layers differ

```mermaid
graph TD
    Root["pnpm --filter web test"] --> Node["vitest run"]
    Root --> Workers["vitest run --config vitest.workers.config.ts"]
    Node --> NodeEnv["environment: node"]
    Node --> NodePool["pool: threads"]
    Node --> Exclude["exclude *.workers.test.ts"]
    Workers --> CFPlugin["@cloudflare/vitest-plugin"]
    CFPlugin --> Wrangler["apps/web/wrangler.jsonc"]
    CFPlugin --> Entry["user-pi-durable.worker.ts"]
    Workers --> WInclude["include *.workers.test.ts"]
```

Use the Workers config only for code that needs real Durable Object bindings, `cloudflare:workers` imports, or Workers `Request`/`Response` semantics. Everything else belongs in the node suite, which is faster and has coverage thresholds.

## Patterns

**Environment directives.** Most tests run in `node`. Hook tests that need a DOM put `// @vitest-environment happy-dom` as the first line, for example `apps/web/src/lib/pi/__tests__/use-chat-storage.test.ts`.

**Mocking Pi services.** Mock the module boundary rather than the Pi runtime:

```ts
vi.mock("@/lib/pi/server", () => ({
  createPiRuntime: vi
    .fn()
    .mockResolvedValue({ runtime: mockRuntime, diagnostics: [] }),
}))
```

Route handler tests mock `@/lib/auth/chat-api-auth` and `@/lib/workspace/workspace-context` with `vi.hoisted`, then call the exported handler directly with a constructed `Request`. `apps/web/src/routes/api/workspace/__tests__/daytona-403.test.ts` is the reference for that shape: it asserts every workspace route returns 403 with `daytona_credential_required`.

**Temp project roots.** Tests that touch the filesystem set `FLEET_PI_REPO_ROOT` to a `mkdtempSync` directory in `beforeEach` and restore the original in `afterEach`. `apps/web/src/routes/api/__tests__/workspace-health.test.ts` shows the full pattern, including a case where the workspace root is a file so health reports `degraded`.

**PGlite for Postgres.** Migration, grant, RLS, and ownership tests run real SQL against `@electric-sql/pglite` in `apps/web/src/lib/db/__tests__/`. `app-role.test.ts` creates a role with `NOBYPASSRLS` and asserts the grants; `chat-postgres-user-id-uuid.test.ts` seeds legacy rows and checks column types after the migration.

**Fixtures.** Shared fixture modules sit next to the tests that use them: `apps/web/src/lib/db/__tests__/pi-session-mirror-fixtures.ts` and `apps/web/src/lib/pi/runtime/__tests__/gateway-test-fixtures.ts`. A session fixture only needs the entries the code path reads.

**Playwright artifacts.** Always write to `testInfo.outputPath()`, never a machine path. `apps/web/e2e/openui-state-sync.e2e.ts` does this for its screenshots:

```ts
const onScreenshotPath = testInfo.outputPath("openui_switch_on_initial.png")
```

**Playwright route mocking.** `apps/web/e2e/chat-flows-support.ts` exports the mock helpers (`mockChatModels`, `mockChatSessions`, `mockChatResources`, `mockChatSettings`, `mockChatCommands`, `mockChatProviders`, `mockWorkspaceTree`, `mockWorkspaceFile`, `mockChatNew`, `mockChatSession`, `mockPendingChatSession`, `mockChatStream`) plus the shared mock ids. A spec installs the mocks it needs, then `page.goto("/")`.

## Adding a test for a new route

1. Create the route under `apps/web/src/routes/api/<area>/<name>.ts`, exporting `Route` with a handler and an exported handler function (the convention is `<name>Handler`) so tests can call it without the router.
2. Add `apps/web/src/routes/api/<area>/__tests__/<name>.test.ts`.
3. Mock auth and any external client with `vi.hoisted` + `vi.mock`, matching the existing workspace route tests.
4. Build a `Request` directly and assert on `response.status` and `await response.json()`.
5. Cover the failure path that matters for that route: 401 without a session, 403 for foreign ownership, 400 for a bad body, 503 for a degraded dependency.
6. If the route is part of the OpenAPI document, register it in `apps/web/scripts/generate-openapi.ts` and run `pnpm generate:openapi`.

For behavior in the browser, add an `*.e2e.ts` spec and reuse the `chat-flows-support.ts` mocks rather than inventing a second mock layer.

## Coverage

`apps/web/vitest.config.ts` sets thresholds of 80% lines, 80% functions, 65% branches, 80% statements over an explicit `coverage.include` list covering chat helpers, runtime modules, and the chat and workspace routes. Files outside that list do not count. When you add a module that belongs in the contract surface, add it to `coverage.include`; otherwise `pnpm --filter web test:coverage` will not see it.

HTML reports land in `apps/web/coverage/` (gitignored).

Related: [Development workflow](how-to-contribute--development-workflow) · [Tooling](how-to-contribute--tooling) · [Debugging](how-to-contribute--debugging) · [Patterns and conventions](how-to-contribute--patterns-and-conventions) · [Chat runtime](systems--chat-runtime) · [Session persistence](systems--session-persistence)
