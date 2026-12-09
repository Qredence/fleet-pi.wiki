# Sandboxing

Active contributors: Zachary Bensalem

Fleet Pi runs Pi tools either on the host or inside a per-user Daytona sandbox. This page covers how a sandbox is resolved, provisioned, prepared, and handed to tools, and what happens when the user has no key.

## Purpose

The agent needs a filesystem and a shell. On a shared hosted deploy neither can be the Worker's own filesystem, so each authenticated user gets an isolated Daytona sandbox with a durable volume mounted at `/home/daytona/agent-workspace`. Locally, Daytona is optional and tools run against the host checkout.

Three constraints shape the design:

1. On Cloudflare, only the user's own Daytona key can back their sandbox.
2. A chat stream must never block on cold sandbox creation.
3. When no sandbox exists, the product degrades to a real workspace rather than failing.

## Directory layout

```text
apps/web/src/lib/daytona/
├── resolve-user-sandbox-context.ts  one call: sandbox, root, FS, release
├── user-sandbox.ts                  provisioning, cache, recreate, release
├── client.ts                        Daytona SDK wrapper
├── sandbox-prepare.ts               volume layout, seed, migration, auth.json
├── resolve-ready-sandbox.ts         cache or warm-up with timeout
├── sandbox-operations.ts            read/write/edit/bash/grep/find/ls adapters
├── sandbox-provider-secrets.ts      plaintext injection for non-Secrets providers
├── secret-hosts.ts                  HTTPS allowlists for Secrets egress
├── sync-daytona-secrets.ts          org Secret upsert and mount map
├── refresh-sandbox-credentials.ts   push credential changes into a live sandbox
├── harness-settings.ts              persist activated resource paths
├── harness-write-target.ts          host vs sandbox write resolution
├── tool-context.ts                  session -> userId registry
├── snapshot-config.ts               latest fleet-pi-v* snapshot
└── resource-cache-path.ts           temp skill cache -> volume path
```

Adapter and routes: `.pi/extensions/daytona-sandbox.ts`, `apps/web/src/routes/api/sandbox/settings.ts`, `apps/web/src/routes/api/sandbox/preview.ts`, `apps/web/src/routes/api/webhooks/daytona.ts`.

## Key abstractions

| Abstraction | Location | Behavior |
| --- | --- | --- |
| `resolveUserSandboxContext({ userId, userEmail?, apiKey, surface })` | `resolve-user-sandbox-context.ts` | Returns `{ workspaceRoot, sandbox, handle, workspaceFS, release }`; `surface` is `"chat"` or `"workspace"` |
| `getUserSandbox(config)` | `user-sandbox.ts` | Deduplicates concurrent requests per user, reuses a healthy cached sandbox, otherwise provisions |
| `isDaytonaEnabled(userId, clientApiKey?)` | same | True with a user id and any resolved key; without an explicit key it falls back to `DAYTONA_API_KEY` only when org keys are allowed |
| `getVolumeName(userId)` | same | `fleet-pi-ws-{userId}` |
| `getSandboxName(userId)` | same | `fleet-pi-user-{userId}` |
| `releaseUserSandbox(userId)` | same | Stops the sandbox and drops the cache entry |
| `recreateUserSandboxForSecrets(config)` | same | Deletes and recreates the sandbox with the same volume so Secrets remount |
| `resolveReadySandbox(userId)` | `resolve-ready-sandbox.ts` | `ready` / `warming` / `missing`; waits at most `SANDBOX_WARMUP_TIMEOUT_MS` (15 s) |
| `createSandboxOperations(sandbox, boundRoot)` | `sandbox-operations.ts` | Pi `ToolOperations` with every path guarded against the volume root |
| `resolveHarnessWriteTarget({ cwd, sessionId, sessionFile })` | `harness-write-target.ts` | `sandbox` / `host` / `unavailable` |
| `SANDBOX_WORKSPACE_ROOT` | `sandbox-prepare.ts` | `/home/daytona/agent-workspace` |
| `LEGACY_SANDBOX_ROOT` | same | `/home/daytona/fleet-pi`, deleted on prepare unless it is a mountpoint |

## How it works

### Provisioning

```mermaid
sequenceDiagram
    participant Route as "/api/chat"
    participant Runtime as server-runtime
    participant Ctx as resolveUserSandboxContext
    participant Sandbox as user-sandbox
    participant Daytona
    participant Volume as "fleet-pi-ws-{userId}"
    Route->>Runtime: authenticated userId
    Runtime->>Runtime: resolveDaytonaRuntimeApiKey(userId)
    alt cached sandbox
        Runtime->>Runtime: attach cached FS, no await
    else no cache
        Runtime->>Ctx: background warm-up (surface "chat")
        Ctx->>Sandbox: getUserSandbox
        Sandbox->>Volume: getOrCreateVolume
        Sandbox->>Daytona: syncDaytonaSecrets + findLatestSnapshot
        Sandbox->>Daytona: createUserSandboxInstance or reuseOrRecreate
        Sandbox->>Sandbox: prepareSandboxLayout (seed, migrate, sweep)
    end
```

`getUserSandbox` keeps three maps: cached handles, in-flight requests, and last-touch timestamps. A second call for the same user joins the in-flight promise rather than starting a second sandbox. Cached handles are health-checked with a 30-second TTL before reuse, and the local cache evicts after 15 minutes idle or 32 entries.

`provisionUserSandbox` refuses to run on Cloudflare without a key (`DaytonaCredentialRequiredError`, 403). It then loads the user's configured provider secrets, calls `syncDaytonaSecrets`, and builds a plaintext credential set for providers that cannot use Secrets. `assertCloudflareSecretsMount` throws when a Secrets-eligible provider has a configured key but no mounted placeholder, so a hosted deploy never silently writes plaintext keys into a sandbox.

`reuseOrRecreate` keeps the volume and recreates the sandbox when any of these hold: the only mount is not `/home/daytona/agent-workspace`, the mounted volume id differs, the Secrets fingerprint changed, or the sandbox state is `error`. A sandbox in `stopped` or `archived` is started instead. Sandboxes whose labels do not say `managedBy: fleet-pi` with a matching `userId` are refused.

Snapshots are optional: `findLatestSnapshot` picks the newest active `fleet-pi-v*` snapshot and the client falls back to `node:22-bookworm` when none exists.

### Prepare

`prepareSandboxLayout` runs one shell script built by `buildPrepareSandboxCommand`:

| Step | Effect |
| --- | --- |
| `ensureGitInstalledCommand` | Installs or verifies `git` in the image |
| `removeLegacySandboxRootsCommand` | Deletes `/home/daytona/fleet-pi` only when it is not a mountpoint |
| `migrateLegacyWorkspaceVolumeCommand` | Flattens a nested `agent-workspace/` and quarantines foreign root entries to `.fleet-pi-quarantine/` |
| `migrateLegacySkillsCommand` | Moves `skills/<name>/` to `pi/skills/<name>/` or quarantines the duplicate |
| `ensureAgentWorkspaceSeedCommand` | Applies the seed template; see [Workspace store and seeding](systems--workspace-store-and-seeding) |
| `sweepScratchCommand` | Deletes `scratch/` files older than seven days, keeping `.gitkeep` |
| `piDirs` | Ensures `pi/packages`, `pi/extensions/{staged,enabled}`, `pi/skills`, `pi/prompts` |

Provider credentials are written separately: `ensureUserCredentials` uploads `/home/daytona/.pi/agent/auth.json` and is skipped when the `{sandboxId}:{fingerprint}` pair is unchanged.

### Secrets versus plaintext

`secret-hosts.ts` defines the static host allowlist per provider (`api.openai.com`, `api.anthropic.com`, `generativelanguage.googleapis.com`, `api.mistral.ai`, `api.groq.com`, `openrouter.ai`, `ai-gateway.vercel.sh`) and derives OpenAI Chat Completions hosts from the configured base URL. It excludes OAuth, ADC, signing-key, and config-only providers entirely.

`syncDaytonaSecrets` upserts each eligible key into the user's Daytona organization as `fleet_pi_<providerId>` with those hosts, and returns an env-var-name to secret-name map for `createSandbox({ secrets })`. The sandbox sees `dtn_secret_*` placeholders and Daytona substitutes the real value on egress. When the Secrets API answers with an access or permission error, the result degrades to `mode: "plaintext-fallback"` instead of failing the provision.

`refreshSandboxProviderCredentials` pushes later changes into a live sandbox. A changed Secrets fingerprint, or a Secrets-eligible key that was never mounted, recreates the sandbox so placeholders remount; otherwise it rewrites `auth.json`.

### Resolving a ready sandbox without blocking

`resolveReadySandbox` implements the "never block the stream" rule at the tool boundary:

```mermaid
graph LR
    Ask["Tool needs a sandbox"] --> Cache{"getCachedUserSandbox"}
    Cache -->|hit| Ready["status ready"]
    Cache -->|miss| InFlight{"getInFlightUserSandbox"}
    InFlight -->|exists| Wait["settleHandle, 15 s"]
    InFlight -->|none| Key["resolveDaytonaRuntimeApiKey"]
    Key -->|none| Missing["status missing"]
    Key -->|present| Start["start warm-up"]
    Start --> Wait
    Wait -->|resolved| Ready
    Wait -->|timeout| Warming["status warming"]
```

`server-runtime.ts` applies the same idea earlier: a cached sandbox is attached to the request context synchronously, otherwise `resolveUserSandboxContext` runs as a background promise whose rejection is logged and swallowed, so a failed volume mount cannot crash the process.

### Tool binding

`.pi/extensions/daytona-sandbox.ts` registers `bash`, `read`, `write`, `edit`, `ls`, `find`, `grep`, `daytona_get_status`, and `preview_url`. On `session_start` it reads `resolveDaytonaToolUser(sessionId, sessionFile)` from `tool-context.ts`; when a user is tracked, the session is marked Daytona-expected and the extension attaches only a sandbox that was already warmed by a gated server path. It deliberately does not call `getUserSandbox` itself, which would bypass the BYOK check.

When a session expects Daytona and no sandbox attaches, tools fail closed with `SANDBOX_UNAVAILABLE_MESSAGE` instead of running on the host. `applySandboxCwdToPrompt` points the structured `<cwd>` section at `/home/daytona/agent-workspace (Daytona sandbox <id>)`.

Every path through `sandbox-operations.ts` goes through `guardPath`, which maps a disposable resource-cache path onto the volume (`resource-cache-path.ts`) and then asserts the result stays under the bound root. `assertPathWithinWorkspaceBound` throws on traversal.

### Workspace and preview surfaces

`resolveUserSandboxContext({ surface: "workspace" })` gives the panel the same volume through `createSandboxWorkspaceFS`, so tree and file reads see exactly what tools write. `GET /api/sandbox/preview?port=3000` needs an authenticated user, a resolved key, a valid port, and a cached sandbox; it returns `{ url, token, port }` with a 404 when no sandbox is active. `GET /api/sandbox/settings` reports `daytonaApiKeyConfigured`, `sandboxReady`, and `volumeName`, and on local installs also issues a CSRF token for the write path. `POST` is rejected on Cloudflare and validated by CSRF locally.

`apps/web/src/routes/api/webhooks/daytona.ts` verifies an HMAC-SHA256 signature over the raw body, and on a `sandbox.error` event for a `fleet-pi-user-*` name clears that user's cache entry. Without `DAYTONA_WEBHOOK_SECRET` it returns 503 on Cloudflare and ignores side effects locally.

### Graceful degradation and the CLI caveat

Without a key, `isDaytonaEnabled` is false. On a hosted deploy the workspace falls back to the Durable Object store, and `WORKSPACE_FREE_EXTENSIONS` plus `createFleetPiCoreExtension` strip filesystem tools and inject a no-tools prompt section, so the model is told to ask for a Daytona key instead of calling tools that would fail. Locally, tools run on the host checkout.

Stock `npm:@daytona/pi` creates per-session sandboxes and clones the full repository, and it registers the same tool names as the Fleet adapter. The web loader filters it out with `excludeStockDaytonaPiExtension`, but the Pi CLI does not apply that filter, so a global `npm:@daytona/pi` package makes `pi` exit with tool-conflict errors inside this repo. Keep that package out of `~/.pi/agent/settings.json` while working here.

## Integration points

- Chat: `apps/web/src/lib/pi/server-runtime.ts` owns eager warm-up and cached attachment.
- Workspace: `apps/web/src/lib/workspace/workspace-context.ts` and `apps/web/src/lib/workspace/server.ts`.
- Hosted agent: `apps/web/src/lib/pi/durable/durable-sandbox-port.ts` opens a port from a client-supplied sandbox connection, and `apps/web/src/lib/pi/durable/durable-sandbox.ts` reads status for Settings.
- Writes from init-only extensions: `installHarnessWriteResolver` in `harness-write-target.ts` is registered from `apps/web/src/lib/pi/runtime/session-factory.ts`.
- Credentials: `apps/web/src/lib/pi/runtime/user-provider-secrets.ts` resolves the key; `apps/web/src/lib/db/user-providers.ts` stores it encrypted.

## Entry points for modification

- Changing the workspace path: `SANDBOX_WORKSPACE_ROOT` and `USER_VOLUME_ROOT` (`apps/web/src/lib/pi/mutation-tier.ts`) must change together, plus the migration in `sandbox-prepare.ts`.
- Adding a Secrets-eligible provider: add hosts to `DAYTONA_SECRET_HOSTS` and, if it must never use Secrets, to `DAYTONA_SECRETS_EXCLUDED_PROVIDER_IDS`.
- Adjusting warm-up behavior: `SANDBOX_WARMUP_TIMEOUT_MS` and the three status values in `resolve-ready-sandbox.ts`.
- Changing reuse rules: `reuseOrRecreate` and `shouldRecreateForSecretsState` are the only decision points.
- Adding a tool: extend `createSandboxOperations` and register the tool in `.pi/extensions/daytona-sandbox.ts`.

## Key source files

| File | Role |
| --- | --- |
| `apps/web/src/lib/daytona/resolve-user-sandbox-context.ts` | Single entry point for sandbox, root, FS, release |
| `apps/web/src/lib/daytona/user-sandbox.ts` | Provisioning, caching, reuse, recreate, release |
| `apps/web/src/lib/daytona/sandbox-prepare.ts` | Volume layout, seed, migration, credential injection |
| `apps/web/src/lib/daytona/resolve-ready-sandbox.ts` | Non-blocking readiness with timeout |
| `apps/web/src/lib/daytona/sandbox-operations.ts` | Guarded tool operations |
| `apps/web/src/lib/daytona/client.ts` | Daytona SDK wrapper |
| `apps/web/src/lib/daytona/secret-hosts.ts` | Secrets host allowlists and exclusions |
| `apps/web/src/lib/daytona/sync-daytona-secrets.ts` | Secret upsert and fallback mode |
| `apps/web/src/lib/daytona/sandbox-provider-secrets.ts` | Plaintext injection rules |
| `apps/web/src/lib/daytona/refresh-sandbox-credentials.ts` | Live credential refresh |
| `apps/web/src/lib/daytona/harness-write-target.ts` | Host, sandbox, or unavailable writes |
| `apps/web/src/lib/daytona/harness-settings.ts` | Persist activated resource paths |
| `apps/web/src/lib/daytona/tool-context.ts` | Session to user mapping |
| `apps/web/src/lib/daytona/snapshot-config.ts` | Latest snapshot selection |
| `apps/web/src/lib/daytona/resource-cache-path.ts` | Temp cache to volume path mapping |
| `.pi/extensions/daytona-sandbox.ts` | Tool registration and status/preview |
| `apps/web/src/lib/pi/exclude-stock-daytona-pi.ts` | Removes stock `@daytona/pi` from the web loader |
| `apps/web/src/routes/api/webhooks/daytona.ts` | Signed webhook handling |
| `apps/web/src/routes/api/sandbox/settings.ts` | Sandbox status and local key write |
| `apps/web/src/routes/api/sandbox/preview.ts` | Authenticated preview URL |

Related: [Workspace system](systems--workspace-system) · [Workspace store and seeding](systems--workspace-store-and-seeding) · [Auth and tenancy](systems--auth-and-tenancy) · [Extensions](systems--extensions) · [Security](security) · [Deployment](deployment) · [Durable agent runtime](systems--durable-agent-runtime)
