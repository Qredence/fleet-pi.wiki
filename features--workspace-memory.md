# Workspace memory

Active contributors: Zachary Bensalem

Project memory is five canonical Markdown files under `agent-workspace/memory/project/`. Every turn, Fleet Pi reads them, scores their bullet snippets against the current prompt, and injects the highest-signal matches into one `workspace-context` message. "Remember this" writes back into the narrowest canonical file.

## Purpose

- Give the agent durable, repo-local facts that outlive a session.
- Keep recall cheap: bounded reads, bounded characters, deterministic ordering.
- Prevent memory sprawl by naming exactly five canonical files and demoting anything else to "orphaned".
- Tell the model where to write, so a remember request updates an existing file instead of creating a sixth.

## Key abstractions

| Name | Defined in | Meaning |
| --- | --- | --- |
| `CANONICAL_PROJECT_MEMORY_FILES` | `apps/web/src/lib/pi/workspace-memory-core.ts` | The five `{ key, path, title }` entries |
| `PROJECT_MEMORY_LIMITS` | same file | `{ orphanedFiles: 20, fileChars: 64_000 }` |
| `ProjectMemoryFile` | same file | `{ key, path, title, exists, hasContent, headings, snippets }` |
| `ProjectMemoryIndex` | same file | `{ canonical, orphaned, orphanedOmitted, projectMemoryDir }` |
| `ProjectMemoryReader` | same file | `readFile(path)` and `listMarkdownFiles(dir)`; no `node:*` here |
| `readProjectMemoryIndexWith(reader)` | same file | Builds the index from any reader |
| `selectScoredSnippets(files, promptText, limit)` | same file | Prompt-term overlap scoring, default limit 10 |
| `extractPromptTerms(prompt)` | same file | Lowercase word split, stop-word filter, min length 2 |
| `formatProjectMemoryForStartupContext(index, promptText?)` | same file | The injected text |
| `readProjectMemoryIndex(cwd)` | `.pi/extensions/lib/workspace-memory-index.ts` | Local `node:fs` adapter |
| `STUB_MARKER` / `MEMORY_STUB_MARKER` | `apps/web/src/lib/pi/workspace-memory-core.ts`, `apps/web/src/lib/workspace/workspace-semantic-parsers.ts` | `"Seeded stub."` |

## How it works

### Recall flow

```mermaid
sequenceDiagram
    participant U as User prompt
    participant E as workspace-context.ts
    participant I as workspace-memory-index.ts
    participant C as workspace-memory-core.ts
    participant M as memory/project/*.md
    participant P as Pi request
    U->>E: before_agent_start
    E->>I: readProjectMemoryIndex(cwd)
    I->>C: readProjectMemoryIndexWith(reader)
    C->>M: readFile per canonical path
    C->>M: listMarkdownFiles(project dir)
    C-->>E: ProjectMemoryIndex
    E->>C: formatProjectMemoryForStartupContext(index)
    E-->>P: custom message workspace-context
    U->>E: context event on later turn
    E->>C: selectScoredSnippets(canonical, prompt, 10)
    E-->>P: rewritten workspace-context message
```

`readProjectMemoryIndexWith` reads the five canonical files in parallel, truncating each at 64,000 characters, then lists the directory for Markdown files not in the canonical set. Up to 20 of those become "orphaned" entries; the rest are counted in `orphanedOmitted` and never read. A missing file yields `exists: false`; a file whose content contains `Seeded stub.` yields `hasContent: false` and no snippets, so a freshly seeded workspace does not look populated.

Each file is summarized by `formatMemoryFileStatus` into `missing`, `template only`, `has content`, or `has content; sections: <up to four h2/h3 headings>`. That summary is what the startup context shows, alongside up to ten recall snippets.

### Scoring

`extractPromptTerms` lowercases the prompt, strips non-word characters except apostrophes and hyphens, splits on whitespace, drops words of one character or fewer, and filters a large stop-word set. `selectScoredSnippets` then scores every canonical snippet globally by term overlap, sorts, and returns the top ten prefixed with the owning key. With no usable terms it falls back to two snippets per file, which keeps the ordering deterministic rather than empty.

Scoring is deliberately lexical, not semantic. It costs nothing per turn, cannot fail on a network call, and stays inside the Worker bundle. The memory index in `agent-workspace/ARCHITECTURE.md` describes the same pipeline: extract all canonical bullet snippets, tokenize the latest prompt, filter stop words, score globally, then inject the highest-signal matches ahead of deterministic fallback snippets.

### Where the context message goes

`.pi/extensions/workspace-context.ts` registers two hooks:

- `before_agent_start` calls `applyFleetPiIdentity`, builds the `[WORKSPACE CONTEXT]` block from `buildWorkspaceBoot`, appends the active plan title when `agent-workspace/plans/active/` has a Markdown file, then appends the memory index. It returns a message with `customType: "workspace-context"` and `display: false`, so the user never sees it in the transcript.
- `context` finds the newest `workspace-context` message, extracts the last user prompt from the message list, rebuilds the same block with prompt-aware scoring, replaces that message's content, and filters out older duplicates. One context message survives, always current.

On hosted deploys the same core runs through `apps/web/src/lib/pi/durable/hosted-workspace-context.ts`, which supplies a reader over the Daytona volume or the Durable Object workspace store, renders `HOSTED_POLICY_FILES` (6,000 characters each, 16,000 total), and lists up to 50 skills with descriptions truncated at 240 characters. `beginTurn(prompt)` records the prompt for scoring and drops the cached snapshot so a tool-written memory file is visible next turn.

### Where "remember this" writes

The injected text states the write protocol directly: for a normal remember request, update the narrowest canonical file. Ad hoc project-memory files are reserved for explicit requests, temporary harness tests, or raw material that will be synthesized later. It also states the recall protocol: inspect canonical memory first, and if the answer is not there, run `find`/`grep` across `agent-workspace/memory/project/` before saying it is missing.

In practice a remember request reaches `workspace_write`, whose mutation tier for `memory/project/**` is "rationale required", so the agent must state why. The tier table lives in `apps/web/src/lib/pi/mutation-tier.ts` and is summarized in [Agent workspace contract](primitives--agent-workspace-contract). `agent-workspace/system/workspace-policy.md` carries the same boundaries for readers.

### Seeding

Seeding creates missing Markdown stubs and never overwrites an existing file; `apps/web/src/lib/workspace/server.ts` owns the layout and `apps/web/src/lib/workspace/workspace-contract.ts` lists `memory/project` among the required directories. Stubs carry the `Seeded stub.` marker, which `apps/web/src/lib/pi/workspace-memory-core.ts` and `apps/web/src/lib/workspace/workspace-semantic-parsers.ts` both treat as "no content yet". When the workspace improver sees the marker it fills the file rather than appending. See [Workspace store and seeding](systems--workspace-store-and-seeding).

## Integration points

| Direction | Interface |
| --- | --- |
| Agent in | `before_agent_start` and `context` hooks in `.pi/extensions/workspace-context.ts` |
| Hosted in | `hostedWorkspaceContext` in `apps/web/src/lib/pi/durable/hosted-workspace-context.ts` |
| Index out | `.pi/extensions/workspace-index.ts` uses `formatProjectMemoryForWorkspaceIndex` |
| Parser in | `CANONICAL_PROJECT_MEMORY_KEYS` and `MEMORY_STUB_MARKER` in `apps/web/src/lib/workspace/workspace-semantic-parsers.ts` |
| Indexer in | `apps/web/src/lib/workspace/workspace-index-types.ts` classification |
| Tool out | `workspace_write` tool in `agent-workspace/pi/extensions/` |

## Entry points for modification

| Change | File |
| --- | --- |
| Add or rename a canonical memory file | `CANONICAL_PROJECT_MEMORY_FILES` in `apps/web/src/lib/pi/workspace-memory-core.ts`, then `CANONICAL_PROJECT_MEMORY_KEYS` in `apps/web/src/lib/workspace/workspace-semantic-parsers.ts` |
| Change read or snippet caps | `PROJECT_MEMORY_LIMITS` |
| Change scoring or stop words | `extractPromptTerms`, `selectScoredSnippets` |
| Change injected text | `formatProjectMemoryForStartupContext` |
| Change hook behavior | `.pi/extensions/workspace-context.ts` |
| Change hosted caps | `HOSTED_CONTEXT_LIMITS` in `apps/web/src/lib/pi/durable/hosted-workspace-context.ts` |

## Key source files

| File | Role |
| --- | --- |
| `apps/web/src/lib/pi/workspace-memory-core.ts` | Index, scoring, formatting |
| `apps/web/src/lib/pi/durable/hosted-workspace-context.ts` | Hosted context assembly |
| `.pi/extensions/workspace-context.ts` | Local hooks |
| `.pi/extensions/lib/workspace-memory-index.ts` | `node:fs` reader |
| `.pi/extensions/workspace-index.ts` | Memory section in the index |
| `apps/web/src/lib/workspace/workspace-context.ts` | Resolves the workspace filesystem per request |
| `apps/web/src/lib/workspace/workspace-contract.ts` | Required directories and manifest |

Related: [Features](features) · [Resource browser](features--resource-browser) · [Agent workspace contract](primitives--agent-workspace-contract) · [Workspace system](systems--workspace-system) · [Workspace store and seeding](systems--workspace-store-and-seeding) · [Extensions](systems--extensions)
