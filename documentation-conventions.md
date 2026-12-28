# Documentation conventions

Documentation is a navigable tree of authoritative context, not a parallel description of every file.
Readers should load repository-wide constraints first, then descend only into the area they need.

## Ownership and scope

- Give each fact one authoritative home.
  Link to that home instead of repeating it, including in high-level summaries.
  Configuration and source contracts own values, schemas, algorithms, and API behavior; documentation links to them.
- Give each document one topic and keep it close to the code it explains.
  Shared repository concepts belong at the root; project and subsystem concepts belong inside their folders.
- Use `README.md` for each maintained folder's purpose and navigation.
  Describe responsibility, not every child file.
  Link to child READMEs by topic when readers need to descend, and to shared rules above when readers need a cross-cutting contract.
- Use consistent sibling names such as `architecture.md` and `operations.md` when a topic needs more space.
  The folder path supplies context; avoid repeating the project name in filenames.
  Keep `AGENTS.md` at the root as a pointer to the root README, not a second rulebook.

The folder rule covers source, tests, templates, infrastructure, and checked-in tool configuration.
A folder containing only a pointer back to the root instructions needs no separate index.
It excludes generated output, dependency installations, version-control internals, and temporary workspaces.
Imported artifacts keep their original bytes; document their containing folder without editing the artifact.
Markdown fixtures and executable workflow Markdown are data or source, not prose to reorganize.
Keep internal documentation out of deployment artifacts.

## Source comments

Document every exported function at its definition with succinct JSDoc.
This includes callable exports and public class and interface methods; pure barrel re-exports point to the original contract and need no duplicate comment.
Explain the contract that a caller cannot infer from the name and types: side effects, lifetime and cleanup, failure behavior, units, or important preconditions.
Do not repeat a signature as prose or mechanically add empty `@param` and `@returns` lists.

Comment complicated, unconventional, or non-obvious computations where they occur.
Explain the reason or invariant, not each statement.
Use a module-level comment only when its responsibility or boundary is not already evident.
Keep implementation explanations in source; prose documentation should link to that source rather than repeat the explanation.

## Editing and maintenance

Keep prose concise but sufficient to explain its topic and necessary non-obvious context.
Long analysis is justified only when the complexity requires it, not to retain a conversation transcript.
Delete stale, incorrect, dubious, redundant, or no-longer-useful historical material.
Retain provenance, licenses, current decisions, and compatibility or recovery rationale that still constrain the implementation.
Do not turn a discarded design into a current requirement.

Use relative Markdown links for repository navigation and stable headings for topic links.
Update incoming links when moving or renaming a document; do not leave a second copy as a workaround.
Use one sentence per source line for reviewable diffs.
Update the authoritative document or source comment in the same change as its behavior.
Run the project's documentation checks alongside the applicable code checks.
