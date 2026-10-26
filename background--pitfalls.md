# Pitfalls

Active contributors: Zachary Bensalem

Traps that have already caused bugs or that the architecture makes easy to fall into. Each entry says what goes wrong, why, and what to do instead.

## Worker code must not import from `.pi/`

**Symptom:** The Cloudflare build pulls extension code, `node:fs`, or a vendored package into the Worker bundle. The bundle grows, or the build fails on a Node API.

**Why:** `.pi/extensions` is the Pi compatibility bridge. It runs in the agent process, not necessarily in the Worker. The Worker has a different module surface.

**Do instead:** Put shared helpers under `apps/web/src/lib/pi/`. Re-export from `.pi/extensions/lib/` when the extension needs the same helper. `apps/web/src/lib/pi/__tests__/worker-bundle-guards.test.ts` guards the boundary.

**Exception:** Known exceptions are tracked in `agent-workspace/memory/project/known-issues.md`, not added silently.

## Never block a chat stream on cold sandbox creation

**Symptom:** The first message after idle hangs for tens of seconds, or times out.

**Why:** Provisioning a Daytona sandbox involves volume mount, snapshot selection, seeding, and credential sync. Doing that inline before the model starts makes the user wait.

**Do instead:** Use the cached sandbox or start a background warm-up in `server-runtime.ts`. Let the turn proceed with host-local tools if the sandbox is not ready. Surface `daytona_sandbox_not_ready` rather than stalling.

## Do not fall back to org keys on Workers

**Symptom:** A user without a Daytona or LLM key silently uses the organization's key.

**Why:** Local development allows `DAYTONA_API_KEY` and env provider keys. Hosted behavior must not inherit that fallback. `hostedEndUserSandboxRequiresByok()` and env scrubbing exist to prevent it.

**Do instead:** Check `isCloudflareDeployment()`. Require the user's key. Use the platform gateway for OCC chat when configured, not an org provider key.

## Missing `app.current_user_id` returns zero rows

**Symptom:** A signed-in user sees an empty session list or an empty workspace, with no error.

**Why:** RLS policies compare `user_id` to `current_setting('app.current_user_id', true)`. When the setting is missing, the comparison yields null, and the policy filters every row.

**Do instead:** Set the value transactionally before queries (`set_config(..., true)`). Check the connection helper, not the query. Integration tests use `asApp` to simulate the runtime role.

## The runtime URL must be the app role

**Symptom:** RLS appears to do nothing, or a migration-only query works at runtime.

**Why:** `FLEET_PI_CHAT_DATABASE_URL` can accidentally point at the owner. `assertChatRuntimeRole` aborts when the role is a superuser or bypasses RLS, but a misconfigured local run may not hit the assertion.

**Do instead:** Keep `fleet_pi_app` for runtime and the owner URL only for migrations. Run `pnpm verify-deployment-readiness` before promotion.

## Do not grant Data API access to `pi_*`

**Symptom:** `pi_*` rows become readable through Neon's Data API.

**Why:** Data API grants bypass the application's ownership checks if the tables are exposed.

**Do instead:** Keep `dataApi: false`, never grant `authenticated` or `anonymous` on `pi_*`, and never expose `neon_auth.*`. `chat-postgres-data-api-revoke.ts` exists to enforce this.

## Per-conversation deletion is a tombstone

**Symptom:** A deleted hosted conversation still occupies Durable Object storage, or a read path resurrects it.

**Why:** Pi Durable 1.2 has no per-conversation delete. Fleet Pi writes a tombstone in `fleet-pi:deleted-conversations` and hides the conversation.

**Do instead:** Filter reads and listings by tombstone. Use `DELETE /api/chat/account` for real erasure (`ctx.storage.deleteAll()`). Do not promise physical per-conversation deletion.

## Local JSONL and hosted transcript are different sources

**Symptom:** A fix works locally but not on Workers, or a resumed hosted session reads the wrong file.

**Why:** Local and legacy sessions use Pi JSONL files. Hosted sessions use `durable:` ids and the Durable Object transcript. An invalid or missing local file starts a fresh session by design.

**Do instead:** Branch on `isCloudflareDeployment()` and the `durable:` prefix. Do not surface a missing-file error. Keep the chat protocol identical across both.

## `enabledModels: []` means deny all

**Symptom:** The model picker is empty and chat fails, even though providers are configured.

**Why:** `enabledModels` is a glob allowlist. An empty array is not "no filter"; it denies every model.

**Do instead:** Leave `enabledModels` undefined to allow all. Commit neither `defaultProvider`, `defaultModel`, nor `enabledModels` to `.pi/settings.json`. `resource-expectations.spec.ts` enforces this.

## Paths must be portable

**Symptom:** Settings work locally and fail on Workers.

**Why:** Hosted settings are stored per user and replayed in a different filesystem. A path like `/Users/name/project` does not exist there.

**Do instead:** Use repository-relative or workspace-relative paths. Validate before persistence. The workspace contract rejects paths outside the root.

## Host SQLite on a sandbox filesystem breaks

**Symptom:** Workspace health degrades or the app tries to open a SQLite file on a FUSE mount.

**Why:** A sandbox filesystem is remote and may not support SQLite locking. Host paths and sandbox paths are not interchangeable.

**Do instead:** Keep the projection database on the host. Use `WorkspaceFS` for file operations that must run in the sandbox. Do not put `workspace-projection.sqlite` under `agent-workspace/`.

## Stock `@daytona/pi` conflicts with the adapter

**Symptom:** The Pi CLI exits with "Tool bash conflicts with ... daytona-sandbox.ts".

**Why:** Stock `@daytona/pi` registers the same tool names as the Fleet adapter. Pi treats extension load failures as fatal. The web loader excludes the package; the CLI does not.

**Do instead:** Keep `npm:@daytona/pi` out of project `.pi/settings.json` and out of `~/.pi/agent/settings.json` while developing in this repo. Use it only for `pi --daytona` outside Fleet Pi.

## Legacy sandbox paths require recreation, not deletion

**Symptom:** A sandbox mounts an empty or wrong workspace after an upgrade.

**Why:** Older layouts mounted a full repo at `/home/daytona/fleet-pi` or a workspace at `/home/daytona/fleet-pi/agent-workspace`. The current mount is `/home/daytona/agent-workspace`.

**Do instead:** Detect a mounted legacy path and recreate the sandbox with the same volume. Never `rm -rf` a path that is or contains a volume mount. Ephemeral leftover trees can be removed.

## `tslib@1` breaks the Daytona SDK on Workers

**Symptom:** The Worker build fails at runtime with a missing `__esDecorate`.

**Why:** `@daytona/sdk` expects `tslib@2`. Neon Auth's passkey dependency can pull `tslib@1`.

**Do instead:** Keep the `tslib >=2.8.1` override. Verify the Cloudflare bundle after dependency changes.

## Do not bypass the pre-commit hook

**Symptom:** Formatting or lint errors land in a commit; a later CI run fails.

**Why:** Husky and lint-staged run Prettier and `eslint --fix` on staged files. `core.hooksPath` must point at `.husky`.

**Do instead:** Fix the error. Do not use `--no-verify`. If the hook modified files, stage them and amend the commit once.

## Stale generated docs

**Symptom:** `docs/api.md`, `docs/architecture.md`, or `docs/project-structure.md` disagree with the code.

**Why:** Those files are generated. Editing them directly is overwritten by the next `pnpm generate:docs`.

**Do instead:** Fix the generator or its sources, then regenerate. The same applies to `routeTree.gen.ts` and OpenUI signatures.

## Deleting a session does not revert files

**Symptom:** A user deletes a conversation and expects the workspace to return to its previous state.

**Why:** Transcript deletion and workspace mutation are separate concerns. Provenance records what changed, but deletion does not undo file writes.

**Do instead:** Use Git or the workspace history to revert files. State the distinction in UI copy. Do not imply that deleting a chat reverts the repo.

## Related pages

- [Background index](background)
- [Design decisions](background--design-decisions)
- [Migration context](background--migration-context)
- [Security](security)
- [How to monitor](how-to-monitor)
- [Debugging](how-to-contribute--debugging)
