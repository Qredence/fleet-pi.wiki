# Migration context

Active contributors: Zachary Bensalem

Fleet Pi changed hosting, identity, transcript storage, and sandbox layout within six months. Some legacy paths remain on purpose. This page records what moved, what is still moving, and how to tell which world a piece of code belongs to.

## Status overview

| Migration | From | To | Status | Evidence |
| --- | --- | --- | --- | --- |
| Hosting | Vercel | Cloudflare Workers | Complete | `apps/web/src/server.ts`, ADR 0002 superseded |
| Identity | Local Better Auth | Neon Managed Auth | Complete for hosted; local Better Auth remains | `apps/web/src/lib/auth/auth-mode.ts` |
| Hosted transcript | Ephemeral JSONL + Neon recovery | `UserPiDurable` SQLite | Complete, still hardening | `apps/web/src/lib/pi/durable/` |
| Session mirror ownership | Ownerless rows allowed | Owner-only under RLS | Complete; legacy rows quarantined | ADR 0003, `pi_orphan_quarantine` |
| Provider credentials | Org/env keys on deploy | User BYOK or Neon AI Gateway | Complete for chat and Daytona | `user-provider-secrets.ts` |
| Sandbox workspace | Full repo checkout | Volume mounted at `agent-workspace/` | Complete; legacy paths recreated | `sandbox-prepare.ts` |
| Provider registry | Fixed native providers | Native plus named OCC plus custom | Complete | `provider-catalog.ts` |
| Self-improvement loop | Manual plans and evals | Governed observe/judge/apply loop | Not complete | `known-issues.md`, open questions |
| Pi package lifecycle | Install a resource | Full package pin/update/trust model | Not complete | `resource-install.ts` limitations |

## Hosting: Vercel to Cloudflare

Vercel was the first hosted target. The architecture kept a browser app, a chat Function, and Neon for auth and storage. Cloudflare Workers replaced Vercel because the runtime, Durable Objects, and rate limits fit the per-user model better.

What changed:

- `apps/web/src/server.ts` became the Worker entry and exports `UserPiDurable`.
- `apps/web/wrangler.jsonc` defines the Worker name, bindings, compatibility date, and rate limits.
- `apps/web/src/lib/runtime/request-scope.ts` uses `AsyncLocalStorage` so request-scoped I/O objects and database pools are not shared across requests.
- `apps/web/src/lib/deployment/trust-zone.ts` replaced Vercel preview assumptions with explicit trust zones.
- Vercel-specific analytics and build paths were removed or replaced.

What remains:

- `functions/chat.ts` is a five-line legacy Neon Function entry that delegates to `handleChatRuntimeRequest`. It exists for the legacy runtime and can be removed when no deployment uses it.
- Some docs and comments still mention Vercel. Treat them as historical unless the code path is live.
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
- The spike harness (`spike-harness.ts`) is diagnostic code that ships in the Worker bundle; keep `FLEET_PI_DURABLE_SPIKE` unset in production.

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

- Update `workspace-contract.ts` and the manifest schema together.
- Decide whether the change is additive or requires a version bump.
- Update the projection parser and indexer.
- Add a migration or a bootstrap repair path.
- Update `docs/adr/0001` only if the canonical-state decision changes.

## Still open

These migrations are incomplete by design, not by accident:

- The self-improvement loop collects plans, evals, and provenance but does not yet turn repeated failures into scored backlog candidates automatically.
- Pi resource installation covers workspace skills, prompts, single-file extensions, and local directory packages, but not full npm/git package lifecycle, pinning, or trust metadata.
- Reasoning controls expose model and thinking level, but not fine-grained thinking budgets or reasoning profiles.
- Daytona cold-start latency and volume behavior on auto-stop are still being measured.
- RLS and connection pooling under high concurrency need load testing.

## Checklist when resuming migration work

1. Identify the runtime: local JSONL, legacy Function, or hosted Durable Object.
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
