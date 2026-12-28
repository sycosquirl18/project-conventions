# Project conventions

Shared guidance for people and coding agents working on TypeScript projects.
This repository contains only the guidance, not an application or a toolchain.

## Before changing anything

Read the [repository rules](repository-rules.md), [coding conventions](coding-conventions.md), and [documentation conventions](documentation-conventions.md).
Follow the [testing conventions](testing-conventions.md) when adding, changing, or reviewing tests.
Use the [local-first delivery flow](repository-rules.md#deliver-locally-first) unless the owner requests a different handoff.

Use the project's README to find the owning folders, architecture, tools, and required checks for the task.

## Use in another project

Keep [AGENTS.md](AGENTS.md) and [.github/copilot-instructions.md](.github/copilot-instructions.md) at the same paths in the project.
If either file already exists, merge the pointers rather than replacing local instructions.
Keep the project's own README and choose how it should reach the four guides:

- **Copy:** Copy the four linked guides into the project root and add the [Before changing anything](#before-changing-anything) section to the project README.
  The relative links will work offline.
  Copied files need an explicit update when these conventions change.
- **Reference:** Add the following line to the project README instead.
  The link follows `main`; replace `main` with a commit SHA to pin a revision.

```markdown
Before making changes, follow the [shared project conventions](https://github.com/sycosquirl18/project-conventions/blob/main/README.md#before-changing-anything).
```

## What stays local

The project README should explain what the project does and how to set it up, run it, and validate changes.
Link to the owning documents for system boundaries, local exceptions, delivery targets, and operational procedures.
Keep those details in the project so the shared guides can be updated without overwriting them.
