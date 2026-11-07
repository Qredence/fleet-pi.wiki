# Workspace memory

Active contributors: Zachary Bensalem

## Purpose

Workspace memory is the durable, agent-facing state of a Fleet Pi project. It
lives as reviewable Markdown under `agent-workspace/`, not in the chat
transcript, the browser, or a database projection. The memory system does three
jobs: it gives every turn a compact orientation, it routes new durable facts to
the narrowest canonical file, and it makes recalled knowledge available before
the agent starts reading files.

The canonical transcript is separate. A Pi JSONL file or a hosted `UserPiDurable`
transcript records what was said; `agent-workspace/memory/` records what should
still be true later. The workspace contract, seeding policy, and section kinds
are defined in [workspace-system](systems--workspace-system) and
[agent-workspace-contract](primitives--agent-workspace-contract).

## Key abstractions

| Abstraction | Role |
| --- | --- |
| Canonical files | Markdown under `agent-workspace/` that humans can review and Git can diff |
| Project memory registry | Five known files in `agent-workspace/memory/project/`: architecture, decisions, preferences, open questions, known issues |
| Orphaned memory | Additional `.md` files in the project memory directory, searchable but not part of the canonical five |
| Memory index | Parsed titles, headings, snippets, and status for each canonical file |
| Recall snippets | Bullet extracts scored against the latest user prompt and injected into `workspace-context` |
| Workspace context message | A synthetic, non-displayed Pi message rebuilt on `before_agent_start` and refreshed on `context` |
| Mutation tier | Free, rationale-required, or protected write boundary enforced by `workspace_write` |
| Projection | A derived, regenerable index of workspace content, never the source of truth |

## How it works

### Boot context and the memory index

The `workspace-context` extension runs on `before_agent_start`. It applies the
Fleet Pi identity, emits the workspace boot rules, reads the first active plan
title, parses project memory, and returns a custom message with
`customType: "workspace-context"` and `display: false`. The message is part of
the model context but is not shown as chat content.

`readProjectMemoryIndex` in `.pi/extensions/lib/workspace-memory-index.ts`
loads the five canonical files, extracts a title, up to four section headings,
and bullet snippets. A file is reported as `missing`, `template only`, `has
content`, or `has content; sections: ...`. Files containing the seeded stub
marker produce no snippets. Other Markdown files in
`agent-workspace/memory/project/` are listed as orphaned memory so they remain
discoverable and can later be synthesized into a canonical file.

### Recall scoring

On the `context` hook, the extension finds the latest user prompt, locates the
most recent `workspace-context` message, and rebuilds only that message. Up to
ten snippets are selected by `selectScoredSnippets`:

1. Lowercase the prompt, remove punctuation, split on whitespace, drop tokens of
   one character, and discard a built-in stop-word list.
2. Scan every bullet snippet in every canonical file.
3. Score a snippet by the number of distinct prompt terms it contains.
4. Sort by descending score, breaking ties by the original file and snippet
   order.
5. Fill remaining slots with unselected snippets in canonical order so the
   message is deterministic when nothing matches.
6. Deduplicate repeated snippets and format each as `- <file key>: <snippet>`.

Duplicate `workspace-context` messages are removed, leaving one retained
message for the turn. This keeps the context window bounded while making the
message prompt-aware.

### Memory write routing

"Remember this" requests go to the narrowest canonical file:

| Fact type | Target |
| --- | --- |
| Stable topology, boundaries, data flow | `agent-workspace/memory/project/architecture.md` |
| A choice with rationale | `agent-workspace/memory/project/decisions.md` |
| A working preference or convention | `agent-workspace/memory/project/preferences.md` |
| An unresolved question or research avenue | `agent-workspace/memory/project/open-questions.md` |
| A defect, friction point, or workaround | `agent-workspace/memory/project/known-issues.md` |

`workspace_write` enforces the mutation tiers, and its tool description directs
normal memory writes to the canonical files. Ad hoc files are allowed only when
the user explicitly asks for one, for temporary harness tests, or for raw
material that will be synthesized later. The write protocol also
tells the agent to inspect canonical memory first and then search the project
memory directory before reporting that a memory is missing.

### Plans, evals, and artifacts

- `agent-workspace/plans/active/` holds current plans; completed and abandoned
  plans keep their outcomes or rationale. `plans/backlog.md` is the future queue.
- `agent-workspace/evals/` holds rubrics for memory quality, memory recall,
  tool use, agentic coding, and regressions. They are protected: changes need an
  explicit override.
- `agent-workspace/artifacts/` holds datasets, diagrams, reports, and traces.
  Artifacts are freely mutable and are previewed through the scoped Artifacts
  panel.
- `agent-workspace/memory/daily/`, `memory/summaries/`, and `memory/research/`
  hold working notes, distilled summaries, and research briefs. Daily memory is
  free; summaries and research require rationale.

### Index and health

Two different indexes exist and should not be confused:

- The runtime `workspace_index` tool returns a read-only map: start files,
  system policies, Pi extension bridges, workspace Pi resources, plans, skills,
  evals, artifacts, scratch, canonical memory status, orphaned memory, missing
  paths, and runtime tools. This is orientation for the model.
- The database projection indexes file content, versions, and semantic records.
  `indexWorkspaceProjection` scans the workspace, hashes content, parses
  supported files, and inserts, updates, reactivates, or tombstones items.
  `agent-workspace/indexes/workspace-projection.sqlite` is derived state. On
  Cloudflare the SQLite projection is unavailable, so workspace health reports a
  degraded projection while the canonical files remain authoritative.

`GET /api/workspace/health` exposes only a small public shape: overall status,
workspace availability, bootstrap completion, and projection status. Detailed
diagnostics stay server-side.

### Browsing memory in the product

The Workspace panel renders the same tree the agent sees, with Markdown preview
for files and explicit states for too-large or unsupported files. The Artifacts
panel is a thin scoped wrapper that points the same tree at the artifacts
directory. Neither panel writes memory; they are read surfaces over the durable
files.

### Self-improvement and review

Self-improvement is allowed but must stay explicit. Every change answers four
questions: what friction triggered it, what changed, how future agents benefit,
and how it can be evaluated. Changes land as normal Git diffs in tracked
Markdown. The policy distinguishes free, rationale-required, and protected
paths, and `workspace_write` rejects writes that skip a required rationale or
touch protected paths without an override.

```mermaid
flowchart TD
    Turn["User turn"] --> Boot["before_agent_start"]
    Boot -->|"read canonical files"| Index["Project memory index"]
    Index --> Msg["workspace-context message"]
    Turn -->|"latest prompt"| Score["Term extraction and snippet scoring"]
    Msg --> Score
    Score -->|"top 10 snippets"| Msg
    Msg --> Model["Pi model context"]
    Model -->|"remember this"| Write["workspace_write"]
    Write -->|"tier check"| Route{"Narrowest canonical file?"}
    Route -->|"project memory"| Project["memory/project/*.md"]
    Route -->|"daily / research / summaries"| Notes["memory notes"]
    Project --> Git["Reviewable Git diff"]
    Notes --> Git
    Project --> Index
    Project --> Projection["Derived workspace projection"]
    Projection --> Health["Workspace health and search"]
```

## Integration points

- `apps/web/src/lib/pi/mode-context-prompts.ts` composes the mode prompt that
  follows the workspace boot section. Mode boundaries are covered in
  [modes-and-plan-mode](features--modes-and-plan-mode).
- `apps/web/src/lib/workspace/bootstrap-agent-workspace.ts` seeds missing stubs
  and computes workspace health without overwriting existing files.
- `apps/web/src/lib/workspace/server.ts` owns tree, file, item, search, and
  reindex behavior for the Workspace panel.
- `apps/web/src/lib/db/workspace-indexer.ts` and
  `apps/web/src/lib/db/workspace-projection.ts` maintain derived index state.
- `.pi/extensions/workspace-context.ts`, `.pi/extensions/workspace-index.ts`, and
  `.pi/extensions/workspace-write.ts` are the runtime bridge between Pi turns
  and the durable workspace. Extension loading is described in
  [extensions](systems--extensions).
- Daytona mounts only `agent-workspace/` at the sandbox workspace path, so the
  same memory files travel with the user's sandbox.

## Key source files

| File | Role |
| --- | --- |
| `agent-workspace/AGENTS.md` | Always-injected workspace operating constraints and navigation map |
| `agent-workspace/ARCHITECTURE.md` | Layering, mutation tiers, evolution mechanisms, invariants |
| `agent-workspace/index.md` | Human-readable map of the workspace |
| `agent-workspace/manifest.json` | Canonical section registry and scratch policy |
| `agent-workspace/system/workspace-policy.md` | Write boundaries and routing rules |
| `agent-workspace/system/self-improvement-policy.md` | Four-question self-improvement protocol |
| `.pi/extensions/lib/workspace-memory-index.ts` | Memory parsing, status formatting, stop words, recall scoring |
| `.pi/extensions/workspace-context.ts` | Boot message, active plan injection, context rewrite |
| `.pi/extensions/workspace-index.ts` | Read-only workspace map tool |
| `.pi/extensions/workspace-write.ts` | Tier-enforcing durable write tool |
| `packages/hax-design/src/components/fleet-pi/pi/workspace-panel.tsx` | Workspace tree and Markdown preview |
| `packages/hax-design/src/components/fleet-pi/pi/artifacts-panel.tsx` | Artifacts-scoped workspace panel |
| `apps/web/src/lib/db/workspace-indexer.ts` | Projection scan and apply plan |
| `apps/web/src/lib/db/workspace-projection.ts` | Projection schema, migrations, queries |
| `apps/web/src/routes/api/workspace/health.ts` | Public workspace health endpoint |

## Entry points for modification

- Change recall behavior in `.pi/extensions/lib/workspace-memory-index.ts`; update
  `apps/web/src/lib/pi/workspace-memory-index.spec.ts` with the new scoring or
  formatting cases.
- Change boot context, active plan display, or identity handling in
  `.pi/extensions/workspace-context.ts`.
- Change write boundaries in `.pi/extensions/lib/mutation-tier.ts` and keep
  `agent-workspace/system/workspace-policy.md` in sync.
- Add a canonical memory file only by updating both the policy and
  `CANONICAL_PROJECT_MEMORY_FILES`; otherwise it appears as orphaned memory.
- Change workspace panel presentation in
  `packages/hax-design/src/components/fleet-pi/pi/workspace-panel.tsx`, not in
  the app routes.
- Change projection behavior in `apps/web/src/lib/db/workspace-indexer.ts` and
  `apps/web/src/lib/db/workspace-projection.ts`.

## Related links

- [Workspace system](systems--workspace-system)
- [Agent workspace contract](primitives--agent-workspace-contract)
- [Extensions](systems--extensions)
- [Modes and plan mode](features--modes-and-plan-mode)
- [Resource browser](features--resource-browser)
- [Settings and providers](features--settings-and-providers)
