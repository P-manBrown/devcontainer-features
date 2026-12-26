# Design candidate: git-spice clone setup in `.devcontainer/postCreateCommand.sh`

- Workflow root: `df-2d7` (superpowers-build); input work bead: `df-gpk`
- Lane bead: `df-4yx` (requirements.brainstorm-design), iteration 1, attempt 1
- Approval mode: `autonomous` (from root `gc.var.brainstorming_approval_mode`)
- Approval status: **approved** (autonomous, design-approval lane `df-ej7`, 2026-12-26). See `approval-summary.md`.

## Brainstorming checklist state (stock items 1-5)

| # | Item | State |
|---|------|-------|
| 1 | Project context inspected | Done. See "Project context". |
| 2 | Visual Companion decision | Not offered: no visual questions ahead (a 3-line shell change). |
| 3 | Clarifying questions, one at a time | None needed: the human gave the exact lines, the base PR and the placement rule, and mayor's notes fix the rest. Each point the lane decided is under "Derived decisions", with its source. |
| 4 | 2-3 approaches with tradeoffs + recommendation | Done. See "Approaches". |
| 5 | Design presented in sections | Done. See "Design". |

## Requested outcome

From the human's request (2026-12-26 23:34 JST, quoted in `df-gpk`): stack one PR on top of open PR #94 (`chore/disable-git-spice-navigation-comment`, which adds `spice.submit.navigationComment false`). The PR adds these 3 lines to `.devcontainer/postCreateCommand.sh`:

```bash
git-spice --no-prompt repo init --trunk main --remote origin
git config --local spice.experiment.merge true
git config --local spice.merge.method squash
```

The setup runs every time a container is created. Running it on a clone that is already initialized must not drop tracked branches, because `--reset` is not passed. Submit downstack from the top branch as one GitHub native stack (`--update-only --nav-comment=false`), and leave the PR open for the human's review.

## Constraints

- Base is the PR #94 branch `chore/disable-git-spice-navigation-comment` (local and origin head `eb88300`, base `main`, open, not draft). Do not branch from `main`.
- Only change: add the 3 lines to `.devcontainer/postCreateCommand.sh`. Do not change the content of #94.
- Put the `repo init` line before the config lines, next to the setting #94 adds.
- Follow the repo's `git-spice-workflow` skill:
  - branch `<type>/<change>`, made with `git-spice branch create --no-commit`, then `git-spice commit create`;
  - English commit message and PR text, with a body;
  - PR body sections Changes / Testing;
  - no Japanese characters in the PR title or body.
- Run a dry-run before pushing. If the #94 branch would also be pushed, its local branch must only be a restack of origin's content (same patch-id). Stop and report to mayor, without pushing, if the content differs, the base changes or reviewers would be added. Also stop, without resolving, on any restack conflict.
- git-spice auth: pass the gh token as `GITHUB_TOKEN` only for the command being run (`GITHUB_TOKEN="$(gh auth token)" git-spice ...`). Never store it, and never use the human's login.
- Do not merge. Leave the PR open.
- Network git/git-spice/read-only gh commands go through `$GC_CITY/assets/bin/net-retry` (City rule 4).

## Non-goals

- Making the script tolerate a `repo init` failure (for example, no local `main`). The human gave exact lines, and the script runs with `set -eu`. See Risks.
- Adding comments or other lines to the script ("3 lines only").
- Changing PR #94, the dev-workflow-shared copy (a separate bead/rig), CI, or the other stacks on `main` (`ci/remove-pr-language-check`, `docs/openpencil-feature-df-d38if-2`, `feat/openpencil-feature`).
- Switching the repo's merge procedure. The skill still merges with `gh pr merge --squash`; these settings only configure git-spice's own merge command.

## Project context (inspected)

- `.devcontainer.json` runs `bash ./.devcontainer/postCreateCommand.sh` from the workspace root. The script runs with `set -eu`.
- On the #94 branch the git-spice block reads:
  ```bash
  echo 'Setting up git-spice...'
  # Stop git-spice from adding a stack navigation comment to pull requests.
  # .git/config is shared by every worktree, so setting it once here is enough.
  git config --local spice.submit.navigationComment false
  ```
  The script ends with `echo 'Setting up Dev Container CLI...'` / `npm install -g @devcontainers/cli`.
- `.devcontainer/postCreateCommand.sh` is not a shared file synced from dev-workflow-shared (`.claude/shared-files.json` does not list it).
- No CI job tests the script (`test.yaml` tests features under `src/`). `shellcheck` is not installed locally.
- git-spice 0.33.0. `repo init --help` says: "Re-run the command on an already initialized repository to change the trunk or remotes ... Re-run with --reset to discard all stored information and untrack all branches."
- Scratch-repo checks done during brainstorming (git-spice 0.33.0):
  - first init: rc=0;
  - after `branch create feat/a`, `feat/b`, a re-init with the same flags gives rc=0, and `git-spice ls` still shows `feat/a` → `feat/b`;
  - the two `git config --local` keys persist;
  - an unreachable `origin` URL still gives rc=0 (init does not use the network);
  - no local `main`: rc=1, `not a branch: main`;
  - outside a git repo: rc=1.

## Approaches

**A. Recommended: insert the 3 lines as one block, in the order the human gave, right after `echo 'Setting up git-spice...'` and before #94's comment and setting.**
- Pro: the diff is a pure 3-line insertion. #94's lines, and its comment that sits right above its own setting, stay untouched. `repo init` comes before every config line.
- Con: the two merge settings get no explanatory comment, while the #94 setting has one. This is accepted, because the change is limited to 3 lines.

**B. `repo init` after the echo, and the two merge settings appended after #94's `navigationComment` line.**
- Pro: also keeps the order "init before settings".
- Con: #94's comment ("Stop git-spice from adding a stack navigation comment...") would sit above all three settings and read as if it explains the merge settings. The 3 lines are also split.

**C. Insert the lines with new explanatory comments, or a `|| echo` fallback.**
- Pro: easier to read, and container creation would not stop on edge cases.
- Con: goes beyond "only these 3 lines" and changes the human's exact lines. Rejected.

## Design

### 1. Script change

The resulting git-spice block in `.devcontainer/postCreateCommand.sh`:

```bash
echo 'Setting up git-spice...'
git-spice --no-prompt repo init --trunk main --remote origin
git config --local spice.experiment.merge true
git config --local spice.merge.method squash
# Stop git-spice from adding a stack navigation comment to pull requests.
# .git/config is shared by every worktree, so setting it once here is enough.
git config --local spice.submit.navigationComment false
```

Nothing else in the file changes. `--no-prompt` keeps container creation non-interactive. The git-spice data (`refs/spice/data`) and `.git/config` are shared by all worktrees, so running this once per clone is enough.

### 2. Branch, commit, PR

- Branch: `chore/init-git-spice-in-post-create`. The type matches #94 (`chore`): it is dev-environment setup that end users never see, and no other type fits (not build or ci). Create it with `git-spice branch create --no-commit` while `chore/disable-git-spice-navigation-comment` is checked out. Run `git-spice ls --all` first, per the skill.
- Commit: one commit made with `git-spice commit create`. English subject, for example `chore: initialize git-spice and enable squash merge in postCreateCommand.sh`, plus a body giving the reason: every new container gets a git-spice-ready clone, and re-running is safe without `--reset`. Show the Japanese translation before committing, as the skill asks.
- PR: title equal to the commit subject. Body sections:
  - Changes: final-state description of the 3 lines and why each exists.
  - Testing: see section 4, including what could not be verified.
  - The base is #94's branch.
- Not a draft: the repo procedure has no draft rule, and #94 is not a draft.

### 3. Submit sequence

1. With the new branch checked out, run dry-runs before any push:
   - `git-spice branch submit --dry-run --no-prompt --nav-comment=false`;
   - `git-spice downstack submit --dry-run --update-only --nav-comment=false --no-prompt`.
   Check whether #94's branch would be pushed. If it would, compare `git patch-id` of local vs `origin/chore/disable-git-spice-navigation-comment` (currently equal SHAs `eb88300`).
2. Create the new PR. `--update-only` never creates a PR, so this step comes first: `git-spice branch submit --no-prompt --nav-comment=false` with the title and body from section 2, and base = #94's branch.
3. From the new (top) branch, run `git-spice downstack submit --update-only --nav-comment=false --no-prompt`. This puts #94 and the new PR into one GitHub native stack.
4. Stop and report to mayor, without pushing further, on:
   - a patch-id mismatch;
   - a base change for #94;
   - reviewers being added;
   - a restack conflict.
5. Pass `GITHUB_TOKEN` per command from `gh auth token`, and wrap network commands with `net-retry`.

### 4. Verification (goes into the PR's Testing section)

- `bash -n .devcontainer/postCreateCommand.sh` passes.
- `git diff chore/disable-git-spice-navigation-comment` shows only the 3 added lines, and the `repo init` line comes before every `git config` line in the git-spice block (`grep -n`).
- In a scratch clone:
  1. init;
  2. create two tracked branches;
  3. run the 3 lines again;
  4. confirm with `git-spice ls` that the branches are still tracked and that the config keys are set.
- In the scratch clone, also confirm `repo init` succeeds when `origin` is unreachable, which shows it needs no network.
- Not verified, and the Testing section says so:
  - an actual Dev Container rebuild;
  - shellcheck (not installed locally, and no CI job covers this script).

### 5. Error handling

`set -eu` stays. If `repo init` fails, the script stops before the Dev Container CLI install, and the error is visible in the postCreate log. Two cases cause this: no local `main` branch (for example, a single-branch clone of another branch), or a workspace that is not a git repo. This matches how the existing `git config --local` line already behaves outside a git repo.

## Acceptance criteria

1. The new branch's parent is `chore/disable-git-spice-navigation-comment`. Its only diff from that parent is the 3 lines, in the order given, inside the git-spice block.
2. `git-spice --no-prompt repo init --trunk main --remote origin` comes before `git config --local spice.experiment.merge true`, `git config --local spice.merge.method squash` and `git config --local spice.submit.navigationComment false`.
3. The #94 branch content is unchanged (same patch-id as origin), and its PR base is still `main`.
4. A new open PR (not merged) exists with base = #94's branch. Its title and body are in English, with no Japanese characters, and follow the commit convention. Its body has Changes and Testing sections.
5. #94 and the new PR are submitted downstack with `--update-only --nav-comment=false` from the new branch, and they appear as one native stack on GitHub.
6. The Testing section reports:
   - the re-init check showing tracked branches are kept;
   - the `bash -n` result;
   - what could not be verified.
7. No token is stored, and no reviewers are added.

## Risks

- A clone without a local `main` now fails postCreate with `set -eu`. This is accepted per the exact-lines constraint. Mention it in the PR's Testing or notes if relevant.
- `spice.experiment.merge` enables an experimental git-spice command. Its behaviour may change in later git-spice versions.
- GitHub native stack handling depends on git-spice 0.33.0 support. If downstack submit does not form a native stack, stop and report to mayor.

## Unresolved questions

None. No human answer is required.

## Autonomous approval basis

The human's request fixes:
- the exact lines;
- the base PR;
- the order (init before the settings);
- the submit flags;
- the review-only outcome.

Mayor's notes in `df-gpk` fix the safety stops, the auth handling and the verification scope. The points the lane decided are:
- placement Approach A;
- no comments;
- branch type and name;
- not a draft;
- creating the PR before `--update-only`.

Each of these follows from those constraints or from the repo skill. None adds a requirement.

## Workflow note

The setup lane `df-352` closed with `gc.outcome=fail`: the city `.gc/scripts` is read-only, so `checks/design-review-approved.sh` could not be refreshed. This lane still ran and wrote this candidate under the artifact root. The approval gate may be affected.
