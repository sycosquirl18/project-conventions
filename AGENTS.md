# Start here

Protect secrets and preserve unrelated work.
Get authorization before changing access, incurring costs, opening PRs, pushing, merging, publishing, or deploying.

Read only the sections matching your task.
Revisit the table when scope changes, not for files you merely inspect or tests you only run.

| When | Read |
| --- | --- |
| Any task | Start at [Working here](README.md#working-here) and follow READMEs down to the owning folder, applying relevant parent rules and skipping unrelated siblings. |
| Before editing | [Scope and approvals](repository-rules.md#scope-and-approvals), [trust and privacy](repository-rules.md#trust-and-privacy), and [validation](repository-rules.md#validation). |
| Data or generated files | Source and regeneration steps in the owning README, if applicable. |
| Writing or reviewing code | [Style](coding-conventions.md#style); [type safety](coding-conventions.md#type-safety-and-linting) for TypeScript, validation, or lint. |
| Module structure or dependency wiring | [Factoring](coding-conventions.md#factoring-and-organization). |
| Sharing code or changing a shared contract | [Mechanisms and policy](coding-conventions.md#mechanisms-and-policy); trace affected consumers across folders and read their local guidance. |
| Code moves, extractions, or helper replacements | [Consumer and test migration](coding-conventions.md#completing-an-extraction). |
| UI, async work, or resources | [State, rendering and lifetime](coding-conventions.md#state-rendering-and-lifetime). |
| Behavior changes or tests | [Cases](testing-conventions.md#cover-distinctions-not-permutations); [layer](testing-conventions.md#choose-the-lowest-layer) for new or moved tests, plus relevant sections on interfaces, fixtures, timing, smoke tests, or placement. |
| Prose edits | [Maintenance](documentation-conventions.md#editing-and-maintenance). |
| New or reorganized docs or folders | [Ownership](documentation-conventions.md#ownership-and-scope). |
| Public APIs or code comments | [Source comments](documentation-conventions.md#source-comments). |
| Pausing or resuming work | [Session handoff](repository-rules.md#work-across-sessions). |
| Commits, PRs, releases, or handoffs | [Delivery](repository-rules.md#delivery) and the project's procedure. |
