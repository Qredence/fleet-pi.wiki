# Lore

Fleet Pi began on 2026-04-25 as a small Pi chat app and became a hosted agent workspace with two runtimes, a durable file layer, and a per-user sandbox. The dates below come from Git commits, tags, and file creation history. Where the reason for a change is not recorded, the text hedges.

## Eras

### The first chat app (April 2026)

The initial commit `8c57359` on 2026-04-25 added the TanStack Start app, the chat UI, and the first Pi integration. Plan mode followed two days later in `5caa561` (2026-04-27). Tag `v0.0.1` shipped on 2026-04-29.

- The first UI was a single workspace shell with chat, not the later panel layout.
- Plan mode was part of the product from the first week, not a later add-on.
- The original repo also carried agent-mode experiments that were removed quickly; commit `2483263` on 2026-04-25 is titled "Refine chat UI and remove inactive agent mode".

### The adaptive workspace (May 2026)

May is the busiest early month: 147 commits. `agent-workspace/` and `.pi/extensions` first appear on 2026-05-01 (`42efef0`). The adaptive-workspace contract was codified on 2026-05-10 (`c1528bd`), alongside a chat-pipeline refactor (`ef8e0fc`) and the SQLite workspace projection foundation (`c915b00`, `435ea24`).

Daytona integration started on 2026-05-16 (`1dacaf2`) and was refined through several review-fix commits later in May. OpenUI inline rendering landed on 2026-05-20 (`b96c8f9`), and the first Neon Postgres session mirror on 2026-05-22 (`274466d`).

Tags `v0.2.0` (May 12), `v0.2.1` (May 15), `v0.3.0` (May 19), and `v0.4.0` (May 21) all landed in this stretch.

### Settings, RLS, and the hosted turn (June–July 2026)

June was quiet by commit count (29), then July exploded to 184. The Settings dialog, Daytona provider, and Postgres RLS landed on 2026-07-03 (`62ecf55`). Security hardening for the then-Vercel deployment followed on 2026-07-09 and 2026-07-10, including session isolation fixes and owner-only mirror rules.

`packages/pi-protocol` was extracted on 2026-07-18 (`9d473c8`). The same day's work introduced Neon Managed Auth and the legacy chat Function runtime on 2026-07-19 (`e6a7f0d`). The UI had already been consolidated into `@workspace/hax-design` on 2026-06-10 (`c02fc38`), which established the adapter rule that routes compose the package and never own components.

Tags `v0.5.0` (June 10), `v0.5.2` (July 18), `v0.5.5` (July 25), `v0.5.6` (July 29), and `v0.5.7` (July 30) cover this era.

### Custom providers and local storage (August 2026)

August added 37 commits, mostly around provider configuration. Named OpenAI Chat Completions instances and general custom providers landed on 2026-08-03 (`c395203`, `ac92511`, `6f64201`). The local custom-provider file store followed on 2026-08-05 (`b40b512`, `e386e6e`). Runtime reuse and chat chrome refinements landed on 2026-08-02 (`823442f`).

No tags were cut after `v0.5.7`. September 2026 has no commits on `main`.

### The Durable Object era (October 2026)

October is the second-busiest month (113 commits through October 23). The per-user Durable Object harness appeared on 2026-10-13 (`ab10306`). Hosted transcripts moved to `UserPiDurable`, with Neon becoming a fail-open projection, as recorded in the October addendum to `docs/adr/0004-user-controlled-transcript-deletion.md`.

The month also brought Cloudflare/Neon preview isolation, rate limits, a Worker entry wrapper for request-scoped pools, dependency floors, and a broad audit remediation on 2026-10-23 (`134394e`). Vercel was formally retired; `docs/adr/0002` was superseded on 2026-10-13.

## Longest-standing features

| Feature | First appeared | Still used |
| --- | --- | --- |
| Chat shell and routes | 2026-04-25 (`8c57359`) | Yes |
| Plan mode | 2026-04-27 (`5caa561`) | Yes, expanded with Harness mode |
| Agent workspace and extensions | 2026-05-01 (`42efef0`) | Yes, now a versioned contract |
| Workspace projection | 2026-05-10 (`c915b00`) | Yes, local SQLite and hosted projection |
| Daytona sandbox | 2026-05-16 (`1dacaf2`) | Yes, per-user BYOK on Workers |
| OpenUI inline rendering | 2026-05-20 (`b96c8f9`) | Yes, with a component library and signatures |
| Neon session mirror | 2026-05-22 (`274466d`) | Yes, now fail-open on hosted |
| Settings dialog and provider UI | 2026-07-03 (`62ecf55`) | Yes, extended with custom providers |
| Durable Object runtime | 2026-10-13 (`ab10306`) | Yes, canonical hosted transcript |

The chat shell and plan mode have survived every architecture change. The workspace and mirror have survived changes to their storage engines, which is the point of keeping files canonical.

## Deprecated and retired

| Item | Introduced | Retired | Replaced by |
| --- | --- | --- | --- |
| Vercel deployment target | Before July 2026 | 2026-10-13 | Cloudflare Workers (ADR 0002 superseded) |
| Stock `npm:@daytona/pi` | Early sandbox work | Replaced by the web adapter | `.pi/extensions/daytona-sandbox.ts` |
| `pnpm chat:maintain` | Mirror maintenance era | 2026-10-16 (NEON-011) | Neon autovacuum reloptions and `chat:purge` |
| Legacy ownerless mirror rows | Early Neon mirror | Quarantined, then purged with approval | Owner-only rows under RLS |
| Vercel-specific analytics and build paths | July 2026 | October 2026 | PostHog browser analytics and the Cloudflare build |
| `.bolt` directory | Early tooling | Deleted 2026-10-21 | Current toolchain |

The durable spike route is not deprecated, but it is diagnostic: `POST /api/chat/durable-spike` is served only when `FLEET_PI_DURABLE_SPIKE=1` and should stay unset in production.

## Major rewrites

### UI consolidation into hax-design

Before 2026-06-10, components lived closer to the app. Commit `c02fc38` consolidated all UI into `@workspace/hax-design` and made the app a composer of exports. This is why `apps/web/src/components/` does not exist.

### Protocol extraction

`packages/pi-protocol` was extracted on 2026-07-18. The old `agent-elements/chat-types.ts` remains as a deprecated re-export. The extraction also hardened OpenAI Chat Completions registration, which set up the later custom-provider work.

### Chat pipeline and plan mode refactor

The 2026-05-10 commits (`ef8e0fc`, `b36bf85`) restructured the chat pipeline, plan mode handoff, and Pi extensions. The plan parser and state machine that survive today date from this period.

### Vercel to Cloudflare

The hosted target moved from Vercel to Cloudflare Workers. The trust-zone model, preview isolation, and Worker request-scope handling replaced Vercel preview assumptions. ADR 0002 records the original decision and its supersession.

### JSONL to Durable Object

Hosted transcripts moved from ephemeral JSONL plus Neon recovery to the per-user `UserPiDurable` SQLite store. Neon remains for auth, settings, providers, and a projection. This is the largest architectural change in the repository's short history, and it is still being hardened in October 2026.

### Auth cutover

Local Better Auth remains for development, but hosted identity moved to Neon Managed Auth. The migration required disabling RLS on identity tables, adding JWKS bearer verification, and remapping user ids. `pnpm remap-auth-user-ids` and `pnpm quarantine-orphan-sessions` are the repair tools.

## Growth trajectory

- **April 2026:** 1 app, 1 UI surface, 41 commits, first tag.
- **May 2026:** workspace, Daytona, OpenUI, and the session mirror; 147 commits; four tags.
- **June–July 2026:** Settings, RLS, protocol extraction, Managed Auth, legacy Function; 184 commits in July.
- **August 2026:** custom providers and local provider storage; 37 commits.
- **September 2026:** no commits on `main`.
- **October 2026:** Durable Object runtime, Cloudflare/Neon hardening, dependency and audit work; 113 commits through October 23.

The codebase grew from a chat shell into roughly 102,000 lines across the audited source areas, with about 36,000 lines of tests. The package count stayed small: one app and two shared packages. The complexity moved into runtime boundaries and persistence, not into more packages.

## Related pages

- [By the numbers](by-the-numbers)
- [Fun facts](fun-facts)
- [Architecture](overview--architecture)
- [Design decisions](background--design-decisions)
- [Migration context](background--migration-context)
