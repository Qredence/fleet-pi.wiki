# Fun facts

## The oldest surviving code is the shell

The initial commit `8c57359` on 2026-04-25 added `apps/web/src/routes/__root.tsx` and `apps/web/src/routes/index.tsx`. Both are still the root document and the chat page. They have been edited many times, but the entry shape has survived every UI and runtime rewrite.

Plan mode is almost as old: `apps/web/src/lib/pi/plan-mode.ts` first appeared on 2026-04-27 in `5caa561`, two days after the initial commit or three days before `v0.0.1`. The repository has had a read-only planning mode for nearly its entire life.

## The longest file is vendored

The longest source file is `.pi/extensions/vendor/subagents/index.ts` at 1,018 lines. It is a vendored extension, not first-party code. The longest first-party file is `apps/web/src/lib/db/workspace-provenance.ts` at 910 lines, followed by the hosted Durable Object harness at 881 lines.

The largest UI file is `packages/hax-design/src/components/sidebar.tsx` at 731 lines. The largest test file is `apps/web/src/lib/daytona/__tests__/user-sandbox.test.ts` at 1,021 lines.

## One TODO marker, one pinned bug

The audited source has a single TODO/FIXME/HACK/XXX marker. It is not a wish but a deliberate contract: `apps/web/src/lib/pi/__tests__/chat-event-contract.test.ts` contains a `TODO(PR 3: ...)` note. The test pins some current event-sequence behavior so a future change has to update it on purpose rather than accidentally.

For a repository of this size, one marker suggests the team moves follow-up work into issues and tests rather than leaving comments in the code.

## The dependency ceiling with a one-patch window

`pnpm-workspace.yaml` pins `@babel/core` to `>=7.29.6 <7.29.7`. The comment says removing the override pulls in 7.29.7, and the build must be re-tested before lifting the ceiling. It is one of 8 overrides, each with a reason and a review date of 2027-01-16.

Other floors tell small stories:

- `undici` is pinned at `>=8.9.0` because removal brings back a vulnerable 7.x.
- `fast-uri` is pinned at `^4.1.5` from issue #117.
- `katex` is pinned at `^0.18.2` after a security fix.
- `braces` has an accepted advisory (GHSA-vfj7-8cjw-p6xm) with no patched release, arriving through glob tooling. The team documented why the exposure is limited rather than silently ignoring it.

## The name

Fleet Pi combines "fleet" with Pi, the coding-agent runtime. The README calls the project a **meta-harness**: a working agent workspace that is meant to be reshaped by the agent over time. The "fleet" part appears to refer to the collection of sessions, sandboxes, and per-user workspaces rather than to a specific orchestration component; the repository does not record a naming decision.

## The three-month tag gap

`v0.5.7` was tagged on 2026-07-30. The next three months added 116 commits in October alone, including the Durable Object runtime, Cloudflare hardening, dependency remediation, the Oxc toolchain migration, and the retirement of the Neon Function chat runtime, but no new tag. The repository's release cadence paused while the hosting model and the entire lint/format toolchain changed underneath it.

## The test suite is half the code

The audited source is about 101,000 lines. Test code is about 34,000 of those lines, roughly 51% of the size of the non-test code. The web Vitest config enforces 80% lines/functions/statements and 65% branches on a focused set of chat and workspace modules, not the whole app.

## Related pages

- [Lore](lore)
- [By the numbers](by-the-numbers)
- [Testing](how-to-contribute--testing)
- [Dependencies reference](reference--dependencies)
