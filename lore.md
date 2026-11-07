# Lore

Fleet Pi began on 2026-04-25 as a small Pi chat app and became a hosted agent workspace with a durable file layer and a per-user sandbox. For a stretch it carried two chat runtimes, the Cloudflare Worker and a Neon Function; since 2026-10-26 there is one deployable unit again. The dates below come from Git commits, tags, and file creation history. Where the reason for a change is not recorded, the text hedges.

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

`packages/pi-protocol` was extracted on 2026-07-18 (`9d473c8`). The same day's work introduced Neon Managed Auth and the legacy chat Function runtime on 2026-07-19 (`e6a7f0d`); the Function was retired on 2026-10-26. The UI had already been consolidated into `@workspace/hax-design` on 2026-06-10 (`c02fc38`), which established the adapter rule that routes compose the package and never own components.

Tags `v0.5.0` (June 10), `v0.5.2` (July 18), `v0.5.5` (July 25), `v0.5.6` (July 29), and `v0.5.7` (July 30) cover this era.

### Custom providers and local storage (August 2026)

August added 37 commits, mostly around provider configuration. Named OpenAI Chat Completions instances and general custom providers landed on 2026-08-03 (`c395203`, `ac92511`, `6f64201`). The local custom-provider file store followed on 2026-08-05 (`b40b512`, `e386e6e`). Runtime reuse and chat chrome refinements landed on 2026-08-02 (`823442f`).

No tags were cut after `v0.5.7`. September 2026 has no commits on `main`.

### The Durable Object era (October 2026)

October is the second-busiest month (116 commits). The per-user Durable Object harness appeared on 2026-10-13 (`ab10306`). Hosted transcripts moved to `UserPiDurable`, with Neon becoming a fail-open projection, as recorded in the October addendum to `docs/adr/0004-user-controlled-transcript-deletion.md`.

The month also brought Cloudflare/Neon preview isolation, rate limits, a Worker entry wrapper for request-scoped pools, dependency floors, and a broad audit remediation on 2026-10-23 (`134394e`). Vercel was formally retired; `docs/adr/0002` was superseded on 2026-10-13.

### The Oxc migration and hosted-only runtime (October–November 2026)

The era opens at the end of October. On 2026-10-26 the Neon Function chat runtime was retired (`9757bf98`), which left `apps/web` as the only deployable and the Durable Object as the only hosted chat path. The same change consolidated modules and renamed the durable spike files: `apps/web/src/lib/pi/durable/spike-harness.ts` became `apps/web/src/lib/pi/durable/hosted-harness.ts`, and `apps/web/src/lib/pi/durable/spike-env.ts` became `apps/web/src/lib/pi/durable/hosted-sandbox-env.ts`.

November 2026 holds 37 commits through November 7, and most of them are toolchain work. The lint and format stack moved off ESLint and Prettier onto Oxc, delivered as a numbered PR sequence on 2026-11-01:

- `6cc5e3de` (PR 0) installed `vite-plus` and captured the audit baseline, so the incoming finding count was measured before any rule changed.
- `02ae316f` (PR 1) added the root `vite.config.ts` `fmt` block and handed import order and Tailwind class order to Oxfmt. `a69660e0` re-sorted imports and `ccc55f94` applied the remaining formatting drift; `a82f90a8` extended formatting to first-party `.pi/extensions` while keeping vendored trees excluded.
- `426766ad` (PR 2) added the `lint` block and cleared its findings, porting the old complexity and size ceilings and the two restricted-import policies.
- `7e533f18` (PR 3) moved to TypeScript 7 and replaced `tsx` with `vpx` for TypeScript scripts.
- `fe5d5d1d` (PR 4) deleted `eslint.config.js`, `apps/web/eslint.config.js`, `packages/hax-design/eslint.config.ts`, `.prettierrc`, and `.prettierignore`.
- `9e5685bc` (PR 5) finished the type-aware suppressions and recorded the migration.

The migration changed the shape of the rules as well as their host. `@typescript-eslint/naming-convention` did not port, so naming became review policy in `AGENTS.md`. Oxlint runs `correctness: "error"` and `suspicious: "warn"` without `--deny-warnings`, so warnings stay advisory. A new guard, `pnpm guard:no-eslint-prettier`, fails CI if ESLint or Prettier config reappears, and `.syncpackrc` bans the packages themselves.

The month also brought a second CI provider. `0c2fbf88` added the CircleCI validation pipeline on 2026-11-01, `6687c21f` gave the slow steps quiet-period timeouts and the pnpm store a fallback cache key, and `7262f466` added the approval-gated deployment lane while dropping a duplicate pipeline. CircleCI mirrors the GitHub Actions gates, adds `deploy-readiness` on every push, and holds a production redeploy behind a manual approval so it cannot race the automatic deploy. `.circleci/rollback.yml` is trigger-less and starts only by hand.

On 2026-11-02 a Dependabot tooling group bumped 17 packages (`fdf4b50b`). OpenUI moved to lang 1.1 on 2026-11-07 (`46ca6b52`), which raised `@openuidev/lang-core` to ^1.1.0 and `@openuidev/react-lang` to ^1.1.0. The prompt rules changed with it: one action is a bare step, several actions run in order inside `Action([...])`, generated UI cannot call host tools, and `@OpenUrl` is ignored. `40ed4507` dropped the unused OpenUI JSON schema from the prompt spec and `a4e1a2fe` removed the last unused durable projection helper.

November also carried security hardening in the release-gate scripts. `03912969`, `50ac24b1`, and `11b5b4ef` changed `scripts/verify-neon-backend.mjs` to delete the inherited `PATH`, rebuild the child `PATH` from fixed directories, and resolve pinned binaries by absolute path, so a caller cannot substitute the `neon` or `pnpm` binary during verification. Separately, `60a7e857` removed backtracking patterns from resource-path scanning in `packages/hax-design/src/components/fleet-pi/pi/config-panel/shared/settings-resource-path.ts`, and `3aa4fa45` preserved local binary paths while scanning resource markers in the same module.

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
| ESLint and Prettier toolchain | Before July 2026 | 2026-11-01 (`fe5d5d1d`) | Oxlint and Oxfmt through `vite-plus` |
| Neon Function chat runtime | 2026-07-19 (`e6a7f0d`) | 2026-10-26 (`9757bf98`) | The `UserPiDurable` Durable Object inside the `fleet-pi-web` Worker |
| `POST /api/chat/durable-spike` and `FLEET_PI_DURABLE_SPIKE` | October 2026 | 2026-10-26 (`9757bf98`) | The hosted harness, always on, with no flag gate |
| Spike naming for the durable harness | 2026-10-13 | 2026-10-26 (`9757bf98`) | `hosted-harness.ts` and `hosted-sandbox-env.ts` |

The Neon Function was introduced on 2026-07-19 alongside Neon Managed Auth, when the hosted app still needed a separate server runtime beside the Worker. `functions/chat.ts` was a five-line entry that delegated to `handleChatRuntimeRequest`, and the client reached it through `VITE_FLEET_PI_CHAT_RUNTIME_URL`. The Durable Object path made the Function redundant, and the 2026-10-26 change removed the entry, the router, the `"neon-function"` auth surface, and the runtime-URL resolver together. The repository has had one deployable unit since then.

## Major rewrites

### UI consolidation into hax-design

Before 2026-06-10, components lived closer to the app. Commit `c02fc38` consolidated all UI into `@workspace/hax-design` and made the app a composer of exports. This is why `apps/web/src/components/` does not exist.

### Protocol extraction

`packages/pi-protocol` was extracted on 2026-07-18. The `agent-elements/chat-types.ts` re-export survived for a while as a compatibility path and was later deleted, so chat types now come only from `@workspace/pi-protocol/chat-types`. The extraction also hardened OpenAI Chat Completions registration, which set up the later custom-provider work.

### Oxc toolchain

ESLint and Prettier were replaced by Oxlint and Oxfmt through `vite-plus`. The reason recorded in the commits is consolidation: one static-analysis host at the repository root in `vite.config.ts`, rather than three ESLint configs plus a Prettier config and two plugins. Import order and Tailwind class order moved to Oxfmt, and naming moved out of lint into review policy in `AGENTS.md`.

### Chat pipeline and plan mode refactor

The 2026-05-10 commits (`ef8e0fc`, `b36bf85`) restructured the chat pipeline, plan mode handoff, and Pi extensions. The plan parser and state machine that survive today date from this period.

### Vercel to Cloudflare

The hosted target moved from Vercel to Cloudflare Workers. The trust-zone model, preview isolation, and Worker request-scope handling replaced Vercel preview assumptions. ADR 0002 records the original decision and its supersession.

### JSONL to Durable Object

Hosted transcripts moved from ephemeral JSONL plus Neon recovery to the per-user `UserPiDurable` SQLite store. Neon remains for auth, settings, providers, and a projection. This is the largest architectural change in the repository's short history, and it was still being hardened through October 2026.

### Neon Function to Worker only

The hosted chat path ran twice. The Worker served the app and a Neon Function served the stream, selected at runtime through `VITE_FLEET_PI_CHAT_RUNTIME_URL`. Commit `9757bf98` on 2026-10-26 removed the Function entry, its router, its auth surface, and the URL resolver. The Durable Object had already become the canonical transcript, so a second entry point added deployment and auth shapes without adding capability.

### Auth cutover

Local Better Auth remains for development, but hosted identity moved to Neon Managed Auth. The migration required disabling RLS on identity tables, adding JWKS bearer verification, and remapping user ids. `pnpm remap-auth-user-ids` and `pnpm quarantine-orphan-sessions` are the repair tools.

## Growth trajectory

- **April 2026:** 1 app, 1 UI surface, 41 commits, first tag.
- **May 2026:** workspace, Daytona, OpenUI, and the session mirror; 147 commits; four tags.
- **June–July 2026:** Settings, RLS, protocol extraction, Managed Auth, legacy Function; 184 commits in July.
- **August 2026:** custom providers and local provider storage; 37 commits.
- **September 2026:** no commits on `main`.
- **October 2026:** Durable Object runtime, Cloudflare/Neon hardening, dependency and audit work, Neon Function retirement; 116 commits.
- **November 2026:** Oxc toolchain migration, CircleCI lane, OpenUI lang 1.1; 37 commits through November 7.

The codebase grew from a chat shell into roughly 101,000 lines across the audited source areas, with about 34,000 lines of tests. The package count stayed small: one app and two shared packages, and since 2026-10-26 one deployable unit. The complexity moved into runtime boundaries and persistence, not into more packages. Total commits stand at 591: 544 non-merge and 47 merge, with 10 tags from `v0.0.1` to `v0.5.7`.

## Related pages

- [By the numbers](by-the-numbers)
- [Fun facts](fun-facts)
- [Architecture](overview--architecture)
- [Design decisions](background--design-decisions)
- [Migration context](background--migration-context)
