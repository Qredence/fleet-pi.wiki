# API endpoints

## Chat endpoints

All chat endpoints are implemented in `apps/web/src/routes/api/chat/`.

| Method | Route | Purpose |
|---|---|---|
| POST | `/api/chat` | Send a message, stream NDJSON response |
| GET | `/api/chat/models` | List available models |
| GET | `/api/chat/resources` | List Pi resources (skills, prompts, extensions) |
| GET | `/api/chat/settings` | Get current Pi settings |
| PATCH | `/api/chat/settings` | Update Pi settings (auth required on Vercel) |
| GET | `/api/chat/providers` | List configured providers |
| POST | `/api/chat/providers` | Save provider credentials |
| GET | `/api/chat/session` | Get current session info |
| GET | `/api/chat/sessions` | List all sessions |
| POST | `/api/chat/new` | Create a new session |
| POST | `/api/chat/resume` | Resume an existing session |
| POST | `/api/chat/abort` | Abort the in-flight turn |
| POST | `/api/chat/question` | Submit a Plan mode question answer |
| GET | `/api/chat/commands` | List slash commands |
| GET | `/api/chat/runs` | List Pi run events |
| GET | `/api/chat/run` | Get a specific Pi run |

## Chat stream protocol

The chat endpoint streams newline-delimited JSON (NDJSON) with `Content-Type: application/x-ndjson`. Each line is a `ChatStreamEvent` object:

```typescript
{ type: "start", sessionFile: string, sessionId: string }
{ type: "delta", content: string }
{ type: "thinking", content: string }
{ type: "tool", toolCall: ToolCall, result?: ToolResult }
{ type: "state", agentState: string }
{ type: "plan", plan: Plan }
{ type: "queue", queuedCount: number }
{ type: "done", message: ChatMessage }
{ type: "error", error: string }
```

## Workspace endpoints

| Method | Route | Purpose |
|---|---|---|
| GET | `/api/workspace/tree` | Get the agent-workspace file tree |
| GET | `/api/workspace/file` | Preview a file from agent-workspace |

## Auth endpoints

Better Auth routes under `/api/auth/` for multi-user login. Local dev uses anonymous chat.

## Health endpoint

| Method | Route | Purpose |
|---|---|---|
| GET | `/api/health` | Returns `{"status":"ok"}` |
