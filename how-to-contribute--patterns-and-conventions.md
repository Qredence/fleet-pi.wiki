# Patterns and conventions

## Code organization

- All UI lives in `@workspace/hax-design`. Apps under `apps/web` compose exports only -- no app-local React components.
- Server code imports `@workspace/pi-protocol` for types. Routes compose `@workspace/hax-design` for UI.
- Chat wire types, Zod schemas, and protocol helpers live in `packages/pi-protocol/src/`.
- OpenUI components and registry code belong under `packages/hax-design/src/components/openui/`.

## Import rules

- Files inside `packages/hax-design` use relative imports. Apps import via `@workspace/hax-design/*`.
- Server modules never import `agent-elements` or `openui` components.
- The adapter rule: server code imports `@workspace/pi-protocol`, routes compose `@workspace/hax-design`.

## Design conventions

- Use `bg-sidebar` for inactive header pills and floating panel launcher buttons.
- Use pill rounding (`rounded-full`) for header controls, discrete tabs, and InputBar mode/model selectors.
- Avoid inline `style` props. Prefer Tailwind utilities, `cva`, or shared hax-design tokens.
- Keep the chat column a single full-width transcript plus InputBar. Show artifact previews in the right panel.

## Git conventions

- The root `pnpm-lock.yaml` is the canonical lockfile. Do not create nested app lockfiles.
- Do not commit secrets, local `.env` files, `.fleet/` session data, or local package installs under `.pi/npm/`.
- Husky + lint-staged enforces Prettier and ESLint before every commit.
