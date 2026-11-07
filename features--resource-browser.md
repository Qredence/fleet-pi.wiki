# Resource browser

Active contributors: Zachary Bensalem

The Resource browser is the Pi Resources panel in the right canvas. It shows what the current Pi runtime can actually load: skills, prompts, extensions, packages, themes, and the AGENTS context files that shape a session. It is a read-only inventory. Installation happens through the `resource_install` tool or Settings, not from this panel.

This page covers the panel, the resource catalog API, and the install lifecycle. For extension internals see [extensions](systems--extensions), for the full file tree see [workspace-memory](features--workspace-memory), and for the shell see [frontend](apps--web--frontend).

## Purpose

- Answer "what does the agent have available right now?" without opening `.pi/settings.json`.
- Show workspace-installed resources alongside built-in and packaged resources.
- Surface activation state so users know whether a resource is active, staged, or waiting on a reload.
- Refresh automatically after the agent installs a resource mid-conversation.
- Keep a clear distinction between Pi resources and arbitrary workspace files.

## Key abstractions

| Abstraction | Where it lives | Role |
| --- | --- | --- |
| `ChatResourceInfo` | `packages/pi-protocol/src/chat-protocol.ts` | Item shape: `name`, `path`, `workspacePath`, `source`, `activationStatus`, `installedInWorkspace`, optional description. |
| `ChatResourcesResponse` | `packages/pi-protocol/src/chat-protocol.ts` | Arrays for `packages`, `skills`, `prompts`, `extensions`, `themes`, `agentsFiles`, plus `diagnostics`. |
| `getResourceGroups` | `packages/hax-design/src/components/fleet-pi/pi/shared.tsx` | Turns the response into the six rendered groups. |
| `ResourcesPanelContent` | `packages/hax-design/src/components/fleet-pi/pi/resources-panel.tsx` | Renders notices, skeleton, and grouped chips. |
| `RIGHT_PANEL_REGISTRY.resources` | `packages/hax-design/src/components/fleet-pi/layout/right-panel-registry.tsx` | Right-panel definition titled "Pi Resources", with its refresh callback. |
| `loadChatResources` | `apps/web/src/lib/pi/runtime/resource-catalog.ts` | Server-side catalog assembly. |
| `loadWorkspaceResourceOverlay` | `apps/web/src/lib/pi/workspace-resource-catalog.ts` | Reads `agent-workspace/pi` and workspace settings. |
| `ResourceActivationStatus` | `.pi/extensions/lib/resource-install.ts` | `active`, `staged`, or `reload-required`. |
| `ResourceInstallResult` | `.pi/extensions/lib/resource-install.ts` | `kind`, `name`, `installedPath`, `activationStatus`, `settingsUpdated`, `reloadRequired`. |
| `planResourceInstallRefresh` | `apps/web/src/lib/pi/resource-install-refresh.ts` | Pure decision for when to refetch after install. |
| `useResourceInstallRefresh` | `apps/web/src/lib/pi/use-resource-install-refresh.ts` | Wires that decision into the chat page. |

## How it works

### Panel composition and groups

The right canvas renders `Pi Resources` through `RIGHT_PANEL_REGISTRY`. `ResourcesPanelContent` receives `resources`, `loading`, `error`, and the workspace tree. It shows an error notice on failure, a skeleton on first load, then one chip section per group.

`getResourceGroups` defines the order:

| Group | Label | Source |
| --- | --- | --- |
| `skills` | Skills | Workspace-installed skills from the API, merged with `agent-workspace/skills/*/SKILL.md` nodes found in the workspace tree. |
| `prompts` | Prompts | `resources.prompts`. |
| `extensions` | Extensions | `resources.extensions`. |
| `packages` | Packages | `resources.packages`. |
| `themes` | Themes | `resources.themes`. |
| `agentsFiles` | Context | `resources.agentsFiles`, usually AGENTS files. |

Each section is a list of `ResourceChip` rows. A chip shows the name, a source badge, and an activation-status badge when present. Empty groups render an `Empty` chip rather than disappearing, so the panel has a stable shape. Hover text includes the description and the displayed path.

The skills merge matters: `getWorkspaceSkillResources` reads the workspace tree directly, while the API's skills array can be limited to resources the loader resolved. Merging them means a newly written `SKILL.md` appears even before the Pi loader reports it.

### Catalog API

The panel's data comes from `GET /api/chat/resources`, handled by `apps/web/src/routes/api/chat/resources.ts`. The route authenticates with `withAuthenticatedChatRequest`, then calls `loadChatResources(context, { userId })`.

`loadChatResources`:

1. Builds `AgentSessionServices` through `createSessionServices`, using the project root and optional user id.
2. Reads workspace Pi settings from `.pi/settings.json`.
3. Asks the Pi `resourceLoader` for skills, prompts, extensions, themes, and AGENTS files.
4. Loads the workspace overlay from `agent-workspace/pi`.
5. Merges loader results with overlay entries by portable path, applying workspace metadata and activation status.
6. Converts cache-backed sandbox paths into durable `agent-workspace/...` paths for the catalog.
7. Appends diagnostics from the services and from resource-expectation checks.

The workspace overlay reads `agent-workspace/pi/extensions/staged`, `extensions/enabled`, `packages`, and uses `.pi/settings.json` compatibility entries to decide whether workspace prompts, skills, and packages are active. It never invents resources. It only annotates what exists on disk.

Themes and AGENTS files come straight from the loader. Packages come from the overlay plus workspace settings, because a package directory alone does not prove the package is active.

```mermaid
flowchart LR
  A[Browser right panel] --> B[useChatResources]
  B --> C[GET /api/chat/resources]
  C --> D[loadChatResources]
  D --> E[createSessionServices]
  E --> F[Pi resourceLoader]
  F --> G[skills / prompts / extensions / themes / AGENTS]
  D --> H[loadWorkspaceResourceOverlay]
  H --> I[agent-workspace/pi]
  H --> J[.pi/settings.json]
  G --> K[mergeResourceInfo]
  I --> K
  J --> L[activation status]
  K --> M[ChatResourcesResponse]
  L --> M
  M --> B
  B --> N[getResourceGroups]
  N --> O[Skills / Prompts / Extensions / Packages / Themes / Context]
```

### Install lifecycle

Resources are installed by the `resource_install` Pi tool in `.pi/extensions/resource-install.ts`. It accepts `kind` (`skill`, `prompt`, `extension`, `package`), `name`, `source`, `sourceType` (`content`, `path`, `url`), and an optional `activate` flag.

It resolves the write target with `resolveHarnessWriteTarget`. A local runtime writes directly into the repository. A Daytona-backed session writes into a temporary directory and uploads the result to the sandbox volume, then persists `.pi/settings.json`. This keeps workspace writes in one place whether or not a sandbox is present.

`installWorkspaceResource` in `.pi/extensions/lib/resource-install.ts` then:

- Ensures `agent-workspace/pi/{skills,prompts,extensions/staged,extensions/enabled,packages}` exist.
- Writes a skill as `agent-workspace/pi/skills/<name>/SKILL.md`.
- Writes a prompt as `agent-workspace/pi/prompts/<name>.md`.
- Writes an extension as a single TypeScript file under `extensions/staged` or `extensions/enabled`.
- Copies a package directory into `packages/<name>` after checking it looks like a Pi package.
- Adds the compatibility paths for `skills`, `prompts`, and `extensions` to `.pi/settings.json`.
- Adds the package path too when `activate: true`.

Activation status is deliberately blunt:

| Kind | `activate` absent or false | `activate: true` |
| --- | --- | --- |
| Skill | `reload-required` | `reload-required` |
| Prompt | `reload-required` | `reload-required` |
| Extension | `staged` | `reload-required` |
| Package | `staged` | `reload-required` |

Skills and prompts are content, so writing them is enough once the runtime reloads. Executable extensions and packages stay staged unless the user explicitly asks to activate them. The tool result repeats this: start a new session or reload before relying on the new resource.

`reloadRequired` is always true for an install. The Settings Pi Harness pane can later flip extensions between Active and Staged and save the resource lists.

### Refresh after install

The chat page calls `useResourceInstallRefresh` with the current messages, resource and workspace refresh callbacks, the session id, and whether the workspace tree is loaded.

`planResourceInstallRefresh` scans assistant messages for `tool-resource_install` parts whose state is `output-available` and whose `details.installedPath` is a string. It dedupes by `toolCallId` in a ref set that clears when the session changes. When it finds a new completed install, the hook refreshes resources and refreshes the workspace tree if it was already loaded or is expected to load.

This means an install from chat updates the panel without a page reload, but it does not activate the resource. Activation still requires a runtime reload or a new session. A settings save also invalidates the resources query, so toggling extensions in Settings refreshes the same panel.

### Resources versus workspace files

The two right-panel views answer different questions:

- Pi Resources is the resolved loader inventory. It is organized by resource type and is the place to check activation state and diagnostics.
- Workspace is the raw `agent-workspace/` tree with file preview. It includes memory, plans, evals, artifacts, and anything else the agent wrote.

They overlap on `agent-workspace/pi`, but the resource panel filters to loadable Pi resource types and adds status metadata. A file can exist in the workspace tree and never appear in Pi Resources, for example a plan or a scratch note. A package can appear in Pi Resources while its full file tree is only browsable through Workspace.

The workspace tree is also the fallback signal for new skills, as described above. `countWorkspaceFiles`, `findWorkspaceNode`, and `displayResourcePath` in `shared.tsx` support that relationship and path display.

## Integration points

- `apps/web/src/routes/index.tsx` fetches resources with `useChatResources`, passes them to `RightPanelProvider`, and triggers `useResourceInstallRefresh`.
- `apps/web/src/lib/pi/chat-queries.ts` owns the `["chat", "resources"]` key and invalidates it after settings and provider changes.
- `packages/hax-design/src/components/fleet-pi/layout/right-panel-registry.tsx` maps the resources tab to `ResourcesPanelContent` and `refreshResources`.
- `apps/web/src/lib/pi/runtime/session-factory.ts` creates the `resourceLoader` that produces the catalog.
- `apps/web/src/lib/pi/workspace-resource-catalog.ts` supplies overlay entries and activation metadata.
- `.pi/extensions/resource-install.ts` exposes the install tool; `.pi/extensions/lib/resource-install.ts` performs the writes.
- `apps/web/src/lib/pi/slash-commands.ts` turns active skills and prompts into InputBar slash commands when `enableSkillCommands` is on.
- [workspace-memory](features--workspace-memory) covers the non-resource parts of the same workspace tree.

## Key source files

| File | Purpose |
| --- | --- |
| `packages/hax-design/src/components/fleet-pi/pi/resources-panel.tsx` | Panel content, error and loading states. |
| `packages/hax-design/src/components/fleet-pi/pi/shared.tsx` | Group definitions, skill merge, path display, chip section. |
| `packages/hax-design/src/components/fleet-pi/pi/workspace-panel.tsx` | Adjacent Workspace tree and preview panel. |
| `packages/hax-design/src/components/fleet-pi/layout/right-panel-registry.tsx` | Right-panel tab registry and refresh wiring. |
| `apps/web/src/routes/api/chat/resources.ts` | `GET /api/chat/resources`. |
| `apps/web/src/lib/pi/runtime/resource-catalog.ts` | `loadChatResources` assembly. |
| `apps/web/src/lib/pi/workspace-resource-catalog.ts` | Workspace overlay and activation status. |
| `apps/web/src/lib/pi/resource-install-refresh.ts` | Pure refresh-plan logic. |
| `apps/web/src/lib/pi/use-resource-install-refresh.ts` | Refresh effect and per-session dedupe. |
| `.pi/extensions/resource-install.ts` | `resource_install` tool definition and sandbox upload. |
| `.pi/extensions/lib/resource-install.ts` | File writes, package checks, settings updates, status rules. |
| `packages/pi-protocol/src/chat-protocol.ts` | `ChatResourceInfo` and `ChatResourcesResponse`. |
| `packages/pi-protocol/src/hosted-resources.ts` | Bundled hosted extension names used by Settings. |

## Entry points for modification

- Add a resource group: extend `ChatResourcesResponse`, populate it in `loadChatResources`, then add an entry in `getResourceGroups` with an icon. The panel maps groups generically.
- Change activation semantics: edit `activationStatusFor` in `.pi/extensions/lib/resource-install.ts` and `activationStatusForWorkspacePath` in `workspace-resource-catalog.ts` together. The two paths must agree.
- Change install targets or validation: edit `installSkill`, `installPrompt`, `installExtension`, or `installPackage` in the extension library.
- Change refresh behavior: edit `planResourceInstallRefresh` for decision logic and `useResourceInstallRefresh` for effect wiring.
- Change how workspace skills appear: edit `getWorkspaceSkillResources` in `shared.tsx` and the skills merge in `loadChatResources`.
- Add diagnostics: extend `collectDiagnostics` or `collectResourceExpectationDiagnostics` rather than formatting messages in the panel.

## Related links

- [provider-model-catalog](systems--provider-model-catalog)
- [extensions](systems--extensions)
- [workspace-memory](features--workspace-memory)
- [frontend](apps--web--frontend)
- [security](security)
- [fleet-pi-shell](packages--hax-design--fleet-pi-shell)
- [workspace-and-platform-endpoints](api--workspace-and-platform-endpoints)
