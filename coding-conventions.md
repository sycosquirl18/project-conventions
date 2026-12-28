# Coding conventions

Use the project's declared toolchain and [local exceptions](README.md#working-here).
Apply language-specific advice only where relevant.

## Factoring and organization

Prefer extending an existing mechanism over introducing another one, even when a small, explicit constraint keeps the shared design simpler.
Factor recurring concepts, not just identical lines: consumers can share an invalidation lifecycle while retaining different controls and renderers.
Keep abstractions tied to concrete callers and preserve their distinct error, timing, and cleanup contracts.

Within the scope of the change, prefer the clearest current design.
Don't keep internal aliases, wrappers, or obsolete layouts solely for familiarity.
Preserve user data, saved formats, public APIs, and deployment contracts unless a change is explicitly intended.

Read environment settings and choose external services at the application's entry point.
Pass each feature only the values and capabilities it needs.

1. Each module is scoped to a single domain or concept.
   When two factorings are otherwise equal, prefer the smaller one.
2. Folders collect related modules and expose them through an `index.ts` barrel.
   Barrels are pure re-exports: no logic, no inline constants.
   Cross-folder imports go through the barrel; within a parent folder, prefer sibling-folder barrels over deep relative paths.
3. Utility scope follows usage.
   Genuinely cross-project utilities belong in an existing shared boundary; folder-scoped utilities stay in that folder; module-specific utilities may stay in the module.
   Promote a utility upward when it becomes generally useful, even if it only has one caller today.
   Split utility files when they grow large.
   Dependencies point toward those shared owners; do not import another feature merely to borrow a generic helper.
   Lateral feature imports are appropriate only for genuine domain dependencies.
4. Don't use `interface` purely for access control; exported classes are fine.
5. Functions are small and scoped.
   A function that's hard to name is usually doing too much.
6. Constants live at their narrowest reasonable scope.
   Share browser/server constants through the owning domain's shared boundary.
   Keep implementation capacity limits, format sentinels, DOM keys, and algorithm-only epsilons local.

## Mechanisms and policy

Share the mechanism; keep domain decisions with their owner.
A shared transaction batch owns staging, not a service's retry or authorization policy; a shared data guard narrows structure, not a domain schema.
Parameterize genuine differences in the same contract, but do not turn incompatible contracts into a configurable universal helper.
Different validation acceptance, error meaning, cancellation, or timing is a reason to keep policies separate even when their code looks similar.

Feature-neutral shared libraries must not import feature implementations.
Composition roots may select feature implementations; ordinary library modules depend on narrower shared contracts instead.
Runtime-neutral browser/server utilities use dedicated pure barrels rather than loading a browser lifecycle barrel.

## State, rendering and lifetime

Give each mutable concern one authoritative state owner and derive its UI from that state.
For ordinary controls, route related state changes through one synchronous render or refresh path rather than maintaining competing copies of enabled, selected, or displayed state in event handlers.
Share notification and lifecycle mechanisms, not an indiscriminate scheduler: audio clocks, progressive workers, and awaited processing stages retain their documented ordering and cancellation contracts.
Batching or deferring rendering needs a demonstrated reason and tests for the resulting timing.
Availability rendering must preserve initialization, in-flight work, and disposal locks.

Resource ownership determines cleanup.
Replaceable bindings release their listeners, timers, and retained resources through an idempotent disposer; a document-lifetime entry point does not need a new component framework just to match that shape.
Capture mutable input before asynchronous work, and reject stale completions when the owning context can change or be disposed.
Stopping a browser wait does not prove that server work was cancelled, and starting a download does not prove that the browser saved it.

## Completing an extraction

Migrate all equivalent consumers in the affected production boundary, remove their duplicate implementations, and document any intentional exceptions.
Preserve established public module URLs with pure compatibility re-exports when needed; new callers import the actual owner.
Exercise the shared contract with deterministic tests and retain only distinct consumer wiring and lifetime evidence under the [testing conventions](testing-conventions.md#choose-the-lowest-layer).
When promoting browser/server code, verify both publication artifacts; typechecking alone cannot prove that deployed imports resolve.
Passing the combined checks does not substitute for auditing concurrent features' use of a changed architectural contract.

## Style

- Files are named in kebab-case.
- Default to Biome with tabs for TypeScript.
  Keep editor settings consistent with the project's formatter.
- Generally put public declarations before private helpers so a reader can find the module's interface quickly.
  Respect initialization order; don't reorder unrelated code.
- Use named exports in maintained modules.
  Tool-required configuration entry points may use their conventional default export.
- Don't export unless necessary.
  Keep a symbol unexported when it's only used within its own module; add `export` only when another module actually consumes it.
  A narrow public surface keeps barrels honest and makes dead code easy to spot.
- Co-locate types with the code that owns them.
  Promote a type to a shared boundary only when unrelated modules need it.
- Import order: Node built-ins, external packages, shared boundaries, sibling folders, relative modules.
- Soft preference: a module is either "pure helpers" or "a stateful thing", not both.
- Soft smell signals: functions over about 40 lines, modules over about 300 lines.
  These are signals, not hard limits.
- No top-level side effects except in entry points.

## Type safety and linting

- Keep TypeScript strict flags enabled.
  Treat new compiler errors as design feedback rather than something to cast around.
- Do not use `any`.
  Prefer `unknown` at untrusted boundaries, then narrow with guards or sanitizers.
- **Trust the types.**
  Validate untrusted inputs at the boundary, then rely on the resulting types.
  Don't add defensive branches for states the type excludes.
  If a state really is possible, correct the type or the boundary; check only the remaining constraints the type cannot express.
- Avoid casts.
  When a cast is necessary at a JSON, DOM, or protocol boundary, keep it local and use the narrowest useful type.
- Do not use non-null assertions.
  Handle missing data where the type permits it.
- Prefer `undefined` for absence.
  Keep `null` when it has a distinct meaning or an external contract requires it.
- Avoid truthiness checks for non-boolean values.
  Use `value !== undefined`, `value !== null`, `text !== ""`, or `items.length === 0` so the accepted states are visible.
- Prefer the most precise language feature for the job, within reason.
  Use optional chaining (`a?.b`) instead of `&&` guards, and `??` instead of `||` or `&&` when you mean "fall back on null/undefined".
- Use shared DOM helpers such as `requiredElement` and `requiredQuery` instead of `querySelector(...)!` or broad element casts.
- With `noPropertyAccessFromIndexSignature`, use bracket access for index-signature values.
  If Biome suggests literal dot access for those keys, keep TypeScript strictness and use a named key constant when needed.
- When forwarding between two discriminated unions, pick the fields you need explicitly rather than spreading the inbound message.
  TypeScript only drops excess properties on fresh object literals, so `{ kind: "out", ...inbound }` can silently overwrite the discriminant if `inbound` carries its own `kind`.
- Make discriminated dispatch exhaustive at compile time, for example with `msg satisfies never` after handling every case.
  Reject unknown message kinds at the untrusted input boundary.
- Typecheck separately from linting and running tests; transpilation is not typechecking.
