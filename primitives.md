# Primitives

Active contributors: Zachary Bensalem

These are the domain objects that appear across the app, the runtime, the UI, and the database. Each has one canonical definition and a small number of representations.

| Object | Definition | Canonical store | Primary types |
| --- | --- | --- | --- |
| Session | A persisted conversation identified by a session file and id, or a `durable:` id | Pi JSONL locally, `UserPiDurable` hosted | `ChatSessionMetadata`, `ChatSessionInfo`, `durableSessionId` |
| Run | One streamed execution of a turn | `pi_runs` and the JSONL entries | `ChatRunStopReason`, run records |
| Transcript | The ordered messages and parts of a conversation | JSONL or Durable Object SQLite | `ChatMessage`, `ChatMessagePart` |
| Event | A frame emitted while a run is in progress | NDJSON stream, `pi_run_events` | `ChatStreamEvent` |
| Agent workspace | The durable adaptive-state directory and its contract | `agent-workspace/` files | `WorkspaceManifest`, `WorkspaceSectionDefinition` |
| Provider | A model backend and its credentials | `pi_user_providers`, settings, env | `PiProviderCredentialEntry`, `ChatProviderInfo` |
| Model | A selectable model with a provider, id, and thinking level | Pi `ModelRegistry` and settings | `ChatModelInfo`, `ChatModelSelection` |

## How the objects relate

```mermaid
graph TD
    Workspace[Agent workspace] --> Session[Session]
    Session --> Run[Run]
    Run --> Event[Event]
    Event --> Transcript[Transcript]
    Session --> Transcript
    Provider[Provider] --> Model[Model]
    Model --> Run
    Run --> Workspace
```

A provider and model select the agent. A prompt starts a run. The run emits events, and the final event carries the persisted message. The session groups runs. The workspace is both an input (memory, skills) and an output (plans, artifacts, installed resources).

## Canonical versus derived

The project distinguishes three kinds of state:

- **Canonical:** files the team reviews and reverts. `agent-workspace/` and, locally, the Pi JSONL transcript.
- **Projection:** derived query data. The Neon `pi_*` mirror, `agent-workspace/indexes/`, and browser caches.
- **Transient:** in-memory runtimes, pending questions, queue state, and stream buffers.

A projection may be rebuilt. A transient object may disappear. Only canonical state must survive.

On Cloudflare, the transcript moves from the filesystem to the Durable Object. That object is canonical for hosted sessions, while Neon remains a projection. This is the explicit exception recorded in `docs/adr/0004-user-controlled-transcript-deletion.md`.

## Where each object is defined

Transcript and tool shapes have exactly one definition: `ChatMessage`, `ChatMessagePart`, and `ChatToolPart` come from `packages/pi-protocol/src/chat-types.ts`. `packages/hax-design` no longer carries a local `chat-types.ts`; its agent-elements modules import the protocol types directly, and `packages/hax-design/src/components/agent-elements/types.ts` only declares component prop types such as `AgentChatProps`, `ChatSlots`, and `ModelOption`.

| Object | Type or contract | Implementation |
| --- | --- | --- |
| Session | `packages/pi-protocol/src/chat-protocol.ts`, `apps/web/src/lib/pi/durable/durable-session.ts` | `apps/web/src/lib/pi/server-sessions.ts`, `apps/web/src/lib/pi/durable/user-pi-durable.ts` |
| Run | `apps/web/src/lib/pi/run-provenance.ts` | `apps/web/src/lib/db/provenance-sink.ts` |
| Transcript | `packages/pi-protocol/src/chat-types.ts` | `apps/web/src/lib/pi/server-chat-stream.ts`, `apps/web/src/lib/pi/durable/durable-events.ts` |
| Event | `packages/pi-protocol/src/chat-protocol.ts` | `apps/web/src/lib/pi/chat-stream-state.ts` |
| Workspace | `apps/web/src/lib/workspace/workspace-contract.ts` | `apps/web/src/lib/workspace/bootstrap-agent-workspace.ts` |
| Provider | `packages/pi-protocol/src/provider-catalog.ts` | `apps/web/src/lib/pi/runtime/provider-catalog.ts` |
| Model | `packages/pi-protocol/src/model-patterns.ts` | `apps/web/src/lib/pi/runtime/model-catalog.ts` |

## Related pages

- [Session and run](primitives--session-and-run)
- [Transcript and events](primitives--transcript-and-events)
- [Agent workspace contract](primitives--agent-workspace-contract)
- [Provider and model](primitives--provider-and-model)
