# Maintainers

Fleet Pi is effectively a one-maintainer repository. `.github/CODEOWNERS` assigns every path to `@Zochory`, and git history agrees: Zachary Bensalem authored the vast majority of commits in every subsystem.

Bots are excluded from this page. Dependency updates arrive from `dependabot[bot]`, and a handful of commits carry AI-agent author names (`Amp`, `Cursor Agent`, `copilot-swe-agent[bot]`).

## Ownership map

| Subsystem | Official owners (CODEOWNERS) | Recent contributors (git history) | Last activity |
| --- | --- | --- | --- |
| Repository (fallback) | `@Zochory` | Zachary Bensalem | 2026-12-09 |
| `apps/web` | `@Zochory` | Zachary Bensalem | 2026-12-09 |
| `apps/web/src/lib/pi` | `@Zochory` | Zachary Bensalem | 2026-12-08 |
| `apps/web/src/lib/db` | `@Zochory` | Zachary Bensalem | 2026-11-11 |
| `apps/web/src/lib/daytona` | `@Zochory` | Zachary Bensalem | 2026-11-11 |
| `apps/web/src/lib/workspace` | `@Zochory` | Zachary Bensalem | 2026-11-11 |
| `apps/web/src/lib/auth` | `@Zochory` | Zachary Bensalem | 2026-11-11 |
| `apps/web/src/lib/deployment/trust-zone.ts` | `@Zochory` | Zachary Bensalem | 2026-11-11 |
| `apps/web/src/lib/pi/runtime/session-factory.ts` | `@Zochory` | Zachary Bensalem | 2026-11-11 |
| `packages/hax-design` | `@Zochory` | Zachary Bensalem, dependabot | 2026-12-09 |
| `packages/pi-protocol` | `@Zochory` | Zachary Bensalem | 2026-11-11 |
| `.pi/extensions` | `@Zochory` | Zachary Bensalem | 2026-11-11 |
| `.github/` (CI/CD) | `@Zochory` | Zachary Bensalem | 2026-12-09 |
| `.circleci/` | `@Zochory` | Zachary Bensalem | 2026-11-11 |
| Security-critical paths | `@Zochory` | Zachary Bensalem | 2026-11-11 |

Last activity is the date of the most recent commit touching that path on `main`.

## Security-critical review list

`.github/CODEOWNERS` singles out paths where a mistake has outsized consequences. Treat changes there as requiring explicit review even though the owner is the same person:

- `apps/web/src/lib/auth/` for auth backend selection, JWT verification, CSRF, BYOK crypto
- `apps/web/src/lib/deployment/trust-zone.ts` for environment classification
- `apps/web/src/lib/pi/runtime/session-factory.ts` for session construction and provider auth
- `scripts/auth-migrate.sh` and `scripts/verify-auth-role.sql` for role and grant verification
- `apps/web/src/lib/db/migrations/` for the migration directory named in CODEOWNERS, though current migrations live as `apps/web/src/lib/db/chat-postgres-*.ts` modules registered in `chat-migrations.ts`
- `.github/` holds workflows and secrets

## Practical consequence

With one maintainer, there is no review redundancy. The repo compensates with automation: `pnpm validate-agents-md`, `knip`, `jscpd`, `syncpack`, the ESLint/Prettier guard, the OpenAPI drift check, the deployment-readiness gate, and CircleCI's automatic production deploy on `main`. If you are contributing, expect those gates to be the reviewer.

Related: [How to contribute](how-to-contribute) · [Security](security) · [Deployment](deployment)
