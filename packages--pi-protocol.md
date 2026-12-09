# pi-protocol

Active contributors: Zachary Bensalem

`packages/pi-protocol` is the browser-safe wire layer. It holds the chat request and stream types, the UI message shape the transcript renders, the Zod schemas that validate both directions, the provider catalog, model glob matching, and the OpenUI prompt builder. It has no React dependency: runtime dependencies are `zod` and `@openuidev/lang-core`, with `@asteasolutions/zod-to-openapi` as a dev dependency.

## Purpose

Every boundary in Fleet Pi speaks this package's vocabulary. Route handlers in `apps/web` parse bodies with the Zod schemas and emit `ChatStreamEvent` NDJSON lines; the browser reducer folds those events into `ChatMessage` parts; `packages/hax-design` types its component props with the same message, settings, and catalog shapes. Because server and UI import one module, a field rename is a compile error on both sides instead of a silent runtime mismatch.

## Directory layout

```
packages/pi-protocol/
├── package.json              # exports map; deps: zod, @openuidev/lang-core
└── src/
    ├── index.ts              # root barrel (no Zod)
    ├── chat-protocol.ts      # requests, responses, ChatStreamEvent
    ├── chat-types.ts         # ChatMessage / ChatMessagePart / ChatStatus
    ├── chat-protocol.zod.ts  # schema barrel
    ├── schemas/              # z, shared, settings, chat, catalog, misc
    ├── provider-catalog.ts   # provider ids, credential entries, custom/OCC ids
    ├── model-patterns.ts     # glob matching, thinking-level suffixes
    ├── openui-prompt.ts      # buildOpenUIPrompt(mode)
    ├── openui-signatures.ts  # @generated PromptSpec
    ├── hosted-resources.ts   # bundled hosted extension allowlist
    ├── session-label.ts      # normalizeSessionLabel
    └── __tests__/            # protocol, catalog, model-pattern, prompt tests
```

## Exports map

`packages/pi-protocol/package.json` exposes nine subpaths: `.` (`packages/pi-protocol/src/index.ts`), `./chat-protocol`, `./chat-types`, `./chat-protocol.zod`, `./provider-catalog`, `./model-patterns`, `./openui-prompt`, `./hosted-resources`, and `./session-label`, each mapping to the same-named file under `packages/pi-protocol/src/`. Only `.` is a barrel; the index re-exports `chat-types`, `chat-protocol`, `model-patterns`, `provider-catalog`, `buildOpenUIPrompt` with its `OpenUIPromptMode` type, and `normalizeSessionLabel`. The Zod module is deliberately **not** in the barrel: schemas are imported through `@workspace/pi-protocol/chat-protocol.zod`, so a consumer that only needs types does not pull in the whole schema graph.

## Key abstractions

| Abstraction | File | Role |
| --- | --- | --- |
| `ChatRequest` | `packages/pi-protocol/src/chat-protocol.ts` | `POST /api/chat` body: optional `sessionFile`/`sessionId`, `message`, `model`, `mode`, `planAction`, `streamingBehavior`, plus server-injected `userId`/`userEmail` |
| `ChatStreamEvent` | `packages/pi-protocol/src/chat-protocol.ts` | Discriminated union: 11 event types, 13 schema variants (see below) |
| `ChatMessage` / `ChatMessagePart` | `packages/pi-protocol/src/chat-types.ts` | UI message shape: `text`, `error`, or tool parts |
| `ChatPiSettings` / `ChatPiSettingsUpdate` | `packages/pi-protocol/src/chat-protocol.ts` | Full settings document and its partial update |
| `ChatModelInfo`, `ChatProviderInfo`, `ChatResourceInfo` | `packages/pi-protocol/src/chat-protocol.ts` | Catalog rows for models, providers, and Pi resources |
| `WorkspaceTreeNode` / `WorkspaceTreeResponse` / `WorkspaceFileResponse` | `packages/pi-protocol/src/chat-protocol.ts` | Workspace tree and file preview payloads |
| `PI_PROVIDER_CATALOG` | `packages/pi-protocol/src/provider-catalog.ts` | Credential entries with `id`, `name`, `envVarName`, optional `authType` |

### Stream events

`ChatStreamEvent` is discriminated on `type`, with `compaction` and `retry` further discriminated on `phase`, for 11 types and 13 schema variants.

| `type` | Payload |
| --- | --- |
| `start` | `id`, `runId`, `sessionId`, optional `sessionFile`, `sessionReset`, `diagnostics`, `workspace`, `thinkingLevel` |
| `delta`, `thinking`, `tool` | text or a `ChatToolPart`, optional `messageId` |
| `plan` | `mode`, `executing`, `completed`, `total`, optional `message`, `state` |
| `state` | `state: { name, message? }`, `name` one of seven lifecycle events from `agent_start` to `message_end` |
| `queue` | `steering`, `followUp` |
| `compaction`, `retry` | `start` frames carry the reason or attempt metadata; `end` frames carry `aborted`/`willRetry` or `success` |
| `done` | `runId`, `message`, `sessionId`, optional `sessionFile`, `sessionReset`, `stopReason` |
| `error` | `message`, optional `runId` |

`ChatWorkspaceStatus` rides on the first `start` frame: either `{ toolsAvailable: true }` or `{ toolsAvailable: false, reason }` where `reason` is `daytona_credential_required` or `daytona_sandbox_not_ready`. The UI uses it to choose between the chat surface and a "connect a Daytona key" message.

### Provider catalog

`provider-catalog.ts` is the single source of provider ids and separates four concerns.

1. **Settings catalog.** `PI_PROVIDER_CATALOG` holds 16 entries with an env var each, from `amazon-bedrock` and `openai` through `google`, `mistral`, `groq`, `openrouter`, `vercel-ai-gateway`, `github-copilot` (OAuth), and `ollama`. The four ids in `INFRA_PROVIDER_IDS` are configuration or sandbox settings rather than LLM credentials and are filtered out of the credential UI.
2. **Id allocation.** `OCC_INSTANCE_ID_PREFIX` is `openai-chat-completions+`, `CUSTOM_PROVIDER_ID_PREFIX` is `custom+`. `isOccProviderId`, `isCustomProviderId`, `toInstanceSlug`, `toOccInstanceId`, `toCustomProviderId`, and `allocateProviderId` implement the naming rules, including a 48-character slug cap and an empty-slug fallback.
3. **API families.** `PI_CUSTOM_PROVIDER_APIS` is `openai-completions`, `openai-responses`, `anthropic-messages`, `google-genai`, declared as a keyed record so adding a union member without registering it fails to compile.
4. **Scrubbing.** `KNOWN_PROVIDERS`, `LLM_PROVIDER_ENV_SCRUB_IDS`, `PI_LLM_RUNTIME_PROVIDER_IDS`, and `PROVIDER_ENV_SCRUB_VAR_NAMES` drive which org env vars are cleared on Cloudflare. The comment on `PI_LLM_RUNTIME_PROVIDER_IDS` names `@earendil-works/pi-ai` `env-api-keys.ts` as the sync source and notes that `packages/pi-protocol/src/__tests__/provider-catalog.test.ts` fails if the lists diverge.

### Model patterns

`model-patterns.ts` decides which of a provider's models the user has enabled.

- `isModelPatternEnabled(model, patterns)`: `undefined` allows everything, `[]` denies everything, otherwise at least one pattern must match.
- `modelMatchesPattern(model, pattern)`: case-insensitive; compares against `id`, `modelId`, `name`, `key`, and the `provider/modelId` and `provider/id` forms. Patterns with `*` or `?` are globs compiled to `RegExp` and cached up to 500 entries; everything else is exact.
- `stripThinkingLevel(pattern)` removes a trailing `:<level>` only when the suffix is one of `off`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max`, so `openai:gpt-4o` keeps its suffix. `hasGlobCharacters`, `escapeRegExp`, and `modelPattern(provider, modelId)` are the supporting helpers.

## How it works

### Zod mirrors the TypeScript types

Each domain type in `chat-protocol.ts` has a hand-written schema under `packages/pi-protocol/src/schemas/`: `packages/pi-protocol/src/schemas/shared.ts` holds the enum schemas, `packages/pi-protocol/src/schemas/settings.ts` the settings document and update, `packages/pi-protocol/src/schemas/chat.ts` requests, message parts, every stream event and session responses, `packages/pi-protocol/src/schemas/catalog.ts` models, providers, resources, workspace and commands, and `packages/pi-protocol/src/schemas/misc.ts` the two error and health envelopes. Schema names mirror the type names with a `Schema` suffix.

The schemas are not inferred from the types, which lets them carry stricter runtime constraints than the compile-time shape: `ChatProviderInfoSchema` caps `baseUrl` at 4096 characters and `modelIds` at 64 entries, and `ChatPiSettingsUpdateSchema` is `.strict()` so an unknown key fails validation rather than drifting silently. Three workspace schemas are annotated as `z.ZodType<WorkspaceTreeNode>` and friends, so a declared-type mismatch surfaces at compile time.

`chat-protocol.zod.ts` is the aggregation point. Its header explains an ordering dependency: `schemas/shared` runs `extendZodWithOpenApi(z)` on the shared instance before any other fragment module is evaluated, and the patched `z` helper is intentionally not re-exported.

```mermaid
graph TD
    Z["schemas/z.ts (zod + openapi extension)"]
    Z --> Shared["schemas/shared.ts"]
    Shared --> Settings["settings.ts"]
    Shared --> ChatS["chat.ts"]
    Shared --> Catalog["catalog.ts"]
    Shared --> Misc["misc.ts"]
    Settings --> Barrel["chat-protocol.zod.ts"]
    ChatS --> Barrel
    Catalog --> Barrel
    Misc --> Barrel
    Types["chat-protocol.ts types"] -.->|review and tests| ChatS
    Barrel --> Routes["apps/web route handlers and chat-client"]
    Barrel --> Gen["apps/web/scripts/generate-openapi.ts"]
    Gen --> SpecFile["apps/web/openapi.json"]
```

The pairing is review-enforced, not generated. `AGENTS.md` and `docs/wiki/how-to-contribute/patterns-and-conventions.md` require changing both sides and then running `pnpm generate:openapi`. Tests in `packages/pi-protocol/src/__tests__/` cover the places where drift is easiest: `catalog-openapi.test.ts` asserts OpenAPI metadata and command-schema parses, `workspace-file-schema.test.ts` asserts accepted and rejected `WorkspaceFileResponse` payloads, and `provider-catalog.test.ts` guards the scrub list against the Pi runtime list.

## OpenAPI generation

`apps/web/scripts/generate-openapi.ts` builds an `OpenAPIRegistry`, registers one path per chat endpoint with request and response schemas imported from `@workspace/pi-protocol/chat-protocol.zod`, and calls `new OpenApiGeneratorV31(registry.definitions).generateDocument({ openapi: "3.1.0", ... })`. It formats the JSON through the repo's `vp fmt` from the repo root, then writes `apps/web/openapi.json`.

`pnpm generate:openapi` writes the file; `pnpm generate:openapi -- --check` regenerates in memory, prints the first 60 differing lines, and exits non-zero. `.github/workflows/ci.yml` runs both that check and `pnpm generate:openui-signatures -- --check`, so a schema edit without a regenerated document fails CI. The chat stream endpoint documents its 200 response as `application/x-ndjson` with `ChatStreamEventSchema`, which is how the event union reaches the API reference.

## Remaining modules

`hosted-resources.ts` exports `BUNDLED_HOSTED_EXTENSIONS` (`hosted-sandbox`, `workspace-context`, `workspace-status`) and `selectHostedExtensions(requested)`, which splits requests into `enabled` and `unavailable` by path-free basename match, rejecting `..`; volume JavaScript is never evaluated. `session-label.ts` exports `normalizeSessionLabel(label)`, which trims and collapses an exact duplicated half (`"abcabc"` becomes `"abc"`).

## Integration points

| Consumer | Imports |
| --- | --- |
| `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts` | `ChatRequestSchema` |
| `apps/web/src/lib/pi/chat-fetch.ts`, `apps/web/src/lib/pi/chat-client.ts` | Stream, settings request, and settings response schemas |
| `apps/web/src/lib/pi/runtime/model-catalog.ts`, `apps/web/src/lib/pi/runtime/explicit-enabled-model-ids.ts`, `apps/web/src/lib/pi/runtime/chat-model-rematch.ts` | Pattern matching helpers |
| `apps/web/src/lib/daytona/*`, `apps/web/src/lib/db/*` | `PI_PROVIDER_CATALOG`, OCC prefix, id allocation |
| `apps/web/src/lib/pi/mode-context-prompts.ts` | `buildOpenUIPrompt` |
| `packages/hax-design` components | `ChatMessage`, settings and catalog types |

## Entry points for modification

- New wire field: add it to the TS type in `packages/pi-protocol/src/chat-protocol.ts`, add it to the matching schema under `packages/pi-protocol/src/schemas/`, run `pnpm generate:openapi`.
- New stream event: add the variant to `ChatStreamEvent`, add a `Chat*EventSchema`, extend the `ChatStreamEventSchema` union, update the reducer in `apps/web/src/lib/pi/chat-stream-state.ts`, and update the OpenAPI path description.
- New provider: add a `PI_PROVIDER_CATALOG` entry, decide whether it belongs in `INFRA_PROVIDER_IDS`, and add the id to `PI_LLM_RUNTIME_PROVIDER_IDS` plus its env var to `PROVIDER_ENV_SCRUB_VAR_NAMES` when Pi supports it.
- Model pattern change: `packages/pi-protocol/src/model-patterns.ts` and `packages/pi-protocol/src/__tests__/model-patterns.test.ts`.

## Key source files

| File | Contents |
| --- | --- |
| `packages/pi-protocol/src/chat-protocol.ts` | Requests, responses, settings, catalog, workspace, `ChatStreamEvent` |
| `packages/pi-protocol/src/chat-types.ts` | `ChatStatus`, `ChatMessageRole`, text/error/tool parts, `ChatMessage` |
| `packages/pi-protocol/src/chat-protocol.zod.ts` | Schema barrel with the extension-ordering note |
| `packages/pi-protocol/src/schemas/z.ts` | Zod instance with `extendZodWithOpenApi` applied |
| `packages/pi-protocol/src/schemas/chat.ts`, `settings.ts`, `catalog.ts` | Request/stream, settings, catalog schemas |
| `packages/pi-protocol/src/provider-catalog.ts` | Provider ids, slug allocation, scrub lists |
| `packages/pi-protocol/src/model-patterns.ts` | Glob matching and thinking-level stripping |
| `apps/web/scripts/generate-openapi.ts` | Registry definition and `--check` diff |

## Related pages

- [Packages index](packages) · [hax-design](packages--hax-design) · [OpenUI](packages--hax-design--openui)
- [Chat runtime](systems--chat-runtime) · [Session persistence](systems--session-persistence) · [Provider and model catalog](systems--provider-model-catalog) · [Chat endpoints](api--chat-endpoints)
