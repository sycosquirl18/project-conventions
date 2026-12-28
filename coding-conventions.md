# Coding conventions

## Factoring and organization

Prefer extending an existing mechanism, even with a small explicit constraint, over duplicating it.
Within scope, favor clear designs over obsolete internal aliases, wrappers, or layouts.
Preserve user data, saved formats, public APIs, and deployment contracts unless explicitly changing them.

Read environment settings and select services at the application entry point.
Pass each feature only the values and capabilities it needs.

- Keep modules to one concept and functions small enough to name clearly.
  Prefer the smaller of equivalent designs.
- Group related TypeScript modules behind an `index.ts` containing only re-exports.
  Import across folders through these barrels, not deep relative paths.
- Keep helpers with their narrowest owner.
  Promote generally useful helpers to an existing shared module even with one caller.
  Split large utility files.
  Import another feature only for a domain dependency, never to borrow a helper.
- Share browser/server constants through their owning domain.
  Keep implementation limits, format sentinels, DOM keys, and algorithm-specific tolerances local.

## Mechanisms and policy

Factor what callers actually share, not coincidentally similar lines.
A shared transaction batch stages work; services decide retries and authorization.
Parameterize variations within a contract, not incompatible validation, error, timing, cancellation, or cleanup policies.

Shared libraries depend on narrow contracts, never feature implementations.
Expose runtime-neutral browser/server helpers through pure barrels that don't load browser lifecycle code.

## State, rendering and lifetime

Give each mutable concern one owner.
Derive ordinary control state in one synchronous render path, not separately in event handlers.
Preserve locks during initialization, in-flight work, and disposal.
Batch or defer rendering only for a demonstrated need, with timing tests.
Don't force clocks, workers, and awaited stages onto one scheduler when their ordering or cancellation differs.

Give replaceable bindings an idempotent disposer for listeners, timers, and other resources.
Document-lifetime entry points need no framework just for cleanup.
Capture mutable inputs before async work and reject stale results after the owner changes or is disposed.
Ending a browser wait doesn't prove server cancellation; starting a download doesn't prove it was saved.

## Completing an extraction

Migrate all equivalent consumers in scope, remove duplicates, and document exceptions.
Preserve public module URLs with pure re-exports when needed; new callers import the owner.
[Test the shared contract](testing-conventions.md#choose-the-lowest-layer) deterministically.
Keep consumer tests only for distinct wiring or lifetime behavior.
Verify imports in both browser and server artifacts when sharing code across runtimes.
Audit concurrent features against changed contracts even when checks pass.

## Style

- Use kebab-case filenames.
- Default to Biome with tabs for TypeScript; align editor and formatter settings.
- Prefer public declarations before private helpers without disrupting initialization or reordering unrelated code.
- Export only what other modules need, by name unless a tool expects a default configuration export.
- Keep types with their owner until unrelated modules need them.
- Order imports: Node built-ins, external packages, shared boundaries, sibling folders, relative modules.
- Prefer separate modules for pure helpers and stateful code.
- Treat 40 lines per function and 300 per module as review cues, not limits.
- Allow top-level side effects only in entry points.

## Type safety and linting

- Keep TypeScript strict and typecheck separately from linting and tests.
- Never use `any`.
  Narrow untrusted inputs from `unknown` at the boundary and reject unrecognized message kinds.
- Trust validated types and check only constraints they can't express.
  If an excluded state is possible, fix the type or boundary.
- Avoid casts; keep necessary JSON, DOM, or protocol casts narrow and local.
- Handle missing values without non-null assertions.
  Use shared DOM helpers such as `requiredElement` and `requiredQuery`.
- Prefer `undefined` for absence unless `null` has distinct meaning or an external contract requires it.
- Test non-booleans explicitly (`value !== undefined`, `text !== ""`, `items.length === 0`).
  Use `?.` for optional access and `??` for nullish defaults.
- Export a class rather than adding an `interface` solely for access control.
- With `noPropertyAccessFromIndexSignature`, use brackets for index signatures.
  If Biome suggests dot access, use a named key constant instead of weakening strictness.
- Map discriminated unions field by field: `{ kind: "out", ...inbound }` can overwrite `kind`.
  Check exhaustiveness at compile time, e.g. `msg satisfies never` after all cases.
