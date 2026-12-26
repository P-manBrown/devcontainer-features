---
schema: gc.build.requirements.v1
workflow:
  id: df-2d7
  formula: superpowers-build
methodology:
  pack: superpowers
  name: superpowers-brainstorming
producer:
  formula: superpowers-brainstorming
  stage: write-requirements-spec
  attempt: 1
status: approved
trace:
  upstream:
    - path: docs/design/specs/devcontainer-git-spice-repo-init/brainstorming/design-candidate.md
      hash: sha256:6dcb60138e2c7a2078cf272f0e13e7c0dd7c5cb6927d077e254085bae9326e90
      ids: [REQ-001, REQ-002, REQ-003, REQ-004, REQ-005, REQ-006, REQ-007, REQ-008, REQ-009, REQ-010, REQ-011]
    - path: docs/design/specs/devcontainer-git-spice-repo-init/brainstorming/approval-summary.md
      hash: sha256:2790a8af4cd6ceda8f7bbd571d13146c68a5363e9cbd9f267dcdd53aec97eb69
    - path: beads/df-gpk
      hash: bead:df-gpk
  coverage:
    - id: REQ-001
      status: covered
    - id: REQ-002
      status: covered
    - id: REQ-003
      status: covered
    - id: REQ-004
      status: covered
    - id: REQ-005
      status: covered
    - id: REQ-006
      status: covered
    - id: REQ-007
      status: covered
    - id: REQ-008
      status: covered
    - id: REQ-009
      status: covered
    - id: REQ-010
      status: covered
    - id: REQ-011
      status: covered
---

# Requirements: git-spice clone setup in `.devcontainer/postCreateCommand.sh`

- Workflow root: `df-2d7` (superpowers-build); input work bead: `df-gpk`
- Producer lane: `df-a67` (requirements.write-requirements-spec), iteration 1, attempt 1
- Approved design: `docs/design/specs/devcontainer-git-spice-repo-init/brainstorming/design-candidate.md` (approved autonomously by lane `df-ej7`; see `approval-summary.md`)
- Design-doc mirror: none. This artifact already lives in the target repository, under the repository's own spec location (`docs/design/specs/`). A second copy under `docs/superpowers/specs/` would add a directory that the repository does not use. This lane commits nothing.

## Coverage

| ID | Requirement | Status |
|----|-------------|--------|
| REQ-001 | Insert the exact 3 lines, as one block, in the given order, right after `echo 'Setting up git-spice...'` | covered |
| REQ-002 | `repo init` comes before every `git config --local spice.*` line | covered |
| REQ-003 | Re-running the setup on an initialized clone keeps tracked branches (no `--reset`) | covered |
| REQ-004 | No other change: the content of PR #94 and the rest of the script stay as they are | covered |
| REQ-005 | One branch `chore/init-git-spice-in-post-create`, stacked on PR #94's branch, made with git-spice | covered |
| REQ-006 | One English commit; the PR follows the repo's PR rules, is open, not a draft, and not merged | covered |
| REQ-007 | Dry-run and patch-id check before any push, with the listed stop conditions | covered |
| REQ-008 | Create the PR, then submit downstack with `--update-only --nav-comment=false` so #94 and the new PR form one native stack | covered |
| REQ-009 | Auth with a per-command `GITHUB_TOKEN` from `gh auth token`; nothing stored; no reviewers added | covered |
| REQ-010 | Verification is run, and the PR's Testing section reports what was and was not verified | covered |
| REQ-011 | `set -eu` stays, and there is no failure fallback; the no-local-`main` risk is stated in the PR | covered |

## Problem Statement

A new Dev Container gets a clone that git-spice has not initialized, and git-spice's merge command is not set up. Each person has to run `git-spice repo init` and set the merge config by hand. The human asked (2026-12-26 23:34 JST, quoted in `df-gpk`) for `.devcontainer/postCreateCommand.sh` to do this every time a container is created. The change is stacked as one PR on open PR #94 (`chore/disable-git-spice-navigation-comment`, which adds `spice.submit.navigationComment false`), and the PR is left open for the human's review.

## W6H

| Question | Answer |
|----------|--------|
| Who | Developers who create a Dev Container for this repository. The change is made by the implementation lane; the human reviews the PR. |
| What | Add 3 lines to `.devcontainer/postCreateCommand.sh`: `git-spice --no-prompt repo init --trunk main --remote origin`, `git config --local spice.experiment.merge true`, `git config --local spice.merge.method squash`. |
| When | The lines run on every container creation (postCreate). The PR is made now, on top of open PR #94. |
| Where | `.devcontainer/postCreateCommand.sh`, in the git-spice block. Branch `chore/init-git-spice-in-post-create`, with parent `chore/disable-git-spice-navigation-comment` (local and origin head `eb88300a7a03bf4d2c045b250c57a84dc045cbd2`, PR base `main`). |
| Why | Every new container gets a clone that git-spice is ready to use, and git-spice's own merge command squash-merges. |
| Which | Approach A of the design: the 3 lines inserted as one block between the git-spice echo and #94's comment and setting. Approaches B (split lines) and C (extra comments or a fallback) are rejected. |
| How | `git-spice branch create --no-commit`, then `git-spice commit create`; dry-runs; `git-spice branch submit` to create the PR; then `git-spice downstack submit --update-only --nav-comment=false --no-prompt` from the new branch. |

## User Stories

- US-1: As a developer, when I create a Dev Container, I want the clone to be initialized for git-spice with trunk `main` and remote `origin`, so I can use git-spice at once. (REQ-001, REQ-002)
- US-2: As a developer whose clone already tracks git-spice branches, I want re-creating the container to keep those branches tracked. (REQ-003)
- US-3: As a developer, I want git-spice's merge command to be enabled and to squash-merge, which matches the repository's squash merges. (REQ-001)
- US-4: As the reviewing human, I want one open PR stacked on #94, in one GitHub native stack with #94, with #94's content unchanged, so I can review the stack as a whole. (REQ-004 to REQ-008)

## Technical Stories

- TS-1: Edit the git-spice block of `.devcontainer/postCreateCommand.sh` on the new branch so that it reads exactly as below. Nothing else in the file changes. (REQ-001, REQ-002, REQ-004)

  ```bash
  echo 'Setting up git-spice...'
  git-spice --no-prompt repo init --trunk main --remote origin
  git config --local spice.experiment.merge true
  git config --local spice.merge.method squash
  # Stop git-spice from adding a stack navigation comment to pull requests.
  # .git/config is shared by every worktree, so setting it once here is enough.
  git config --local spice.submit.navigationComment false
  ```

- TS-2: Follow the repository's `git-spice-workflow` skill. (REQ-005, REQ-006)
  1. Run `git-spice ls --all`.
  2. Check out `chore/disable-git-spice-navigation-comment` and run `git-spice branch create chore/init-git-spice-in-post-create --no-commit`.
  3. Make one commit with `git-spice commit create`. Show the Japanese translation of the message before committing, as the skill asks.
- TS-3: Before any push, run both dry-runs. If #94's branch would also be pushed, compare `git patch-id` of local and origin. (REQ-007)
  - `git-spice branch submit --dry-run --no-prompt --nav-comment=false`
  - `git-spice downstack submit --dry-run --update-only --nav-comment=false --no-prompt`
- TS-4: Submit in this order. (REQ-008)
  1. Create the PR with `git-spice branch submit --no-prompt --nav-comment=false`, with the title and body from REQ-006 and base = #94's branch. `--update-only` never creates a PR, so this step comes first.
  2. From the new branch, run `git-spice downstack submit --update-only --nav-comment=false --no-prompt`.
- TS-5: Prefix every network `git`/`git-spice`/read-only `gh` command with `$GC_CITY/assets/bin/net-retry` (City rule 4). Pass the token only for that command, for example `GITHUB_TOKEN="$(gh auth token)" "$GC_CITY/assets/bin/net-retry" git-spice ...`. (REQ-009)

## Behavior Requirements

- REQ-001: The script contains these 3 lines, exactly as written, as one consecutive block, in this order, right after `echo 'Setting up git-spice...'` and right before #94's comment line `# Stop git-spice from adding a stack navigation comment to pull requests.`:
  1. `git-spice --no-prompt repo init --trunk main --remote origin`
  2. `git config --local spice.experiment.merge true`
  3. `git config --local spice.merge.method squash`

  No comment or other line is added with them.
- REQ-002: In the git-spice block, the `repo init` line comes before all three `git config --local spice.*` lines: `spice.experiment.merge`, `spice.merge.method` and `spice.submit.navigationComment`.
- REQ-003: The `repo init` line does not pass `--reset`. Running the git-spice block again on a clone that is already initialized exits 0 and keeps every tracked branch and its parent.
- REQ-004: The only diff between the new branch and `chore/disable-git-spice-navigation-comment` is the 3 added lines (3 insertions, 0 deletions, one file). The commits and content of #94's branch are not changed, and #94's PR base stays `main`.
- REQ-005: The new branch is named `chore/init-git-spice-in-post-create`. It is made with `git-spice branch create --no-commit` while #94's branch is checked out, and git-spice tracks it with parent `chore/disable-git-spice-navigation-comment`. It is not cut from `main`.
- REQ-006: Commit and PR text:
  - There is exactly one commit, made with `git-spice commit create`.
  - The subject is an English Conventional Commit of type `chore`, for example `chore: initialize git-spice and enable squash merge in postCreateCommand.sh`.
  - The body gives the reason: every new container gets a clone that git-spice is ready to use, and re-running is safe because `--reset` is not passed.
  - The PR title equals the commit subject.
  - The PR body is in English, has a `Changes` section (the final state: the 3 lines and why each exists) and a `Testing` section (REQ-010).
  - The PR title and body contain no Japanese characters.
  - The PR base is #94's branch. The PR is not a draft, stays open, and is not merged.
- REQ-007: Before any push, both dry-runs in TS-3 are run. If either shows that #94's branch would be pushed, `git patch-id --stable` of local `chore/disable-git-spice-navigation-comment` must equal that of `origin/chore/disable-git-spice-navigation-comment`. The lane stops, pushes nothing further, and reports to mayor in any of these cases:
  - the patch-ids differ;
  - #94's PR base would change;
  - reviewers would be added;
  - a restack has a conflict. The lane does not resolve the conflict.
- REQ-008: The PR is first created with `git-spice branch submit` (TS-4 step 1). Then `git-spice downstack submit --update-only --nav-comment=false --no-prompt` is run from the new branch, and #94 and the new PR appear as one GitHub native stack. If they do not, the lane stops and reports to mayor.
- REQ-009: git-spice auth uses `GITHUB_TOKEN="$(gh auth token)"`, set only for the command being run. The token is not written to any file, config or environment that outlives the command, and the human's login is not used. No reviewers are added to either PR.
- REQ-010: The implementation runs these checks and the PR's Testing section reports each result:
  - `bash -n .devcontainer/postCreateCommand.sh` passes.
  - `git diff chore/disable-git-spice-navigation-comment -- .devcontainer/postCreateCommand.sh` shows only the 3 added lines, and `grep -n` shows the `repo init` line before every `git config` line of the git-spice block.
  - In a scratch git repository with a local `main` and an `origin` remote:
    1. run `repo init`;
    2. create two tracked branches;
    3. run the 3 lines again;
    4. check that `git-spice ls` still shows both branches with their parents;
    5. check that `git config --local --get spice.experiment.merge` gives `true` and `git config --local --get spice.merge.method` gives `squash`.
  - In the scratch repository, `repo init` exits 0 when `origin` points at an unreachable URL, which shows it needs no network.
  - The Testing section states what was not verified: an actual Dev Container rebuild, and shellcheck (not installed locally, and no CI job covers this script).
- REQ-011: The script keeps `set -eu`, and no `||` fallback is added. The PR (in Testing or a notes line) states the accepted risk: postCreate now stops at `repo init` when the clone has no local `main` branch (for example, a single-branch clone of another branch), and the Dev Container CLI install does not run.

## Example Mapping

**Rule R1: the 3 lines are inserted as one block, after the echo and before #94's comment (REQ-001, REQ-002, REQ-004).**
- Example: the new branch's git-spice block reads exactly as in TS-1, and `git diff --stat` against #94's branch shows `1 file changed, 3 insertions(+)`.
- Counter-example: `repo init` placed after `spice.submit.navigationComment`, or the merge settings appended after #94's line (Approach B). This fails.
- Counter-example: a comment added above the 3 lines (Approach C). This fails.

**Rule R2: re-running is safe (REQ-003).**
- Example: in a scratch repo, after `repo init` and `branch create feat/a` then `feat/b`, running the 3 lines again exits 0, and `git-spice ls` still shows `feat/a` → `feat/b`. This was observed with git-spice 0.33.0 during brainstorming.
- Example: with an unreachable `origin` URL, `repo init` still exits 0.
- Counter-example: the line has `--reset`, so tracked branches would be dropped. This fails.

**Rule R3: a clone without a local `main` stops postCreate (REQ-011).**
- Example: `repo init` exits 1 with `not a branch: main`, `set -eu` stops the script, and the error is visible in the postCreate log. This is accepted and stated in the PR.
- Example: outside a git repository, `repo init` exits 1. This matches how the existing `git config --local` line already behaves.

**Rule R4: no push unless #94 is unchanged (REQ-007).**
- Example: a dry-run shows #94's branch would be pushed, and local and origin have the same patch-id (both currently at `eb88300`). Continue.
- Counter-example: the patch-ids differ, or a dry-run shows a base change or reviewers being added. Stop, push nothing, report to mayor.
- Counter-example: a restack conflict. Stop without resolving it, report to mayor.

**Rule R5: one native stack (REQ-008).**
- Example: after TS-4, GitHub shows #94 (base `main`) and the new PR (base #94's branch) in one native stack, and neither PR has a navigation comment.
- Counter-example: running `downstack submit --update-only` before the new PR exists. No PR is created, so the order in TS-4 is required.

## Acceptance Criteria

1. AC-1 (REQ-001, REQ-002, REQ-004): `git diff chore/disable-git-spice-navigation-comment...chore/init-git-spice-in-post-create` changes only `.devcontainer/postCreateCommand.sh`, with exactly the 3 lines added, in the given order, between `echo 'Setting up git-spice...'` and #94's comment line. `grep -n` shows the `repo init` line number is lower than every `git config --local spice.` line number.
2. AC-2 (REQ-003): the scratch-repo re-init check in REQ-010 passes: both tracked branches remain, and the two config keys read `true` and `squash`.
3. AC-3 (REQ-004, REQ-007): #94's branch on origin has the same patch-id as before the work (head content of `eb88300a7a03bf4d2c045b250c57a84dc045cbd2`), and #94's PR base is still `main`.
4. AC-4 (REQ-005): `git-spice ls` shows `chore/init-git-spice-in-post-create` with parent `chore/disable-git-spice-navigation-comment`, and the branch has exactly one commit on top of that parent.
5. AC-5 (REQ-006): there is one open, non-draft, unmerged PR from `chore/init-git-spice-in-post-create` into `chore/disable-git-spice-navigation-comment`. Its title equals the `chore:` commit subject. Its body is in English, has `Changes` and `Testing` sections, and contains no Japanese characters (the repo's PR language check passes).
6. AC-6 (REQ-008): `downstack submit --update-only --nav-comment=false --no-prompt` was run from the new branch, and #94 and the new PR appear as one GitHub native stack.
7. AC-7 (REQ-009): no token is present in any file or git config, and neither PR has reviewers that this work added.
8. AC-8 (REQ-010, REQ-011): the Testing section reports:
   - the `bash -n` result;
   - the diff/order check;
   - the re-init and unreachable-remote checks;
   - the not-verified items (Dev Container rebuild, shellcheck);
   - the no-local-`main` risk (in Testing or a notes line).
9. AC-9 (REQ-007): if any stop condition from REQ-007 or REQ-008 occurs, nothing more is pushed and mayor gets a report. A stop during the dry-runs (TS-3) ends the run with no PR. A stop at the downstack submit (TS-4 step 2) leaves the PR created in TS-4 step 1 open and unchanged. In both cases the run does not try a workaround.

## Out Of Scope

- Making the script tolerate a `repo init` failure (a `||` fallback, a branch-existence check). The human gave exact lines, and the script runs with `set -eu`.
- Adding comments or any line other than the 3 lines.
- Changing PR #94's content, title, body or base.
- The dev-workflow-shared copy of this change (PR on top of #28). That is a separate bead in another rig.
- CI changes, shellcheck setup, and tests for `.devcontainer/postCreateCommand.sh`.
- The other stacks on `main` (`ci/remove-pr-language-check`, `docs/openpencil-feature-df-d38if-2`, `feat/openpencil-feature`).
- Changing the repository's merge procedure. The `git-spice-workflow` skill still merges with `gh pr merge --squash`; these settings only configure git-spice's own merge command.
- Merging either PR.
- A mirror of this spec under `docs/superpowers/specs/` (see the header).

## Open Questions

None. The human's request fixes:
- the exact lines;
- the base PR;
- the order;
- the submit flags;
- the review-only outcome.

Mayor's notes in `df-gpk` fix the safety stops, the auth handling and the verification scope. The design approval (`df-ej7`) found no unresolved questions.

Workflow note, not a requirement: setup lane `df-352` closed with `gc.outcome=fail` because the city `.gc/scripts` is read-only. This does not affect these requirements.
