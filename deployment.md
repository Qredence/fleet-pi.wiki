# Deployment

## Vercel deployment

The `fleet-pi-web` Vercel project builds from `apps/web`. The build runs `NITRO_PRESET=vercel pnpm build:vercel` which packages TanStack Start output into `.vercel/output` via `apps/web/scripts/build-vercel-output.mjs`.

### Required environment variables

| Variable | Purpose |
|---|---|
| `BETTER_AUTH_SECRET` | Auth secret |
| `BETTER_AUTH_URL` | Deployment URL |
| `BETTER_AUTH_TRUSTED_ORIGINS` | CORS origins |
| `FLEET_PI_AUTH_DATABASE_URL` | Auth database (Neon Postgres) |
| `FLEET_PI_CHAT_DATABASE_URL` | Chat mirror database |

### Preview deployments

Feature-branch previews need `BETTER_AUTH_SECRET`, `FLEET_PI_AUTH_DATABASE_URL`, and `FLEET_PI_CHAT_DATABASE_URL` scoped to Preview. The `FLEET_PI_DEPLOYMENT_TRUST_ZONE` variable controls whether auth is enforced.

## Local development

```zsh
pnpm dev
```

Opens at http://localhost:3000. No auth required in local development. No Neon or Daytona required unless specifically testing those features.

## CI/CD

CI runs on GitHub Actions with Blacksmith 4-vCPU runners. The pipeline includes:

- Lint, typecheck, syncpack (parallel)
- Tests (after lint + typecheck)
- Build (after lint + typecheck)
- Knip, jscpd, tech-debt scanning (parallel)
- AGENTS.md validation
- Vercel release gate (builds with Vercel preset and verifies deployment readiness)
