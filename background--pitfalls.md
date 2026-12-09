# Pitfalls

Active contributors: Zachary Bensalem

Each entry is a hazard here, described as symptom, cause, and guardrail.

## Build and repository hygiene

### Editing a generated file

**Symptom.** The change disappears on the next `pnpm generate:*`, or CI diffs tracked output.

**Cause.** Four artifact families are generated but committed: `apps/web/src/routeTree.gen.ts`, `packages/pi-protocol/src/openui-signatures.ts`, `apps/web/openapi.json`, and the docs `docs/api.md`, `docs/architecture.md`, `docs/project-structure.md`.

**Guardrail.** Change the generator or its inputs, then rerun the matching `pnpm generate:*`. CI runs `pnpm generate:openapi -- --check`.

### Committing model defaults to `.pi/settings.json`

**Symptom.** CI fails on the test running `git ls-files --error-unmatch .pi/settings.json`.

**Cause.** The file holds `defaultProvider`, `defaultModel`, `enabledModels`, and `defaultThinkingLevel`, all user choices. It is gitignored, untracked since `72c17520`.

**Guardrail.** `apps/web/src/lib/pi/__tests__/resource-expectations.test.ts` asserts the file is untracked. Base defaults ship from `apps/web/src/lib/pi/runtime/fleet-default-project-settings.ts`, which names no provider and no model.

### Reintroducing ESLint or Prettier config

**Symptom.** `pnpm guard:no-eslint-prettier` fails with "Retired ESLint/Prettier config reappeared".

**Cause.** The toolchain moved to Vite+ Oxfmt and Oxlint. A nested `vite.config.ts` with a `fmt` or `lint` block *replaces* the root block rather than merging, so per-package config discards policy.

**Guardrail.** `scripts/guard-no-eslint-prettier.mjs` walks for `eslint.config.*`, `.eslintrc*`, `.eslintignore`, `.prettierrc*`, and `.prettierignore`; `.syncpackrc` bans the packages. Lockfiles work the same way: pnpm expects one root `pnpm-lock.yaml`, so never hand-edit it and never add a nested one.

## Database and tenancy

### Running as the Postgres owner role

**Symptom.** Requests fail naming the runtime role and saying it "bypasses row-level security".

**Cause.** Table owners bypass RLS unless `FORCE ROW LEVEL SECURITY` is set; superusers and `rolbypassrls` roles always bypass it. Pointing `FLEET_PI_CHAT_DATABASE_URL` at `neondb_owner` disables tenant isolation.

**Guardrail.** `assertChatRuntimeRole` in `apps/web/src/lib/db/pi-session-ownership-db.ts` runs `CHAT_RUNTIME_ROLE_SQL` once per process, throwing when `rolbypassrls` or `rolsuper` is true.

### Leaving Neon Data API grants on `pi_*`

**Symptom.** The readiness probe reports `authenticated` or `anonymous` privileges on a `pi_*` table, or a Data API role can execute an ownership helper.

**Cause.** Neon's Data API default privileges re-grant `authenticated` on every new table and function. Ledger-gated revoke migrations are skipped once recorded, so a table created later arrives already exposed.

**Guardrail.** `runChatMigrations` in `apps/web/src/lib/db/chat-migrations.ts` finishes with three non-gated steps: re-assert `FORCE ROW LEVEL SECURITY`, re-assert `fleet_pi_app` grants, and run `CHAT_POSTGRES_DATA_API_REVOKE_RECONCILE_SQL`. The release gate fails if the runner imports `chat-postgres-data-api-auth.ts` or if `neon.ts` sets `dataApi: true`.

### Applying schema changes without registering a migration

**Symptom.** Queries fail with `42P01` (`relation does not exist`), or a column is missing on one branch.

**Cause.** The base schema is re-applied on every `chat:migrate`, but numbered migrations are ledger-gated by `fleet_pi_chat_migrations`. A table added only to `chat-postgres-schema.ts` never lands.

**Guardrail.** Add a forward module, import it, and call `applyMigrationIfNeeded` in order; then run `pnpm chat:migrate` against the owner URL. Never recreate an index the comments say was dropped: `pi_sessions_cwd_updated_idx`, `pi_runs_status_idx`, and three `pi_file_mutations` indexes.

## Filesystem and path safety

### Symlink or traversal escape through a workspace tool

**Symptom.** A write lands outside `agent-workspace/`, or a delete removes a file it should have refused.

**Cause.** `resolve()` does not resolve symlinks, so a symlinked parent inside the workspace redirects a write anywhere, and `..` segments survive naive joins.

**Guardrail.** `.pi/extensions/lib/safe-path.ts` implements `assertSafePath` and `ensureSafeDirectory`: both `realpath` the root, `lstat` every segment, reject a symlink component, and reject a relative result starting with `..`. For the Durable Object store, `normalizeStorePath` in `apps/web/src/lib/pi/durable/do-workspace-store.ts` throws `EACCES` on any `..` or absolute path outside the volume.

### Mutating `system/` or `evals/` from bash

**Symptom.** A turn modifies policy files that should be protected.

**Cause.** Token allowlists are easy to evade: `cd` then a relative path, an interpreter one-liner, an `xargs` wrapper, or `sed -i`.

**Guardrail.** `apps/web/src/lib/pi/command-policy.ts` blocks command substitution, backticks, redirection, heredocs, process substitution, `bash -c`, and interpreter `-c`/`-e` in plan mode. It also extracts mutating targets and calls `classifyToolPath`, while `bashEvasionTargetsProtectedWorkspace` catches the residual shape: a command naming `system/` or `evals/` with a mutation verb whose targets were not provably protected.

### Assuming `agent-workspace/` is writable everywhere

**Symptom.** `openWorkspaceProjection` throws `WorkspaceProjectionUnavailableError`, saying writes belong in the Daytona sandbox.

**Cause.** Workerd has no usable `better-sqlite3`. The projection and provenance store is a `node:fs` SQLite file at `indexes/workspace-projection.sqlite`, which needs a real filesystem.

**Guardrail.** `openWorkspaceProjection` throws early on Cloudflare rather than failing halfway. `createRunProvenanceRecorder` in `apps/web/src/lib/pi/run-provenance.ts` catches that and keeps Postgres mirroring.

## Sandbox and hosted runtime

### Stock `@daytona/pi` colliding with the Fleet adapter

**Symptom.** The `pi` CLI exits with `Tool "bash" conflicts with .../.pi/extensions/daytona-sandbox.ts`.

**Cause.** A globally installed `npm:@daytona/pi` registers `bash`, `read`, `write`, `edit`, `ls`, `find`, and `grep`, the same names the Fleet adapter registers. Pi treats extension load failures as fatal.

**Guardrail.** The web loader strips it with `excludeStockDaytonaPiExtension` in `apps/web/src/lib/pi/exclude-stock-daytona-pi.ts`. The CLI has no filter, so keep the package out of `~/.pi/agent/settings.json`.

### Deleting a Daytona volume

**Symptom.** A user's workspace is permanently gone.

**Cause.** Deleting a sandbox does not delete its volume; deleting the volume does. `deleteVolume` in `apps/web/src/lib/daytona/client.ts` is intentionally not called from the runtime path.

**Guardrail.** Treat `fleet-pi-ws-{userId}` as the only durable copy of that user's `agent-workspace/`. Legacy-mount sandboxes are recreated; the volume is kept.

### Handover conflicts between the DO store and the volume

**Symptom.** A file written in the built-in workspace is missing from the volume, or appears under `.fleet/do-import/`.

**Cause.** A hosted user without a Daytona key writes into `fleet_workspace_files` inside the Durable Object. On the first sandbox turn, `syncToVolume` copies pending user-origin entries. Where the volume already has that path with different content (an empty file counts), the store copy goes to `.fleet/do-import/<path>` instead of overwriting.

**Guardrail.** `readVolumeFile` in `do-workspace-store.ts` treats an empty read or an error as missing only when a listing confirms it, so a transient failure cannot lose a file. After any copy or conflict the store sets `volume-canonical` and stops accepting agent writes.

### Preview Workers inheriting production secrets

**Symptom.** A pull-request preview signs in as a production user or writes to the production database.

**Cause.** Wrangler previews would otherwise reuse the parent Worker's secret set.

**Guardrail.** CI uploads only `PREVIEW_WORKER_SECRET_ALLOWLIST` from `apps/web/src/lib/deployment/preview-worker-isolation.ts`, and `assertPreviewChatDatabaseUrl` refuses a preview URL matching production on host, database, and role. `readiness.ts` requires `FLEET_PI_DEPLOYMENT_TRUST_ZONE=preview` plus a preview marker, distinct from production, inside the preview URLs.

### Reusing an I/O object across Worker requests

**Symptom.** A request hangs, or throws about an object used from another request.

**Cause.** Workers forbid sharing sockets and streams between requests, so a module-scope Neon `Pool` built while serving request A breaks request B.

**Guardrail.** `apps/web/src/lib/runtime/request-scope.ts` wraps every request in `runInRequestScope` from `apps/web/src/server.ts`. Keep module-level timers lazy too: Workers reject timers created at module load, which is why `apps/web/src/lib/pi/circuit-breaker.ts` is built lazily.

## Chat runtime and providers

### Failing a turn on a mirror or projection error

**Symptom.** Chat streams an error frame because a database write failed.

**Cause.** Treating the mirror as part of the write path. The canonical transcript is JSONL locally and the Durable Object on hosted sessions.

**Guardrail.** Mirror and projection writes are wrapped: `createChatPostgresOperationQueue` logs at debug, `createRunProvenanceRecorder` warns and continues without SQLite provenance, and `syncPiSessionMirrorSafely` warns rather than throwing. The deliberate exception is `shouldFailClosedOnFunctionMirrorWrite()`, true when `FLEET_PI_DEPLOYMENT=cloudflare`: the JSONL file there lives in `/tmp`, so the mirror is the only durable copy.

### Reading `enabledModels: []` as allow-all

**Symptom.** The picker is empty and chat cannot start, or every catalog model appears after a user cleared the list.

**Cause.** The semantics are exact: `undefined` is allow-all, `[]` is deny-all, and `["/*"]` is allow-all again.

**Guardrail.** `isAllowAllEnabledModels` in `apps/web/src/lib/pi/runtime/project-settings-merge.ts` and `modelIdsForRegistration` in `apps/web/src/lib/pi/runtime/explicit-enabled-model-ids.ts` encode all three cases. The provider catalog behaves the same way: it is a credential surface, not a capability list, so `apps/web/src/lib/pi/runtime/provider-catalog.ts` decides `isConfigured` per provider and `apps/web/src/routes/api/chat/models.ts` maps `scope=all` to Settings and anything else to the enabled set.

### Logging PII

**Symptom.** A user email or phone number appears in a log line.

**Cause.** Prompts and tool payloads carry user text; unsanitized structured logging writes it to disk or a Worker log stream.

**Guardrail.** `sanitizePii` from `apps/web/src/lib/pii/sanitizer.ts` runs on the prompt in `apps/web/src/lib/pi/handle-chat-turn.ts` before logging or forwarding. `apps/web/src/lib/logger.ts` configures pino with `redactPaths` covering `password`, `token`, `apiKey`, `secret`, `authorization`, `api_key`, and `api-key` at three depths. `pino-pretty` is off on Workers because it is not bundled.

### Blocking the stream on a cold sandbox

**Symptom.** The first token takes tens of seconds, or the turn fails while a sandbox is created.

**Cause.** Sandbox creation and volume preparation are slow; inlining them couples chat latency to Daytona.

**Guardrail.** Use the cached sandbox or a background warm-up. `apps/web/src/lib/pi/server-runtime.ts` warms eagerly.

## How the guardrails compose

Most hazards reduce to four boundaries, and each boundary has one enforcement point.

```mermaid
graph TD
    REQ["Incoming turn"] --> PATHS["Path safety<br/>safe-path.ts + normalizeStorePath"]
    REQ --> BASH["Command policy<br/>command-policy.ts"]
    REQ --> AUTH["Auth + tenancy<br/>withAuthenticatedChatRequest + RLS"]
    PATHS --> WS["agent-workspace or DO store"]
    BASH --> WS
    AUTH --> DB["pi_* under fleet_pi_app"]
    WS --> VOL["Daytona volume"]
    DB --> MIRROR["Mirror writes fail open<br/>except on cloudflare"]
```

## Related pages

- [Design decisions](background--design-decisions) for the rationale behind these guardrails.
- [Migration context](background--migration-context) for why several hazards are historical residue.
- [Security](security) for the threat model these controls serve.
- [Session persistence](systems--session-persistence) and [Sandboxing](systems--sandboxing) for the mechanics.
