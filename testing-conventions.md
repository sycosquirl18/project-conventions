# Testing conventions

Use the project's [focused and required checks](README.md#working-here).
These conventions guide test design, not which commands a project requires.

## Choose the lowest layer

Prefer small, deterministic unit tests.
Before reaching for an integration test because logic is hard to exercise, separate the decisions from their effects.

| Layer | What it proves |
| --- | --- |
| Unit, the default | A module's behavior with controlled inputs and collaborators. Call a CLI parser directly rather than repeatedly launching a process. |
| Narrow composition or adapter | An interaction isolated units can't establish. Authorization may need the real router, authentication, and handler, but not a browser, listener, or database. |
| Native or full-stack smoke, exceptional | Actual platform or deployment wiring, such as a browser saving a download. |

Give each contract one owning layer.
Keep higher-layer checks only for distinct evidence, not another run through the same policy cases.
Count the cost of imports, builds, processes, fixtures, and cleanup, even on localhost or with a mocked provider.

## Cover distinctions, not permutations

Choose representative inputs for normal behavior, meaningful boundaries, and distinct failure modes.
Test a limit at and around its boundary when the distinction matters.
Don't enumerate every item, theme, viewport, or combination that exercises the same behavior.

Extend a focused existing test when that preserves its purpose and useful assertions.
For a bug, prefer a small regression that exposes the cause.
Remove redundant tests rather than translating every expensive scenario into more unit tests.

Name the condition and outcome, such as `cancelling an upload preserves the draft and never commits`.
Check related results together: a single cancellation can also show that the busy state was released.
Use targeted comparisons that identify the failing input and result, not a large expression that only reports `false`.
Check the actual outcome, including preserved state and absence of forbidden effects, not just a notification or exception.

## Design testable interfaces

Keep the behavior under test real.
Inject external collaborators such as storage, transport, clocks, and randomness.
Use a function parameter when an interface hierarchy would add nothing.
Fakes should honor the relevant contract and reject unexpected operations.

Exercise public behavior, not private methods, incidental call order, or test-only backdoors.
Prefer useful production contracts for completion, cancellation, and disposal.
Don't duplicate the production algorithm in the test or use it to manufacture both the actual and expected result.

## Fixtures and helpers

Test production code with small synthetic data, not live content, whole repositories, or historical research runs.
Use inputs a reader can check by hand.
Avoid snapshots of editorial text, inventory counts, and hashes that simply confirm saved data is unchanged.
Keep real build and publication safeguards intact; test the validators with synthetic valid and invalid inputs.

Reuse narrow, typed helpers for recurring mechanisms, not large scenarios that quietly seed unrelated data or start services.
Share fixture construction, not mutable state.
Each test must release its listeners, timers, workers, files, and processes even when assertions fail.

## Control time and asynchronous work

Control time, time zones, and randomness instead of depending on the current date, host load, or test order.
Use fake clocks for scheduling and await explicit completion through promises, events, or callbacks.
For a cancellation race, hold the collaborator at a known point, cancel, then release it and check the result.
Neither sleeping nor flushing a fixed number of microtasks establishes completion.

Native checks may need a bounded wait to prevent hangs.
Subscribe to the relevant event before triggering it, or wait for an observable ready state.
Fix flaky tests at the cause or move the logic to a controllable layer.
Don't mask failures with blanket retries, inflated timeouts, skipped assertions, or disabled isolation.
Keep performance benchmarks separate from routine pass/fail tests.

## Keep very few higher-layer smoke tests

Retain one small path per distinct boundary that cheaper tests cannot establish, such as native input, worker imports, or a completed export.
Use isolated profiles, local services, and existing build artifacts, never production credentials or live providers.
Keep policy and error cases in-process.

Before adding or retaining a heavyweight test with a realistic risk of timing out under load, justify it to the owner.
Explain the regression it catches, why a cheaper check won't do, the resources involved, and the remaining risk.
Record the agreed purpose and limits with the test guidance.

Use a real browser when the behavior depends on it.
Inspect the result: a screenshot capture alone doesn't establish correct rendering.
Keep focused presentation checks separate from the functional suite; don't turn every manual observation into a permanent layout, theme, or viewport matrix.

## Repository placement

For new TypeScript projects, default to Vitest with `<module>.test.ts` next to the owning module.
Keep pure and server tests in Node; use a DOM environment only where needed.
Put native smoke and opt-in presentation checks in `tests/__smoke__/`, separate from the unit suite.
Use the project's existing runner and layout where established.
