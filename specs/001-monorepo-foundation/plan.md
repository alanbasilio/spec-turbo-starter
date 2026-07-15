# Implementation Plan: Monorepo Foundation

**Branch**: `001-monorepo-foundation` | **Date**: 2026-07-14 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/001-monorepo-foundation/spec.md`

## Summary

Bootstrap the pnpm + Turborepo monorepo skeleton with quality gates active from the first
commit: workspace with catalogs, orchestrated tasks with correct caching, Biome as the single
lint/format tool (shared config in `packages/config`), husky + commitlint + lint-staged,
dockerized Postgres 17, t3-env validation factory, CI skeleton with remote cache, and
versioned VSCode settings. No app code — only the foundation every later milestone builds on.

## Technical Context

**Language/Version**: TypeScript 5.x (strict) on Node 24 LTS (`.nvmrc`), pnpm 10 via corepack

**Primary Dependencies**: Turborepo 2.x, Biome 2.x, husky 9, lint-staged, commitlint 19
(`@commitlint/config-conventional`), `@t3-oss/env-core` + Zod 4 (catalog)

**Storage**: PostgreSQL 17 (`postgres:17-alpine` via docker-compose; local dev infra only)

**Testing**: None this milestone (M4). The `test` task exists in orchestration but has no
suites; verification is command-based (see Verification Strategy per step)

**Target Platform**: Developer machines (Linux, macOS; Windows via WSL) + GitHub Actions
`ubuntu-latest` runners

**Project Type**: Monorepo infrastructure (no application code)

**Performance Goals**: Unchanged task re-runs are cache hits (`FULL TURBO`), locally and in
CI via remote cache; target ≥ 80% faster than cold run (SC-004)

**Constraints**: `node-linker=hoisted` (Metro requirement, Constitution III); SQLite
forbidden (Constitution II); setup command idempotent; single version of React/TS/Zod via
catalog

**Scale/Scope**: 3 reserved app dirs (`cms`, `web`, `mobile`) + 3 real packages
(`api-client`, `config`, `schemas`), ~25 configuration files

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Status | Notes |
| --------- | ------ | ----- |
| I. API contract via Kubb codegen | N/A | No API consumption code in this milestone; `packages/api-client` is created as an empty shell only |
| II. Dev/prod parity (Postgres, config-sync) | PASS | `postgres:17-alpine` from day 1; no SQLite anywhere. config-sync is Strapi-scoped (M1) |
| III. Dependency management (catalogs, hoisted, corepack, nvmrc) | PASS | All four mandates implemented in this milestone |
| IV. Code quality (Biome only, per-package `tsc --noEmit`, CI gates) | PASS | Biome sole tool; `typecheck` task in every package; CI blocks PRs |
| V. Testing discipline | PASS (deferred scope) | Frameworks/coverage are M4 per spec Out of Scope; `test` task wired so orchestration is ready |
| VI. Auth security | N/A | No auth surface in this milestone |
| VII. Env validation (t3-env, .env.example, turbo env) | PASS | `@t3-oss/env-core` factory in `packages/config`; envs declared in `turbo.json` from the start |
| VIII. CI (remote cache, affected, drift check) | PASS (partial by design) | Remote cache + affected filters land now. The codegen drift job requires Strapi + Kubb (M1/M2); CI file carries a documented placeholder so the job slots in at M2 |
| IX. Conventional commits (commitlint + husky, lint-staged) | PASS | Implemented in this milestone |
| X. Thin CLI distribution | N/A | CLI is M5 |

**Post-design re-check**: No violations introduced by Phase 1 design. The two partial items
(V, VIII) are scope deferrals mandated by the spec's Out of Scope section, not deviations —
no Complexity Tracking entries required.

## Project Structure

### Documentation (this feature)

```text
specs/001-monorepo-foundation/
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output (env variable model)
├── quickstart.md        # Phase 1 output (validation guide)
├── contracts/
│   ├── root-commands.md # Root task/script surface
│   └── config-package.md# Exports of @repo/config
└── tasks.md             # Phase 2 output (/speckit-tasks — NOT created by /speckit-plan)
```

### Source Code (repository root)

```text
.
├── .github/
│   └── workflows/
│       └── ci.yml                  # PR pipeline: affected lint/typecheck/build + remote cache
├── .husky/
│   ├── pre-commit                  # pnpm exec lint-staged
│   └── commit-msg                  # pnpm exec commitlint --edit $1
├── .vscode/
│   ├── settings.json               # Biome default formatter, format on save
│   └── extensions.json             # biomejs.biome recommendation
├── apps/
│   ├── cms/.gitkeep                # Reserved (M1)
│   ├── web/.gitkeep                # Reserved (M2)
│   └── mobile/.gitkeep             # Reserved (M3)
├── packages/
│   ├── config/
│   │   ├── package.json            # name: @repo/config; exports biome/tsconfig/env
│   │   ├── biome.json              # Base Biome config (exported)
│   │   ├── tsconfig.base.json      # strict, moduleResolution bundler
│   │   ├── src/env.ts              # createEnv factory (t3-env + zod)
│   │   └── tsconfig.json
│   ├── schemas/
│   │   ├── package.json            # name: @repo/schemas
│   │   ├── src/index.ts            # Placeholder export
│   │   └── tsconfig.json
│   └── api-client/
│       ├── package.json            # name: @repo/api-client (shell; codegen arrives M2)
│       ├── src/index.ts            # Placeholder export
│       └── tsconfig.json
├── scripts/
│   └── setup.sh                    # Idempotent setup: env files + docker + hooks check
├── docs/
│   └── guides/README.md            # ADR log (constitution governance requirement)
├── .env.example                    # All required envs documented
├── .gitignore
├── .npmrc                          # node-linker=hoisted
├── .nvmrc                          # Node 24 LTS
├── biome.json                      # Root config: extends @repo/config/biome
├── commitlint.config.mjs           # extends config-conventional
├── docker-compose.yml              # postgres:17-alpine + volume + healthcheck
├── package.json                    # packageManager, root scripts, lint-staged config
├── pnpm-workspace.yaml             # packages globs + catalog
└── turbo.json                      # tasks + env/globalEnv
```

**Structure Decision**: Single monorepo at the repository root, exactly as mandated by
Constitution III and spec FR-001. `apps/*` are reserved empty directories (`.gitkeep` only —
no package.json, so Turborepo ignores them until M1–M3). `packages/*` are real workspace
packages so tasks, catalogs, and shared config are exercised from day one.

## Key Configuration Contents

Reference contents for each file. Exact dependency versions are resolved at implementation
time with `pnpm add` (latest stable within the ranges below).

### `pnpm-workspace.yaml`

```yaml
packages:
  - apps/*
  - packages/*

catalog:
  react: ^19.1.0
  react-dom: ^19.1.0
  typescript: ^5.8.3
  zod: ^4.0.0
```

### `.npmrc`

```ini
node-linker=hoisted
```

### `.nvmrc`

```text
24
```

### Root `package.json` (key fields)

```jsonc
{
  "name": "create-turbo-boilerplate",
  "private": true,
  "packageManager": "pnpm@10.x.y", // exact version written by `corepack use pnpm@latest`
  "engines": { "node": ">=24" },
  "scripts": {
    "setup": "bash scripts/setup.sh",
    "dev": "turbo dev",
    "build": "turbo build",
    "lint": "biome check .",
    "format": "biome check --write .",
    "typecheck": "turbo typecheck",
    "test": "turbo test",
    "db:up": "docker compose up -d --wait postgres",
    "db:down": "docker compose down",
    "prepare": "husky"
  },
  "lint-staged": {
    "*": "biome check --write --no-errors-on-unmatched --files-ignore-unknown=true"
  },
  "devDependencies": {
    "@biomejs/biome": "^2.x",
    "@commitlint/cli": "^19.x",
    "@commitlint/config-conventional": "^19.x",
    "husky": "^9.x",
    "lint-staged": "^16.x",
    "turbo": "^2.x",
    "typescript": "catalog:"
  }
}
```

Note: root `lint`/`format` call Biome directly (one command covers the whole repo, satisfying
FR-003 without needing a `lint` script in empty shells), while `turbo lint` remains the
per-package cached path used by CI once packages define it.

### `turbo.json`

```jsonc
{
  "$schema": "https://turborepo.dev/schema.json",
  "globalEnv": ["NODE_ENV", "CI"],
  "globalDependencies": [".env"],
  "tasks": {
    "dev": { "cache": false, "persistent": true },
    "build": {
      "dependsOn": ["^build"],
      "env": ["DATABASE_URL"], // grows per app in M1–M3
      "outputs": ["dist/**", ".next/**", "!.next/cache/**", "build/**"]
    },
    "lint": {},
    "typecheck": { "dependsOn": ["^build"] },
    "test": { "dependsOn": ["build"], "outputs": ["coverage/**"] }
  }
}
```

### `packages/config/package.json`

```jsonc
{
  "name": "@repo/config",
  "version": "0.0.0",
  "private": true,
  "type": "module",
  "exports": {
    "./biome": "./biome.json",
    "./tsconfig.base.json": "./tsconfig.base.json",
    "./env": "./src/env.ts"
  },
  "scripts": {
    "lint": "biome check .",
    "typecheck": "tsc --noEmit"
  },
  "dependencies": {
    "@t3-oss/env-core": "^0.13.x",
    "zod": "catalog:"
  },
  "devDependencies": { "typescript": "catalog:" }
}
```

### `packages/config/biome.json` (exported base)

```jsonc
{
  "$schema": "https://biomejs.dev/schemas/2.2.4/schema.json",
  "formatter": { "enabled": true, "indentStyle": "space", "indentWidth": 2, "lineWidth": 100 },
  "linter": { "enabled": true, "rules": { "recommended": true } },
  "javascript": { "formatter": { "quoteStyle": "double", "semicolons": "always" } },
  "assist": { "actions": { "source": { "organizeImports": "on" } } }
}
```

### Root `biome.json`

```jsonc
{
  "root": true,
  "extends": ["@repo/config/biome"],
  "files": { "includes": ["**", "!**/dist", "!**/.next", "!**/.turbo", "!pnpm-lock.yaml"] },
  "vcs": { "enabled": true, "clientKind": "git", "useIgnoreFile": true }
}
```

(Biome 2 resolves `@repo/config/biome` through the package's `exports` map; nested package
configs, when needed later, use `"extends": "//"`.)

### `packages/config/tsconfig.base.json`

```jsonc
{
  "compilerOptions": {
    "strict": true,
    "target": "ES2023",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "verbatimModuleSyntax": true,
    "isolatedModules": true,
    "skipLibCheck": true,
    "noUncheckedIndexedAccess": true,
    "forceConsistentCasingInFileNames": true
  }
}
```

### `packages/config/src/env.ts` (t3-env factory)

```ts
import { createEnv } from "@t3-oss/env-core";
import type { ZodType } from "zod";

type EnvShape = Record<string, ZodType>;

export function defineEnv<S extends EnvShape, C extends EnvShape>(opts: {
  server?: S;
  client?: C;
  clientPrefix?: string;
  runtimeEnv: Record<string, string | undefined>;
}) {
  return createEnv({
    server: opts.server ?? ({} as S),
    client: opts.client ?? ({} as C),
    clientPrefix: opts.clientPrefix ?? "",
    runtimeEnv: opts.runtimeEnv,
    emptyStringAsUndefined: true,
  });
}
```

Apps (M1–M3) call `defineEnv` in an `env.ts` imported by their build entry, so a missing
variable throws `❌ Invalid environment variables` naming the field at build time (FR-007).

### `docker-compose.yml`

```yaml
services:
  postgres:
    image: postgres:17-alpine
    restart: unless-stopped
    env_file: .env
    environment:
      POSTGRES_USER: ${POSTGRES_USER:-strapi}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-strapi}
      POSTGRES_DB: ${POSTGRES_DB:-strapi}
    ports:
      - "${POSTGRES_PORT:-5432}:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER:-strapi} -d $${POSTGRES_DB:-strapi}"]
      interval: 5s
      timeout: 5s
      retries: 10

volumes:
  pgdata:
```

### `.env.example`

```ini
# --- Local infrastructure (docker-compose) ---
POSTGRES_USER=strapi
POSTGRES_PASSWORD=strapi
POSTGRES_DB=strapi
POSTGRES_PORT=5432

# --- Consumed by apps (M1+) ---
DATABASE_URL=postgres://strapi:strapi@localhost:5432/strapi
```

### `.husky/pre-commit` and `.husky/commit-msg`

```sh
# .husky/pre-commit
pnpm exec lint-staged
```

```sh
# .husky/commit-msg
pnpm exec commitlint --edit "$1"
```

### `commitlint.config.mjs`

```js
export default { extends: ["@commitlint/config-conventional"] };
```

### `scripts/setup.sh` (idempotent)

```bash
#!/usr/bin/env bash
set -euo pipefail
[ -f .env ] || cp .env.example .env            # never overwrites an existing .env
command -v docker >/dev/null || { echo "❌ Docker is required (see README prerequisites)"; exit 1; }
docker info >/dev/null 2>&1 || { echo "❌ Docker daemon is not running — start it and re-run"; exit 1; }
docker compose up -d --wait postgres
echo "✅ Environment ready: .env in place, Postgres healthy, hooks installed by 'pnpm install' (prepare)"
```

### `.github/workflows/ci.yml`

```yaml
name: CI
on:
  pull_request:
  push:
    branches: [master]

env:
  TURBO_TOKEN: ${{ secrets.TURBO_TOKEN }}
  TURBO_TEAM: ${{ vars.TURBO_TEAM }}

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 2 }
      - uses: pnpm/action-setup@v4          # version read from packageManager field
      - uses: actions/setup-node@v4
        with: { node-version-file: .nvmrc, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm turbo lint typecheck build --filter="...[origin/master]"

  # codegen-drift:   # placeholder — enabled in M2 when Strapi OpenAPI export + Kubb exist
  #   (Constitution VIII: export OpenAPI, run Kubb, fail if `git diff` is not clean)
```

Note: repository default branch is `master`; the constitution's "main" refers to the default
branch generically.

### `.vscode/settings.json` and `extensions.json`

```jsonc
// settings.json
{
  "editor.defaultFormatter": "biomejs.biome",
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": { "source.organizeImports.biome": "explicit" },
  "[javascript][typescript][typescriptreact][json][jsonc]": {
    "editor.defaultFormatter": "biomejs.biome"
  }
}
```

```jsonc
// extensions.json
{ "recommendations": ["biomejs.biome"] }
```

## Setup Commands (exact, in order)

```bash
# 1. Toolchain
corepack enable && corepack use pnpm@latest   # writes exact packageManager to package.json

# 2. Workspace bootstrap (after config files are in place)
pnpm install

# 3. Root dev tooling
pnpm add -D -w turbo @biomejs/biome husky lint-staged @commitlint/cli @commitlint/config-conventional
pnpm add -D -w typescript   # resolves via catalog

# 4. Hooks
pnpm exec husky init         # creates .husky/, then replace hook contents as above

# 5. Package deps
pnpm --filter @repo/config add @t3-oss/env-core zod   # zod via catalog

# 6. Environment
pnpm setup                    # cp .env + docker compose up --wait
```

## Implementation Order & Verification Strategy

Each step lists its dependencies and the verification command(s) that must pass before the
next step starts.

| # | Step | Depends on | Verification |
| - | ---- | ---------- | ------------ |
| 1 | Toolchain pinning: `.nvmrc`, `.npmrc`, `corepack use pnpm` (packageManager) | — | `node -v` matches `.nvmrc`; `pnpm -v` matches `packageManager`; `grep node-linker .npmrc` |
| 2 | Workspace skeleton: `pnpm-workspace.yaml` (globs + catalog), root `package.json`, `.gitignore`, reserved `apps/*/.gitkeep`, package shells (`config`, `schemas`, `api-client`) with `tsconfig.json` extending base | 1 | `pnpm install` succeeds; `pnpm ls -r --depth -1` lists the 3 packages; `node_modules/` is hoisted (flat) |
| 3 | `packages/config`: `biome.json`, `tsconfig.base.json`, `src/env.ts`, `exports` map | 2 | `pnpm --filter @repo/config typecheck` passes |
| 4 | Root Biome: `biome.json` extends `@repo/config/biome`; root `lint`/`format` scripts | 3 | `pnpm lint` runs clean repo-wide; introduce a formatting error → `pnpm format` fixes it |
| 5 | `turbo.json`: five tasks + `globalEnv`/`env`; `lint`/`typecheck` scripts in each package | 2–4 | `pnpm turbo build lint typecheck` twice → second run prints `FULL TURBO` (all cache hits); `pnpm turbo dev` starts and stays up |
| 6 | Local infra: `docker-compose.yml`, `.env.example`, `scripts/setup.sh` | 1 | `pnpm setup` twice (idempotent, no errors); `docker compose ps` shows postgres healthy; `psql postgres://strapi:strapi@localhost:5432/strapi -c 'select 1'` |
| 7 | Hooks: husky init, `pre-commit` (lint-staged), `commit-msg` (commitlint), `lint-staged` config, `commitlint.config.mjs` | 2, 4 | `git commit -m "wip"` on a dummy change → rejected; badly formatted staged file + `git commit -m "feat: x"` → file fixed or commit rejected; conforming commit passes |
| 8 | Editor config: `.vscode/settings.json` + `extensions.json` | 4 | Files valid JSON; opening repo in VSCode suggests Biome and formats on save |
| 9 | CI: `.github/workflows/ci.yml` with pnpm/action-setup + node cache + affected filter + TURBO secrets; drift-check placeholder comment | 5 | `actionlint` (or YAML parse) clean locally; on a real PR: pipeline green; re-run with no changes → build restored from remote cache (`cache hit, replaying logs`) |
| 10 | Governance & docs: `docs/guides/README.md` (ADR log with ADR-0001 referencing constitution v1.0.0), README quickstart section | all | `docs/guides/README.md` exists with ADR-0001; README steps reproduce US1 on a clean machine/container |

Full-milestone verification: run the `quickstart.md` scenarios end-to-end (maps 1:1 to the
spec's four user stories and SC-001…SC-006).

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

No violations — table intentionally empty.
