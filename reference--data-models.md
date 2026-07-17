# Data models

## Core protocol types

Defined in `packages/pi-protocol/src/chat-protocol.ts`:

```typescript
interface ChatMessage {
  role: "user" | "assistant";
  content: string;
  parts: MessagePart[];
  metadata?: Record<string, unknown>;
}

type MessagePart =
  | TextPart
  | ToolCallPart
  | ToolResultPart
  | ThinkingPart
  | PlanWritePart
  | QuestionPart;

type ChatStreamEvent =
  | { type: "start"; sessionFile: string; sessionId: string }
  | { type: "delta"; content: string }
  | { type: "thinking"; content: string }
  | { type: "tool"; toolCall: ToolCall; result?: ToolResult }
  | { type: "state"; agentState: string }
  | { type: "plan"; plan: Plan }
  | { type: "queue"; queuedCount: number }
  | { type: "compaction"; status: string }
  | { type: "retry"; attempt: number; maxAttempts: number }
  | { type: "done"; message: ChatMessage }
  | { type: "error"; error: string };
```

## Database tables (Neon mirror)

When `FLEET_PI_CHAT_DATABASE_URL` is set, Fleet Pi mirrors Pi session data into `pi_` prefixed tables:
- `pi_sessions` -- Session metadata and state
- `pi_runs` -- Run events
- `pi_tool_executions` -- Tool call and result data
- `pi_file_mutations` -- File write operations
- `pi_user_providers` -- Encrypted provider credentials (BYOK)
