# Tooling

## Build system

- **Monorepo tool**: Turborepo (`pnpm build` runs `turbo build`)
- **Package manager**: pnpm (11.1.3) with frozen lockfile in CI
- **Build output**: TanStack Start emits `dist/`; Vercel builds package into `.vercel/output` via `scripts/build-vercel-output.mjs`

## Linters and quality

| Tool | Command | Purpose |
|---|---|---|
| ESLint | `pnpm lint` | Code quality rules |
| Prettier | `pnpm format` | Code formatting |
| TypeScript | `pnpm typecheck` | Type checking |
| Knip | `pnpm knip` | Unused exports/dependencies |
| jscpd | `pnpm jscpd` | Duplicate code detection |
| Syncpack | `pnpm syncpack` | Dependency version consistency |

## Code generation

| Command | Purpose |
|---|---|
| `pnpm generate:docs` | Regenerates docs/api.md, docs/architecture.md, docs/project-structure.md |
| `pnpm generate:openui-signatures` | Regenerates OpenUI prompt signatures into pi-protocol |
| `pnpm validate-agents-md` | Validates AGENTS.md commands against the codebase |
| `pnpm auth:migrate` | Applies Better Auth database migrations |
| `pnpm chat:migrate` | Applies Neon chat mirror schema migrations |
