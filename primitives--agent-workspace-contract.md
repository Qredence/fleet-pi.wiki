# Agent workspace contract

Active contributors: Zachary Bensalem

`agent-workspace/` is Fleet Pi's canonical durable adaptive state. The contract is executable: `apps/web/src/lib/workspace/workspace-contract.ts` defines the version, sections, required directories, manifest schema, and policy files. Bootstrap materializes it without overwriting user content.

## Top-level sections

| Section | Kind | Holds |
| --- | --- | --- |
| `instructions/` | canonical | Durable orientation and operational guidance |
| `system/` | canonical | Identity, behavior, tool policy, workspace policy, constraints, self-improvement policy |
| `memory/` | canonical | Project memory, daily notes, research, summaries |
| `plans/` | canonical | Active, completed, and abandoned plan artifacts |
| `skills/` | canonical | Repo-local agent skills |
| `evals/` | canonical | Checklists, scorecards, regression material |
| `artifacts/` | canonical | Reports, datasets, traces, diagrams |
| `scratch/` | temporary | Disposable working files |
| `pi/` | canonical | Workspace-installed Pi skills, prompts, extensions, packages |
| `indexes/` | projection | Derived query/index data, never canonical |

Root-level documents are limited by `WORKSPACE_ROOT_FILE_ALLOWLIST`: `manifest.json`, `README.md`, `AGENTS.md`, `ARCHITECTURE.md`, and `index.md`.

## Manifest

`agent-workspace/manifest.json` is validated by `workspaceManifestSchema`:

```json
{
  "version": 1,
  "generatedBy": "fleet-pi",
  "workspaceRoot": "agent-workspace",
  "sections": [{ "name": "memory", "path": "agent-workspace/memory", "kind": "canonical" }],
  "policies": [{ "key": "workspace-policy", "path": "agent-workspace/system/workspace-policy.md" }],
  "scratch": {
    "path": "agent-workspace/scratch",
    "temporary": true,
    "ttlDays": 7,
    "protectionPaths": ["agent-workspace/scratch/tmp/.gitkeep"]
  },
  "projection": { "path": "agent-workspace/indexes", "canonical": false }
}
```

The manifest is descriptive. The files remain the source of truth. `WORKSPACE_CONTRACT_VERSION` is currently `1`; changing the shape requires a version bump and a migration path.

## Required directories

`WORKSPACE_REQUIRED_DIRECTORY_PATHS` enumerates every directory bootstrap should create:

- All ten top-level sections.
- `memory/daily`, `memory/project`, `memory/research`.
- `plans/active`, `plans/completed`, `plans/abandoned`.
- `artifacts/reports`, `artifacts/datasets`, `artifacts/traces`, `artifacts/diagrams`.
- `scratch/tmp`.
- `pi/skills`, `pi/prompts`, `pi/extensions`, `pi/extensions/enabled`, `pi/extensions/staged`, `pi/packages`.

Bootstrap creates missing directories and Markdown stubs. It never overwrites an existing file. That rule is the reason the workspace survives upgrades and user edits.

## Policy files

Bootstrap seeds four policy files under `system/`:

| File | Intent |
| --- | --- |
| `system/workspace-policy.md` | `agent-workspace/` is canonical; preserve user-authored files |
| `system/tool-policy.md` | Use repo-scoped tools; keep durable changes reviewable |
| `system/self-improvement-policy.md` | Record improvements in canonical files, not hidden state |
| `system/constraints.md` | Projection data is non-canonical; Plan mode stays read-only |

These are stubs with guidance, not generated policy engines. The agent reads them as context.

## Seeding flow

```mermaid
flowchart TD
    Start[bootstrapAgentWorkspace] --> Exists{workspace exists?}
    Exists -- no --> Create[create sections and stubs]
    Exists -- yes --> Check[check each required path]
    Check --> Missing{missing?}
    Missing -- yes --> Create
    Missing -- no --> Keep[leave user files untouched]
    Create --> Manifest[write manifest if missing]
    Keep --> Manifest
    Manifest --> Done[return health and diagnostics]
```

The implementation is `apps/web/src/lib/workspace/bootstrap-agent-workspace.ts`. It is called in the background by `createSessionServices` and by workspace bootstrap routes. It returns a health object with diagnostics rather than throwing for a missing optional file.

## Path rules

- Workspace APIs accept paths relative to the workspace root. `loadAgentWorkspaceFile` and the tree query reject paths outside it.
- Provenance records a `canonicalPath`, meaning a normalized path identity, not canonical ownership.
- Settings paths must be portable. Do not write `/Users/...` into project settings.
- The Daytona volume mounts only at `/home/daytona/agent-workspace`. Seeding never overwrites user files on the volume.
- Volume migration keeps contract entries and quarantines unknown top-level entries under `.fleet-pi-quarantine`.

## Installed Pi resources

`agent-workspace/pi/` is the canonical home for chat-installed resources:

- `skills/`
- `prompts/`
- `extensions/` with `enabled/` and `staged/`
- `packages/`

`.pi/settings.json` is the compatibility bridge that points Pi at these directories. It is not the resource store. A resource may be staged, active, or reload-required; the UI shows that state and does not claim a staged extension is running.

## Projection rules

`indexes/` may hold projection data, but it must never become the source of truth. The local projection uses SQLite through `apps/web/src/lib/db/workspace-projection.ts`; the indexer in `apps/web/src/lib/db/workspace-indexer.ts` scans canonical files, classifies them, parses semantic records, and upserts rows. Deleting `indexes/` and rebuilding must not lose knowledge.

The same rule applies on hosted: the Neon mirror is a projection, and a failed projection write does not fail a hosted turn.

## Entry points for modification

- Change the section list or kinds: `apps/web/src/lib/workspace/workspace-contract.ts`.
- Change seeding behavior: `apps/web/src/lib/workspace/bootstrap-agent-workspace.ts`.
- Change path validation or file reads: `apps/web/src/lib/workspace/server.ts`, `workspace-fs.ts`, `workspace-query.ts`.
- Change indexing: `apps/web/src/lib/db/workspace-indexer.ts`, `workspace-semantic-parsers.ts`, `workspace-projection.ts`.

Any change that moves durable state into a database or hidden runtime object contradicts [ADR 0001](background--design-decisions) and needs an explicit decision.

## Key source files

| File | Purpose |
| --- | --- |
| `apps/web/src/lib/workspace/workspace-contract.ts` | Sections, kinds, manifest schema, required paths, policies |
| `apps/web/src/lib/workspace/bootstrap-agent-workspace.ts` | Seeding and never-overwrite behavior |
| `apps/web/src/lib/workspace/workspace-fs.ts` | Local and sandbox filesystem adapter |
| `apps/web/src/lib/workspace/server.ts` | Tree, file, and item operations |
| `apps/web/src/lib/db/workspace-indexer.ts` | Projection indexing |
| `agent-workspace/manifest.json` | Materialized contract in the repository |
| `docs/adaptive-workspace.md` | Narrative contract guide |
| `docs/adr/0001-agent-workspace-as-canonical-adaptive-state.md` | Accepted decision |

## Related pages

- [Workspace system](systems--workspace-system)
- [Workspace memory](features--workspace-memory)
- [Design decisions](background--design-decisions)
