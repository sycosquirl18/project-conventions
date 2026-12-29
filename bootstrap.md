# Bootstrap a project

Change only the target project.
Read its instructions first and preserve its behavior, tools, and constraints.
Setup does not authorize publication, deployment, or infrastructure changes.

If a conventions revision is recorded, skip installation and setup; [refresh](#refresh-an-existing-snapshot) only on request.
Resolve the requested revision of `sycosquirl18/project-conventions` (default `main`) to one commit for this procedure and all six files.

## Install a local snapshot

Before replacing a file, move local guidance to the project README or owning docs.
Stop and ask if moving it would change its meaning, scope, or how tools find it.

Copy only these files to the same paths, unchanged except for the target's line endings:

- [AGENTS.md](AGENTS.md)
- [.github/copilot-instructions.md](.github/copilot-instructions.md)
- [repository-rules.md](repository-rules.md)
- [coding-conventions.md](coding-conventions.md)
- [documentation-conventions.md](documentation-conventions.md)
- [testing-conventions.md](testing-conventions.md)

## Set up the project

Use the existing or requested stack and respect project approvals.
Prefer supported native runtimes and tools over emulation.
Compare architectures with separate locked installs, not shared binaries or global changes.
Exclude the root `AGENTS.md` from formatting, not other checks, to preserve its pinned table.
For Biome, append `!AGENTS.md` to `formatter.includes` or use `["**", "!AGENTS.md"]` if unset.

The following defaults apply **only to empty projects with no specified stack**.

Use npm with a lockfile and configure strict TypeScript, [Biome](coding-conventions.md#style), and [Vitest](testing-conventions.md#repository-placement) locally.
Ignore `node_modules/` and set `incremental: true` and `tsBuildInfoFile: "node_modules/.cache/tsconfig.tsbuildinfo"` in `compilerOptions`.
Use `src/` for application code.
Skip placeholder code and tests, sample apps, and unnecessary frameworks or hosting.

Define non-interactive scripts:

- `npm run check`: `biome check` without a fixed `.` so `npm run check -- <files>` narrows the read-only check.
- `npm run typecheck`: `tsc --noEmit`.
- `npm test`: `vitest run` (filter with `npm test -- <file>`).
- `npm run verify`: run `check`, adding `typecheck` with the first source file and `test` with the first test file.

Compose scripts so each check runs once per verification, even when standalone builds also typecheck.

## Write the project's own README

Add `## Working here` to the root `README.md`.
Provide these facts or in-project links, not another task table:

- Purpose, constraints, and where responsibilities live, linking to [folder READMEs](documentation-conventions.md#ownership-and-scope) as needed.
- Prerequisites, fresh-checkout setup, and how to run locally without production access.
- Commands and working directories for [validation](repository-rules.md#validation), including when to widen scope or enable deferred checks.
- Only project-specific exceptions, approvals, and handoff steps; link to the [shared rules](repository-rules.md) for the rest.

Record `Conventions: sycosquirl18/project-conventions@<commit>` on one line using the full commit ID.
This is the refresh base, not a runtime dependency.

## Refresh an existing snapshot

Compare all six working files and any staged versions with the recorded commit.
Use Git-normalized content, ignoring only CRLF/LF differences.
If the commit is unavailable or a file is missing or changed, stop and resolve it with the owner.

Update the six files and recorded commit together.
Adapt local docs as needed without changing project decisions, scaffolding, or tools.
