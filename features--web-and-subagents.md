# Web access and subagents

Active contributors: Zachary Bensalem

## Purpose

Fleet Pi gives the coding agent two kinds of reach beyond the repository:
external web tools for search and page extraction, and a `subagent` tool for
delegating bounded reasoning or code changes to isolated Pi processes. Both are
Pi extensions, not web-app routes. The browser only renders the tool call and
its output; the extension executes it inside the Pi session.

Web access is split into several tools so the agent can prefer research search
over raw fetching. Subagents are split into three fixed roles so delegation has
predictable tools, models, and output shapes.

## Key abstractions

| Abstraction | Role |
| --- | --- |
| `web_search` | Synthesized web answer with citations; provider-selected |
| `fetch_content` | Readable extraction for URLs, GitHub repos, YouTube, PDFs, and videos |
| `code_search` | Code and API-reference search through Exa MCP |
| `get_search_content` | Retrieve full stored content from an earlier search or fetch |
| `web_fetch` | Built-in single-URL text fetch with strict URL validation |
| `subagent` | Delegate a task to `scout`, `researcher`, or `worker` in an isolated process |
| Safe bash | Worker-only shell wrapper that blocks dangerous command patterns |
| Tool part | The `ChatMessagePart` that carries tool input and output into the UI |

## Tool and mode table

The authoritative local allowlist is
`MODE_TOOL_CATALOG` in `apps/web/src/lib/pi/mode-context-prompts.ts`.

| Tool | Plan | Agent | Harness | Implementation |
| --- | --- | --- | --- | --- |
| `web_search` | Yes | Yes | Yes | `npm:pi-web-access` package |
| `code_search` | Yes | Yes | Yes | `npm:pi-web-access` package |
| `get_search_content` | Yes | Yes | Yes | `npm:pi-web-access` package |
| `fetch_content` | No | Yes | Yes | `npm:pi-web-access` package |
| `web_fetch` | No | Yes | Yes | `.pi/extensions/web-fetch.ts` |
| `subagent` | No | Yes | No | `.pi/extensions/vendor/subagents/index.ts` |

`fetch_content` is excluded from Plan mode because it can clone GitHub
repositories into `/tmp/pi-github-repos`, which is a side effect inconsistent
with Plan mode's read-only contract. `subagent` is Agent-only because it can
spawn workers with write and edit tools. Mode boundaries and plan execution are
described in [modes-and-plan-mode](features--modes-and-plan-mode).

## How it works

### Web search

`web_search` is registered by the `pi-web-access` package listed in
`.pi/settings.json`. It returns an AI-synthesized answer with source citations.
The package supports several providers (OpenAI, Brave, Parallel, Tavily, Exa,
Perplexity, and Gemini) and auto-selects based on available credentials. Its
documented selection order starts with OpenAI when suitable, then Exa, Brave,
Parallel, Tavily, Perplexity, Gemini API, and Gemini Web. The workspace tool
policy describes the common zero-config fallback as Exa, then Perplexity, then
Gemini.

Queries may be passed as a list of angles so each angle gets its own synthesized
answer. With `includeContent`, full page content is fetched in the background.
Results are stored for the session and can be opened with `get_search_content`.
Search can also open the interactive browser curator unless `workflow` is set to
`none` or `auto-summary`.

### Content fetching

`fetch_content` accepts one or more URLs and extracts readable Markdown. It
handles:

- general web pages, with fallback extraction for pages that block bots or fail
  Readability parsing
- GitHub repository contents, cloned locally
- YouTube transcripts and video understanding
- PDFs
- local video files, with frame extraction by timestamp, range, or sampling

For YouTube and video input, passing the user's specific question as `prompt`
focuses the analysis. Extracted content is stored and can be retrieved with
`get_search_content`. The tool is wider than `web_fetch` and has local
side effects, which is why the mode allowlists differ.

### Code search

`code_search` uses Exa MCP and needs no API key. It targets code examples, API
references, and library documentation rather than general research prose. The
workspace tool policy recommends it when the task is "show me how this API is
used" rather than "summarize this topic."

### Built-in `web_fetch`

`.pi/extensions/web-fetch.ts` registers a narrow single-URL tool:

- Accepts HTTPS, plus HTTP for rewritten GitHub raw URLs.
- Rewrites `https://github.com/<owner>/<repo>/blob/<branch>/<path>` to
  `raw.githubusercontent.com`.
- Rejects non-text content; only `text/*` and `application/json` are returned.
- Defaults to 100,000 bytes, checks `content-length` early, and truncates the
  streamed body at the limit with a marker.
- Uses a 15-second timeout combined with the caller's abort signal.
- Sends a `fleet-pi-agent/1.0` user agent.
- Returns structured details: original URL, final URL, content type, byte count,
  and truncation flag.

The vendored `web-fetch` entry at
`.pi/extensions/vendor/web-fetch/index.ts` is only a re-export of this built-in
extension, so there is one implementation to maintain.

### URL security and private-host blocking

Both web layers validate destinations before network access.

The built-in fetcher in `.pi/extensions/lib/url-security.ts`:

1. Requires `https://`.
2. Rejects blocked hostnames with a regular expression covering `localhost`,
   `*.localhost`, `127.*`, `0.*`, `10.*`, `172.16/12`, `192.168.*`, `169.254.*`,
   `::1`, and IPv6 `fc`/`fd` prefixes.
3. Resolves every address for the hostname with DNS `all: true`.
4. Rejects private IPv4 ranges including `10/8`, `127/8`, `169.254/16`,
   `172.16/12`, `192.168/16`, `100.64/10` carrier-grade NAT, and the
   `198.18/15` benchmark range, plus private and link-local IPv6.
5. Fetches through an `undici` dispatcher pinned to the validated address. TLS
   SNI and certificate validation still use the original hostname, but a second
   DNS lookup cannot rebind the connection to a private address.
6. Sets `redirect: "error"` so a redirect cannot bypass validation.
7. Caches up to 100 dispatchers and closes the oldest when the cache is full.

The `pi-web-access` package has its own `ssrf-protection.ts` with the same
public-address intent. It accepts HTTP and HTTPS, blocks `localhost`, resolves
all addresses, checks private and reserved ranges, follows at most five
redirects while revalidating each hop, and supports an explicit `ssrf.allowRanges`
CIDR exemption for TUN or fake-IP proxy setups. The exemption is opt-in and
invalid CIDR entries throw rather than fail open.

### Subagents

The vendored `subagents` extension registers one `subagent` tool with three
agents. It is upstream code refreshed from the source recorded in
`.pi/extensions/vendor/subagents/UPSTREAM.md`.

| Agent | Tools | Default model | Purpose |
| --- | --- | --- | --- |
| `scout` | `read`, `grep`, `find`, `ls` | `anthropic/claude-haiku-4-5` | Fast codebase reconnaissance and structured findings |
| `researcher` | `web_search`, `web_fetch` | `anthropic/claude-sonnet-4-6` | Web research and a sourced brief |
| `worker` | `read`, `write`, `edit`, `safe_bash` | `anthropic/claude-sonnet-4-6` | Isolated code changes and verification |

Call shapes:

- Single: `{ "agent": "scout", "task": "Map the auth layer" }`
- Parallel: `{ "tasks": [{ "agent": "scout", "task": "..." }, { "agent": "researcher", "task": "..." }] }`

The default concurrency cap is four and can be changed with `config.json` next
to the extension entry (`maxConcurrency`). Each subagent runs as a separate
`pi` process with no inherited conversation context, so the task description
must carry all needed background. Output is verbal only; there is no file
handoff between parent and child. Each result is truncated with the SDK's
default line and byte limits.

Agents are Markdown files with frontmatter (`name`, `description`, `tools`,
`model`) and a body used as the system prompt. Other extensions can register
agents at runtime through the `globalThis.__pi_subagents` bridge, and custom
tools must be mapped in `CUSTOM_TOOL_EXTENSIONS` so the child process loads the
right extension.

`safe_bash` wraps the built-in bash tool with pattern blocking for `rm` against
root or home, `sudo`, `mkfs`, `dd if=`, fork bombs, writes to raw devices,
`chmod 777 /`, `chown root`, `curl | sh`, `wget | sh`, `shutdown`, `reboot`,
`init 0`, `kill -9 1`, and `killall`. This is a guardrail, not a sandbox. The
worker still needs the same filesystem boundaries as any other Pi tool.

### Output handling in tool cards

Tool calls and results arrive as message parts. The Fleet Pi chat surface
dispatches them in the hax-design `ToolRenderer`:

- `WebSearch` parts use the collapsible `SearchTool` with a search variant.
- `WebFetch` parts use the generic tool row, titled "Fetched" with the hostname
  as detail.
- `Bash` parts use the specialized bash card; edit and write parts use the edit
  card with diff stats.
- `Task` and `Agent` parts use a `ToolGroup` that can nest child tool calls.
- `fetch_content`, `code_search`, `get_search_content`, and `subagent` have no
  registry entry in the generic map. They fall back to a `GenericTool` row that
  shows the tool name. The product shell adds custom renderers only for
  `project_inventory`, `workspace_index`, and `resource_install`.

Tool output is not duplicated into memory or artifacts. Long search pages stay
in the web-access session store until `get_search_content` retrieves them, and
subagent output returns as a tool result in the parent transcript.

```mermaid
flowchart LR
    Mode["Mode context"] --> Allow{"Tool in allowlist?"}
    Allow -->|"no"| Skip["Tool unavailable"]
    Allow -->|"yes"| Call["Pi tool call"]
    Call --> Search["web_search / code_search"]
    Call --> Fetch["fetch_content / web_fetch"]
    Call --> Sub["subagent process"]
    Search --> Store["Session search store"]
    Store --> Get["get_search_content"]
    Fetch --> URL["URL validation and SSRF guard"]
    Sub --> Roles["scout / researcher / worker"]
    Roles --> Result["Verbal output, truncated"]
    URL --> Part["Tool result part"]
    Search --> Part
    Get --> Part
    Result --> Part
    Part --> Card["Tool card in transcript"]
```

## Integration points

- `.pi/settings.json` loads `npm:pi-web-access` alongside the other Pi packages.
  Workspace-installed resources use `resource_install`; see
  [extensions](systems--extensions).
- `apps/web/src/lib/pi/mode-context-prompts.ts` publishes the per-mode tool
  allowlists and appends them to the mode prompt.
- `apps/web/src/lib/pi/plan-mode.ts` and `command-policy.ts` enforce Plan mode's
  read-only behavior. The web allowlist is the first gate, not the only one.
- `packages/hax-design/src/components/agent-elements/tools/tool-renderer.tsx`
  chooses tool cards from part type.
- `packages/hax-design/src/components/fleet-pi/pi/tool-renderers.tsx` adds the
  Fleet Pi workspace tool renderers.
- Subagent output is a normal tool result; no web route, database table, or
  workspace file is involved.

## Key source files

| File | Role |
| --- | --- |
| `.pi/settings.json` | Pi package list, including `npm:pi-web-access` |
| `.pi/extensions/web-fetch.ts` | Built-in `web_fetch` tool |
| `.pi/extensions/lib/url-security.ts` | HTTPS enforcement, DNS checks, pinned fetch, private-address blocking |
| `.pi/extensions/vendor/web-fetch/index.ts` | Re-export of the built-in fetcher |
| `.pi/extensions/vendor/subagents/index.ts` | `subagent` tool, process spawning, agent registry, concurrency |
| `.pi/extensions/vendor/subagents/agents/scout.md` | Scout role and output format |
| `.pi/extensions/vendor/subagents/agents/researcher.md` | Researcher role and output format |
| `.pi/extensions/vendor/subagents/agents/worker.md` | Worker role and output format |
| `.pi/extensions/vendor/subagents/tools/safe-bash.ts` | Dangerous-command blocking for workers |
| `.pi/extensions/vendor/subagents/UPSTREAM.md` | Vendored source and commit |
| `.pi/npm/node_modules/pi-web-access/index.ts` | Search and content tool registration |
| `.pi/npm/node_modules/pi-web-access/ssrf-protection.ts` | URL validation and redirect handling for web access |
| `apps/web/src/lib/pi/mode-context-prompts.ts` | Mode tool catalog |
| `packages/hax-design/src/components/agent-elements/tools/tool-registry.ts` | Tool titles, icons, and variants |
| `packages/hax-design/src/components/agent-elements/tools/tool-renderer.tsx` | Tool card dispatch and fallback |
| `packages/hax-design/src/components/agent-elements/utils/tool-adapters.ts` | Search-variant mapping and tool detail extraction |

## Entry points for modification

- Add or remove a mode permission in
  `apps/web/src/lib/pi/mode-context-prompts.ts`; keep Plan mode read-only.
- Change built-in fetch limits, timeouts, or content-type rules in
  `.pi/extensions/web-fetch.ts`.
- Change URL validation in `.pi/extensions/lib/url-security.ts`; keep the pinned
  dispatcher and redirect rejection.
- Change subagent roles in
  `.pi/extensions/vendor/subagents/agents/*.md`, and refresh the vendored copy
  through `UPSTREAM.md` rather than editing upstream files ad hoc.
- Change worker command blocking in
  `.pi/extensions/vendor/subagents/tools/safe-bash.ts`.
- Add a dedicated tool card in
  `packages/hax-design/src/components/agent-elements/tools/` and register it in
  `tool-registry.ts` or `tool-renderer.tsx`.

## Related links

- [Extensions](systems--extensions)
- [Modes and plan mode](features--modes-and-plan-mode)
- [Chat](features--chat)
- [Agent elements](packages--hax-design--agent-elements)
- [Sandboxing](systems--sandboxing)
- [Security](security)
