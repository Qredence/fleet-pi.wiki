# Settings and providers

Active contributors: Zachary Bensalem

Settings is a modal dialog with seven sections, backed by three routes and a layered persistence model. It is also the only place a user can add a provider: the composer picker lists only models that Settings already enabled.

## Purpose

- Store per-user configuration (providers, enabled models, agent loop, resources, appearance, sandbox key) outside the repo.
- Keep provider API keys encrypted at rest and resolved only on the server.
- Merge Fleet base defaults with per-project overrides so code ships no provider and no model.
- Make the difference between the composer picker and the Settings catalog explicit.

## Key abstractions

| Name | Defined in | Meaning |
| --- | --- | --- |
| `SETTINGS_SECTIONS` | `packages/hax-design/src/components/fleet-pi/pi/settings-sections.ts` | `appearance`, `sandbox`, `providers`, `llm-models`, `skills`, `agent-loop`, `pi-harness` |
| `ChatPiSettings` | `packages/pi-protocol/src/chat-protocol.ts` | Effective settings: compaction, retry, thinking level, `enabledModels`, follow-up mode, codemode, MCP servers |
| `ChatSettingsResponse` | `packages/pi-protocol/src/chat-protocol.ts` | `{ diagnostics, effective, project, projectPath, updateImpact }` |
| `loadPersistedProjectSettingsOverrides` | `apps/web/src/lib/pi/runtime/durable-project-settings.ts` | Reads DB overrides on Workers, `.pi/settings.json` locally |
| `resolveProjectSettings` | `apps/web/src/lib/pi/runtime/durable-project-settings.ts` | Merges Fleet base with overrides |
| `storeUserProviderApiKey` | `apps/web/src/lib/db/user-providers.ts` | Encrypts and upserts a credential |
| `loadDecryptedUserProviderSecrets` | `apps/web/src/lib/db/user-providers.ts` | Returns decrypted keys for the runtime |
| `encryptString` / `decryptString` | `apps/web/src/lib/auth/crypto.ts` | AES-256-GCM with scrypt key derivation |
| `providersServerHandlers` | `apps/web/src/routes/api/chat/providers.ts` | GET, POST, DELETE handlers |

## How it works

Settings uses a two-pane dialog: icon+label section nav on the left, a flat `ItemRow` list on the right. Providers lists only credentials that are configured.

![Fleet Pi Settings: Providers](../images/web-settings-providers.png)

LLM Models curates discovered models; the header reports how many were discovered and how many are in the list.

![Fleet Pi Settings: LLM Models](../images/web-settings-models.png)

### The dialog

`packages/hax-design/src/components/fleet-pi/pi/settings-dialog.tsx` follows the shadcn sidebar-13 pattern: icon plus label navigation on the left, a flat list of `ItemRow` entries in the body. There are no nested dialogs. Add provider is an inline drill-down inside the Providers section, rendered by `packages/hax-design/src/components/fleet-pi/pi/config-panel/sections/provider-credential-editor.tsx` and driven by `packages/hax-design/src/components/fleet-pi/pi/config-panel/sections/use-provider-credentials-controller.ts`.

Every change auto-saves. `packages/hax-design/src/components/fleet-pi/pi/config-panel/sections/agent-loop-section.tsx` calls `onSave({...})` directly from each `Switch` or `Select` change handler. Sections that batch edits (`packages/hax-design/src/components/fleet-pi/pi/config-panel/sections/model-defaults-section.tsx`, `packages/hax-design/src/components/fleet-pi/pi/config-panel/sections/resources-section.tsx`) use `SettingsCommitActions` from `packages/hax-design/src/components/fleet-pi/primitives/settings-pane.tsx`, which supplies the Save and Revert pair against a draft. Both paths reach `PATCH /api/chat/settings`, which returns the updated `ChatSettingsResponse` so the dialog re-renders from server truth.

### Sections

| Section | Body | Writes |
| --- | --- | --- |
| Appearance | `packages/hax-design/src/components/fleet-pi/pi/config-panel/sections/personalization-section.tsx` | Theme preference only, via `onThemePreferenceChange` (client storage, not the settings route) |
| Sandbox | `packages/hax-design/src/components/fleet-pi/pi/config-panel/sections/sandbox-provider-section.tsx` | Daytona API key through the provider credential path |
| Providers | `packages/hax-design/src/components/fleet-pi/pi/config-panel/sections/provider-credentials-section.tsx` | `POST /api/chat/providers` |
| LLM Models | `packages/hax-design/src/components/fleet-pi/pi/config-panel/sections/model-defaults-section.tsx` | `enabledModels`, provider, thinking level, with `SettingsCommitActions` |
| Skills | `packages/hax-design/src/components/fleet-pi/pi/config-panel/sections/resources-section.tsx` with `scope="skills"` | Skill toggles, with `SettingsCommitActions` |
| Agent loop | `packages/hax-design/src/components/fleet-pi/pi/config-panel/sections/agent-loop-section.tsx` | Compaction, retry, thinking, follow-up mode; each control saves immediately |
| Pi Harness | `packages/hax-design/src/components/fleet-pi/pi/config-panel/sections/resources-section.tsx` with `scope="harness"` | Extension, prompt, package, and theme lists |

### Persistence layers

```mermaid
graph TD
    Code["fleet-default-project-settings.ts"] --> Merge["resolveProjectSettings"]
    DB["pi_user_settings (Neon)"] --> Load["loadPersistedProjectSettingsOverrides"]
    File[".pi/settings.json (local)"] --> Load
    Load --> Sanitize["sanitizePortableResourcePaths"]
    Sanitize --> Merge
    Merge --> Apply["applyProjectSettingsToServices"]
    Apply --> Services["AgentSessionServices.settingsManager"]
    Services --> Turn["Next chat turn"]
```

`loadPersistedProjectSettingsOverrides` branches on `usesDatabaseBackedProjectSettings()`. On Workers it reads `pi_user_settings` through `loadUserProjectSettings` and sanitizes the stored JSON; locally it reads `.pi/settings.json`. Either path runs the legacy gateway and Azure migrations first. `resolveProjectSettings` merges the Fleet base from `apps/web/src/lib/pi/runtime/fleet-default-project-settings.ts` with those overrides, and `hydrateSessionServicesSettings` (or `applyProjectSettingsToServices`) pushes the result into the session's settings manager.

Settings paths must be portable. `sanitizePortableResourcePaths` and `isPortableSettingsResourcePath` strip or reject absolute machine paths so a user's `/Users/...` never travels into a deploy, which is why the repo forbids committing `defaultProvider`, `defaultModel`, or `enabledModels` to `.pi/settings.json`.

### BYOK encryption

`apps/web/src/lib/auth/crypto.ts` encrypts with AES-256-GCM and derives the key from `BETTER_AUTH_SECRET` with `scryptSync`, caching up to 256 derived keys. The stored payload is hex of salt (16 bytes), IV (16 bytes), auth tag, then ciphertext. `requireEncryptionSecret()` throws when the secret is absent rather than writing plaintext.

`storeUserProviderApiKey` calls `encryptString` and writes either `encrypted_key` (API key providers) or `encrypted_payload` (OAuth providers) to `pi_user_providers`. `loadDecryptedUserProviderSecrets` reverses it per provider and returns only the secrets the runtime needs.

### Provider writes

`providersServerHandlers` in `apps/web/src/routes/api/chat/providers.ts` serves `GET`, `POST`, and `DELETE`. POST routes to `handleCustomProviderUpsert` or `handleDefaultProviderUpsert` based on the provider id and flags:

- A named OpenChat Completions or custom instance must be `openai-chat-completions+<slug>` or `custom+<slug>`, or the request must set `createOccInstance: true`.
- An OCC `displayName` without `createOccInstance` returns 400 so a typo cannot silently create a second instance.
- OAuth providers reject an API key body; they need the OAuth payload.
- Infra ids (`daytona`, `daytona-target`, `base-url`, `model`) are filtered out of `CREDENTIAL_UI_PROVIDERS` and are not offered as LLM providers.

### Composer picker versus Settings catalog

This is the distinction users trip over, so it is enforced in code rather than copy:

| Surface | Route | Scope |
| --- | --- | --- |
| Composer picker | `GET /api/chat/models` (default) | `enabled` only: models the user added |
| Settings LLM Models | `GET /api/chat/models?scope=all` | Full catalog discovered from configured providers |
| Discovery | `POST /api/chat/models.discover` | Remote listing for a configured provider |

`apps/web/src/routes/api/chat/models.ts` defaults to `scope=enabled`; only Settings passes `scope=all`. `apps/web/src/routes/api/chat/models.discover.ts` returns 400 for an unknown provider, `{ models, skip }` otherwise, where `skip` filters the static catalog by provider. `enabledModels: []` means deny-all, not allow-all.

## Integration points

| Direction | Interface |
| --- | --- |
| Client in | `chatClient.getSettings`, `updateSettings`, `getProviders`, `updateProvider`, `removeProvider`, `getModels`, `discoverModels` in `apps/web/src/lib/pi/chat-client.ts` |
| Query layer | `useChatSettings`, `useUpdateChatSettings`, `useChatProviders`, `useUpdateChatProvider`, `useChatModelCatalog` in `apps/web/src/lib/pi/chat-queries.ts` |
| Runtime out | `applyProjectSettingsToServices` and `apps/web/src/lib/pi/runtime/hot-reload.ts` pick up new settings |
| Slash commands in | `/model`, `/settings`, `/config` open the same surfaces from `apps/web/src/lib/pi/use-local-slash-actions.ts` |
| Crypto in | `requireEncryptionSecret` reads `BETTER_AUTH_SECRET` |

## Entry points for modification

| Change | File |
| --- | --- |
| Add or rename a section | `packages/hax-design/src/components/fleet-pi/pi/settings-sections.ts` plus `packages/hax-design/src/components/fleet-pi/pi/settings/settings-dialog-panes.tsx` |
| Add a setting field | `packages/pi-protocol/src/chat-protocol.ts`, `packages/pi-protocol/src/schemas/settings.ts`, then the section body |
| Change merge or default rules | `apps/web/src/lib/pi/runtime/fleet-default-project-settings.ts` and `apps/web/src/lib/pi/runtime/durable-project-settings.ts` |
| Change provider validation | `apps/web/src/routes/api/chat/providers.ts` |
| Change encryption | `apps/web/src/lib/auth/crypto.ts` |
| Change scope filtering | `apps/web/src/routes/api/chat/models.ts` |

## Key source files

| File | Role |
| --- | --- |
| `apps/web/src/routes/api/chat/settings.ts` | GET and PATCH settings |
| `apps/web/src/routes/api/chat/models.ts` | Model catalog with scope |
| `apps/web/src/routes/api/chat/models.discover.ts` | Remote discovery |
| `apps/web/src/routes/api/chat/providers.ts` | Provider credential CRUD |
| `apps/web/src/lib/db/user-settings.ts` | `pi_user_settings` access |
| `apps/web/src/lib/db/user-providers.ts` | `pi_user_providers` access |
| `apps/web/src/lib/auth/crypto.ts` | BYOK encryption |
| `apps/web/src/lib/pi/runtime/durable-project-settings.ts` | Override loading and merge |
| `packages/hax-design/src/components/fleet-pi/pi/settings-dialog.tsx` | Dialog shell |

Related: [Features](features) · [Chat](features--chat) · [Provider and model](primitives--provider-and-model) · [Pi integration](apps--web--pi-integration) · [Auth and tenancy](systems--auth-and-tenancy) · [Chat API](apps--web--chat-api)
