# Design candidate: release workflow uses push trigger and GitHub App token

- Build root bead: df-1or (superpowers-build)
- Source request: df-f6m (input convoy df-826)
- Brainstorm lane bead: df-92n (iteration 1, attempt 1)
- Approval mode: autonomous
- Approval status: **approved** (autonomous, approval lane df-xpn; see
  `approval-summary.md`). The original approval basis is below.

## Superpowers checklist (items 1-5)

| # | Item | State |
|---|------|-------|
| 1 | Project context inspected | Done. Read `.github/workflows/release.yaml` (current), sibling workflows (`validate.yml`, `test.yaml`, `semantic-pull-request.yml`), `.github/pull_request_template.md`, `src/` layout (feature dirs with generated `README.md`), brainstorming `context.md`, request bead df-f6m. No `actionlint`/`yamllint` config or binary in the repo/devcontainer. |
| 2 | Visual Companion decision | Not offered: no visual questions ahead. The change is a four-point text edit to one YAML file. |
| 3 | Clarifying questions | None needed. The human's request gives every value literally (trigger, branch, paths, action SHA, step id, input names, var/secret names, which env to change and which not). Mayor's notes fix base branch, scope and PR handling. |
| 4 | Approaches with tradeoffs | Done (section "Approaches"). |
| 5 | Recommended design in sections | Done (section "Design"). |

## Requested outcome

A PR against `main` (not stacked on anything) that changes only
`.github/workflows/release.yaml` so that:

1. The workflow also runs on `push` to `main` when files under `src/` change,
   excluding the generated `src/**/README.md`; `workflow_dispatch` stays.
2. The `deploy` job's first step creates a GitHub App installation token
   (`actions/create-github-app-token@64ab729a6294000f5aa4a4bc0b73d1f32bc45510 # v3.3.0`,
   `id: app-token`, `app-id: ${{ vars.DOCS_APP_ID }}`,
   `private-key: ${{ secrets.DOCS_APP_PRIVATE_KEY }}` — same shape as
   dev-workflow-shared's `sync.yml`).
3. `actions/checkout` receives `token: ${{ steps.app-token.outputs.token }}`.
4. In "Create PR for Documentation", `env.GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}`
   is replaced by `GH_TOKEN: ${{ steps.app-token.outputs.token }}`.
   "Publish Features" keeps `GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}`.

The PR is left open for human review and is not merged.

## Constraints

- Only `.github/workflows/release.yaml` changes; nothing beyond points 1-4
  (mayor's judgment, recorded in df-f6m).
- Base: `main`; no stacking on other PRs or stacks.
- PR is created with the repo's rules and the `git-spice-workflow` skill
  (Conventional Commits type, English title/body, PR template sections,
  draft or not per that skill). Not merged.
- Do not try to read `vars.DOCS_APP_ID` / `secrets.DOCS_APP_PRIVATE_KEY`
  values.
- Action pinned by full commit SHA with the version comment exactly as given.

## Non-goals

- Upgrading or SHA-pinning `actions/checkout@v3` or `devcontainers/action@v1`.
- Changing job `permissions`, the `if: github.ref == 'refs/heads/main'`
  guard, or the shell body of "Create PR for Documentation".
- Switching "Publish Features" to the App token.
- Touching other workflows, docs, or feature sources.
- Proving at PR time that the push trigger and App-token PR creation work
  (only possible after merge).

## Approaches

### A. Literal minimal edit of points 1-4 (recommended)

Apply exactly the four edits, keeping all other lines byte-for-byte
(including existing whitespace quirks such as the blank line with trailing
spaces after `generate-docs`).

- Pro: matches the human's instruction and mayor's scope note exactly;
  smallest review surface; easy to verify by diff.
- Con: leaves known staleness (`checkout@v3`, tag-pinned actions) in place.

### B. Minimal edit plus opportunistic hardening

Also bump `actions/checkout` to a current SHA-pinned release, pin
`devcontainers/action`, tidy whitespace.

- Pro: one PR fixes more.
- Con: violates "change nothing beyond 1-4"; mixes concerns; larger review.
  Rejected. Staleness is out of scope and goes to mayor as a proposal
  (City rule 2).

### C. Use the App token for every step (including Publish Features)

- Pro: single credential.
- Con: explicitly forbidden by the human ("Publish Features の GITHUB_TOKEN は
  変えない"); App may lack `packages: write`. Rejected.

## Design

### Section 1 — Trigger

```yaml
on:
  workflow_dispatch:
  push:
    branches: [main]
    paths: ['src/**', '!src/**/README.md']
```

- Order inside `on:` is cosmetic; keep `workflow_dispatch:` first (existing
  line untouched) and add `push:` after it.
- GitHub evaluates `paths` patterns in order; the trailing negation removes
  generated READMEs, so merging the automated docs PR does not re-trigger a
  release (loop prevention).
- The existing job guard `if: github.ref == 'refs/heads/main'` stays and is
  consistent with `branches: [main]`.

### Section 2 — App token step (first step of `deploy`)

```yaml
    steps:
      - uses: actions/create-github-app-token@64ab729a6294000f5aa4a4bc0b73d1f32bc45510 # v3.3.0
        id: app-token
        with:
          app-id: ${{ vars.DOCS_APP_ID }}
          private-key: ${{ secrets.DOCS_APP_PRIVATE_KEY }}
```

No `name:` key is added (the request does not ask for one; matches the given
shape).

### Section 3 — Checkout with App token

```yaml
      - uses: actions/checkout@v3
        with:
          token: ${{ steps.app-token.outputs.token }}
```

Effect: checkout persists the App token as the git credential, so the later
`git push origin "$branch"` is done as the App. Pushes/PRs made by an App
token (unlike `GITHUB_TOKEN`) trigger other workflows, so the docs PR gets
its PR checks (`validate.yml`, `semantic-pull-request.yml`, `test.yaml`).

### Section 4 — Docs PR step token

```yaml
      - name: Create PR for Documentation
        id: push_image_info
        env:
          GH_TOKEN: ${{ steps.app-token.outputs.token }}
        run: |
          ...unchanged...
```

`gh` reads `GH_TOKEN` in preference to `GITHUB_TOKEN`, so `gh pr create`
runs as the App. "Publish Features" keeps
`GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}` (needs `packages: write` from the
job permissions).

### Section 5 — Verification and PR content

- In-flow checks: YAML parses (e.g. `python3 -c 'import yaml,sys;
  yaml.safe_load(open(sys.argv[1]))' .github/workflows/release.yaml`);
  run `actionlint` if it can be obtained without changing the repo (it is not
  installed in the devcontainer); `git diff --stat` shows only
  `.github/workflows/release.yaml`; diff matches points 1-4 and nothing else.
- PR "Testing": list the in-flow checks run, plus post-merge checks:
  (a) a push to `main` touching `src/**` (non-README) starts the release
  workflow; (b) a push touching only `src/**/README.md` does not;
  (c) the docs PR is opened by the App and its PR checks run;
  (d) `workflow_dispatch` still works.
- PR "Notes": human must confirm `vars.DOCS_APP_ID` and
  `secrets.DOCS_APP_PRIVATE_KEY` are configured for this repository and the
  App is installed on it with contents/pull-requests write (worker cannot
  verify; values were not read).
- PR "Related Documents": build artifacts under `docs/design/...` are not
  part of this PR (scope is release.yaml only; `docs/` is untracked in the
  rig checkout), so the downstream PR lane should write `N/A` unless the
  plan lane decides to publish plan/spec files — that decision belongs to the
  spec/plan lanes, not this design.

## Acceptance criteria

1. `git diff main -- . ':!.github/workflows/release.yaml'` is empty.
2. `on:` contains `workflow_dispatch:` and
   `push: { branches: [main], paths: ['src/**', '!src/**/README.md'] }`.
3. First step of `deploy` is
   `actions/create-github-app-token@64ab729a6294000f5aa4a4bc0b73d1f32bc45510 # v3.3.0`
   with `id: app-token`, `app-id: ${{ vars.DOCS_APP_ID }}`,
   `private-key: ${{ secrets.DOCS_APP_PRIVATE_KEY }}`.
4. `actions/checkout@v3` step has `with.token: ${{ steps.app-token.outputs.token }}`.
5. "Create PR for Documentation" env has exactly
   `GH_TOKEN: ${{ steps.app-token.outputs.token }}` and no `GITHUB_TOKEN`.
6. "Publish Features" env still has `GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}`.
7. Job `permissions`, `if:` guard, and the `run:` script are unchanged.
8. File parses as YAML (and passes `actionlint` if run).
9. PR opened against `main`, not stacked, left open and unmerged, with
   Testing (post-merge checks) and Notes (var/secret confirmation by human)
   as in Section 5.

## Unresolved questions

None blocking. Recorded, non-blocking:

- Whether the PR is draft: decided by the `git-spice-workflow` skill at PR
  time.
- Related Documents line values: decided by downstream lanes (see Section 5).

## Autonomous approval basis

The human request specifies every changed value literally, and mayor's notes
in df-f6m fix scope (release.yaml only), base (`main`, no stack), PR handling
(open, unmerged, repo rules) and verification split (in-flow lint vs.
post-merge checks, human confirms var/secret). No design choice remains that
needs a human answer; approach A is the only one consistent with those
constraints.

## Out-of-scope observations

- `actions/checkout@v3` and `devcontainers/action@v1` in `release.yaml`
  (and `validate.yml`) are tag-pinned and `checkout@v3` is old. Sent to mayor
  as a proposal for the rig's `tech-debt-tracker`, not changed here.
