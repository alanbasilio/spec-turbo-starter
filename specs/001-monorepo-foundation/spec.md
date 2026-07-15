# Feature Specification: Monorepo Foundation

**Feature Branch**: `001-monorepo-foundation`

**Created**: 2026-07-14

**Status**: Draft

**Input**: User description: "Monorepo foundation for create-turbo-boilerplate. Outcome: a
repository where any dev clones, runs a single setup command and has the full environment
working, with automatic quality guarantees from the very first commit."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Clean-Machine Onboarding (Priority: P1)

A developer on a fresh Linux or macOS machine clones the repository, runs the documented
install and setup commands, and ends up with a fully working development environment: local
database running, environment files in place, git hooks installed, and the development task
starting without errors.

**Why this priority**: This is the core promise of the boilerplate — if onboarding fails or
requires undocumented manual steps, every other guarantee is irrelevant. It is the first
thing every future project initialized from this template will experience.

**Independent Test**: On a machine (or container) that has only the documented prerequisites,
run clone → install → setup → dev and confirm zero errors and a running environment.

**Acceptance Scenarios**:

1. **Given** a clean machine with only the documented prerequisites, **When** the developer
   runs install, the single setup command, and the dev task, **Then** everything completes
   without errors on both Linux and macOS.
2. **Given** the setup command has run, **When** the developer inspects the environment,
   **Then** a local Postgres instance is up and ready for the CMS, env files exist, and git
   hooks are active.
3. **Given** the repository is opened in the versioned editor configuration, **When** the
   developer saves a file, **Then** the default formatter is applied and the recommended
   extensions are suggested.

---

### User Story 2 - Commit-Time Quality Gates (Priority: P2)

A developer attempts to commit work. Badly formatted staged files are automatically fixed or
the commit is rejected; commit messages that do not follow the conventional format are
rejected with a clear explanation.

**Why this priority**: "Quality from the very first commit" is the second half of the
feature's outcome statement. Gates must exist before any app code lands (future milestones
depend on them).

**Independent Test**: Stage a deliberately badly formatted file and attempt commits with
invalid and valid messages; observe rejection/fix behavior without needing any other story.

**Acceptance Scenarios**:

1. **Given** staged changes, **When** the developer commits with the message "wip", **Then**
   the commit is rejected with a message explaining the conventional format.
2. **Given** a badly formatted staged file, **When** the developer commits with "feat: x",
   **Then** the file is auto-fixed as part of the commit or the commit is rejected.
3. **Given** a well-formatted staged file and a conforming message, **When** the developer
   commits, **Then** the commit succeeds and only staged files were checked.

---

### User Story 3 - Unified Tasks with Reliable Caching (Priority: P3)

A developer runs repository-wide tasks (dev, build, lint, typecheck, test) from the root.
One root command formats and lints the whole repo using a single shared configuration.
Re-running a task with no changes completes from cache.

**Why this priority**: Orchestration and caching make the monorepo usable day to day and are
the foundation CI builds on, but they only demonstrate value once the workspace (US1) exists.

**Independent Test**: Run each task twice from the root with no intervening changes and
confirm the second run is a cache hit; run the root lint/format command and confirm it covers
every package.

**Acceptance Scenarios**:

1. **Given** a workspace with no changes since the last run, **When** the developer re-runs
   build (or lint, typecheck, test), **Then** the task completes as a cache hit.
2. **Given** any package in the workspace, **When** the root format/lint command runs,
   **Then** that package's files are formatted and linted using the shared configuration.
3. **Given** a change in a single package, **When** a task runs, **Then** only affected
   packages re-execute; the rest come from cache.

---

### User Story 4 - CI Skeleton with Remote Cache (Priority: P4)

A developer opens a pull request. The pipeline runs lint, typecheck, and build only for
affected packages, reusing a remote cache so unchanged work is never recomputed.

**Why this priority**: CI is the enforcement backstop for all previous stories, but it can
only be wired after tasks and caching (US3) exist locally.

**Independent Test**: Open a PR with no code changes after a previous CI run and confirm the
build step completes from the remote cache.

**Acceptance Scenarios**:

1. **Given** an open PR, **When** the pipeline runs, **Then** lint, typecheck, and build
   execute for affected packages and the PR is blocked on failure.
2. **Given** a PR whose tasks already ran with identical inputs, **When** the pipeline
   re-runs, **Then** tasks complete using the remote cache.

---

### Edge Cases

- Setup command run when Docker (or the container runtime) is not running: the command MUST
  fail fast with a clear, actionable message rather than hanging or half-configuring.
- A required environment variable is missing at build time: the build MUST fail with a
  message naming the missing variable (never a generic runtime crash later).
- A developer bypasses local hooks (e.g., `--no-verify`): CI remains the backstop — the same
  checks fail the PR.
- Setup command run twice: the second run MUST be idempotent (no errors, no duplicated
  state).
- Cache invalidation: changing an environment variable consumed at build time MUST
  invalidate the relevant task cache (no stale builds served).

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Repository MUST be a pnpm workspace with `apps/` (containing `cms`, `web`,
  `mobile` as reserved directories) and `packages/` (containing `api-client`, `config`,
  `schemas`), with workspace catalogs guaranteeing a single version of React, TypeScript,
  and Zod across all packages.
- **FR-002**: Repository MUST provide orchestrated tasks for dev, build, lint, typecheck,
  and test, where running the same task twice with no changes results in a cache hit.
- **FR-003**: One command at the root MUST format and lint the entire repository; every
  package MUST consume the shared configuration from `packages/config` (no per-package
  divergent rules).
- **FR-004**: Pre-commit MUST run lint/format only on staged files, fixing or rejecting
  non-conforming files.
- **FR-005**: Commit messages that do not follow conventional commits MUST be rejected at
  commit time with an explanatory message.
- **FR-006**: One command MUST bring up a local Postgres instance ready for the CMS to use
  (correct database, user, and credentials pre-provisioned).
- **FR-007**: Builds MUST fail with a clear message naming the missing variable when a
  required environment variable is absent; a versioned `.env.example` MUST document every
  required variable.
- **FR-008**: A CI pipeline MUST run lint, typecheck, and build for affected packages on
  every PR, using a remote cache; a re-run with identical inputs MUST complete from cache.
- **FR-009**: Editor configuration (default formatter, recommended extensions) MUST be
  versioned in the repository.
- **FR-010**: A single documented setup command MUST prepare the full local environment
  (env files, local infra, git hooks) and MUST be idempotent.
- **FR-011**: Toolchain versions (Node version, package manager version) MUST be pinned in
  versioned files so every machine resolves identical versions.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A developer on a clean Linux or macOS machine goes from clone to a running
  development environment using only documented commands, with zero errors and zero
  undocumented manual steps.
- **SC-002**: 100% of commits with non-conforming messages are rejected locally (e.g.,
  "wip"); 100% of conforming messages (e.g., "feat: x") pass the message check.
- **SC-003**: A badly formatted staged file never reaches the repository unformatted: it is
  auto-fixed or the commit is rejected, in 100% of attempts.
- **SC-004**: Re-running the full build with no changes completes from cache both locally
  and in CI, finishing in a fraction of the cold-run time (target: ≥ 80% faster).
- **SC-005**: A build missing a required environment variable fails before completion with
  a message that names the exact variable, in 100% of cases.
- **SC-006**: Every environment variable required by any package is documented in the
  versioned example file (zero undocumented variables).

## Assumptions

- Named technologies (pnpm, Postgres, React, TypeScript, Zod, conventional commits) are
  mandated by the project constitution v1.0.0 (Principles II, III, IV, VII, IX) and are
  therefore requirements of the deliverable itself, not open implementation choices.
- Documented prerequisites for a developer machine are: a Node version manager, the pinned
  Node version, corepack-enabled package manager resolution, and a Docker-compatible
  container runtime. These are prerequisites, not part of the setup command's job.
- Reserved app directories (`apps/cms`, `apps/web`, `apps/mobile`) contain no application
  code in this milestone; they exist so workspace globs, task orchestration, and CI filters
  are correct from day one. App code arrives in milestones M1–M3.
- Test infrastructure (frameworks, coverage gates) is out of scope (M4); the `test` task
  exists in orchestration but may have no test suites to run yet.
- The npm CLI distribution is out of scope (M5).
- Remote cache credentials are available to CI as secrets; contributors without credentials
  still get correct (slower) uncached builds.
- Windows is supported only via WSL; native Windows is not an acceptance target.

## Out of Scope

- Any application code for CMS, web, or mobile (milestones M1–M3).
- Test frameworks, test suites, and coverage enforcement (milestone M4).
- The `create-turbo-boilerplate` npm CLI (milestone M5).
- Deployment, hosting, and release automation.
