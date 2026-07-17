# Glossary

| Term | Definition |
|---|---|
| **Agent mode** | Chat mode where Pi has full access to read, write, edit, and bash tools. |
| **agent-workspace** | A directory in the repo root that stores durable agent state: memory, skills, plans, artifacts. |
| **Plan mode** | Read-only chat mode that produces numbered plans and asks clarifying questions. |
| **Pi** | The AI coding agent runtime (`@earendil-works/pi-coding-agent`) that powers Fleet Pi. |
| **NDJSON** | Newline-delimited JSON -- the stream format for chat events. |
| **JSONL session** | A persistent Pi session stored as newline-delimited JSON on the server filesystem. |
| **hax-design** | The shared UI package (`@workspace/hax-design`) with all Fleet Pi components. |
| **pi-protocol** | The shared types package (`@workspace/pi-protocol`) with chat wire types and Zod schemas. |
| **Daytona** | A platform for per-user isolated Debian containers that can run Pi tool calls. |
| **Better Auth** | Authentication framework for multi-user login on Vercel. |
| **OpenUI** | An inline generative UI system that renders React components from Pi's `openui` blocks. |
| **Discrete tabs** | Pill-shaped tab triggers in the right panel (Pi Resources, Workspace, Artifacts). |
| **Quiet chrome** | Design principle: inactive chrome uses `bg-sidebar` with subdued text, active chrome moves to `bg-background`. |
