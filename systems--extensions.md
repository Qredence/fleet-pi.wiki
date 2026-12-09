# Extensions

Active contributors: Zachary Bensalem

Pi loads extensions from `.pi/extensions/`. Fleet Pi ships a first-party set there, vendors three upstream bundles, bundles a small subset for the hosted runtime, and lets the agent install more into `agent-workspace/pi/`. This page maps those layers and the staged-versus-active rule.

## Purpose

Extensions are how the agent gets workspace tools that are not part of Pi's core: `workspace_index`, `workspace_write`, `resource_install`, `project_inventory`, `web_fetch`, plus the Daytona adapter. They are plain TypeScript files discovered at session start, so they are reviewable in a diff rather than compiled into a binary.

Three environments load them differently: local dev and the Pi CLI read `.pi/extensions/` from disk, the hosted Worker bundle loads a fixed set inline, and the Durable Object runtime loads only the small bundled hosted set.

## Directory layout

```text
.pi/extensions/
├── workspace-context.ts     identity + workspace boot, memory, active plan
├── workspace-index.ts       read-only workspace map tool
├── workspace-write.ts       tiered writes into agent-workspace/
├── project-inventory.ts     resource and surface summary tool
├── resource-install.ts      install skills, prompts, extensions, packages
├── trust-handler.ts         project trust decisions
├── web-fetch.ts             public HTTPS fetch with host validation
├── bedrock-bearer-auth.ts   Bedrock bearer-token provider override
├── daytona-sandbox.ts       Fleet Daytona adapter (bash/read/write/...)
├── lib/
│   ├── safe-path.ts             traversal and symlink checks
│   ├── url-security.ts          DNS-pinned public HTTPS fetch
│   ├── mutation-tier.ts         re-export of apps/web mutation tiers
│   ├── project-trust.ts         re-export of volume trust helpers
│   ├── resource-install.ts      install implementation
│   ├── workspace-memory-index.ts  canonical memory reader
│   ├── sandbox-prompt-cwd.ts    sandbox cwd in the system prompt
│   ├── harness-write.ts         host-or-sandbox write bridge
│   └── fleet-pi-identity.ts     Fleet Pi prompt section
└── vendor/
    ├── subagents/           upstream bundle + UPSTREAM.md
    ├── filechanges/         upstream bundle + UPSTREAM.md
    └── web-fetch/index.ts   re-export of ../../web-fetch.ts
```

Workspace-installed resources live outside this tree, under `agent-workspace/pi/{skills,prompts,extensions,packages}`.

## Key abstractions

| Abstraction | Location | Behavior |
| --- | --- | --- |
| `ExtensionAPI` handlers | every first-party file | `before_agent_start`, `context`, `session_start`, `session_shutdown`, `project_trust` |
| `workspace_index` | `.pi/extensions/workspace-index.ts` | Read-only map of start-here files, `system/`, memory, plans, skills, evals, artifacts, scratch, and missing paths |
| `workspace_write` | `.pi/extensions/workspace-write.ts` | Path must start with `agent-workspace/`, no `..`, validated by `evaluateWorkspaceWrite` |
| `resource_install` | `.pi/extensions/resource-install.ts` | `kind` is `skill`, `prompt`, `extension`, or `package`; `sourceType` is `content`, `path`, or `url` |
| `installWorkspaceResource` | `.pi/extensions/lib/resource-install.ts` | Returns `activationStatus`, `installedPath`, `reloadRequired`, `settingsUpdated` |
| `resolveHarnessWriteTarget` | `.pi/extensions/lib/harness-write.ts` | Process-global bridge; host by default, sandbox when the web server registers a resolver |
| `decideHeadlessProjectTrust` | re-exported via `.pi/extensions/lib/project-trust.ts` | The volume root is trusted, `system/` and `evals/` are not |
| `fetchPublicHttpsUrl` | `.pi/extensions/lib/url-security.ts` | HTTPS only, blocks private and link-local hosts and addresses, pins the resolved address |
| `selectHostedExtensions` | `packages/pi-protocol/src/hosted-resources.ts` | Keeps `hosted-sandbox`, `workspace-context`, `workspace-status`; returns the rest as `unavailable` |
| `EXPECTED_PROJECT_EXTENSION_NAMES` | `apps/web/src/lib/pi/resource-expectations.ts` | Seven names whose absence becomes a diagnostics string |

## How it works

### Where extensions load from

```mermaid
graph TD
    Session["Session start"] --> Discover{"hasDiscoverableProjectExtensions"}
    Discover -->|yes| Disk["Load .pi/extensions from disk"]
    Discover -->|no, Worker bundle| Inline["buildFleetPiInlineExtensions"]
    Inline --> Core["fleet-pi-core identity section"]
    Inline --> Free["WORKSPACE_FREE_EXTENSIONS inline"]
    Disk --> Loader["Pi resource loader"]
    Free --> Loader
    Loader --> Tools["Registered tools"]
    Loader --> Diagnostics["collectDiagnostics"]
    WorkspacePi["agent-workspace/pi"] --> Loader
    Settings[".pi/settings.json bridge"] --> Loader
```

The Durable Object runtime bypasses this entirely: `apps/web/src/lib/pi/durable/hosted-harness.ts` installs only the `BUNDLED_HOSTED_EXTENSIONS` names and never evaluates volume JavaScript.

### First-party extensions

`workspace-context.ts` runs on `before_agent_start`. It applies the Fleet Pi identity section, builds a boot block naming the mutation tiers, includes the active plan, and appends prompt-scored project memory. It also rewrites an existing workspace-context message on `context` so a long session does not accumulate copies.

`workspace-write.ts` is the only tool that writes into `agent-workspace/` with a policy decision. It rejects absolute paths, paths outside `agent-workspace/`, and any `..` segment, then asks `evaluateWorkspaceWrite`. A protected path needs `override: true`, a rationale-required path needs a non-empty `rationale`, and a free path passes. The write goes through `safe-path.ts`, which resolves the parent with `realpath`, rejects symlinked roots and leaves, and writes without following links.

`workspace-index.ts` registers a read-only tool that resolves a fixed list of entry files across the contract sections and reports missing ones. `project-inventory.ts` lists entries in `.pi/skills`, `.pi/prompts`, `.pi/extensions`, and the four `agent-workspace/pi` directories.

`trust-handler.ts` answers Pi's `project_trust` event. In `print`, `json`, and `rpc` modes it defers to `decideHeadlessProjectTrust`: trusted inside `/home/daytona/agent-workspace`, not trusted under `system/` or `evals/`. In `tui` it auto-approves workspace-native resource paths and leaves protected paths undecided so the user is asked.

`web-fetch.ts` rewrites `github.com/.../blob/...` to raw content, caps a response at 100,000 bytes, times out at 15 seconds, and fetches only through `fetchPublicHttpsUrl`. `bedrock-bearer-auth.ts` registers `amazon-bedrock` with `authHeader: true` when `AWS_BEARER_TOKEN_BEDROCK` is set. `daytona-sandbox.ts` is covered in [Sandboxing](systems--sandboxing).

### Helpers and re-exports

`.pi/extensions/lib/` exists so extension files can import shared logic without importing `apps/web`. `mutation-tier.ts`, `project-trust.ts`, and `workspace-memory-index.ts` are thin re-exports of `apps/web/src/lib/pi/*`; the memory re-export adds a local reader built on `node:fs/promises`. That keeps one implementation of the tier rules while letting the Pi CLI load the folder with no web bundle.

`harness-write.ts` is the deliberate bridge. It stores a resolver on a `Symbol.for("fleet-pi.harness-write")` global because Pi's `jiti` loader and the server bundle instantiate the module separately. When `requireHarnessWriteResolver()` has been called and no resolver is registered, writes return `unavailable` instead of falling back to the host.

### Vendored extensions

`vendor/subagents` and `vendor/filechanges` come from `https://github.com/amosblomqvist/pi-config` at commit `575a0a5261ada93cf09189ebd59a508040f866f9`; each carries an `UPSTREAM.md` recording source, commit, and refresh instructions. Both are TUI-oriented, and the hosted Agent runtime does not load them. `vendor/web-fetch/index.ts` is a one-line re-export of the first-party `web-fetch.ts`, so the vendored path resolves to the maintained implementation.

### Staged versus active resources

`installWorkspaceResource` writes to fixed locations:

| Kind | Target | Activation |
| --- | --- | --- |
| `skill` | `agent-workspace/pi/skills/<name>/SKILL.md` | `reload-required` |
| `prompt` | `agent-workspace/pi/prompts/<name>.md` | `reload-required` |
| `extension` | `agent-workspace/pi/extensions/{enabled\|staged}/<name>.ts` | `enabled` only with `activate: true`, else `staged` |
| `package` | `agent-workspace/pi/packages/<name>/` | `reload-required` when activated; path added to settings |

Skills must look like SKILL.md Markdown, extensions must export a default function, and packages must be a directory with a valid Pi package manifest. URL installs are limited to 250,000 bytes with a 15-second timeout. After any install, `ensureWorkspacePiSettings` adds `../agent-workspace/pi/{skills,prompts,extensions/enabled}` to `.pi/settings.json` and, for an activated package, its relative path under `packages`.

That is why extensions and packages are staged: a file in `extensions/staged/` is discoverable but not loaded, because only `extensions/enabled` is listed in settings. The agent must not set `activate: true` unless the user explicitly asked to install and activate.

`resource_install` resolves its write target first. On a hosted deploy the target is a sandbox or `unavailable`; the shared git `agent-workspace` checkout is never written, because `resolveHarnessWriteTarget` returns `unavailable` whenever `isDeployedChatRuntimeSurface()` is true and no sandbox resolves.

### Hosted extension bundling

The Worker bundle may have no discoverable `.pi/extensions` directory, so `apps/web/src/lib/pi/runtime/fleet-pi-core-extensions.ts` provides two fallbacks. `createFleetPiCoreExtension(workspace)` always loads an inline `fleet-pi-core` extension that applies the Fleet Pi identity section and, when no tools are available, the no-tools notice; the section is keyed, so the file-based `workspace-context` extension setting the same key cannot duplicate it. `WORKSPACE_FREE_EXTENSIONS` (`bedrock-bearer-auth`, `daytona-sandbox`, `trust-handler`, `web-fetch`) loads inline only when `hasDiscoverableProjectExtensions` is false.

The Durable Object harness uses a smaller set. `BUNDLED_HOSTED_EXTENSIONS` in `packages/pi-protocol/src/hosted-resources.ts` is `hosted-sandbox`, `workspace-context`, and `workspace-status`; `selectHostedExtensions` filters a requested list to those names and reports the rest as `unavailable`. `apps/web/src/lib/pi/durable/hosted-harness.ts` installs `hosted-sandbox` over a `HostedSandboxPort`, adds a `workspace_status` tool when that name is enabled, and wires `createHostedWorkspaceContext` for policy, memory, and skill sections. Volume JavaScript is never evaluated.

### Resource catalog and expectations

`apps/web/src/lib/pi/runtime/resource-catalog.ts` builds `GET /api/chat/resources` from Pi's loaded skills, prompts, extensions, and themes, merged with `loadWorkspaceResourceOverlay` so staged extensions and workspace packages appear with their activation state. Paths are rewritten through `resourceCachePathToSandbox` into `agent-workspace/...` form, because a catalog pick must save a durable workspace path and not a disposable temp directory.

`apps/web/src/lib/pi/resource-expectations.ts` holds `EXPECTED_PROJECT_EXTENSION_NAMES`: `project-inventory`, `workspace-index`, `workspace-write`, `workspace-context`, `web-fetch`, `resource-install`, `daytona-sandbox`. Any missing name becomes `Missing expected Pi extension: <name>` in `diagnostics`, which is how a broken extension load surfaces in Settings instead of failing later. `apps/web/src/lib/pi/resource-install-refresh.ts` decides whether the Workspace panel needs a refresh after an install: it collects completed `tool-resource_install` calls that reported an `installedPath` and are not yet handled.

### Why stock `npm:@daytona/pi` is excluded

`apps/web/src/lib/pi/exclude-stock-daytona-pi.ts` filters any extension whose path contains `@daytona/pi` out of the web resource loader, along with the matching load errors. Stock `@daytona/pi` creates per-session sandboxes, clones the full repository, and registers the same `bash`/`read`/`write`/`edit`/`ls`/`find`/`grep`/`preview_url` names as the Fleet adapter. Pi treats a duplicate tool name as a fatal extension load error, so both cannot load. The Pi CLI does not apply this filter, which is why a global install of that package breaks `pi` inside this repo.

## Integration points

- Prompt identity: `applyFleetPiIdentity` in `.pi/extensions/lib/fleet-pi-identity.ts` is called by both `workspace-context.ts` and `fleet-pi-core-extensions.ts`.
- Trust: `apps/web/src/lib/pi/mutation-tier.ts` owns `USER_VOLUME_ROOT`, `decideHeadlessProjectTrust`, and the tier table; extensions re-export it.
- Writes: `apps/web/src/lib/daytona/harness-write-target.ts` registers the resolver, and `apps/web/src/lib/pi/runtime/session-factory.ts` calls `installHarnessWriteResolver()` during service creation.
- Settings: `apps/web/src/lib/daytona/harness-settings.ts` persists activated resource paths into `pi_user_settings` on hosted deploys or the project settings file locally.
- UI: the Pi Resources panel reads `GET /api/chat/resources`; see [Resource browser](features--resource-browser).

## Entry points for modification

- Adding a first-party extension: create the file in `.pi/extensions/`, add its name to `EXPECTED_PROJECT_EXTENSION_NAMES` if it must always load, and add it to `WORKSPACE_FREE_EXTENSIONS` if it needs no workspace filesystem.
- Changing tier rules: edit `apps/web/src/lib/pi/mutation-tier.ts` and `templates/agent-workspace/system/workspace-policy.md`; the re-export picks the change up automatically.
- Adding a hosted extension: add the name to `BUNDLED_HOSTED_EXTENSIONS` and handle it in `apps/web/src/lib/pi/durable/hosted-harness.ts`.
- Refreshing a vendored bundle: replace the directory contents, keep `UPSTREAM.md` accurate, and leave the root `pnpm-lock.yaml` as the only lockfile.
- Changing install behavior: `.pi/extensions/lib/resource-install.ts` for files and settings, `.pi/extensions/resource-install.ts` for the tool surface.

## Key source files

| File | Role |
| --- | --- |
| `.pi/extensions/workspace-context.ts` | Identity, boot block, memory, active plan |
| `.pi/extensions/workspace-index.ts` | Read-only workspace map |
| `.pi/extensions/workspace-write.ts` | Tiered writes into `agent-workspace/` |
| `.pi/extensions/project-inventory.ts` | Resource and surface inventory |
| `.pi/extensions/resource-install.ts` | `resource_install` tool definition |
| `.pi/extensions/trust-handler.ts` | Project trust decisions |
| `.pi/extensions/web-fetch.ts` | Validated public fetch |
| `.pi/extensions/bedrock-bearer-auth.ts` | Bedrock bearer auth override |
| `.pi/extensions/daytona-sandbox.ts` | Daytona tool adapter |
| `.pi/extensions/lib/resource-install.ts` | Install implementation and settings update |
| `.pi/extensions/lib/harness-write.ts` | Host-or-sandbox write bridge |
| `.pi/extensions/lib/safe-path.ts` | Traversal and symlink rejection |
| `.pi/extensions/lib/url-security.ts` | Public HTTPS validation and pinned fetch |
| `.pi/extensions/lib/mutation-tier.ts` | Re-export of web tier rules |
| `.pi/extensions/lib/project-trust.ts` | Re-export of volume trust helpers |
| `.pi/extensions/lib/workspace-memory-index.ts` | Local canonical memory reader |
| `.pi/extensions/lib/sandbox-prompt-cwd.ts` | Sandbox cwd in the system prompt |
| `.pi/extensions/lib/fleet-pi-identity.ts` | Fleet Pi prompt section |
| `.pi/extensions/vendor/subagents/UPSTREAM.md` | Vendored subagents provenance |
| `.pi/extensions/vendor/filechanges/UPSTREAM.md` | Vendored filechanges provenance |
| `packages/pi-protocol/src/hosted-resources.ts` | Bundled hosted extension list |
| `apps/web/src/lib/pi/runtime/fleet-pi-core-extensions.ts` | Inline core and workspace-free extensions |
| `apps/web/src/lib/pi/runtime/resource-catalog.ts` | `GET /api/chat/resources` assembly |
| `apps/web/src/lib/pi/resource-expectations.ts` | Expected extension names and diagnostics |
| `apps/web/src/lib/pi/resource-install-refresh.ts` | Panel refresh decision after install |
| `apps/web/src/lib/pi/exclude-stock-daytona-pi.ts` | Removes stock `@daytona/pi` from the web loader |

Related: [Sandboxing](systems--sandboxing) · [Workspace system](systems--workspace-system) · [Provider and model catalog](systems--provider-model-catalog) · [Resource browser](features--resource-browser) · [Web access and subagents](features--web-and-subagents) · [Agent workspace contract](primitives--agent-workspace-contract) · [Patterns and conventions](how-to-contribute--patterns-and-conventions)
