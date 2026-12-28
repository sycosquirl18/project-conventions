# Documentation conventions

Write for someone with only a checkout and a task.

## Ownership and scope

Give each fact one home and link to it.
Source and configuration own values, schemas, algorithms, and API behavior.
Keep local exceptions in [Working here](README.md#working-here) or owning docs, not shared guides.

Keep one topic per document, at the root for repository-wide guidance or beside the relevant code.
Use consistent filenames like `architecture.md` and `operations.md` without repeating the project name.
Add a `README.md` where responsibilities, constraints, or navigation change; let parents cover trivial children.

In the owning README:

- Describe responsibilities and link to child READMEs by topic, not file lists.
- Explain non-obvious constraints and their rationale, or link to local architecture notes.
- Where patterns compete, link to the preferred implementation and flag legacy alternatives.
- Link to required procedures inside the project so agents can find and follow them without skills.
- For generated artifacts of unclear origin, name the editable input and regeneration command.

Keep docs out of generated output, dependencies, version-control internals, and temporary workspaces.
Document imported artifacts without modifying them.
Treat Markdown fixtures and executable workflows as data or source, not prose.
Exclude internal docs from deployments.

## Source comments

Use JSDoc at public definitions only for what names and types don't convey.
Examples include units, preconditions, side effects, failures, lifetime, and cleanup.
Skip repeated signatures, empty tags, and duplicate comments on re-exports.

Explain tricky computations in place, focusing on reasons and invariants.
Comment a module only when its responsibility or boundary is unclear.

## Editing and maintenance

Keep prose concise; cut stale or duplicate material and conversation history.
Keep provenance, licenses, current decisions, and relevant compatibility or recovery rationale.
Don't present discarded designs as requirements.

Use one sentence per source line and relative Markdown links to stable headings.
Fix incoming links when moving or renaming a document.
