# Migration context

Active contributors: Zachary Bensalem

Fleet Pi changed hosting, identity, transcript storage, sandbox layout, and its static-analysis toolchain within seven months. Some legacy paths remain on purpose. This page records what moved, what is still moving, and how to tell which world a piece of code belongs to.

## Status overview

| Migration | From | To | Status | Evidence |
| --- | --- | --- | --- | --- |
| Hosting | Vercel | Cloudflare Workers | Complete | `apps/web/src/server.ts`, ADR 0002 superseded |
| Identity | Local Better Auth | Neon Managed Auth | Complete for hosted; local Better Auth remains | `apps/web/src/lib/auth/auth-mode.ts` |
| Hosted transcript | Ephemeral JSONL + Neon recovery | `UserPiDurable` SQLite | Complete, still hardening | `apps/web/src/lib/pi/durable/` |
| Session mirror ownership | Ownerless rows allowed | Owner-only under RLS | Complete; legacy rows quarantined | ADR 0003, `pi_orphan_quarantine` |
| Provider credentials | Org/env keys on deploy | User BYOK or Neon AI Gateway | Complete for chat and Daytona | `apps/web/src/lib/pi/runtime/user-provider-secrets.ts` |
| Sandbox workspace | Full repo checkout | Volume mounted at `agent-workspace/` | Complete; legacy paths recreated | `apps/web/src/lib/daytona/sandbox-prepare.ts` |
| Provider registry | Fixed native providers | Native plus named OCC plus custom | Complete | `packages/pi-protocol/src/provider-catalog.ts` |
| Chat runtime | Worker plus Neon Function | Worker only | Complete 2026-10-26 | `9757bf98`, `apps/web/wrangler.jsonc` |
| Static analysis | ESLint plus Prettier | Oxlint plus Oxfmt through `vite-plus` | Complete 2026-11-01 | `vite.config.ts`, `fe5d5d1d` |
| Durable harness naming | `spike-*` diagnostics | `hosted-*` production modules | Complete 2026-10-26 | `apps/web/src/lib/pi/durable/hosted-harness.ts` |
| Self-improvement loop | Manual plans and evals | Governed observe/judge/apply loop | Not complete | `known-issues.md`, open questions |
| Pi package lifecycle | Install a resource | Full package pin/update/trust model | Not complete | `apps/web/src/lib/pi/resource-install-refresh.ts` limitations |

## Hosting: Vercel to Cloudflare

Vercel was the first hosted target. The architecture kept a browser app, a chat Function, and Neon for auth and storage. Cloudflare Workers replaced Vercel because the runtime, Durable Objects, and rate limits fit the per-user model better.

What changed:

- `apps/web/src/server.ts` became the Worker entry and exports `UserPiDurable`.
- `apps/web/wrangler.jsonc` defines the Worker name, bindings, compatibility date, and rate limits.
- `apps/web/src/lib/runtime/request-scope.ts` uses `AsyncLocalStorage` so request-scoped I/O objects and database pools are not shared across requests.
- `apps/web/src/lib/deployment/trust-zone.ts` replaced Vercel preview assumptions with explicit trust zones.
- Vercel-specific analytics and build paths were removed or replaced.

## Chat runtime: Neon Function to Worker only

The hosted app briefly needed two runtimes. The Worker served the UI and most APIs, and a Neon Function served the chat stream behind `VITE_FLEET_PI_CHAT_RUNTIME_URL`. `functions/chat.ts` was a five-line entry that delegated to `handleChatRuntimeRequest` in `apps/web/src/lib/pi/chat-runtime/router.ts`, and the request ran under a dedicated auth surface in `apps/web/src/lib/auth/chat-auth-surface.ts`.

That migration is complete. Commit `9757bf98` on 2026-10-26 deleted the Function entry, the router, the `"neon-function"` auth surface, and `apps/web/src/lib/pi/chat-runtime-url.ts`. The Durable Object path had already made the Function redundant. `pnpm-workspace.yaml` now lists only `apps/web`, `packages/hax-design`, and `packages/pi-protocol`, so there is one deployable unit and one hosted chat path.

The same change renamed the diagnostic modules. `apps/web/src/lib/pi/durable/spike-harness.ts` became `apps/web/src/lib/pi/durable/hosted-harness.ts`, and `apps/web/src/lib/pi/durable/spike-env.ts` became `apps/web/src/lib/pi/durable/hosted-sandbox-env.ts`. The `POST /api/chat/durable-spike` route and the `FLEET_PI_DURABLE_SPIKE` flag are gone; the hosted harness is not gated and is not optional.

What remains:

- Some docs and comments still mention Vercel or the Function. Treat them as historical unless the code path is live.
- `CHANGELOG.md` still records the `FLEET_PI_DURABLE_SPIKE` era.
- `NEON_AUTH_URL` is accepted as a fallback for `NEON_AUTH_BASE_URL` because the old Vercel integration injected it.

ADR 0002 is marked superseded for the host but still defines the trust-zone behavior. A new host decision would need a new ADR.

## Identity: Better Auth to Neon Managed Auth

Hosted identity is Neon Managed Auth. The app proxies auth through `handleNeonManagedAuthRequest`, verifies bearer JWTs against Neon's JWKS, and pins issuer and audience. Local development still uses Better Auth with SQLite at `.fleet/auth.sqlite`.

Two details bite during migration:

- `BETTER_AUTH_SECRET` is still required because BYOK provider keys are encrypted with AES-GCM derived from it. Removing it breaks stored credentials even though login no longer uses Better Auth.
- User ids can differ between the two systems. `pnpm remap-auth-user-ids -- --file=remap.csv` maps legacy ids to current ones. `pnpm quarantine-orphan-sessions` isolates rows that cannot be mapped. Both are owner-only tools; dry-run first.

RLS was disabled on Better Auth's own tables after the Neon migration because those tables are managed by the auth library. That exception does not apply to `pi_*` tables, which keep `FORCE ROW LEVEL SECURITY`.

## Transcript: JSONL to Durable Object

Local and legacy sessions use Pi JSONL. Hosted Agent sessions use `durable:` ids and the per-user `UserPiDurable` object.

What changed:

- A hosted turn opens the per-user harness, not a JSONL file.
- The object's SQLite storage is the transcript source of truth.
- Neon receives a projection that must never fail a turn.
- Conversation deletion writes a tombstone in `fleet-pi:deleted-conversations`.
- Account deletion calls `DELETE /data`, which aborts any in-flight turn and runs `ctx.storage.deleteAll()`.

What remains:

- Legacy JSONL recovery still exists for the fallback path (`recoverOwnedSessionFile`).
- Hosted per-conversation deletion is not physical because Pi Durable 1.2 lacks that API.
- The hosted harness (`apps/web/src/lib/pi/durable/hosted-harness.ts`) is the production path, not diagnostic code. It has no flag gate.

When debugging, first determine which runtime owns the session. A `durable:` id never maps to a local file. A session file path never maps to a Durable Object conversation.

## Mirror: ownerless rows to owner-only

The early Neon mirror accepted sessions without a `user_id`. That made recovery easy and isolation weak. ADR 0003 made ownership mandatory:

- `assertMirrorOwnerForPersistence(userId)` guards Cloudflare writes.
- `enforceChatSessionOwnership` covers session-scoped routes.
- `enforceRunOwnership` covers run detail.
- Provenance path queries filter to the caller's session ids.
- Legacy ownerless rows are quarantined, then purged only after explicit approval.

Do not auto-claim an ownerless row. The repair tools exist because attribution requires evidence, not a guess.

## Providers: env keys to BYOK

The early deployment read `GEMINI_API_KEY`, `OPENAI_API_KEY`, and similar variables from the process. That worked for a single-tenant demo and failed for multi-tenant hosting.

Now:

- Hosted chat uses the signed-in user's provider key or the platform Neon AI Gateway.
- Org LLM keys are scrubbed from the Worker process before a session starts.
- Daytona uses the user's key; org keys are local-only.
- Custom providers register as `custom+<slug>` and reuse `pi_user_providers`.
- Named OCC instances use `openai-chat-completions+<slug>`.
- Gateway `max_tokens` is capped at 25,000; BYOK allows 32,000.

The old env path still works locally. That is a feature for development and a trap for hosted code: never copy an env fallback into a Worker path without checking `isCloudflareDeployment()`.

## Sandbox: full repo to workspace volume

The first Daytona integration mounted a full repository checkout. The current model mounts one durable volume at `/home/daytona/agent-workspace` and seeds it sparsely only when `manifest.json` is missing.

Migration behavior:

- A sandbox with a legacy mount at `/home/daytona/fleet-pi` or `/home/daytona/fleet-pi/agent-workspace` is recreated with the same volume.
- Ephemeral leftover trees at the legacy path are deleted during prepare, but a path that is or contains a volume mount is never deleted.
- Sandboxes stuck in `error` are recreated on warm-up.
- Deleting a sandbox does not delete the volume.

The volume is the user's data. Treat volume deletion as a separate, explicit operation.

## Workspace contract

The contract is version 1, with ten top-level sections and a generated `manifest.json`. `indexes/` is a projection and never canonical. Bootstrap creates missing stubs and never overwrites existing files.

If you change the contract:

- Update `apps/web/src/lib/workspace/workspace-contract.ts` and the manifest schema together.
- Decide whether the change is additive or requires a version bump.
- Update the projection parser and indexer.
- Add a migration or a bootstrap repair path.
- Update `docs/adr/0001` only if the canonical-state decision changes.

## Static analysis: ESLint and Prettier to Oxc

The repository ran ESLint (three flat configs) and Prettier with `prettier-plugin-tailwindcss`. The Oxc migration replaced both with Oxlint and Oxfmt, driven by `vite-plus` (`vp`). It is complete: `fe5d5d1d` on 2026-11-01 deleted `eslint.config.js`, `apps/web/eslint.config.js`, `packages/hax-design/eslint.config.ts`, `.prettierrc`, and `.prettierignore`.

The rationale recorded in the commits is consolidation. One static-analysis host sits at the repository root in `vite.config.ts`, so format and lint policy no longer spread across per-package configs. Oxfmt owns import order and Tailwind class order, which previously came from an ESLint `import/order` rule plus `prettier-plugin-tailwindcss`. Naming moved out of lint entirely: `@typescript-eslint/naming-convention` did not port, so naming is review policy in `AGENTS.md`.

What changed for contributors:

- `pnpm lint` is `vp check --no-fmt`. It runs Oxlint without formatting.
- `pnpm format` is `vp fmt` and `pnpm format:check` is `vp fmt --check`. These are separate gates; passing one does not imply the other.
- `.husky/pre-commit` runs `pnpm exec lint-staged`, which runs `vp fmt` and `vp lint --fix` on staged files under `apps`, `packages`, and `.pi/extensions`.
- `pnpm guard:no-eslint-prettier` (`scripts/guard-no-eslint-prettier.mjs`) fails if an ESLint or Prettier config reappears, and `.syncpackrc` marks the packages `isBanned`.
- TypeScript moved to ^7.0.2 and `tsx` was replaced by `vpx` for TypeScript scripts.

What did not change: `tsc --noEmit` through `pnpm typecheck` stays the authoritative type gate. Oxlint runs `typeAware: true` with `typeCheck: false`, so it consumes types for a few rules but does not replace the compiler.

The ported ceilings are looser than the old ones. `complexity` is 85, `max-lines` is 1200, and `max-lines-per-function` is 460. `correctness` is `"error"`, `suspicious` is `"warn"`, and `--deny-warnings` is not used, so warnings stay advisory.

## Still open

These migrations are incomplete by design, not by accident:

- The self-improvement loop collects plans, evals, and provenance but does not yet turn repeated failures into scored backlog candidates automatically.
- Pi resource installation covers workspace skills, prompts, single-file extensions, and local directory packages, but not full npm/git package lifecycle, pinning, or trust metadata.
- Reasoning controls expose model and thinking level, but not fine-grained thinking budgets or reasoning profiles.
- Daytona cold-start latency and volume behavior on auto-stop are still being measured.
- RLS and connection pooling under high concurrency need load testing.

## Checklist when resuming migration work

1. Identify the runtime: local JSONL or hosted Durable Object.
2. Check the trust zone and whether the path is hosted-only.
3. Check ownership: user id, RLS setting, and route guard.
4. Check the data source: canonical workspace file, projection, or transcript.
5. Check the fallback: does failure degrade or fail the turn?
6. Run the narrow tests, then `pnpm verify-deployment-readiness` if deployment shape changed.

## Related pages

- [Background index](background)
- [Design decisions](background--design-decisions)
- [Pitfalls](background--pitfalls)
- [Lore](lore)
- [Deployment](deployment)
- [Systems: durable agent runtime](systems--durable-agent-runtime)
