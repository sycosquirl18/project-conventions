# Testing conventions

Tests should provide precise, useful evidence about our code at the lowest practical cost.
The suite should be overwhelmingly dominated by lightweight, deterministic unit tests, with very few higher-layer smoke tests.
More cases, more layers, and a higher coverage percentage are not inherently better.
Existing tests are not precedent: question their purpose, delete redundant coverage, and improve the design of what remains.
These are the standards for new work and review of existing tests, not a claim that the current suite already meets them.

The [coding conventions](coding-conventions.md) govern source organization.
The project's validation guide owns commands, required checks, and reporting; this document does not change those checks or the [delivery procedure](repository-rules.md#deliver-locally-first).

## Choose the lowest layer

Always prefer a lower-layer unit test over a higher-layer integration test.
Test as few layers as possible at once: a narrower boundary lets the test define its contract more precisely and identify failures more accurately.
Before adding an integration test because a feature seems hard to test, first try separating its logic from its dependencies.

| Layer | Appropriate evidence |
| --- | --- |
| Unit, the default | A module's behavior with controlled inputs and collaborators: parsing, validation, state transitions, rendering, scheduling, or error handling. |
| Narrow composition or adapter | A specific interaction that isolated units cannot establish, involving only the necessary real collaborators and synthetic external boundaries. |
| Full-stack or native smoke, exceptional | A small representative path proving actual platform or deployment wiring, not another copy of the lower-layer behavioral matrix. |

An API authorization check may need the real router, authentication, and handler, but not a browser, HTTP listener, unrelated route discovery, or persistent storage.
A render check usually needs a small synthetic DOM and mock records, not a server and the entire application's content.
A CLI argument check should call the parser or command directly, not repeatedly launch Node.
Do not assume that being discovered by Vitest, using localhost, or having a mocked provider makes a test lightweight.
Count transitive fixture setup, imports, builds, processes, data volume, and cleanup as part of the test.

## Design testable interfaces

Separate decisions from effects.
Prefer pure functions and small explicit inputs; inject clocks, randomness, storage, transport, workers, source readers, and process runners where those boundaries are relevant.
Use typed, testable and mockable interfaces, callbacks, or adapters rather than requiring a full environment to exercise logic.
Do not add an interface hierarchy when a function parameter would suffice.

Keep the code under test real and replace its external collaborators, not the behavior whose correctness is being asserted.
Fakes should honor the relevant contract and reject unexpected operations rather than returning permissive success for everything.
Assert observable results and meaningful interactions, including absence of forbidden work.
Do not couple tests to private methods, incidental call order, or implementation structure unless that ordering or interaction is itself the contract.

Prefer useful production lifecycle contracts, such as completion, cancellation, and disposal, over test-only backdoors.
Do not duplicate the production algorithm in the test or use the same implementation to manufacture both the actual and expected result.
A small fixture a reader can check by hand often provides stronger evidence than a large replay.

## Cover distinctions, not permutations

Start by identifying the normal behavior, meaningful boundaries, and distinct failure modes.
Choose representative inputs from each behaviorally different class; test a limit at and around its boundary when that distinction matters.
Do not enumerate every input, catalog item, theme, viewport, or combination when they exercise the same behavior.
Parameterized tests should make genuinely distinct cases clearer, not disguise a combinatorial matrix.

Give each contract an owning test layer.
Do not repeat the same policy in unit, service, browser, and CLI tests.
Keep limited overlap only when separating it would be needlessly impractical or the higher layer adds distinct wiring evidence.
When adding or changing behavior, first look for small, natural changes to existing tests that adequately exercise the new behavior.
New work does not necessarily require new tests.
Only add a new test when tweaking existing tests cannot provide adequate coverage while preserving their focused contracts and descriptive failure signals.
Preserve coverage of still-valid behavior when updating a test; do not replace a useful assertion merely to avoid adding a case.
For a bug, prefer a small regression at the lowest layer that exposes its cause, extending an existing test when practical.

It is fine to check several related outcomes in one test when doing so is trivial and avoids repeated setup.
For example, cancellation can be one test that verifies the draft is preserved, no commit occurs, and the busy state is released.
Do not split that into three nearly identical tests to follow a one-assertion rule.
Conversely, do not reduce the test count by hiding unrelated workflows in a giant scenario: count is not the goal, useful nonredundant evidence is.

## Make failures descriptive

Name tests for the condition and expected behavior: `cancelling an upload preserves the draft and never commits`, not `works`, `handles errors`, or `publishing tests`.
Use case labels and targeted assertions so a failure identifies the violated contract, input, and expected outcome.
Prefer a useful value comparison to a large boolean expression whose only diagnostic is `false`.
In a retained smoke journey, identify the failing stage rather than reporting only that the application is broken.

Verify the promised outcome, not a proxy.
A download-start notification does not prove bytes were saved; a navigation request does not prove the destination document is ready; a stopped client wait does not prove server work was cancelled.
Assert the smallest actual output or lifecycle event that proves the contract.
For error cases, check the relevant state preservation, absence of forbidden side effects, and explicit failure signal, not merely that some exception occurred.
Do not hide errors, filter unexpected diagnostics, or make a fake return success to get a test passing.

## Control time and asynchronous work

Do not write flaky or nondeterministic tests, or tests whose success reasonably depends on the machine being idle.
Routine unit tests must not race short real-clock deadlines, wait through real debounce periods, or assert elapsed execution speed.
Control random input and time zones; avoid dependence on test order, current date, machine configuration, or other processes.

Use fake clocks for scheduling rules and deferred promises, events, or injected completion callbacks for asynchronous work.
Wait for the operation's actual completion rather than polling its eventual side effects with a wall-clock budget.
For a cancellation or revocation race, hold the collaborator at a known point, change the state, then release it and check the result.
For a mocked provider timeout, trigger a controlled abort after the provider has started rather than waiting for a real timeout.
Do not replace sleeps with fixed numbers of microtask flushes: that still guesses when the work will finish.

The few approved native or transport checks may need bounded protocol waits to prevent hangs.
Wait for a specific observable event or ready state; subscribe before starting the action when required.
Do not depend on incidental setup taking long enough for another operation to finish.
If proving a lifecycle flush, for example, hold the autosave callback so a busy host cannot accidentally turn the check into an ordinary debounce save.
Bounded native waits do not make a test risk-free; they require the exceptional justification below.

Do not fix flakes with larger global timeouts, blanket retries, skipped assertions, disabled isolation, or arbitrary delays.
Investigate whether the test is unnecessary, then repair the cause or move its logic to a controllable layer.
Reproduce and recheck a genuine fix without using reruns to conceal failures.
Benchmarks and statistical studies are explicit investigations, not routine pass/fail tests against host speed.

## Test code with synthetic data

Test production code, not production data.
Use tiny, deliberately constructed records, documents, images, catalogs, and byte streams that belong to the contract.
Tests should not break because unrelated content was legitimately added or edited.
Do not copy the whole repository, parse a live collection, regenerate historical catalogs, or pin current inventory counts to test an algorithm or renderer.
Avoid exhaustive snapshots, hashes, exact editorial text, and generated-output assertions that merely establish that saved data is still itself.

Research artifacts are the output, not acceptance fixtures.
Preserve data, provenance, attribution, and reproduction tools, but test sampler and processing code with small controlled inputs instead of replaying large studies.
Use bounded, deterministic cases for sampling logic, not probabilistic frequency tolerances that can fail by chance.

This is not permission to remove production validation, integrity checks, privacy protections, or publication guards.
Test that validation code with synthetic valid and invalid inputs.
Real build and publication checks can enforce necessary artifact boundaries without turning the live dataset into a unit-test oracle.
Keep deliberate repository-wide lint or integrity checks explicit and centralized; do not hide repeated whole-root scans in feature fixtures.
Assert actual policy violations, not today's file count.

## Share patterns without hiding cost

Look for existing helpers before writing a fixture, mock, deferred gate, event observer, or assertion.
Cleanly abstract recurring test mechanisms and paradigms into shared library code, and use them consistently across modules.
Follow the same ownership and dependency rules as production code: local helpers for local concepts, shared helpers for genuinely shared mechanisms.

Keep helpers narrow, typed, and explicit about inputs, effects, completion, and cleanup.
Share the mechanism, not an ever-growing feature-specific scenario.
A common fixture must not quietly build the application, discover every route, create multi-megabyte files, or seed unrelated features for every consumer.
Allow callers to supply only the modules and data they need.
Share fixture construction, not mutable test state; each case must own its state and release its listeners, timers, workers, services, files, and processes even when assertions fail.

Do not build a testing framework or duplicate a working helper to make a trivial case look uniform.
An abstraction should reduce complexity and repeated mistakes without obscuring the contract or expanding the layers exercised.
Test meaningful behavior in reusable helpers, not trivial wrappers for their own sake.

## Keep very few higher-layer smoke tests

Full-stack integration tests are acceptable, but very few should exist.
Their role is representative smoke coverage: prove that the important pieces connect, not exhaustively retest them together.
Retain one small path for each genuinely distinct boundary that cheaper tests cannot establish.
Native input, real image decoding, a completed export, an isolated sign-in tab, actual module loading, or an offline artifact may justify such evidence; their presence does not justify adjacent policy or presentation matrices.
Synthetic setup does not remove the expense of real browsers, bundlers, sockets, filesystems, or subprocesses.

Any heavyweight test with a reasonable load-induced timeout risk must be justified to the owner before adding or retaining it as an accepted part of the suite.
Explain the specific regression it catches, why a lower-layer test or testable interface cannot establish that contract, what real resources it needs, and its remaining contention risk.
Document the agreed purpose and limits in the owning test guidance.
An existing test, a past flaky failure, or an agent's desire to demonstrate a change is not sufficient justification.
There is no arbitrary numerical quota that substitutes for this judgment.

Use small synthetic inputs, isolated profiles, and local services; never production credentials or live providers.
Serve existing build artifacts where artifact behavior matters rather than rebuilding inside every scenario.
Keep real compiler or transport checks only for distinct emitted-output or platform contracts, such as worker imports, standalone execution, stream cancellation, or failed-build preservation.
Keep argument, policy, and error matrices in-process.

Do not run layout, theme, zoom, or screenshot matrices as default feature acceptance tests.
Use focused manual or opt-in presentation checks for specific questions, distinct from the small functional core.
A screenshot capture alone does not prove correct rendering.
Opt-in coverage must also earn its existence: delete useless tests rather than moving them out of the default suite to preserve them.
Manual review of a UI change is not a requirement to add permanent browser coverage for every property observed.

## Patterns to avoid

| Problematic pattern | Why it is redundant or costly | Preferred pattern |
| --- | --- | --- |
| Whole-stack feature and browser matrices | Replay model, storage, authorization, cancellation, and error policies already owned by lower layers. | Keep lower-layer cases and only a small distinct wiring smoke. |
| Real clocks in otherwise mocked tests | Polling, sleeps, and save or timeout waits make correct behavior fail under contention. | Controlled scheduling, explicit completion, and held collaborators. |
| Whole-root fixtures and discovery | A feature test imports unrelated routes or copies and builds the project; cost and failure scope grow with the repository. | Explicit composition, in-memory inputs, and tiny adapter checks. |
| Filesystem, HTTP, CLI, and bundler permutations | Repeat platform setup to prove parsing, validation, or orchestration decisions. | Direct calls through injected I/O boundaries, with minimal real platform evidence. |
| Live-content and research self-tests | Recheck editorial data, saved counts or hashes, catalog reconstructions, or statistical reports rather than code. | Preserve the artifacts; test algorithms and renderers using mock data. |
| Exhaustive presentation and output replays | Repeated captures, artwork decoding, exports, and viewport sweeps add little distinct evidence. | One representative native output contract; targeted presentation review when useful. |
| Oversized shared fixtures | Even static checks pay for unrelated setup. | Small purpose-specific setup and reusable narrow mechanisms. |
| Incidental assertions and multiplied cases | Pin copy, DOM wrappers, or inventories, or test many equivalent inputs. | Stable behavior, representative boundaries, and related assertions grouped clearly. |
| Tests of contributor guidance itself | Machinery and policy matrices cannot enforce good judgment. | Keep contributor conventions as guidance; retain independent checks only for real executable contracts. |

## Reviewing a test

Before adding or retaining a test, be able to explain the bug it would catch, its owning contract, why this is the lowest practical layer, and what evidence is not already covered.
Identify any real time, I/O, global state, data growth, or hidden fixture work that can make it expensive or unreliable.
Make the expected failure signal understandable without reconstructing a large scenario.
Use measurements to find candidates, not to declare a fast test valuable or a slow test necessary.
Raw test counts and passing runs do not establish that coverage earns its cost.

When reducing a suite, delete unnecessary tests first, then simplify and mock the remainder.
Do not mechanically port every deleted browser assertion into a new unit matrix.
Preserve meaningful discovery, publication, HTTP, authorization, revocation, text-preservation, and input-boundary evidence at the appropriate layer.
Do not weaken a useful assertion or production safeguard merely to remove an expensive fixture.

## Repository placement

Use Vitest for unit and narrow composition tests, adjacent to the owning module as `<module>.test.ts`.
Exercise exported behavior rather than exporting private internals just for tests.
Use `// @vitest-environment happy-dom` only when DOM APIs are needed; keep pure and server logic in the default Node environment.
Native smoke and opt-in presentation checks belong under `tests/__smoke__/`, not hidden in the unit suite.
Use the project's validation guide for focused selection, required checks, and accurate reporting of what was actually run.
