# Reference

Active contributors: Zachary Bensalem

Lookup material for the values, shapes, and packages Fleet Pi depends on. These pages are descriptive, not normative: if a table here disagrees with a source file, the source file is correct.

## Pages

| Page | Covers |
| --- | --- |
| [Configuration](reference--configuration) | Every environment variable, the Wrangler config, `neon.ts`, Turbo tasks, the pnpm workspace, `.pi/settings.json` semantics, per-user `pi_user_settings` keys, and the seed template policy files |
| [Data models](reference--data-models) | Postgres `pi_*` tables with RLS and policies, the SQLite provenance and projection stores, Durable Object SQLite, the DO workspace store tables, and `.fleet/auth.sqlite` |
| [Dependencies](reference--dependencies) | Runtime and dev dependencies per workspace, exact pins, override floors, and the retired packages |

## Where the values come from

Every table in this section traces to a file you can open:

- Environment variables: `.env.example`, `apps/web/wrangler.jsonc`, `neon.ts`, and the read sites under `apps/web/src/lib/`.
- Postgres: `apps/web/src/lib/db/chat-postgres-schema.ts` plus the 24 modules in `apps/web/src/lib/db/chat-postgres-*.ts`.
- SQLite: `apps/web/src/lib/db/workspace-projection.ts` and `apps/web/src/lib/db/workspace-provenance.ts`.
- Durable Object storage: `@earendil-works/pi-durable` migrations and `apps/web/src/lib/pi/durable/do-workspace-store.ts`.
- Dependencies: `package.json`, `apps/web/package.json`, `packages/hax-design/package.json`, `packages/pi-protocol/package.json`, and `pnpm-workspace.yaml`.

```mermaid
graph TD
    CFG["Configuration<br/>env + wrangler + neon.ts"] --> RUN["Running app"]
    DM["Data models<br/>Postgres, SQLite, DO"] --> RUN
    DEP["Dependencies<br/>manifests + lockfile"] --> BUILD["Build and deploy"]
    BUILD --> RUN
    RUN --> API["API contracts"]
    RUN --> SYS["Systems pages"]
    DM --> SEC["Security and tenancy"]
    CFG --> SEC
    DEP --> SEC
    SRC[".env.example, package.json,<br/>chat-postgres-schema.ts"] --> CFG
    SRC --> DM
    SRC --> DEP
```

## How to use these tables

Three reading habits keep a reference page useful instead of misleading.

**Check the authority column or the source line before you trust a value.** A table that lists `FLEET_PI_CHAT_DATABASE_URL` is describing a name the code reads. Whether the deploy actually sets it is a separate question answered by `wrangler secret list` or the CircleCI context, neither of which this repository contains.

**Prefer the narrowest table.** If you need to know which store holds a transcript, read the authority column in [Data models](reference--data-models) rather than inferring it from a column list. If you need to know which provider ids exist, read `packages/pi-protocol/src/provider-catalog.ts` rather than a table here, because the catalog grows faster than prose.

**Treat a version as a claim with a date.** Every version in [Dependencies](reference--dependencies) was read from a manifest at commit `6ada1cc1`. Dependabot opens several bumps a week here, so a table can be days old while still being accurate in shape. The shape is usually the durable part: which packages are pinned exactly, which ones float, and why.

## What is deliberately not here

- **Endpoint request and response shapes.** Those live in [API](api) and are generated from Zod schemas in `packages/pi-protocol/src/`. Duplicating them in a table would create a second source that drifts silently.
- **Secrets.** `.env.example` lists names, never values, and no page here reproduces a credential, a connection string, or a token.
- **Per-environment URLs.** Production and preview hosts change without a code change, so they belong in the deployment runbook, not in a checked-in table.
- **Tuning recommendations.** A default value is a fact about the code. Whether to change it for your workload is an operational decision that depends on traffic this repository does not measure.

## Keeping these pages correct

Three mechanical checks catch most staleness in this section.

| Check | Command | What it proves |
| --- | --- | --- |
| Env names still exist | `git grep -c "process.env\." -- apps/web/src` and compare against `.env.example` | No row describes a variable nothing reads |
| Schema still matches | `pnpm chat:migrate` against a scratch branch, then inspect `pi_*` | Column tables match what migrations produce |
| Dependency tables current | `pnpm syncpack` | No workspace drifted to a version the tables claim is elsewhere |

None of these proves a table is prose-accurate, only that its facts still resolve. A value can be correct while the sentence around it is wrong, which is why each page opens by naming its source files. When a check fails, fix the table and then reread the prose immediately above it: the two usually drift together, and the sentence is the easier half to miss.

## Related pages

- [Architecture](overview--architecture) for how these pieces fit together.
- [Glossary](overview--glossary) for term definitions used across the tables.
- [Deployment](deployment) for the operational order in which configuration is applied.
- [Security](security) for why the database grants and RLS rules look the way they do.
- [Pitfalls](background--pitfalls) for the failure mode behind each guard.
