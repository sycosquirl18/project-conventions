# Bootstrap a project

Work in the target project, not in this conventions repository.
Start with the target's existing instructions and files.
Preserve its behavior, tools, and local constraints.
Initialization does not authorize publishing, deploying, or changing infrastructure.

## Install a local snapshot

Resolve the requested revision of `sycosquirl18/project-conventions` (default: `main`) to a commit once.
Use that commit for this procedure and all six files below.
If the project already records a revision, skip installation and setup.
Only [refresh the snapshot](#refresh-an-existing-snapshot) on request.

Copy these files unchanged to the same paths relative to the target root:

- [AGENTS.md](AGENTS.md)
- [.github/copilot-instructions.md](.github/copilot-instructions.md)
- [repository-rules.md](repository-rules.md)
- [coding-conventions.md](coding-conventions.md)
- [documentation-conventions.md](documentation-conventions.md)
- [testing-conventions.md](testing-conventions.md)

Do not copy this document or the kit's README.
If a destination already contains local guidance, preserve it in the target's README or owning docs before replacing the file.
If moving it would change its meaning, scope, or how a tool discovers it, stop and ask rather than overwrite it.

## Set up the project

Use the requested stack or the one already present.
Do not install a parallel toolchain to make an existing project match these defaults.

For an empty project with no other direction, the requested setup is an npm project with a lockfile and three development tools: strict TypeScript, Biome, and Vitest.
Keep their configuration in the project and respect any existing approval requirements.
Use the [coding conventions](coding-conventions.md#style) for formatting and the [testing conventions](testing-conventions.md#repository-placement) for test placement.
Keep application code in `src/` unless the chosen stack dictates otherwise.
Do not add a framework, sample application, or hosting setup without a reason.

Give the default TypeScript project non-interactive scripts:

- `npm run check` runs `biome check` without rewriting files.
- `npm run typecheck` runs `tsc --noEmit`.
- `npm test` runs `vitest run`, accepting a file filter after `--`.
- `npm run verify` runs the applicable checks together.

Include typechecking in `verify` with the first source file and tests with the first test file.
Do not invent placeholder code or passing tests for an empty project.

## Write the project's own README

Add a short `## Working here` section to the root `README.md`.
This is the local entry point used by [AGENTS.md](AGENTS.md), not another routing table.
Include the following facts directly or link to their authoritative locations **inside the project**:

- What the project does, its important constraints, and where the main responsibilities live.
- Prerequisites, setup from a fresh checkout, and how to run locally without production access.
- The actual commands and working directories for a focused check and the full required checks.
  If a check isn't applicable yet, say when it should join `verify`.
- Project-specific exceptions, how to hand off changes, and which actions need approval.
  If no integration procedure exists, leave changes for review.

Record `Conventions: sycosquirl18/project-conventions@<commit>` on one line with the full resolved commit ID.
That line identifies the update base; it is not a runtime instruction to fetch anything.
Keep local decisions outside the six shared files.
Add [folder READMEs](documentation-conventions.md#ownership-and-scope) as meaningful boundaries appear.

## Refresh an existing snapshot

Only refresh on request.
Compare the project's shared files with the recorded source commit before replacing them.
If the base is unavailable or a local file was changed or removed, flag the difference and resolve it with the owner first.

Apply the new snapshot as a set, adapting the project's `Working here` section and local procedures where needed.
Preserve project-specific decisions and update the recorded commit alongside the files.
Refreshing conventions is not a request to re-scaffold the application or switch tools.
