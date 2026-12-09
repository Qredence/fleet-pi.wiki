# Cleanup opportunities

Active contributors: Zachary Bensalem

This page collects maintenance work that is visible in the tree. It is not a backlog and not a set of complaints; each item is something a contributor could pick up and finish.

The repo is already unusually clean: one TODO marker in shipped source, a `knip` gate, a `jscpd` gate, and a tech-debt scanner in CI. What remains is mostly structural, not litter.

## Complexity hotspots

| File | Lines | Why it is a hotspot |
| --- | ---: | --- |
| `apps/web/scripts/generate-openapi.ts` | 1,192 | Hand-built OpenAPI document assembly. A schema-first generator would shrink it |
| `apps/web/src/lib/pi/durable/hosted-harness.ts` | 988 | Hosted tool registry, extensions, MCP, sandbox env, and workspace context in one module |
| `apps/web/src/lib/workspace/bootstrap-agent-workspace.ts` | 912 | Seeding, manifest repair, template update comparison, and health reporting |
| `apps/web/src/lib/db/workspace-provenance.ts` | 910 | Provenance writes plus canonical path normalization |
| `apps/web/src/lib/db/workspace-projection.ts` | 825 | Projection schema and indexing |
| `apps/web/src/lib/pi/durable/user-pi-durable.ts` | 812 | DO class spanning transcript, harness, workspace store, and sandbox handover |
| `apps/web/src/lib/workspace/workspace-semantic-parsers.ts` | 760 | Markdown section parsing for memory, plans, and policies |

`hosted-harness.ts` and `user-pi-durable.ts` are the strongest split candidates: both mix transport, policy, and storage concerns that could live in `durable/` siblings without changing public behavior.

Test files are creeping up too:

| Test | Lines |
| --- | ---: |
| `apps/web/src/lib/daytona/__tests__/user-sandbox.test.ts` | 1,021 |
| `apps/web/src/lib/daytona/__tests__/sandbox-prepare.test.ts` | 839 |
| `apps/web/src/lib/workspace/__tests__/workspace-semantic-parsers.test.ts` | 708 |
| `apps/web/src/routes/api/__tests__/workspace-query.test.ts` | 638 |
| `apps/web/src/lib/pi/__tests__/server-catalog.test.ts` | 600 |

The Daytona suites in particular repeat a large fake-sandbox fixture. A shared fixture module would cut both files by a few hundred lines.

## TODO and FIXME markers

One marker in shipped source:

- `apps/web/src/lib/pi/__tests__/chat-event-contract.test.ts:12` carries a `TODO(PR 3: ...)` note. This is a deliberate note that some event sequences pin current behavior, not an unfinished fix.

`scripts/scan-tech-debt.sh` scans `apps/web/src` and `packages/hax-design/src` for `TODO|FIXME|HACK|XXX|BUG` and writes `tech-debt-report.json`. The marker count is near zero because the scan runs in the lint gate.

## Config file archaeology

The first commit added `.prettierrc`, `.prettierignore`, and `apps/web/eslint.config.js`. All three were removed. `scripts/guard-no-eslint-prettier.mjs` now fails CI if they return, and `.syncpackrc` bans the packages themselves. Nothing to clean, but worth knowing before you add a "helpful" formatter config.

## Dead ends and shims

| Item | Status | Note |
| --- | --- | --- |
| `apps/web/src/lib/pi/chat-protocol.ts` | Re-export or mirror of protocol types | Verify it is still needed now that `@workspace/pi-protocol` owns the contract |
| `apps/web/src/lib/pi/chat-protocol.test.ts` | Superceded by protocol package tests | Check coverage overlap before deleting |
| `packages/hax-design/src/lib/pi/chat-helpers.ts` | Live but small | `CONTEXT.md` calls `hax-design/lib/pi/*` shims deprecated re-exports; only `chat-helpers.ts` remains |
| `.spec.ts` colocated tests | Removed in Oct 2026 | `agent-workspace/memory/project/known-issues.md` still mentions `workspace-memory-index.spec.ts`; the file is now `apps/web/src/lib/pi/__tests__/workspace-memory-index.test.ts` |
| `apps/codex-security/` | Untracked local scan output | Not in git; `git ls-files apps/codex-security` returns nothing. Do not treat it as product code |

The stale path in `agent-workspace/memory/project/known-issues.md` is a one-line fix and a good first contribution.

## Duplication

`jscpd` runs on `apps/web/src` and `packages/hax-design/src` with `minTokens: 50`, `minLines: 5`, threshold 5%. Duplication is therefore low by policy. The most likely place to find near-duplicates by eye is the settings `config-panel/sections/` directory, where each section repeats provider credential rendering.

## Dependency freshness

Dependencies move weekly through Dependabot, grouped into `pi`, `auth`, `ui`, and unmatched lanes (`.github/dependabot.yml`, Mondays). As of 2026-12-09 the tree is on React 19.3, TanStack Router 1.170, Vite 8.3, Vitest 5.1, Tailwind 4.3, Wrangler 4.158, and TypeScript 7.0. There is no obviously stale dependency.

Two things to watch:

- **Pi packages are pinned exactly** (`@earendil-works/chord` 1.2.0, `@earendil-works/pi-durable` 1.2.0). Upgrading them is a deliberate, tested change. The Dependabot `pi` group only proposes minor and patch updates.
- **No tag since 2026-07-30.** Release notes in `docs/releases/` stop at `v0.5.6`. If git tags are the release record, that record is now stale; if CircleCI is the record, `docs/releases/` should say so.

## Test coverage gaps worth naming

- The hosted `UserPiDurable` path has Workers-runtime tests (`user-pi-durable.workers.test.ts`) but the sandbox handover edge cases (pending retry, conflicting volume copy) rely on harness simulation rather than a real volume.
- No Playwright spec covers account deletion (`DELETE /api/chat/account`).
- The `apps/web/src/lib/db` migrations are tested individually; there is no test that runs the full registry in order against a fresh database.

## Documentation drift

- `WORKSPACE.md` is explicitly a non-authoritative snapshot and still says Vercel-era facts in places.
- `docs/releases/` stops at `v0.5.6` while tags stop at `v0.5.7`.
- `agent-workspace/memory/project/known-issues.md` has resolved items marked "Resolved" that could be pruned or moved to a changelog.

Related: [By the numbers](by-the-numbers) · [Tooling](how-to-contribute--tooling) · [Pitfalls](background--pitfalls)
