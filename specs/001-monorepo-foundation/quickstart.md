# Quickstart Validation: Monorepo Foundation

**Date**: 2026-07-14 | **Plan**: [plan.md](./plan.md)

Runnable scenarios proving the milestone works end-to-end. Each scenario maps to a spec user
story; run them in order on a machine with only the prerequisites installed.

## Prerequisites

- A Node version manager (nvm/fnm) + Node 24 (`nvm install` reads `.nvmrc`)
- corepack enabled (`corepack enable`)
- Docker (or compatible runtime) running
- git

## Scenario 1 — Clean-machine onboarding (US1, SC-001)

```bash
git clone <repo-url> && cd create-turbo-boilerplate
nvm install            # resolves Node 24 from .nvmrc
corepack enable
pnpm install           # hoisted install + husky hooks via prepare
pnpm setup             # .env created, Postgres up and healthy
pnpm dev               # starts persistent dev task, no errors
```

**Expected**: every command exits 0; `docker compose ps` shows `postgres` healthy;
`.env` exists; `.husky/` hooks are active. Re-running `pnpm setup` is a no-op (idempotent).

**Verify Postgres is Strapi-ready**:

```bash
docker compose exec postgres psql -U strapi -d strapi -c 'select 1'
```

## Scenario 2 — Commit-time quality gates (US2, SC-002, SC-003)

```bash
echo "const   x=1" > tmp-bad.ts && git add tmp-bad.ts

git commit -m "wip"        # EXPECTED: rejected by commitlint (subject/type rules)
git commit -m "feat: x"    # EXPECTED: lint-staged fixes formatting, commit succeeds
git show --stat HEAD       # tmp-bad.ts is committed formatted

git reset --hard HEAD~1    # cleanup
```

**Expected**: the `wip` commit fails with a commitlint error naming the violated rule; the
`feat: x` commit lands with the file auto-formatted (or is rejected if unfixable).

## Scenario 3 — Task orchestration & caching (US3, SC-004)

```bash
pnpm turbo build lint typecheck   # cold run
pnpm turbo build lint typecheck   # EXPECTED: "FULL TURBO" — every task a cache hit
pnpm lint                         # whole-repo Biome check, exit 0
pnpm format                       # whole-repo write mode, no changes on clean tree
```

**Expected**: second turbo run prints `FULL TURBO` and completes in a fraction of the cold
time; root lint/format cover every package from one command.

## Scenario 4 — Env validation (FR-007, SC-005)

> Full behavior lands with the first app (M1); this milestone validates the factory.

```bash
pnpm --filter @repo/config typecheck   # env factory compiles strict
```

**Expected**: exit 0. (From M1 on: removing a required variable from `.env` makes
`pnpm build` fail naming that variable.)

## Scenario 5 — CI with remote cache (US4, SC-004)

1. Push a branch, open a PR → the `verify` job runs
   `turbo lint typecheck build --filter="...[origin/master]"` and passes.
2. Re-run the job with no new commits.

**Expected**: re-run logs show tasks restored from remote cache (`cache hit, replaying
logs`), requiring `TURBO_TOKEN` secret and `TURBO_TEAM` variable to be configured in the
repository settings.

## Full acceptance sweep

| Check | Command | Pass condition |
| ----- | ------- | -------------- |
| Toolchain pinned | `node -v && pnpm -v` | match `.nvmrc` / `packageManager` |
| Hoisted linker | `grep node-linker .npmrc` | `node-linker=hoisted` |
| Catalog enforced | `grep -A5 catalog: pnpm-workspace.yaml` | react, react-dom, typescript, zod present |
| Workspace shape | `pnpm ls -r --depth -1` | `@repo/config`, `@repo/schemas`, `@repo/api-client` |
| Envs documented | `cat .env.example` | every variable from [data-model.md](./data-model.md) |
| ADR log exists | `cat docs/guides/README.md` | ADR-0001 references constitution v1.0.0 |
