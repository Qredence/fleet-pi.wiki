# API overview

Fleet Pi exposes REST API endpoints under `/api/` for chat, workspace management, authentication, sandbox operations, and health checks.

## Endpoint groups

| Group | Base path | Purpose |
|---|---|---|
| Chat | `/api/chat` | Streaming chat, session management, model/settings/providers |
| Workspace | `/api/workspace` | File tree, file preview, workspace operations |
| Auth | `/api/auth` | Better Auth endpoints (login, callback, session) |
| Sandbox | `/api/sandbox` | Daytona sandbox status and lifecycle |
| Health | `/api/health` | Server health check |
| Webhooks | `/api/webhooks` | External integration webhooks |

See [API endpoints](api--endpoints) for the full route reference.
