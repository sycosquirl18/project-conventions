# Repository rules

## Scope and approvals

Keep changes focused and use the simplest design that meets the need.
Preserve user data, saved formats, public APIs, and deployment contracts unless explicitly changing them.
Update affected docs and source comments alongside behavior.
Decide low-impact details yourself and complete safe, useful subsets where possible.
Ask when plausible outcomes differ materially.
Investigate vague bug reports and fix only evidence-backed defects.

Owner requests can override earlier reversible product preferences, not safeguards.
Get explicit approval for changes to security, privacy, infrastructure, service plans, paid resources, telemetry, identity, or storage scope.

Use existing tools and dependencies rather than rebuilding their features.
For dependencies beyond the requested setup, explain why built-ins or a simple implementation won't suffice.
Document maintenance costs and get approval before adding them.

## Trust and privacy

Verify the account, repository, visibility, and target environment before acting.
Leave other accounts and global Git or cloud settings untouched.
Isolate local development and tests from production.
Publish only intended artifacts, not the repository root by default.
Private repositories don't protect hosted files.

Keep credentials out of source, artifacts, logs, command arguments, and messages.
Log only what the project permits.
Enforce access at the resource boundary, not just in the UI.
Make an explicit privacy decision before adding persistence, including autosave.
On failure, preserve user input, report errors accessibly, and never imply success.

## Validation

Identify the project's required checks before editing.
Batch related edits, then check touched files and run focused tests.
Confirm the affected behavior, including consumers and integration boundaries.
Widen coverage on failures or uncertain scope.
Avoid repeating passing checks on unchanged inputs unless required by the delivery gate.

## Work across sessions

Only when deliberately pausing unfinished work, leave a brief `handoff.md` at the task branch root.
Include the goal, progress, evidence, blockers, and next step.
Verify it against the checkout on resuming.
When finished, move lasting decisions to their owning docs and remove the note.

## Delivery

Run the project's full required gate on the delivery revision and report limitations honestly.
Never suppress diagnostics, weaken assertions, or claim unrun checks passed.

Follow the project's handoff procedure; leave changes for review unless authorized to integrate.
Check publication triggers before pushing or merging.
Local test approval doesn't authorize deployment, and workflow exceptions apply only to that workflow.

Prefix external messages and commit subjects with exactly one robot emoji and a space: `🤖 ` by default or `🦾 ` for fixes or actions.
Keep the prefix out of program source.
