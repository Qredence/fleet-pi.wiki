# Agent workspace contract

Active contributors: Zachary Bensalem

`agent-workspace/` is not a free-form directory. `apps/web/src/lib/workspace/workspace-contract.ts` declares its ten sections, five allowed root files, the kinds separating canonical state from scratch and derived projections, a manifest schema, and the `.fleet` paths that track seeding. This page is the contract; mechanics live in the system pages.

## Purpose

- Fix the directories and root files so seeding, indexing, and panel navigation agree.
- Separate canonical, temporary, and projection content so a derived file is never treated as truth.
- Define the manifest that describes the workspace to tooling.
- Record which paths need a rationale or an override before a write, and keep seed bookkeeping in one place.

## Section table

From `WORKSPACE_SECTION_DEFINITIONS`. Every section path equals its name, and `toWorkspaceProjectPath` prefixes `agent-workspace/`.

| Section | Kind | What belongs there |
| --- | --- | --- |
| `instructions` | canonical | Task-shaped guidance and prompt fragments |
| `system` | canonical | Policies: identity, behavior, constraints, tool and workspace policy |
| `memory` | canonical | `project/`, `research/`, `summaries/`, `daily/` |
| `plans` | canonical | `active/`, `completed/`, `abandoned/` |
| `skills` | canonical | Workspace-level skills |
| `evals` | canonical | Evaluation definitions and results |
| `artifacts` | canonical | `reports/`, `datasets/`, `traces/`, `diagrams/` |
| `scratch` | temporary | `tmp/`; 7-day TTL |
| `pi` | canonical | `skills/`, `prompts/`, `extensions/`, `packages/` |
| `indexes` | projection | Derived, non-canonical |

Root files are allowlisted by `WORKSPACE_ROOT_FILE_ALLOWLIST` in `apps/web/src/lib/workspace/workspace-contract.ts`: `agent-workspace/manifest.json`, `agent-workspace/README.md`, `agent-workspace/AGENTS.md`, `agent-workspace/ARCHITECTURE.md`, and `agent-workspace/index.md`. `isWorkspaceContractTopLevelName` accepts a section name or one of those files, and `workspaceVolumeShellKeepPattern()` builds the shell `case` pattern used during volume migration to keep contract entries and quarantine everything else.

## Key abstractions

| Name | Defined in | Meaning |
| --- | --- | --- |
| `AGENT_WORKSPACE_DIRECTORY` | `apps/web/src/lib/workspace/workspace-contract.ts` | `"agent-workspace"` |
| `WORKSPACE_CONTRACT_VERSION`, `SEED_TEMPLATE_VERSION` | same file | Both `1`; bump the seed version with `templates/agent-workspace/template.json` |
| `WORKSPACE_TOP_LEVEL_SECTIONS`, `WORKSPACE_SECTION_KINDS` | same file | The ten section names and the three kinds |
| `WORKSPACE_REQUIRED_DIRECTORY_PATHS` | same file | Every directory seeding must create |
| `WORKSPACE_POLICY_FILE_DEFINITIONS`, `WORKSPACE_SCRATCH_PROTECTION_PATHS` | same file | Four policy stubs, plus `scratch/tmp/.gitkeep` |
| `workspaceManifestSchema`, `createDefaultWorkspaceManifest()` | same file | Zod schema for `agent-workspace/manifest.json` and its builder |
| `classifyTier(relativePath)` | `apps/web/src/lib/pi/mutation-tier.ts` | `free`, `rationale-required`, `protected` |
| `evaluateWorkspaceWrite(input)` | same file | Gate for `workspace_write` |
| `rawWorkspaceMutationBlock(path)` | same file | Gate for raw `write` and `edit` |
| `USER_VOLUME_ROOT` | same file | `/home/daytona/agent-workspace` |

## How it works

### Canonical, temporary, projection

The kinds are not decoration. Canonical sections hold state a human or agent authored and expects to persist; temporary sections can be reclaimed; projection sections are derived and must be rebuildable. `agent-workspace/system/constraints.md` states the same rule the agent reads. `workspaceVolumeShellKeepPattern()` includes `indexes` because the directory must exist, not because its contents are precious.

### Manifest

`workspaceManifestSchema` validates `agent-workspace/manifest.json`, and its literals make it a contract check rather than documentation:

| Field | Value |
| --- | --- |
| `version` | literal `1` (`WORKSPACE_CONTRACT_VERSION`) |
| `generatedBy` | literal `"fleet-pi"` |
| `workspaceRoot` | literal `"agent-workspace"` |
| `sections` | `{ name, path, kind }[]` from `WORKSPACE_SECTION_DEFINITIONS` |
| `policies` | `{ key, path }[]` from `WORKSPACE_POLICY_FILE_DEFINITIONS` |
| `scratch` | `{ path, temporary: true, ttlDays: 7, protectionPaths }` |
| `projection` | `{ path: "agent-workspace/indexes", canonical: false }` |

A manifest claiming a different root or TTL fails validation instead of diverging silently.

### Seed version and `.fleet` state

| Constant | Path | Purpose |
| --- | --- | --- |
| `WORKSPACE_FLEET_STATE_DIRECTORY` | `.fleet` | Fleet bookkeeping on the volume |
| `TEMPLATE_VERSION_RELATIVE_PATH` | `.fleet/template-version` | Template version last applied |
| `TEMPLATE_PRISTINE_RELATIVE_PATH` | `.fleet/template` | Pristine copy of the last applied template, for 3-way checks |
| `TEMPLATE_UPDATES_RELATIVE_PATH` | `.fleet/template-updates` | Newer template files the user has not adopted, one folder per version |

`SEED_TEMPLATE_VERSION` is bumped with `templates/agent-workspace/template.json` whenever template content changes, so existing volumes receive new files and review copies of changed ones. The pristine copy makes a three-way comparison possible (current file, pristine baseline, incoming template); without it a seeder can only ask "does the file differ", which would overwrite user edits. `WORKSPACE_VOLUME_QUARANTINE_DIRECTORY` is `.fleet-pi-quarantine`, where migration moves anything outside the keep pattern instead of deleting it.

### Required directories

`WORKSPACE_REQUIRED_DIRECTORY_PATHS` is the full list seeding creates: the ten sections plus `memory/{daily,project,research}`, `plans/{active,completed,abandoned}`, `artifacts/{reports,datasets,traces,diagrams}`, `scratch/tmp`, `pi/{skills,prompts,packages}`, and `pi/extensions/{enabled,staged}`. The `pi/extensions` split matters: `staged` holds proposed executable resources and `enabled` holds approved ones, so the distinction exists before the first install. Skills and prompts under `pi/` apply after reload; extensions and packages stay staged unless the user activates them.

### Mutation tiers

`apps/web/src/lib/pi/mutation-tier.ts` classifies a workspace-relative path into one of three tiers:

| Tier | Paths | Requirement |
| --- | --- | --- |
| `free` | `scratch/**`, `artifacts/traces/**`, `artifacts/reports/**`, `memory/daily/**` | Write directly |
| `rationale-required` | `memory/project/**`, `memory/research/**`, `memory/summaries/**`, `plans/**`, `skills/**`, `pi/skills/**`, `pi/prompts/**` | `workspace_write` with a rationale |
| `protected` | `system/**`, `evals/**` | `workspace_write` with `override: true` |

`evaluateWorkspaceWrite` enforces this for the `workspace_write` tool and returns the message the model sees. `rawWorkspaceMutationBlock` enforces it for raw `write` and `edit`, which have no rationale or override parameter: a free path is allowed, a protected or rationale-required path is blocked with a message pointing at `workspace_write`.

`classifyToolPath` normalizes separators, handles the volume root `/home/daytona/agent-workspace`, accepts prefixed and relative paths, and collapses `.` and `..`. A path escaping above the workspace returns `{ scoped: false }` rather than a tier, so an escape never reads as free.

`isProtectedWorkspacePath` and `decideHeadlessProjectTrust` use the same segments: the user volume is trusted, `system` and `evals` are not, and anything else headless is untrusted, which is why the trust handler prompts once per untrusted project.

### Adding a section

Adding a section is mechanical: add the name to `WORKSPACE_TOP_LEVEL_SECTIONS` with a `WORKSPACE_SECTION_DEFINITIONS` kind, add its directories to `WORKSPACE_REQUIRED_DIRECTORY_PATHS`, add the root to `WORKSPACE_SECTION_ROOTS` and a regex to the matching tier in `apps/web/src/lib/pi/mutation-tier.ts`, then extend `apps/web/src/lib/workspace/workspace-semantic-parsers.ts` for index categories and bump `SEED_TEMPLATE_VERSION` if the template ships something new. Run `workspace-docs-contract.test.ts` and `workspace-seeds.test.ts` under `apps/web/src/lib/workspace/__tests__/`. Skipping the tier step is the common mistake: the section exists on disk and in the manifest, but its writes classify as unscoped and bypass the rationale gate.

## Integration points

| Direction | Interface |
| --- | --- |
| Seeding in | `apps/web/src/lib/workspace/bootstrap-agent-workspace.ts`, `apps/web/src/lib/workspace/server.ts` |
| Policy text out | `WORKSPACE_POLICY_FILE_DEFINITIONS` writes `agent-workspace/system/workspace-policy.md`, `agent-workspace/system/tool-policy.md`, `agent-workspace/system/self-improvement-policy.md`, and `agent-workspace/system/constraints.md` |
| Index in | `apps/web/src/lib/workspace/workspace-semantic-parsers.ts` reads the manifest schema and canonical key sets |
| Tools in | `workspace_write` and `resource_install` under `agent-workspace/pi/extensions/` |
| Runtime in | `USER_VOLUME_ROOT` in `apps/web/src/lib/pi/mutation-tier.ts` matches the Daytona mount |

## Entry points for modification

| Change | File |
| --- | --- |
| Add, remove, or re-kind a section | `apps/web/src/lib/workspace/workspace-contract.ts` |
| Add a required subdirectory | `WORKSPACE_REQUIRED_DIRECTORY_PATHS` |
| Change the manifest shape | `workspaceManifestSchema` and `createDefaultWorkspaceManifest` |
| Change the seed baseline | `.fleet/template` handling and `SEED_TEMPLATE_VERSION` |
| Change write gates | `apps/web/src/lib/pi/mutation-tier.ts` |

## Key source files

| File | Role |
| --- | --- |
| `apps/web/src/lib/workspace/workspace-contract.ts` | Sections, kinds, manifest, seed paths |
| `apps/web/src/lib/pi/mutation-tier.ts` | Tiers and write gates |
| `apps/web/src/lib/workspace/workspace-semantic-parsers.ts` | Path classification for the index |
| `apps/web/src/lib/workspace/bootstrap-agent-workspace.ts` | Directory creation |
| `apps/web/src/lib/workspace/server.ts` | Workspace reads, previews, seeding |

Related: [Primitives](primitives) · [Workspace memory](features--workspace-memory) · [Resource browser](features--resource-browser) · [Workspace system](systems--workspace-system) · [Workspace store and seeding](systems--workspace-store-and-seeding) · [Sandboxing](systems--sandboxing)
