# Workspace store and seeding

Active contributors: Zachary Bensalem

Every user workspace starts from the same neutral template, and every hosted user without a Daytona key gets a small text-only workspace inside their Durable Object. This page covers both: the seed package under `templates/agent-workspace/` and the fallback store that stands in for a volume until a sandbox exists.

## Purpose

Two problems, one contract:

1. A new user's workspace must be useful before the agent has written anything, and it must never inherit Fleet Pi's own team content or overwrite a file the user already edited.
2. A signed-in user on a hosted deploy who has not added a Daytona key still needs somewhere durable to keep memory and plans. They get a capped text store in their Durable Object, which hands over to a real volume once one exists.

The contract that both implement is defined in `apps/web/src/lib/workspace/workspace-contract.ts`; see [Workspace system](systems--workspace-system) and [Agent workspace contract](primitives--agent-workspace-contract).

## Directory layout

```text
templates/agent-workspace/
├── template.json              {"version": 1}
├── manifest.json              typed contract instance
├── AGENTS.md                  operating rules for the user's agent
├── README.md
├── instructions/README.md
├── system/{identity,behavior,constraints,workspace-policy,tool-policy,self-improvement-policy}.md
├── memory/project/{architecture,decisions,preferences,open-questions,known-issues}.md
├── memory/{daily,research,summaries}/.gitkeep
├── plans/{active,completed,abandoned}/.gitkeep, plans/backlog.md
├── skills/README.md
├── evals/README.md
├── artifacts/{reports,datasets,traces,diagrams}/.gitkeep
├── scratch/tmp/.gitkeep
└── pi/{skills/{doc-gardening,execution-plan,memory-synthesis}/SKILL.md, prompts, extensions/{enabled,staged}, packages}
```

```text
apps/web/src/lib/pi/durable/
├── do-workspace-store.ts        SQLite-backed agent workspace, caps, handover
├── durable-workspace-fs.ts      WorkspaceFS over the DO store
├── seed-template-bundle.ts      build-time inlined template
├── hosted-workspace-context.ts  workspace-context extension for hosted turns
└── hosted-sandbox.ts            Daytona port the store hands over to
```

## Key abstractions

| Abstraction | Location | Contract |
| --- | --- | --- |
| `template.json` | `templates/agent-workspace/template.json` | `{"version": 1}`; must equal `SEED_TEMPLATE_VERSION` |
| `manifest.json` | `templates/agent-workspace/manifest.json` | Parsed by `workspaceManifestSchema` in `seed-template.test.ts` |
| `.fleet/template-version` | volume | Last applied seed version; prepare skips the clone when the volume is at or above it |
| `.fleet/template/` | volume | Pristine copy of the last applied template, used for three-way change detection |
| `.fleet/template-updates/<version>/<path>` | volume | Newer template files the user has not adopted |
| `.fleet-pi-quarantine/` | volume | Legacy seed copies and foreign entries moved aside, never deleted |
| `DO_WORKSPACE_WRITABLE_FILES` | `do-workspace-store.ts` | `AGENTS.md`, `README.md` |
| `DO_WORKSPACE_WRITABLE_DIRECTORIES` | same | `artifacts/`, `evals/`, `instructions/`, `memory/`, `pi/prompts/`, `pi/skills/`, `plans/`, `scratch/`, `system/` |
| `DO_WORKSPACE_LIMITS` | same | 64 KiB per file, 2 MiB total, 500 files, 500 directories, 1024-byte paths |
| `TEXT_EXTENSIONS` | same | `.md`, `.txt`, `.json`, `.yaml`, `.yml` |
| `isPanelWritablePath` | same | Same extensions, but refuses `.fleet/` and `indexes/` |
| `bundledSeedTemplate()` | `seed-template-bundle.ts` | Inlines `templates/agent-workspace/**/*.{md,json}` and `.gitkeep` directories at build time |

## How it works

### Seeding a Daytona volume

`ensureAgentWorkspaceSeedCommand` in `apps/web/src/lib/daytona/sandbox-prepare.ts` runs on every prepare. It archives the rules below into one idempotent shell script:

- **Skip when current.** Read `.fleet/template-version`. If it is at or above the build's `SEED_TEMPLATE_VERSION`, print the version and stop.
- **Version mismatch is a skip, not an error.** The script sparse-clones `templates/agent-workspace` from the repository's default branch and reads `template.json`. If the cloned version differs from the expected one, or the template is missing, the seed is skipped and nothing is recorded, so the next prepare retries.
- **Never overwrite.** A missing destination gets `cp -R`. An identical destination is skipped. When the destination differs and the template file also changed since the last applied version (comparison against `.fleet/template/`), the new copy goes to `.fleet/template-updates/<version>/<path>` and the script prints `FLEET_PI_TEMPLATE_UPDATE=<path>`.
- **Legacy cleanup runs once.** On a volume with no recorded version, files whose path and blob hash match an entry in `templates/legacy-seed-blobs.txt` move to `.fleet-pi-quarantine/legacy-seed/`. Files the user edited, and identical content at unrelated paths, stay.
- **Bookkeeping.** The script rewrites `.fleet/template/` with the applied template, records the source commit in `.fleet/seed-revision`, and writes the version to `.fleet/template-version` only after the copy loop finishes. `template.json` itself is never copied into the volume.

`bootstrapAgentWorkspace` then runs its own pass and creates only missing directories, policy files, and the scratch marker. Health surfaces pending template copies as `template.pendingUpdateVersions`.

### Seeding the Durable Object store

`seed-template-bundle.ts` imports the template files with `import.meta.glob(..., { eager: true })`, so the Worker bundle carries the seed text without filesystem access. `bundledSeedTemplate()` throws when `template.json` has no numeric `version`, which keeps a silent empty seed from shipping.

`createDoWorkspaceStore(sql).seed(template)` mirrors the volume rules against SQLite:

- Returns early when the recorded `template-version` meta is already at or above the bundle version.
- Creates template directories, then writes each file. A file with no row is inserted with origin `template`.
- A row that differs from the incoming content, where the stored pristine copy also differs, is written to `.fleet/template-updates/<version>/<path>` with origin `fleet` for review.
- Each template file's pristine content is upserted into `fleet_workspace_template`; the version is recorded and also written as `.fleet/template-version` so workspace health reads both stores the same way.
- A seed failure is logged and never blocks chat: `#openWorkspaceStore` in `apps/web/src/lib/pi/durable/user-pi-durable.ts` swallows the error.

### The hosted fallback store

`createDoWorkspaceStore` returns a `HostedSandboxPort` (read, write, exec, list) plus store-only methods: `seed`, `templateVersion`, `writeSystem`, `mkdir`, `stat`, `entries`, `isSuperseded`, `syncToVolume`. Four tables back it: `fleet_workspace_files`, `fleet_workspace_dirs`, `fleet_workspace_template`, and `fleet_workspace_meta`.

Enforcement points:

- `normalizeStorePath` strips the volume root and the `agent-workspace/` prefix, rejects absolute paths outside the root, and rejects any `..` segment with `EACCES`.
- `write` refuses once `isSuperseded()` is true and refuses any path failing `isAgentWritablePath`.
- `exec` always returns exit code 1 with `DO_WORKSPACE_EXEC_UNAVAILABLE`, telling the user to add a Daytona key.
- `writeSystem` is the panel path: wider than the agent allowlist, still refuses `.fleet/` and `indexes/`, honours `exclusive` for create-only writes, and marks content with origin `user` so it follows the user to a volume.
- `put` enforces the byte, file, directory, and path caps. Over-limit writes fail with `EFBIG` and a message naming the limit.

The panel reaches the store through `createDurableWorkspaceFS(stub)` in `apps/web/src/lib/pi/durable/durable-workspace-fs.ts`, which POSTs `{op, path, content, exclusive}` to `https://user-pi-durable/workspace/fs`. `handleWorkspaceFsRequest` maps `DoWorkspaceError` codes back to HTTP: `ENOENT` becomes 404, everything else 400, and unexpected errors become `EIO`. Because the result is a normal `WorkspaceFS`, `bootstrapAgentWorkspace`, the tree reader, and the file reader all work unchanged.

### Handover to a volume

On the first sandbox turn after a key is added, `UserPiDurable` opens a Daytona port and chains `#syncWorkspaceStore(port)` onto a promise so handovers stay ordered and never block the stream. Retries happen on every sandbox turn until the queue settles.

```mermaid
sequenceDiagram
    participant DO as UserPiDurable
    participant Store as DoWorkspaceStore
    participant Vol as "Daytona volume"
    DO->>Store: entries() (origin user, not synced)
    loop each pending file
        DO->>Vol: read(path)
        alt absent or matches last synced content
            DO->>Vol: write(path, content)
            Note over DO: result.copied
        else volume has different content
            DO->>Vol: write(".fleet/do-import/<path>")
            Note over DO: result.conflicts
        else read or listing unconfirmable
            Note over DO: result.failed (stays pending)
        end
        DO->>Store: mark synced + synced_content
    end
    DO->>Store: setMeta("volume-canonical", "1") when any copy or conflict happened
```

`readVolumeFile` treats an empty read as "missing" only when a listing confirms it, so a transient read error leaves the file pending instead of overwriting a volume file. `volumeHasEntry` needs `list` support and throws when it cannot confirm.

After `isSuperseded()` is true, `write` and `writeSystem` raise `EACCES` with the "this workspace now lives in your Daytona sandbox" message, while reads keep serving from the store if the sandbox later disappears. Panel edits outside the agent-writable areas (for example `manifest.json`) never enter the handover queue because `syncToVolume` filters on `origin === "user" && !synced`, and only `write` and `writeSystem` set origin `user` inside the allowed areas.

### Hosted workspace context

`apps/web/src/lib/pi/durable/hosted-workspace-context.ts` builds the `workspace-context` hosted extension. It renders three prompt sections from the store: `workspace` (the policy files `AGENTS.md`, `system/identity.md`, `system/behavior.md`, `system/constraints.md`, `system/workspace-policy.md`, `system/tool-policy.md`, `system/self-improvement-policy.md`), `project-memory` (prompt-scored canonical memory), and `workspace-skills` (frontmatter name and description from `pi/skills/<name>/SKILL.md`). Caps keep a hostile workspace from flooding the prompt: 6000 chars per policy file, 16000 total, 50 skills, 240 chars per description. The snapshot is dropped on `beginTurn`, on a write to `AGENTS.md`, `system/`, `memory/project/`, or `pi/skills/`, and after any shell command that is not a plain inspection (`pwd`, `ls`, `cat`, `head`, `tail`, `wc`, `stat`).

## Integration points

- `apps/web/src/lib/workspace/workspace-context.ts` selects the store for hosted users without a Daytona key.
- `apps/web/src/routes/api/workspace/*` serves tree, file, items, search, reindex, and health over the same `WorkspaceFS`.
- `apps/web/src/lib/pi/durable/user-pi-durable.ts` owns the store lifecycle: seed at construction, handover on sandbox turns, `POST /workspace/fs` for the panel.
- Account deletion erases the store with the Durable Object.

## Entry points for modification

- Changing template content: edit only `templates/agent-workspace/**`, bump `template.json` and `SEED_TEMPLATE_VERSION` together, and run `apps/web/src/lib/workspace/__tests__/seed-template.test.ts`. That test enforces the version match, every required directory and policy file, empty project-memory stubs, no team content or machine paths, no executable code, and skill frontmatter matching the directory name.
- Adding a store-writable area: add it to `DO_WORKSPACE_WRITABLE_DIRECTORIES` and keep the mutation tiers in `templates/agent-workspace/system/workspace-policy.md` in sync.
- Changing caps: `DO_WORKSPACE_LIMITS` is the single source; messages interpolate the values.
- Changing handover behavior: `syncToVolume` and `readVolumeFile` are the only places that decide copy versus conflict versus pending.

## Key source files

| File | Role |
| --- | --- |
| `templates/agent-workspace/template.json` | Seed version metadata |
| `templates/agent-workspace/manifest.json` | Contract instance shipped with the seed |
| `templates/agent-workspace/system/workspace-policy.md` | Mutation tiers the template ships |
| `templates/legacy-seed-blobs.txt` | Historical path/blob pairs used for one-time quarantine |
| `apps/web/src/lib/daytona/sandbox-prepare.ts` | `ensureAgentWorkspaceSeedCommand`, volume migration, scratch sweep |
| `apps/web/src/lib/pi/durable/do-workspace-store.ts` | Store schema, caps, seeding, handover, panel file operations |
| `apps/web/src/lib/pi/durable/durable-workspace-fs.ts` | `WorkspaceFS` over the store via the Durable Object |
| `apps/web/src/lib/pi/durable/seed-template-bundle.ts` | Build-time template bundling |
| `apps/web/src/lib/pi/durable/hosted-workspace-context.ts` | Hosted policy, memory, and skill prompt sections |
| `apps/web/src/lib/workspace/__tests__/seed-template.test.ts` | Template invariants |

Related: [Workspace system](systems--workspace-system) · [Agent workspace contract](primitives--agent-workspace-contract) · [Sandboxing](systems--sandboxing) · [Durable agent runtime](systems--durable-agent-runtime) · [Durable hosting](apps--web--durable-hosting) · [Workspace memory](features--workspace-memory) · [Deployment](deployment)
