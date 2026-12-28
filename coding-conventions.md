# Coding conventions

Follow the [repository rules](repository-rules.md) for approval boundaries and the project's tooling documentation for compiler or tool-specific exceptions.

## Factoring and organization

Prefer extending an existing mechanism over introducing another one, even when a small, explicit constraint keeps the shared design simpler.
Factor recurring concepts, not just identical lines: consumers can share an invalidation lifecycle while retaining different controls and renderers.
Keep abstractions tied to concrete callers and preserve their distinct error, timing, and cleanup contracts.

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
- Biome is the formatting source of truth; indentation uses tabs, with EditorConfig and VS Code workspace settings configured to match.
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
- Avoid casts.
  When a cast is necessary at a JSON, DOM, or protocol boundary, keep it local and use the narrowest useful type.
- Do not use non-null assertions.
  Check for `undefined` or `null`, provide a safe default, or throw an explicit error when missing data means corruption.
- Avoid truthiness checks for non-boolean values.
  Use `value !== undefined`, `value !== null`, `text !== ""`, or `items.length === 0` so the accepted states are visible.
- Prefer the most precise language feature for the job, within reason.
  Use optional chaining (`a?.b`) instead of `&&` guards, and `??` instead of `||` or `&&` when you mean "fall back on null/undefined".
- Use shared DOM helpers such as `requiredElement` and `requiredQuery` instead of `querySelector(...)!` or broad element casts.
- With `noPropertyAccessFromIndexSignature`, use bracket access for index-signature values.
  If Biome suggests literal dot access for those keys, keep TypeScript strictness and use a named key constant when needed.
- When forwarding between two discriminated unions, pick the fields you need explicitly rather than spreading the inbound message.
  TypeScript only drops excess properties on fresh object literals, so `{ kind: "out", ...inbound }` can silently overwrite the discriminant if `inbound` carries its own `kind`.
- Discriminated dispatchers use `switch (msg.kind)` with a `default` branch that checks `msg satisfies never` and throws an explicit error.
  Missing cases should fail at compile time and unexpected kinds should surface as runtime errors instead of silent drops.

## Documentation

Follow the [documentation conventions](documentation-conventions.md) for fact ownership, folder READMEs, navigation, source comments, and deletion of stale material.

## Testing

Follow the [testing conventions](testing-conventions.md) when adding, changing, or reviewing tests.
They cover unit-first design, testable interfaces, synthetic data, deterministic execution, shared patterns, nonredundant coverage, and exceptional smoke tests.
Use the project's validation procedure for commands and required checks; transpilation is not typechecking.
