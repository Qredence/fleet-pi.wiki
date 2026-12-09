# Primitives

Active contributors: Zachary Bensalem

Primitives are the concepts every other page is built from, in four pages. A session is the durable identity and a run is one streamed turn. A transcript is the message structure plus the event union that mutates it. An agent workspace is the on-disk contract the agent reads and writes. A provider and model pair is what actually answers.

## Purpose

Each primitive page answers three questions: what is the canonical shape, who owns its lifecycle, and what breaks when it changes. The pages are deliberately narrower than the system pages: a system page explains how a subsystem works end to end, a primitive page fixes the vocabulary.

## The four primitives

| Primitive | Canonical shape | Owner | Page |
| --- | --- | --- | --- |
| Session and run | `sessionFile` + `sessionId`, or `durable:` id; one run per streamed turn | `apps/web/src/lib/pi/server-runtime.ts`, `apps/web/src/lib/pi/durable/durable-session.ts` | [Session and run](primitives--session-and-run) |
| Transcript and events | `ChatMessage` with `ChatMessagePart[]`; `ChatStreamEvent` union | `packages/pi-protocol/src/chat-types.ts`, `packages/pi-protocol/src/chat-protocol.ts` | [Transcript and events](primitives--transcript-and-events) |
| Agent workspace contract | Sections, kinds, manifest, mutation tiers, `.fleet` state paths | `apps/web/src/lib/workspace/workspace-contract.ts` | [Agent workspace contract](primitives--agent-workspace-contract) |
| Provider and model | Provider id, model selection, `enabledModels`, credential bundle | `packages/pi-protocol/src/provider-catalog.ts`, `apps/web/src/lib/pi/runtime/model-catalog.ts` | [Provider and model](primitives--provider-and-model) |

## How it works

```mermaid
graph TD
    Session["Session identity"]
    Run["Run (one turn)"]
    Event["ChatStreamEvent"]
    Msg["ChatMessage parts"]
    Provider["Provider and model"]
    Workspace["Agent workspace"]
    Session --> Run
    Provider --> Run
    Workspace --> Run
    Run --> Event
    Event --> Msg
    Msg --> Session
```

A run needs a session to persist into, a provider and model to answer, and a workspace to read and write. It emits events, and events build the transcript the browser renders. The transcript is addressed by the session identity, which is why reloading a page can restore it.

## Reading order

1. [Session and run](primitives--session-and-run) for identity and lifetime.
2. [Transcript and events](primitives--transcript-and-events) for the wire shape.
3. [Agent workspace contract](primitives--agent-workspace-contract) for what the agent may touch.
4. [Provider and model](primitives--provider-and-model) for how a model gets chosen.

## Invariants worth knowing

- **A session id alone is enough to reuse a runtime.** `sessionFile` narrows which file, but the registry keys on the session. See [Session and run](primitives--session-and-run).
- **`durable:` ids never touch the filesystem.** `isDurableSessionId` in `apps/web/src/lib/pi/durable/durable-session.ts` gates every branch.
- **Every request ends with a `done` frame.** `sendTerminalFrame` forces it even on error.
- **The workspace root is allowlisted, not assumed.** `apps/web/src/lib/workspace/workspace-contract.ts` lists sections and kinds; the server resolves paths against them.
- **`enabledModels: []` means deny-all.** Not "use everything".
- **Reasoning effort is part of the model selection**, not a separate call parameter surface.

## Integration points

| Need | Page |
| --- | --- |
| How the local runtime works | [Chat runtime](systems--chat-runtime) |
| How the hosted runtime works | [Durable agent runtime](systems--durable-agent-runtime) |
| How sessions persist | [Session persistence](systems--session-persistence) |
| How the workspace is seeded | [Workspace store and seeding](systems--workspace-store-and-seeding) |
| How the app wires it together | [Web app](apps--web) |
| Wire-level detail | [Pi protocol](packages--pi-protocol) |
| Vocabulary | [Glossary](overview--glossary) |

## Entry points for modification

| Change | Start at |
| --- | --- |
| Session identity or reuse rules | `apps/web/src/lib/pi/server-runtime.ts`, `apps/web/src/lib/pi/durable/durable-session.ts` |
| A message part or stream frame | `packages/pi-protocol/src/chat-types.ts`, `packages/pi-protocol/src/chat-protocol.ts`, then `packages/pi-protocol/src/chat-protocol.zod.ts` |
| A workspace section, kind, or policy | `apps/web/src/lib/workspace/workspace-contract.ts` |
| A provider id or model pattern | `packages/pi-protocol/src/provider-catalog.ts`, `packages/pi-protocol/src/model-patterns.ts` |

## Key source files

| File | Role |
| --- | --- |
| `packages/pi-protocol/src/chat-types.ts` | Message and part types |
| `packages/pi-protocol/src/chat-protocol.ts` | Request, response, event, and settings types |
| `apps/web/src/lib/pi/server-runtime.ts` | Session registry and turn entry |
| `apps/web/src/lib/workspace/workspace-contract.ts` | Workspace sections and kinds |
| `packages/pi-protocol/src/provider-catalog.ts` | Provider catalog |

Related: [Features](features) · [Systems](systems) · [Architecture](overview--architecture) · [Glossary](overview--glossary)
