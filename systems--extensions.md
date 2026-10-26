# Pi extensions

Active contributors: Zachary Bensalem

Pi extensions attach tools, slash commands, providers, and event hooks to a live agent session. Fleet ships a set of built-ins, two vendored TUI bundles, workspace skills, workspace-installed resources, and npm packages. Loading is owned by Pi's `ResourceLoader`; Fleet controls which paths and factories it sees.

## Purpose

- Give the agent Fleet-specific tools: workspace orientation, safe writes, resource installation, project inventory, URL fetch, and Daytona-backed execution.
- Supply extension hooks that inject mode and workspace context, enforce trust, and register providers.
- Load user-installed skills, prompts, extensions, and packages from `agent-workspace/pi/` without rebuilding the app.
- Keep executable installs explicit: extensions and packages are staged unless the user asks to activate them.
- Preserve upstream provenance for vendored bundles.

## Directory layout

| Path | Contents |
| --- | --- |
| `.pi/settings.json` | Resource paths, npm packages, default thinking level |
| `.pi/extensions/*.ts` | Fleet built-in extensions |
| `.pi/extensions/lib/` | Shared install, trust, path, and identity helpers |
| `.pi/extensions/vendor/filechanges/` | Vendored TUI change tracker |
| `.pi/extensions/vendor/subagents/` | Vendored subagent runner |
| `.pi/extensions/vendor/web-fetch/` | Compatibility re-export of the root web-fetch extension |
| `.pi/skills/` | Symlinked and local skills |
| `.pi/npm/` | Installed npm package payloads |
| `agent-workspace/pi/skills/` | Workspace-installed skills |
| `agent-workspace/pi/prompts/` | Workspace-installed prompts |
| `agent-workspace/pi/extensions/staged/` | Installed but inactive extensions |
| `agent-workspace/pi/extensions/enabled/` | Active extensions |
| `agent-workspace/pi/packages/` | Installed Pi package bundles |

## Key abstractions

| Term | Meaning |
| --- | --- |
| `ExtensionAPI` | Pi surface for `registerTool`, `registerCommand`, `registerProvider`, and `on(event)` |
| Inline extension | Factory passed at services creation instead of discovered from disk |
| Staged | Written to `extensions/staged`, not loaded |
| Enabled | Written to `extensions/enabled` and loaded on reload |
| Reload-required | Install succeeded but a new session or app reload is needed |
| ResourceLoader | Pi component that discovers skills, prompts, extensions, themes, and AGENTS files |

## Extension inventory

| Extension | File | Tools | Hooks / providers |
| --- | --- | --- | --- |
| resource-install | `.pi/extensions/resource-install.ts` | `resource_install` | none |
| workspace-context | `.pi/extensions/workspace-context.ts` | none | `before_agent_start`, `context` |
| workspace-index | `.pi/extensions/workspace-index.ts` | `workspace_index` | none |
| workspace-write | `.pi/extensions/workspace-write.ts` | `workspace_write` | none |
| project-inventory | `.pi/extensions/project-inventory.ts` | `project_inventory` | none |
| web-fetch | `.pi/extensions/web-fetch.ts` | `web_fetch` | none |
| trust-handler | `.pi/extensions/trust-handler.ts` | none | `project_trust`, `session_start` |
| daytona-sandbox | `.pi/extensions/daytona-sandbox.ts` | `daytona_get_status`, `preview_url`, sandbox-backed `bash`, `read`, `write`, `edit`, `ls`, `find`, `grep` | `session_start`, `before_agent_start`, `session_shutdown`, `user_bash` |
| bedrock-bearer-auth | `.pi/extensions/bedrock-bearer-auth.ts` | none | registers `amazon-bedrock` provider |
| filechanges (vendored) | `.pi/extensions/vendor/filechanges/index.ts` | none | commands `filechanges`, `filechanges-accept`, `filechanges-decline`; `session_start`, `session_switch`, `session_tree`, `session_fork`, `tool_call`, `tool_result` |
| subagents (vendored) | `.pi/extensions/vendor/subagents/index.ts` | `subagent`, `safe_bash` | none |
| web-fetch compatibility (vendored) | `.pi/extensions/vendor/web-fetch/index.ts` | re-exports `web_fetch` | none |
| workspace-improver (workspace) | `agent-workspace/pi/extensions/workspace-improver.ts` | `workspace_improver` | none |
| explorator (workspace) | `agent-workspace/pi/extensions/enabled/explorator-agent.ts` | registers subagent `explorator` | none |

`daytona-sandbox` replaces Pi's local tools with sandbox operations when a session is attached. When Daytona is expected but the sandbox is warming or missing, the tool throws or returns a failure; it never falls back to the host. `preview_url` distinguishes public and private sandboxes.

`workspace-context` applies the Fleet Pi identity, drops product `AGENTS.md` files when running inside the user volume, injects mutation tiers and canonical memory at session start, and refreshes recall context on later turns while keeping only the latest workspace-context message.

## Resource loading

`createSessionServices` in `apps/web/src/lib/pi/runtime/session-factory.ts` builds `AgentSessionServices` and passes `resourceLoaderOptions` to Pi:

- `extensionFactories` always includes the inline `fleet-pi-core` identity extension and `fleet-pi-plan-mode`.
- When `.pi/extensions` is not discoverable, for example in the Worker bundle, it also inlines `bedrock-bearer-auth`, `daytona-sandbox`, `trust-handler`, and `web-fetch` from `fleet-pi-core-extensions.ts`.
- `extensionsOverride` strips the stock `npm:@daytona/pi` extension because Fleet uses its own adapter.
- `resourceLoaderReloadOptions.resolveProjectTrust` delegates to `resolveLoaderProjectTrust`.

Pi then discovers the rest from `.pi/settings.json`. That file lists npm packages (`pi-autoresearch`, `pi-skill-palette`, `pi-autocontext`, `pi-web-access`), workspace skills, enabled extensions, and prompts. Vendored extensions auto-load without being listed.

`.pi/skills/` contains two kinds of entries: symlinks into `.agents/skills/` (for example `agent-elements`, `baseline-ui`, `codebase-design`, `neon-postgres`, `openui`) and local directories such as `agent-ui-workflows`, `chat-runtime-debugging`, and `fleet-pi-orientation`.

## Workspace-installed resources

`resource_install` is the only supported way for the agent to add Pi resources. `installWorkspaceResource` normalizes the name, loads content, path, or a public HTTPS/GitHub URL, then writes:

- Skills to `agent-workspace/pi/skills/<name>/SKILL.md`, requiring SKILL-style Markdown.
- Prompts to `agent-workspace/pi/prompts/<name>.md`.
- Extensions to `extensions/staged` by default or `extensions/enabled` with `activate: true`.
- Packages, from a project-relative directory, to `agent-workspace/pi/packages/<name>` after a `package.json` check.

Every install calls `ensureWorkspacePiSettings`, which adds the workspace paths to `.pi/settings.json` idempotently:

```json
{
  "skills": ["../agent-workspace/pi/skills"],
  "prompts": ["../agent-workspace/pi/prompts"],
  "extensions": ["../agent-workspace/pi/extensions/enabled"]
}
```

An activated package is also added to `packages`.

### Staged, active, and reload lifecycle

| Kind | Default state | Activation |
| --- | --- | --- |
| Skill | Installed, `reload-required` | New session or app reload |
| Prompt | Installed, `reload-required` | New session or app reload |
| Extension | `staged`, `reload-required` | Move to `enabled` only on explicit `activate: true` |
| Package | Copied, `reload-required` | Listed in `packages` only on explicit `activate: true` |

`ResourceInstallResult` reports `activationStatus`, `installedPath`, `reloadRequired`, and `settingsUpdated`. The tool output tells the user to start a new session or reload before relying on the resource. On a sandbox-backed harness, files are written to a temporary directory, uploaded to the sandbox volume, and the resulting settings are persisted.

## Vendored bundles and UPSTREAM.md

`filechanges` and `subagents` come from `amosblomqvist/pi-config` at commit `575a0a5261ada93cf09189ebd59a508040f866f9`. Each directory carries an `UPSTREAM.md` with source URL, commit, scope note, and refresh instructions. The note records that hosted Agent does not load these TUI bundles. When refreshing, replace the directory from upstream, keep `UPSTREAM.md`, and keep the root `pnpm-lock.yaml` as the only lockfile.

`vendor/web-fetch/index.ts` exists only for path compatibility and re-exports the root extension.

## Integration points

- The runtime injects inline extensions; see [Chat runtime](systems--chat-runtime).
- Plan mode is itself an extension and owns per-mode tool sets; see [Modes and plan mode](features--modes-and-plan-mode).
- The Settings dialog and resource browser surface installed resources; see [Settings and providers](features--settings-and-providers) and [Resource browser](features--resource-browser).
- Workspace paths and mutation tiers are defined in [Workspace system](systems--workspace-system) and [Agent workspace contract](primitives--agent-workspace-contract).
- Hosted tools are a separate registry in `apps/web/src/lib/pi/durable/hosted-tool-registry.ts`; see [Durable agent runtime](systems--durable-agent-runtime).

## Key source files

| File | Responsibility |
| --- | --- |
| `.pi/settings.json` | Resource paths, packages, thinking level |
| `.pi/extensions/resource-install.ts` | `resource_install` tool |
| `.pi/extensions/lib/resource-install.ts` | Install mechanics and activation status |
| `.pi/extensions/workspace-write.ts` | Tiered workspace writes |
| `.pi/extensions/workspace-context.ts` | Identity and memory context |
| `.pi/extensions/daytona-sandbox.ts` | Sandbox-backed tools |
| `.pi/extensions/trust-handler.ts` | Headless and interactive trust decisions |
| `apps/web/src/lib/pi/runtime/fleet-pi-core-extensions.ts` | Inline extension set and workspace tool removal |
| `apps/web/src/lib/pi/runtime/session-factory.ts` | Loader options and extension factories |
| `apps/web/src/lib/pi/runtime/resource-catalog.ts` | Resource listing for the UI |

## Entry points for modification

- Add a built-in tool in a new `.pi/extensions/<name>.ts`; add it to the plan and mode allowlists if the agent should call it.
- Change install targets or activation rules in `.pi/extensions/lib/resource-install.ts`.
- Change inline loading or hosted fallbacks in `fleet-pi-core-extensions.ts`.
- Change discovered paths in `.pi/settings.json`, not in the loader.
- Refresh vendored code directory by directory and update `UPSTREAM.md` in the same change.

## Related links

[Pi integration](apps--web--pi-integration) · [Settings and providers](features--settings-and-providers) · [Resource browser](features--resource-browser) · [Provider and model](primitives--provider-and-model) · [Durable agent runtime](systems--durable-agent-runtime)
