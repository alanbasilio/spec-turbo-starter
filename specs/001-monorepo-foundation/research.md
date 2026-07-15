# Research: Monorepo Foundation

**Date**: 2026-07-14 | **Plan**: [plan.md](./plan.md)

No `NEEDS CLARIFICATION` markers existed in the Technical Context (the milestone directives
and the constitution fix the stack). This document records the decisions where multiple
implementation shapes were possible, with rationale and alternatives. Version-sensitive
syntax (pnpm catalogs, Turborepo 2 schema, Biome 2 monorepo extends) was verified against
current documentation via Context7 on 2026-07-14.

## D1. Node & package manager pinning

- **Decision**: `.nvmrc` = `24` (current LTS); pnpm 10 pinned exactly via
  `corepack use pnpm@latest`, which writes the `packageManager` field.
- **Rationale**: Constitution III mandates corepack + `.nvmrc`. Node 24 is the active LTS
  line; the major-only `.nvmrc` lets nvm resolve the latest patch while `packageManager`
  stays exact for reproducible installs.
- **Alternatives considered**: Full version in `.nvmrc` (rejected: forces PRs for every
  patch); Volta (rejected: corepack is mandated and needs no extra install).

## D2. Shared Biome config mechanism

- **Decision**: `packages/config` exports `biome.json` via its `exports` map
  (`"./biome": "./biome.json"`); the root `biome.json` uses
  `"extends": ["@repo/config/biome"]`. Future nested package configs use the Biome 2
  `"extends": "//"` microsyntax.
- **Rationale**: Biome 2 resolves non-relative `extends` specifiers from node_modules
  through package exports — this is the documented pattern for sharing config from an npm
  package, and it satisfies both the constitution ("shared config in packages/config") and
  the directive ("Biome at the root").
- **Alternatives considered**: Single root `biome.json` with no package export (rejected:
  violates Constitution IV's "shared config in packages/config"); relative-path extends
  (rejected: breaks if a package moves; Biome treats `./`-prefixed paths as relative only).

## D3. Root-wide lint/format command shape

- **Decision**: Root scripts call Biome directly (`biome check .` / `biome check --write .`)
  for the "one command formats and lints the whole repo" requirement (FR-003); `turbo lint`
  remains the per-package cached path used by CI.
- **Rationale**: Biome is a single fast binary — running it once at the root is simpler and
  faster than fanning out per package, and it covers root-level files (configs, workflows)
  that belong to no package. CI still benefits from turbo's caching/affected filtering for
  package-scoped tasks.
- **Alternatives considered**: `turbo lint` only (rejected: root files uncovered; empty
  shells would need scripts just to satisfy the command); Biome per package only (rejected:
  N processes for no benefit at this scale).

## D4. Turborepo task graph

- **Decision**: `dev` (persistent, cache false), `build` (`dependsOn: ["^build"]`, outputs
  per app type), `lint` (no deps), `typecheck` (`dependsOn: ["^build"]`), `test`
  (`dependsOn: ["build"]`, outputs `coverage/**`). `globalEnv: ["NODE_ENV", "CI"]`,
  `globalDependencies: [".env"]`, task-level `env` starting with `DATABASE_URL` on `build`.
- **Rationale**: Matches the milestone directive and Turborepo 2 reference examples.
  `typecheck` depends on `^build` so packages that emit type declarations are built before
  dependents typecheck. Declaring env/globalEnv now (Constitution VII) means adding
  variables later is an append, not a retrofit.
- **Alternatives considered**: `typecheck` with no deps (rejected: breaks once
  `packages/api-client` emits generated types in M2); `--affected` flag instead of
  `--filter=...[origin/master]` (kept the explicit filter per milestone directive; both are
  supported, the filter form is more predictable on shallow clones with `fetch-depth: 2`).

## D5. Postgres local infra

- **Decision**: `postgres:17-alpine`, named volume `pgdata`, healthcheck via `pg_isready`,
  credentials from `.env` with `strapi/strapi/strapi` defaults, port configurable via
  `POSTGRES_PORT`. Brought up by `docker compose up -d --wait postgres`.
- **Rationale**: Directive-mandated image; `--wait` blocks until the healthcheck passes, so
  the setup command's success genuinely means "database ready" (US1 acceptance). Defaults in
  compose interpolation keep the file working even with a minimal `.env`.
- **Alternatives considered**: `postgres:17` full image (rejected: 3× larger, no benefit for
  dev); pinned digest (rejected for a boilerplate: minor updates are desirable and Renovate
  will manage them later).

## D6. Git hooks

- **Decision**: husky 9 (`prepare: "husky"`, plain-file hooks), `pre-commit` → `lint-staged`
  with a single catch-all pattern running
  `biome check --write --no-errors-on-unmatched --files-ignore-unknown=true`, `commit-msg` →
  `commitlint --edit "$1"` with `@commitlint/config-conventional` in `commitlint.config.mjs`.
- **Rationale**: Constitution IX verbatim. The catch-all lint-staged pattern lets Biome
  decide what it can handle (it formats JSON/JS/TS/JSX/CSS), so new file types never need
  config changes; `--no-errors-on-unmatched` keeps commits with only non-code files green.
- **Alternatives considered**: lefthook (rejected: constitution names husky); per-extension
  lint-staged globs (rejected: drift-prone, Biome's own matching is authoritative).

## D7. Env validation factory

- **Decision**: `@t3-oss/env-core` wrapped in a `defineEnv` factory exported from
  `@repo/config/env`, with `emptyStringAsUndefined: true` baked in. Apps supply their own
  Zod shapes and `runtimeEnv`.
- **Rationale**: Constitution VII mandates the t3-env pattern; `env-core` is
  framework-agnostic so the same factory serves Next.js, Strapi, and Expo (which have
  different `runtimeEnv` sources). Centralizing defaults enforces consistency without
  coupling apps to each other.
- **Alternatives considered**: `@t3-oss/env-nextjs` per app (rejected: web-only, duplicates
  the pattern three times); hand-rolled Zod `parse(process.env)` (rejected: loses
  client/server separation and the standardized error output).

## D8. CI pipeline shape

- **Decision**: Single `verify` job on `pull_request` + `push` to `master`:
  `pnpm/action-setup@v4` (reads `packageManager`), `actions/setup-node@v4` with
  `node-version-file: .nvmrc` and `cache: pnpm`, `pnpm install --frozen-lockfile`, then
  `pnpm turbo lint typecheck build --filter="...[origin/master]"`. `TURBO_TOKEN` (secret) +
  `TURBO_TEAM` (variable) enable remote cache. Commented `codegen-drift` job placeholder
  documents the M2 obligation (Constitution VIII).
- **Rationale**: One job keeps the skeleton minimal while turbo parallelizes internally;
  the filter runs only packages affected relative to the default branch. `fetch-depth: 2`
  suffices for PR merge-commit diffing against `origin/master`.
- **Alternatives considered**: Matrix of separate lint/typecheck/build jobs (rejected:
  3× setup cost, no parallelism benefit at this package count); GitHub-native
  `actions/cache` for turbo (rejected: constitution mandates remote cache; Vercel remote
  cache is zero-config with the token).

## D9. Reserved app directories

- **Decision**: `apps/cms|web|mobile` contain only `.gitkeep` — no `package.json`.
- **Rationale**: Workspace globs (`apps/*`) already include them for the future; without a
  `package.json` they are invisible to pnpm and turbo, so no fake scripts or empty-package
  hacks are needed. M1–M3 scaffold real apps in place.
- **Alternatives considered**: Stub packages with no-op scripts (rejected: pollutes
  `pnpm ls`, turbo output, and lockfile with lies).

## D10. Catalog scope

- **Decision**: Catalog pins exactly `react`, `react-dom`, `typescript`, `zod` — nothing
  else in this milestone.
- **Rationale**: Constitution III names precisely these as MUST-be-cataloged. Other shared
  deps can be promoted to the catalog later when a second consumer appears (a MINOR
  amendment is not needed — the constitution sets a floor, not a ceiling).
- **Alternatives considered**: Cataloging all root devDependencies (rejected: root-only deps
  gain nothing from the catalog and add indirection).
