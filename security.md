# Security

## Authentication

Fleet Pi uses **Better Auth** for multi-user authentication on Vercel deployments. Local development keeps anonymous chat on routes that do not mutate shared session state.

On Vercel, session-scoped chat endpoints require Better Auth: `/api/chat`, session management endpoints, and `PATCH /api/chat/settings`. The `FLEET_PI_DEPLOYMENT_TRUST_ZONE` environment variable controls whether auth enforcement is active.

## Credential management

Provider credentials (LLM API keys) are managed through Pi's provider auth system:
- **Local development**: Environment variables (`.env`) or Pi auth storage
- **Vercel**: Encrypted Neon Postgres BYOK via `pi_user_providers` table
- **Daytona**: Per-user BYOK API key stored in `pi_user_providers`; org-level `DAYTONA_API_KEY` is the local dev fallback only

## Neon RLS

User-scoped Row-Level Security (RLS) applies to `pi_*` mirror tables via `app.current_user_id`. Better Auth tables (`user`, `session`, `account`, `verification`) must not use RLS -- the auth migration chain disables RLS and grants `fleet_pi_app` DML.

## Session ownership

Mirror ownership uses `fleet_pi_check_session_owner` (SECURITY DEFINER) so RLS cannot hide foreign-owned rows. Session tombstones quarantine orphaned sessions for review.

## Sandbox isolation

Daytona sandboxes run in isolated Debian containers. The durable volume mounts only the `agent-workspace/` directory (sparse-seeded from git), never the full repository. Secrets are synced via the Daytona Secrets API with host allowlists.
