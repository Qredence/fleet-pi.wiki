# Patterns and conventions

Fleet Pi is a pnpm monorepo with one web app, two shared packages, a Pi extension layer, and a file-backed agent workspace. These are the conventions that keep the layers separable and the hosted deployment safe.

## Put code where the repo expects it

The adapter rule is the most important boundary:

- **UI lives in `packages/hax-design`.** Routes and server modules compose it. Never add React components under `apps/web/src/components/`; that directory is intentionally absent.
- **Wire types live in `packages/pi-protocol`.** Server code imports types and prompts from `@workspace/pi-protocol`. It never imports `agent-elements` or `openui` components.
- **Routes are adapters.** A file in `apps/web/src/routes/` creates a TanStack route and delegates to a handler. Logic belongs in `apps/web/src/lib/`.
- **Server-side Pi integration lives in `apps/web/src/lib/pi/`.** `runtime/` holds the session factory, settings, providers, and catalogs. `durable/` holds the hosted path. `server.ts` is the route-facing barrel.
- **Worker code must not import from `.pi/`.** Colocate helpers under `apps/web/src/lib/pi/`. Existing exceptions are tracked in `agent-workspace/memory/project/known-issues.md`.

Inside `packages/hax-design`, use relative imports. Apps import package exports such as `@workspace/hax-design/components/fleet-pi/...`.

## Validate at the boundary with Zod

Request bodies, query parameters, and external payloads are parsed with Zod schemas from `packages/pi-protocol/src/chat-protocol.zod.ts` or the route's own schema. `ChatRequestSchema` is the canonical example in `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts`.

Two rules follow from this:

- Parse before acting. Do not pass unvalidated JSON into runtime code.
- Treat the Zod schema and the TypeScript type as one contract. When a field changes, update both `chat-protocol.ts` and `chat-protocol.zod.ts`, then run the protocol tests.

OpenAPI generation reads the Zod schemas. `pnpm generate:docs` writes `docs/api.md`, so never hand-edit that file.

## Keep the canonical/projection split

`agent-workspace/` files are the durable adaptive state. Databases and index files are derived. The contract is in `apps/web/src/lib/workspace/workspace-contract.ts`:

- `canonical`: `instructions`, `system`, `memory`, `plans`, `skills`, `evals`, `artifacts`, `pi`.
- `temporary`: `scratch`.
- `projection`: `indexes`.

Bootstrap (`apps/web/src/lib/workspace/bootstrap-agent-workspace.ts`) creates missing directories and Markdown stubs. It never overwrites an existing file. Any new seeding behavior must preserve that rule.

On Cloudflare the transcript is the exception: `UserPiDurable` SQLite is canonical and the Neon `pi_sessions` projection is fail-open. Deleting a hosted session writes a tombstone because Pi Durable 1.2 has no per-conversation delete.

## Auth and ownership

- Use `withAuthenticatedChatRequest` from `apps/web/src/lib/auth/chat-api-auth.ts` for session-scoped chat APIs.
- Use `enforceChatSessionOwnership` for session-scoped operations and `enforceRunOwnership` for runs.
- Keep `auth-mode.ts` client-safe. Server-only imports such as `node:async_hooks` belong in `apps/web/src/lib/auth/chat-api-auth.ts`.
- On hosted deployments, mirror writes require an authenticated owner. `assertMirrorOwnerForPersistence` fails closed instead of writing orphan rows.
- BYOK secrets are encrypted with AES-GCM using `BETTER_AUTH_SECRET` and stored in `pi_user_providers`. Never log decrypted keys.

## Runtime state is bounded and disposable

Live Pi runtimes are cached, not permanent:

- `MAX_CONCURRENT_RUNTIMES = 50` in `apps/web/src/lib/pi/server-runtime.ts`.
- `FLEET_PI_RUNTIME_TTL_MS` defaults to 600,000 ms.
- Plan state and chat mode use `BoundedSessionMap` in `apps/web/src/lib/pi/plan-mode.ts`.
- Circuit breakers and reindex limiters are created lazily because Workers reject timers at module load.

If you add a per-session map, cap it and decide what eviction means. A runtime that disappears should be recreatable from the canonical transcript.

## Workers constraints

- Create database pools per request in `apps/web/src/lib/runtime/request-scope.ts`. Do not reuse I/O objects across requests.
- Do not start timers or generate random values at module scope. `apps/web/src/server.ts` and `apps/web/scripts/cloudflare/worker-global-scope-shims.ts` handle the known exceptions.
- Keep Node-only modules out of client-safe files. `apps/web/src/lib/deployment/environment.ts` is deliberately importable from both sides.

## Error handling and diagnostics

There are three error surfaces:

1. **Request errors** return JSON with an HTTP status. `RequestContextError` and `getResponseStatus` in `apps/web/src/lib/app-runtime.ts` map known failures; everything else is a 500.
2. **Stream errors** become an `error` frame on the NDJSON stream. `handleChatTurn` sends a terminal frame even on failure, best effort.
3. **Diagnostics** are non-fatal notes shown in the UI, such as missing credentials or a degraded workspace. `collectDiagnostics` in `apps/web/src/lib/pi/server-shared.ts` merges them.

Do not swallow a failure that changes the user's data. Do not turn a recoverable catalog problem into a chat failure.

## Logging and PII

`createRequestLogger` in `apps/web/src/lib/logger.ts` builds a Pino logger with a request id. Log structured fields, not interpolated prose. Chat prompts pass through `sanitizePii` before logging or forwarding. Do not log keys, tokens, cookies, or full tool output.

## Tool modes and safety

`apps/web/src/lib/pi/mode-context-prompts.ts` is the source of truth for which tools each mode gets. `apps/web/src/lib/pi/plan-mode.ts` enforces the active set and intercepts tool calls.

- Plan is read-only. Never give it file mutation, subagent, or `fetch_content` tools.
- Harness can write only through `workspace_write` and `resource_install`, plus approved sandbox operations.
- Agent gets the full set, still scoped to the project or workspace root.
- Bash safety is centralized in `apps/web/src/lib/pi/command-policy.ts`. Add a rule there rather than scattering string checks.

`fetch_content` can clone repositories into `/tmp`, so it stays out of Plan mode. The same logic applies to any tool with side effects.

## Providers and models

- Provider ids are defined in `packages/pi-protocol/src/provider-catalog.ts`.
- The Google id is `google`, backed by `GEMINI_API_KEY`. `GOOGLE_CLIENT_*` variables are OAuth only.
- OpenAI Chat Completions registers only the configured model id. It never fetches a remote `/models` catalog.
- Custom providers register as native Pi providers with `custom+<slug>` and reuse `pi_user_providers`.
- Model choices come from Pi `ModelRegistry` and `SettingsManager`, never a hard-coded UI list.
- `enabledModels: []` means deny all. Never commit `defaultProvider`, `defaultModel`, or `enabledModels` in `.pi/settings.json`.

## Testing conventions

- Unit and integration tests live in `__tests__/` next to the code.
- Vitest runs the Node suite and a Workers suite (`apps/web/vitest.workers.config.ts`) for Durable Object behavior.
- Playwright specs live in `apps/web/e2e/`. Write artifacts with `testInfo.outputPath()`, never machine-specific paths.
- Prefer pure reducers and dependency injection. `apps/web/src/lib/pi/chat-stream-state.ts`, `message-factories.ts`, and the sandbox context's `deps` parameter exist for testability.
- When changing a protocol field, add a schema test and a reducer or route test.

## Documentation and generated files

- `docs/api.md`, `docs/architecture.md`, and `docs/project-structure.md` are generated. Fix the generator or its sources.
- `routeTree.gen.ts` is generated. Never edit it.
- `AGENTS.md` is the only agent instruction file. Do not recreate `CLAUDE.md`.
- Run `pnpm validate-agents-md` after editing `AGENTS.md`.
- Run `pnpm generate:docs` after changing API routes or architecture boundaries.
- Run `pnpm generate:openui-signatures` after changing OpenUI component signatures.

## Git and dependencies

- One lockfile: the root `pnpm-lock.yaml`. Never create nested lockfiles.
- Use `pnpm syncpack` to check version drift and `pnpm syncpack:fix` to correct it.
- The Husky pre-commit hook runs `vp fmt` and `vp lint --fix` on staged files through lint-staged. Fix lint errors rather than bypassing the hook.
- `pnpm-workspace.yaml` holds security floors and minimum release-age waivers. Overrides carry a comment with the reason and a review date. Keep both current.

## Formatting and lint policy

Formatting is Oxfmt, configured in the `fmt` block of the root `vite.config.ts`. The settings are:

- 80-character print width, 2-space indent, no semicolons, ES5 trailing commas, double quotes, LF line endings.
- Import order and Tailwind class order are handled by Oxfmt, not by a lint rule or a manual pass. Import groups run `builtin`, `external`, `internal`, `parent`, `sibling`, `index`, `type`; `@workspace/`, `~/`, `@/`, and `#` count as internal. Tailwind classes are sorted against `packages/hax-design/src/styles/globals.css`, including class strings passed to `cn` and `cva`.
- `package.json` sorting is off, so manifests keep their ordering.

Linting is Oxlint, configured in the `lint` block of the same file. The posture is:

- `correctness` rules are errors. `suspicious` rules are warnings, and warnings do not fail the build.
- Complexity is capped at 85, file length at 1200 lines, and function length at 460 lines.
- `no-restricted-imports` keeps `@/components/*` out of `apps/web` and `@workspace/hax-design/*` out of `packages/hax-design`.
- `unicorn/prefer-node-protocol` requires the `node:` prefix on Node builtins.

A `fmt` or `lint` block in a nested `vite.config.ts` replaces the root block instead of merging, so new static-analysis policy goes in the root `vite.config.ts`. Do not add `.prettierrc`, `.prettierignore`, or an `eslint.config.*`; `pnpm guard:no-eslint-prettier` fails if one appears.

Naming is review policy, not a lint rule. The retired `@typescript-eslint/naming-convention` rule is gone, so reviewers enforce these directly:

- `camelCase` for variables, functions, and object keys.
- `PascalCase` for types, components, and component-shaped factory results such as `const Badge = ...`.
- `SCREAMING_SNAKE_CASE` only for true module constants.
- Prefix booleans with `is`/`has`/`should`/`can` where the name would otherwise be ambiguous.
- Use `_` only for a deliberately unused parameter. That case is exempt from `no-underscore-dangle`.

## Naming and paths

- Use lowercase hyphenated file names.
- Use full repository paths in documentation backticks so rendered links resolve.
- Normalize file paths before provenance or workspace APIs. `canonicalPath` in a mutation record means normalized path identity, not canonical state ownership.
- Keep workspace settings portable. Do not write `/Users/...` paths into settings.

## Entry points for modification

| Change | Start here |
| --- | --- |
| Chat behavior or event shape | `apps/web/src/lib/pi/server-chat-stream.ts`, `packages/pi-protocol/src/chat-protocol.ts` |
| Mode tools or bash policy | `apps/web/src/lib/pi/mode-context-prompts.ts`, `apps/web/src/lib/pi/plan-mode.ts`, `apps/web/src/lib/pi/command-policy.ts` |
| Hosted runtime | `apps/web/src/lib/pi/durable/user-pi-durable.ts` |
| Workspace contract | `apps/web/src/lib/workspace/workspace-contract.ts`, `bootstrap-agent-workspace.ts` |
| Provider or model resolution | `apps/web/src/lib/pi/runtime/` |
| UI shell or chat components | `packages/hax-design/src/components/fleet-pi/`, `agent-elements/` |
| Auth or tenancy | `apps/web/src/lib/auth/`, `apps/web/src/lib/db/` |

## Related pages

- [Development workflow](how-to-contribute--development-workflow)
- [Testing](how-to-contribute--testing)
- [Tooling](how-to-contribute--tooling)
- [Web app](apps--web)
- [Security](security)
