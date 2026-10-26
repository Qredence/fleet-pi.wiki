# Background

Active contributors: Zachary Bensalem

Context that is true but not obvious from reading a single file: why the architecture looks the way it does, which traps have already caused bugs, and what changed during the migration to Cloudflare and Durable Objects.

| Page | Read it when |
| --- | --- |
| [Design decisions](background--design-decisions) | You want the rationale behind a structural choice |
| [Pitfalls](background--pitfalls) | You are changing runtime, auth, database, or sandbox code |
| [Migration context](background--migration-context) | You are touching a legacy path or resuming unfinished migration work |

This section is explanatory. The authoritative sources remain the executable contracts in `apps/web/src`, the accepted ADRs in `docs/adr/`, and `CONTEXT.md`. When this section disagrees with those, they win. ADR 0005 records that hierarchy.

## Related pages

- [Overview](overview)
- [Lore](lore)
- [Cleanup opportunities](cleanup-opportunities)
- [Reference: data models](reference--data-models)
