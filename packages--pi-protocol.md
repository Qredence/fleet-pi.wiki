# Pi-protocol package

`@workspace/pi-protocol` is the shared type-and-schema package at `packages/pi-protocol/`. It defines everything that crosses the network boundary between the browser chat client and the Fleet Pi server: message structures, stream event types, settings shapes, model selection, provider credentials, and their Zod validation schemas.

## Purpose

Centralize all wire-format types so that the server, the browser chat client, and the UI components all agree on the shape of every request, response, and streamed event. The package has zero React dependencies, ensuring it can be imported by server-side code without pulling in client-only modules.

## Directory layout

```
packages/pi-protocol/src/
├── index.ts                  Barrel -- re-exports all public types
├── chat-types.ts             Core primitive types
├── chat-protocol.ts          Full API request/response/event types
├── chat-protocol.zod.ts      Zod schemas for every protocol type
├── model-patterns.ts         Model matching and glob pattern logic
├── provider-catalog.ts       Provider credential definitions (16 providers)
├── openui-prompt.ts          OpenUI Lang prompt builder (buildOpenUIPrompt)
├── openui-signatures.ts      Generated OpenUI component signatures
└── __tests__/
    ├── model-patterns.test.ts
    └── openui-prompt.test.ts
```

## Key abstractions

### Core message types (chat-types.ts)

The foundational types that all other protocol types build upon:

- **`ChatMessage`** -- An individual message in a conversation, with `id`, `role` (user or assistant), `parts` (array of text, error, or tool parts), and optional `createdAt` timestamp and `experimental_attachments`.
- **`ChatMessagePart`** -- A union type of `ChatTextPart` (plain text), `ChatErrorPart` (error title + message), and `ChatToolPart` (generic tool execution with type discriminator, input, output, result).
- **`ChatToolPart`** -- A flexible tool part with a `type` discriminator string (e.g., `"tool-Read"`, `"tool-Write"`, `"tool-Bash"`), `toolCallId`, `state`, `input`, `output`, and `result`. Uses a passthrough index signature to accommodate tool-specific fields.

### Stream event protocol (chat-protocol.ts)

The NDJSON stream delivers `ChatStreamEvent` discriminated unions:

| Event type | Payload |
|---|---|
| `start` | `id`, `runId`, `sessionFile`, `sessionId`, optional `sessionReset`/`diagnostics` |
| `delta` | Incremental text, optional `messageId` |
| `tool` | A `ChatToolPart` with optional `messageId` |
| `plan` | Plan state snapshot (`mode`, `executing`, `completed`, `total`, `todos`) |
| `state` | Lifecycle state event (`agent_start`, `turn_start`, `message_start`, etc.) |
| `queue` | Steering and follow-up queue summaries |
| `thinking` | Thinking text from reasoning models |
| `compaction` | Session compaction lifecycle (start/end with reason, abort, retry status) |
| `retry` | Retry lifecycle (start/end with attempt, delay, error) |
| `done` | Final event with the complete `ChatMessage`, `sessionFile`, `sessionId` |
| `error` | Error message, optional `runId` |

### Request and response types (chat-protocol.ts)

- **`ChatRequest`** -- Client-to-server message payload: `message`, `model` (string key or `{provider, id, thinkingLevel}`), `mode` (agent/plan/harness), `planAction`, `streamingBehavior`, session metadata.
- **`ChatSettingsResponse`** -- Returned by `GET /api/chat/settings`: effective settings, project-local overrides, diagnostics, and an `updateImpact` flag indicating whether a new session or resource reload is needed.
- **`ChatModelsResponse`** -- Returned by `GET /api/chat/models`: array of `ChatModelInfo` objects with provider, model id, capabilities (reasoning, input modalities), context window, and availability status.
- **`ChatResourcesResponse`** -- Returned by `GET /api/chat/resources`: arrays of resource info for packages, skills, prompts, extensions, themes, and agent files, plus diagnostics.

### Settings model (chat-protocol.ts)

`ChatPiSettings` covers all Pi configuration: compaction, default model/provider/thinking level, skill commands, enabled models (string patterns), extensions, packages, prompts, retry, skills, themes, transport, and delivery modes (steering/follow-up). `ChatPiSettingsUpdate` mirrors this with partial fields.

### Zod schemas (chat-protocol.zod.ts)

Every protocol type has a corresponding Zod schema. Generated OpenAPI metadata (via `@asteasolutions/zod-to-openapi`) annotates each schema with descriptions. Key schemas include:

- `ChatRequestSchema` -- validates the POST body to `/api/chat`
- `ChatStreamEventSchema` -- union of all 14 event schemas
- `ChatModelSelectionSchema` -- union of string key or `{provider, id, thinkingLevel}` object
- `ChatPiSettingsSchema` -- full settings object with compaction, retry, packages
- `ChatMessagePartSchema` -- union of text, error, and tool parts
- `WorkspaceTreeNodeSchema` -- recursive lazy schema for file-tree nodes

### Model patterns (model-patterns.ts)

Glob-based model inclusion logic. `isModelPatternEnabled` checks whether a model (identified by id, modelId, name, key, or `provider/modelId` combination) matches a list of patterns. Supports `*` and `?` glob characters and thinking-level stripping (e.g., `gemini-3.5:high` matches `gemini-3.5` without the suffix).

### Provider catalog (provider-catalog.ts)

Defines 16 known provider credential entries including `google` (Gemini), `openai`, `openai-chat-completions`, `anthropic`, `amazon-bedrock`, `google-vertex`, `mistral`, `groq`, `openrouter`, `ollama`, `daytona`, `github-copilot` (OAuth), and `vercel-ai-gateway`. Each entry has an `id`, `name`, `envVarName`, and optional `authType`. The module also exports:

- `INFRA_PROVIDER_IDS` -- providers like `daytona` and OCC companions that are not LLM providers.
- `LLM_PROVIDER_ENV_SCRUB_IDS` -- provider IDs whose env vars are scrubbed on Vercel deployments.
- `CREDENTIAL_UI_PROVIDERS` -- providers shown in the Settings UI credential form.
- `PROVIDER_ENV_SCRUB_VAR_NAMES` -- full list of env var names scrubbed on Vercel.

### OpenUI prompt (openui-prompt.ts, openui-signatures.ts)

`buildOpenUIPrompt(mode)` assembles a complete OpenUI Lang prompt with preamble, base rules, mode-specific rules (plan vs agent), examples, and component signatures. The signatures in `openui-signatures.ts` are auto-generated and should be regenerated with `pnpm generate:openui-signatures` when components change.

## Integration points

- **Chat API route** (`apps/web/src/routes/api/chat.ts`) imports types for request parsing and response serialization.
- **Chat client** (`apps/web/src/lib/pi/chat-client.ts`) consumes NDJSON events typed as `ChatStreamEvent`.
- **Browser chat UI** (hax-design) imports `ChatMessage`, `ChatToolPart`, `ChatModelInfo`, `ChatPiSettings` for rendering.
- **Settings dialog** uses `ChatSettingsResponse`, `ChatProviderInfo`, `ChatPiSettingsUpdate` for state management.
- **Server lib** (`apps/web/src/lib/pi/`) uses protocol types for session factory, settings bridge, model catalog, and provider management.

## Export map (from package.json)

```json
{
  ".": "./src/index.ts",
  "./chat-types": "./src/chat-types.ts",
  "./chat-protocol": "./src/chat-protocol.ts",
  "./chat-protocol.zod": "./src/chat-protocol.zod.ts",
  "./model-patterns": "./src/model-patterns.ts",
  "./provider-catalog": "./src/provider-catalog.ts",
  "./openui-prompt": "./src/openui-prompt.ts"
}
```

## Entry points for modification

| File | Purpose |
|---|---|
| `src/chat-types.ts` | Core `ChatMessage`, `ChatToolPart`, `ChatMessagePart` types |
| `src/chat-protocol.ts` | All API request/response/event types |
| `src/chat-protocol.zod.ts` | Zod schemas (add new schemas when adding types) |
| `src/model-patterns.ts` | Model matching logic (glob patterns, thinking level stripping) |
| `src/provider-catalog.ts` | Provider definitions (add new LLM providers here) |
| `src/openui-prompt.ts` | OpenUI prompt builder (mode-specific rules, examples) |
| `src/openui-signatures.ts` | (Generated) component signatures for OpenUI Lang |
| `src/__tests__/model-patterns.test.ts` | Tests for pattern matching |
| `src/__tests__/openui-prompt.test.ts` | Tests for prompt assembly |

## See also

- [Package overview](packages)
- [Primitives](primitives)
- [hax-design](packages--hax-design)
- [Architecture](overview--architecture)
- [Glossary](overview--glossary)
