# Project conventions

**Initializing a project from this URL?** Follow [bootstrap.md](bootstrap.md) and make changes only in the target project.

Give a coding agent working in the target this prompt:

> Initialize this project according to the conventions at https://github.com/sycosquirl18/project-conventions.

An empty project defaults to strict TypeScript, Biome, and Vitest unless you specify another stack.
Existing projects keep their tools and local instructions.

## Returning to a project

Start with **that project's** `AGENTS.md`.
Its shared table tells you which conventions apply; `Working here` in its README tells you where the work belongs and how to run and verify it.
All required guidance lives in the checkout, not in this URL, a previous conversation, or an agent's private memory.

Updates are deliberate: ask the agent to [refresh the project's snapshot](bootstrap.md#refresh-an-existing-snapshot) from this repository.

## Working here

This repository is the source for the [shared instructions](AGENTS.md) and the [bootstrap procedure](bootstrap.md).
Change the shared guides here, not in individual copies.
Keep the table and the project layout described by the bootstrap procedure in sync.

This is a documentation-only project with no dependencies, build, or test runner.
Leave changes for review unless the owner requests publication.
