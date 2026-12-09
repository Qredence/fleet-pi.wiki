# Features

Active contributors: Zachary Bensalem

Fleet Pi's user-visible surface is a chat workspace: one transcript, a composer, a right-side panel, and a settings dialog. Everything below is reachable from `apps/web/src/routes/index.tsx`, which composes exports from `@workspace/hax-design` and wires the client hooks in `apps/web/src/lib/pi/`.

## Purpose

This index maps each capability to its page, its primary entry point, and the surface it appears on. It is a router, not a tutorial; each linked page explains behavior, state, and failure modes.

## Capability map

| Feature | What the user gets | Entry point | Page |
| --- | --- | --- | --- |
| Chat | Streaming conversation with Pi, persisted sessions, follow-ups, stop, fork | `/api/chat`, `apps/web/src/lib/pi/use-pi-chat.ts` | [Chat](features--chat) |
| Modes and plan mode | Agent, Plan (read-only), Harness; numbered plans with execute/refine decisions | `apps/web/src/lib/pi/mode-context-prompts.ts`, `apps/web/src/lib/pi/plan-mode.ts` | [Modes and plan mode](features--modes-and-plan-mode) |
| Settings and providers | BYOK credentials, curated model list, agent loop, resources, sandbox key | `/api/chat/settings`, `/api/chat/providers`, `/api/chat/models` | [Settings and providers](features--settings-and-providers) |
| Resource browser | Pi Resources, Workspace, and Artifacts tabs plus a resizable canvas | `/api/chat/resources`, `/api/workspace/*` | [Resource browser](features--resource-browser) |
| Workspace memory | Prompt-aware recall from canonical project memory; "remember this" writes | `agent-workspace/memory/project/`, `.pi/extensions/workspace-context.ts` | [Workspace memory](features--workspace-memory) |
| OpenUI | Interactive cards, tables, metrics, and buttons rendered inside assistant messages | `packages/hax-design/src/components/openui/` | [OpenUI](features--openui) |
| Web access and subagents | `web_fetch`, web search tools, the `subagent` tool, HTTPS MCP servers | `.pi/extensions/web-fetch.ts`, `.pi/extensions/vendor/subagents/` | [Web access and subagents](features--web-and-subagents) |

## How it works

```mermaid
graph LR
    Shell["routes/index.tsx"]
    Shell --> ChatHook["usePiChat"]
    Shell --> Panel["RightPanelProvider"]
    Shell --> Settings["SettingsDialog"]
    ChatHook --> API["/api/chat NDJSON"]
    ChatHook --> ChatPanel["ChatPanel → FleetPiAgentChat"]
    ChatPanel --> OpenUI["GenerativeTextRenderer"]
    Panel --> Resources["ResourcesPanelContent"]
    Panel --> Workspace["WorkspacePanelContent"]
    Panel --> Artifacts["ArtifactsPanelContent"]
    Settings --> SettingsAPI["/api/chat/settings + providers + models"]
    Resources --> ResourcesAPI["/api/chat/resources"]
    Workspace --> WorkspaceAPI["/api/workspace/*"]
    Artifacts --> WorkspaceAPI
```

The chat column owns the conversation. The right panel owns workspace-scoped reads. Settings owns per-user configuration. They share only the runtime context in `packages/hax-design/src/components/fleet-pi/layout/right-panel-context.tsx` and the protocol types in `@workspace/pi-protocol`.

## Cross-cutting behavior

- **Modes** change the active tool set and the injected mode context message. The mode selector, the command palette, and slash commands (`/model`, `/settings`, `/new`) all change the same shell state.
- **Session identity** is a `sessionFile` plus `sessionId`, or a `durable:` id on hosted deploys. The browser stores only that pointer; the transcript lives on the server. See [Session and run](primitives--session-and-run).
- **Streaming** is newline-delimited JSON where each line is a `ChatStreamEvent`. See [Transcript and events](primitives--transcript-and-events).
- **Durable state** is files under `agent-workspace/`. Panels read it; tools write it. See [Agent workspace contract](primitives--agent-workspace-contract).
- **Providers and models** are resolved from the user's credentials, never from a hard-coded UI list. See [Provider and model](primitives--provider-and-model).

## Integration points

| Direction | Interface |
| --- | --- |
| Routes in | `apps/web/src/routes/index.tsx` builds props and renders `ChatPanel`, `RightPanelShell`, and `SettingsDialog` |
| Protocol in | `ChatMessage`, `ChatStreamEvent`, `ChatResourcesResponse`, `WorkspaceTreeResponse` from `packages/pi-protocol/src/chat-protocol.ts` |
| Server out | Route handlers under `apps/web/src/routes/api/chat/` and `apps/web/src/routes/api/workspace/` |
| Persistence out | Pi JSONL or `UserPiDurable` transcript, plus Neon `pi_user_settings` and `pi_user_providers` |

## Entry points for modification

| Change | Start at |
| --- | --- |
| Add a chat-level control | `packages/hax-design/src/components/fleet-pi/chat/fleet-pi-input-bar.tsx` and the `inputBar` prop in `apps/web/src/routes/index.tsx` |
| Add a right-panel tab | `packages/hax-design/src/components/fleet-pi/layout/right-panel-registry.tsx` |
| Add a settings section | `packages/hax-design/src/components/fleet-pi/pi/settings-sections.ts` and `packages/hax-design/src/components/fleet-pi/pi/settings/settings-dialog-panes.tsx` |
| Add a streamed frame | `packages/pi-protocol/src/chat-protocol.ts`, `packages/pi-protocol/src/chat-protocol.zod.ts`, then the reducer |

## Key source files

| File | Role |
| --- | --- |
| `apps/web/src/routes/index.tsx` | Page shell composition and client wiring |
| `apps/web/src/lib/pi/use-pi-chat.ts` | Chat state, send, stop, resume, fork, question answers |
| `apps/web/src/lib/pi/chat-stream-state.ts` | Pure reducer from stream events to message parts |
| `packages/hax-design/src/components/fleet-pi/chat/fleet-pi-agent-chat.tsx` | Chat slots for text renderer, tool renderer, InputBar |
| `packages/hax-design/src/components/fleet-pi/layout/right-panel-registry.tsx` | Panel definitions |
| `packages/hax-design/src/components/fleet-pi/pi/settings-dialog.tsx` | Settings dialog shell |

Related: [Architecture](overview--architecture) · [Glossary](overview--glossary) · [Web app](apps--web) · [Chat runtime](systems--chat-runtime) · [Systems](systems) · [Primitives](primitives)
