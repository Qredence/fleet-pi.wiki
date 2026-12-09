# Web access and subagents

Active contributors: Zachary Bensalem

Fleet Pi reaches the network through a small, auditable set of tools: a `web_fetch` extension, the `pi-web-access` skill bundle for search and content extraction, a vendored `subagent` extension that spawns isolated agents, and hosted HTTPS MCP servers. Every outbound URL is validated against private-network ranges before a socket opens.

## Purpose

- Give the agent a single-URL read tool that cannot reach `localhost`, a private range, or a cloud metadata endpoint.
- Delegate recon, research, and code changes to subagents with their own tool lists and models.
- Expose HTTPS MCP servers to hosted turns without a shell-based extension pack.
- Keep tool policy in one place so mode allowlists are easy to reason about.

## Key abstractions

| Name | Defined in | Meaning |
| --- | --- | --- |
| `web_fetch` | `.pi/extensions/web-fetch.ts` | Tool: fetch one public HTTPS URL as text, default 100,000 bytes, 15 s timeout |
| `validatePublicHttpsUrl(url, label)` | `.pi/extensions/lib/url-security.ts` | Rejects non-HTTPS, blocked hostnames, and private resolutions; returns parsed URL plus addresses |
| `fetchPublicHttpsUrl(url, label, init)` | same file | Fetches through a dispatcher pinned to the validated address |
| `isPrivateNetworkAddress(address)` | same file | IPv4 and IPv6 private-range check, including IPv4-mapped IPv6 |
| `subagent` | `.pi/extensions/vendor/subagents/index.ts` | Tool: run one agent or several in parallel |
| `DEFAULT_MAX_CONCURRENCY` | same file | 4; overridable through a `config.json` beside `.pi/extensions/vendor/subagents/index.ts`, key `maxConcurrency` |
| `safe_bash` | `.pi/extensions/vendor/subagents/tools/safe-bash.ts` | Worker bash wrapper with a dangerous-pattern list |
| `assertHttpsMcpServer(server)` | `apps/web/src/lib/pi/durable/durable-mcp.ts` | HTTPS-only, public-host-only, non-empty name |
| `hostedMcpToolName(server, tool)` | same file | `server_tool` with non-alphanumerics replaced by `_` |

## How it works

### web_fetch

The tool description is the contract: public HTTPS URLs only, GitHub blob URLs rewritten to raw content, text responses only, private and internal addresses blocked. `rewriteUrl` matches `https?://github.com/<owner>/<repo>/blob/<branch>/<path>` and rewrites it to `raw.githubusercontent.com`, which is why `http://` is accepted for that one host.

The request carries `User-Agent: fleet-pi-agent/1.0` and a `FETCH_TIMEOUT_MS` of 15,000 ms combined with the tool's abort signal through `AbortSignal.any`. Failures return `isError: true` with a `Fetch error: <message>` line rather than throwing. Content gating happens in three stages: `isTextContentType` accepts only `text/*` and `application/json`; a `content-length` header more than ten times the limit is rejected before the body is read; and the body streams through a reader that stops at `limit` bytes and appends `[Truncated: showed N of M+ bytes]`. The `details` object records `url`, `finalUrl`, `contentType`, `bytes`, and `truncated`. `maxBytes` is optional, so a caller can raise the ceiling but not remove the streaming guard.

### SSRF defenses

`validatePublicHttpsUrl` is a two-stage check. First it requires `https:` and tests the hostname against `BLOCKED_HOSTNAME_RE`, covering `localhost`, `*.localhost`, `127.`, `0.`, `10.`, `172.16`–`172.31`, `192.168.`, `169.254.` (link-local and cloud metadata), `::1`, and `fc`/`fd` prefixes. Second it resolves every address with `dns.lookup({ all: true, order: "verbatim" })` and rejects the URL if any address is private under `isPrivateNetworkAddress`.

That second stage exists because a hostname can pass a string check and still resolve into a private range. `isPrivateNetworkAddress` unwraps IPv4-mapped IPv6 (`::ffff:a.b.c.d`), checks IPv4 `0/8`, `10/8`, `127/8`, `169.254/16`, `172.16/12`, `192.168/16`, carrier-grade NAT `100.64/10`, and benchmarking `198.18/15`, and checks IPv6 `::`, `::1`, `fc`/`fd`, and `fe8`–`feb`.

`fetchPublicHttpsUrl` closes the rebinding gap: it pins an `undici` `Agent` whose `lookup` always returns the address already validated, so a second resolution cannot swap in a private address between check and connect. The hostname stays in the URL so TLS SNI and certificate validation still apply, `redirect: "error"` blocks a redirect into a blocked host, and the dispatcher cache is capped at `MAX_DISPATCHERS = 100` with oldest-first eviction. The same helpers back custom provider base URLs through `assertSafeCustomProviderBaseUrl` and `assertSafeOpenAiCompatibleBaseUrl` in `apps/web/src/lib/pi/runtime/openai-chat-completions-url.ts`, covered by `apps/web/src/lib/pi/__tests__/url-security.test.ts`.

### Subagents

`subagent` loads definitions from the frontmatter of `.pi/extensions/vendor/subagents/agents/*.md`, each declaring `name`, `description`, `tools`, and `model`:

| Agent | Tools | Model | Purpose |
| --- | --- | --- | --- |
| `scout` | `read`, `grep`, `find`, `ls` | `anthropic/claude-haiku-4-5` | Fast codebase recon |
| `researcher` | `web_search`, `web_fetch` | `anthropic/claude-sonnet-4-6` | Web research and synthesis |
| `worker` | `read`, `write`, `edit`, `safe_bash` | `anthropic/claude-sonnet-4-6` | Code changes |

The tool runs single mode (`{ agent, task }`) or parallel mode capped by `maxConcurrency` (default 4). Each run spawns a child process, streams progress events (current tool, recent tools, tool count, tokens, duration), and returns text only: there is no file handoff, and subagents carry no conversation context, so the task must include everything.

`safe_bash` wraps `createBashTool` and rejects commands matching `DANGEROUS_PATTERNS`: recursive `rm` against `/` or `~`, `sudo`, `mkfs`, `dd if=`, fork bombs, writes to `/dev/sd*`, `chmod 777 /`, `chown root`, `curl | sh`, `wget | sh`, `shutdown`, `reboot`, `init 0`, `kill -9 1`, and `killall`. Both vendored extensions carry an `UPSTREAM.md` naming source repo and commit.

### Hosted MCP

`apps/web/src/lib/pi/durable/durable-mcp.ts` validates MCP servers before a hosted turn uses them. `assertHttpsMcpServer` requires a parseable `https:` URL, runs `assertSafeCustomProviderBaseUrl` so loopback and private hosts are refused, and requires a non-empty name. `hostedMcpToolName` flattens `server` and `tool` into `server_tool`, so a tool name is stable and safe for the model to reference.

Hosted turns receive `mcpServers` in the Durable Object request body built by `streamHostedAgentTurn` in `apps/web/src/lib/pi/durable/hosted-agent-turn.ts`, alongside `extensions` and `codemode`. Only bundled extensions are honored: `selectHostedExtensions` in `packages/pi-protocol/src/hosted-resources.ts` filters a requested list against `BUNDLED_HOSTED_EXTENSIONS` (`hosted-sandbox`, `workspace-context`, `workspace-status`) and reports the rest as unavailable, so vendored TUI bundles never load on the hosted path.

### How tools enter a mode allowlist

```mermaid
graph TD
    Ext["Extension registers tool"] --> Catalog["MODE_TOOL_CATALOG"]
    Catalog --> Agent["NORMAL_MODE_TOOLS"]
    Catalog --> Plan["PLAN_MODE_TOOLS"]
    Catalog --> Harness["HARNESS_MODE_TOOLS"]
    Agent --> Allow["CHAT_TOOL_ALLOWLIST"]
    Allow --> Runtime["createAgentSessionFromServices(tools)"]
    Runtime --> Active["setActiveToolsForState"]
    Plan --> Active
    Harness --> Active
    Active --> Call["Tool call"]
    Call --> Policy["tool_call hook + command-policy"]
```

Registering a tool is not enough to expose it. `MODE_TOOL_CATALOG` decides which modes see it, `CHAT_TOOL_ALLOWLIST` in `apps/web/src/lib/pi/plan-mode.ts` whether the runtime is built with it, and `setActiveToolsForState` what is active this turn. Plan blocks `edit`, `write`, `subagent`, `fetch_content`, `web_fetch`, and `resource_install` but keeps `web_search`, `code_search`, and `get_search_content` because those are read-only. Harness keeps `web_fetch` and `workspace_write` and still blocks `edit` and `write`.

## Integration points

| Direction | Interface |
| --- | --- |
| Mode gating | `MODE_TOOL_CATALOG` in `apps/web/src/lib/pi/mode-context-prompts.ts`; `CHAT_TOOL_ALLOWLIST` in `apps/web/src/lib/pi/plan-mode.ts` |
| Hosted turn | `mcpServers`, `extensions`, `codemode` in the `/agent` body from `apps/web/src/lib/pi/durable/hosted-agent-turn.ts` |
| Bundled extension filter | `selectHostedExtensions` in `packages/pi-protocol/src/hosted-resources.ts` |
| Provider base URL checks | `apps/web/src/lib/pi/runtime/openai-chat-completions-url.ts` |
| Settings | `mcpServers` and `extensions` fields on `ChatPiSettings` in `packages/pi-protocol/src/chat-protocol.ts` |

## Entry points for modification

| Change | File |
| --- | --- |
| Change fetch limits or timeout | `DEFAULT_MAX_BYTES`, `FETCH_TIMEOUT_MS` in `.pi/extensions/web-fetch.ts` |
| Change blocked ranges | `.pi/extensions/lib/url-security.ts` |
| Add a subagent | a new `.pi/extensions/vendor/subagents/agents/<name>.md` definition |
| Change concurrency | a `config.json` beside `.pi/extensions/vendor/subagents/index.ts`, key `maxConcurrency` |
| Add a dangerous pattern | `.pi/extensions/vendor/subagents/tools/safe-bash.ts` |
| Change MCP validation | `apps/web/src/lib/pi/durable/durable-mcp.ts` |
| Expose a tool in a new mode | `MODE_TOOL_CATALOG` |

## Key source files

| File | Role |
| --- | --- |
| `.pi/extensions/web-fetch.ts` | `web_fetch` tool |
| `.pi/extensions/lib/url-security.ts` | URL validation and pinned fetch |
| `.pi/extensions/vendor/web-fetch/index.ts` | Re-export for the vendored loader |
| `.pi/extensions/vendor/subagents/index.ts` | `subagent` tool |
| `.pi/extensions/vendor/subagents/tools/safe-bash.ts` | `safe_bash` |
| `apps/web/src/lib/pi/durable/durable-mcp.ts` | Hosted MCP validation |
| `apps/web/src/lib/pi/__tests__/url-security.test.ts` | Loopback and metadata rejection tests |

Related: [Features](features) · [Chat](features--chat) · [Modes and plan mode](features--modes-and-plan-mode) · [Extensions](systems--extensions) · [Sandboxing](systems--sandboxing) · [Auth and tenancy](systems--auth-and-tenancy)
