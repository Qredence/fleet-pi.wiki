# Workspace packages

Fleet Pi is a pnpm monorepo with two shared packages under `packages/`: `@workspace/hax-design` and `@workspace/pi-protocol`. These packages are consumed by the web app at `apps/web` and must not depend on application-specific modules.

## Purpose

Separating UI components and wire protocol types into their own packages enables:

- A strict adapter boundary between the server (Pi runtime integration) and the client (React UI).
- Independent type checking, testing, and versioning for protocol types.
- A single source of truth for the chat wire format shared between the chat API route, the browser chat client, and UI components.

## Directory layout

```
packages/
├── hax-design/        @workspace/hax-design  -- UI library
│   ├── src/
│   │   ├── components/   agent-elements, fleet-pi, openui, primitives
│   │   ├── hooks/        React hooks
│   │   ├── lib/          Utilities (layout-constants, chat-helpers, canvas-utils)
│   │   └── styles/       Tailwind globals.css, design tokens
│   └── package.json
└── pi-protocol/        @workspace/pi-protocol  -- wire types
    ├── src/
    │   ├── chat-types.ts          Core ChatMessage, ChatToolPart types
    │   ├── chat-protocol.ts       Full API request/response/event types
    │   ├── chat-protocol.zod.ts   Zod schemas for all protocol types
    │   ├── model-patterns.ts      Model matching and glob pattern logic
    │   ├── provider-catalog.ts    Provider credential definitions
    │   ├── openui-prompt.ts       OpenUI Lang prompt builder
    │   └── openui-signatures.ts   Generated OpenUI component signatures
    └── package.json
```

## Key abstractions

### @workspace/hax-design

The UI library containing all React components used by Fleet Pi. It follows a shadcn-style registry pattern with Base UI primitives, agent chat surfaces (agent-elements), Fleet Pi layout and panels (fleet-pi), and generative UI rendering (openui). All Fleet Pi components live in this package; the app may only compose them.

### @workspace/pi-protocol

The type-and-schema package shared between the server and browser. It defines everything needed to communicate over the chat wire: message structures, stream event types, settings shapes, model selection, provider credentials, and Zod schemas that validate both client requests and server responses. Server and client code both import from this package.

## The adapter rule

Server code must import from `@workspace/pi-protocol` only, never from `@workspace/hax-design`. The pi-protocol package has zero React dependencies. Application routes compose hax-design components but must not import protocol types from hax-design or pi-protocol re-exports that are not part of the formal API.

| Importer | Allowed packages | Disallowed |
|---|---|---|
| `apps/web/src/routes/` | `@workspace/hax-design`, `@workspace/pi-protocol` | Direct imports from `packages/` |
| `apps/web/src/lib/pi/` (server) | `@workspace/pi-protocol` | `@workspace/hax-design` |
| `apps/web/src/lib/pi/` (client) | `@workspace/pi-protocol`, `@workspace/hax-design` | -- |
| `packages/hax-design/src/` | `@workspace/pi-protocol` | React app internals |
| `packages/pi-protocol/src/` | zod, `@openuidev/lang-core` | React, hax-design |

## Integration points

- **Chat API route** (`apps/web/src/routes/api/chat.ts`) serializes and deserializes pi-protocol types, imports nothing from hax-design.
- **Browser chat client** (`apps/web/src/lib/pi/chat-client.ts`) processes NDJSON stream events using pi-protocol types.
- **FleetPiAgentChat** composes agent-elements components from hax-design and wires them to the chat protocol.
- **Settings UI** uses pi-protocol types (`ChatPiSettings`, `ChatProviderInfo`) through hax-design's `settings-dialog.tsx`.

## Entry points for modification

| File | What to change |
|---|---|
| `packages/hax-design/src/components/fleet-pi/` | Fleet Pi-specific chat, layout, settings, panel components |
| `packages/hax-design/src/components/agent-elements/` | Generic agent chat components (message list, input bar, tools) |
| `packages/hax-design/src/components/openui/` | OpenUI Lang renderer and library components |
| `packages/hax-design/src/styles/globals.css` | Theme variables, Tailwind config, CSS imports |
| `packages/pi-protocol/src/chat-protocol.ts` | Add or modify API types |
| `packages/pi-protocol/src/chat-protocol.zod.ts` | Add or modify Zod validation schemas |
| `packages/pi-protocol/src/provider-catalog.ts` | Add or modify LLM provider entries |
| `packages/pi-protocol/src/openui-signatures.ts` | Regenerate with `pnpm generate:openui-signatures` |

## See also

- [hax-design](packages--hax-design) -- detailed component inventory
- [pi-protocol](packages--pi-protocol) -- type reference and export map
- [Primitives](primitives) -- core domain objects shared across systems
- [Architecture](overview--architecture) -- system design and data flow
- [Glossary](overview--glossary) -- terminology
