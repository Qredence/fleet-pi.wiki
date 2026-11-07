# Reference

Active contributors: Zachary Bensalem

Lookup pages for configuration, persisted data, and dependencies. These pages describe current values and shapes; they do not replace the source files.

| Page | Use it for |
| --- | --- |
| [Configuration](reference--configuration) | Environment variables, deployment settings, Pi settings, precedence |
| [Data models](reference--data-models) | Sessions, entries, runs, provenance, providers, workspace manifest, Durable Object storage |
| [Dependencies](reference--dependencies) | Workspace dependency graph, runtime libraries, toolchain, overrides |

## Source-of-truth files

| Concern | File |
| --- | --- |
| Environment variable names and comments | `.env.example` |
| Worker bindings, rate limits, Durable Object export | `apps/web/wrangler.jsonc` |
| Workspace dependency graph and overrides | `pnpm-workspace.yaml` |
| Root scripts and toolchain versions | `package.json` |
| Web app dependencies and scripts | `apps/web/package.json` |
| UI package exports and dependencies | `packages/hax-design/package.json` |
| Protocol package exports | `packages/pi-protocol/package.json` |
| Postgres schema and RLS | `apps/web/src/lib/db/chat-postgres-schema.ts` |
| Typed settings tables | `apps/web/src/lib/db/chat-postgres-user-settings.ts` |
| Workspace contract | `apps/web/src/lib/workspace/workspace-contract.ts` |
| Chat wire types | `packages/pi-protocol/src/chat-protocol.ts` |
| Session label normalization | `packages/pi-protocol/src/session-label.ts` |
| Static-analysis policy (Oxfmt and Oxlint) | `vite.config.ts` |

## Conventions

- Paths are repository-root relative unless a page says otherwise.
- `pi_*` refers to Postgres tables owned by the chat mirror and settings layer.
- `provenance_*` refers to local SQLite tables in `workspace-projection.sqlite`.
- "Hosted" means Cloudflare Workers with `FLEET_PI_DEPLOYMENT=cloudflare`.
- `durable:` prefixes hosted session ids and conversation ids.
- Every API endpoint is a TanStack Start file route under `apps/web/src/routes/`. There is no separate HTTP dispatcher.

## Related pages

- [Overview](overview)
- [Architecture](overview--architecture)
- [Glossary](overview--glossary)
- [API reference](api)
- [Cleanup opportunities](cleanup-opportunities)
