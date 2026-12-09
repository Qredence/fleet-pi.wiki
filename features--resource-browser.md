# Resource browser

Active contributors: Zachary Bensalem

The right panel is the workspace view next to the transcript. It holds three tabs, each scoped to `agent-workspace/`: Pi Resources (what Pi can load), Workspace (the file tree), and Artifacts (generated output). On desktop it opens inline at half the viewport and can be dragged wider; below 960px it becomes an overlay sheet.

## Purpose

- Show which Pi skills, prompts, extensions, packages, and themes are present, and whether they are active, staged, or reload-required.
- Browse `agent-workspace/` without leaving the chat, with a file preview capped at 256 KB.
- Surface `artifacts/` separately because generated output is not part of the agent home's source of truth.
- Keep every read workspace-scoped so a panel cannot escape the project root.

## Key abstractions

| Name | Defined in | Meaning |
| --- | --- | --- |
| `RIGHT_PANEL_REGISTRY` | `packages/hax-design/src/components/fleet-pi/layout/right-panel-registry.tsx` | `Record<ActiveRightPanel, RightPanelDefinition>` for `resources`, `workspace`, `artifacts` |
| `RightPanelContentProps` | same file | The full prop bag a panel receives: mode, models, settings, resources, workspace tree, refresh handlers, `loadWorkspaceFile` |
| `ResourcesPanelContent` | `packages/hax-design/src/components/fleet-pi/pi/resources-panel.tsx` | Renders grouped resource chip sections or a skeleton |
| `getResourceGroups(resources, workspace)` | `packages/hax-design/src/components/fleet-pi/pi/shared.tsx` | Group ids: `skills`, `prompts`, `extensions`, `packages`, `themes`, `agentsFiles` |
| `ResizableCanvas` | `packages/hax-design/src/components/fleet-pi/pi/resizable-canvas.tsx` | Pointer-drag width control with loading state |
| `ChatResourceInfo` | `packages/pi-protocol/src/chat-protocol.ts` | `{ name, description?, activationStatus?, ... }` per resource |
| `WorkspaceTreeNode` | `packages/pi-protocol/src/chat-protocol.ts` | Tree node with `name`, `path`, children |
| `WorkspaceFileResponse` | `packages/pi-protocol/src/chat-protocol.ts` | `{ path, name, content, mediaType, size, status }` where status is `ok`, `too-large`, or `unsupported` |
| `WORKSPACE_PREVIEW_MAX_BYTES` | `apps/web/src/lib/workspace/server.ts` | `256 * 1024` |

## How it works

Three tabs share one resizable canvas. Pi Resources groups skills, prompts, and extensions with source and status labels.

![Fleet Pi Resources panel](../images/web-resources-panel.png)

Workspace is a tree over `agent-workspace/` with a preview pane for the selected file.

![Fleet Pi Workspace panel](../images/web-workspace-panel.png)

### From launcher to canvas

```mermaid
graph LR
    Header["ChatHeader launcher"] --> Shell["RightPanelShell"]
    Shell --> Registry["RIGHT_PANEL_REGISTRY"]
    Registry --> Resources["ResourcesPanelContent"]
    Registry --> Workspace["WorkspacePanelContent"]
    Registry --> Artifacts["ArtifactsPanelContent"]
    Shell --> Resize["ResizableCanvas"]
    Resources --> ResAPI["GET /api/chat/resources"]
    Workspace --> TreeAPI["GET /api/workspace/tree"]
    Workspace --> FileAPI["GET /api/workspace/file"]
    Artifacts --> TreeAPI
    FileAPI --> Store["Workspace server / FS"]
```

`RightPanelShell` reads the active tab from the right-panel context, looks the definition up in `RIGHT_PANEL_REGISTRY`, and renders `definition.render(props)` inside `ResizableCanvas`. The definition also supplies the title, icon, loading predicate, refresh callback, and test ids (`pi-resources-canvas`, `pi-workspace-canvas`, `pi-artifacts-canvas`, plus `-mobile-panel` variants). Adding a tab means adding a registry entry, not editing the shell.

Panel state lives in `apps/web/src/lib/pi/use-chat-shell-state.ts` as `rightPanel`, `selectedWorkspacePath`, and `resourceCanvasWidth`, so switching tabs or resizing does not reset the conversation.

### Pi Resources

`ResourcesPanelContent` renders one `ResourceChipSection` per group returned by `getResourceGroups`. The groups come from `GET /api/chat/resources`, which returns `{ skills, prompts, extensions, packages, themes, agentsFiles }` plus workspace-derived entries. Each `ChatResourceInfo` carries `activationStatus`:

| Status | Meaning in the UI |
| --- | --- |
| `active` | Pi has loaded the resource for this session |
| `staged` | Installed under `agent-workspace/pi/` but not activated |
| `reload-required` | Installed and enabled; needs the next session to take effect |

This distinction mirrors the install rule: chat-driven installs land under `agent-workspace/pi/{skills,prompts,extensions,packages}`, skills and prompts apply after a reload, and extensions and packages stay staged until the user asks to activate them. `resource_install` is the tool that performs the write; see [Modes and plan mode](features--modes-and-plan-mode).

### Workspace and Artifacts

Both tabs take the same `WorkspaceTreeResponse` from `GET /api/workspace/tree` and the same `loadWorkspaceFile` callback. They differ in scope: Workspace shows the whole `agent-workspace/` tree, Artifacts narrows to `<workspace root>/artifacts` through `getArtifactsScopePath` in `packages/hax-design/src/components/fleet-pi/pi/artifacts-utils.ts`. `isPathWithinScope` in `packages/hax-design/src/lib/workspace-path-nav.ts` keeps path navigation inside the owning tab, so a link cannot open a file from the other tab's subtree.

File preview goes through `GET /api/workspace/file`. The server resolves the requested path against the workspace root, rejects anything that escapes it, then:

- returns `status: "too-large"` with empty content when the file exceeds 256 KB (`WORKSPACE_PREVIEW_MAX_BYTES`);
- samples the first 8 KB (`BINARY_SAMPLE_BYTES`) to decide whether the file is binary, returning `status: "unsupported"` with `mediaType: "application/octet-stream"`;
- otherwise returns `status: "ok"` with `mediaType` set to `text/markdown`, `text/plain`, or `application/octet-stream`.

Those three response fields are exactly what the client needs to choose between markdown rendering, plain text, and a "cannot preview" notice.

Content search uses `GET /api/workspace/search?q=…`, which returns `createWorkspaceSearchResponse(context, q)`. `GET /api/workspace/health` reports store availability, and `POST /api/workspace/reindex` rebuilds the index. On hosted deploys the same routes are served from the Daytona volume or, without a Daytona key, from the Durable Object workspace store described in [Workspace store and seeding](systems--workspace-store-and-seeding).

### Install-flow entry points

Pi Resources is not read-only in every sense. Three entry points create resources:

| Entry | Trigger | Path |
| --- | --- | --- |
| Chat | User asks for a skill or prompt | `resource_install` tool under `agent-workspace/pi/` |
| Settings | Skills section toggles | `packages/hax-design/src/components/fleet-pi/pi/config-panel/sections/resources-section.tsx` writing settings |
| Slash command | `/config`, `/settings` open the dialog | `apps/web/src/lib/pi/use-local-slash-actions.ts` |

There is no drag-and-drop uploader in the panel; the panel shows state, and the write paths live in the tool and settings layers.

## Integration points

| Direction | Interface |
| --- | --- |
| Shell in | `RightPanelProvider` in `packages/hax-design/src/components/fleet-pi/layout/right-panel-context.tsx` supplies `chatPanelData`, `settingsActions`, `workspaceTree` |
| Server in | `GET /api/chat/resources` (`apps/web/src/routes/api/chat/resources.ts`), `GET /api/workspace/tree`, `file`, `search`, `health` |
| Protocol | `ChatResourcesResponse`, `WorkspaceTreeNode`, `WorkspaceTreeResponse`, `WorkspaceFileResponse` |
| Path guard | `isPathWithinScope`, `WORKSPACE_ARTIFACTS_SCOPE` in `packages/hax-design/src/lib/workspace-path-nav.ts` |
| Layout constants | `RESOURCE_CANVAS_VIEWPORT_RATIO` and related values in `packages/hax-design/src/lib/layout-constants.ts` |

## Entry points for modification

| Change | File |
| --- | --- |
| Add a tab | `packages/hax-design/src/components/fleet-pi/layout/right-panel-registry.tsx` plus a panel component |
| Change tab titles or icons | `RIGHT_PANEL_REGISTRY` entries |
| Change preview size limit or binary detection | `apps/web/src/lib/workspace/server.ts` |
| Change resource grouping | `getResourceGroups` in `packages/hax-design/src/components/fleet-pi/pi/shared.tsx` |
| Change resize bounds | `packages/hax-design/src/lib/layout-constants.ts` and `packages/hax-design/src/components/fleet-pi/pi/resizable-canvas.tsx` |
| Add a workspace route | `apps/web/src/routes/api/workspace/` |

## Key source files

| File | Role |
| --- | --- |
| `packages/hax-design/src/components/fleet-pi/layout/right-panel-registry.tsx` | Tab registry |
| `packages/hax-design/src/components/fleet-pi/layout/right-panel-shell.tsx` | Launcher and canvas host |
| `packages/hax-design/src/components/fleet-pi/pi/resources-panel.tsx` | Pi Resources tab |
| `packages/hax-design/src/components/fleet-pi/pi/workspace-panel.tsx` | Workspace tab |
| `packages/hax-design/src/components/fleet-pi/pi/artifacts-panel.tsx` | Artifacts tab |
| `packages/hax-design/src/components/fleet-pi/pi/resizable-canvas.tsx` | Width control |
| `apps/web/src/routes/api/chat/resources.ts` | Resources endpoint |
| `apps/web/src/lib/workspace/server.ts` | Tree, preview, search implementation |

Related: [Features](features) · [Chat](features--chat) · [Workspace memory](features--workspace-memory) · [Agent workspace contract](primitives--agent-workspace-contract) · [Workspace system](systems--workspace-system) · [Fleet Pi shell](packages--hax-design--fleet-pi-shell) · [Workspace endpoints](api--workspace-and-platform-endpoints)
