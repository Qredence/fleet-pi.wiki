# Settings and providers

Active contributors: Zachary Bensalem

Fleet Pi keeps every user-editable runtime choice in one Settings dialog: appearance, Daytona credentials, LLM provider credentials, the curated chat model list, skills, agent-loop behavior, and Pi harness resources. Provider credentials are managed separately from project settings so a settings save never carries a secret.

This page covers the dialog and the provider/model plumbing behind it. For the registry internals see [provider-model-catalog](systems--provider-model-catalog), for resource loading see [extensions](systems--extensions), and for the browser shell see [frontend](apps--web--frontend).

## Purpose

- Present a small, predictable set of panes instead of exposing the Pi settings file directly.
- Persist project settings through `PATCH /api/chat/settings` and hot-reload live runtimes.
- Store BYOK provider credentials through a separate provider API, encrypted on hosted deployments and in `.env.local`-style local storage in development.
- Let users discover models from configured providers and curate the list shown in the chat composer.
- Keep secrets out of project settings, logs, and chat prompts.

![Fleet Pi Settings dialog showing the Appearance pane and section navigation](../images/web-settings-appearance.png)

## Key abstractions

| Abstraction | Where it lives | Role |
| --- | --- | --- |
| `SettingsSectionId` | `packages/hax-design/src/components/fleet-pi/pi/settings-sections.ts` | The seven nav ids: `appearance`, `sandbox`, `providers`, `llm-models`, `skills`, `agent-loop`, `pi-harness`. |
| `SettingsDialog` | `packages/hax-design/src/components/fleet-pi/pi/settings-dialog.tsx` | Dialog shell, desktop sidebar, mobile discrete tabs, discard flow. |
| `settingsSectionPanes` | `packages/hax-design/src/components/fleet-pi/pi/settings/settings-dialog-panes.tsx` | Maps each section id to its pane component. |
| `useSettingsForm` | `packages/hax-design/src/components/fleet-pi/pi/settings/use-settings-form.ts` | Dialog draft, active tab, per-section saving, close/discard handling. |
| `useModelDefaultsForm` | `packages/hax-design/src/components/fleet-pi/pi/settings/use-model-defaults-form.ts` | Model discovery, add/remove, enabled-pattern persistence. |
| `useResourcesForm` | `packages/hax-design/src/components/fleet-pi/pi/settings/use-resources-form.ts` | Package source rows, parse errors, resource dirty tracking. |
| `ChatPiSettings` / `ChatPiSettingsUpdate` | `packages/pi-protocol/src/chat-protocol.ts` | Effective settings shape and the partial patch accepted by the API. |
| `ChatSettingsResponse` | `packages/pi-protocol/src/chat-protocol.ts` | `{ effective, project, projectPath, diagnostics, updateImpact }`. |
| `ChatProviderInfo` | `packages/pi-protocol/src/chat-protocol.ts` | Provider id, name, env-var label, configured flag, model ids. |
| `getProviderConfigStatus` | `apps/web/src/lib/pi/runtime/provider-catalog.ts` | Builds the provider rows for the Providers pane. |
| `loadChatSettings` / `updateChatSettings` | `apps/web/src/lib/pi/runtime/settings-bridge.ts` | Read/merge/persist settings and trigger hot reload. |

## How it works

### Dialog composition

`SettingsDialog` renders a Base UI dialog with a left `Sidebar` navigation on desktop and `DiscreteTabs` below the header on mobile. The active section's title appears in a breadcrumb. Each pane comes from `settingsSectionPanes(form)`, so the dialog file stays a shell.

The dialog owns no settings data itself. `useSettingsForm` composes three hooks:

- `useModelDefaultsForm` for the LLM Models draft and discovery.
- `useResourcesForm` for package rows and resource dirty state.
- dialog-level state for `draft`, `savingSection`, and `activeTab`.

`draft` is seeded from `settings.effective` and is not overwritten while a section is dirty. Closing the dialog calls `requestCloseSettings()`. If the model list is dirty it tries a silent save, if resources are dirty it shows a discard confirmation, and if a model save is already running it asks the user to wait.

```mermaid
flowchart TD
  A[Header, command palette, or slash command] --> B[openSettings tab]
  B --> C[SettingsDialog initialTab]
  C --> D[useSettingsForm]
  D --> E{draft dirty?}
  E -- no --> F[seed from GET /api/chat/settings]
  E -- yes --> G[keep local draft]
  F --> H[settingsSectionPanes]
  G --> H
  H --> I[Appearance / Sandbox / Providers]
  H --> J[LLM Models / Skills / Agent loop / Pi Harness]
  I --> K[provider mutations or PATCH settings]
  J --> L[PATCH /api/chat/settings]
  K --> M[hot reload active runtimes]
  L --> M
  M --> N[invalidate settings, models, resources, commands queries]
```

### Saving project settings

`updateChatSettings` in `apps/web/src/lib/pi/runtime/settings-bridge.ts` parses the partial update with `ChatSettingsUpdateSchema`, merges it over the persisted overrides, sanitizes resource paths, and writes compact settings. On Cloudflare it persists to Neon `pi_user_settings`; locally it writes `.pi/settings.json`. It then calls user-scoped hot reload so active runtimes pick up the change.

The mutation in `apps/web/src/lib/pi/chat-queries.ts` updates the `settings` query cache and invalidates models, the full model catalog, resources, and commands. A model save also re-resolves the composer selection from the returned `effective.defaultProvider` and `effective.defaultModel`.

Saving differs by pane:

- Agent loop fields save immediately on each toggle, select, or number commit.
- LLM Models and resource panes keep a dirty draft and expose explicit save/revert actions, though the model pane describes its list changes as auto-saved because closing attempts a silent commit.
- Appearance writes the local theme preference, not project settings.
- Providers use `POST`/`DELETE /api/chat/providers`, not `PATCH /api/chat/settings`.

### Providers pane and the Add provider drill-down

`ProviderCredentialsSection` lists only providers marked `isConfigured`. The search field filters that list. `Add provider` is an inline drill-down, not a nested dialog: the same pane swaps to `AddProviderPickerPanel`, then to `AddProviderEditorPanel`, and a back button returns to the picker or list.

The picker shows available providers first and an "Already configured" group second. Selecting an unconfigured provider opens the editor. The editor fields depend on provider kind:

- Catalog providers show their env-var name and an API key field.
- The reserved OpenAI Chat Completions slot requires API key, base URL, and model id.
- Custom and named OCC instances require a display name, API family, API key, HTTPS base URL, and one or more model ids.

Server validation lives in `apps/web/src/routes/api/chat/providers.ts`. It rejects empty display names and API keys, rejects OAuth providers configured with an API key, enforces base URL policy through `assertCustomProviderBaseUrl`, and requires `apiKey`, `baseUrl`, and `modelId` for the reserved OCC slot. Named OCC instances must use an OCC-family API. Unknown provider ids return 400.

Provider upserts hot-reload only that user's runtimes and, when available, refresh Daytona credentials. Removal validates that the provider is removable, deletes custom instances or a credential bundle, then hot-reloads.

### Credential storage and isolation

The source of truth depends on the runtime:

- Hosted deployments: `pi_user_providers` in Neon, with the API key encrypted at rest. Organization environment keys never appear as user credentials and never back chat on Workers.
- Local signed-in users with a chat database: the same `pi_user_providers` rows, mirroring hosted behavior.
- Anonymous or local development without database-backed users: a gitignored file store under `.fleet/`, or environment variables for catalog providers.

The pane's description states the boundary directly: locally, keys live in `.env.local`; deployed, they are encrypted in the account. Project settings never store API keys. [security](security) covers the encryption and tenancy boundary.

### OpenAI Chat Completions and custom providers

The reserved `openai-chat-completions` id is the env-backed default and the Neon AI Gateway slot when the user has no OCC BYOK. Its BYOK path is an atomic triple: API key, base URL, and model id. It registers only that model id and never pulls a remote `/models` catalog.

Custom providers are stored as instances `{ displayName, apiKey, baseUrl, api, modelIds }`. General instances receive `custom+<slug>` ids; named OCC instances keep `openai-chat-completions+<slug>`. Both register as native Pi providers and are addressed as `<instanceId>/<modelId>`. The reserved OCC id stays the default slot.

### Model discovery and curation

Models come from Pi's `ModelRegistry` through `apps/web/src/lib/pi/runtime/model-catalog.ts`, never from a hard-coded UI list.

`GET /api/chat/models` returns the chat picker list by default and the full catalog with `?scope=all`. The Settings dialog requests the catalog lazily when it opens. `POST /api/chat/models/discover` backs the Add models view:

- Custom providers and named OCC instances load `GET {baseUrl}/models`, filtered to models the configured API supports.
- The reserved OCC slot returns its configured model ids.
- Built-in providers return matching entries from the `scope=all` catalog.

Curation is stored in `enabledModels` as provider/model patterns. In the pane, a model is "in list" when either an explicit pattern list matches it or, before any list has been saved, it already appears in the chat picker. Adding or removing rewrites `enabledModels` with `nextEnabledModelPatterns`, preserving patterns for models not in the discovered catalog. An explicitly empty `enabledModels` list is deny-all.

The pane groups the curated list and the add candidates by provider and offers a search field in both views. Opening Add models refreshes providers that advertise a model list. There is no separate All/Enabled toggle in the current UI; the curated list plus the Add models picker are the All/Enabled surface.

### Appearance, sandbox, and agent loop

- Appearance currently contains the theme selector (`system`, `light`, `dark`) from `PersonalizationSection`. Theme preference is a client preference used by the browser shell.
- Sandbox configures the per-user Daytona API key. The pane receives a `loadSandboxStatus` callback from the right-panel settings context, which is wired to `loadSandboxRuntimeStatus` in `apps/web/src/lib/pi/sandbox-runtime-status.ts`. That helper calls `GET /api/sandbox/settings` and returns `{ keyPresent, sandboxReady, volumeName }`, or `null` when the response is not usable. Saves go through the provider mutation. Organization Daytona keys do not back user sandboxes.
- Agent loop edits compaction thresholds, retry counts and delays, default thinking level (`off` through `max`), steering and follow-up delivery modes, code mode plus inline budget, and MCP server definitions. MCP entries require a name and an HTTPS URL; headers are `Name=value` lines.

![Fleet Pi Settings dialog showing the Agent loop pane](../images/web-settings-agent-loop.png)

### Skills and Pi Harness

Both use `ResourcesSection` with a `scope` flag:

- Skills shows the `Skill slash commands` switch and the detected skill catalog. The switch controls whether skills and prompts contribute InputBar slash commands.
- Pi Harness shows catalog counts and editors for packages, bundled extensions, prompts, and themes. Extensions are toggled between `Active` and `Staged`; bundled extension names come from `@workspace/pi-protocol/hosted-resources`.

Resource paths are sanitized on save so absolute machine paths do not reach Workers. Package rows accept `npm:` strings or JSON objects.

### Slash commands that open Settings

`apps/web/src/lib/pi/slash-commands.ts` maps local UI commands before any agent call:

| Command | Action |
| --- | --- |
| `/settings` | Open Settings on Appearance. |
| `/models`, `/scoped-models` | Open Settings on LLM Models. |
| `/config` | Open Settings on Pi Harness. |
| `/model` | Open the composer model picker, optionally with a model key. |

Selecting or submitting these commands does not send a prompt. Other resource and prompt commands go to the agent.

## Settings areas to files

| Settings area | Pane component | Server owner | Persistence |
| --- | --- | --- | --- |
| Appearance | `packages/hax-design/src/components/fleet-pi/pi/config-panel/sections/personalization-section.tsx` | Client shell | Browser theme preference |
| Sandbox | `packages/hax-design/src/components/fleet-pi/pi/config-panel/sections/sandbox-provider-section.tsx` | `/api/chat/providers`, `/api/sandbox/settings` | User provider secret (Daytona) |
| Providers | `packages/hax-design/src/components/fleet-pi/pi/config-panel/sections/provider-credentials-section.tsx` plus `provider-credential-picker.tsx`, `provider-credential-editor.tsx`, `provider-credential-list.tsx` in the same directory | `apps/web/src/routes/api/chat/providers.ts` | `pi_user_providers`, local file store, or env |
| LLM Models | `packages/hax-design/src/components/fleet-pi/pi/config-panel/sections/model-defaults-section.tsx` | `apps/web/src/routes/api/chat/settings.ts`, `apps/web/src/routes/api/chat/models.ts`, `apps/web/src/routes/api/chat/models.discover.ts` | `enabledModels` in project settings; provider model ids in provider rows |
| Skills | `packages/hax-design/src/components/fleet-pi/pi/config-panel/sections/resources-section.tsx` | `apps/web/src/routes/api/chat/settings.ts`, `apps/web/src/routes/api/chat/resources.ts` | `skills`, `enableSkillCommands` |
| Pi Harness | same `packages/hax-design/src/components/fleet-pi/pi/config-panel/sections/resources-section.tsx` with `scope="harness"` | `apps/web/src/routes/api/chat/settings.ts`, `apps/web/src/routes/api/chat/resources.ts` | `packages`, `extensions`, `prompts`, `themes` |
| Agent loop | `packages/hax-design/src/components/fleet-pi/pi/config-panel/sections/agent-loop-section.tsx` | `apps/web/src/routes/api/chat/settings.ts` | Compaction, retry, thinking, steering, code mode, MCP settings |

## Integration points

- `apps/web/src/routes/index.tsx` composes `SettingsDialog`, passes `initialTab`, and supplies those actions through `RightPanelProvider`.
- `apps/web/src/lib/pi/chat-queries.ts` owns the React Query keys and cache invalidation for settings, providers, models, resources, and commands.
- `apps/web/src/routes/api/chat/settings.ts` authenticates, parses with Zod, and delegates to `apps/web/src/lib/pi/runtime/settings-bridge.ts`.
- `apps/web/src/routes/api/chat/providers.ts` owns credential validation, custom instance allocation, and hot reload triggers.
- `apps/web/src/lib/pi/runtime/provider-catalog.ts` decides which rows appear configured, using environment and database state.
- `apps/web/src/lib/pi/runtime/session-factory.ts` consumes the merged settings through `SettingsManager` when a session starts.
- `packages/pi-protocol/src/provider-catalog.ts` is the canonical provider id list, including the Google `google` id and custom prefixes.

## Key source files

| File | Purpose |
| --- | --- |
| `packages/hax-design/src/components/fleet-pi/pi/settings-dialog.tsx` | Dialog shell, nav, discard prompt. |
| `packages/hax-design/src/components/fleet-pi/pi/settings-sections.ts` | Section ids, labels, icons. |
| `packages/hax-design/src/components/fleet-pi/pi/settings/settings-dialog-panes.tsx` | Section-to-pane mapping. |
| `packages/hax-design/src/components/fleet-pi/pi/settings/use-settings-form.ts` | Draft and save orchestration. |
| `packages/hax-design/src/components/fleet-pi/pi/settings/use-model-defaults-form.ts` | Model discovery and curation state. |
| `packages/hax-design/src/components/fleet-pi/pi/config-panel/sections/use-provider-credentials-controller.ts` | Add/update/remove provider flow. |
| `packages/hax-design/src/components/fleet-pi/pi/config-panel/shared/provider-metadata.ts` | Provider labels, OCC/custom detection, refresh rules. |
| `packages/hax-design/src/components/fleet-pi/pi/config-panel/shared/model-patterns.ts` | Curated-list predicates and pattern rewriting. |
| `packages/pi-protocol/src/model-patterns.ts` | The only `model-patterns` module; `packages/hax-design` has no copy. |
| `apps/web/src/routes/api/chat/settings.ts` | GET/PATCH settings route. |
| `apps/web/src/routes/api/chat/providers.ts` | GET/POST/DELETE provider route and validation. |
| `apps/web/src/routes/api/chat/models.ts` | `scope=enabled` versus `scope=all`. |
| `apps/web/src/routes/api/chat/models.discover.ts` | Per-provider discovery. |
| `apps/web/src/lib/pi/runtime/settings-bridge.ts` | Load, merge, persist, hot reload. |
| `apps/web/src/lib/pi/runtime/durable-project-settings.ts` | Database-backed overrides and portability. |
| `apps/web/src/lib/pi/runtime/provider-catalog.ts` | Provider configured status. |
| `apps/web/src/lib/pi/sandbox-runtime-status.ts` | Browser-side sandbox status read (`keyPresent`, `sandboxReady`, `volumeName`). |
| `apps/web/src/lib/pi/runtime/discover-provider-models.ts` | Remote model listing. |
| `apps/web/src/lib/pi/slash-commands.ts` | UI builtins and Settings tab mapping. |

## Entry points for modification

- Add a settings pane: extend `SettingsSectionId` and `SETTINGS_SECTIONS`, add a pane factory in `packages/hax-design/src/components/fleet-pi/pi/settings/settings-dialog-panes.tsx`, and add the field to `ChatPiSettings` plus the update schema.
- Change credential rules: edit the validator in `apps/web/src/routes/api/chat/providers.ts` and the matching editor in `packages/hax-design/src/components/fleet-pi/pi/config-panel/sections/provider-credential-editor.tsx`.
- Change discovery behavior: edit `apps/web/src/lib/pi/runtime/discover-provider-models.ts` or the per-provider list helpers in `apps/web/src/lib/pi/runtime/openai-models-list.ts`.
- Change the composer model list: update `apps/web/src/lib/pi/runtime/model-catalog.ts` and `apps/web/src/lib/pi/runtime/explicit-enabled-model-ids.ts` rather than the UI.
- Fix a save or reload gap: trace `updateChatSettings` through `apps/web/src/lib/pi/runtime/hot-reload.ts` and the active runtime map.

## Related links

- [provider-model-catalog](systems--provider-model-catalog)
- [extensions](systems--extensions)
- [workspace-memory](features--workspace-memory)
- [frontend](apps--web--frontend)
- [security](security)
- [chat-endpoints](api--chat-endpoints)
- [pi-protocol](packages--pi-protocol)
