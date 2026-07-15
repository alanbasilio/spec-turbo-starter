# Contract: Root Command Surface

**Date**: 2026-07-14 | **Plan**: [../plan.md](../plan.md)

The commands every developer (and CI) relies on. This is the public interface of the
monorepo foundation — later milestones may add commands but MUST NOT change the meaning of
these.

| Command | Behavior | Success signal | Failure modes |
| ------- | -------- | -------------- | ------------- |
| `pnpm install` | Installs workspace deps (hoisted), installs git hooks via `prepare` | exit 0, `.husky/` active | lockfile mismatch in CI (`--frozen-lockfile`) |
| `pnpm setup` | Idempotent: copies `.env.example`→`.env` if absent, verifies Docker, starts Postgres and waits for healthy | exit 0 + "Environment ready" | Docker missing/not running → exit 1 with actionable message; never overwrites existing `.env` |
| `pnpm dev` | `turbo dev` — persistent, uncached dev processes for all packages defining `dev` | processes stay up | any package's dev crash surfaces in turbo UI |
| `pnpm build` | `turbo build` — topological (`^build`), cached | exit 0; `FULL TURBO` on unchanged re-run | env validation failure names the missing variable |
| `pnpm lint` | `biome check .` — whole repo, read-only | exit 0, no diagnostics | non-zero + diagnostics list |
| `pnpm format` | `biome check --write .` — whole repo, fixes in place | exit 0, files updated | unfixable diagnostics remain, non-zero |
| `pnpm typecheck` | `turbo typecheck` — `tsc --noEmit` per package, cached | exit 0 | per-package TS errors |
| `pnpm test` | `turbo test` — cached; no suites in this milestone | exit 0 (no-op until M4) | — |
| `pnpm db:up` / `pnpm db:down` | Start/stop Postgres only | container healthy / removed | same Docker failure modes as `pnpm setup` |

## Git hook contract

| Hook | Trigger | Behavior |
| ---- | ------- | -------- |
| `pre-commit` | `git commit` | `lint-staged` runs `biome check --write` on staged files only; auto-fixes are re-staged; unfixable → commit rejected |
| `commit-msg` | `git commit` | `commitlint` validates against config-conventional; non-conforming (e.g. `wip`) → rejected with the rule that failed |

## CI contract

| Trigger | Behavior |
| ------- | -------- |
| PR opened/updated | `turbo lint typecheck build --filter="...[origin/master]"` — affected packages only, remote cache read/write via `TURBO_TOKEN`/`TURBO_TEAM` |
| Re-run, no changes | Tasks restored from remote cache (SC-004) |
| Any task fails | PR blocked (Constitution IV) |
