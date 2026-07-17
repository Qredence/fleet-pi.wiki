# Background

## Design decisions

### Why Pi instead of Vercel AI SDK

The chat backend uses `@earendil-works/pi-coding-agent` instead of the Vercel AI SDK. Pi provides a persistent session model with JSONL files, built-in tool execution, and an extension system. This allows sessions to survive server restarts and tool runs to be reviewed in Git.

### Why agent-workspace over cloud state

`agent-workspace/` stores memory, plans, skills, and artifacts as reviewable files in the repository. This makes agent state Git-native: you can diff plans, review memory changes, and commit workspace updates alongside code changes.

### Why hax-design separation

All UI lives in `@workspace/hax-design` to enforce a clean boundary between route adapters and UI components. No app-local React components are allowed -- the app composes hax-design exports. This keeps the UI surface unified and testable.

### Why JSONL as source of truth

Pi sessions are JSONL files on the server filesystem. The optional Neon Postgres mirror is a queryable copy, not the source of truth. Mirror failures must not break chat streaming. This design prioritizes reliability over queryability.

## Pitfalls and danger zones

- **Modifying `.wiki-meta.json` manually**: The page order array controls the sidebar. Always regenerate it after adding or removing pages.
- **Adding app-local React components**: All UI must go in hax-design. App-local components create inconsistencies and bypass the design system.
- **Importing server modules from browser code**: The adapter rule (server imports pi-protocol, routes compose hax-design) prevents server-only dependencies from leaking into the client bundle.
