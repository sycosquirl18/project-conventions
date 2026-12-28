# Repository rules

## Scope and approvals

Use the simplest design that meets the need.
Keep the change focused and separate from unrelated work.
Follow [Working here](README.md#working-here) for project-specific constraints, workspace setup, and required checks.
Update the owning documentation when behavior changes, following the [maintenance guidance](documentation-conventions.md#editing-and-maintenance).

Explicit owner requests may supersede older reversible product preferences.
Choose sensible low-impact details and implement safe, useful subsets when possible.
Investigate vague bug reports; fix evidence-backed defects rather than inventing a failure.
Ask when materially different intended behaviors are equally plausible.
Product requests do not implicitly approve changes to security, privacy, spending, dependencies, publication, or infrastructure.
Do not remove or silently weaken those boundaries.

Use the project's existing tools and declared dependencies.
Before adding a dependency beyond the requested setup, explain why a built-in or plain implementation is insufficient, document the maintenance cost, and obtain approval.
Use supported capabilities of approved tools instead of parallel custom implementations.

## Trust and privacy

Keep credentials out of source, generated artifacts, logs, command arguments, and communications.
Publish only the intended artifacts, never the repository root by default.
A private repository does not make hosted files private.
Hidden UI is not authorization; enforce access at the boundary that controls the resource.

Preserve user input after errors, report failures accessibly, and do not silently substitute successful-looking output.
Autosave or new persistence requires an explicit privacy decision.
Follow the project's logging contract rather than dumping arbitrary errors or requests.
Keep local development isolated from production; production is not a test fixture.

Verify the intended account, repository, visibility, and target environment before acting.
Preserve unrelated work and accounts on shared machines; do not change global Git or cloud configuration.
Changes to plans, paid resources, telemetry, or identity and storage scope require approval.

## Work across sessions

Only when deliberately leaving unfinished work for a later session, put a short `handoff.md` at the task branch's root.
Record the goal, current state, relevant evidence, blockers, and next step, not a conversation transcript.
On resuming, check the note against the current work.
Remove it when finished and keep lasting decisions in their owning documentation.

## Delivery

The project defines how to validate, hand off, and integrate changes.
Run the applicable checks and report any limitations honestly.
Do not suppress diagnostics, weaken assertions, or claim unrun checks passed.

Unless an authorized procedure says otherwise, leave the result for review.
Finishing a task is not permission to push, open a PR, merge, or deploy.
Check what triggers publication before pushing or merging; authorization to test locally is not authorization to deploy.
Exceptions granted to a particular automated workflow do not transfer to ordinary contributors or agents.

Prefix every external communication, including commit subjects, with exactly one robot emoji followed by a space: `🤖 ` by default, or `🦾 ` for fix-focused or action-oriented content.
Do not insert that prefix into program source.
