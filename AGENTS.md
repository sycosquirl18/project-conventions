# Start here

Preserve unrelated work and protect secrets.
Do not change access, incur costs, merge, push, publish, or deploy without authorization.

Follow every matching row, revisiting the table if the scope changes.
Read the relevant sections, not every linked document.

| When | Read |
| --- | --- |
| Any task | [Working here](README.md#working-here) for purpose, boundaries, commands, and local exceptions. Find the behavior and read the nearest README that owns it. |
| Changing files | [Scope and approvals](repository-rules.md#scope-and-approvals) and [trust and privacy](repository-rules.md#trust-and-privacy). Identify the required checks before editing. |
| Writing or reviewing code | [Factoring](coding-conventions.md#factoring-and-organization), [style](coding-conventions.md#style), and [type safety](coding-conventions.md#type-safety-and-linting). |
| Moving code or sharing it across features | [Mechanisms and policy](coding-conventions.md#mechanisms-and-policy) and [completing an extraction](coding-conventions.md#completing-an-extraction). Check affected consumers. |
| UI, asynchronous work, or resources | [State, rendering and lifetime](coding-conventions.md#state-rendering-and-lifetime). |
| Behavior changes, test writing, or test review | [Test layer](testing-conventions.md#choose-the-lowest-layer) and [cases](testing-conventions.md#cover-distinctions-not-permutations), then the relevant sections on interfaces, fixtures, timing, or browser checks. |
| Docs, public APIs, or folder structure | [Ownership](documentation-conventions.md#ownership-and-scope) and [maintenance](documentation-conventions.md#editing-and-maintenance). For APIs, also read [source comments](documentation-conventions.md#source-comments). |
| Pausing or resuming unfinished work | [Session handoff](repository-rules.md#work-across-sessions) and the task branch's `handoff.md`, if present. |
| Commits, PRs, releases, or other handoffs | [Delivery](repository-rules.md#delivery) and the project's procedure. Reading a procedure does not authorize it. |
