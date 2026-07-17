# Lore

## Eras

### Foundation (Mar 2025 -- initial commit)

The repository was created with a single commit ("feat: initial commit"). The early work focused on establishing the Pi chat integration, TanStack Start app scaffold, and the basic chat UI with tool rendering.

### Plan mode and session persistence (May-Jun 2025)

Plan mode was introduced as a read-only exploration mode with numbered plan steps. The session model moved from ephemeral to JSONL-persisted sessions. The chat UI gained streaming NDJSON, follow-up queuing, and transcript hydration.

### Hax-design extraction and UI polish (Jul 2025)

The UI library was extracted into `@workspace/hax-design`, establishing the adapter rule that all UI lives in the shared package. The design system was documented in `DESIGN.md` with the "Focused Studio" north star. Settings dialog, right panel with DiscreteTabs, and the configuration UI took shape.

### Pi-protocol extraction (Aug 2025)

Chat wire types, Zod schemas, and protocol helpers were extracted into `@workspace/pi-protocol`. This created a clean separation between server-side protocol handling and UI components.

### Daytona sandbox integration (Sep-Oct 2025)

Per-user Daytona sandboxes with durable volume mounts were added. The sandbox provisioning pipeline, secret syncing, and BYOK credential management were built out across multiple PRs.

### Neon mirror and deployment hardening (Nov 2025-present)

Optional Neon Postgres mirroring for Pi sessions, Better Auth integration for multi-user deployments, Vercel deployment readiness verification, and trust-zone management were added.

## Longest-standing features

- The Pi chat integration (the core of the project) has been present since the initial commit and has gone through multiple refactors.
- The `agent-workspace/` directory structure has been stable since early versions.

## Major rewrites

- **Pi runtime integration**: The server-side Pi session management was rewritten from a simple handler to a full runtime with session factory, model catalog, settings bridge, and hot-reload.
- **Plan mode**: Evolved from basic read-only mode to include structured numbered plans, question/answer flow, and execute/refine/stay decisions.

## Growth trajectory

The project started as a single-app TanStack Start project. It grew to include two shared packages (hax-design, pi-protocol), three optional integrations (Neon, Daytona, Better Auth), and a comprehensive Pi resource system under `.pi/`.
