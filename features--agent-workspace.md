# Agent workspace

The agent workspace is a durable, contract-driven directory tree rooted at `agent-workspace/` in the repository root. It serves as Fleet Pi's long-term adaptive layer: memory files, plans, artifacts, Pi resources, and workspace contracts all live here.

## Purpose

Provide a persistent, discoverable home for agent-related state that survives chat sessions, sandbox recreations, and repository clones. The workspace is contract-driven -- its structure, required files, and policies are defined in code and validated on every access through a health bootstrap process.

## Key source files

| File | Role |
|---|---|
| `apps/web/src/lib/workspace/bootstrap-agent-workspace.ts` | Workspace health bootstrap: creates directory structure, validates manifest, reports diagnostics |
| `apps/web/src/lib/workspace/server.ts` | Server API for workspace tree listing and file preview |
| `apps/web/src/lib/workspace/workspace-context.ts` | Workspace context resolver for requests (local vs sandbox) |
| `apps/web/src/lib/workspace/workspace-contract.ts` | Contract definitions: required paths, section kinds, policy files, manifest schema |
| `apps/web/src/lib/workspace/workspace-fs.ts` | Filesystem abstraction layer (local vs sandbox) |

## Directory layout

The workspace directory (located at `agent-workspace/`) is organized into sections:

```
agent-workspace/
  manifest.json          # Workspace manifest (version, metadata)
  memory/
    project/             # Durable project memory
      architecture.md    # System architecture notes
      decisions.md       # Key decisions and rationale
      preferences.md     # User/team preferences
      open-questions.md  # Open questions and unknowns
      known-issues.md    # Known issues and workarounds
  plans/                 # Execution plans
  artifacts/             # Generated artifacts (diagrams, reports)
  pi/                    # Pi runtime resources
    skills/              # Installed Pi skills
    prompts/             # Installed Pi prompt templates
    packages/            # Installed Pi package bundles
    extensions/          # Pi extensions
  indexes/               # Workspace projection database
  scratch/               # Temporary scratch space (gitignored)
  policies/              # Workspace policy files
    workspace-policy.md
    memory-policy.md
```

## Key abstractions

### `WorkspaceHealthResponse`

The health response from `bootstrapAgentWorkspace()` returns a detailed report:

```typescript
type WorkspaceHealthResponse = {
  status: "ok" | "degraded"
  workspace: { path: string; available: boolean; created: boolean }
  bootstrap: { attempted: boolean; complete: boolean; ... }
  manifest: WorkspaceManifestState
  sections: { required: SectionState[]; created: string[]; missing: string[] }
  directories: { required: DirState[]; missing: string[] }
  policies: { files: PolicyState[]; missing: string[] }
  scratch: { protected: boolean; ... }
  projection: { status: "ok" | "degraded"; ... }
  warnings: string[]
  diagnostics: WorkspaceHealthDiagnostic[]
}
```

### `WorkspaceContract`

The contract defines:
- `WORKSPACE_REQUIRED_DIRECTORY_PATHS`: Core directories that must exist (e.g. `memory`, `memory/project`, `plans`, `artifacts`, `pi`, `indexes`, `scratch`, `policies`).
- `WORKSPACE_SECTION_DEFINITIONS`: Named sections with a `kind` property (`persistent`, `ephemeral`, `temporary`, `projection`) that determines health scope.
- `WORKSPACE_POLICY_FILE_DEFINITIONS`: Policy files with key, path, and default contents.
- `WORKSPACE_SCRATCH_PROTECTION_PATHS`: Markers that ensure scratch directory is gitignored.
- `WORKSPACE_MANIFEST_RELATIVE_PATH`: The manifest file path (`manifest.json`).

## How it works

### Bootstrap process

On every workspace access (tree listing or file preview), `ensureAgentWorkspace()` calls `bootstrapAgentWorkspace()` which:

1. **Ensures workspace root**: Creates `agent-workspace/` if it does not exist. If it exists but is not a directory, reports an error.
2. **Creates required directories**: Iterates through `WORKSPACE_SECTION_DEFINITIONS` and `WORKSPACE_REQUIRED_DIRECTORY_PATHS`, creating each directory if missing.
3. **Ensures manifest**: Creates `manifest.json` with default version if missing. Validates existing manifest against the typed schema.
4. **Creates policy files**: Writes default policy file contents if policy files do not exist.
5. **Initializes scratch protection**: Writes `.gitkeep` markers in scratch protection paths.
6. **Initializes workspace projection**: Sets up the projection database in `indexes/` for full-text search and indexing.

Each step reports diagnostics (errors and warnings). The overall status is `ok` only when no errors, warnings, or manifest validation issues exist.

### Volume pollution healing

When the workspace root resides on a durable sandbox volume, foreign files (from nested workspaces or monorepo stubs) are detected and quarantined. The `migrateLegacyWorkspaceVolumeCommand()` in `sandbox-prepare.ts` implements this:

- Detects pollution by checking for nested `agent-workspace/manifest.json`, monorepo markers (`apps/` or `packages/` + `package.json`), or git root (`/.git` + `package.json`).
- Creates a quarantine directory.
- Moves foreign entries (everything not matching the workspace contract keep pattern) into quarantine.
- Flattens nested workspaces onto the volume root.

### Workspace tree API

The workspace tree is served via `GET /api/workspace/tree`. The `loadAgentWorkspaceTree()` function:

1. Runs workspace health bootstrap.
2. Resolves the listing root (prefers nested `agent-workspace/` when volume root is polluted).
3. Recursively reads the directory tree, respecting the workspace contract's top-level filter.
4. Returns sorted nodes with files and directories, including diagnostics.

### File preview API

The workspace file preview is served via `GET /api/workspace/file`. The `loadAgentWorkspaceFile()` function:

1. Validates the file path is within `agent-workspace/`.
2. Guards against path traversal attacks.
3. Opens the file atomically and verifies the real path is within the workspace root.
4. Detects binary files (checks for null bytes) and returns `status: "unsupported"`.
5. Returns content with media type detection (`.md` files get `text/markdown`, others get `text/plain`).
6. Files larger than 256 KB return `status: "too-large"`.

### Workspace context resolution

The workspace context resolver in `workspace-context.ts` determines the active filesystem backend:

- **Local development**: Runs against the local filesystem (`agent-workspace/` in the repo root).
- **Sandbox available**: Sets `workspaceFS` to a sandbox-backed filesystem and `workspaceRoot` to `/home/daytona/agent-workspace`.
- **Sandbox provisioning**: If the sandbox is not yet ready, falls back to the local workspace without blocking.

### Memory files

Durable project memory files live under `agent-workspace/memory/project/`. These are the canonical locations for specific types of project knowledge:

- `architecture.md`: System architecture documentation.
- `decisions.md`: Key architectural and design decisions.
- `preferences.md`: Team and user preferences.
- `open-questions.md`: Open questions and unknowns.
- `known-issues.md`: Known bugs, limitations, and workarounds.

These files are loaded as context by the Pi runtime and updated through the `workspace_write` tool. Normal `"remember this"` requests should update the narrowest canonical file.

## Integration points

- **Pi runtime**: Workspace health diagnostics are collected by `collectDiagnostics()` in `diagnostics.ts` and reported in settings and resource responses.
- **Pi settings**: The workspace overlay in `resource-catalog.ts` merges workspace-based resources (skills, prompts, extensions) with Pi's resource loader output.
- **Daytona sandbox**: When a sandbox is active, the workspace FS is backed by the sandbox's filesystem instead of the local disk.
- **Artifacts panel**: The Artifacts tab in the right panel uses `agent-workspace/artifacts/` via the workspace tree API.
- **Session factory**: `createSessionServices()` runs workspace bootstrap during Pi session creation and attaches the health report to the services object.

## Entry points for modification

- To change the workspace directory structure or required paths: edit `apps/web/src/lib/workspace/workspace-contract.ts`.
- To change the bootstrap process or health reporting: edit `apps/web/src/lib/workspace/bootstrap-agent-workspace.ts`.
- To change workspace tree or file preview logic: edit `apps/web/src/lib/workspace/server.ts`.
- To change workspace context resolution: edit `apps/web/src/lib/workspace/workspace-context.ts`.
- To change the filesystem abstraction: edit `apps/web/src/lib/workspace/workspace-fs.ts`.
