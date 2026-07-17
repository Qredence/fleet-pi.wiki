# Daytona sandbox

Daytona sandboxes provide per-user isolated containers for running Pi coding agents. Each user gets a named sandbox with a durable volume mounted at `/home/daytona/agent-workspace`, provider credentials injected as environment variables or Daytona org Secrets, and tool operations proxied through sandbox-aware adapters.

## Purpose

Give each user an isolated, reproducible compute environment where Pi can execute bash commands, read/write files, and run code -- without affecting the host system or other users' workspaces.

## Key source files

| File | Role |
|---|---|
| `apps/web/src/lib/daytona/client.ts` | Type-safe Daytona SDK wrapper (create, execute, upload, download) |
| `apps/web/src/lib/daytona/user-sandbox.ts` | Per-user sandbox provisioning, caching, health checks, and lifecycle |
| `apps/web/src/lib/daytona/sandbox-operations.ts` | Pi tool operation adapters mapped to sandbox file system and bash |
| `apps/web/src/lib/daytona/sandbox-prepare.ts` | Sandbox layout: sparse seed from git, legacy cleanup, credential sync |
| `apps/web/src/lib/daytona/resolve-user-sandbox-context.ts` | User sandbox context resolver for workspace reads |
| `apps/web/src/lib/daytona/sandbox-provider-secrets.ts` | Provider credential loading and plaintext credential building |
| `apps/web/src/lib/daytona/sync-daytona-secrets.ts` | Daytona org Secrets sync (upsert provider API keys as sandbox secrets) |
| `apps/web/src/lib/daytona/secret-hosts.ts` | Host allowlist resolution per provider for Daytona Secrets egress |
| `.pi/extensions/daytona-sandbox.ts` | Pi extension that registers sandbox-aware tool operations |

## Key abstractions

### `UserSandboxHandle`

The handle returned when a sandbox is provisioned or retrieved from cache:

```typescript
type UserSandboxHandle = {
  sandbox: Sandbox          // Daytona SDK Sandbox instance
  volumeId: string          // Durable volume ID
  volumeName: string        // Durable volume name
  sandboxId: string         // Sandbox ID
  userId: string            // Owning user
  daytonaSecretsFingerprint?: string  // Fingerprint of mounted Secrets
  daytonaSecretEnvVars: string[]      // Env var names from Secrets
}
```

### `SandboxProviderSecrets`

Credentials built for injection into the sandbox:

```typescript
type SandboxProviderSecrets = {
  envVars: Record<string, string>  // Environment variables (e.g. GEMINI_API_KEY)
  authJson: PiAuthFile             // Pi auth.json credentials
  fingerprint: string              // SHA-256 fingerprint for change detection
}
```

## How it works

### Per-user sandbox provisioning

Sandboxes are provisioned on demand through `getUserSandbox()`. The function:

1. **Checks cache**: If a sandbox handle exists for the user and is healthy, reuse it.
2. **Checks in-flight requests**: Deduplicates concurrent provisioning requests per user.
3. **Provisions new sandbox**: Creates a sandbox named `fleet-pi-user-{userId}` with:
   - A durable volume named `fleet-pi-ws-{userId}` mounted at `/home/daytona/agent-workspace`.
   - A snapshot from the latest `user-sandbox` snapshot if available.
   - Labels including `managedBy: fleet-pi`, `userId`, and `daytonaSecretsFp`.
   - Provider env vars and Secrets placeholders.
   - Auto-stop interval of 30 minutes.

Sandbox naming and volume naming follow consistent conventions:

- Sandbox name: `fleet-pi-user-{userId}`
- Volume name: `fleet-pi-ws-{userId}`
- Workspace mount: `/home/daytona/agent-workspace`

### Durable volume mounts

Each user gets a durable volume (`fleet-pi-ws-{userId}`). The volume persists across sandbox restarts and recreations. On first provision, the sandbox is prepared:

1. **Git sparse checkout**: Clones the repository sparsely with `--filter=blob:none --sparse`, then checks out only `agent-workspace/`.
2. **Non-clobber copy**: Copies `agent-workspace/` to the volume mount using `cp -an` (no overwrite), so existing user files on the volume are preserved.
3. **Pi directory creation**: Creates `pi/packages`, `pi/extensions/staged`, `pi/extensions/enabled`, `pi/skills`, and `pi/prompts` directories under the workspace.
4. **Legacy cleanup**: Removes the legacy full-repo checkout at `/home/daytona/fleet-pi` and heals polluted volumes.

The volume is mounted exclusively for the workspace root. Old sandboxes may have had additional mounts (e.g. the full repo at `/home/daytona/fleet-pi`); these are detected and recreated with the correct mount layout.

### BYOK credentials

Users bring their own API keys (BYOK) for LLM providers. Credentials flow through two channels:

1. **Daytona org Secrets** (preferred): Provider API keys are upserted into the Daytona organization as secrets named `fleet_pi_{providerId}`. Each secret has an egress host allowlist. At sandbox creation, the secret name is passed as a placeholder; Daytona substitutes the real value only on outbound requests to allowlisted hosts.
2. **Plaintext** (fallback): When the Daytona Secrets API is unavailable, credentials are written to `/home/daytona/.pi/agent/auth.json` as a JSON file and injected as environment variables.

The `isDaytonaSecretsEligibleProvider()` function determines which providers use Secrets vs plaintext. OAuth providers, Vertex ADC, and Bedrock always use plaintext.

### Secret syncing

The `syncDaytonaSecrets()` function:

1. Lists existing Daytona org secrets.
2. For each eligible provider with a configured API key, resolves the host allowlist via `resolveDaytonaSecretHosts()`.
3. Upserts the secret with name, value, hosts, and description.
4. Returns the env var name to secret name map for sandbox creation.
5. Fingerprints the configuration for change detection.

When credentials change (detected via fingerprint comparison), the sandbox is recreated with the new secrets.

### Secret hosts

Each Secrets-eligible provider has a static host allowlist:

| Provider | Host |
|---|---|
| `openai` | `api.openai.com` |
| `anthropic` | `api.anthropic.com` |
| `google` | `generativelanguage.googleapis.com` |
| `mistral` | `api.mistral.ai` |
| `groq` | `api.groq.com` |
| `openrouter` | `openrouter.ai` |
| `vercel-ai-gateway` | `ai-gateway.vercel.sh` |

OpenAI Chat Completions (OCC) hosts are dynamically derived from the base URL. Excluded providers include Bedrock, Vertex, GitHub Copilot, Ollama, and Daytona configuration providers.

### Tool operations

The sandbox provides sandbox-aware Pi tool operations through `sandbox-operations.ts`. Each operation type (bash, read, write, edit, grep, find, ls) is wrapped to execute within the sandbox via the Daytona SDK, with path boundary enforcement (`assertPathWithinWorkspaceBound` ensures operations stay within the workspace root).

### Cold sandbox warm-up

To avoid blocking chat startup on cold sandbox provisioning, the workspace context resolver runs sandbox provisioning in the background (fire-and-forget). The local `agent-workspace/` serves requests until the sandbox is warm. This is implemented in `resolve-user-sandbox-context.ts`:

```typescript
// Do not block workspace reads on cold Daytona provisioning
void resolveUserSandboxContext({ ... }).catch(() => undefined)
```

### Sandbox health and lifecycle

Sandbox health is checked via `isSandboxHealthy()` which refreshes sandbox data and checks for `state === "started"`. If the sandbox is stopped or archived, it is started. If unhealthy, it is removed from cache and re-provisioned. The `releaseUserSandbox()` and `destroyUserSandbox()` functions handle cleanup.

### Web path integration

The web application uses a Fleet adapter at `.pi/extensions/daytona-sandbox.ts` (ops via `createSandboxOperations`), not the stock `npm:@daytona/pi` package which is CLI-only and excluded from the web loader. Agent and Harness modes only allow `daytona_get_status` and `preview_url` tools.

## Integration points

- **Chat runtime**: User sandbox context is resolved during chat message handling for sandbox-aware file operations.
- **Workspace**: When a sandbox is available, `workspaceFS` is set to a sandbox-backed filesystem. The workspace tree and file preview APIs read from the sandbox.
- **Pi runtime**: `applyRuntimeAuth()` in session-factory sets provider credentials that flow into sandbox secrets.
- **Settings**: Provider credential saves trigger `hotReloadActiveRuntimesForUser`, which may recreate the sandbox if secret-eligible credentials change.

## Entry points for modification

- To change sandbox resource allocation (CPU/memory/disk): edit defaults in `apps/web/src/lib/daytona/client.ts`.
- To change the volume mount path or workspace layout: edit `apps/web/src/lib/daytona/sandbox-prepare.ts`.
- To add a new Secrets-eligible provider: edit `apps/web/src/lib/daytona/secret-hosts.ts`.
- To change sandbox provisioning or caching logic: edit `apps/web/src/lib/daytona/user-sandbox.ts`.
- To modify the sandbox tool operation adapters: edit `apps/web/src/lib/daytona/sandbox-operations.ts`.
