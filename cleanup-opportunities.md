# Cleanup opportunities

Active contributors: Zachary Bensalem

Verified cleanup candidates, ordered by value and risk. Each one names the evidence and the smallest safe action. Nothing here is approved for deletion; treat the list as input to a planning pass, not a work order.

## High value, low risk

### 1. Remove the stale checked-in wiki

**Evidence:** `docs/wiki/` holds 37 pages generated against commit `a080f5e0fae9af7d00ee479f56d51b44e6c64863` on 2026-05-22. The current `droid-wiki/` has 64 pages against `a4e1a2fe`. Both describe the same product, and `docs/wiki` links are referenced from `SECURITY.md` and `AGENTS.md`.

**Why it matters:** Two wikis disagree about runtimes, deployment, and settings. A reader cannot tell which is current. Search results will surface both.

**Smallest safe action:** Decide which wiki is published where. If `droid-wiki/` replaces it, move `docs/wiki/` to an archive branch or delete it in a dedicated commit, then update inbound links (`SECURITY.md`, `AGENTS.md`, `docs/README.md`). Do not delete until the replacement is uploaded.

**Risk:** Low. The content is generated and reproducible. Inbound links need updating.

### 2. Reconcile the retired chat runtime in prose docs

**Evidence:** `functions/chat.ts`, the chat-runtime router (`apps/web/src/lib/pi/chat-runtime/router.ts`), `apps/web/src/lib/auth/chat-auth-surface.ts`, `apps/web/src/lib/pi/chat-runtime-url.ts`, `apps/web/src/lib/pi/durable/spike-route.ts`, and `apps/web/src/lib/pi/durable/durable-projection.ts` were all deleted on 2026-10-26 (`9757bf98`) and 2026-11-07 (`a4e1a2fe`). `pnpm-workspace.yaml` lists only `apps/web`, `packages/hax-design`, and `packages/pi-protocol`. `CHANGELOG.md` and parts of `docs/wiki/` still describe the Function and the `FLEET_PI_DURABLE_SPIKE` flag.

**Why it matters:** The code no longer has two entry points, but a reader of the stale prose will plan around a runtime that does not exist.

**Smallest safe action:** Purge the Function and spike references from `CHANGELOG.md` history notes only where they present as current, and resolve the wiki duplication in item 1. Do not reintroduce compatibility shims for the removed paths; nothing imports them.

**Risk:** Low. Documentation-only.

### 3. Recheck the hosted harness size after the rename

**Evidence:** `apps/web/src/lib/pi/durable/hosted-harness.ts` is 881 lines, among the largest files in the repo. It is the renamed `spike-harness.ts` and now runs as the production hosted path, with no `FLEET_PI_DURABLE_SPIKE` route guard.

**Why it matters:** The file grew as diagnostic code and is now load-bearing production code. The size is not itself the problem; the mix of turn orchestration, file sync, and tool wiring in one module is.

**Smallest safe action:** Extract one seam at a time from `apps/web/src/lib/pi/durable/hosted-harness.ts`, with the durable tests as the contract. `apps/web/src/lib/pi/durable/hosted-extensions.ts` and `apps/web/src/lib/pi/durable/hosted-tool-registry.ts` are the pattern to follow.

**Risk:** Medium. This is the hosted chat path; require test parity before and after.

### 4. Clean local env backups from the working tree

**Evidence:** The repository root contains `.env`, `.env.bak`, and `.env.local`, alongside the tracked `.env.example`. `.gitignore` covers `.env` and `.env.*` except `.env.example`, so these are untracked local files.

**Why it matters:** Backup files with credentials persist on disk and can be copied into artifacts, screenshots, or support bundles. They also make it unclear which env file is active.

**Smallest safe action:** Confirm they are untracked (`git status --ignored`), rotate any key that may have been exposed, and delete the backups. Keep one local `.env.local` if needed.

**Risk:** Medium. Deleting env files is destructive; verify contents and rotate before removal.

## Medium value, medium risk

### 5. Split the largest first-party modules

**Evidence:** `apps/web/src/lib/db/workspace-provenance.ts` is 910 lines with hand-rolled SQL and row mapping. `apps/web/src/lib/pi/run-provenance.ts` is 698 lines covering stream recording, filesystem snapshots, diffing, and finalization. `apps/web/src/lib/db/workspace-projection.ts` is 825 lines with embedded migrations.

**Why it matters:** These are the files most likely to change during a persistence or provenance fix. Large mixed-responsibility modules are hard to review and test in isolation. Lint no longer flags them: the Oxc migration in `vite.config.ts` set `complexity` to 85 and `max-lines` to 1200, so the size argument has to be made on review merit rather than on a failing check.

**Smallest safe action:** Extract one seam at a time: row mapping from queries, snapshot/diff from recording, migration runner from projection queries. Keep public exports stable.

**Risk:** Medium. Pure refactors in persistence code can hide behavior changes. Require test parity before and after.

### 6. Reduce the two-runtime test matrix

**Evidence:** Local JSONL and hosted Durable Object runtimes share the protocol but not the storage. Tests cover both in `apps/web/src/lib/pi/__tests__` and `apps/web/src/lib/pi/durable/__tests__`.

**Why it matters:** Every event or turn-policy change needs coverage in two places. The matrix grows faster than the feature set.

**Smallest safe action:** Identify behaviors that are identical and parameterize them over a runtime adapter. Keep hosted-only behavior in dedicated tests.

**Risk:** Medium. A shared test that hides runtime differences is worse than duplication.

### 7. Decide the fate of write-only mutation detail

**Evidence:** `pi_file_mutations` stores before/after digests, sizes, tool call ids, and event sequences. A schema comment says only `mutation_count` is read; no product query uses the detail.

**Why it matters:** The table grows with every turn and carries sensitive path data, but its detail is unused in hosted reads.

**Smallest safe action:** Either expose a run-detail read path from Postgres, or stop writing columns no read path uses. Measure row growth first. Do not drop the audit trail without a retention decision.

**Risk:** Medium. Dropping detail loses forensic data; exposing it adds a new read surface that needs ownership checks.

### 8. Consolidate documentation entry points

**Evidence:** `README.md`, `docs/README.md`, `docs/quickstart.md`, `CONTEXT.md`, `AGENTS.md`, and the wikis overlap on setup, architecture, and deployment. Generated docs (`docs/api.md`, `docs/architecture.md`, `docs/project-structure.md`) add another layer.

**Why it matters:** A new contributor has to guess which document is authoritative. Links rot when one layer moves.

**Smallest safe action:** Define one hub (`docs/README.md`), make every other entry point link to it, and mark generated files clearly. Keep ADRs and `CONTEXT.md` separate as authoritative records.

**Risk:** Low. Mostly editorial.

## Lower priority

### 9. Extract repeated settings-row and list rendering

**Evidence:** `packages/hax-design/src/components/sidebar.tsx` is 731 lines and `packages/hax-design/src/components/openui/openui-library.tsx` is 737. Settings panels repeat flat `ItemRow` patterns.

**Why it matters:** UI duplication drifts visually and makes a design-token change touch many files.

**Smallest safe action:** Extract a small number of layout primitives, not a generic framework. Follow the existing `fleet-pi/primitives/` preference.

**Risk:** Low to medium. Premature abstraction can make simple rows harder to read.

### 10. Revisit vendored extension size

**Evidence:** `.pi/extensions/vendor/subagents/index.ts` is 1,018 lines and `.pi/extensions/vendor/filechanges/index.ts` is 744. Both are vendored and tracked with `UPSTREAM.md`.

**Why it matters:** Vendored code is the largest source block the team does not own. Refreshing upstream is manual.

**Smallest safe action:** Keep `UPSTREAM.md` current and record the upstream commit per refresh. Do not fork behavior without documenting the divergence.

**Risk:** Low. The files are upstream-owned; local edits should be minimal.

### 11. Remove the single stale debt marker

**Evidence:** One TODO marker remains in the audited first-party source: a `TODO(PR 3: ...)` note in `apps/web/src/lib/pi/__tests__/chat-event-contract.test.ts`. The Oxc migration cleared the rest; `pnpm tech-debt` now reports a single marker.

**Why it matters:** A pinned TODO can outlive its PR and read as unfinished work.

**Smallest safe action:** Convert the marker to an issue with a source link, or update the comment to explain why the pinned behavior is permanent.

**Risk:** Low.

## Suggested order

1. Confirm the wiki publication target and archive `docs/wiki/`.
2. Purge the retired Function and spike references from currently-worded prose.
3. Clean env backups after rotation.
4. Plan the persistence and hosted-harness refactors with test parity.
5. Resolve the last debt marker.

## Related pages

- [By the numbers](by-the-numbers)
- [Fun facts](fun-facts)
- [Background: migration context](background--migration-context)
- [Background: pitfalls](background--pitfalls)
- [How to contribute](how-to-contribute)
- [Maintainers](maintainers)
