# Lore

A history of how Fleet Pi came to look the way it does. Dates come from commit timestamps and tags. Where the reason for a change is not visible in the commits, the text says so.

## Eras

### The first month (Apr 2026)

The repository starts on 2026-04-25 with a single `feat: initial commit`, followed the same day by `SECURITY.md` and a UI refinement that removed an "inactive agent mode". By the end of April it had a chat UI, Pi session handling, and a first plan-mode workflow (`5caa5618`, 2026-04-27). Tag `v0.0.1` landed on 2026-04-29.

The shape of the product is already visible in that month: a chat transcript, a mode concept with Plan as a first-class read-only mode, and a security posture document before there was much to secure.

### Tinkering under the hood (May 2026)

May is the busiest early month: 147 commits and four tags (`v0.2.0` through `v0.4.0`). Work concentrated on the agent runtime and workspace:

- `aa562ef7e` (2026-05-10) added the workspace health bootstrap contract, the ancestor of `bootstrap-agent-workspace.ts`.
- `da6ac92a` (2026-05-19) added the Daytona stateful sandbox runtime, which is why `v0.3.0` exists.
- Session handling was normalized and the event stream reshaped repeatedly.

This is also when the `agent-workspace/` directory became the agent's home rather than a scratch folder. The [agent workspace contract](primitives--agent-workspace-contract) hardened in later months, but the concept dates to May.

### Consolidation (Jun–Jul 2026)

June is quiet (29 commits), then July explodes with 184 commits and tags `v0.5.2`, `v0.5.5`, `v0.5.6`, and `v0.5.7`. Two structural moves dominate:

- `c02fc38b` (2026-06-10) consolidated all UI into `@workspace/hax-design` as the single source of truth, tagged `v0.5.0`. Before this, components were split between the app and the shared package.
- `9d473c82` (2026-07-18) extracted `packages/pi-protocol` and hardened the OpenAI Chat Completions provider, tagged `v0.5.2`.

July also brought the Artifacts panel, right-panel shell hardening, subagent tooling, and the first serious settings dialog work. The `v0.5.7` tag on 2026-07-30 is the last tag in the repository.

### The quiet month (Aug–Sep 2026)

August has 37 commits; September has none. August looks like a stabilization and dependency month rather than a feature month. Then the project goes silent for September.

### The Cloudflare cutover (Oct 2026)

October is the second-largest month (116 commits) and it is almost entirely a deployment rewrite:

- `0acd9688` and `383ac193` (2026-10-09/10) moved the web app onto Cloudflare Workers.
- `49062214` (2026-10-09) landed chat-mirror Neon migrations and preview-branch migration.
- `20b105e1` (2026-10-13) isolated deployed sessions and added custom-provider model discovery.
- `11b8398f` (2026-10-13) isolated preview Workers from production Neon.
- `e5631da4` (2026-10-13) retired Vercel as a deploy host. Cloudflare became the only target.
- `ab103069` (2026-10-13) opened the Pi Durable harness on the per-user Durable Object.
- `d029dc92` (2026-10-14) cut hosted Agent chat over to `UserPiDurable` (internally "Phase D").
- `46718a1a` and `ac07296e` made the Durable Object the hosted transcript and added forking from the latest entry.
- `9757bf98` (2026-10-26) retired the Neon Function chat runtime and consolidated modules.

That last commit matters: Fleet Pi briefly had a serverless "Neon Function" chat backend in addition to the Vercel path. The October consolidation removed both the Vercel host and the Neon Function runtime, leaving one hosted path on Workers.

### Tooling and template era (Nov–Dec 2026)

November and December are smaller but wide-ranging. Two themes:

- **Tooling.** `02ae316f` and `a69660e0` (2026-11-01) installed Vite+ with Oxfmt and Oxlint and moved import ordering to Oxfmt, retiring the ESLint/Prettier stack. `f660227f` refreshed repository checks independently of the product.
- **Workspace seeding.** `c529d1de` (2026-11-10) introduced the versioned neutral template at `templates/agent-workspace/`, including system policy files, memory stubs, and workspace skills. This is the change that made new user workspaces reproducible.
- **CI split.** `cc5d0146` made CircleCI the single production deployer, after a period where GitHub Actions and CircleCI both could deploy the Worker.
- **Integration work.** Neon Data API revocation reconciliation, the DO workspace store for users without Daytona keys, and the seed-template handover all landed in December.

## Longest-standing features

| Feature | First seen | Changes weathered |
| --- | --- | --- |
| Chat transcript with streaming events | Apr 2026 | Event union reshaped several times; still the core surface |
| Plan mode | Apr 2026 (`5caa5618`) | Split into `plan-mode.ts`, `plan-state.ts`, `plan-questionnaire.ts`; still read-only |
| `agent-workspace/` as durable home | May 2026 | Contracted, versioned, and given a seed template in Nov 2026 |
| Daytona sandbox | May 2026 (`da6ac92a`) | Rewritten as `resolveUserSandboxContext` with BYOK-only rules on Workers |
| Pi session JSONL | Apr 2026 | Still canonical for local and legacy sessions after the hosted cutover |

## Deprecated and removed

| Thing | Introduced | Removed | Replaced by |
| --- | --- | --- | --- |
| Vercel deployment host | Early 2026 | 2026-10-13 (`e5631da4`) | Cloudflare Workers |
| Neon Function chat runtime | 2026 | 2026-10-26 (`9757bf98`) | `UserPiDurable` Durable Object |
| "Inactive agent mode" UI | Initial commit | 2026-04-25 | The Agent/Plan/Harness modes that survived |
| Colocated `.spec.ts` test convention | Early 2026 | 2026-10 | `__tests__/` directories (moved with `48d0fa6e`) |
| ESLint + Prettier | Early 2026 | 2026-11-01 | Vite+ Oxlint/Oxfmt |
| `@vercel/nft` and Vercel trust-zone code | 2026 | 2026-10-13 (`385aa2c5`) | Cloudflare trust zones |

The Vercel-to-Workers move is the largest single rewrite in the repo's history. Two trust zones (`vercel-production`, `vercel-preview`) were renamed to Cloudflare equivalents, the deployment readiness gate was rewritten, and the preview workflow moved to label-gated Worker previews.

## Major rewrites

| Rewrite | When | Scale signal |
| --- | --- | --- |
| UI consolidation into `hax-design` | Jun 2026 | `c02fc38b`, 163 files, +8,982/−2,040 |
| `pi-protocol` extraction | Jul 2026 | `9d473c82` |
| Cloudflare Workers cutover | Oct 2026 | ~14 commits over one month, deployment docs rewritten |
| Hosted transcript moved to Durable Object | Oct 2026 | `d029dc92`, `46718a1a`, `user-pi-durable.ts` added |
| Module consolidation after audit | Oct 2026 | `9757bf98`, 392 files, +62,256/−120 |
| Versioned seed template | Nov 2026 | `c529d1de`, new `templates/agent-workspace/` tree |
| Tooling migration to Vite+ | Nov 2026 | `02ae316f`, `a69660e0`, plus reformat commits |

The October 26 consolidation is the largest diff by insertions (62k). It is mostly file moves and re-exports rather than new logic, which is why the line count is misleading.

## Growth trajectory

Fleet Pi was built by essentially one person over roughly eight months. The commit graph shows intense bursts separated by quiet weeks, consistent with solo development around a demanding day job. The product shape grew outward from the chat transcript: first modes and tools, then a workspace, then a UI library, then a wire protocol, then a hosted runtime, then a versioned seed template.

Two curves are worth noting:

- **Deployment confidence.** Each era added a gate: `SECURITY.md` in April, migrations in May, readiness checks with the Vercel path, then trust zones, preview isolation, and the CircleCI production deploy.
- **Agent autonomy.** The workspace moved from "a folder the agent writes to" to a contract with sections, mutation tiers, template versioning, and policy files the agent must read. That is a deliberate attempt to make self-modification reviewable.

Related: [By the numbers](by-the-numbers) · [Design decisions](background--design-decisions) · [Migration context](background--migration-context) · [Fun facts](fun-facts)
