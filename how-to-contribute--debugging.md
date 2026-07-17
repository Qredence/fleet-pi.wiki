# Debugging

## Logs

Structured logging goes through `apps/web/src/lib/logger.ts`. In development, logs appear in the terminal running `pnpm dev`.

## Common issues

- **Session not found**: Check that the `sessionFile` path in localStorage points to a valid file under `.fleet/sessions/`. Corrupted localStorage entries silently start a fresh session.
- **Stream stalls after provider change**: If you switch models or providers mid-session, the Pi runtime may need to start a new session to pick up the new configuration. Try starting a fresh chat.
- **Daytona sandbox not ready**: Sandbox provisioning can take 10-30 seconds. Check the server logs for sandbox creation status. The chat stream does not block on cold sandbox creation.
- **Vite HMR restarts on .env change**: The Vite config ignores `.env` files in `server.watch` so credential saves do not restart the dev server mid-request.

## Troubleshooting runbook

See `docs/runbooks.md` for detailed troubleshooting procedures.
