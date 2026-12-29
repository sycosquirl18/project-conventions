# Testing conventions

## Choose the lowest layer

Test each contract at the cheapest layer that proves it.
Separate decisions from effects before moving up a layer.
Count imports, builds, processes, fixtures, and cleanup even with local fakes.

- **Unit (default):** Use controlled inputs for deterministic tests, like calling a CLI parser directly.
- **Composition or adapter:** Combine only what the interaction requires, such as router, authentication, and handler for authorization.
- **[Native or full-stack smoke](#keep-very-few-higher-layer-smoke-tests):** Reserve for actual platform or deployment wiring.

## Cover distinctions, not permutations

Choose representative successes, distinct failures, and values at and around meaningful limits.
Extend a focused test if its purpose and useful assertions stay intact.
For bugs, prefer a small regression that exposes the cause.
Remove redundant cases rather than recreating them at a lower layer.

Name the condition and outcome, and assert related effects together.
For `cancelling an upload preserves the draft`, also verify the busy state clears and nothing commits.
Don't stop at a notification or exception.
Use comparisons that identify the failing input and result.

## Design testable interfaces

Exercise real public behavior, not private methods, incidental call order, or test-only hooks.
Expose completion, cancellation, and disposal through production contracts.
Inject collaborators such as storage or transport; a function often suffices.
Fakes should honor the contract and reject unexpected operations.
Don't copy the production algorithm or use it to generate expectations.

## Fixtures and helpers

Use small, hand-checkable synthetic inputs, not live content, whole repositories, or historical runs.
Avoid snapshots of text, counts, or hashes that merely confirm saved data hasn't changed.
Keep build and publication safeguards intact; test validators with valid and invalid fixtures.

Share narrow, typed fixture builders, not mutable state or hidden service setup.
Release listeners, timers, workers, files, and processes even on failure.

## Control time and asynchronous work

Control clocks, time zones, and randomness independently of host load or test order.
Use fake clocks for scheduling and await explicit completion, not sleeps or fixed microtask counts.
For cancellation races, pause a collaborator, cancel, release it, then check the result.
Bound native waits: subscribe before triggering an event or wait for observable readiness.

Fix flaky tests at the cause or move the logic to a controllable layer.
Don't mask failures with blanket retries, inflated timeouts, skipped assertions, or disabled isolation.
Profile startup, environment setup and imports before tuning workers.
Keep benchmarks separate from routine tests.

## Keep very few higher-layer smoke tests

Keep one small path per distinct boundary and test policy and error cases in-process.
Use isolated profiles, local services, and existing builds, never production credentials or live providers.
Bound concurrency to independent groups and preserve isolation, coverage, and failure reporting.
Keep it opt-in until measurements show it's faster and reliable under load.

Before adding or keeping a heavy test at risk of timing out under load, justify it to the owner.
Explain the regression, why cheaper checks won't catch it, resource costs, and remaining risk.
Document the agreed purpose and limits.

Use a real browser when behavior depends on it.
Inspect the result; capturing a screenshot alone doesn't verify rendering.
Avoid turning focused presentation checks into a matrix of themes and viewports.

## Repository placement

Keep established runners and layouts.
For new TypeScript projects, default to Vitest with `<module>.test.ts` beside its module.
Run pure and server tests in Node; use a DOM only when needed.
Keep native smoke and opt-in presentation checks in `tests/__smoke__/`, outside the unit suite.
