# Documentation conventions

Write for someone arriving with a checkout and a task, not the history of the conversation.

## Ownership and scope

- Give each fact one authoritative home.
  Link to that home instead of repeating it, including in high-level summaries.
  Configuration and source contracts own values, schemas, algorithms, and API behavior; documentation links to them.
- Give each document one topic and keep it close to the code it explains.
  Shared repository concepts belong at the root; project and subsystem concepts belong inside their folders.
- Give a folder its own `README.md` when responsibility, constraints, or navigation change there.
  Let the nearest parent cover trivial children.
  Describe responsibilities and link to relevant child READMEs by topic, not by listing every file.
- Use consistent sibling names such as `architecture.md` and `operations.md` when a topic needs more space.
  The folder path supplies context; avoid repeating the project name in filenames.
  The shared [task table](AGENTS.md) selects the conventions; the project's [Working here](README.md#working-here) section supplies local context.
  When using a snapshot, put local exceptions there or in the owning docs rather than editing the shared files.
- Record non-obvious constraints and why they matter in the owning README or architecture document.
  For example, "The model must run without a browser, so DOM imports belong in the view."
- Where competing patterns coexist, link to the preferred implementation and flag legacy patterns that new code shouldn't copy.
- Keep required procedures in the project and link them from the owning README.
  An agent skill can point to a procedure, but it must be possible to find and follow it without the skill.
- When the source of a generated artifact isn't obvious, name the editable input and regeneration command in the owning README.

Don't add documentation inside generated output, installed dependencies, version-control internals, or temporary workspaces.
Keep imported artifacts intact; document them in the owning folder.
Markdown fixtures and executable workflow Markdown are data or source, not prose to reorganize.
Keep internal documentation out of deployment artifacts.

## Source comments

Document non-obvious public contracts at their definitions, including those of types, fields, functions, and methods.
Use succinct JSDoc to explain what callers cannot infer from names and types: units, preconditions, side effects, failure behavior, lifetime, or cleanup.
Skip self-evident comments, repeated signatures, empty `@param` and `@returns` lists, and duplicate comments on re-exports.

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
