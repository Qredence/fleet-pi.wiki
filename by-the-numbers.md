# By the numbers

Data collected on 2026-12-09 at commit `6ada1cc1` (branch `main`). Counts cover `apps/web/src`, `packages/hax-design/src`, `packages/pi-protocol/src`, and `.pi/extensions`, excluding the generated `routeTree.gen.ts` and `openui-signatures.ts`.

## Size

```mermaid
xychart-beta horizontal
    title "Lines by language"
    x-axis ["TypeScript", "TSX", "CSS"]
    y-axis "Lines" 0 --> 95000
    bar [88981, 18799, 752]
```

| Measure | Value |
| --- | ---: |
| TypeScript lines | 88,981 |
| TSX lines | 18,799 |
| CSS lines | 752 |
| Total TS/TSX lines | 108,543 |
| Non-test TS/TSX lines | 70,060 |
| Test lines | 38,366 |
| TS/TSX source files (excluding generated) | 678 |
| Test files (`*.test.ts[x]`, `*.e2e.ts`) | 238 |
| Workspaces | 3 (`apps/web`, `packages/hax-design`, `packages/pi-protocol`) |
| Tracked commits | 705 (110 merge commits) |
| Tags | 10, `v0.0.1` → `v0.5.7` |
| TODO/FIXME/HACK markers in `apps` + `packages` | 1 |

Test code is about 35% of the audited TS/TSX total and about 55% of the size of non-test code. That ratio is unusual for a product repo and reflects the security and tenancy work: auth gates, RLS, ownership, and sandbox paths all carry tests.

## Lines by area

| Area | Lines |
| --- | ---: |
| `apps/web/src/lib/pi` | 38,941 |
| `apps/web/src/lib/db` | 14,209 |
| `packages/hax-design/src/components/fleet-pi` | 8,951 |
| `packages/hax-design/src/components/agent-elements` | 8,394 |
| `apps/web/src/lib/daytona` | 6,430 |
| `apps/web/src/lib/workspace` | 5,981 |
| `apps/web/src/routes` | 4,685 |
| `.pi/extensions` | 4,138 |
| `packages/pi-protocol/src` | 2,521 |
| `apps/web/src/lib/deployment` | 2,512 |
| `apps/web/src/lib/auth` | 2,346 |
| `packages/hax-design/src/components/openui` | 1,346 |

The Pi runtime and database layers are two thirds of the server code. The UI splits roughly evenly between product shell and reusable chat surfaces.

## Activity

Commits per calendar month:

| Month | Commits |
| --- | ---: |
| 2026-04 | 41 |
| 2026-05 | 147 |
| 2026-06 | 29 |
| 2026-07 | 184 |
| 2026-08 | 37 |
| 2026-09 | 0 |
| 2026-10 | 116 |
| 2026-11 | 67 |
| 2026-12 | 84 |

The July and October peaks line up with two large projects: the hax-design consolidation and hosted-runtime work in July, and the Cloudflare Workers cutover plus pi-protocol extraction in October. September has no commits at all.

Tags and dates:

| Tag | Date |
| --- | --- |
| `v0.0.1` | 2026-04-29 |
| `v0.2.0` | 2026-05-12 |
| `v0.2.1` | 2026-05-15 |
| `v0.3.0` | 2026-05-19 |
| `v0.4.0` | 2026-05-21 |
| `v0.5.0` | 2026-06-10 |
| `v0.5.2` | 2026-07-18 |
| `v0.5.5` | 2026-07-25 |
| `v0.5.6` | 2026-07-29 |
| `v0.5.7` | 2026-07-30 |

No tag has been cut since 2026-07-30, even though the project has continued at high commit volume. Releases now appear to be tracked through CircleCI deploy records rather than git tags.

### Churn hotspots (last 90 days)

| Directory | File touches |
| --- | ---: |
| `apps/web/src/lib/pi` | 146 |
| `apps/web/src/lib/pi/runtime` | 120 |
| `apps/web/src/lib/pi/__tests__` | 116 |
| `apps/web/src/lib/db` | 100 |
| `apps/web/src/lib/pi/durable` | 87 |
| `apps/web/src/lib/pi/runtime/__tests__` | 82 |
| `apps/web/src/lib/db/__tests__` | 75 |
| `apps/web/src/lib/daytona` | 54 |
| `apps/web/src/lib/pi/durable/__tests__` | 51 |
| `apps/web/src/lib/deployment` | 44 |

The duplicate test rows are genuine: tests sit in `__tests__/` subdirectories, so churn counts both the directory and its tests.

## Bot-attributed commits

This counts commits whose message body has a `Co-authored-by: ... [bot]` trailer. It undercounts AI assistance, because inline assistants leave no trailer.

| Measure | Value |
| --- | ---: |
| Commits with bot co-author trailers | 29 |
| Total commits | 705 |
| Share | ~4% |

Automated dependency PRs (Dependabot) appear as ordinary merge commits and are not in the 29; counting those separately would push the automated share higher.

## Complexity

Largest source files (excluding generated files and tests):

| File | Lines |
| --- | ---: |
| `apps/web/scripts/generate-openapi.ts` | 1,192 |
| `apps/web/src/lib/pi/durable/hosted-harness.ts` | 988 |
| `apps/web/src/lib/workspace/bootstrap-agent-workspace.ts` | 912 |
| `apps/web/src/lib/db/workspace-provenance.ts` | 910 |
| `apps/web/src/lib/db/workspace-projection.ts` | 825 |
| `apps/web/src/lib/pi/durable/user-pi-durable.ts` | 812 |
| `apps/web/src/lib/workspace/workspace-semantic-parsers.ts` | 760 |
| `packages/hax-design/src/components/openui/openui-library.tsx` | 737 |
| `apps/web/src/lib/pi/server-runtime.ts` | 714 |

Six of the nine are server modules. `hosted-harness.ts` is the single largest runtime file and the most direct measure of hosted complexity. See [Complexity hotspots](cleanup-opportunities#complexity-hotspots).

## Test and CI footprint

| Measure | Value |
| --- | ---: |
| Vitest spec files | 229 |
| Playwright specs (`apps/web/e2e/*.e2e.ts`) | 9 |
| CI workflows in `.github/workflows` | 6 (`ci`, `cloudflare`, `e2e`, `qa`, `neon_workflow`, `release`) |
| CircleCI configs | 4 (`config`, `test-suites`, `rollback`, `info`) |
| Postgres migration modules | 24 |

Related: [Architecture](overview--architecture) · [Lore](lore) · [Cleanup opportunities](cleanup-opportunities) · [Reference: dependencies](reference--dependencies)
