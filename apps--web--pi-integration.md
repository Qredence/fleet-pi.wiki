# Pi integration

Active contributors: Zachary Bensalem

The Pi integration layer in `apps/web/src/lib/pi/` connects Fleet Pi to the underlying `@earendil-works/pi-coding-agent` engine. It manages the lifecycle of agent sessions, creates dependency-injected session services, dynamically configures LLM models, enforces plan mode restrictions, and handles transcript persistence using JSONL files, Postgres projections, and the hosted `UserPiDurable` Durable Object path.

## Purpose

This subsystem adapts the Pi coding agent for multi-tenant web execution. It provides robust runtime caching, isolates project settings between users, sanitizes environment variables, guards against session creation cascading failures via a circuit breaker, and binds workspace-specific extensions for search, execution, and memory.

## Directory and Layout

The integration modules are arranged under `apps/web/src/lib/pi/`:

```text
apps/web/src/lib/pi/
├── handle-chat-turn.ts       # Orchestrates chat turn streaming and event loops
├── server-runtime.ts         # Runtime cache, lifecycle tracking, and factory calls
├── server-sessions.ts        # SessionManager wrapper, hydration, JSONL validation
├── server-shared.ts          # Session directories, diagnostics, and event encoding
├── server-chat-stream.ts     # Translates Pi engine events to ChatStreamEvents
├── circuit-breaker.ts        # Opossum circuit breaker for session instantiation
├── plan-mode.ts              # Plan mode logic, tool allowlists, and prompt injection
├── plan-state.ts             # Plan data model, decision tracking, and completion checks
├── workspace-resource-catalog.ts # Catalogs skills, prompts, and extensions
├── runtime/                  # Subsystem services and settings bridge
│   ├── session-factory.ts    # Service factory, bootstrap locks, extension wiring
│   ├── model-catalog.ts      # Model selection, resolution, and thinking levels
│   ├── default-chat-model.ts # Server default model selection and fallbacks
│   ├── active-sessions.ts    # In-memory tracking of active session runtimes
│   ├── isolated-project-settings.ts # In-memory SettingsManager for deployed isolates
│   └── custom-provider-registry.ts  # Native and OCC provider bridges
└── durable/                  # Hosted Durable Object runtime (Cloudflare only)
    ├── hosted-harness.ts     # Pi Durable harness: models, tools, conversation ops
    ├── hosted-sandbox-env.ts # Hosted sandbox port contract and execution env
    ├── hosted-sandbox.ts     # Daytona-backed hosted sandbox implementation
    ├── hosted-agent-turn.ts  # Worker-to-Durable Object turn proxy
    ├── hosted-tool-registry.ts # Tool registry and plan/workspace path policy
    └── user-pi-durable.ts    # The UserPiDurable Durable Object class
```

## Session Services and Factory

Before an agent session can execute, `createSessionServices` (`apps/web/src/lib/pi/runtime/session-factory.ts`) instantiates the core dependency container:

1. **Environment Scrubbing**: When running on deployed surfaces (`isDeployedChatRuntimeSurface()`), `captureAndScrubNeonAiGatewayEnv` caches platform Gateway credentials in memory and deletes org-level model API keys (`PROVIDER_ENV_SCRUB_VAR_NAMES`, e.g. `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GEMINI_API_KEY`) from `process.env`. This prevents agent bash tools or extensions from inspecting server keys.
2. **Workspace Bootstrapping**: `bootstrapAgentWorkspace` checks and seeds the `agent-workspace/` directory structure without overwriting existing user documents. An in-memory bootstrap cache with exponential backoff ensures this check runs once per project root rather than on every turn.
3. **Settings Isolation**: Deployed environments cannot write to `.pi/settings.json`. Instead, `usesDatabaseBackedProjectSettings()` swaps in `createIsolatedProjectSettings()`, which loads user configuration from Neon Postgres (`pi_user_settings`) into an in-memory manager.
4. **Extension Injection**: Injects built-in Fleet Pi inline extensions (`buildFleetPiInlineExtensions`) covering workspace indexing, workspace writing, resource installation, and web fetching, along with `createPlanModeExtension()`. It explicitly removes the stock Daytona extension (`excludeStockDaytonaPiExtension`), replacing it with Fleet Pi's custom adapter.

## Runtime Lifecycle and Caching

Active runtimes are managed by `apps/web/src/lib/pi/server-runtime.ts`.

```mermaid
graph TD
    Request[Chat Turn Request] --> CheckCache{Runtime in Cache?}
    CheckCache -->|Hit & Reusable| Reuse[tryReuseRuntime]
    CheckCache -->|Miss or Expired| ResolveServices[createSessionServices]
    
    ResolveServices --> SessionMgr[createSessionManager: JSONL]
    SessionMgr --> Breaker[Session Circuit Breaker: opossum]
    Breaker --> Factory[createAgentSessionRuntime Factory]
    Factory --> Extensions[Attach Extensions & Plan Mode]
    Extensions --> Track[trackRuntime: Cache in Active Records]
    
    Reuse --> RunTurn[handleChatTurn Execution]
    Track --> RunTurn
    
    RunTurn --> Retain[retainPiRuntime: Clear Timer]
    RunTurn --> Stream[Stream NDJSON Events]
    Stream --> Release[Release: scheduleRuntimeDisposal]
    Release --> TTLTimer[TTL Timer: 600s]
    TTLTimer --> Evict[disposeRuntimeRecord: runtime.dispose]
```

### Runtime Cache Policies

- **Bounded Capacity**: The runtime cache is limited to `MAX_CONCURRENT_RUNTIMES = 50` instances to prevent memory exhaustion on long-running worker processes.
- **Time-to-Live (TTL)**: Default TTL is `DEFAULT_RUNTIME_TTL_MS = 600_000` (10 minutes), configurable via `FLEET_PI_RUNTIME_TTL_MS`.
- **Retention Guard**: `retainPiRuntime` clears any pending disposal timer while a turn is actively processing. Once the turn generator completes, it schedules deferred disposal via `scheduleRuntimeDisposal`.
- **Disposal**: When a runtime expires, is evicted, or is aborted, `disposeRuntimeRecord` cleans up active session records, plan mode sessions, releases Daytona sandbox leases, and calls `runtime.dispose()`.

### Circuit Breaker Protection

Session creation is guarded by an `opossum` circuit breaker (`apps/web/src/lib/pi/circuit-breaker.ts`). 

Configuration:
- `errorThresholdPercentage`: 50%
- `resetTimeout`: 30,000 ms (30 seconds)
- `volumeThreshold`: 5 requests
- `timeout`: 30,000 ms
- `name`: `"session-creation-api"`

*Note*: The circuit breaker instance is created lazily inside `getSessionCircuitBreaker()` on first use. Opossum starts internal statistics timers upon instantiation, which Cloudflare Workers explicitly disallow during global module initialization.

## `SessionManager` and JSONL Layout

Transcript management for local sessions relies on Pi's `SessionManager` (`apps/web/src/lib/pi/server-sessions.ts`):

- **Transcript Location**: Sessions write newline-delimited JSON entries to `.fleet/sessions/` (or `/tmp/.fleet/sessions/<userId>/` on deployed isolates).
- **Safe Path Enforcement**: When a client requests a session by `sessionFile`, `isUsableSessionFile` resolves canonical real paths with `safeRealpath` and verifies that the file resides strictly within the session directory.
- **Fail-Open Reset**: If a session file is corrupted, points outside the allowed directory, or is missing on disk, Fleet Pi never crashes or returns an error. Instead, it resets cleanly by calling `SessionManager.create` to start a fresh session, emitting `sessionReset: true` on the `start` stream frame.
- **Database Mirror Recovery**: If an isolate cold-starts and loses an ephemeral `/tmp/` session file, `recoverOwnedSessionFile` fetches the serialized transcript from the Neon Postgres mirror table `pi_sessions` and restores the file locally before hydration.
- **Session Labels**: Listing sessions passes every `firstMessage` through `normalizeSessionLabel` from `packages/pi-protocol/src/session-label.ts`, which trims whitespace and collapses an exact doubled half-string (`"abcabc"` becomes `"abc"`). The same helper is exported as `@workspace/pi-protocol/session-label` and reused by the UI helpers in `packages/hax-design/src/lib/pi/chat-helpers.ts`.

## Hosted Durable Runtime Modules

When the request runs on Cloudflare against a `durable:` session, `postChatHandler` forwards to `streamHostedAgentTurn` (`apps/web/src/lib/pi/durable/hosted-agent-turn.ts`) instead of the local runtime above. The supporting modules live in `apps/web/src/lib/pi/durable/`:

| Module | Purpose |
| --- | --- |
| `apps/web/src/lib/pi/durable/hosted-harness.ts` | Opens the Pi Durable harness with the hosted model set, tool registry, and conversation operations (run, fork, list, read). |
| `apps/web/src/lib/pi/durable/hosted-sandbox-env.ts` | Declares the `HostedSandboxPort` contract and builds the execution environment handed to the harness. |
| `apps/web/src/lib/pi/durable/hosted-sandbox.ts` | Daytona-backed implementation of the hosted sandbox port (path resolution, upload, download, command execution). |
| `apps/web/src/lib/pi/durable/hosted-agent-turn.ts` | Worker-side proxy that resolves the model and sandbox, then posts to the user's Durable Object. |

## Model Selection and Configuration

Fleet Pi decouples model selection from hard-coded defaults:

1. **Resolution Priority**:
   - Explicit user selection sent in request (`ChatModelSelection`).
   - Restorable model previously persisted in the session's JSONL header (`sessionHasRestorableModel`).
   - Server-wide default configured in user settings (`resolveServerDefaultChatModel`).
2. **Provider Bridging**:
   - Supports native providers (Anthropic, OpenAI, Google, Groq, Mistral, xAI).
   - Custom provider prefixing (`custom+<slug>`) and OpenAI Chat Completions instances (`openai-chat-completions+<slug>`).
   - Platform Neon AI Gateway for zero-configuration defaults when BYOK keys are absent.
3. **Thinking Levels**: Configures reasoning effort (`none`, `low`, `medium`, `high`, `xhigh`) for compatible models (e.g. Claude 3.7 Sonnet, OpenAI o1/o3).

## Plan Mode Extension

When a chat turn runs in `"plan"` mode (`apps/web/src/lib/pi/plan-mode.ts`):

- **Read-Only Constraints**: Mutating tools (`write_file`, `replace_string_in_file`, subagent delegation) are stripped from the active session.
- **Command Policy**: Shell execution is restricted to a strictly vetted read-only allowlist (`apps/web/src/lib/pi/command-policy.ts`), blocking write operations or arbitrary shell modifications.
- **Plan Extraction**: Assistant responses are parsed for markdown task lists (`- [ ]`, `- [x]`). State changes emit structured `plan` events.
- **Decision Interception**: When a plan is formulated, the agent invokes the plan decision mechanism, presenting interactive choices (Execute, Refine, Stay) that pause the turn until answered via `/api/chat/question`.

## Key Abstractions

| Abstraction | Path | Purpose |
| --- | --- | --- |
| `createSessionServices` | `apps/web/src/lib/pi/runtime/session-factory.ts` | Builds Pi service container with settings, extensions, and scrubbed environment. |
| `createPiRuntime` | `apps/web/src/lib/pi/server-runtime.ts` | Resolves models, initializes SessionManager, applies circuit breaker, and yields live runtime. |
| `retainPiRuntime` | `apps/web/src/lib/pi/server-runtime.ts` | Manages reference counting and TTL timers for cached runtimes. |
| `SessionManager` | `@earendil-works/pi-coding-agent` | Core Pi class responsible for writing and reading JSONL conversation transcripts. |
| `applyPlanMode` | `apps/web/src/lib/pi/plan-mode.ts` | Reconfigures tools and hooks when switching between Agent, Plan, and Harness modes. |

## Key Source Files

| File | Purpose |
| --- | --- |
| `apps/web/src/lib/pi/server-runtime.ts` | Central lifecycle orchestrator and in-memory runtime cache. |
| `apps/web/src/lib/pi/runtime/session-factory.ts` | Configures dependencies, extension factories, and settings managers. |
| `apps/web/src/lib/pi/server-sessions.ts` | Session file resolution, path verification, and hydration. |
| `apps/web/src/lib/pi/circuit-breaker.ts` | Opossum breaker configuration guarding session creation. |
| `apps/web/src/lib/pi/plan-mode.ts` | Plan mode tool allowlists, read-only policies, and interactive decisions. |

## Entry Points for Modification

- **Adding a Built-in Pi Extension**: Register the extension factory inside `buildFleetPiInlineExtensions` in `apps/web/src/lib/pi/runtime/fleet-pi-core-extensions.ts`.
- **Adjusting Cache TTL or Sizing**: Modify `DEFAULT_RUNTIME_TTL_MS` or `MAX_CONCURRENT_RUNTIMES` in `apps/web/src/lib/pi/server-runtime.ts`.
- **Updating Allowed Shell Commands in Plan Mode**: Edit the allowlist rules in `apps/web/src/lib/pi/command-policy.ts`.

## Related Links

- [Web app](apps--web)
- [Chat API](apps--web--chat-api)
- [Durable hosting](apps--web--durable-hosting)
- [Chat runtime system](systems--chat-runtime)
- [Modes and plan mode](features--modes-and-plan-mode)
- [Session persistence system](systems--session-persistence)
