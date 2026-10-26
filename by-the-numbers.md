# By the numbers

Data collected on 2026-10-26 at commit `134394e6c3b8ba92a16a1ecd8bb4d5daedf63a07` (branch `main`). Counts cover `apps/web/src`, `packages/hax-design/src`, `packages/pi-protocol/src`, `functions`, and `.pi/extensions`, excluding generated `routeTree.gen.ts`.

## Size

```mermaid
xychart-beta horizontal
    title "Lines by language"
    x-axis ["TypeScript", "TSX", "CSS"]
    y-axis "Lines" 0 --> 85000
    bar [82977, 18706, 523]
```

| Measure | Value |
| --- | --- |
| TypeScript lines | 82,977 |
| TSX lines | 18,706 |
| CSS lines | 523 |
| Total audited lines | 102,206 |
| TS/TSX files (excluding generated) | 687 |
| Non-test TS/TSX files | 467 |
| Unit/spec test files | 220 |
| Playwright specs | 9 |
| Test code lines | 35,980 |
| Config files (tsconfig, build, lint, CI-adjacent) | 19 |
| Workspaces | 3 (`apps/web`, `packages/hax-design`, `packages/pi-protocol`) |
| Shared packages | 2 |

Test code is about 35% of the audited total, and about 54% of the size of the non-test code. Most tests live under `__tests__/` (204 of 220 unit/spec files); the rest are `.spec.ts` files alongside their source.

### Lines by area

| Area | Lines |
| --- | ---: |
| `apps/web/src/lib/pi` | 36,041 |
| `apps/web/src/lib/db` | 13,895 |
| `packages/hax-design/src/components/fleet-pi` | 8,801 |
| `packages/hax-design/src/components/agent-elements` | 8,410 |
| `apps/web/src/lib/daytona` | 5,732 |
| `apps/web/src/lib/workspace` | 5,555 |
| `.pi/extensions` | 4,602 |
| `apps/web/src/routes` | 3,268 |
| `packages/pi-protocol/src` | 2,442 |
| `packages/hax-design/src/components/openui` | 1,287 |

## Activity

The repository has 551 commits: 510 non-merge commits and 41 merge commits. The first commit is `8c57359` on 2026-04-25. There are 10 tags, from `v0.0.1` on 2026-04-29 to `v0.5.7` on 2026-07-30.

| Month | Commits |
| --- | ---: |
| 2026-04 | 41 |
| 2026-05 | 147 |
| 2026-06 | 29 |
| 2026-07 | 184 |
| 2026-08 | 37 |
| 2026-09 | 0 |
| 2026-10 (through Oct 23) | 113 |

July 2026 is the peak month, driven by the Settings dialog, custom providers, Neon Managed Auth, the pi-protocol extraction, and the legacy Function runtime. October 2026 is the second peak, driven by Cloudflare/Neon hardening, the Durable Object runtime, and dependency/audit remediation.

### Recent churn hotspots (last 90 days)

| File | Changes |
| --- | ---: |
| `pnpm-lock.yaml` | 29 |
| `apps/web/package.json` | 21 |
| `package.json` | 18 |
| `docs/wiki/deployment.md` | 14 |
| `apps/web/src/lib/pi/server-runtime.ts` | 14 |
| `AGENTS.md` | 14 |
| `apps/web/src/routes/api/chat/providers.ts` | 13 |
| `apps/web/src/lib/db/occ-instances.ts` | 13 |
| `pnpm-workspace.yaml` | 12 |
| `apps/web/src/lib/pi/runtime/session-factory.ts` | 12 |
| `apps/web/src/lib/pi/runtime/openai-chat-completions-provider.ts` | 12 |
| `packages/pi-protocol/src/chat-protocol.ts` | 10 |
| `apps/web/src/lib/pi/durable/spike-harness.ts` | 9 |
| `apps/web/src/lib/deployment/readiness.ts` | 9 |
| `.github/workflows/cloudflare.yml` | 9 |

Provider configuration and the hosted runtime are the two most active code areas. Dependency plumbing and deployment hardening follow.

## Bot-attributed commits

89 of 551 commits (16.2%) have a bot author or co-author. The count matches `factory-droid`, `dependabot`, `github-actions`, `copilot`, or any identifier ending in `[bot]` in the author name or commit body.

This is a lower bound on AI-assisted work. Inline assistants and agents that do not add a trailer leave no trace in Git history. The number also mixes dependency bumps, automated reviews, and substantial agent-authored changes, so it should not be read as a productivity metric.

## Complexity

### Largest source files

| File | Lines |
| --- | ---: |
| `.pi/extensions/vendor/subagents/index.ts` | 1,018 |
| `apps/web/src/lib/db/workspace-provenance.ts` | 908 |
| `apps/web/src/lib/pi/durable/spike-harness.ts` | 875 |
| `apps/web/src/lib/workspace/bootstrap-agent-workspace.ts` | 836 |
| `apps/web/src/lib/db/workspace-projection.ts` | 822 |
| `apps/web/src/lib/workspace/workspace-semantic-parsers.ts` | 758 |
| `apps/web/src/lib/pi/durable/user-pi-durable.ts` | 753 |
| `.pi/extensions/vendor/filechanges/index.ts` | 744 |
| `packages/hax-design/src/components/sidebar.tsx` | 729 |
| `packages/hax-design/src/components/openui/openui-library.tsx` | 723 |
| `apps/web/src/lib/pi/server-runtime.ts` | 709 |
| `apps/web/src/lib/workspace/__tests__/workspace-semantic-parsers.test.ts` | 706 |
| `apps/web/src/lib/pi/run-provenance.ts` | 696 |

Two of the largest files are vendored Pi extensions. The largest first-party files are workspace provenance, the Durable Object spike harness, workspace bootstrap, and the workspace projection.

### Dependency footprint

| Manifest | Direct dependencies |
| --- | ---: |
| Root `package.json` | 19 |
| `apps/web/package.json` | 55 |
| `packages/hax-design/package.json` | 35 |
| `packages/pi-protocol/package.json` | 8 |

`pnpm-workspace.yaml` carries 15 dependency overrides, each with a reason and a review date of 2027-01-16. Most are security floors or deduplication pins.

### Debt markers

There are 4 TODO/FIXME/HACK/XXX markers in the audited source. The oldest is a `TODO(PR 3: ...)` note in `apps/web/src/lib/pi/__tests__/chat-event-contract.test.ts`, which pins today's event-sequence behavior so a later change can update it deliberately.

The low marker count reflects a preference for issue tracking and explicit tests over long-lived inline notes, not an absence of follow-up work.

## Method notes

- Line counts use `wc -l` on `.ts`, `.tsx`, and `.css` files, excluding `routeTree.gen.ts`.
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
