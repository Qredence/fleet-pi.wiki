# Pi runtime integration

The Pi runtime integration is the server-side layer that creates, configures, and manages Pi AI coding agent sessions within Fleet Pi's web application. It wraps `@earendil-works/pi-coding-agent` to provide session lifecycle, model selection, resource loading, provider credential management, settings persistence, and hot-reload capabilities.

## Purpose

Bridge the Pi AI coding agent SDK with Fleet Pi's web infrastructure: create Pi sessions on demand, load the right models and resources, authenticate providers, allow settings changes to apply without restarts, and report system health.

## Key source files

| File | Role |
|---|---|
| `apps/web/src/lib/pi/runtime/session-factory.ts` | Session service creation, workspace bootstrap integration, runtime auth |
| `apps/web/src/lib/pi/runtime/model-catalog.ts` | Model listing, selection, and application to active sessions |
| `apps/web/src/lib/pi/runtime/settings-bridge.ts` | Settings read/write to `.pi/settings.json`, merge logic, impact analysis |
| `apps/web/src/lib/pi/runtime/resource-catalog.ts` | Resource (skills, prompts, extensions, themes) loading with workspace overlay |
| `apps/web/src/lib/pi/runtime/provider-catalog.ts` | Provider configuration status checking (env vars vs DB vs runtime keys) |
| `apps/web/src/lib/pi/runtime/hot-reload.ts` | Hot-reload settings and provider auth across active sessions |
| `apps/web/src/lib/pi/runtime/command-catalog.ts` | Slash command listing (builtins + skill/prompt commands) |
| `apps/web/src/lib/pi/runtime/diagnostics.ts` | Diagnostic collection from services, resources, and mirror health |
| `apps/web/src/lib/pi/runtime/active-sessions.ts` | In-memory active session registry with user ID mapping |

## How it works

### Session creation

Sessions are created through `createSessionServices()` in `session-factory.ts`:

1. **Environment scrubbing**: On Vercel, scrubs all provider env vars from `process.env` to prevent credential leakage between users.
2. **Workspace bootstrap**: Runs `bootstrapAgentWorkspace()` (with retry backoff) to ensure the workspace is healthy.
3. **Agent session services**: Calls `createAgentSessionServices()` from `@earendil-works/pi-coding-agent` with the project root and agent directory.
4. **Extension filtering**: Excludes the stock Daytona Pi extension (which is CLI-only) via `excludeStockDaytonaPiExtension()`.
5. **OCC provider registration**: Registers the custom OpenAI Chat Completions provider for BYOK base URL support.
6. **Runtime auth**: Calls `applyRuntimeAuth()` to load user-specific provider API keys from the database or environment and inject them into the auth storage.

`createSessionServices()` returns an `AgentSessionServices` object augmented with a `workspaceBootstrap` health response.

### Model management

Model management (`model-catalog.ts`) handles:

- **Loading**: `loadChatModels()` calls `createSessionServices()` to get the model registry, then maps all models to `ChatModelInfo` objects with availability, reasoning capabilities, and thinking level defaults.
- **Filtering**: Models are filtered against `enabledModels` patterns using `isModelPatternEnabled()`.
- **Default selection**: The `resolveDefaultModelSelection()` function reads defaults from settings manager, falling back to `google` provider and a default model.
- **Application**: `applyModelSelection()` sets the model and thinking level on an active `AgentSessionRuntime`. It handles structured selections `({provider, id, thinkingLevel})` and legacy string selections `("provider/model")`.
- **Bedrock support**: Amazon Bedrock models go through region prefix normalization (e.g. `us.`, `global.`) with multiple candidate resolution.

### Resource loading

Resource loading (`resource-catalog.ts`) aggregates Pi resources for the UI:

1. **Skills, prompts, extensions, themes**: Loaded from Pi's resource loader.
2. **Workspace overlay**: `loadWorkspaceResourceOverlay()` reads workspace-level Pi settings and merges them with Pi's loader output via `mergeResourceInfo()`.
3. **Agent files**: Lists AGENTS.md and similar files.
4. **Diagnostics**: Collects resource expectation diagnostics and merges them with service diagnostics.

The result is returned as a `ChatResourcesResponse` for the `/api/chat/resources` endpoint.

### Provider management

Provider management (`provider-catalog.ts`) handles provider configuration status:

1. **Vercel path**: Reads provider IDs from encrypted user DB rows.
2. **Local path**: Checks environment variables and runtime API keys.
3. **OCC detection**: OpenAI Chat Completions is considered configured only when all three (API key, base URL, model ID) are present.
4. **Runtime keys**: Checks `authStorage.getRuntimeApiKey()` for keys set at runtime.

### Settings bridge

The settings bridge (`settings-bridge.ts`) reads and writes project Pi settings:

1. **Loading**: `loadChatSettings()` creates services, reads project settings from the services' settings manager, and converts them to the `ChatPiSettingsUpdate` format.
2. **Updating**: `updateChatSettings()` validates the update via Zod, merges with existing `.pi/settings.json`, writes the file (with EROFS resilience on Vercel), and triggers hot-reload.
3. **Merging**: `mergeProjectSettings()` handles partial updates for all setting keys: `defaultProvider`, `defaultModel`, `defaultThinkingLevel`, `enabledModels`, `packages`, `extensions`, `skills`, `prompts`, `themes`, `steeringMode`, `followUpMode`, `transport`, `compaction`, `retry`, and `enableSkillCommands`.
4. **Impact analysis**: `impactForSettings()` determines whether a new session or resource reload is recommended based on which settings changed.

### Hot-reload

Hot-reload (`hot-reload.ts`) applies settings and credential changes to active sessions without restarting them:

1. **Settings change**: `hotReloadActiveRuntimes()` iterates all active sessions. For each session: reloads settings manager, conditionally reloads resources, applies updated model selection, and re-applies runtime auth.
2. **User-scoped**: `hotReloadActiveRuntimesForUser()` filters sessions by user ID, which is critical on Vercel where BYOK credentials are per-user.
3. **Provider auth**: `hotReloadProviderAuthForActiveRuntimes()` re-applies provider auth for all active sessions without touching other settings.

Active sessions are tracked in `active-sessions.ts` via a `Map<string, ActiveSessionRecord>` that maps session IDs to `{ runtime, userId }` pairs.

### Command catalog

The command catalog (`command-catalog.ts`) builds the slash command list:

1. Starts with web builtin slash commands (`/model`, `/settings`, `/chat`, `/new`, etc.) from `apps/web/src/lib/pi/slash-commands.ts`.
2. If skill commands are enabled, adds each skill and prompt as a pass-through command.
3. Returns the sorted list for the `/api/chat/commands` endpoint.

### Diagnostics

Diagnostic collection (`diagnostics.ts`) aggregates health information from multiple sources:

- Workspace bootstrap warnings and diagnostics.
- Model registry errors.
- Settings manager errors.
- Resource loader diagnostics (skills, prompts, themes, extensions).
- Tool drift detection: compares registered extension tools against `CHAT_TOOL_ALLOWLIST` and reports tools that are in one but not the other.
- Database mirror health (failed sync attempts).

Diagnostics are surfaced in settings responses, resource responses, and model responses.

### Provider registration flow

When provider credentials are saved through the providers API:

1. `updateProvider()` in `chat-client.ts` POSTs to `/api/chat/providers`.
2. The server stores the credential in the user's encrypted provider secrets DB row.
3. The credential value is set as a runtime API key via `authStorage.setRuntimeApiKey()`.
4. `registerOpenAiChatCompletionsProvider()` registers the custom OCC provider with the credentials.
5. If the credential is for a Daytona Secrets-eligible provider, the sandbox is recreated to mount the new secret.
6. `hotReloadProviderAuthForActiveRuntimes()` applies the new credential to all active sessions.

## Integration points

- **Chat API**: The `/api/chat` route creates sessions via `handleChatTurn()` which calls `createSessionServices()`.
- **Chat settings**: The `/api/chat/settings` route reads and writes project settings, triggering hot-reload.
- **Chat models**: The `/api/chat/models` route returns models from the model registry.
- **Chat resources**: The `/api/chat/resources` route returns loaded resources.
- **Chat providers**: The `/api/chat/providers` route checks and updates provider credentials.
- **Chat commands**: The `/api/chat/commands` route returns available slash commands.
- **Plan mode**: The Pi extension for plan mode hooks into the session lifecycle.
- **Daytona sandbox**: The session factory filters Pi extensions and registers sandbox-aware tool operations.
- **Agent workspace**: Workspace bootstrap runs during session creation, and its diagnostics are collected centrally.

## Entry points for modification

- To change session service creation or auth flow: edit `apps/web/src/lib/pi/runtime/session-factory.ts`.
- To add a new provider or change credential loading: edit `apps/web/src/lib/pi/runtime/provider-catalog.ts` and `user-provider-secrets.ts`.
- To add a new setting or change persistence logic: edit `apps/web/src/lib/pi/runtime/settings-bridge.ts`.
- To change hot-reload behavior: edit `apps/web/src/lib/pi/runtime/hot-reload.ts`.
- To change diagnostic collection: edit `apps/web/src/lib/pi/runtime/diagnostics.ts`.
- To change model selection or filtering: edit `apps/web/src/lib/pi/runtime/model-catalog.ts`.
- To change resource loading or workspace overlay: edit `apps/web/src/lib/pi/runtime/resource-catalog.ts`.
