# Workspace system

Active contributors: Zachary Bensalem

The workspace system defines what `agent-workspace/` is allowed to contain, brings a missing workspace into shape, and exposes it to the Workspace panel and the search projection. It is the executable half of the contract described in [Agent workspace contract](primitives--agent-workspace-contract).

## Purpose

`agent-workspace/` is the durable adaptive state for one agent. The workspace system answers four questions in code rather than prose:

1. Which top-level sections exist, and which of them are canonical, temporary, or projection data.
2. What a healthy workspace looks like, expressed as a manifest plus diagnostics.
3. Which filesystem the runtime is reading: the local disk, a Daytona volume, or the hosted text store.
4. How the panel's tree, file, search, and reindex endpoints read that data.

Nothing here moves durable state into a database. `agent-workspace/indexes/` and the SQLite projection are derived, and canonical files still decide what the product knows.

## Directory layout

```text
apps/web/src/lib/workspace/
├── workspace-contract.ts          sections, manifest schema, policy defs, seed version
├── bootstrap-agent-workspace.ts   seeding, health report, template state
├── workspace-fs.ts                WorkspaceFS abstraction (local + sandbox)
├── workspace-context.ts           per-request workspace root and FS resolution
├── workspace-query.ts             projection-backed items, detail, search, reindex
├── workspace-index-types.ts       category, path type, parser kind, record types
├── workspace-semantic-parsers.ts  path classification and text parsing
├── workspace-route-handler.ts     authenticated workspace route wrapper
├── workspace-route-errors.ts      error envelope for workspace routes
├── workspace-error-messages.ts    allowlist of user-safe messages
├── server.ts                      tree and file reads over WorkspaceFS
└── client.ts                      browser fetch for a single workspace file
```

## Key abstractions

| Abstraction | Location | Behavior |
| --- | --- | --- |
| `WORKSPACE_TOP_LEVEL_SECTIONS` | `apps/web/src/lib/workspace/workspace-contract.ts` | `instructions`, `system`, `memory`, `plans`, `skills`, `evals`, `artifacts`, `scratch`, `pi`, `indexes` |
| `WorkspaceSectionKind` | same | `canonical`, `temporary`, `projection`. Only `scratch` is temporary; only `indexes` is projection |
| `WORKSPACE_ROOT_FILE_ALLOWLIST` | same | `manifest.json`, `README.md`, `AGENTS.md`, `ARCHITECTURE.md`, `index.md` are the only non-section names allowed at the volume root |
| `createDefaultWorkspaceManifest()` | same | Builds the manifest validated by `workspaceManifestSchema` (`version: 1`, `generatedBy: "fleet-pi"`, `workspaceRoot: "agent-workspace"`) |
| `SEED_TEMPLATE_VERSION` | same | Template version this build seeds; must match `templates/agent-workspace/template.json` |
| `.fleet` state paths | same | `TEMPLATE_VERSION_RELATIVE_PATH`, `TEMPLATE_PRISTINE_RELATIVE_PATH`, `TEMPLATE_UPDATES_RELATIVE_PATH` |
| `WorkspaceFS` | `apps/web/src/lib/workspace/workspace-fs.ts` | `stat`, `access`, `mkdir`, `writeFile`, `readFile`, `readdir` |
| `bootstrapAgentWorkspace(context)` | `apps/web/src/lib/workspace/bootstrap-agent-workspace.ts` | Creates missing paths, returns a `WorkspaceHealthResponse` with `status: "ok" \| "degraded"` |
| `readWorkspaceTemplateState` | same | Reads `.fleet/template-version` and lists `.fleet/template-updates/<version>/` |
| `resolveWorkspaceContext` | `apps/web/src/lib/workspace/workspace-context.ts` | Chooses local root, Daytona volume root, or the Durable Object store |
| `WORKSPACE_PROJECTION_PROPAGATION` | `apps/web/src/lib/workspace/workspace-query.ts` | `mode: "explicit"`, triggered only by `POST /api/workspace/reindex` |

## How it works

### Contract and root allowlist

The manifest is the typed description of the workspace, not a second source of truth. `workspaceManifestSchema` pins the version to the literal `1`, pins `generatedBy` to `"fleet-pi"`, and requires each section's `kind`. `createDefaultWorkspaceManifest()` derives sections and policy entries from the same constants the bootstrap uses, so a manifest written by bootstrap and a manifest read back agree by construction.

Policy files live under `system/`, not a `policies/` section. `WORKSPACE_POLICY_FILE_DEFINITIONS` names four: `system/workspace-policy.md`, `system/tool-policy.md`, `system/self-improvement-policy.md`, and `system/constraints.md`. Those four are created only when missing.

The root allowlist and `workspaceVolumeShellKeepPattern()` serve different purposes: the allowlist decides what a panel or bootstrap treats as contract-owned at the volume root, and the shell pattern drives volume migration, which keeps contract entries and quarantine directories while flattening a nested `agent-workspace/`.

### Bootstrap and health

`bootstrapAgentWorkspace` runs the same idempotent pass every time:

```mermaid
graph TD
    Root["ensureWorkspaceRoot"] --> Sections["ensure section directories"]
    Sections --> Dirs["ensure WORKSPACE_REQUIRED_DIRECTORY_PATHS"]
    Dirs --> Manifest["ensureManifestState (flag wx)"]
    Manifest --> Policies["ensure policy files"]
    Policies --> Scratch["ensure scratch/tmp/.gitkeep"]
    Scratch --> Projection["initializeWorkspaceProjection (local only)"]
    Projection --> Template["readWorkspaceTemplateState"]
    Template --> Health["WorkspaceHealthResponse"]
```

Every file write uses `flag: "wx"`, so an existing file is never overwritten and `EEXIST` is treated as success. Directory creation tolerates an existing path. A path that exists with the wrong type produces an error diagnostic instead of deleting anything.

Diagnostics carry a `scope` of `filesystem`, `manifest`, `section`, `policy`, `scratch`, or `projection` and a `severity` of `warning` or `error`. `getHealthStatus` returns `degraded` when any diagnostic exists, any warning was collected, or the manifest fails schema validation. Codes worth knowing: `workspace-root-unavailable`, `workspace-root-not-directory`, `workspace-directory-init-failed`, `workspace-file-init-failed`, `workspace-manifest-invalid`, `workspace-manifest-read-failed`, and `workspace-template-state-unreadable`. A missing `.fleet/template-version` is not an error: local workspaces are never seeded, so "never recorded" is the normal local state.

The projection database initializes only when the context has no injected `workspaceFS` and the deployment is not Cloudflare. Sandbox and Durable Object workspaces skip it.

`GET /api/workspace/health` narrows the report to `status`, `workspaceAvailable`, `bootstrapComplete`, `projectionStatus`, and `template`, so seed state (`version`, `pendingUpdateVersions`) is visible without exposing paths.

### Filesystem selection

`resolveWorkspaceContext` starts from `resolveAppRuntimeContext()` (project root, workspace root) and then, for a signed-in user, resolves the Daytona runtime key:

| Condition | Result |
| --- | --- |
| No user | Bundled local context |
| No Daytona key and `requireDaytona === false` | Bundled local context (chat-only surfaces) |
| Hosted deployment, no Daytona key | `durableWorkspaceFSForUser(userId)`, root `DURABLE_WORKSPACE_ROOT`; throws `DaytonaCredentialRequiredError` when the binding is absent |
| No Daytona key or Daytona disabled | Bundled local context |
| Daytona enabled | `resolveUserSandboxContext({ surface: "workspace" })` root and FS |

`WorkspaceFS` is what makes this a single code path. `createLocalWorkspaceFS()` wraps `node:fs/promises`. `createSandboxWorkspaceFS({ executeCommand })` implements the same six methods over shell calls (`stat -c '%F %s'`, `test -r`), which is why bootstrap, health, and the tree reader never need to know where the bytes live.

### Query and projection

`workspace-query.ts` reads the SQLite projection rather than walking files on every request. `createWorkspaceItemsResponse`, `createWorkspaceItemDetailResponse`, and `createWorkspaceSearchResponse` return a common base with `workspaceRoot`, `workspacePath`, and the propagation descriptor; search caps results at `WORKSPACE_QUERY_LIMIT` (25). `createWorkspaceReindexResponse` first asks for health and refuses with 503 when the workspace is unavailable or the projection is already degraded, then calls `indexWorkspaceProjection`. The projection never claims canonical status: every response says `sourceOfTruth: "canonical-files"` or `"temporary-files"` per item.

`workspace-index-types.ts` fixes the vocabulary the projection stores: categories (`manifest`, `memory`, `plan`, `skill`, `eval`, `artifact`, `policy`, `pi-resource`, `scratch`, `unknown`), record types (`document`, `section`, `manifest-section`, `manifest-policy`, `json-entry`), parser kinds, and `WORKSPACE_SEMANTIC_PARSER_VERSION = 1`. `workspace-semantic-parsers.ts` owns `classifyWorkspacePath` and `parseWorkspaceFile`. It skips `indexes/`, `.gitkeep`, `.gitignore`, and `.DS_Store`, recognizes the five canonical project-memory keys and the four canonical system policies, and falls back to `parseWithFallback` rather than failing an index pass on one unreadable file.

`workspace/server.ts` caches a successful sandbox bootstrap per `WorkspaceFS` for 30 seconds (`SANDBOX_BOOTSTRAP_TTL_MS`) so a panel tree read does not re-run seeding. Failures are evicted from the cache immediately.

## Integration points

- Chat runtime: `apps/web/src/lib/pi/server-runtime.ts` applies a cached sandbox FS to the context, then falls back to `resolveUserSandboxContext` in the background.
- Hosted runtime: `apps/web/src/lib/pi/durable/durable-workspace-fs.ts` implements `WorkspaceFS` over the Durable Object store; see [Workspace store and seeding](systems--workspace-store-and-seeding).
- Panel APIs: `apps/web/src/routes/api/workspace/{tree,file,item,items,search,reindex,health}.ts` all go through `withWorkspaceQueryHandler`, which authenticates first and maps failures through `createWorkspaceRouteErrorResponse`.
- Mutation policy: writes are tiered by `apps/web/src/lib/pi/mutation-tier.ts`, whose `WORKSPACE_SECTION_ROOTS` mirrors the section list here. Mismatch is a review defect, not a runtime check.
- Workspace context rendering: `.pi/extensions/workspace-context.ts` and `apps/web/src/lib/pi/durable/hosted-workspace-context.ts` both read the same `system/` policy files; see [Extensions](systems--extensions).

## Entry points for modification

- Adding or renaming a section: change `WORKSPACE_TOP_LEVEL_SECTIONS`, `WORKSPACE_SECTION_DEFINITIONS`, `WORKSPACE_REQUIRED_DIRECTORY_PATHS`, and the template, then bump `SEED_TEMPLATE_VERSION` and `template.json` together.
- Changing what a healthy workspace reports: extend `WorkspaceHealthResponse` and `buildWorkspaceHealthResponse` in `bootstrap-agent-workspace.ts`; the public shape is narrowed in `apps/web/src/routes/api/workspace/health.ts`.
- Changing path classification: edit `CLASSIFICATION_RULES` in `workspace-semantic-parsers.ts` and bump `WORKSPACE_SEMANTIC_PARSER_VERSION`.
- Adding a query surface: add a `create*Response` function in `workspace-query.ts` and a route that calls `withWorkspaceQueryHandler`.
- Changing the projection trigger: `WORKSPACE_PROJECTION_PROPAGATION` and `apps/web/src/routes/api/workspace/reindex.ts` are the only places that decide reindex cadence.

## Key source files

| File | Role |
| --- | --- |
| `apps/web/src/lib/workspace/workspace-contract.ts` | Sections, kinds, root allowlist, policy definitions, manifest schema, seed version, `.fleet` paths |
| `apps/web/src/lib/workspace/bootstrap-agent-workspace.ts` | Idempotent seeding, health report, template state read |
| `apps/web/src/lib/workspace/workspace-fs.ts` | `WorkspaceFS` interface, local and sandbox implementations |
| `apps/web/src/lib/workspace/workspace-context.ts` | Per-request workspace root and filesystem resolution |
| `apps/web/src/lib/workspace/workspace-query.ts` | Projection-backed items, detail, search, reindex responses |
| `apps/web/src/lib/workspace/workspace-index-types.ts` | Index category and parser vocabulary |
| `apps/web/src/lib/workspace/workspace-semantic-parsers.ts` | Path classification and semantic parsing |
| `apps/web/src/lib/workspace/server.ts` | Tree and file reads with bootstrap caching |
| `templates/agent-workspace/manifest.json` | Seed manifest that satisfies the same schema |

Related: [Workspace store and seeding](systems--workspace-store-and-seeding) · [Agent workspace contract](primitives--agent-workspace-contract) · [Durable agent runtime](systems--durable-agent-runtime) · [Sandboxing](systems--sandboxing) · [Workspace memory](features--workspace-memory) · [Workspace and platform endpoints](api--workspace-and-platform-endpoints) · [Pi integration](apps--web--pi-integration)
