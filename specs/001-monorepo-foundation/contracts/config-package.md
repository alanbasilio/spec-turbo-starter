# Contract: `@repo/config` Package Exports

**Date**: 2026-07-14 | **Plan**: [../plan.md](../plan.md)

`packages/config` is the shared-configuration package mandated by Constitution IV. Its
`exports` map is a contract consumed by every other package and app; entries may be added
but existing specifiers MUST NOT change shape without a constitutional amendment review.

## Export: `@repo/config/biome`

- **File**: `biome.json`
- **Consumers**: root `biome.json` (`"extends": ["@repo/config/biome"]`); nested package
  configs use `"extends": "//"` against the root instead of importing this directly.
- **Guarantees**: formatter + linter enabled, recommended rules, 2-space indent, 100-col
  lines, double quotes, import organizing on. Changing a rule here changes the whole repo.

## Export: `@repo/config/tsconfig.base.json`

- **File**: `tsconfig.base.json`
- **Consumers**: every package/app `tsconfig.json` via `"extends"`.
- **Guarantees**: `strict: true`, `moduleResolution: "bundler"`, `verbatimModuleSyntax`,
  `noUncheckedIndexedAccess`. Packages may add options but MUST NOT weaken `strict`.

## Export: `@repo/config/env`

- **File**: `src/env.ts`
- **API**:

  ```ts
  function defineEnv(opts: {
    server?: Record<string, ZodType>;   // server-only variables
    client?: Record<string, ZodType>;   // public variables (require clientPrefix)
    clientPrefix?: string;              // e.g. "NEXT_PUBLIC_", "EXPO_PUBLIC_"
    runtimeEnv: Record<string, string | undefined>;
  }): validated env object
  ```

- **Consumers**: each app's `env.ts` (M1–M3), imported by its build entry point.
- **Guarantees**: throws at build time with the offending variable named when validation
  fails (FR-007, SC-005); `emptyStringAsUndefined` always on; accessing a `server` variable
  from client code throws.

## Package scripts (every workspace package implements)

| Script | Contract |
| ------ | -------- |
| `lint` | `biome check .` scoped to the package (used by `turbo lint` in CI) |
| `typecheck` | `tsc --noEmit` against the package's own `tsconfig.json` (Constitution IV) |
