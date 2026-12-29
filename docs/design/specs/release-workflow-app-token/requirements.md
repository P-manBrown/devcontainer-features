---
schema: gc.build.requirements.v1
workflow:
  id: df-1or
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
    - path: docs/design/specs/release-workflow-app-token/design-candidate.md
      hash: sha256:e06b0046d2b376f26ddadb8ae5a1dc76eec5b9a3383559c907b03e9d1fe604cd
      ids: [REQ-001, REQ-002, REQ-003, REQ-004, REQ-005, REQ-006, REQ-007, REQ-008, REQ-009, REQ-010]
    - path: beads/df-f6m
      hash: bead:df-f6m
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
---

# Requirements: release workflow runs on push and uses a GitHub App token

- Workflow root: `df-1or` (superpowers-build). Source request: `df-f6m` (input convoy `df-826`).
- Producer lane: `df-4cv` (requirements.write-requirements-spec), iteration 1, attempt 1.
- Approved design: `docs/design/specs/release-workflow-app-token/design-candidate.md`, Approach A. It was approved autonomously by lane `df-xpn`.
- Design-doc mirror: none. This artifact already lives under the repository's own spec location (`docs/design/specs/`). A second copy under `docs/superpowers/specs/` would add a directory the repository does not use. This lane commits nothing.

## Coverage

| ID | Requirement | Status |
|----|-------------|--------|
| REQ-001 | `on:` keeps `workflow_dispatch:` and adds `push` on `main` for `src/**` except `src/**/README.md` | covered |
| REQ-002 | The first step of `deploy` creates the App token with the exact action SHA, id and inputs | covered |
| REQ-003 | `actions/checkout@v3` gets `token: ${{ steps.app-token.outputs.token }}` | covered |
| REQ-004 | "Create PR for Documentation" uses `GH_TOKEN` from the App token and has no `GITHUB_TOKEN` | covered |
| REQ-005 | "Publish Features" keeps `GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}` | covered |
| REQ-006 | Nothing else changes: `release.yaml` and the three documents of this change only, and every other line of `release.yaml` stays byte-for-byte | covered |
| REQ-007 | The checks in the flow: YAML parse, `actionlint` when it can be obtained, and the diff checks | covered |
| REQ-008 | One `ci` branch on `main`, not stacked, with one `ci:` commit for `release.yaml` and `docs:` commits for the documents; one English PR that is open, not a draft and not merged | covered |
| REQ-009 | The PR's Testing section lists the checks run in the flow and the checks to do after merge | covered |
| REQ-010 | The PR's Notes section asks the human to confirm the App, the variable and the secret; no values are read | covered |

## Problem Statement

`.github/workflows/release.yaml` only runs when someone starts it by hand (`workflow_dispatch`). It uses `GITHUB_TOKEN` to push the generated docs branch and open the docs PR. GitHub does not start other workflows for pushes or PRs made with `GITHUB_TOKEN`, so the automated docs PR gets no PR checks. The human asked (2026-12-27 00:07 JST, quoted in `df-f6m`) for one PR against `main` that changes four things:

1. The workflow also runs on pushes to `main` that change `src/`. Generated READMEs do not count.
2. The workflow creates a GitHub App token.
3. The checkout uses that token.
4. The docs PR step uses that token.

The PR stays open for the human's review.

## W6H

| Question | Answer |
|----------|--------|
| Who | Maintainers who release the features in this repository. The implementation lane makes the change, and the human reviews the PR. The GitHub App behind `vars.DOCS_APP_ID` / `secrets.DOCS_APP_PRIVATE_KEY` pushes the docs branch and opens the docs PR. |
| What | Four edits to `.github/workflows/release.yaml` (REQ-001 to REQ-004). The PR also adds the requirements, the design candidate and the plan under `docs/design/`. Nothing else changes (REQ-005, REQ-006). |
| When | After the merge, the workflow runs on every push to `main` that changes a non-README file under `src/`, and it can still be started by hand. The PR is made now. |
| Where | `.github/workflows/release.yaml`, plus the three documents under `docs/design/`. The PR is on a new branch cut from `main` (currently `53ae47f`), with PR base `main`. |
| Why | Releases start on their own when features change. The docs PR is made by the App, so its PR checks (`validate.yml`, `semantic-pull-request.yml`, `test.yaml`) run. Excluding `src/**/README.md` stops the merged docs PR from starting another release. |
| Which | Approach A of the design: the four edits made literally. Approach B (also upgrading or pinning other actions, tidying whitespace) and Approach C (the App token for "Publish Features" too) are rejected. |
| How | Edit the file, run the checks in REQ-007, then commit, push and open the PR with the repository's `git-spice-workflow` skill (REQ-008), with a PR body as in REQ-009 and REQ-010. |

## User Stories

- US-1: As a maintainer, when I merge a change to a feature under `src/` into `main`, I want the release workflow to start by itself, so I do not have to start it by hand. (REQ-001)
- US-2: As a maintainer, I want merging the automated docs PR (which only changes `src/**/README.md`) not to start another release, so releases do not loop. (REQ-001)
- US-3: As a maintainer, I want the automated docs PR to be pushed and opened by the GitHub App, so its PR checks run like on any other PR. (REQ-002, REQ-003, REQ-004)
- US-4: As a maintainer, I want feature publishing to keep using `GITHUB_TOKEN` with the job's `packages: write`, so publishing to GHCR works as before. (REQ-005)
- US-5: As the reviewing human, I want one small PR against `main` with only these four edits and the documents that describe them, and Testing and Notes sections that say what to check after the merge and what I must confirm, so I can review and merge it safely. (REQ-006 to REQ-010)

## Technical Stories

- TS-1: Edit `.github/workflows/release.yaml` so that, after the edit, the parts below read exactly as shown. Every line not shown here keeps its current bytes, including line 22, which is 10 spaces after `generate-docs: "true"`. Leave the `run:` body of "Create PR for Documentation" as it is. (REQ-001 to REQ-006)

  ```yaml
  name: "Release dev container features & Generate Documentation"
  on:
    workflow_dispatch:
    push:
      branches: [main]
      paths: ['src/**', '!src/**/README.md']

  jobs:
    deploy:
      if: ${{ github.ref == 'refs/heads/main' }}
      runs-on: ubuntu-latest
      permissions:
        contents: write
        pull-requests: write
        packages: write
      steps:
        - uses: actions/create-github-app-token@64ab729a6294000f5aa4a4bc0b73d1f32bc45510 # v3.3.0
          id: app-token
          with:
            app-id: ${{ vars.DOCS_APP_ID }}
            private-key: ${{ secrets.DOCS_APP_PRIVATE_KEY }}

        - uses: actions/checkout@v3
          with:
            token: ${{ steps.app-token.outputs.token }}

        - name: "Publish Features"
          uses: devcontainers/action@v1
          with:
            publish-features: "true"
            base-path-to-features: "./src"
            generate-docs: "true"
            
          env:
            GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

        - name: Create PR for Documentation
          id: push_image_info
          env:
            GH_TOKEN: ${{ steps.app-token.outputs.token }}
          run: |
            # unchanged: the current run body, byte-for-byte
  ```

  The only lines this adds or replaces are the `push:` block (3 lines added), the App token step and one blank line after it (6 lines added), the checkout `with:`/`token:` pair (2 lines added), and the docs PR env line (1 line replaced). So `git diff --numstat main -- .github/workflows/release.yaml` gives `12	1`.
- TS-2: Run the checks in REQ-007 on the edited file before committing.
- TS-3: Follow the repository's `git-spice-workflow` skill:
  1. From `main`, create one new branch with `git-spice branch create --no-commit`.
  2. Commit `release.yaml` as one `ci:` commit, and the documents under `docs/design/` as separate `docs:` commits, with `git-spice commit create`. Show the Japanese translation of each message before committing, as the skill asks.
  3. Submit the branch as one PR against `main`.

  Prefix every network `git`, `git-spice` and read-only `gh` command with `$GC_CITY/assets/bin/net-retry` (City rule 4). (REQ-008)

## Behavior Requirements

- REQ-001: `on:` contains both of these and nothing else:
  - `workflow_dispatch:`, on its current line;
  - `push:`, added right after it, with `branches: [main]` and `paths: ['src/**', '!src/**/README.md']`, in that pattern order.

  The negation pattern comes last, so a push that changes only files matching `src/**/README.md` does not start the workflow.
- REQ-002: The first item of `jobs.deploy.steps` is:
  - `uses: actions/create-github-app-token@64ab729a6294000f5aa4a4bc0b73d1f32bc45510 # v3.3.0`, with this SHA and comment exactly;
  - `id: app-token`;
  - `with.app-id: ${{ vars.DOCS_APP_ID }}`;
  - `with.private-key: ${{ secrets.DOCS_APP_PRIVATE_KEY }}`.

  It has no `name:` key and no other inputs.
- REQ-003: The `actions/checkout@v3` step stays the second step. Its version is unchanged, and it has `with.token: ${{ steps.app-token.outputs.token }}` and no other inputs.
- REQ-004: The env of "Create PR for Documentation" is exactly `GH_TOKEN: ${{ steps.app-token.outputs.token }}`. `GITHUB_TOKEN` is gone from that step. The step's `name`, `id` and `run` body are unchanged.
- REQ-005: "Publish Features" is unchanged, including `env.GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}`. It does not use the App token.
- REQ-006: No other change:
  - `git diff --name-only main...<new branch>` lists only `.github/workflows/release.yaml` and the three documents of this change: `docs/design/plans/active/release-workflow-app-token.md`, `docs/design/specs/release-workflow-app-token/design-candidate.md` and `docs/design/specs/release-workflow-app-token/requirements.md`.
  - In `release.yaml`, the only added or removed lines are those listed in TS-1. That covers the workflow `name`, the job `if:` guard, `runs-on`, `permissions` (`contents: write`, `pull-requests: write`, `packages: write`), `devcontainers/action@v1`, `actions/checkout@v3`, the trailing-space line 22 and the `run:` body.
  - Other workflows, other docs and feature sources do not change.
- REQ-007: Before the commit, the implementation lane runs these checks on the edited file:
  1. YAML parse: `python3 -c 'import sys, yaml; yaml.safe_load(open(sys.argv[1]))' .github/workflows/release.yaml` exits 0 (PyYAML 6.0.3 is available).
  2. Structure check: a script loads the YAML and asserts REQ-001 to REQ-005 field by field. PyYAML reads the `on` key as boolean `True`, so the script looks up `True` (or `'on'`).
  3. `actionlint`, only if a released binary can be fetched into a scratch directory outside the repository without changing the repository or the devcontainer. It is not installed now. If it is run, it reports no errors for this file. If it cannot be obtained, the PR says it was not run.
  4. Diff checks: `git diff --name-only main -- .github` and `git diff --numstat main -- .github` match REQ-006 and TS-1, and `git status --short` shows nothing staged or modified outside `release.yaml` (the documents under `docs/design/` may still be untracked; they are committed separately, see REQ-008).
- REQ-008: Branch, commit and PR:
  - One new branch is cut from `main` with git-spice and tracked with parent `main`. It is not stacked on another branch or PR. Its name starts with `ci/` and follows the skill's naming rules.
  - All commits are made with `git-spice commit create`. Exactly one `ci:` commit holds the change to `release.yaml`. The three documents under `docs/design/` are added and corrected in separate `docs:` commits. The subject of the `ci:` commit is an English Conventional Commit of type `ci`. The `ci` type is chosen because that commit only touches GitHub Actions configuration and does not affect SemVer (skill: "type判断基準"). Example: `ci: run release on push to main and use a GitHub App token for the docs PR`. The body gives the reason: releases start by themselves when features change, and the docs PR made by the App gets PR checks.
  - The PR title equals the subject of the `ci:` commit and passes the repository's semantic PR title check.
  - The PR body is in English, contains no Japanese characters (checked by reading), and uses the sections of `.github/pull_request_template.md`:
    - `Summary`;
    - `Changes`: the final state of the four edits, each with why it exists, and the added documents; no development history;
    - `Testing`: see REQ-009;
    - `Related Documents`: `- ✅ Plan: docs/design/plans/active/release-workflow-app-token.md` and `- Spec: docs/design/specs/release-workflow-app-token/requirements.md`. The plan line has ✅ because this PR completes the plan.
    - `Notes`: see REQ-010.

    `Related Issues` is left out because there is no related issue.
  - The PR base is `main`. The PR is not a draft (the human asked for it to be ready for review, and the skill has no draft rule). No reviewers are added. It stays open and is not merged.
- REQ-009: The PR's Testing section reports:
  - each check from REQ-007 that was run, with its result;
  - each check that was not run, with the reason (for example, `actionlint` not obtainable);
  - these post-merge checks, which can only be done after the merge:
    - (a) a push to `main` that changes a non-README file under `src/` starts this workflow;
    - (b) a push to `main` that changes only `src/**/README.md` does not start it;
    - (c) the docs PR is opened by the GitHub App, and its PR checks run;
    - (d) a manual `workflow_dispatch` run still works.
- REQ-010: The PR's Notes section says that the human must confirm three things before or right after merging:
  - `vars.DOCS_APP_ID` is set for this repository;
  - `secrets.DOCS_APP_PRIVATE_KEY` is set for this repository;
  - the App is installed on this repository with write access to contents and pull requests.

  The worker could not check these. The implementation lane does not try to read the values of the variable or the secret, by API or any other way.

## Example Mapping

**Rule R1: the push trigger ignores generated READMEs (REQ-001).**
- Example: a merge to `main` that changes `src/git-spice/install.sh` starts the workflow.
- Example: a merge to `main` that changes `src/git-spice/install.sh` and `src/git-spice/README.md` starts the workflow, because one non-README path matches.
- Counter-example: merging the automated docs PR, which changes only `src/*/README.md` files, does not start the workflow. If `'!src/**/README.md'` were missing, or placed before `'src/**'`, it would start it, and that fails.
- Counter-example: a push to a branch other than `main` does not start it (`branches: [main]`). The job's `if:` guard also stays.

**Rule R2: the App token is created first and used by checkout and the docs PR only (REQ-002 to REQ-005).**
- Example: step order is the App token step, checkout with `token`, "Publish Features" with `GITHUB_TOKEN`, then "Create PR for Documentation" with `GH_TOKEN`. `git push origin "$branch"` uses the App credential that checkout saved, and `gh pr create` reads `GH_TOKEN`.
- Counter-example: the App token step placed after checkout. `steps.app-token.outputs.token` would be empty at checkout, which fails.
- Counter-example: "Publish Features" switched to the App token (Approach C). This fails.
- Counter-example: the docs PR step keeps `GITHUB_TOKEN` next to `GH_TOKEN`. This fails (REQ-004 says exactly `GH_TOKEN`).

**Rule R3: minimal diff (REQ-006).**
- Example: `git diff --numstat main -- .github` shows `12	1	.github/workflows/release.yaml` and no other file.
- Counter-example: `actions/checkout@v3` bumped to v4 or pinned by SHA, or line 22's trailing spaces removed (Approach B). This fails.

**Rule R4: what can and cannot be verified before merge (REQ-007, REQ-009, REQ-010).**
- Example: YAML parse and the structure check pass in the flow and are reported in Testing. Post-merge checks (a) to (d) are listed as still to do.
- Example: `actionlint` cannot be fetched. Testing says it was not run and why, and the PR still goes ahead.
- Counter-example: the lane calls the GitHub API to read the value of `vars.DOCS_APP_ID` or the secret. This fails (REQ-010).

## Acceptance Criteria

1. AC-1 (REQ-006): `git diff --name-only main...<new branch>` prints only `.github/workflows/release.yaml` and the three documents listed in REQ-006, and `git diff --numstat` gives `12	1` for `release.yaml`.
2. AC-2 (REQ-001): in the parsed YAML, `on` has exactly the keys `workflow_dispatch` and `push`, and `on.push` equals `{branches: [main], paths: ['src/**', '!src/**/README.md']}`.
3. AC-3 (REQ-002): `jobs.deploy.steps[0]` has `uses` equal to `actions/create-github-app-token@64ab729a6294000f5aa4a4bc0b73d1f32bc45510`, with the raw line ending in ` # v3.3.0`. It also has `id: app-token` and `with` equal to `{app-id: '${{ vars.DOCS_APP_ID }}', private-key: '${{ secrets.DOCS_APP_PRIVATE_KEY }}'}`, and no `name`.
4. AC-4 (REQ-003): `jobs.deploy.steps[1]` is `uses: actions/checkout@v3` with `with` equal to `{token: '${{ steps.app-token.outputs.token }}'}`.
5. AC-5 (REQ-004): the step named "Create PR for Documentation" has `env` equal to `{GH_TOKEN: '${{ steps.app-token.outputs.token }}'}`, and its `run` string is the same as on `main`.
6. AC-6 (REQ-005, REQ-006): the step named "Publish Features" is the same as on `main`, including `env.GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}`. The job's `if`, `runs-on` and `permissions` are the same as on `main`.
7. AC-7 (REQ-007): the YAML parse and the structure check pass. `actionlint` either passes or is reported as not run, with the reason.
8. AC-8 (REQ-008): git-spice tracks the new `ci/` branch with parent `main`, and the branch has exactly one `ci:` commit on top of `main`; its other commits are `docs:` commits that change only the documents listed in REQ-006. There is one open, non-draft, unmerged PR from that branch into `main`, with no reviewers that this work added. Its title equals the subject of the `ci:` commit. Its body is in English, has no Japanese characters, and has the template sections listed in REQ-008, with the plan path (marked ✅) and the spec path in `Related Documents`.
9. AC-9 (REQ-009, REQ-010): the PR's Testing section has the in-flow results and post-merge checks (a) to (d). Its Notes section asks the human to confirm the variable, the secret and the App installation and permissions.

## Out Of Scope

- Upgrading or SHA-pinning `actions/checkout@v3` or `devcontainers/action@v1`, here or in `validate.yml`. This was sent to mayor as a proposal for the rig's `tech-debt-tracker`.
- Changing job `permissions`, the `if:` guard, the workflow `name`, or the `run:` body of "Create PR for Documentation".
- Using the App token for "Publish Features".
- Removing the trailing-space line or making any other whitespace or formatting cleanup.
- Touching other workflows, docs other than the three documents of this change, feature sources or the devcontainer.
- Setting up or reading `vars.DOCS_APP_ID`, `secrets.DOCS_APP_PRIVATE_KEY`, or the App installation.
- Proving before merge that the push trigger and App-token PR creation work (they are listed as post-merge checks instead).
- Merging the PR.
- A mirror of this spec under `docs/superpowers/specs/` (see the header).

## Open Questions

None. The human's request in `df-f6m` gives every changed value literally, the base (`main`, not stacked) and the review-only outcome. Mayor's notes in `df-f6m` fix the scope (`release.yaml` is the only source file that changes), the PR handling and the verification split. The design's two recorded questions are settled here:
- Draft: no. The human asked for the PR to be ready for review, and the skill has no draft rule (REQ-008).
- Related Documents: the paths of the plan and this spec, because the PR includes them. The Gas City build flow puts the requirements, the design candidate and the plan in the PR (REQ-008).

Workflow note, not a requirement: the `git-spice-workflow` skill says the repository has no PR template, but `.github/pull_request_template.md` exists. This spec follows the template file. The mismatch is outside this PR's scope and is sent to mayor as a tech-debt proposal.
