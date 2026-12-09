# Patterns and conventions

Active contributors: Zachary Bensalem

This page records the cross-cutting rules that most changes must respect. They are enforced partly by tooling and partly by review; `AGENTS.md` is the authoritative short form for agents working in this repo.

## Package boundaries

Three layers, one direction:

```
apps/web  →  @workspace/hax-design  →  @workspace/pi-protocol
apps/web  →  @workspace/pi-protocol
```

- **All UI lives in `packages/hax-design`.** `apps/web/src` contains no React components; routes compose exports from `@workspace/hax-design/*`. Nested imports inside `hax-design` are relative; apps import through the package export map.
- **Server code imports only `@workspace/pi-protocol`.** It never imports `agent-elements` or `openui` components.
- **`packages/pi-protocol` has no React.** It holds wire types, Zod schemas, provider ids, and the OpenUI prompt builder.

Prefer export-map hygiene over inventing new shell or page-controller layers. The settings dialog and right panel are the composition seams.

## Naming

Naming is review policy, not a lint rule:

- `camelCase` for variables, functions, object keys.
- `PascalCase` for types, components, and component-shaped factory results (`const Badge = (...) => ...`).
- `SCREAMING_SNAKE_CASE` only for true module constants.
- Boolean names start with `is`/`has`/`should`/`can` when the meaning would otherwise be ambiguous.
- `_` only for a deliberately unused parameter.

## Types and contracts

- The wire contract is defined once in `packages/pi-protocol/src/chat-protocol.ts`; runtime validation mirrors it in `chat-protocol.zod.ts`. When you change one, change both, then run `pnpm generate:openapi`.
- Schemas in `packages/pi-protocol/src/schemas/` are the source for the OpenAPI document.
- Use discriminated unions for events (`ChatStreamEvent`) rather than optional-field bags.
- Keep `chat-types.ts` (UI message shape) separate from `chat-protocol.ts` (request/stream shape).

## Error handling

| Pattern | Where | Behavior |
| --- | --- | --- |
| `RequestContextError(message, status)` | `apps/web/src/lib/app-runtime.ts` | Maps to an HTTP status via `getResponseStatus` |
| `DaytonaCredentialRequiredError` | same | 403 with `daytona_credential_required` |
| NDJSON `{type:"error"}` | stream generators | Terminal frame; stream still closes cleanly |
| Fail-closed ownership | `apps/web/src/lib/auth/chat-api-auth.ts`, ownership helpers | Unknown ownership is treated as unauthorized on hosted |
| Fail-open mirror | `apps/web/src/lib/db/pi-session-mirror.ts` | Mirror/projection errors never fail a chat turn |

Do not surface an "invalid session file" error to users. Missing, outside-root, or corrupt session files start a fresh project-scoped session. Hosted code returns explicit 400/401/403 JSON for real auth and model problems.

## Logging and PII

- Use `createRequestLogger(requestId)` from `apps/web/src/lib/logger.ts` and log the returned pino instance, not console.
- Pino redaction covers password, token, apiKey, secret, authorization paths. Keep new credential fields on those key names.
- Run `sanitizePii` (`apps/web/src/lib/pii/sanitizer.ts`) on prompts before logging or forwarding.
- Workers cannot use `pino-pretty`; the logger detects hosted deployment.

## Database rules

- `pi_*` tables keep `FORCE ROW LEVEL SECURITY`. Never grant `authenticated` or `anonymous` on them.
- Runtime uses the non-owner `fleet_pi_app` role; migrations use the owner role.
- Neon Data API stays off (`dataApi: false` in `neon.ts`).
- Add schema changes as forward migrations in `apps/web/src/lib/db/chat-postgres-*.ts` and register them in `chat-migrations.ts`; then run `pnpm chat:migrate`.
- Projections (`workspace-projection.ts`, `workspace-indexer.ts`) are derived and may be rebuilt.

## Workspace writes

Writes inside `agent-workspace/` follow the mutation tiers declared in `templates/agent-workspace/system/workspace-policy.md` and enforced in `apps/web/src/lib/pi/mutation-tier.ts`:

| Tier | Paths | Requirement |
| --- | --- | --- |
| Free | `scratch/**`, `artifacts/traces/**`, `artifacts/reports/**`, `memory/daily/**` | None |
| Rationale | `memory/project/**`, `plans/**` | Must explain why |
| Protected | `evals/**`, `system/**`, `manifest.json` | Workspace tooling or explicit user action |

Server-side path checks (`apps/web/src/lib/pi/safe-path.ts`, `apps/web/src/lib/workspace/workspace-route-handler.ts`) reject traversal and symlink escapes.

## React and UI conventions

- No inline `style` props except dynamic CSS variables or measured layout dimensions.
- Use semantic tokens (`bg-background`, `text-muted-foreground`, `text-label`) rather than raw Tailwind palette colors for status.
- Write `focus-visible` rings and honor `prefers-reduced-motion`.
- Motion comes from `packages/hax-design/src/lib/springs.ts` tiers; no ambient looping animation.
- Keep header chrome as floating pills (`bg-sidebar` inactive, `rounded-full`). Do not add a full-width top bar.
- New UI primitives follow the shadcn registry: `pnpm dlx shadcn@latest add <name> -c packages/hax-design`.

## Testing conventions

- Put tests in `__tests__/` next to the code under test.
- Vitest for unit and integration; the Workers runtime variants use `vitest.workers.config.ts` and `vitest.testsuite.workers.config.ts`.
- Playwright specs live in `apps/web/e2e/` and write artifacts to `testInfo.outputPath()`.
- Model file-naming on `*.test.ts` / `*.test.tsx`; Playwright on `*.e2e.ts`.
- When a bug is reported, reproduce it first from the described starting state, then prove the fix removes it.

## Tooling rules that fail CI

| Rule | Enforced by |
| --- | --- |
| No `.prettierrc`, `.prettierignore`, or `eslint.config.*` | `pnpm guard:no-eslint-prettier` |
| Oxfmt/Oxlint config only in root `vite.config.ts` | Same guard plus review |
| One lockfile at the root | CI install with `--frozen-lockfile` |
| Dependency versions consistent across workspaces | `pnpm syncpack` |
| No unused exports/files | `pnpm knip` |
| Backticked commands in `AGENTS.md` must run | `pnpm validate-agents-md` |
| Generated docs match sources | `pnpm generate:openapi -- --check` |
| `.pi/settings.json` must not be tracked with model defaults | `apps/web/src/lib/pi/__tests__/resource-expectations.test.ts` |

Related: [Development workflow](how-to-contribute--development-workflow) · [Testing](how-to-contribute--testing) · [Tooling](how-to-contribute--tooling) · [Design decisions](background--design-decisions)
