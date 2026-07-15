# Data Model: Monorepo Foundation

**Date**: 2026-07-14 | **Plan**: [plan.md](./plan.md)

This milestone has no domain entities (no application data). The only modeled "data" is the
configuration surface: environment variables and the workspace catalog. Both are contracts
that later milestones extend.

## Entity: Environment Variable

Every variable consumed anywhere in the workspace is an instance of this model. The model is
enforced by three mechanisms working together: t3-env schemas (validation), `.env.example`
(documentation), and `turbo.json` (cache correctness).

| Field | Description | Allowed values |
| ----- | ----------- | -------------- |
| `name` | UPPER_SNAKE_CASE identifier | unique across the workspace |
| `scope` | Who reads it | `infra` (docker-compose only), `server`, `client` |
| `consumers` | Packages/apps that read it | workspace package names |
| `phase` | When it is read | `build`, `runtime`, `both` |
| `validation` | Zod schema in the consumer's `env.ts` | required unless `scope: infra` |
| `documented` | Present in `.env.example` | always `true` (SC-006) |
| `turbo-declared` | Listed in `turbo.json` `env`/`globalEnv` | required when `phase` includes `build` (Constitution VII) |

### Invariants

1. A variable with `phase: build` MUST appear in `turbo.json` (`env` of the consuming task,
   or `globalEnv` if it affects every task).
2. A variable with `scope: client` MUST carry the consumer app's public prefix (defined per
   app in M1–M3; e.g. `NEXT_PUBLIC_*`, `EXPO_PUBLIC_*`).
3. Every variable MUST have a line (with a working local default or a placeholder) in
   `.env.example`.
4. Secrets never get real values in `.env.example` — placeholders only.

### Instances defined in this milestone

| name | scope | consumers | phase | turbo-declared |
| ---- | ----- | --------- | ----- | -------------- |
| `POSTGRES_USER` | infra | docker-compose | runtime | no (infra only) |
| `POSTGRES_PASSWORD` | infra | docker-compose | runtime | no (infra only) |
| `POSTGRES_DB` | infra | docker-compose | runtime | no (infra only) |
| `POSTGRES_PORT` | infra | docker-compose | runtime | no (infra only) |
| `DATABASE_URL` | server | apps (M1+) | both | yes (`build.env`) |
| `NODE_ENV` | server | all | both | yes (`globalEnv`) |
| `CI` | server | tooling | both | yes (`globalEnv`) |
| `TURBO_TOKEN` | infra | CI only | runtime | no (cache credential, GitHub secret) |
| `TURBO_TEAM` | infra | CI only | runtime | no (cache config, GitHub variable) |

## Entity: Catalog Entry

A dependency whose version is centrally pinned in `pnpm-workspace.yaml`.

| Field | Description |
| ----- | ----------- |
| `package` | npm package name |
| `range` | Semver range, single source of truth |
| `consumers` | Workspace packages referencing it as `catalog:` |

### Invariants

1. `react`, `react-dom`, `typescript`, `zod` MUST be catalog entries (Constitution III);
   no workspace package may declare a direct version for them.
2. A catalog entry with zero consumers is allowed (e.g., `react` before M2) — it
   pre-commits the version apps will get.

### Instances defined in this milestone

| package | range | consumers (this milestone) |
| ------- | ----- | -------------------------- |
| `react` | `^19.x` | none yet (M2/M3) |
| `react-dom` | `^19.x` | none yet (M2) |
| `typescript` | `^5.x` | root, `@repo/config`, `@repo/schemas`, `@repo/api-client` |
| `zod` | `^4.x` | `@repo/config` (env factory), `@repo/schemas` |
