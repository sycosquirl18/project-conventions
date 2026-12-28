# Repository rules

These rules govern work in the repository using them.
Topic-specific constraints live in the owning documentation linked from the project's README; they are not optional because they are local.

## Preserve the owner's intent

Use the simplest design that meets the need.
Update the owning documentation when behavior changes, following the [documentation conventions](documentation-conventions.md).

Explicit owner requests may supersede older reversible product preferences.
Choose sensible low-impact details and implement safe, useful subsets when possible.
Investigate vague bug reports; fix evidence-backed defects rather than inventing a failure.
Ask when materially different intended behaviors are equally plausible.
Product requests do not implicitly approve changes to security, privacy, spending, dependencies, publication, or infrastructure.
Do not remove or silently weaken those boundaries.

## Dependencies and execution

Author maintained code in strict TypeScript under the [coding conventions](coding-conventions.md).
Use the project's manifest as the dependency inventory and its tooling documentation for development-tool rationale.
Before adding a dependency, explain why a built-in or plain implementation is insufficient, document the maintenance cost, and obtain approval.
Use supported capabilities of approved tools instead of parallel custom implementations.

Follow the project's required validation steps.
Do not suppress diagnostics, weaken assertions, or replace real checks with unsupported claims.

## Trust and privacy

Keep credentials out of source, generated artifacts, logs, command arguments, and communications.
Publish only the intended artifacts, never the repository root by default.
A private repository does not make hosted files private.
Hidden UI is not authorization; enforce access at the boundary that controls the resource.

Preserve user input after errors, report failures accessibly, and do not silently substitute successful-looking output.
Autosave or new persistence requires an explicit privacy decision.
Follow the project's logging contract rather than dumping arbitrary errors or requests.
Keep local development isolated from production; production is not a test fixture.

## External operations

Verify the intended account, repository, visibility, and target environment before acting.
Preserve unrelated work and accounts on shared machines; do not change global Git or cloud configuration.
Changes to plans, paid resources, telemetry, or identity and storage scope require approval.

Prefix every external communication, including commit subjects, with exactly one robot emoji followed by a space: `🤖 ` by default, or `🦾 ` for fix-focused or action-oriented content.
Do not insert that prefix into program source.

## Deliver locally first

The default delivery target is the owner's local checkout of the default branch for user testing before publication.
Agents work in separate task branches and worktrees, not directly in that checkout.
Only an explicit owner instruction changes this delivery target or authorizes remote publication.
A finished task is not permission to push, create a PR, merge remotely, or deploy.

The examples below use `origin` and `main`; use the project's actual remote and default branch.

1. Start each distinct task from the latest fetched `origin/main` in its own branch and worktree.
   Use `git fetch origin main`, then `git worktree add -b <task-branch> <new-worktree-path> origin/main`.
   Do not switch, repurpose, or include uncommitted work from another task's checkout.
2. Make the focused change, run appropriate focused checks, and commit only the task's changes.
   Keep follow-up repairs on that task branch.
3. Run the project's complete required local checks in the clean, committed task worktree.
   Validation belongs to that exact task commit; edits, new commits, or a branch switch invalidate it.
4. Coordinate with other contributors before changing the owner's checkout, confirm it is clean and on the intended branch, then merge the validated task branch using ordinary Git.
   Preserve unpublished local commits and do not merge while another contributor is changing that checkout.
   A conflict-free merge is accepted without rerunning the full checks on `main`; unrelated check-ins do not invalidate branch validation.
   Merge conflicts, unavailable checks, and failed checks are blockers, not permission to reset, automatically resolve conflicts, skip checks, or publish.
   Resolve conflicts on the task branch, commit the resolution, and rerun its complete checks before retrying the merge.
5. After branch validation and conflict-free integration succeed, report the local checkout and commands actually run, and leave the result for user testing.
   Coordinate further integrations with that testing so the tested state is not silently replaced.
   Stop there: no automatic push, PR, or deployment.

Conflict-free Git merges are not proof of semantic compatibility.
For known interacting changes, shared contracts, or explicit whole-project invariants, incorporate the relevant current `main` changes into the task branch and validate their combination there.
Do not require revalidation merely because unrelated `main` commits arrived.
These are cooperative contributor rules, not an automated merge protocol.

## Deliver through pull requests

Pull requests are an explicitly requested alternative, not the default handoff.
When authorized, commit and push the task branch, create a PR into the default branch, and watch `gh pr checks <number> --watch`.
Repair failures on the same branch and PR until all required checks pass on the latest head.
Before an authorized remote merge, incorporate current default-branch changes and obtain fresh checks rather than relying on an earlier green run.
Report the ready PR link and leave merging to the owner unless separately authorized.

Do not push directly to the default branch without an explicit owner request.
Check what triggers publication before pushing or merging; authorization to test locally is not authorization to deploy.
Exceptions granted to a particular automated workflow do not transfer to ordinary contributors or agents.
