# pi-protocol

Active contributors: Zachary Bensalem

`@workspace/pi-protocol` is the browser-safe contract between the Fleet Pi server, the browser client, and the UI package. It contains chat wire types, runtime Zod schemas, provider identifiers, model-pattern matching, and the OpenUI prompt contract. It has no React dependency.

## Purpose

The package exists so three consumers agree on one shape:

- `apps/web/src/lib/pi/` produces and consumes chat events and settings.
- `packages/hax-design` renders messages, tool parts, and settings forms.
- The OpenAPI generator and tests validate the same schemas.

If a field appears on the wire, it is defined here first.

## Directory layout

```text
packages/pi-protocol/
├── package.json
└── src/
    ├── index.ts
    ├── chat-protocol.ts          # ChatRequest, modes, plan, settings, ChatStreamEvent
    ├── chat-protocol.zod.ts      # runtime schemas
    ├── chat-types.ts             # ChatMessage, ChatMessagePart, ChatToolPart
    ├── provider-catalog.ts       # provider ids, prefixes, catalog
    ├── model-patterns.ts         # glob and thinking-level matching
    ├── openui-prompt.ts          # buildOpenUIPrompt
    ├── openui-signatures.ts      # generated component signatures
    ├── hosted-resources.ts       # hosted resource types
    ├── session-label.ts          # normalizeSessionLabel
    ├── schemas/
    │   ├── catalog.ts
    │   ├── chat.ts
    │   ├── misc.ts
    │   ├── settings.ts
    │   ├── shared.ts
    │   └── z.ts
    └── __tests__/
```

## Export map

| Export | File | Contents |
| --- | --- | --- |
| `.` | `src/index.ts` | Re-exports chat types, chat protocol, model patterns, provider catalog, the OpenUI prompt, and `normalizeSessionLabel` |
| `./chat-types` | `src/chat-types.ts` | `ChatMessage`, `ChatMessagePart`, `ChatToolPart`, tool card payloads |
| `./chat-protocol` | `src/chat-protocol.ts` | `ChatMode`, `ChatRequest`, `ChatPlanState`, `ChatPiSettings`, `ChatStreamEvent`, `ChatWorkspaceStatus` |
| `./chat-protocol.zod` | `src/chat-protocol.zod.ts` | Zod schemas for requests, settings, providers, and stream frames |
| `./model-patterns` | `src/model-patterns.ts` | `isModelPatternEnabled`, `modelMatchesPattern`, `stripThinkingLevel` |
| `./provider-catalog` | `src/provider-catalog.ts` | Provider entries, infrastructure ids, OCC and custom-provider helpers |
| `./openui-prompt` | `src/openui-prompt.ts` | `buildOpenUIPrompt` and `OpenUIPromptMode` |
| `./hosted-resources` | `src/hosted-resources.ts` | Types for hosted extension and resource configuration |
| `./session-label` | `src/session-label.ts` | `normalizeSessionLabel` |

`./session-label` is also re-exported from the root entry, so `import { normalizeSessionLabel } from "@workspace/pi-protocol"` and `from "@workspace/pi-protocol/session-label"` both work.

## Key abstractions

| Type or function | File | Description |
| --- | --- | --- |
| `ChatMode` | `chat-protocol.ts` | `agent`, `plan`, or `harness` |
| `ChatRequest` | `chat-protocol.ts` | Turn body: message, session identifiers, model, mode, plan action, queue behavior |
| `ChatStreamEvent` | `chat-protocol.ts` | Discriminated union of NDJSON frames |
| `ChatMessage` / `ChatToolPart` | `chat-types.ts` | Persisted message and normalized tool part |
| `ChatPiSettings` | `chat-protocol.ts` | Pi settings exposed through the API |
| `ChatWorkspaceStatus` | `chat-protocol.ts` | Whether file/shell tools are available and why not |
| `PI_PROVIDER_CATALOG` | `provider-catalog.ts` | Credential surface shown in Settings |
| `PI_CUSTOM_PROVIDER_APIS` | `provider-catalog.ts` | Supported custom provider API families |
| `CUSTOM_PROVIDER_ID_PREFIX` | `provider-catalog.ts` | `custom+` prefix for user-added providers |
| `OCC_INSTANCE_ID_PREFIX` | `provider-catalog.ts` | `openai-chat-completions+` prefix for named instances |
| `isModelPatternEnabled` | `model-patterns.ts` | Enabled-model policy; `undefined` allows all, `[]` denies all |
| `buildOpenUIPrompt` | `openui-prompt.ts` | Mode-specific OpenUI instructions appended to the agent context |
| `normalizeSessionLabel` | `session-label.ts` | Trims a session label and collapses exact half-string duplication (`"abcabc"` becomes `"abc"`) |

### `normalizeSessionLabel`

`packages/pi-protocol/src/session-label.ts` exports one function:

```typescript
export function normalizeSessionLabel(label: string): string
```

It trims surrounding whitespace, returns the empty string unchanged, and collapses exact duplication: when `slice(0, half)` equals `slice(half)`, where `half` is `floor(length / 2)`, it returns the first half. In practice this fires on even-length labels such as `"abcabc"` to `"abc"`. An odd-length label whose two halves cannot match is returned trimmed. The function is pure, so it is safe on both the Worker and the browser.

## Protocol shape

```mermaid
classDiagram
    class ChatRequest {
      message
      sessionFile
      sessionId
      model
      mode
      planAction
      streamingBehavior
    }
    class ChatStreamEvent {
      type
      +start
      +delta
      +thinking
      +tool
      +plan
      +state
      +queue
      +compaction
      +retry
      +done
      +error
    }
    class ChatMessage {
      id
      role
      parts
    }
    class ChatToolPart {
      type
      toolCallId
      state
      input
      output
    }
    ChatStreamEvent --> ChatMessage : done
    ChatStreamEvent --> ChatToolPart : tool
```

`ChatStreamEvent` is the transport contract. `ChatMessage` is the persisted transcript contract. The server normalizes Pi events into the former and finalizes a `ChatMessage` for the `done` frame. See [Transcript and events](primitives--transcript-and-events).

## Provider identifiers

`provider-catalog.ts` distinguishes three families:

- **Native providers** with plain ids such as `openai`, `anthropic`, `google`, `amazon-bedrock`, `openrouter`, and `ollama`.
- **OpenAI Chat Completions.** The reserved default slot is `openai-chat-completions`; named instances use `openai-chat-completions+<slug>`. Its companion base-URL and model entries are infrastructure ids.
- **Custom providers.** Any user-added endpoint gets `custom+<slug>` and one of `openai-completions`, `openai-responses`, `anthropic-messages`, or `google-genai`.

`INFRA_PROVIDER_IDS` excludes sandbox and companion entries from the LLM credential UI. The catalog is intentionally a subset of Pi's full provider list.

## Zod schemas and OpenAPI

`chat-protocol.zod.ts` validates request bodies at the route boundary. The same schemas feed `apps/web/scripts/generate-openapi.ts`, which writes `apps/web/openapi.json`; `pnpm generate:docs` turns that into `docs/api.md`.

The rule is: change the TypeScript type and the Zod schema together, then update the OpenAPI generator if a route surface changed. Tests in `packages/pi-protocol/src/__tests__/` cover catalog shape, custom-provider ids, model patterns, OCC instances, OpenUI prompt construction, session-label normalization, and workspace file schemas. `.spec.ts` files moved into these `__tests__/` directories during the module consolidation, so new tests belong there too.

## OpenUI prompt

`packages/pi-protocol/src/openui-prompt.ts` builds the mode-specific generative-UI instructions from `openUIPromptSpec` in `packages/pi-protocol/src/openui-signatures.ts`. On the OpenUI lang 1.1 upgrade it replaced a single "Action Compositions" rule with an explicit `ACTION_RULES` block:

- One action is a bare step, for example `Button("Explain", @ToAssistant("Explain this chart"))` or `Button("Clear", @Set($searchQuery, ""))`.
- Several actions run in order inside `Action([...])`, for example `Button("Apply Filters", Action([@Set($searchQuery, ""), @ToAssistant("Applying search filters")]))`.
- Generated UI cannot call host tools. Buttons may change `$variables` or send a follow-up message only.
- `@OpenUrl` is unsupported; the host ignores link actions.

`buildOpenUIPrompt(mode)` combines `BASE_RULES` with `PLAN_RULES` for `plan` and with `ACTION_RULES` plus `AGENT_RULES` for the other modes, and supplies a status card example plus, outside plan mode, a single-action example and an interactive form example. The prompt sets `bindings: true`, `toolCalls: false`, and `editMode: false`.

## Integration points

- `apps/web/src/lib/pi/chat-runtime/handlers/post-chat.ts` parses `ChatRequestSchema`.
- `apps/web/src/lib/pi/server-chat-stream.ts` emits `ChatStreamEvent` values.
- Chat types for `hax-design` and the app come only from `@workspace/pi-protocol/chat-types`. The former re-export at `packages/hax-design/src/components/agent-elements/chat-types.ts` was deleted.
- `apps/web/src/lib/pi/server-sessions.ts` and `apps/web/src/lib/pi/use-chat-view.ts` call `normalizeSessionLabel`; `packages/hax-design/src/lib/pi/chat-helpers.ts` re-exports it through the `@workspace/hax-design/lib/pi/chat-helpers` subpath.
- `apps/web/src/lib/pi/mode-context-prompts.ts` calls `buildOpenUIPrompt` for plan execution and harness context.

## Entry points for modification

To add a stream event, update the union in `chat-protocol.ts`, add a Zod variant in `chat-protocol.zod.ts`, handle it in `apps/web/src/lib/pi/server-chat-stream.ts`, and add a reducer branch in `apps/web/src/lib/pi/chat-stream-state.ts`. To add a provider, update `provider-catalog.ts`, the runtime registration, and the Settings metadata. To change OpenUI syntax, update `openui-prompt.ts` and regenerate signatures with `pnpm generate:openui-signatures`.

## Tooling

`packages/pi-protocol/package.json` defines four Turbo tasks:

| Script | Command | Notes |
| --- | --- | --- |
| `lint` | `vp lint` | Oxlint, configured in the root `vite.config.ts` `lint` block |
| `format` | `vp fmt` | Oxfmt, configured in the root `vite.config.ts` `fmt` block |
| `typecheck` | `tsc --noEmit` | TypeScript `^7.0.2` |
| `test` | `vitest run` | Vitest `^4.1.11`, coverage via `@vitest/coverage-v8` |

There is no local ESLint or Prettier config in this package; `pnpm guard:no-eslint-prettier` fails CI if one reappears. Runtime dependencies are `@openuidev/lang-core` `^1.1.0` and `zod` `^4.6.7`. Dev dependencies add `@asteasolutions/zod-to-openapi`, `@types/node` `^22.19.0`, and the test tooling above.

## Key source files

| File | Purpose |
| --- | --- |
| `packages/pi-protocol/src/chat-protocol.ts` | Chat request, plan, settings, and stream types |
| `packages/pi-protocol/src/chat-protocol.zod.ts` | Runtime validation |
| `packages/pi-protocol/src/chat-types.ts` | Message and tool-part types |
| `packages/pi-protocol/src/provider-catalog.ts` | Provider ids and custom-provider helpers |
| `packages/pi-protocol/src/model-patterns.ts` | Model enablement matching |
| `packages/pi-protocol/src/openui-prompt.ts` | OpenUI prompt builder |
| `packages/pi-protocol/src/openui-signatures.ts` | Generated component signatures |
| `packages/pi-protocol/src/session-label.ts` | `normalizeSessionLabel` for session titles |

## Related pages

- [hax-design](hax-design/index.md)
- [Chat API](apps--web--chat-api)
- [Provider and model catalog](systems--provider-model-catalog)
- [Transcript and events](primitives--transcript-and-events)
- [Provider and model](primitives--provider-and-model)
