# Provider and model

Active contributors: Zachary Bensalem

A provider is a model backend and credential. A model is a selectable entry with a provider, id, capabilities, and optional thinking level. Fleet Pi takes both from Pi's `ModelRegistry` and `SettingsManager`; the UI never hard-codes a model list.

## Provider families

| Family | Id form | Example | Credential source |
| --- | --- | --- | --- |
| Native | plain id | `google`, `openai`, `anthropic`, `amazon-bedrock` | User BYOK row, local settings, or env |
| OpenAI Chat Completions default | `openai-chat-completions` | Gateway or user OCC endpoint | BYOK or Neon AI Gateway |
| Named OCC instance | `openai-chat-completions+<slug>` | A second OpenAI-compatible backend | `pi_user_providers` / local store |
| Custom provider | `custom+<slug>` | Any supported API endpoint | `pi_user_providers` / local store |

`packages/pi-protocol/src/provider-catalog.ts` defines the user-facing catalog, `INFRA_PROVIDER_IDS`, `OCC_INSTANCE_ID_PREFIX`, and `CUSTOM_PROVIDER_ID_PREFIX`.

Native providers in the catalog include Amazon Bedrock, OpenAI, Anthropic, Google Vertex, Google Gemini, Mistral, Groq, OpenRouter, Vercel AI Gateway, GitHub Copilot (OAuth), Ollama, and the infrastructure entries for Daytona and the OCC companion base URL/model.

The Google provider id is `google`, backed by `GEMINI_API_KEY`. `GOOGLE_CLIENT_*` variables are OAuth credentials, not model keys.

## Custom provider API families

`PiCustomProviderApi` accepts four families:

- `openai-completions`
- `openai-responses`
- `anthropic-messages`
- `google-genai`

The keyed record in `provider-catalog.ts` forces a compile-time error when a family is added without registering it. Custom providers register through Pi's native `registerProvider`/`composeModelProvider` path and reuse `pi_user_providers`; there is no separate table.

## Model selection

`ChatModelSelection` is either:

```ts
"provider/model"
```

or:

```ts
{ provider: string; id: string; thinkingLevel?: ChatThinkingLevel }
```

`ChatThinkingLevel` is `off`, `minimal`, `low`, `medium`, `high`, `xhigh`, or `max`.

`resolveModelSelection` in `apps/web/src/lib/pi/runtime/model-catalog.ts` maps the selection to a Pi `Model`. It handles Amazon Bedrock cross-region prefixes (`us.`, `eu.`, `au.`, `global.`) and inference-profile suffixes. `applyModelSelection` updates an already-live session; `resolveServerDefaultChatModel` falls back to the configured default.

## Enabled-model patterns

`apps/web/src/lib/pi/runtime/explicit-enabled-model-ids.ts` and `packages/pi-protocol/src/model-patterns.ts` implement the policy:

- `undefined` allows all models.
- `[]` denies all models.
- A non-empty array allows a model when at least one pattern matches.

Patterns are case-insensitive, support `*` and `?`, and match against `id`, `modelId`, `name`, `key`, `provider/id`, and `provider/modelId`. A trailing `:<thinkingLevel>` is stripped before matching, so `openai/gpt-5:high` matches the model and carries the level.

The composer lists only models the user added. The full catalog is Settings-only. An empty `enabledModels` is a deliberate deny-all state, not a fallback to every discovered model.

## Resolution precedence

```mermaid
flowchart TD
    Request[Chat request model] --> Explicit{explicit selection?}
    Explicit -- yes --> Resolve[Resolve in registry]
    Explicit -- no --> Default{saved default?}
    Default -- yes --> Resolve
    Default -- no --> Gateway{hosted + gateway configured?}
    Gateway -- yes --> OccGateway[openai-chat-completions gateway models]
    Gateway -- no --> First[first available model or error]
    Resolve --> Session[applyModelSelection]
    OccGateway --> Session
    First --> Session
```

For the OCC slot specifically:

1. A complete explicit BYOK triple stored through Settings wins, even when the model id resembles a legacy platform id.
2. Otherwise, on hosted with the Neon AI Gateway configured, the gateway models are registered.
3. Local env `OPENAI_CHAT_COMPLETIONS_API_KEY`, `_BASE_URL`, and `_MODEL` are the local fallback.
4. Only the configured model id is registered. The provider never fetches a remote `/models` catalog for registration.

Gateway models are capped at 25,000 `max_tokens` because the gateway rejects higher values; BYOK OCC endpoints use 32,000.

## Discovery

`POST /api/chat/models/discover` calls `discoverProviderModels` in `apps/web/src/lib/pi/runtime/discover-provider-models.ts`. Discovery returns candidates without registering them. The user chooses which model ids to add. This keeps a provider's remote catalog from silently expanding the enabled set.

## Settings and storage

| Context | Store |
| --- | --- |
| Local project settings | `.pi/settings.json` and project overrides through the settings bridge |
| Hosted project settings | Neon `pi_user_settings` |
| Hosted provider credentials | Encrypted `pi_user_providers` |
| Local provider credentials | `.env.local` or the gitignored local provider store |
| Platform gateway | `NEON_AI_GATEWAY_TOKEN` and `NEON_AI_GATEWAY_BASE_URL` |

Never commit `defaultProvider`, `defaultModel`, or `enabledModels` in `.pi/settings.json`. Users choose models in Settings, and `apps/web/src/lib/pi/resource-expectations.spec.ts` enforces that rule.

## Model catalog response

`GET /api/chat/models` returns `ChatModelsResponse`:

- `models`: `ChatModelInfo[]` with `key`, `provider`, `id`, `name`, capabilities, context window, max tokens, availability, and default thinking level.
- `selectedModelKey`
- `defaultProvider`, `defaultModel`, `defaultThinkingLevel`
- `diagnostics`

`GET /api/chat/settings` returns the effective settings and the project override layer separately, so the UI can show what is inherited versus what the user changed.

## Entry points for modification

To add a native provider, update `packages/pi-protocol/src/provider-catalog.ts`, the runtime registration in `apps/web/src/lib/pi/runtime/`, and the Settings metadata in `packages/hax-design/src/components/fleet-pi/pi/config-panel/shared/provider-metadata.ts`. To change OCC behavior, start in `openai-chat-completions-provider.ts`, `openai-chat-completions-url.ts`, and `neon-ai-gateway.ts`. To change enablement policy, update `model-patterns.ts` and its tests.

## Key source files

| File | Purpose |
| --- | --- |
| `packages/pi-protocol/src/provider-catalog.ts` | Provider ids, catalog, prefixes |
| `packages/pi-protocol/src/model-patterns.ts` | Glob and thinking-level matching |
| `apps/web/src/lib/pi/runtime/provider-catalog.ts` | Runtime provider status |
| `apps/web/src/lib/pi/runtime/model-catalog.ts` | Model listing, selection, defaults |
| `apps/web/src/lib/pi/runtime/custom-provider-registry.ts` | Custom provider registration |
| `apps/web/src/lib/pi/runtime/openai-chat-completions-provider.ts` | OCC BYOK and gateway registration |
| `apps/web/src/lib/pi/runtime/neon-ai-gateway.ts` | Gateway config |
| `apps/web/src/lib/pi/runtime/discover-provider-models.ts` | Model discovery |
| `apps/web/src/lib/db/user-providers.ts` | Encrypted credential storage |

## Related pages

- [Provider and model catalog](systems--provider-model-catalog)
- [Settings and providers](features--settings-and-providers)
- [pi-protocol](packages--pi-protocol)
- [Security](security)
