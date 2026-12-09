# Design decisions

Active contributors: Zachary Bensalem

Fleet Pi records binding architectural decisions as ADRs under `docs/adr/` and leaves the rest as choices visible in code. This page summarizes both. Per `docs/adr/0005-authority-of-domain-and-architecture-records.md`, an accepted ADR is binding, and changing one requires a new ADR that supersedes it.

## Decision index

| Decision | Status | Consequence | Source |
| --- | --- | --- | --- |
| `agent-workspace/` is canonical adaptive state | Accepted 2026-05-10 | Databases are projections; adaptive state stays diffable and revertable in Git | `docs/adr/0001-agent-workspace-as-canonical-adaptive-state.md` |
| Cloudflare and Neon deployment trust zones | Superseded 2026-10-13 | Trust zones survive; the Vercel host does not. Preview must fail closed | `docs/adr/0002-vercel-neon-deployment-trust-zones.md` |
| Owner-only Pi session mirror on Cloudflare | Accepted 2026-07-10 | Mirror writes without an authenticated `user_id` error instead of creating orphan rows | `docs/adr/0003-owner-only-session-mirror.md` |
| User-controlled transcript deletion | Accepted 2026-07-10, extended 2026-10-15 | Single hosted session delete is a tombstone; only account erasure removes entries | `docs/adr/0004-user-controlled-transcript-deletion.md` |
| Authority of domain and architecture records | Accepted 2026-07-17 | Code beats ADR beats glossary beats wiki; stale prose is corrected, not obeyed | `docs/adr/0005-authority-of-domain-and-architecture-records.md` |
| Protocol-first package boundary | Standing | Server code cannot reach into UI; wire types are defined once | `packages/pi-protocol/src/chat-protocol.ts` |
| `hax-design` is the only UI source | Standing since 2026-06-10 | Routes compose exports; there is no `apps/web/src/components/` | `packages/hax-design/src/` |
| BYOK-only sandboxes and models on Workers | Standing | Org keys never back a user's sandbox or chat on Cloudflare | `apps/web/src/lib/pi/runtime/session-factory.ts` |
| Durable Object owns hosted transcripts | Standing since 2026-10-14 | Neon `pi_*` becomes a projection, never a second canonical transcript | `apps/web/src/lib/pi/durable/user-pi-durable.ts` |
| Versioned neutral seed template | Standing since 2026-11-10 | User volumes receive template updates under `.fleet/template-updates/` instead of being overwritten | `apps/web/src/lib/workspace/workspace-contract.ts` |

```mermaid
graph TD
    A1["ADR-0001<br/>workspace canonical"] --> WS["agent-workspace/ + projection"]
    A2["ADR-0002<br/>trust zones"] --> TZ["trust-zone.ts + readiness.ts"]
    A3["ADR-0003<br/>owner-only mirror"] --> OW["pi-session-ownership-db.ts"]
    A4["ADR-0004<br/>deletion semantics"] --> DEL["tombstone + DELETE /data"]
    A5["ADR-0005<br/>record authority"] --> AUTH["code > ADR > memory > wiki"]
    TZ --> DEP["Cloudflare deploy + previews"]
    WS --> PROJ["workspace-projection.sqlite"]
    DEL --> DO["UserPiDurable storage"]
    OW --> PROJ
    OW --> DO
```

## ADR-0001: `agent-workspace/` as canonical adaptive state

The risk this ADR names is a projection database quietly becoming the source of truth, which would make the adaptive layer less reviewable, less revertable, and harder to reconcile with Pi session compatibility. The decision fixes ownership: `agent-workspace/` holds durable memory, plans, skills, evals, artifacts, and workspace-installed Pi resources; any database is a query layer that points back to files where possible.

Three constraints follow and are enforced today:

- `agent-workspace/indexes/` may hold projection data but is never canonical. The workspace contract marks it with `kind: "projection"` in `templates/agent-workspace/manifest.json`, and `apps/web/src/lib/db/workspace-projection.ts` writes it to `indexes/workspace-projection.sqlite`.
- Session history stays Pi-compatible. Nothing in the workspace layer may require rewriting persisted Pi session files.
- Plan mode stays read-only even as workspace diagnostics and provenance are added. `apps/web/src/lib/pi/plan-mode.ts` and `apps/web/src/lib/pi/command-policy.ts` hold that boundary.

## ADR-0002: trust zones, now historical

The ADR file is still named for Vercel, and its header was rewritten in place: status `Superseded — 2026-10-13`, with a note that Workers is the only host. The substance survived the host change. `apps/web/src/lib/deployment/trust-zone.ts` still resolves exactly three zones (`local`, `cloudflare-production`, `cloudflare-preview`), still fails closed on preview markers, and `apps/web/src/lib/deployment/readiness.ts` still gates promotion. What disappeared was the Vercel-specific machinery: commit `385aa2c5` dropped `@vercel/nft` and the dead trust-zone exports, and `e5631da4` removed Vercel as a deploy host.

Read the ADR as a record of why zones exist, not as a description of the current host. See [Migration context](background--migration-context) for the residue.

## ADR-0003: owner-only mirror

`assertMirrorOwnerForPersistence(userId)` in `apps/web/src/lib/db/pi-session-ownership-db.ts` throws when a Cloudflare deploy tries to persist without an owner. Three ownership probes sit alongside it: `fleet_pi_check_session_owner` (session-scoped chat routes), `enforceRunOwnership` over `pi_runs` (covered by RLS), and `enforceChatSessionOwnership`. The Neon mirror also serves as the authenticated recovery source for an ephemeral JSONL file after a Worker isolate restart (`recoverOwnedSessionFile` in `apps/web/src/lib/db/pi-session-recovery.ts`).

Legacy ownerless rows are quarantined then purged through `pnpm quarantine-orphan-sessions` after explicit approval. They are never auto-claimed, because claiming them would invent an owner.

## ADR-0004: deletion semantics

Two deletion paths exist and they are not equivalent:

- `DELETE /api/chat/session` deletes one owned mirrored session, cascading through `pi_sessions` foreign keys, plus a best-effort cleanup of the ephemeral JSONL file. On hosted sessions it writes a tombstone instead, because Pi Durable 1.2 has no per-conversation delete. `apps/web/src/lib/pi/durable/user-pi-durable.ts` stores tombstones under the `fleet-pi:deleted-conversations` key and hides those conversations from reads and listings.
- `DELETE /api/chat/account` erases all mirrored Pi data for the signed-in user and calls the object's `DELETE /data` route, which aborts an in-flight turn, waits for any workspace handover, and runs `ctx.storage.deleteAll()`.

Two consequences are easy to miss. The account endpoint does not delete Better Auth or Neon Managed Auth identity rows, despite the historical name. And workspace files on disk are untouched by either path; provenance is deliberately separate from mirror erasure.

## Non-ADR choices worth knowing

**Protocol-first boundaries.** `packages/pi-protocol` holds `ChatMessage`, `ChatStreamEvent`, the Zod schemas, the provider catalog, and the OpenUI prompt builder. It has no React dependency. Server modules import it; the app imports it; UI components import it; nothing in it imports them. This is why `apps/web/src/lib/pi/server.ts` can normalize Pi events without touching `agent-elements`.

**`hax-design` as the only UI source.** Commit `c02fc38b` (tagged `v0.5.0`) consolidated components into `packages/hax-design`. The rule is enforced by an Oxlint `no-restricted-imports` override in `vite.config.ts` that rejects `@/components/*` inside `apps/web`, and by the inverse rule rejecting `@workspace/hax-design/*` inside the design package. Deprecated `lib/pi/*` shims in `hax-design` are re-exports, not a second implementation.

**BYOK-only on Workers.** `apps/web/src/lib/pi/runtime/session-factory.ts` calls `captureAndScrubNeonAiGatewayEnv()` and deletes every name in `PROVIDER_ENV_SCRUB_VAR_NAMES` before tools can read `process.env`. Org LLM keys therefore cannot reach an agent's shell. The same logic applies to Daytona: `ORG_DAYTONA_API_KEY` is explicitly ignored for user sandboxes, and the tests in `apps/web/src/lib/daytona/__tests__/user-sandbox.test.ts` assert that.

**Durable Object owns hosted transcripts.** A hosted session id is prefixed `durable:` (`apps/web/src/lib/pi/durable/durable-session.ts`). The conversation, entries, and tasks live in the object's SQLite through `@earendil-works/pi-durable`. Neon rows are a projection with a watermark (`last_synced_entry_id`, `last_synced_entry_timestamp`) so incremental sync does not re-upsert history.

**Seed template versioning.** `SEED_TEMPLATE_VERSION` in `apps/web/src/lib/workspace/workspace-contract.ts` must match `templates/agent-workspace/template.json`. `apps/web/src/lib/daytona/sandbox-prepare.ts` skips seeding when the volume records that version or newer, copies missing files, and writes changed files the user has edited to `.fleet/template-updates/<version>/`. `templates/agent-workspace/template.json` itself is never copied into a volume.

## What these decisions cost

- **Coupling to Pi.** Replacing `@earendil-works/pi-coding-agent` would mean replacing session management, event normalization, resource loading, and plan-mode hooks. The runtime facade in `apps/web/src/lib/pi/runtime/` limits the blast radius but does not remove the dependency.
- **Two transcript formats.** Local and legacy sessions are JSONL; hosted sessions are Durable Object rows. Every session-scoped route has to distinguish them, which is why `isLegacyChatSession` exists next to `isDurableSessionId`.
- **Schema churn.** The mirror is a projection, but it is a projection with 24 migration modules and a hand-maintained grant set. Keeping it honest is real work; see [Pitfalls](background--pitfalls).

## Related pages

- [Pitfalls](background--pitfalls) for the failure modes each decision is defending against.
- [Migration context](background--migration-context) for the transitions that produced the current shape.
- [Architecture](overview--architecture) and [Glossary](overview--glossary) for the current model in neutral terms.
- [Session persistence](systems--session-persistence) and [Durable agent runtime](systems--durable-agent-runtime) for the runtime detail behind ADR-0003 and ADR-0004.
- [Deployment](deployment) and [Security](security) for the operational side of ADR-0002.
