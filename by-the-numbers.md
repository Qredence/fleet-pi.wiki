# By the numbers

Data collected on 2026-11-07 at commit `a4e1a2fe` (branch `main`). Counts cover `apps/web/src`, `packages/hax-design/src`, `packages/pi-protocol/src`, and `.pi/extensions`, excluding the generated `routeTree.gen.ts` and `openui-signatures.ts`.

## Size

```mermaid
xychart-beta horizontal
    title "Lines by language"
    x-axis ["TypeScript", "TSX", "CSS"]
    y-axis "Lines" 0 --> 85000
    bar [81685, 18777, 523]
```

| Measure | Value |
| --- | --- |
| TypeScript lines | 81,685 |
| TSX lines | 18,777 |
| CSS lines | 523 |
| Total audited lines | 100,985 |
| TS/TSX files (excluding generated) | 669 |
| Non-test TS/TSX files | 449 |
| Unit/spec test files | 224 |
| Playwright specs | 9 |
| Test code lines | 34,225 |
| Workspaces | 3 (`apps/web`, `packages/hax-design`, `packages/pi-protocol`) |
| Shared packages | 2 |

Test code is about 34% of the audited total and about 51% of the size of the non-test code. Almost every test now lives in a `__tests__/` directory; the colocated `.spec.ts` convention was retired in the October 2026 module consolidation.

### Lines by area

| Area | Lines |
| --- | ---: |
| `apps/web/src/lib/pi` | 35,987 |
| `apps/web/src/lib/db` | 13,959 |
| `packages/hax-design/src/components/fleet-pi` | 8,951 |
| `packages/hax-design/src/components/agent-elements` | 8,384 |
| `apps/web/src/lib/daytona` | 5,781 |
| `apps/web/src/lib/workspace` | 5,596 |
| `apps/web/src/routes` | 4,682 |
| `.pi/extensions` | 3,240 |
| `packages/pi-protocol/src` | 2,417 |
| `packages/hax-design/src/components/openui` | 1,346 |

## Activity

The repository has 591 commits: 544 non-merge commits and 47 merge commits. The first commit is `8c57359` on 2026-04-25. There are 10 tags, from `v0.0.1` on 2026-04-29 to `v0.5.7`.

| Month | Commits |
| --- | ---: |
| 2026-04 | 41 |
| 2026-05 | 147 |
| 2026-06 | 29 |
| 2026-07 | 184 |
| 2026-08 | 37 |
| 2026-09 | 0 |
| 2026-10 | 116 |
| 2026-11 (through Nov 7) | 37 |

July 2026 is the peak month, driven by the Settings dialog, custom providers, Neon Managed Auth, the pi-protocol extraction, and the retired Function runtime. October and November 2026 are the second peak, driven by the Oxc toolchain migration, the CircleCI deployment lane, OpenUI lang 1.1, and the removal of the Neon Function chat runtime.

### Recent churn hotspots (last 90 days)

| File | Changes |
| --- | ---: |
| `pnpm-lock.yaml` | 33 |
| `package.json` | 24 |
| `apps/web/package.json` | 24 |
| `docs/wiki/deployment.md` | 17 |
| `agent-workspace/memory/project/known-issues.md` | 15 |
| `packages/hax-design/package.json` | 13 |
| `pnpm-workspace.yaml` | 12 |
| `packages/pi-protocol/package.json` | 11 |
| `apps/web/src/lib/pi/server-runtime.ts` | 11 |
| `apps/web/src/lib/pi/runtime/session-factory.ts` | 11 |
| `.github/workflows/cloudflare.yml` | 10 |
| `scripts/verify-neon-backend.mjs` | 9 |
| `knip.json` | 9 |
| `apps/web/src/lib/pi/durable/user-pi-durable.ts` | 9 |
| `apps/web/src/lib/pi/durable/hosted-harness.ts` (renamed from `spike-harness.ts`) | 9 |

Dependency plumbing dominates raw change counts this quarter, which is what a toolchain migration looks like. The most-churned actual source files are the Pi runtime factory and the Durable Object, the two places where hosted behavior is decided.

## Bot-attributed commits

100 of 591 commits (16.9%) have a bot author or co-author. The count matches `factory-droid`, `dependabot`, `github-actions`, `copilot`, or any identifier ending in `[bot]` in the author name or commit body.

This is a lower bound on AI-assisted work. Inline assistants and agents that do not add a trailer leave no trace in Git history. The number also mixes dependency bumps, automated reviews, and substantial agent-authored changes, so it should not be read as a productivity metric.

## Complexity

### Largest source files

| File | Lines |
| --- | ---: |
| `apps/web/src/lib/daytona/__tests__/user-sandbox.test.ts` | 1,021 |
| `.pi/extensions/vendor/subagents/index.ts` | 1,018 |
| `apps/web/src/lib/db/workspace-provenance.ts` | 910 |
| `apps/web/src/lib/pi/durable/hosted-harness.ts` | 881 |
| `apps/web/src/lib/workspace/bootstrap-agent-workspace.ts` | 844 |
| `apps/web/src/lib/db/workspace-projection.ts` | 825 |
| `apps/web/src/lib/workspace/workspace-semantic-parsers.ts` | 760 |
| `.pi/extensions/vendor/filechanges/index.ts` | 744 |
| `apps/web/src/lib/pi/durable/user-pi-durable.ts` | 740 |
| `packages/hax-design/src/components/openui/openui-library.tsx` | 737 |
| `packages/hax-design/src/components/sidebar.tsx` | 731 |
| `apps/web/src/lib/pi/server-runtime.ts` | 714 |
| `apps/web/src/lib/workspace/__tests__/workspace-semantic-parsers.test.ts` | 708 |
| `apps/web/src/lib/pi/run-provenance.ts` | 698 |
| `apps/web/src/lib/db/workspace-indexer.ts` | 673 |

Two of the largest files are vendored Pi extensions. The largest first-party files are workspace provenance, the Durable Object harness, workspace bootstrap, and the workspace projection. The Oxc migration raised the lint complexity ceiling from 10 to 85 and `max-lines` from 300 to 1,200, which is why the previous warning list no longer flagged these files.

### Dependency footprint

| Manifest | Direct dependencies and devDependencies |
| --- | ---: |
| Root `package.json` | 16 |
| `apps/web/package.json` | 49 |
| `packages/hax-design/package.json` | 32 |
| `packages/pi-protocol/package.json` | 7 |

The merge of the ESLint and Prettier dependency trees removed roughly a dozen packages from the root and per-workspace manifests. TypeScript 7 and `vite-plus` were added; ESLint, Prettier, `prettier-plugin-tailwindcss`, and `@typescript-eslint/*` were removed.

`pnpm-workspace.yaml` carries 15 dependency overrides, each with a reason and a review date of 2027-01-16. Most are security floors or deduplication pins. The Oxc migration removed the ESLint and Prettier entries but left the security floors untouched.

### Debt markers

There is one TODO/FIXME/HACK/XXX marker in the audited first-party source: a `TODO(PR 3: ...)` note in `apps/web/src/lib/pi/__tests__/chat-event-contract.test.ts`, which pins today's event-sequence behavior so a later change can update it deliberately.

The near-zero marker count reflects a preference for issue tracking and explicit tests over long-lived inline notes, not an absence of follow-up work.

## Method notes

- Line counts use `wc -l` on tracked `.ts`, `.tsx`, and `.css` files under the four audited roots, excluding `routeTree.gen.ts` and `openui-signatures.ts`.
- Test counts include `.test.ts`, `.test.tsx`, `.spec.ts`, and `.workers.test.ts`; Playwright `.e2e.ts` files are counted separately.
- Commit counts use `git rev-list --count`, with merge and non-merge counts from separate `--merges` and `--no-merges` queries.
- Churn counts use `git log --since='90 days ago' --name-only` and count file appearances.
- No individual contributor statistics are reported here.

## Related pages

- [Lore](lore)
- [Fun facts](fun-facts)
- [Architecture](overview--architecture)
- [Dependencies reference](reference--dependencies)
- [Cleanup opportunities](cleanup-opportunities)
