# Maintainers

Active contributors: Zachary Bensalem

Fleet Pi is maintained by Zachary Bensalem under the GitHub handle `@Zochory`. `.github/CODEOWNERS` names `@Zochory` as the fallback owner for the whole repository and as the required reviewer for auth, RLS, trust-zone, session factory, migration, and CI paths.

## Ownership

| Area | Owner | Notes |
| --- | --- | --- |
| Whole repository | `@Zochory` | CODEOWNERS global fallback |
| `apps/` | `@Zochory` | Application code |
| `packages/` | `@Zochory` | Shared UI and protocol packages |
| `apps/web/src/lib/auth/` | `@Zochory` | Explicit review required |
| `apps/web/src/lib/deployment/trust-zone.ts` | `@Zochory` | Explicit review required |
| `apps/web/src/lib/pi/runtime/session-factory.ts` | `@Zochory` | Explicit review required |
| `apps/web/src/lib/db/migrations/` | `@Zochory` | Database and RLS changes |
| `scripts/auth-migrate.sh`, `scripts/verify-auth-role.sql` | `@Zochory` | Auth and role verification |
| `.github/` | `@Zochory` | CI and release workflows |

The bus factor is one. Changes to auth, RLS, deployment trust zones, and migrations should be written so another maintainer can review them without oral context: link the ADR, state the failure mode, and include the verification command.

## Decision authority

Architecture decisions follow ADR 0005:

1. Executable types, schemas, manifests, and runtime behavior define the implementation contract.
2. Accepted ADRs define binding architectural decisions. A change to an accepted ADR requires a new ADR that supersedes it.
3. `CONTEXT.md` defines vocabulary but does not replace contracts or ADRs.
4. `agent-workspace/memory/project/decisions.md` is operational recall, not an amendment.
5. Wiki pages explain; they do not compete with the sources above.

For a change that alters canonical state, hosting, auth, storage, or the chat protocol, open an ADR before implementation. For a local refactor that preserves behavior, a normal pull request is enough.

## Contribution flow

1. Open an issue or discussion before a large change.
2. Keep the change focused. Separate refactors from behavior changes.
3. Run the narrow validation lane for the affected area.
4. Update docs when setup, workflows, or public behavior changes.
5. Request review from `@Zochory`. CODEOWNERS requires it on the sensitive paths above.

The repository uses squash-style merge commits with conventional prefixes (`feat`, `fix`, `refactor`, `chore`, `docs`, `test`). Recent history is the style reference.

## Validation expectations

| Change | Minimum checks |
| --- | --- |
| Web app code | `pnpm --filter web test`, `pnpm typecheck` |
| UI package | `pnpm --filter @workspace/hax-design test`, `pnpm lint` |
| Protocol | `pnpm --filter @workspace/pi-protocol test`, `pnpm typecheck` |
| Any TypeScript | `pnpm lint`, `pnpm typecheck` |
| Dependencies | `pnpm syncpack`, `pnpm knip`, affected build |
| Worker routing or bindings | `pnpm build:cloudflare`, `pnpm verify-deployment-readiness` |
| Agents or skills | `pnpm validate-agents-md` |
| OpenUI signatures | `pnpm generate:openui-signatures` |
| Generated docs | `pnpm generate:docs` |

The full CI matrix is in `.github/workflows/ci.yml`: setup, lint, typecheck, syncpack, test, build, knip, jscpd, tech-debt, agents-md validation, e2e smoke, and the Cloudflare release gate. CircleCI mirrors those gates in `.circleci/config.yml` and adds the deployment-readiness job.

## Release process

- Releases are tags on `main`. The latest tag at the time of this wiki is `v0.5.7` (2026-07-30).
- Deployment uses `pnpm build:cloudflare` and `wrangler deploy`, gated by `pnpm verify-deployment-readiness`.
- GitHub Actions auto-deploys the Worker on every `main` push through `.github/workflows/cloudflare.yml`.
- CircleCI adds a separate, approval-gated production redeploy that records a deployment for tracking and rollback. It never runs unattended, so it cannot race the GitHub Actions deploy. It deploys the approved commit, which may not be `HEAD`.
- Rollback uses `.circleci/rollback.yml`, which runs `wrangler rollback <version> --name fleet-pi-web --yes` and needs the `fleet-pi-deploy` context.
- The release runbook is `docs/runbooks/deployment-release-gate.md`.
- Migrations are separate from provisioning: `pnpm neon:deploy` provisions Managed Auth and AI Gateway; `pnpm auth:migrate` and `pnpm chat:migrate` apply schema and grants.
- Owner-only repair tools (`quarantine-orphan-sessions`, `remap-auth-user-ids`) require dry-run output and explicit approval before `--purge`.

## Security reports

Do not open a public issue for a vulnerability. Use GitHub private vulnerability reporting if enabled, or contact the maintainer privately through GitHub with a description, affected paths, reproduction steps, and any mitigation tested.

The security policy aims to acknowledge reports within three business days. Only `main` is supported; older tags and forks are unsupported unless a maintainer says otherwise. `SECURITY.md` records the accepted `braces` advisory.

## Where to ask

| Topic | Place |
| --- | --- |
| Bug or feature | GitHub issue |
| Security | Private vulnerability report |
| Architecture proposal | Issue with an ADR draft |
| Contribution questions | Issue or discussion before a large PR |
| Operational incident | Follow `docs/runbooks/deployment-release-gate.md` and the monitoring page |

## Related pages

- [How to contribute](how-to-contribute)
- [Development workflow](how-to-contribute--development-workflow)
- [Testing](how-to-contribute--testing)
- [Security](security)
- [Deployment](deployment)
- [Background: design decisions](background--design-decisions)
