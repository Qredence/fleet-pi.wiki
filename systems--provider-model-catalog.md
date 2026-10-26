# Provider and model catalog

Active contributors: Zachary Bensalem

Fleet Pi delegates provider and model truth to Pi's `ModelRegistry` and `SettingsManager`. The app adds a credential catalog, native registration for user-added providers, a platform gateway fallback, and a curation layer that decides which models the composer may show. Nothing in the UI hard-codes a model list.

## Purpose

- Register every provider a user configured as a native Pi provider.
- Resolve a `ChatModelSelection` to a concrete `Model` and thinking level.
- Default a new session without falling back to Pi's per-provider hard-coded default.
- Distinguish the reserved OpenAI Chat Completions slot from named instances and general custom providers.
- Back authenticated deploys without BYOK through Neon AI Gateway.
- Filter the composer through `enabledModels` while keeping the full catalog in Settings.

## Directory layout

| Path | Role |
| --- | --- |
| `packages/pi-protocol/src/provider-catalog.ts` | Provider ids, prefixes, env vars, scrub lists |
| `packages/pi-protocol/src/model-patterns.ts` | Pattern matching and thinking-level suffix stripping |
| `apps/web/src/lib/pi/runtime/model-catalog.ts` | Catalog loading, selection, defaults, application |
| `apps/web/src/lib/pi/runtime/settings-bridge.ts` | Read and write settings, hot reload |
| `apps/web/src/lib/pi/runtime/session-factory.ts` | Services creation, runtime auth, provider registration |
| `apps/web/src/lib/pi/runtime/custom-provider-registry.ts` | `custom+` and named OCC registration |
| `apps/web/src/lib/pi/runtime/openai-chat-completions-provider.ts` | Reserved OCC slot and gateway fallback |
| `apps/web/src/lib/pi/runtime/neon-ai-gateway.ts` | Gateway capture, scrub, curated model ids |
| `apps/web/src/lib/pi/runtime/discover-provider-models.ts` | Remote model discovery |
| `apps/web/src/lib/pi/runtime/user-provider-secrets.ts` | Per-user BYOK resolution |
| `apps/web/src/lib/pi/runtime/explicit-enabled-model-ids.ts` | Registration-time model id limits |
| `apps/web/src/routes/api/chat/models.discover.ts` | `/api/chat/models/discover` |

## Key abstractions

| Term | Meaning |
| --- | --- |
| Provider id | Pi provider identifier such as `openai`, `google`, `amazon-bedrock` |
| Reserved OCC slot | `openai-chat-completions`, the BYOK triple or gateway provider |
| Named OCC instance | `openai-chat-completions+<slug>`, a user-added OpenAI-compatible backend |
| Custom provider | `custom+<slug>`, any OpenAI, Anthropic, or Google-compatible endpoint |
| Model key | `provider/modelId`, used by the picker and `enabledModels` |
| Thinking level | `off`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max` |
| Scope | `enabled` for the composer, `all` for Settings curation |

## How it works

### Provider ids and catalog

`PI_PROVIDER_CATALOG` is the user-facing credential surface: Bedrock, OpenAI, OpenAI Chat Completions plus its base URL and model companions, Anthropic, Google Vertex, Google Gemini (`google`, `GEMINI_API_KEY`), Mistral, Groq, OpenRouter, Vercel AI Gateway, GitHub Copilot (OAuth), Ollama, Daytona, and Daytona target. `INFRA_PROVIDER_IDS` removes the sandbox and OCC companion entries from LLM credential UI.

`PI_LLM_RUNTIME_PROVIDER_IDS` mirrors Pi's full runtime provider list. `PROVIDER_ENV_SCRUB_VAR_NAMES` covers every org key that must not back chat on Workers, including non-catalog Pi providers such as Hugging Face and Azure.

### Native versus custom providers

A custom provider instance stores `{ displayName, apiKey, baseUrl, api, modelIds }`. `api` is one of `openai-completions`, `openai-responses`, `anthropic-messages`, or `google-genai`; `toPiApi` maps the last to Pi's `google-generative-ai`.

`listCustomProviderRegistrations` reads either the encrypted `pi_user_providers` table or the gitignored local file store, depending on `useLocalProviderStore(userId)`. Unreadable keys and rejected base URLs become `CustomProviderSkipReason` diagnostics instead of silently dropping the provider. `registerCustomProviders` then calls Pi's `registerProvider` for each instance; registration is idempotent and re-runs on hot reload.

### OCC default slot and named instances

`openai-chat-completions` is reserved. `registerOpenAiChatCompletionsProvider` resolves either a complete BYOK triple (`apiKey`, base URL, model id) or the Neon AI Gateway configuration. It registers only the configured model ids, never a remote `/models` catalog. Base URLs are validated by `assertSafeOpenAiCompatibleBaseUrl`; gateway hosts are detected by hostname so the 25,000 `max_tokens` cap and compatibility flags apply.

A complete explicit BYOK triple wins over the gateway even when the model id matches a legacy platform id. Partial legacy leftovers are stripped so the gateway default applies.

Named OCC instances keep the `openai-chat-completions+<slug>` id and are registered through `registerCustomProviders`, not the reserved slot.

### Neon AI Gateway fallback

`neon-ai-gateway.ts` captures `NEON_AI_GATEWAY_TOKEN` and `NEON_AI_GATEWAY_BASE_URL` into process memory once at services boot, then deletes the env vars so bash and tools cannot read them. Curated ids are `qwen35-122b-a10b` (default) and `gpt-oss-120b`. On a hosted deployment, an invalid gateway configuration throws after scrubbing rather than leaving a token in the environment. Hosted turns without OCC BYOK use this path.

### Model registration

`modelIdsForRegistration` combines stored ids with exact `provider/modelId` patterns. `enabledModels: []` registers nothing. A missing list or an allow-all pattern keeps stored ids. The reserved OCC slot and named instances are limited to their stored ids; other providers may add ids from exact patterns. Registration is capped at `MAX_REGISTERED_PROVIDER_MODELS` (256).

`buildModelEntry` sets a 128k context window, text-only input, zero cost, and 32,000 max tokens, dropping to 25,000 with gateway compatibility flags on gateway OCC hosts.

### Discovery

`GET /api/chat/models/discover` takes a provider id. `discoverConfiguredProviderModels` routes:

- `custom+<slug>` and named OCC ids: load stored ids and, for general custom providers, `GET {baseUrl}/models` when the API supports listing. Google uses `listGoogleGenaiModels`; OpenAI-compatible APIs use `listOpenAiCompatibleModels`.
- Reserved OCC: return configured ids only, no remote call.
- Everything else: `status: "skip"`.

Discovery failures degrade to an empty remote list, never an exception.

### Enabled-model patterns

`enabledModels` is a list of exact or glob patterns matched case-insensitively against id, name, key, `provider/modelId`, and `provider/id`. `*` and `?` glob; a trailing `:<thinkingLevel>` is stripped only when the suffix names a real level. `undefined` allows all, `[]` denies all. The composer lists only added and enabled models; Settings uses `scope=all` to show the full registry catalog.

### Thinking levels

`normalizeChatThinkingLevel` accepts the seven levels. `loadChatModels` reports the settings default; `resolveModelSelection` returns the request's level; `applyModelSelection` calls `session.setThinkingLevel`. A model pattern may request a level via its suffix, but the suffix is not part of the model id.

### Settings bridge and per-user secrets

`loadChatSettings` merges effective Pi settings with persisted overrides and returns editable project settings, diagnostics, and update impact. `updateChatSettings` validates with `ChatPiSettingsUpdateSchema`, sanitizes resource paths to portable forms, persists to `.pi/settings.json` locally or `pi_user_settings` on Workers, then hot-reloads affected runtimes.

Provider credentials never live in settings. `loadLlmProviderSecrets` reads decrypted BYOK rows on deployed surfaces and project environment variables locally. `applyRuntimeAuth` sets only configured providers on the `ModelRuntime`, deliberately avoiding a full provider sweep because each key change triggers an availability refresh. `session-factory.ts` scrubs `PROVIDER_ENV_SCRUB_VAR_NAMES` before services are built.

The hosted durable path resolves a narrower model config in `apps/web/src/lib/pi/durable/durable-model-resolve.ts`: custom registrations, a built-in endpoint table for common providers, then OCC or gateway, all checked against the same enabled patterns.

## Resolution flow

```mermaid
flowchart TD
    A[ChatModelSelection or settings default] --> B{Provider id}
    B -- custom+slug --> C[Look up registration]
    B -- openai-chat-completions+slug --> C
    B -- built-in provider --> D[ModelRuntime.getModel]
    B -- openai --> D
    D --> E{Available?}
    E -- yes --> F[Model + thinking level]
    E -- no, openai --> G[Search OCC ids with same model id]
    G --> F
    C --> H[configFromCustom model ids]
    H --> F
    A --> I{No selection}
    I --> J[Settings default]
    J --> K[Resolve server default]
    K --> L{Authenticated model with auth?}
    L -- no --> M[NoChatModelAvailableError]
    L -- yes --> F
    N[OCC config] --> O{BYOK triple?}
    O -- yes --> P[Reserved OCC provider]
    O -- no --> Q[Neon AI Gateway]
    Q --> P
    P --> F
```

## Integration points

- Session creation calls `registerOpenAiChatCompletionsProvider` and `registerCustomProviders`; see [Chat runtime](systems--chat-runtime).
- Settings UI writes through `PATCH /api/chat/settings`; see [Settings and providers](features--settings-and-providers).
- `/api/chat/models` uses `loadChatModels`; see [Chat endpoints](api--chat-endpoints).
- The canonical id and pattern vocabulary is summarized in [Provider and model](primitives--provider-and-model).
- Hosted model resolution is part of [Durable agent runtime](systems--durable-agent-runtime).

## Key source files

| File | Responsibility |
| --- | --- |
| `packages/pi-protocol/src/provider-catalog.ts` | Ids, prefixes, catalog, scrub list |
| `packages/pi-protocol/src/model-patterns.ts` | Glob matching, thinking-level suffixes |
| `apps/web/src/lib/pi/runtime/model-catalog.ts` | `loadChatModels`, selection, defaults |
| `apps/web/src/lib/pi/runtime/settings-bridge.ts` | Settings read/write and hot reload |
| `apps/web/src/lib/pi/runtime/session-factory.ts` | Services, auth, registration order |
| `apps/web/src/lib/pi/runtime/custom-provider-registry.ts` | Instance registration and diagnostics |
| `apps/web/src/lib/pi/runtime/openai-chat-completions-provider.ts` | Reserved slot and validation |
| `apps/web/src/lib/pi/runtime/neon-ai-gateway.ts` | Gateway capture and defaults |
| `apps/web/src/lib/pi/runtime/discover-provider-models.ts` | Discovery routing |
| `apps/web/src/lib/pi/runtime/user-provider-secrets.ts` | BYOK resolution and scrub behavior |
| `apps/web/src/lib/pi/durable/durable-model-resolve.ts` | Hosted config resolution |

## Entry points for modification

- Add a provider id in `provider-catalog.ts` and its env var to the scrub list.
- Add an API family in `PI_CUSTOM_PROVIDER_APIS` and `toPiApi`; the keyed record forces an update.
- Change default selection in `model-catalog.ts` and `default-chat-model.ts`.
- Change gateway models or limits in `neon-ai-gateway.ts` and the two `buildModelEntry` functions.
- Change curation semantics in `model-patterns.ts` and `explicit-enabled-model-ids.ts`.

## Related links

[Pi integration](apps--web--pi-integration) · [Settings and providers](features--settings-and-providers) · [Resource browser](features--resource-browser) · [Provider and model](primitives--provider-and-model) · [Durable agent runtime](systems--durable-agent-runtime)
