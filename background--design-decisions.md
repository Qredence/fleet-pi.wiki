# Design decisions

Active contributors: Zachary Bensalem

Fleet Pi has a small set of structural decisions that explain most of the code. Each one has a reason, an alternative that was rejected, and a cost that shows up somewhere else. Accepted ADRs in `docs/adr/` are binding; this page summarizes and connects them.

## 1. Files are canonical, databases are projections

**Decision:** `agent-workspace/` is the durable adaptive state. Memory, plans, skills, evals, artifacts, and installed Pi resources live in files. Any database is a query and projection layer.

**Why:** Git diff, review, and revert stay usable. A projection or index failure becomes a degraded tooling state instead of data loss. Session history stays Pi-compatible because workspace improvements cannot rewrite persisted Pi session files.

**Cost:** Every read path needs a resolve step from file to index. Search can lag behind a write. Two stores must be reconciled when a file changes outside the app.

**Alternative rejected:** Store memory and plans in SQLite or Postgres and treat files as exports. That would make the adaptive layer opaque and hard to revert.

**Source:** `docs/adr/0001-agent-workspace-as-canonical-adaptive-state.md`, `apps/web/src/lib/workspace/workspace-contract.ts`.

## 2. One protocol package, two runtimes

**Decision:** `packages/pi-protocol` owns the chat wire types, Zod schemas, provider catalog, and OpenUI prompt. Local JSONL and hosted Durable Object runtimes both emit the same `ChatStreamEvent` union.

**Why:** The UI reducer, API contract, and tests can be shared. A runtime swap does not change the browser contract. The package has no React dependency, so server code can import it safely.

**Cost:** Every new event type must be added to the union, the reducer, the tests, and both runtimes. The hosted runtime sometimes has capabilities the local runtime does not, which the protocol cannot express.

**Alternative rejected:** Separate local and hosted protocols, or server-side imports from `agent-elements`. Both create drift and pull UI code into the server bundle.

**Source:** `packages/pi-protocol/src/chat-protocol.ts`, `apps/web/src/lib/pi/chat-stream-state.ts`.

## 3. The hosted transcript lives in a Durable Object

**Decision:** Each user gets one `UserPiDurable` SQLite-backed object addressed as `user:{userId}`. It owns conversations and transcript entries. Neon stores auth, settings, providers, and a projection that must never fail a turn.

**Why:** A per-user object gives strong ownership, serialized turns, and durable storage without a shared database hotspot. The object can stream and persist in the same place. Neon remains available for relational queries but is not on the critical path for a hosted turn.

**Cost:** Deleting one hosted conversation is a tombstone, not a physical delete, because Pi Durable 1.2 has no per-conversation delete. Account erasure must call `DELETE /data` to run `ctx.storage.deleteAll()`. Local and hosted transcript behavior differ in ways the API must hide.

**Alternative rejected:** Keep JSONL as the hosted source and mirror to Neon. That made cold starts dependent on recovery and left transcripts ephemeral.

**Source:** `docs/adr/0004-user-controlled-transcript-deletion.md`, `apps/web/src/lib/pi/durable/user-pi-durable.ts`.

## 4. Owner-only rows, enforced twice

**Decision:** Every `pi_*` table uses `FORCE ROW LEVEL SECURITY` with an owner policy on `app.current_user_id`. Runtime connections use the non-owner `fleet_pi_app` role. Route handlers also enforce ownership before queries.

**Why:** RLS alone is not enough if a query forgets to set the session variable, and route checks alone are not enough if a new query bypasses them. The two layers fail differently, which is the point.

**Cost:** Every transaction must set `app.current_user_id`; a missing set returns zero rows rather than an error. Migrations and repair scripts need an owner connection, separate from the runtime URL.

**Alternative rejected:** A shared owner connection with application-level filters. One missed filter leaks cross-user data.

**Source:** `docs/adr/0003-owner-only-session-mirror.md`, `apps/web/src/lib/db/chat-postgres-force-rls.ts`.

## 5. Trust zones fail closed

**Decision:** Deployments declare a trust zone: `local`, `cloudflare-production`, or `cloudflare-preview`. Boot checks and `pnpm verify-deployment-readiness` reject missing secrets, production/preview mixing, and owner-role runtime URLs.

**Why:** Preview deployments must not share production identities or transcripts. A misconfigured preview should fail at boot, not accept cross-zone OAuth state.

**Cost:** Preview setup is heavier: separate database markers, explicit origins, and an allowlisted secret set. A missing variable blocks deployment rather than degrading.

**Alternative rejected:** Let previews inherit production secrets. That is how cross-zone auth bugs happen.

**Source:** `docs/adr/0002-vercel-neon-deployment-trust-zones.md` (superseded for the host, still authoritative for trust-zone behavior), `apps/web/src/lib/deployment/trust-zone.ts`.

## 6. BYOK only for end-user sandboxes and chat on Workers

**Decision:** On Cloudflare, a user's Daytona sandbox uses that user's Daytona key. Chat uses the user's provider keys or the platform Neon AI Gateway. Organization keys (`GEMINI_API_KEY`, `OPENROUTER_API_KEY`, `DAYTONA_API_KEY`) never back end-user chat or sandboxes.

**Why:** An org key turns every user action into org spend and org-level blast radius. Per-user keys make cost and access boundaries explicit.

**Cost:** A user without a key cannot use the sandbox, and a user without an LLM key falls back to the gateway or cannot chat. Local development has a different fallback path, which needs its own tests.

**Alternative rejected:** Org keys with per-user quotas. Quotas are harder to enforce than key ownership.

**Source:** `apps/web/src/lib/pi/runtime/user-provider-secrets.ts`, `apps/web/src/lib/daytona/user-sandbox.ts`.

## 7. Plan is read-only, Harness writes by exception

**Decision:** Agent mode has coding tools plus approved external tools. Plan mode is read-only and never receives mutating, file-change, subagent, or `fetch_content` tools. Harness mode excludes general `edit` and `write` but can use `workspace_write` and `resource_install`.

**Why:** Planning is useful only if it cannot accidentally change the repo. Harness evaluation needs a narrow write path that is auditable, not a general editor.

**Cost:** Three modes mean three allowlists, three prompt variants, and tests for each combination. A tool added to the wrong list is a security bug.

**Alternative rejected:** One mode with user prompts asking the agent not to edit. Prompt-level constraints are not enforcement.

**Source:** `apps/web/src/lib/pi/plan-mode.ts`, `apps/web/src/lib/pi/command-policy.ts`.

## 8. UI lives in one package

**Decision:** All UI lives in `@workspace/hax-design`. Routes compose exports. There is no `apps/web/src/components/`.

**Why:** One source of truth for design tokens, components, and accessibility behavior. The app cannot fork a component quietly. The export map keeps the public surface reviewable.

**Cost:** The package is large and has many export paths. A component needed by one route still has to live in the shared package. The adapter layer can feel ceremonial for small changes.

**Alternative rejected:** App-local components with a shared primitive library. That is the structure the consolidation replaced.

**Source:** `packages/hax-design/package.json`, `DESIGN.md`, AGENTS.md UI rules.

## 9. No R2, no extra storage products

**Decision:** Hosted transcripts live in Durable Objects. Neon holds auth and settings. The Daytona volume holds harness files. There is no R2 binding. Neon Object Storage is limited to the private `fleet-pi-spike` proof bucket.

**Why:** Every storage product adds a consistency boundary, a credential path, and an operational surface. Three stores are already enough.

**Cost:** Large artifacts cannot be served from object storage. The Durable Object SQLite limit bounds transcript size. Workspace files depend on the Daytona volume.

**Alternative rejected:** R2 for transcripts or artifacts. Productizing it needs an ADR first.

**Source:** AGENTS.md hosted deployment rules, `apps/web/wrangler.jsonc`.

## 10. Providers are a registry, not a UI list

**Decision:** Provider ids and model discovery come from Pi `ModelRegistry` and `SettingsManager`, surfaced through `packages/pi-protocol/src/provider-catalog.ts`. The composer lists only models the user added; Settings can show the full catalog.

**Why:** A hard-coded UI list drifts from the runtime. Custom providers and named OCC instances reuse the same registry and storage.

**Cost:** Model discovery can be slow or fail, so the composer needs a loading gate. The catalog is large and includes providers a user cannot use without a key.

**Alternative rejected:** A static list of supported models. It would break every time a provider changes its catalog.

**Source:** `apps/web/src/lib/pi/runtime/provider-model-catalog.ts`, `packages/pi-protocol/src/provider-catalog.ts`.

## 11. Provenance never breaks a turn

**Decision:** Provenance sinks are best-effort. A local SQLite open failure logs a warning and continues with Postgres. A Postgres mirror failure is logged and does not fail the stream.

**Why:** Audit data is valuable but not worth losing a user's turn. The same principle applies to the Neon session projection.

**Cost:** Provenance can be incomplete without the user noticing. It cannot be used as a billing or compliance ledger without additional guarantees.

**Alternative rejected:** Fail the turn when provenance fails. That trades user-visible reliability for audit completeness.

**Source:** `apps/web/src/lib/pi/run-provenance.ts`, `apps/web/src/lib/db/provenance-sink.ts`.

## 12. Documentation has an authority order

**Decision:** Executable types and runtime behavior define the implementation contract. Accepted ADRs define architectural decisions. `CONTEXT.md` defines vocabulary. Project memory is operational recall. Wiki pages explain and link; they do not compete.

**Why:** Without an order, a stale wiki page can appear to override the runtime.

**Cost:** Documentation changes that alter a decision must go through an ADR, not just a page edit.

**Source:** `docs/adr/0005-authority-of-domain-and-architecture-records.md`.

## Open decisions

These are recorded as open, not settled:

- Whether to adopt a third-party Pi memory package or keep the workspace-native memory lifecycle.
- Whether project-local npm/git packages should ever auto-activate.
- How to reduce Daytona cold-start latency without weakening per-user isolation.
- How RLS and connection pooling behave under high concurrency.

`agent-workspace/memory/project/open-questions.md` tracks the current evidence and next steps.

## Related pages

- [Background index](background)
- [Pitfalls](background--pitfalls)
- [Migration context](background--migration-context)
- [Architecture](overview--architecture)
- [Security](security)
