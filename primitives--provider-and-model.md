# Provider and model

Active contributors: Zachary Bensalem

A provider is an id from a fixed catalog plus a credential. A model is a `provider/id` pair plus an optional thinking level. Fleet Pi never hard-codes a model list: the catalog comes from Pi's `ModelRegistry`, filtered by the user's `enabledModels` patterns, and resolved from credentials the user saved.

## Purpose

- Fix provider id strings so a credential, a settings value, and a saved model key agree.
- Explain `enabledModels` glob semantics, including the `[]` deny-all case.
- Document server resolution order and credential lookup order.

## Provider ids

`packages/pi-protocol/src/provider-catalog.ts` is the only place ids are defined. `PI_PROVIDER_CATALOG` entries cover:

| Group | Ids |
| --- | --- |
| OpenAI family | `openai`, `openai-chat-completions` and its `-base-url` / `-model` companions |
| Anthropic, Google | `anthropic`, `google`, `google-vertex` |
| Gateway, hosted | `openrouter`, `vercel-ai-gateway`, `amazon-bedrock`, `github-copilot` (OAuth) |
| Fast inference, local | `groq`, `mistral`, `ollama` |
| Infra | `daytona`, `daytona-target`, `base-url`, `model` |
| Dynamic | `custom+<slug>` (`CUSTOM_PROVIDER_ID_PREFIX`), `openai-chat-completions+<slug>` (`OCC_INSTANCE_ID_PREFIX`) |

Three sets are easy to confuse. `PI_LLM_RUNTIME_PROVIDER_IDS` can answer a chat turn; `CREDENTIAL_UI_PROVIDERS` is what Settings lists, excluding infra ids and OAuth providers because they are not API-key entries; `INFRA_PROVIDER_IDS` are never offered as LLM providers. The Google id is `google`, backed by `GEMINI_API_KEY`, while `GOOGLE_CLIENT_*` variables are OAuth only. `LLM_PROVIDER_ENV_SCRUB_IDS`, expanded by `PROVIDER_ENV_SCRUB_VAR_NAMES`, names env vars scrubbed from the Worker process on deploy, so org keys never back chat on Workers.

## Model selection shape

`ChatModelSelection` is either a `provider/id` string or `{ provider, id, thinkingLevel? }`. `ChatThinkingLevel` is one of `off`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max`. The level belongs to the selection rather than a separate parameter, so a saved model key carries it and `stripThinkingLevel` recovers the bare key.

## Key abstractions

| Name | Defined in | Meaning |
| --- | --- | --- |
| `ChatModelSelection` | `packages/pi-protocol/src/chat-protocol.ts` | String key or `{ provider, id, thinkingLevel? }` |
| `ChatModelInfo` | same file | `key`, `provider`, `id`, `name`, `reasoning`, `input`, `available`, plus optional window, token, and thinking fields |
| `ChatModelsResponse` | same file | `models`, `selectedModelKey?`, defaults, and `diagnostics` |
| `modelMatchesPattern(model, pattern)` | `packages/pi-protocol/src/model-patterns.ts` | Case-insensitive glob or exact match over `id`, `modelId`, `name`, `key`, `provider/modelId`, `provider/id` |
| `isModelPatternEnabled(model, patterns)` | same file | `undefined` allows all, `[]` denies all, otherwise at least one match |
| `stripThinkingLevel(key)` | same file | Removes a trailing `:<level>` |
| `loadChatModels(context, options)` | `apps/web/src/lib/pi/runtime/model-catalog.ts` | Builds the catalog; `scope` is `enabled` or `all` |
| `resolveDefaultChatModel(input)` | `apps/web/src/lib/pi/runtime/default-chat-model.ts` | Picks a model when the client sent none |
| `resolveDurableAgentModel(userId, model)` | `apps/web/src/lib/pi/durable/durable-model-resolve.ts` | Hosted provider config with base URL and API |
| `resolveUserProviderSecret(userId, providerId)` | `apps/web/src/lib/pi/runtime/user-provider-secrets.ts` | Decrypted key for one provider |
| `resolveProviderCredentialBundle(providerId)` | `apps/web/src/lib/pi/runtime/provider-credential-bundle.ts` | `{ providerIds, envVarNames }`; OCC expands to its triple |

## How it works

### enabledModels patterns

`isModelPatternEnabled` has three states and the difference matters:

| `patterns` | Result |
| --- | --- |
| `undefined` | Every model is allowed |
| `[]` | No model is allowed |
| `["anthropic/*"]` | Only models matching at least one pattern |

`modelMatchesPattern` trims the pattern, strips a trailing thinking level, lowercases it, and compares against six candidate strings. A pattern with `*` or `?` compiles to a regex cached in a bounded 500-entry map; without a glob character the comparison is exact, so `anthropic/claude-*:high` strips to `anthropic/claude-*` and matches any Anthropic Claude model. Because `[]` means deny-all, `.pi/settings.json` must never commit `enabledModels`: an accidental empty array would silently disable chat.

### Catalog scope

`loadChatModels` takes `scope: "enabled" | "all"`, defaulting to `enabled`. It creates session services, applies runtime auth, reads `getAvailable()` and `getModels()`, and maps each to `ChatModelInfo`. For `enabled` it also pulls app-registered keys (OCC slot, custom providers) through `resolveAppAddedModelKeys`, keeping models Fleet Pi registered even when the Pi registry does not list them.

`enabled` serves the composer and the default `GET /api/chat/models` with `enabledModels` applied; `all` serves Settings LLM Models and `?scope=all` with the unfiltered catalog. The composer therefore shows only models the user added, while Settings shows everything discovered so the user can add more.

### Resolution order

Local runtime, when the client sends no model:

```mermaid
graph TD
    In["ChatRequest without model"] --> Restorable{"Session has restorable model?"}
    Restorable -->|yes| SessionModel["Keep session model"]
    Restorable -->|no| Configured{"Configured default with auth?"}
    Configured -->|yes| UseDefault["Use settings default"]
    Configured -->|no| Enabled{"First authenticated and enabled?"}
    Enabled -->|yes| UseEnabled["Use that model"]
    Enabled -->|no| Any{"First authenticated model?"}
    Any -->|yes| UseAny["Use that model"]
    Any -->|no| Fail["NoChatModelAvailableError"]
```

`sessionHasRestorableModel` mirrors Pi's restore check: the session needs messages and a recorded model whose provider still has auth. Without that, `resolveDefaultChatModel` applies the order above and never falls back to Pi's hard-coded per-provider defaults such as `openai/gpt-5.5`. With no auth at all it throws `NoChatModelAvailableError`, telling the user to add a provider in Settings.

Hosted resolution runs through `resolveDurableAgentModel(userId, model)`. It loads persisted settings, parses the explicit selection or falls back to `defaultProvider` plus `defaultModel`, then tries in order: a matching custom provider registration (refused when `isEnabledChatModelSelection` fails), a `BUILTIN_DURABLE_PROVIDER_ENDPOINTS` entry (`anthropic`, `google`, `groq`, `mistral`, `openai`, `openrouter`, `vercel-ai-gateway`) with the user's secret resolved, then the OpenAI Chat Completions slot through `resolveOpenAiChatCompletionsConfig` with its OCC aliases. With no selection at all it uses the first custom registration. Returning `undefined` makes `streamHostedAgentTurn` answer 400 with "Choose a model in Settings."

### Credential resolution

`resolveUserProviderSecret` branches on provider and deployment. For the OCC triple (`openai-chat-completions` plus its `-base-url` and `-model` companions), a database-backed local user gets their saved row first, then local env vars. For `LLM_PROVIDER_ENV_SCRUB_IDS`, `loadLlmProviderSecrets` reads only the user's decrypted rows on Workers and process env locally, and `stripLegacyOccByokWhenGatewayActive` drops a stale OCC key when the Neon AI Gateway backs that slot. Other known providers on a database-backed deployment return the decrypted row and never env. Custom ids are read from `pi_user_providers`, with infra ids refused.

`resolveProviderCredentialBundle` maps one Settings entry to the rows it covers, expanding OCC to its three provider ids and env var names so removing the entry clears the whole slot, and `isRemovableCredentialProvider` gates deletions. `loadDecryptedUserProviderSecrets` reads `encrypted_key` for API-key providers and `encrypted_payload` for OAuth providers, decrypting through `apps/web/src/lib/auth/crypto.ts`.

## Integration points

| Direction | Interface |
| --- | --- |
| Protocol | `ChatModelSelection`, `ChatModelInfo`, `ChatModelsResponse` in `packages/pi-protocol/src/chat-protocol.ts` |
| Catalog in | `PI_PROVIDER_CATALOG`, `KNOWN_PROVIDERS`, `CREDENTIAL_UI_PROVIDERS` in `packages/pi-protocol/src/provider-catalog.ts` |
| Route out | `GET /api/chat/models`, `POST /api/chat/models.discover`, `GET/POST/DELETE /api/chat/providers` |
| Settings in | `enabledModels`, `defaultProvider`, `defaultModel`, `defaultThinkingLevel` on `ChatPiSettings` |
| Runtime out | `applyModelSelection` and `reconcileRuntimeOccModel` in `apps/web/src/lib/pi/server-runtime.ts` |

## Entry points for modification

| Change | File |
| --- | --- |
| A provider id | `packages/pi-protocol/src/provider-catalog.ts` |
| Glob matching | `packages/pi-protocol/src/model-patterns.ts` |
| Default resolution or catalog assembly | `apps/web/src/lib/pi/runtime/default-chat-model.ts`, `apps/web/src/lib/pi/runtime/model-catalog.ts` |
| Hosted resolution | `apps/web/src/lib/pi/durable/durable-model-resolve.ts` |
| Credential lookup or bundle grouping | `apps/web/src/lib/pi/runtime/user-provider-secrets.ts`, `apps/web/src/lib/pi/runtime/provider-credential-bundle.ts` |

## Key source files

| File | Role |
| --- | --- |
| `packages/pi-protocol/src/provider-catalog.ts` | Provider ids and sets |
| `packages/pi-protocol/src/model-patterns.ts` | Glob matching and thinking levels |
| `packages/pi-protocol/src/chat-protocol.ts` | Selection and catalog types |
| `apps/web/src/lib/pi/runtime/model-catalog.ts` | Catalog with scope |
| `apps/web/src/lib/pi/runtime/default-chat-model.ts` | Default selection |
| `apps/web/src/lib/pi/durable/durable-model-resolve.ts` | Hosted provider config |
| `apps/web/src/lib/pi/runtime/user-provider-secrets.ts` | Secret lookup |
| `apps/web/src/lib/pi/runtime/provider-credential-bundle.ts` | Credential grouping |

Related: [Primitives](primitives) · [Session and run](primitives--session-and-run) · [Settings and providers](features--settings-and-providers) · [Pi protocol](packages--pi-protocol) · [Pi integration](apps--web--pi-integration) · [Auth and tenancy](systems--auth-and-tenancy)
