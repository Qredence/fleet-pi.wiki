# Sandboxing

Active contributors: Zachary Bensalem

Fleet Pi runs agent tools against a per-user Daytona sandbox when the signed-in user supplies a Daytona API key. The agent process stays on the host; file and shell tools are proxied into the sandbox. The sandbox mounts one durable volume at `agent-workspace/`, so user files survive sandbox restarts. There is no full repository clone and no `.fleet` session volume inside the sandbox.

On Cloudflare Workers, only the user's BYOK Daytona key can enable a sandbox. Organization keys and `DAYTONA_API_KEY` never back an end-user sandbox. Local development may fall back to `DAYTONA_API_KEY`.

## Provisioning flow

```mermaid
flowchart TD
  A[Authenticated chat request] --> B{User has Daytona BYOK?}
  B -- No --> C[Host-local file and bash tools]
  B -- Yes --> D[getUserSandbox userId]
  D --> E{Cached sandbox healthy?}
  E -- Yes --> F[Sync credentials if needed]
  E -- No --> G[Find fleet-pi-v* snapshot]
  G --> H[Create or resume fleet-pi-user-ID]
  H --> I[Mount fleet-pi-ws-ID at /home/daytona/agent-workspace]
  I --> J[Seed workspace if manifest.json is missing]
  J --> K[Prepare layout and sync provider credentials]
  K --> L[Register sandbox-backed tools]
```

`getUserSandbox` in `apps/web/src/lib/daytona/user-sandbox.ts` deduplicates concurrent requests for the same user. It keeps a process-local cache (`MAX_LOCAL_SANDBOXES = 32`) and evicts idle entries after 15 minutes (`SANDBOX_IDLE_MS`). Health checks are cached for 30 seconds (`SANDBOX_HEALTH_TTL_MS`).

The sandbox is named `fleet-pi-user-{userId}`. The volume is `fleet-pi-ws-{userId}`. Both derive from the authenticated user id, not from a session or project.

## Volume and seeding

The volume is the only durable filesystem on the sandbox. It mounts at `/home/daytona/agent-workspace`, which is `SANDBOX_WORKSPACE_ROOT` in `apps/web/src/lib/daytona/sandbox-prepare.ts`. The legacy whole-repo checkout at `/home/daytona/fleet-pi` is removed during prepare unless it is a volume mount; mounted legacy layouts trigger a sandbox recreation instead of deletion.

Seeding is deliberately sparse and non-destructive:

- A sparse checkout seeds `agent-workspace/` only when `manifest.json` is missing.
- Copying uses non-clobber semantics (`cp -an` in the prepare shell script).
- The seed revision is recorded in `.fleet/seed-revision` and on the sandbox label `fleetPiSeedRev`.
- `bootstrapAgentWorkspace` then creates missing Markdown stubs with exclusive creation, so user-authored files are never overwritten.
- Scratch content older than seven days is swept (`SCRATCH_TTL_DAYS`).

The volume keeps `pi/packages`, `pi/extensions/staged`, `pi/extensions/enabled`, `pi/skills`, and `pi/prompts` directories in place. Resource installs can land there without rebuilding the sandbox image.

## Snapshots

New sandboxes try the newest `fleet-pi-v*` snapshot first (`findLatestSnapshot` in `apps/web/src/lib/daytona/snapshot-config.ts`). A snapshot can pre-bake Node 22, pnpm, and system packages. Without a snapshot, creation falls back to the `node:22-bookworm` image.

Snapshots are an optimization, not a persistence mechanism. Durable files live on the volume. Deleting a sandbox never deletes the volume; deleting a volume is permanent.

## Tool adapter

`.pi/extensions/daytona-sandbox.ts` is the web adapter. When a sandbox is attached on `session_start`, it registers sandbox-backed versions of:

| Tool | Behavior |
| --- | --- |
| `bash` | Runs in the sandbox, with cwd inside the workspace or project root |
| `read`, `write`, `edit` | Operates on the sandbox filesystem |
| `ls`, `find`, `grep` | Searches the sandbox filesystem |
| `daytona_get_status` | Read-only status for the managed sandbox |
| `preview_url` | Returns a preview URL for a port |

The adapter replaces host-local builtins rather than adding a second set. Plan mode does not receive the Daytona status or preview tools, consistent with its read-only allowlist.

The stock `npm:@daytona/pi` package is CLI-only. The web resource loader excludes it (`apps/web/src/lib/pi/exclude-stock-daytona-pi.ts`) so it cannot collide with the adapter. Do not list it in the project `.pi/settings.json`. Keeping it in a personal `~/.pi` config for local `pi --daytona` is fine outside this repository, but it conflicts with the adapter when both load.

## Sandbox status in the UI

The client reads sandbox state from `GET /api/sandbox/settings`. `loadSandboxRuntimeStatus()` in `apps/web/src/lib/pi/sandbox-runtime-status.ts` fetches that route and returns `{ keyPresent, sandboxReady, volumeName }` when the response body carries a non-empty `volumeName`; it returns `null` for a non-OK response, a non-object body, or a missing volume name. `keyPresent` maps from `daytonaApiKeyConfigured` and `sandboxReady` from `sandboxReady`.

The companion UI component is `packages/hax-design/src/components/fleet-pi/pi/config-panel/sections/sandbox-runtime-status.ts`, which renders the resolved status in the config panel. The server side of the route is `apps/web/src/routes/api/sandbox/settings.ts`, which calls `readHostedSandboxStatus` from `apps/web/src/lib/pi/durable/durable-sandbox.ts`.

## Credentials

Provider credentials reach the sandbox in one of two ways.

### Daytona Secrets

Providers with known HTTPS API hosts sync into the user's Daytona organization as Secrets named `fleet_pi_<providerId>`. The sandbox receives opaque `dtn_secret_*` placeholders through the create-time `secrets` map; Daytona substitutes the real value only on egress to allowlisted hosts. The allowlists live in `apps/web/src/lib/daytona/secret-hosts.ts`.

When a Secrets-backed value changes while a sandbox is cached, Fleet recreates the sandbox with the same volume so the new placeholders mount. Updating `auth.json` alone cannot change create-time Secrets.

### Plaintext fallback

Some credentials cannot use Secrets egress: OAuth tokens such as GitHub Copilot, Google Vertex ADC, Bedrock signing keys, Ollama base URLs, and OCC base URL/model id. These are written into `/home/daytona/.pi/agent/auth.json` and the sandbox environment.

If the Daytona Secrets API is unavailable for the user's organization, Fleet falls back to plaintext injection instead of failing provisioning. A partial Secrets sync keeps the providers that succeeded and recreates sandboxes that still hold stale placeholders when the rest fall back.

Org keys are scrubbed from the Worker process before session creation (`captureAndScrubNeonAiGatewayEnv`), so a sandbox cannot inherit them by accident.

## Lifecycle and failure modes

| Situation | Behavior |
| --- | --- |
| No Daytona key on Workers | Host-local tools; no org fallback |
| No Daytona key locally | Host-local tools; `DAYTONA_API_KEY` may enable sandboxing |
| Sandbox missing or unhealthy | Provision or resume on next request |
| Volume mount at legacy path | Recreate sandbox, keep volume |
| Sandbox stuck in `error` | Recreate on warm-up with the same volume |
| Secrets changed | Recreate sandbox with the same volume |
| Cold start during chat | Warm up in the background; never block the stream |
| Sandbox idle | Local cache evicts after 15 minutes; Daytona auto-stops per org policy |
| Account deletion | Erase hosted storage; the Daytona volume is deleted only by explicit user action or an operator reset |

Failures surface as `daytona_credential_required` when no user key is available and `daytona_sandbox_not_ready` when provisioning has not completed. Both leave the chat usable with host-local tools where policy allows. The config panel shows the same state through `loadSandboxRuntimeStatus()` and its `keyPresent` and `sandboxReady` fields.

## Security properties

- One sandbox and one volume per user, keyed by user id.
- BYOK isolation on Workers: a user's sandbox runs under that user's Daytona account and key.
- The volume mount is the only intended durable path; the rest of the sandbox filesystem is replaceable.
- Secrets are scoped to allowlisted hosts and are not written into prompts or transcript storage.
- File tools and bash cwd stay inside the active project or workspace root.
- Bash goes through `apps/web/src/lib/pi/command-policy.ts`, which filters destructive commands by mode.
- Plan mode never gets mutating sandbox tools.
- FUSE volumes support one writer per path; one sandbox per user enforces that naturally.

The sandbox is isolation for tool execution and files, not a security boundary for the host network. The agent process still runs on the Worker or local server and can reach whatever that process can reach.

## Key files

| File | Purpose |
| --- | --- |
| `apps/web/src/lib/daytona/user-sandbox.ts` | Per-user sandbox and volume provisioning, cache, health |
| `apps/web/src/lib/daytona/client.ts` | Daytona SDK wrapper: create, start, stop, delete, files, commands |
| `apps/web/src/lib/daytona/sandbox-prepare.ts` | Layout preparation, sparse seed, legacy cleanup, scratch sweep |
| `apps/web/src/lib/daytona/sandbox-operations.ts` | Tool operations for bash, read, write, edit, ls, find, grep |
| `apps/web/src/lib/daytona/secret-hosts.ts` | HTTPS allowlists for Secrets-eligible providers |
| `apps/web/src/lib/daytona/sync-daytona-secrets.ts` | Upsert org Secrets and build the create-time secrets map |
| `apps/web/src/lib/daytona/resolve-user-sandbox-context.ts` | Resolve the per-surface sandbox context and workspace FS |
| `apps/web/src/lib/daytona/harness-write-target.ts` | Route harness writes to the sandbox workspace |
| `apps/web/src/lib/pi/sandbox-runtime-status.ts` | `loadSandboxRuntimeStatus` reads `GET /api/sandbox/settings` for the config panel |
| `apps/web/src/lib/workspace/workspace-fs.ts` | `WorkspaceFS` abstraction for local and sandbox paths |
| `.pi/extensions/daytona-sandbox.ts` | Fleet adapter: tool registration, status, preview |
| `apps/web/src/lib/pi/exclude-stock-daytona-pi.ts` | Exclude stock `@daytona/pi` from the web loader |

## Related pages

- [Systems index](systems)
- [Workspace system](systems--workspace-system)
- [Auth and tenancy](systems--auth-and-tenancy)
- [Agent workspace contract](primitives--agent-workspace-contract)
- [Security](security)
- [Deployment](deployment)
