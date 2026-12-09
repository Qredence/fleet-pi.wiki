# Migration context

Active contributors: Zachary Bensalem

Fleet Pi changed hosting providers, transcript owners, test layout, and tooling inside eight months. Each transition left code behind: a rename, a compatibility branch, or a module deliberately no longer wired in. This page records the eight transitions still visible so a reader can tell an artifact from an intention.

| Transition | Before | After | Residue |
| --- | --- | --- | --- |
| Host | Vercel | Cloudflare Workers | ADR-0002 header, `.vercel` ignores |
| Chat runtime | Neon Function | `UserPiDurable` | Fail-closed mirror flag named for the retired path |
| Transcript | JSONL only | JSONL plus Durable Object | Two id formats, recovery-from-mirror path |
| Tests | Colocated `.spec.ts` | `__tests__/` directories | Vitest still accepts `.spec.ts`; three docs pages still describe it |
| Lint and format | ESLint plus Prettier | Vite+ Oxfmt and Oxlint | Guard script, syncpack bans, advisory rules |
| Seeding | Whole-repo sparse clone | `templates/agent-workspace/` plus `.fleet/` state | Legacy blob quarantine, `.fleet/seed-revision` |
| Daytona mount | `/home/daytona/fleet-pi` | `/home/daytona/agent-workspace` | `LEGACY_SANDBOX_ROOT` cleanup |
| Data API exposure | Granted | Revoked repeatedly | Four revoke modules, one deliberately unwired |

The timeline below shows the order these transitions landed. The sections after it cover each in turn.

```mermaid
graph LR
    V["Vercel host<br/>until 2026-10-13"] --> CF["Cloudflare Workers"]
    FN["Neon Function chat"] --> DO["UserPiDurable<br/>2026-10-14"]
    JSONL["JSONL transcripts"] --> BOTH["JSONL + Durable Object"]
    SPEC["colocated .spec.ts"] --> TESTS["__tests__/<br/>2026-10-15"]
    ESL["ESLint + Prettier"] --> VP["Vite+ Oxfmt/Oxlint<br/>2026-11-01"]
    SEED["repo self-seed"] --> TPL["versioned template<br/>2026-11-10"]
    MOUNT["/home/daytona/fleet-pi"] --> NEW["/home/daytona/agent-workspace"]
    API["Data API grants"] --> REV["revoked every migrate"]
    CF --> DO
    DO --> BOTH
```

## Vercel to Cloudflare

**Before.** The app ran on Vercel with `vercel-production` and `vercel-preview` trust zones.

**What replaced it.** Commit `0acd9688` (2026-10-09) and `383ac193` (2026-10-10) moved the app; `e5631da4` (2026-10-13) retired Vercel as a deploy host; `385aa2c5` (2026-10-13) removed `@vercel/nft` and dead trust-zone exports; `11b8398f` (2026-10-13) isolated preview Workers from production Neon.

**Remnants.**

- `docs/adr/0002-vercel-neon-deployment-trust-zones.md` keeps its Vercel filename and a rewritten header: "Superseded 2026-10-13. Originally accepted 2026-07-10 for Vercel. Cloudflare Workers is the only host." The body still treats zones as the load-bearing idea.
- `apps/web/src/lib/deployment/trust-zone.ts` resolves `local`, `cloudflare-production`, and `cloudflare-preview`; no Vercel string survives there. The only remaining `vercel-production` mention in the repository is a stale row in `docs/wiki/overview/glossary.md`.
- `.gitignore`, `apps/web/.gitignore`, and `scripts/guard-no-eslint-prettier.mjs` still list `.vercel`.
- `.env.example` retains three Vercel↔Neon comments. One describes an `NEON_AUTH_URL` fallback still live in `apps/web/src/lib/auth/`, so only the prose is historical.
- `vercel-ai-gateway` appears in `packages/pi-protocol/src/provider-catalog.ts`, `apps/web/src/lib/daytona/secret-hosts.ts`, `apps/web/src/lib/pi/durable/durable-model-resolve.ts`, and `packages/hax-design/src/components/fleet-pi/pi/config-panel/shared/provider-metadata.ts`. That is a model provider, not a host, and it stays.

## Neon Function to `UserPiDurable`

**Before.** A serverless "Neon Function" chat backend ran alongside the Vercel deployment. `FLEET_PI_CHAT_RUNTIME_URL` selected it; that name now appears only in `docs/releases/RELEASE_NOTES_v0.5.5.md`.

**What replaced it.** `UserPiDurable`, a per-user Durable Object class. `ab103069` (2026-10-13) opened the pi-durable harness on the object; `d029dc92` (2026-10-14) cut hosted Agent chat over; `9757bf98` (2026-10-26) retired the Function runtime.

**Remnants.**

- `apps/web/src/lib/deployment/trust-zone.ts` still exports `shouldFailClosedOnFunctionMirrorWrite()`. The name is from the Function era; the behavior is current. On `FLEET_PI_DEPLOYMENT=cloudflare` a failed mirror sync fails the turn, because the JSONL file lives under `/tmp/.fleet/sessions/<userId>` and the mirror is the only durable copy.
- `apps/web/src/lib/pi/session-paths.ts` keeps `HOSTED_EPHEMERAL_SESSION_BASE` for it.
- `CHANGELOG.md` still says "legacy JSONL sessions" can "still use the Neon Function", which the October consolidation removed.

## JSONL-only to JSONL plus Durable Object

**Before.** Every conversation was a Pi JSONL file on disk; the Neon mirror copied it.

**What replaced it.** New hosted conversations get `durable:` ids and live in Durable Object SQLite through `@earendil-works/pi-durable` 1.2.0. `46718a1a` (2026-10-15) made the object the hosted transcript and dropped the session-blob client. `object-storage.ts`, `session-blob-store.ts`, and `@aws-sdk/client-s3` are gone.

**Remnants.**

- Two id formats coexist by design. `apps/web/src/lib/pi/durable/durable-session.ts` owns `DURABLE_SESSION_PREFIX`, `isDurableSessionId`, and `isLegacyChatSession`; every session route branches on them.
- Recovery exists only for the legacy path. `apps/web/src/lib/db/pi-session-recovery.ts` rebuilds a JSONL file from mirror rows after an isolate restart. There is no equivalent for `durable:` ids, because the object is durable.
- `CHANGELOG.md` records the removal under "Session blob client".

## Colocated `.spec.ts` to `__tests__/`

**Before.** Unit tests sat next to their subject as `*.spec.ts`; commit `0b713ddf` shows the pattern at `apps/web/src/lib/pi/plan-state.spec.ts`.

**What replaced it.** `__tests__/` directories, in `48d0fa6e` (2026-10-15, "move colocated unit tests into __tests__/ and split chat e2e flows"). There are zero `*.spec.ts` files under `apps/`, `packages/`, or `.pi/` today.

**Remnants.**

- `apps/web/vitest.config.ts` still includes `src/**/*.{test,spec}.ts` in `include` and coverage patterns, so a new `.spec.ts` would run despite the convention.
- Three documentation pages still describe the retired convention: `docs/wiki/how-to-contribute/development-workflow.md`, `docs/wiki/how-to-contribute/patterns-and-conventions.md`, and `docs/wiki/how-to-contribute/testing.md`.
- `agent-workspace/memory/project/architecture.md` and `known-issues.md` cite `apps/web/src/lib/pi/workspace-memory-index.spec.ts`, which no longer exists. The live files are `apps/web/src/lib/pi/workspace-memory-core.ts` and `apps/web/src/lib/pi/__tests__/workspace-memory-index.test.ts`.

## ESLint and Prettier to Vite+ Oxfmt and Oxlint

**Before.** Per-workspace ESLint configs plus Prettier, with `prettier-plugin-tailwindcss` for class order and an `import/order` rule.

**What replaced it.** `vite-plus` hosting Oxfmt and Oxlint, configured only in the root `vite.config.ts`. Commits `02ae316f` and `a69660e0` (2026-11-01) installed it and re-sorted imports; `f660227f` refreshed checks independently.

**Remnants.**

- `scripts/guard-no-eslint-prettier.mjs` fails CI if a retired config file reappears. Its header explains that dependency enforcement lives in `.syncpackrc` and that this script only watches files.
- `.syncpackrc` lists `eslint`, `prettier`, `prettier-plugin-tailwindcss`, `@tanstack/eslint-config`, and `typescript-eslint` as `isBanned`.
- The root `vite.config.ts` carries three advisory React rules (the retired config enabled zero React rules), documented in `agent-workspace/memory/project/known-issues.md` with a 60-finding burn-down.
- `pnpm lint` became `vp check --no-fmt` because the old spelling `turbo lint && vp lint .pi/extensions` never saw `scripts/`, `vite.config.ts`, or root `.mjs` files while CI ran `vp check`.
- Import ordering moved from an ESLint rule to Oxfmt's `sortImports`; Tailwind class ordering moved from the Prettier plugin to `sortTailwindcss`.

## Unversioned seeding to `templates/agent-workspace/`

**Before.** Daytona prepare sparse-cloned this repository's own `agent-workspace/` into every user volume, so new users inherited Fleet Pi team memory, reports, scratch scripts, and an enabled `explorator-agent.ts` extension. Seeding was also skipped forever once the `fleetPiSeedRev` sandbox label matched, so template changes never reached existing users.

**What replaced it.** `c529d1de` (2026-11-10, "seed user volumes from a versioned neutral template (#213)"). `templates/agent-workspace/` is neutral, `template.json` declares `version: 1`, and `SEED_TEMPLATE_VERSION` in `apps/web/src/lib/workspace/workspace-contract.ts` must match it. `apps/web/src/lib/workspace/__tests__/seed-template.test.ts` enforces the match and that the template stays free of team content. Applied state lives in `.fleet/` on the volume: `template-version`, `template/` (pristine copy), `template-updates/<version>/`.

**Remnants.**

- `templates/legacy-seed-blobs.txt` holds 250 frozen blob/path pairs from the old seed. `ensureAgentWorkspaceSeedCommand` in `apps/web/src/lib/daytona/sandbox-prepare.ts` quarantines a file into `.fleet-pi-quarantine/legacy-seed/` only when both path and content hash match, so user-edited files and identical content at unrelated paths stay put.
- `SEED_REVISION_RELATIVE_PATH` (`.fleet/seed-revision`) and the seed-revision labeling are still written by prepare, now supplementary to the template version rather than the skip condition.
- The legacy blob list records nine `policies/` paths. `policies/` was a top-level workspace section before policy files moved to `system/`; `docs/adaptive-workspace.md` states that it is not a current section, and `apps/web/src/lib/workspace/__tests__/workspace-semantic-parsers.test.ts` still classifies such paths as unknown.

## Legacy Daytona mount

**Before.** The durable volume mounted at `/home/daytona/fleet-pi` or `/home/daytona/fleet-pi/agent-workspace`, with a full repo checkout at `/home/daytona/fleet-pi`.

**What replaced it.** The volume mounts at `/home/daytona/agent-workspace` (`SANDBOX_WORKSPACE_ROOT`). `apps/web/src/lib/daytona/user-sandbox.ts` detects a sandbox whose mounts do not match and recreates the sandbox while keeping the volume. `apps/web/src/lib/daytona/sandbox-prepare.ts` deletes an ephemeral leftover `/home/daytona/fleet-pi` tree only when `mountpoint -q` says it is not a mount.

**Remnants.**

- `LEGACY_SANDBOX_ROOT` and `removeLegacySandboxRootsCommand` in `sandbox-prepare.ts` exist solely for this cleanup.
- `apps/web/src/lib/pi/mutation-tier.ts` exports `USER_VOLUME_ROOT = "/home/daytona/agent-workspace"` and `isInsideUserVolume`, used by headless project-trust decisions. Anything still written against the old path would fail that check and be treated as untrusted.
- `apps/web/src/lib/daytona/__tests__/sandbox-prepare.test.ts` and `user-sandbox.test.ts` assert both the removal and the "never delete a mount" rule.

## Data API revocation history

**Before.** Neon Data API roles (`authenticated`, `anonymous`) held grants on `pi_*` tables and could execute an ownership helper. Orphan live migrations named `20260720_pi_data_api_auth_*` re-granted privileges outside this repository's control.

**What replaced it.** A closed-beta posture: Data API off (`dataApi: false` in `neon.ts`), runtime on `fleet_pi_app` with transaction-scoped `app.current_user_id`, and four modules that strip the grants.

| Module | Role today |
| --- | --- |
| `apps/web/src/lib/db/chat-postgres-data-api-revoke.ts` | Ledger-gated, runs once. Historical. |
| `apps/web/src/lib/db/chat-postgres-data-api-revoke-again.ts` | Ledger-gated, runs once. Reverts the orphan live migrations. |
| `apps/web/src/lib/db/chat-postgres-data-api-revoke-reconcile.ts` | Not gated. Runs last on every `chat:migrate`; this is the live guarantee. |
| `apps/web/src/lib/db/chat-postgres-data-api-auth.ts` | Deliberately never wired. `chat-migrations.ts` says so in a comment, and the release gate fails if the import returns. |

`chat-postgres-ownership-execute-revoke.ts` handles the RPC half: Postgres grants `EXECUTE` to `PUBLIC` by default, so table revokes alone would leave `fleet_pi_check_session_owner` callable.

## How to read a remnant

Ask three questions in order.

1. Does an accepted ADR or executable contract depend on it? Then it is current and only its name is historical (`shouldFailClosedOnFunctionMirrorWrite`).
2. Is it guarded so it cannot affect new data? Then it is a cleanup candidate (`data-api-revoke`, `data-api-revoke-again`, `.vercel` ignore entries).
3. Is it prose contradicting the code? Then it is stale and should be corrected at the source, per ADR-0005. The `*.spec.ts` claims in `docs/wiki/how-to-contribute/` and the `vercel-production` row in `docs/wiki/overview/glossary.md` are in this class.

## Related pages

- [Design decisions](background--design-decisions) for the decisions these migrations implemented.
- [Pitfalls](background--pitfalls) for the failure modes that motivated several of them.
- [Lore](lore) for the dated narrative and commit-level detail.
- [Deployment](deployment) and [Security](security) for the current operational shape.
- [Cleanup opportunities](cleanup-opportunities) for the removals this page identifies.
