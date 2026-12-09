# Background

Active contributors: Zachary Bensalem

This section explains why Fleet Pi looks the way it does: the decisions that were recorded, the hazards that shaped them, and the migrations whose leftovers are still visible in the tree. It is context for contributors, not a contract. Where a page here disagrees with executable code or an accepted ADR, the code and the ADR win (see `docs/adr/0005-authority-of-domain-and-architecture-records.md`).

## What is in this section

| Page | Question it answers |
| --- | --- |
| [Design decisions](background--design-decisions) | Which choices were deliberate, what problem each solved, and what it costs to keep them |
| [Pitfalls](background--pitfalls) | What breaks when a rule is ignored, and which guardrail catches it |
| [Migration context](background--migration-context) | What each past migration replaced, and which remnants still sit in the code |

The three pages are meant to be read in that order for a new contributor, and in any order when you are debugging a specific surprise. [Design decisions](background--design-decisions) is the only one that can be cited in review as a reason; the other two describe consequences.

## How the material was gathered

Three kinds of evidence feed these pages, in descending authority:

1. **Executable contracts.** Types, schemas, migrations, and runtime checks in `apps/web/src/`, `packages/pi-protocol/src/`, and `packages/hax-design/src/`.
2. **Accepted ADRs.** `docs/adr/0001-agent-workspace-as-canonical-adaptive-state.md` through `docs/adr/0005-authority-of-domain-and-architecture-records.md`. `docs/adr/0002` is explicitly superseded.
3. **Repo memory and prose.** `CONTEXT.md`, `agent-workspace/memory/project/*.md`, `docs/daytona.md`, `docs/adaptive-workspace.md`, `docs/runtime-sdk-integration.md`, `CHANGELOG.md`, and the operational notes in `docs/wiki/`.

Repo memory is operational recall, not specification. Several entries there are marked resolved, and one cites a test path (`apps/web/src/lib/pi/workspace-memory-index.spec.ts`) that has since moved to `apps/web/src/lib/pi/__tests__/workspace-memory-index.test.ts`. When memory and code disagree, the code is current and the memory entry is stale. The same rule applies to `docs/wiki/`: three pages there still describe the retired colocated `*.spec.ts` convention, and `docs/wiki/overview/glossary.md` still lists `vercel-production` and `vercel-preview` trust zones that no longer exist.

## Reading order

If you are new to the project, read [Design decisions](background--design-decisions) first. It names the five accepted ADRs and the six non-ADR choices that explain most of the directory layout. Then read [Pitfalls](background--pitfalls) before touching anything under `apps/web/src/lib/db/`, `.pi/settings.json`, `templates/agent-workspace/`, or the Daytona adapters.

If you are tracing a specific line of code and wondering why it looks historical, go to [Migration context](background--migration-context). It lists the eight transitions whose residue is still visible: Vercel to Cloudflare, the Neon Function runtime to `UserPiDurable`, JSONL-only transcripts to JSONL plus Durable Object, colocated `.spec.ts` tests to `__tests__/`, ESLint and Prettier to Vite+ Oxfmt and Oxlint, unversioned workspace seeding to `templates/agent-workspace/`, the legacy Daytona mount to `/home/daytona/agent-workspace`, and the repeated Neon Data API revocations.

## How the pieces relate

```mermaid
graph TD
    ADR1["ADR-0001 canonical adaptive state"] --> WS["agent-workspace/ contract"]
    ADR2["ADR-0002 trust zones (superseded)"] --> TZ["deployment/trust-zone.ts"]
    ADR3["ADR-0003 owner-only mirror"] --> RLS["pi_* RLS + fleet_pi_app"]
    ADR4["ADR-0004 transcript deletion"] --> DEL["tombstones + DO deleteAll"]
    ADR5["ADR-0005 record authority"] --> DOC["CONTEXT.md + wiki"]
    WS --> TEMPLATE["templates/agent-workspace/"]
    TZ --> READY["readiness.ts + preview isolation"]
    RLS --> DB["apps/web/src/lib/db/"]
    DEL --> DO["durable/user-pi-durable.ts"]
    TEMPLATE --> SEED["sandbox-prepare.ts"]
    DOC --> PIT["Pitfalls"]
    DB --> PIT
    DO --> PIT
```

The graph is not a dependency diagram. It maps each decision to the code that would have to change if the decision were reversed, which is the fastest way to tell whether a given file is load-bearing.

## What these pages deliberately omit

- **API shapes.** Request and response contracts belong in [API](api); duplicating them here would create a second, drifting source.
- **Current architecture.** [Overview](overview--architecture) describes the shape that exists now. This section describes why it took that shape, which sometimes means describing code that no longer runs.
- **Operational runbooks.** Promotion order and rollback live in [Deployment](deployment). A pitfall entry may name the failure mode, but it does not replace the runbook.
- **Per-file tours.** [Systems](systems) and [Apps](apps) cover behavior file by file. Background pages cite paths to prove a claim, not to index the tree.

If a claim here cannot be traced to a file you can open, treat it as suspect and check the source. Everything in these three pages was written against commit `6ada1cc1`, and a later change may have overtaken it.

## Related pages

- [Architecture](overview--architecture) for the current shape, not the history.
- [Glossary](overview--glossary) for terms that this section uses precisely.
- [Lore](lore) for the dated narrative of eras, tags, and rewrites.
- [By the numbers](by-the-numbers) for commit counts and churn that corroborate the eras.
- [Deployment](deployment) and [Security](security) for the operational view of the trust-zone work.
- [Cleanup opportunities](cleanup-opportunities) for the leftovers this section identifies as removable.
