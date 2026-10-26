# Cleanup opportunities

Active contributors: Zachary Bensalem

Verified cleanup candidates, ordered by value and risk. Each one names the evidence and the smallest safe action. Nothing here is approved for deletion; treat the list as input to a planning pass, not a work order.

## High value, low risk

### 1. Remove the stale checked-in wiki

**Evidence:** `docs/wiki/` holds 37 pages generated against commit `a080f5e0fae9af7d00ee479f56d51b44e6c64863` on 2026-05-22. The current `droid-wiki/` has 64 pages against `134394e`. Both describe the same product, and `docs/wiki` links are referenced from `SECURITY.md` and `AGENTS.md`.

**Why it matters:** Two wikis disagree about runtimes, deployment, and settings. A reader cannot tell which is current. Search results will surface both.

**Smallest safe action:** Decide which wiki is published where. If `droid-wiki/` replaces it, move `docs/wiki/` to an archive branch or delete it in a dedicated commit, then update inbound links (`SECURITY.md`, `AGENTS.md`, `docs/README.md`). Do not delete until the replacement is uploaded.

**Risk:** Low. The content is generated and reproducible. Inbound links need updating.

### 2. Retire the legacy chat Function entry when unused

**Evidence:** `functions/chat.ts` is five lines that delegate to `handleChatRuntimeRequest`. The hosted Worker is the production path. `docs/adr/0002` is superseded, and the Function exists for the legacy Neon runtime.

**Why it matters:** Two entry points mean two deployment shapes, two auth assumptions, and a legacy JSONL path that still needs tests.

**Smallest safe action:** Confirm no deployment or client uses `VITE_FLEET_PI_CHAT_RUNTIME_URL`. Remove `functions/chat.ts`, the Function build config, and the legacy router branch in one change. Keep `handleChatRuntimeRequest` if local development still needs it.

**Risk:** Medium. Removing it before confirming traffic breaks a fallback deployment.

### 3. Move the Durable Object spike harness out of the production bundle

**Evidence:** `apps/web/src/lib/pi/durable/spike-harness.ts` is 875 lines, among the largest files in the repo. The route is served only when `FLEET_PI_DURABLE_SPIKE=1`.

**Why it matters:** Diagnostic code ships in the Worker bundle and is easy to mistake for production behavior. It also carries its own tests and fixtures.

**Smallest safe action:** Move the harness to a scripts-only package or a dev-only entry, or confirm the bundler tree-shakes it when the flag is unset and document that. Keep the route guard.

**Risk:** Low to medium. The harness is useful for Durable Object debugging; deleting it outright loses that tool.

### 4. Remove the deprecated `agent-elements/chat-types.ts` re-export

**Evidence:** `packages/hax-design/src/components/agent-elements/chat-types.ts` is a deprecated re-export of `@workspace/pi-protocol/chat-types`. AGENTS.md says server code never imports `agent-elements` or OpenUI components.

**Why it matters:** Two import paths for the same types make it unclear which is canonical and keep a UI package dependency in type-only code.

**Smallest safe action:** Run an import audit, migrate remaining consumers to `@workspace/pi-protocol/chat-types`, then delete the re-export. Add a lint rule or a test that rejects new imports from the deprecated path.

**Risk:** Low. Type-only change, caught by `pnpm typecheck`.

### 5. Clean local env backups from the working tree

**Evidence:** The repository root contains `.env`, `.env.bak`, `.env.local`, `.env.local.bak`, and `.env.local.bak-setup-20261017065610`. `.gitignore` covers `.env` and `.env.*` except `.env.example`, so these are untracked local files.

**Why it matters:** Backup files with credentials persist on disk and can be copied into artifacts, screenshots, or support bundles. They also make it unclear which env file is active.

**Smallest safe action:** Confirm they are untracked (`git status --ignored`), rotate any key that may have been exposed, and delete the backups. Keep one local `.env.local` if needed.

**Risk:** Medium. Deleting env files is destructive; verify contents and rotate before removal.

## Medium value, medium risk

### 6. Split the largest first-party modules

**Evidence:** `apps/web/src/lib/db/workspace-provenance.ts` is 909 lines with hand-rolled SQL and row mapping. `apps/web/src/lib/pi/run-provenance.ts` is 697 lines covering stream recording, filesystem snapshots, diffing, and finalization. `apps/web/src/lib/db/workspace-projection.ts` is 822 lines with embedded migrations.

**Why it matters:** These are the files most likely to change during a persistence or provenance fix. Large mixed-responsibility modules are hard to review and test in isolation.

**Smallest safe action:** Extract one seam at a time: row mapping from queries, snapshot/diff from recording, migration runner from projection queries. Keep public exports stable.

**Risk:** Medium. Pure refactors in persistence code can hide behavior changes. Require test parity before and after.

### 7. Reduce the two-runtime test matrix

**Evidence:** Local JSONL and hosted Durable Object runtimes share the protocol but not the storage. Tests cover both in `apps/web/src/lib/pi/__tests__` and `apps/web/src/lib/pi/durable/__tests__`.

**Why it matters:** Every event or turn-policy change needs coverage in two places. The matrix grows faster than the feature set.

**Smallest safe action:** Identify behaviors that are identical and parameterize them over a runtime adapter. Keep hosted-only behavior in dedicated tests.

**Risk:** Medium. A shared test that hides runtime differences is worse than duplication.

### 8. Decide the fate of write-only mutation detail

**Evidence:** `pi_file_mutations` stores before/after digests, sizes, tool call ids, and event sequences. A schema comment says only `mutation_count` is read; no product query uses the detail.

**Why it matters:** The table grows with every turn and carries sensitive path data, but its detail is unused in hosted reads.

**Smallest safe action:** Either expose a run-detail read path from Postgres, or stop writing columns no read path uses. Measure row growth first. Do not drop the audit trail without a retention decision.

**Risk:** Medium. Dropping detail loses forensic data; exposing it adds a new read surface that needs ownership checks.

### 9. Consolidate documentation entry points

**Evidence:** `README.md`, `docs/README.md`, `docs/quickstart.md`, `CONTEXT.md`, `AGENTS.md`, and the wikis overlap on setup, architecture, and deployment. Generated docs (`docs/api.md`, `docs/architecture.md`, `docs/project-structure.md`) add another layer.

**Why it matters:** A new contributor has to guess which document is authoritative. Links rot when one layer moves.

**Smallest safe action:** Define one hub (`docs/README.md`), make every other entry point link to it, and mark generated files clearly. Keep ADRs and `CONTEXT.md` separate as authoritative records.

**Risk:** Low. Mostly editorial.

## Lower priority

### 10. Extract repeated settings-row and list rendering

**Evidence:** `packages/hax-design/src/components/sidebar.tsx` is 729 lines and `openui-library.tsx` is 723. Settings panels repeat flat `ItemRow` patterns.

**Why it matters:** UI duplication drifts visually and makes a design-token change touch many files.

**Smallest safe action:** Extract a small number of layout primitives, not a generic framework. Follow the existing `fleet-pi/primitives/` preference.

**Risk:** Low to medium. Premature abstraction can make simple rows harder to read.

### 11. Revisit vendored extension size

**Evidence:** `.pi/extensions/vendor/subagents/index.ts` is 1,018 lines and `.pi/extensions/vendor/filechanges/index.ts` is 744. Both are vendored and tracked with `UPSTREAM.md`.

**Why it matters:** Vendored code is the largest source block the team does not own. Refreshing upstream is manual.

**Smallest safe action:** Keep `UPSTREAM.md` current and record the upstream commit per refresh. Do not fork behavior without documenting the divergence.

**Risk:** Low. The files are upstream-owned; local edits should be minimal.

### 12. Remove the four stale debt markers

**Evidence:** Four TODO/FIXME/HACK/XXX markers remain, including a `TODO(PR 3: ...)` in `apps/web/src/lib/pi/__tests__/chat-event-contract.test.ts`.

**Why it matters:** A pinned TODO can outlive its PR and read as unfinished work.

**Smallest safe action:** Convert each marker to an issue with a source link, or update the comment to explain why the behavior is permanent.

**Risk:** Low.

## Suggested order

1. Confirm the wiki publication target and archive `docs/wiki/`.
2. Verify legacy Function traffic, then retire it.
3. Clean env backups after rotation.
4. Audit and remove the deprecated chat-types re-export.
5. Decide whether the spike harness stays in the bundle.
6. Plan the persistence refactors with test parity.

## Related pages

- [By the numbers](by-the-numbers)
- [Fun facts](fun-facts)
- [Background: migration context](background--migration-context)
- [Background: pitfalls](background--pitfalls)
- [How to contribute](how-to-contribute)
- [Maintainers](maintainers)
