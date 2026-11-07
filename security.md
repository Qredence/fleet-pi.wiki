# Security

Fleet Pi runs agent tools on a server and stores conversation data for signed-in users. Its security model assumes a hostile network, untrusted model output, and explicit per-user isolation. The hosted deployment fails closed: missing auth, missing ownership, or a misconfigured preview stops the request instead of degrading to anonymous access.

## Trust boundaries

```mermaid
graph LR
    Browser[Browser] -->|cookie or Bearer JWT| Worker[Cloudflare Worker]
    Worker -->|user id| DO[UserPiDurable]
    Worker -->|RLS + fleet_pi_app| Neon[(Neon Postgres)]
    DO -->|BYOK sandbox credentials| Daytona[Daytona sandbox]
    Worker -->|gateway token| Gateway[Neon AI Gateway]
    Worker -->|tool calls| Project[Project and agent-workspace files]
```

| Boundary | Control |
| --- | --- |
| Browser to Worker | Session cookie or JWKS-verified Bearer JWT; CSRF on cookie-based mutating routes |
| Worker to Neon | Non-owner `fleet_pi_app` role; RLS with `FORCE ROW LEVEL SECURITY`; transaction-scoped `app.current_user_id` |
| Worker to Durable Object | Auth-derived user id; DO binding, not a public URL |
| Worker to Daytona | Per-user BYOK credentials; no org key fallback on Workers |
| Worker to model providers | User BYOK or platform Gateway; org LLM keys scrubbed |
| Agent tools to filesystem | Project/workspace root confinement; read-only policy in Plan mode |

## Authentication

Two backends are supported, selected in `apps/web/src/lib/auth/auth-mode.ts`:

- **Neon Managed Auth** when `NEON_AUTH_BASE_URL` or `NEON_AUTH_URL` is set. Clients use the same-origin `/api/auth` proxy, so cookies stay first-party. Bearer JWTs are verified against JWKS and the configured issuer in `apps/web/src/lib/auth/jwt-verify.ts`.
- **Local Better Auth** when no Neon Auth URL is set. It uses SQLite under `.fleet/auth.sqlite` and is intended for local development.

Anonymous chat and workspace access is allowed only when the app is not a hosted deployment and no Neon Auth URL is configured. `FLEET_PI_CHAT_RUNTIME_REQUIRE_AUTH=1` forces auth in any environment.

`BETTER_AUTH_SECRET` remains required on Cloudflare for BYOK encryption, even when Neon Managed Auth handles sign-in. The cookie secret prefers `NEON_AUTH_COOKIE_SECRET`.

## Chat authorization

`withAuthenticatedChatRequest` in `apps/web/src/lib/auth/chat-api-auth.ts` is the single gate for session-scoped chat APIs. It resolves the session from a Bearer token or cookies and rejects missing auth with `401`.

Ownership is enforced separately:

- `enforceChatSessionOwnership` checks the mirror by session id or session file. A JSONL path that does not resolve must either not exist or be a user-scoped ephemeral path.
- `enforceRunOwnership` checks `pi_runs` for run-scoped reads.
- `assertMirrorOwnerForPersistence` rejects writes without an authenticated user on hosted deployments.

A mismatch returns `403` without revealing whether the row exists.

## Postgres isolation

The schema in `apps/web/src/lib/db/chat-postgres-schema.ts` enforces:

- `FORCE ROW LEVEL SECURITY` on `pi_sessions`, `pi_session_entries`, `pi_runs`, `pi_run_events`, `pi_tool_executions`, `pi_user_providers`, and `pi_user_settings`.
- Policies compare `user_id` to `current_setting('app.current_user_id', true)`.
- Ownership probes (`fleet_pi_check_session_owner`, `fleet_pi_lookup_session_id_by_file`) are SECURITY DEFINER functions restricted to `fleet_pi_app`.
- The Data API stays disabled (`dataApi: false` in `neon.ts`). `authenticated` and `anonymous` grants on `pi_*` are revoked and must stay revoked.

Migration runner code is in `apps/web/src/lib/db/chat-migrations.ts` and the many `chat-postgres-*.ts` modules. Run `pnpm chat:migrate` after schema, ownership, or grant changes. `pnpm verify-deployment-readiness` fails if the Data API roles still hold privileges.

## Secrets and credentials

### BYOK provider keys

`apps/web/src/lib/auth/crypto.ts` encrypts API keys with AES-GCM using `BETTER_AUTH_SECRET`. Encrypted rows live in `pi_user_providers`. Decryption happens only inside the server process that needs the key. Keys are never logged, never returned by the provider list endpoint, and never included in diagnostics.

### Org keys on Workers

On a hosted deployment, organization LLM keys such as `GEMINI_API_KEY`, `OPENROUTER_API_KEY`, and `HF_TOKEN` are scrubbed from the process so agent bash and tools cannot read them. Hosted chat uses user BYOK or the platform Neon AI Gateway. Gateway credentials are not user-editable and do not appear in Settings.

### Sandbox keys

On Cloudflare, user sandboxes use only the user's Daytona key stored in `pi_user_providers`. Org `DAYTONA_API_KEY` never backs a user sandbox. The local runtime may use an env key when no user key exists. Volume names are `fleet-pi-ws-{userId}` and mount only at `/home/daytona/agent-workspace`.

## Tool confinement

- File tools and bash `cwd` stay inside the active project or workspace root.
- Workspace APIs reject paths outside `agent-workspace/`; the contract is in `apps/web/src/lib/workspace/workspace-contract.ts`.
- Plan mode cannot use mutating tools. Harness mode cannot use general `edit` or `write`.
- Bash in Plan and Harness modes is filtered by `apps/web/src/lib/pi/command-policy.ts`. Blocked constructs include command separators, command substitution, redirects, `bash -c`, `node -e`, `python -c`, mutating commands, network tools, and write-oriented git/package-manager subcommands.
- `fetch_content` is Agent and Harness only because it can clone into `/tmp`. Private-network URL blocking lives in `.pi/extensions/lib/url-security.ts`.

## PII and logging

`sanitizePii` in `apps/web/src/lib/pii/sanitizer.ts` removes email addresses and phone numbers from user prompts before logging or forwarding. Request logs are structured Pino records with a request id. Do not add message bodies, tool output, provider keys, cookies, or JWTs to logs.

## Child-process PATH hardening

`scripts/verify-neon-backend.mjs` shells out to `neon` and `pnpm`. A caller-supplied `PATH` could otherwise select a different binary inside a script that runs during the release gate.

The script deletes the inherited `PATH` from the child environment, rebuilds it from a fixed directory list, and resolves each pinned binary to an absolute path with `resolveBinary` before calling `execFileSync`. The comment in the source states the reason directly: a bare name is still resolved through `PATH`, so rebuilding the variable is not enough on its own.

## CSRF, rate limits, and webhooks

- Cookie-based workspace reindex requires a CSRF token from `GET /api/workspace/reindex`.
- Sandbox settings POST validates CSRF locally.
- Reindex is limited to 5 requests per 60 seconds per user and returns `429` beyond that.
- The Worker applies named rate limits to sign-in (10 per 60 seconds) and chat start (30 per 60 seconds).
- `POST /api/webhooks/daytona` requires a valid `DAYTONA_WEBHOOK_SECRET` signature; it returns `503` when the secret is unset and `401` when invalid.

## Preview isolation

`apps/web/src/lib/deployment/preview-worker-isolation.ts` and `readiness.ts` enforce:

- `FLEET_PI_DEPLOYMENT_TRUST_ZONE=preview` on preview Workers.
- A preview database marker distinct from production.
- Explicit `BETTER_AUTH_URL` and trusted origins.
- Auth hostnames that embed the preview endpoint id.

`assertDeploymentReadyOnBoot()` runs before serving auth so a misconfigured deployment fails at boot.

## Known advisories

`pnpm-workspace.yaml` tracks security floors for transitive dependencies, including the accepted `braces` advisory (GHSA-vfj7-8cjw-p6xm) that has no patched release. Each override has a reason and a review date. Report vulnerabilities according to `SECURITY.md`; do not open a public issue for an unpatched flaw.

## Related pages

- [Auth and tenancy](systems--auth-and-tenancy)
- [Sandboxing](systems--sandboxing)
- [Deployment](deployment)
- [Patterns and conventions](how-to-contribute--patterns-and-conventions)
- [Configuration reference](reference--configuration)
