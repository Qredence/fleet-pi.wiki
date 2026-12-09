# Provider and model catalog

Active contributors: Zachary Bensalem

Models in Fleet Pi come from Pi's `ModelRegistry` and `SettingsManager`, not from a hard-coded list in the UI. This page covers the provider identifiers, how a provider becomes available, how its models reach the composer versus Settings, and the compatibility shims around OpenAI-compatible endpoints.

## Purpose

A chat turn needs a provider, a credential, and a model id. The catalog layer resolves all three from the protocol-level provider catalog, the user's stored BYOK rows (or the platform Neon AI Gateway on hosted deploys), and the user's `enabledModels` patterns. Three rules apply throughout:

- The composer picker lists only models the user added. The full registry catalog is Settings-only, requested with `scope=all`.
- `enabledModels: []` is deny-all. Undefined or `/*` is allow-all.
- The reserved OpenAI Chat Completions provider registers only its configured model ids, never a remote `/models` catalog.

## Directory layout

```text
packages/pi-protocol/src/
├── provider-catalog.ts      ids, env vars, auth type, custom-provider families
├── model-patterns.ts        glob matching, thinking-level suffixes
└── chat-protocol.ts         PiCustomProviderApi union

apps/web/src/lib/pi/runtime/
├── model-catalog.ts                     loadChatModels, applyModelSelection
├── discover-provider-models.ts          per-provider model discovery
├── openai-models-list.ts                GET {baseUrl}/models parsing
├── openai-chat-completions-provider.ts  reserved OCC slot registration
├── openai-chat-completions-url.ts       base URL normalization and SSRF guards
├── openai-chat-completions-compat.ts    gateway compat flags
├── custom-provider-registry.ts          custom+<slug> and OCC instance registration
├── neon-ai-gateway.ts                   platform Gateway config and model ids
├── provider-catalog.ts                  configured-provider status list
├── provider-credential-bundle.ts        removable credential groups
├── provider-preflight.ts                misrouted-token guard
├── user-provider-secrets.ts             secret loading per environment
├── remove-provider-bundle.ts            credential and settings removal
├── fleet-default-project-settings.ts    code defaults, hosted package filtering
├── gateway-settings-migration.ts        retires pre-Gateway defaults
├── azure-provider-migration.ts          azure-openai-responses -> azure
├── thinking-level.ts                    thinking-level normalization
├── default-chat-model.ts                model choice for a model-less turn
└── explicit-enabled-model-ids.ts        registration ids from patterns
```

## Key abstractions

| Abstraction | Location | Behavior |
| --- | --- | --- |
| `PI_PROVIDER_CATALOG` / `KNOWN_PROVIDERS` | `packages/pi-protocol/src/provider-catalog.ts` | Settings credential surface: id, display name, env var, optional `authType` |
| `INFRA_PROVIDER_IDS` | same | `daytona`, `daytona-target`, and the two OCC companion rows; excluded from credential UI |
| `CREDENTIAL_UI_PROVIDERS` | same | `KNOWN_PROVIDERS` minus infra and OAuth-only entries; the removable set |
| `PI_CUSTOM_PROVIDER_APIS` | same | `openai-completions`, `openai-responses`, `anthropic-messages`, `google-genai` |
| `CUSTOM_PROVIDER_ID_PREFIX` | same | `custom+`; `toCustomProviderId(slug)` builds ids |
| `OCC_INSTANCE_ID_PREFIX` | same | `openai-chat-completions+`; named instances keep their configured ids |
| `normalizeCustomProviderInstance` | same | Defaults `api` to `openai-completions`, falls back from `modelIds` to `[modelId]` |
| `isModelPatternEnabled` | `packages/pi-protocol/src/model-patterns.ts` | `undefined` allows all, `[]` denies all, otherwise any match |
| `modelMatchesPattern` | same | Case-insensitive against `id`, `modelId`, `name`, `key`, `provider/modelId`; globs `*` and `?` |
| `loadChatModels(context, { scope, userId })` | `model-catalog.ts` | `enabled` (default) or `all` |
| `resolveAppAddedModelKeys` | same | The OCC slot's ids, each instance's ids, and exact `enabledModels` entries |
| `discoverConfiguredProviderModels` | `discover-provider-models.ts` | `skip`, `unknown`, or `models` |
| `resolveOpenAiChatCompletionsConfig` | `openai-chat-completions-provider.ts` | BYOK triple, else Neon AI Gateway |
| `resolveDefaultChatModel` | `default-chat-model.ts` | Configured default with auth, else an authenticated enabled model, else throw |

## How it works

### Resolution flow

```mermaid
graph TD
    Req["GET /api/chat/models?scope="] --> Services["createSessionServices"]
    Services --> Auth["applyRuntimeAuth: loadLlmProviderSecrets"]
    Auth --> Byok{"Deployed runtime?"}
    Byok -->|yes| Rows[("pi_user_providers BYOK rows")]
    Byok -->|no| Env["process env LLM keys"]
    Auth --> Register["registerOpenAiChatCompletionsProvider"]
    Auth --> Custom["registerCustomProviders"]
    Register --> Gateway{"BYOK triple complete?"}
    Gateway -->|no, hosted| Neon["Neon AI Gateway config"]
    Gateway -->|yes| Triple["Configured OCC ids"]
    Neon --> Registry[("Pi ModelRegistry")]
    Triple --> Registry
    Custom --> Registry
    Registry --> Scope{"scope"}
    Scope -->|all| Settings["Full catalog for Settings"]
    Scope -->|enabled| Picker["Added keys AND enabledModels match"]
```

`createSessionServices` scrubs org LLM env vars on deployed runtimes after capturing the Gateway config in memory, so bash and tools cannot read them while OCC registration still works. `applyRuntimeAuth` sets runtime keys only for providers the user actually configured and clears stale runtime keys. It never calls `modelRuntime.refresh({ providers })` over the whole Pi catalog, because that scan walks every provider and can hang on one whose credentials are absent.

### Provider ids and families

`packages/pi-protocol/src/provider-catalog.ts` is the authority for ids. Two prefixes matter. `custom+<slug>` is a general custom provider registered through Pi's native `registerProvider`/`composeModelProvider` and reusing `pi_user_providers` rows; `allocateProviderId` appends `-2`, `-3`, and so on, then a timestamp suffix, when a slug is taken. `openai-chat-completions+<slug>` is a named OCC instance, while the reserved `openai-chat-completions` id stays the default/Gateway slot.

`PI_LLM_RUNTIME_PROVIDER_IDS` lists the full Pi provider set whose ids can pick up org credentials. `PROVIDER_ENV_SCRUB_VAR_NAMES` includes their env vars plus Fleet extras and the Daytona keys, and an integrity test fails if the two lists diverge from Pi's `env-api-keys.ts`.

### The composer picker versus the Settings catalog

`loadChatModels` computes both views from one pass over `getAvailable()`. `scope: "all"` returns the whole catalog for Settings curation. `scope: "enabled"` (the default) keeps a model only when its key is in `resolveAppAddedModelKeys` and it passes `enabledModels`.

`resolveAppAddedModelKeys` deliberately ignores glob patterns. A pattern like `openai/*` enables models but does not add them to the picker, which shows only what the user registered: the reserved OCC slot, each instance's model ids, and exact `provider/model` patterns that resolve to an available model.

If the configured default is missing from the filtered list and no available model shares its id, `loadChatModels` prepends an unavailable entry so the UI can show what settings point at. `pickSelectedChatModel` prefers an exact available match, then an OCC equivalent for an `openai` default, then a Bedrock region-family match, then any available model.

`isModelPatternEnabled` defines the deny-all rule: `undefined` allows everything, `[]` denies everything, otherwise at least one pattern must match. `isAllowAllEnabledModels` treats a missing value or a `/*` entry as allow-all, and `apps/web/src/lib/pi/runtime/project-settings-merge.ts` strips an allow-all value before persisting. `apps/web/src/lib/pi/__tests__/resource-expectations.test.ts` keeps `.pi/settings.json` untracked so `defaultProvider`, `defaultModel`, and `enabledModels` are never committed.

### OCC, Gateway, and compatibility

`resolveOccByokConfig` needs an API key plus a base URL and model id from the user store or env. When both a complete BYOK triple and a Gateway config exist, the triple wins: `hasExplicitOccByok` in `user-provider-secrets.ts` checks all three rows, and `gateway-settings-migration.ts` only deletes legacy defaults when no explicit triple exists.

The Gateway path comes from `resolveNeonAiGatewayConfig`, which reads `NEON_AI_GATEWAY_TOKEN` and `NEON_AI_GATEWAY_BASE_URL` once and keeps the value in a process-local capture after the env scrub. `NEON_AI_GATEWAY_DEFAULT_MODEL_IDS` is `qwen35-122b-a10b` and `gpt-oss-120b`. Gateway models register with `maxTokens: 25_000` and `OPENAI_CHAT_COMPLETIONS_GATEWAY_COMPAT`, because the Gateway rejects `max_tokens` above its `max_output_tokens` limit and rejects the `store` and `max_completion_tokens` fields Pi auto-detects for standard OpenAI-compatible hosts. BYOK endpoints keep 32,000.

`LEGACY_FLEET_OCC_MODEL_IDS` (`deepseek-v4-flash-free`, `nemotron-3-ultra-free`) are pre-Gateway defaults. `migrateLegacyGatewayProjectOverrides` removes them when the Gateway is active and the user has no explicit triple, and `stripLegacyOccByokWhenGatewayActive` drops a partial legacy key set so the platform default applies. `provider-preflight.ts` guards a turn: if the resolved key starts with `nt_live_` but the model's base URL is not a gateway host, `assertProviderCredentialsUsable` throws instead of sending the platform token to a third party.

### Custom providers and discovery

`registerCustomProviders` in `custom-provider-registry.ts` maps the protocol API family to Pi's `Api` (`google-genai` becomes `google-generative-ai`), validates the base URL, loads the instance API key, and registers the provider. Unreadable keys and invalid base URLs become skip reasons (`api-key-unreadable`, `invalid-base-url`) that surface as diagnostics, so Settings does not show a healthy "Configured" row for a provider that never reached the picker.

`discoverConfiguredProviderModels` is what `POST /api/chat/models/discover` calls. `custom+<slug>` fetches `GET {baseUrl}/models`, filters by `modelSupportsProviderApi`, and merges the result with configured ids. `openai-chat-completions+<slug>` and the reserved `openai-chat-completions` slot return configured ids only, the reserved slot reporting `skip` when unconfigured. Every other provider returns `skip`, and the route falls back to the `scope=all` catalog filtered by provider.

`openai-models-list.ts` parses both `{ data: [...] }` and `{ models: [...] }` payloads, caps a catalog at 300 models and 2 MB, and refuses redirects so a provider key is never forwarded to another host. `modelSupportsProviderApi` filters a catalog that declares `supported_endpoints`, so a Claude model is not offered on a Chat Completions wire where it would 400.

### Base URL safety, migrations, and removal

`assertSafeOpenAiCompatibleBaseUrl` normalizes trailing slashes and pasted `/chat/completions` paths, requires HTTPS except for loopback in local dev, and blocks `metadata.google.internal`, `.internal` hosts, `0.0.0.0`, and `::`. `isGatewayHost` decides Gateway treatment by hostname, so a rotated Gateway key still gets the right token cap and compat flags.

`azure-provider-migration.ts` rewrites the Pi 1.0.3 rename from `azure-openai-responses` to `azure` in `defaultProvider`, `enabledModels` (including negated patterns), and `modelThinkingLevels` keys. It is idempotent, and an explicit new-id entry wins over a migrated legacy one.

`resolveProviderCredentialBundle` maps a provider to the rows that must go together: the OCC id expands to its api key, base URL, and model rows. `removeProviderBundle` cleans the settings overrides, then either removes the rows and settings on Cloudflare (requiring a user id) or removes env vars locally. `provider-catalog.ts` builds the Settings status list, reporting account BYOK only on hosted deploys.

### Defaults on a model-less turn

`resolveServerDefaultChatModel` runs when a message arrives before the picker loaded. It prefers the configured default when its provider has auth, then the first authenticated model the app registered that the user enabled, then the first authenticated model. It throws `NoChatModelAvailableError` rather than falling back to Pi's per-provider hard-coded default. `sessionHasRestorableModel` keeps that injection from overriding a session with a restorable model.

## Integration points

- Routes: `apps/web/src/routes/api/chat/models.ts` reads `scope`; `apps/web/src/routes/api/chat/models.discover.ts` handles discovery; `apps/web/src/routes/api/chat/providers.ts` handles credential changes.
- Settings storage: `apps/web/src/lib/db/user-providers.ts` (encrypted rows), `apps/web/src/lib/db/user-settings.ts` (overrides), `apps/web/src/lib/db/occ-instances.ts` and `apps/web/src/lib/db/local-provider-instances.ts` (instances).
- Sandbox: `apps/web/src/lib/daytona/secret-hosts.ts` decides which provider keys can become Daytona Secrets; see [Sandboxing](systems--sandboxing).
- Defaults: `apps/web/src/lib/pi/runtime/fleet-default-project-settings.ts` ships no provider or model, only shared resource paths and `defaultThinkingLevel: "high"`.

## Entry points for modification

- Adding a provider id: add it to `PI_PROVIDER_CATALOG`, and to `PI_LLM_RUNTIME_PROVIDER_IDS` if it can pick up org credentials; run the provider-catalog integrity test.
- Adding a custom-provider API family: extend `PiCustomProviderApi` in `packages/pi-protocol/src/chat-protocol.ts`; the keyed `PI_CUSTOM_PROVIDER_API_SET` fails compilation until it is registered.
- Changing picker scope: `resolveAppAddedModelKeys` and `isChatModelEnabled` in `model-catalog.ts`.
- Changing discovery: `discover-provider-models.ts` for routing, `openai-models-list.ts` for parsing and endpoint filtering.
- Changing registration ids: `modelIdsForRegistration` in `explicit-enabled-model-ids.ts`; OCC and named instances are limited to stored ids there.

## Key source files

| File | Role |
| --- | --- |
| `packages/pi-protocol/src/provider-catalog.ts` | Provider ids, env vars, API families, id allocation |
| `packages/pi-protocol/src/model-patterns.ts` | Glob matching and thinking-level suffixes |
| `apps/web/src/lib/pi/runtime/model-catalog.ts` | Catalog assembly, scope filtering, selection |
| `apps/web/src/lib/pi/runtime/discover-provider-models.ts` | Discovery routing per provider |
| `apps/web/src/lib/pi/runtime/openai-models-list.ts` | Remote model list fetch and parsing |
| `apps/web/src/lib/pi/runtime/openai-chat-completions-provider.ts` | Reserved OCC slot registration |
| `apps/web/src/lib/pi/runtime/openai-chat-completions-url.ts` | Base URL normalization and SSRF guards |
| `apps/web/src/lib/pi/runtime/openai-chat-completions-compat.ts` | Gateway compatibility flags |
| `apps/web/src/lib/pi/runtime/custom-provider-registry.ts` | `custom+` and named OCC registration |
| `apps/web/src/lib/pi/runtime/neon-ai-gateway.ts` | Gateway config, model ids, legacy ids |
| `apps/web/src/lib/pi/runtime/provider-catalog.ts` | Configured-provider status list |
| `apps/web/src/lib/pi/runtime/provider-credential-bundle.ts` | Removable credential groups |
| `apps/web/src/lib/pi/runtime/provider-preflight.ts` | Misrouted Gateway token guard |
| `apps/web/src/lib/pi/runtime/user-provider-secrets.ts` | Secret loading per environment |
| `apps/web/src/lib/pi/runtime/remove-provider-bundle.ts` | Credential and settings removal |
| `apps/web/src/lib/pi/runtime/fleet-default-project-settings.ts` | Code-level base settings |
| `apps/web/src/lib/pi/runtime/gateway-settings-migration.ts` | Legacy Gateway default cleanup |
| `apps/web/src/lib/pi/runtime/azure-provider-migration.ts` | Azure id rename |
| `apps/web/src/lib/pi/runtime/thinking-level.ts` | Thinking-level normalization |
| `apps/web/src/lib/pi/runtime/default-chat-model.ts` | Default model choice and error |
| `apps/web/src/lib/pi/runtime/explicit-enabled-model-ids.ts` | Registration ids from patterns |

Related: [Provider and model](primitives--provider-and-model) · [Settings and providers](features--settings-and-providers) · [Extensions](systems--extensions) · [Sandboxing](systems--sandboxing) · [Auth and tenancy](systems--auth-and-tenancy) · [Pi integration](apps--web--pi-integration) · [Configuration reference](reference--configuration)
