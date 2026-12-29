---
schema: gc.build.plan.v1
workflow:
  id: df-1or
  formula: superpowers-build
methodology:
  pack: superpowers
  name: superpowers-writing-plans
producer:
  formula: superpowers-build
  stage: plan
  attempt: 1
status: approved
trace:
  upstream:
    - path: docs/design/specs/release-workflow-app-token/requirements.md
      hash: sha256:ae5030bd14feec81e4bf700515e445a24959758c7d0844787583ec880290fdf5
      ids: [REQ-001, REQ-002, REQ-003, REQ-004, REQ-005, REQ-006, REQ-007, REQ-008, REQ-009, REQ-010]
    - path: docs/design/specs/release-workflow-app-token/design-candidate.md
      hash: sha256:0775fb395918cc2c6cc5a3272a60e4e0cfbf0d0df83ecfa8255d999c1a81e547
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

# release workflowのpushトリガーとGitHub App token 実装plan

Spec: docs/design/specs/release-workflow-app-token/requirements.md

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. Gas Cityでは、drainされた`superpowers-development-item` formulaがこの手順を与える。provider-nativeのsubagentは起動しない。

**Goal:** `.github/workflows/release.yaml`を、`main`への`src/`の変更（READMEを除く）のpushでも動かし、docsのPRをGitHub Appのtokenで作るようにする。`release.yaml`の変更は、`main`から切った新しいブランチの1つの`ci:`コミットにし、要件・設計の候補・計画の3つの文書は、同じブランチの別の`docs:`コミットで足す。

**Architecture:** 承認済み設計のApproach Aのとおり、`release.yaml`に4か所の編集を文字どおりに行う。編集は次の4つで、ほかの行はバイト単位で変えない。
- `on.push`を足す
- `deploy`の最初のステップとしてApp tokenのステップを足す
- `actions/checkout@v3`に`token`を渡す
- 「Create PR for Documentation」のenvを`GH_TOKEN`に替える

変更はブランチ`ci/release-on-push-with-app-token`に載せ、git-spiceはその親を`main`として追跡する（スタックしない）。pushとPR作成はworkflowのpublishステージが行う。このplanは、そのステージが使う正確な手順とPR本文を「Publish handoff」に書く。

**Tech Stack:** GitHub Actionsのworkflow YAML、Python 3 + PyYAML 6.0.3（確認スクリプト）、actionlint 1.7.12（リポジトリの外に一時的に取得する）、git、git-spice、GitHub CLI（`gh`）

---

- Workflow root: `df-1or`（superpowers-build）、入力のwork bead: `df-f6m`（convoy `df-826`）、plan step bead: `df-wk9`、attempt 1
- 承認済みrequirements: `docs/design/specs/release-workflow-app-token/requirements.md`（REQ-001〜REQ-010）
- 承認済み設計: `docs/design/specs/release-workflow-app-token/design-candidate.md`（Approach A）

## Summary

このplanの実装タスクはTask 1の1つだけで、ソースの作業はすべてTask 1で行う。

- `main`からブランチを作る
- 失敗する確認スクリプトを書く
- `release.yaml`を編集する
- 確認を実行し、結果を記録する
- `release.yaml`の変更を1つの`ci:`コミットにする

ほかはこのformulaが自分のステップとして実行するライフサイクルの作業で、`### Task`にはしない（plan-review、decompose、implement、review、finalize、publish）。push、PR作成、PR本文は、下の「Publish handoff」に文章で書く。

作業を再開するときの現在地: このplanの作成時点（2026-12-26）では、ブランチ`ci/release-on-push-with-app-token`はまだ無く、何もpushしていない。`main`と`origin/main`はどちらも`53ae47f4c65cf61153343c6f4cde37faa966f8ba`。Task 1を手順1から実行する。

承認済みrequirementsの対応表:

| ID | 要件（要約） | このplanでの場所 | Status |
|----|--------------|------------------|--------|
| REQ-001 | `on:`に`workflow_dispatch:`を残し、`push`（`main`、`src/**`、`!src/**/README.md`）を足す | Task 1 手順3（確認）・手順5（編集） | covered |
| REQ-002 | `deploy`の最初のステップでApp tokenを作る（SHA、id、入力が正確） | Task 1 手順3・手順5 | covered |
| REQ-003 | `actions/checkout@v3`に`token: ${{ steps.app-token.outputs.token }}`を渡す | Task 1 手順3・手順5 | covered |
| REQ-004 | 「Create PR for Documentation」のenvは`GH_TOKEN`だけ。`GITHUB_TOKEN`は無い | Task 1 手順3・手順5 | covered |
| REQ-005 | 「Publish Features」は`GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}`のまま | Task 1 手順3（`main`と比べる確認） | covered |
| REQ-006 | `release.yaml`と、この変更の文書3つ以外を変えない。`release.yaml`のほかの行はバイト単位で同じ（numstatは`12	1`） | Task 1 手順7（diffの確認）、Publish handoff P0（文書） | covered |
| REQ-007 | YAMLのparse、構造の確認、取得できればactionlint、diffの確認 | Task 1 手順4・6・7 | covered |
| REQ-008 | `main`から`ci/`ブランチを1つ。`release.yaml`の`ci:`コミットを1つと、文書の`docs:`コミット。英語のPRを1つ、open、draftでない、マージしない | Task 1 手順2・手順9（`ci:`コミット）、Publish handoff P0（`docs:`コミット）・P1（PR） | covered |
| REQ-009 | PRのTestingに、flowの中の確認の結果とマージ後の確認(a)〜(d)を書く | Task 1 手順8（結果の記録）、Publish handoff P1（本文） | covered |
| REQ-010 | PRのNotesで、Appとvariableとsecretの確認を人間に頼む。値は読まない | Publish handoff P1（本文）、Non-Goals | covered |

## Current System

- `main`（`53ae47f`）の`.github/workflows/release.yaml`は47行。`workflow_dispatch`でしか動かない。ジョブ`deploy`には`if: ${{ github.ref == 'refs/heads/main' }}`があり、permissionsは`contents: write`、`pull-requests: write`、`packages: write`。ステップは次の3つ。
  1. `actions/checkout@v3`（`with`なし）
  2. 「Publish Features」（`devcontainers/action@v1`、`env.GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}`）
  3. 「Create PR for Documentation」（`id: push_image_info`、`env.GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}`）。`run:`は、ブランチを作って`*/**/README.md`をコミットし、`git push origin "$branch"`と`gh pr create`を実行する
- 22行目は`generate-docs: "true"`の次の行で、スペース10個だけの行（`cat -A`で`          $`）。このplanの編集の後は33行目になり、そのまま残す。
- `GITHUB_TOKEN`で作ったpushやPRでは、GitHubがほかのworkflowを起動しない。そのため、自動のdocs PRで`validate.yml`、`semantic-pull-request.yml`、`test.yaml`のPRチェックが動かない。
- `actions/create-github-app-token@64ab729a6294000f5aa4a4bc0b73d1f32bc45510`は、2026-12-26に`gh api repos/actions/create-github-app-token/commits/v3.3.0`で確かめたとおり、タグ`v3.3.0`のコミット。このSHAの`action.yml`は、入力`app-id`に`deprecationMessage: "Use 'client-id' instead."`を付けている（リスクR-2）。
- このplanを書くときに、リポジトリの外の作業用ディレクトリで次を確かめた。
  - `main`の`release.yaml`の写しに手順5の編集を当てると、`git diff --no-index --numstat`は`12	1`。
  - 手順3の確認スクリプトは、`main`の写しでは`FAIL`が6行でexit 1、編集した写しでは`PASS`が8行でexit 0。`paths`の順序を逆にした写しと、`GITHUB_TOKEN`を`GH_TOKEN`の横に残した写しでも`FAIL`を出した。
  - actionlint 1.7.12（`linux_arm64`。checksumを確かめた）は、`main`の写しでも編集した写しでも、同じ1件だけを報告し、exit 1。その1件は、`actions/checkout@v3`のrunnerが古いという`[action]`のエラーで、`main`の写しでは14行目、編集した写しでは23行目にある。このメッセージを`-ignore`で除くと、編集した写しはexit 0。つまり、この編集でactionlintのエラーは増えない（曖昧な点A-1）。
- actionlintは、リポジトリにもDev Containerにも入っていない。
- `git-spice ls --all`では、`main`の上に未マージのスタックがある（`ci/remove-pr-language-check` #89、`docs/openpencil-feature-df-d38if-2` #90、`feat/openpencil-feature` #91、`chore/disable-git-spice-navigation-comment`とその上の`chore/init-git-spice-in-post-create`）。このplanのブランチは、どれの上にも積まない（REQ-008、Decision Log D-2）。
- リポジトリの`git-spice-workflow` skill（`.claude/skills/git-spice-workflow/SKILL.md`）のルール:
  - ブランチ名は`<type>/<変更内容>`の形
  - ブランチは`git-spice branch create --no-commit`で作り、コミットは`git-spice commit create`で作る
  - コミットメッセージとPRの文章は英語で、bodyを付ける
  - コミットの前にコミットメッセージの日本語訳を示す。日本語訳はコミットに含めない
- `.github/pull_request_template.md`のセクション: `### Summary`、`### Changes`、`### Testing`、`### Related Issues (Optional)`、`### Related Documents`、`### Notes (Optional)`。
- `docs/design/`の下のworkflowの成果物は、このplanの作成時点では、rigのチェックアウトでuntracked。要件・設計の候補・計画の3つは、Publish handoff P0でPRのブランチにコミットする（REQ-006、Decision Log D-9）。

## Proposed Implementation

### ファイル構成

| ファイル | 変更 | 役割 |
|----------|------|------|
| `.github/workflows/release.yaml` | 変更: 3行目の後に3行、13行目の後に6行、14行目の後に2行を挿入し、20行目を置き換える（行番号は`main`のもの） | releaseのworkflow。pushで起動し、App tokenでcheckoutとdocs PRを行う。 |
| `<作業用ディレクトリ>/check-release-workflow.py` | リポジトリの外に作る。コミットしない | REQ-001〜REQ-006を、`main`の版と比べて確かめる使い捨てのスクリプト。失敗してから通るテストとして使う。workflowのテストを置く場所はリポジトリに無く、作ることは範囲外。 |
| `<作業用ディレクトリ>/actionlint` | リポジトリの外に取得する。コミットしない | actionlint 1.7.12のバイナリ。 |

Task 1では、ほかのファイルは作らず、変えない（文書3つはPublish handoff P0で足す）。`<作業用ディレクトリ>`は`"${TMPDIR:-/tmp}/release-workflow-app-token-check"`とする。

### Task 1: Run release on push to main and use a GitHub App token for the docs PR

**範囲:** 入力bead `df-f6m`のソースの作業。REQ-001〜REQ-007と、REQ-008のブランチとコミットの部分、REQ-009の結果の記録を扱う。

**依存:** なし。実装タスクはこれだけ。

**Files:**
- Modify: `.github/workflows/release.yaml:3`、`:13-14`、`:20`（`main`での行番号）
- Test（作業用。コミットしない）: `"${TMPDIR:-/tmp}/release-workflow-app-token-check/check-release-workflow.py"`

**受け入れ基準:**
- AC-1: Task 1の終わりの時点で、`git diff --name-only main...HEAD`は`.github/workflows/release.yaml`だけ。`git diff --numstat main...HEAD`は`12	1	.github/workflows/release.yaml`だけ。
- AC-2: 確認スクリプトが`PASS`を8行出してexit 0になる（編集前は`FAIL`が6行でexit 1）。
- AC-3: `python3 -c 'import sys, yaml; yaml.safe_load(open(sys.argv[1]))' .github/workflows/release.yaml`がexit 0。
- AC-4: actionlintを実行できたときは、`-ignore 'the runner of "actions/checkout@v3" action is too old'`付きでexit 0になる。また、付けないときの報告は`main`の版と同じ1件だけ。取得できなかったときは、その理由をタスクの結果に書く。
- AC-5: `git-spice ls`で`ci/release-on-push-with-app-token`の親が`main`。Task 1の終わりの時点で、`git rev-list --count main..ci/release-on-push-with-app-token`が`1`。
- AC-6: 1つのコミットを`git-spice commit create`で作っている。subjectは`ci: run release on push to main and use a GitHub App token for the docs PR`、bodyは手順9の英文で、日本語の文字を含まない。
- AC-7: 何もpushしていない。`vars.DOCS_APP_ID`と`secrets.DOCS_APP_PRIVATE_KEY`の値を、APIでもほかの方法でも読んでいない。

- [ ] **手順1: `main`とスタックの状態を確かめる**

タスクの作業ディレクトリ（このクローンのworktreeのどれでもよい）で実行する。

```bash
"$GC_CITY/assets/bin/net-retry" git fetch origin main
git rev-parse main origin/main
git diff --stat main origin/main -- .github/workflows/release.yaml
git-spice ls --all
git status --short
```

期待する結果:
- 2つのSHAが同じ（作成時点では`53ae47f4c65cf61153343c6f4cde37faa966f8ba`）。違うときでも、`release.yaml`の`git diff --stat`が何も出さなければ先へ進み、違いをタスクの結果に書く。`release.yaml`に違いがあるときは、止めてタスクの結果で報告する（このplanの行番号と期待するdiffが合わなくなる）。
- `ci/release-on-push-with-app-token`が一覧に無い。あるときは止めて報告する。
- `git status --short`は、`?? docs/`のほかには何も出さない。

- [ ] **手順2: `main`からブランチを作る**

```bash
git-spice branch create ci/release-on-push-with-app-token --no-commit --target main
git-spice ls
git branch --show-current
```

期待する結果:
- `git-spice ls`で、`ci/release-on-push-with-app-token`が`main`の直上にあり、ほかのスタックの上ではない
- 今のブランチが`ci/release-on-push-with-app-token`

`--target main`を付けるのは、`git-spice-workflow` skillの「未マージのスタックの最上段に積む」というルールより、人間の指示（`main`から、スタックしない）とREQ-008が優先するから（Decision Log D-2）。`git-spice branch create`が今いるブランチの上に作ってしまったとき（`git-spice ls`で親が`main`でないとき）は、`git-spice upstack onto main`で親を`main`にしてから先へ進み、そのことをタスクの結果に書く。

- [ ] **手順3: 失敗する確認スクリプトを書く**

確認スクリプトはリポジトリの外に作る。`main`の版と比べるので、比べる元の写しも作る。

```bash
W="${TMPDIR:-/tmp}/release-workflow-app-token-check"
mkdir -p "$W"
git show main:.github/workflows/release.yaml > "$W/release.main.yaml"
cat > "$W/check-release-workflow.py" <<'EOF'
#!/usr/bin/env python3
"""Check REQ-001..REQ-006 of release-workflow-app-token.

Usage: check-release-workflow.py <edited release.yaml> <release.yaml from main>
Prints one PASS/FAIL line per check; exits 1 if any check fails.
"""
import sys

import yaml

new_path, base_path = sys.argv[1], sys.argv[2]
new_text = open(new_path, encoding="utf-8").read()
new = yaml.safe_load(new_text)
base = yaml.safe_load(open(base_path, encoding="utf-8"))

APP_TOKEN = "${{ steps.app-token.outputs.token }}"
results = []


def check(name, ok):
    results.append(ok)
    print(("PASS " if ok else "FAIL ") + name)


def on_block(doc):
    # PyYAML reads the bare key `on` as boolean True.
    return doc.get(True, doc.get("on"))


def step_named(steps, name):
    found = [s for s in steps if s.get("name") == name]
    return found[0] if len(found) == 1 else None


trigger = on_block(new) or {}
check(
    "REQ-001 on has workflow_dispatch and push only",
    sorted(trigger) == ["push", "workflow_dispatch"] and trigger.get("workflow_dispatch") is None,
)
check(
    "REQ-001 push filter",
    trigger.get("push") == {"branches": ["main"], "paths": ["src/**", "!src/**/README.md"]},
)

job = new["jobs"]["deploy"]
base_job = base["jobs"]["deploy"]
steps = job["steps"]
base_steps = base_job["steps"]

check(
    "REQ-002 first step is the App token step",
    len(steps) == 4
    and steps[0] == {
        "uses": "actions/create-github-app-token@64ab729a6294000f5aa4a4bc0b73d1f32bc45510",
        "id": "app-token",
        "with": {
            "app-id": "${{ vars.DOCS_APP_ID }}",
            "private-key": "${{ secrets.DOCS_APP_PRIVATE_KEY }}",
        },
    },
)
check(
    "REQ-002 version comment",
    "      - uses: actions/create-github-app-token@64ab729a6294000f5aa4a4bc0b73d1f32bc45510 # v3.3.0\n"
    in new_text,
)
check(
    "REQ-003 checkout uses the App token",
    len(steps) > 1 and steps[1] == {"uses": "actions/checkout@v3", "with": {"token": APP_TOKEN}},
)

docs = step_named(steps, "Create PR for Documentation")
base_docs = step_named(base_steps, "Create PR for Documentation")
check(
    "REQ-004 docs PR step uses GH_TOKEN only",
    docs is not None
    and docs.get("env") == {"GH_TOKEN": APP_TOKEN}
    and docs.get("id") == base_docs.get("id")
    and docs.get("run") == base_docs.get("run"),
)
check(
    "REQ-005 Publish Features unchanged",
    step_named(steps, "Publish Features") is not None
    and step_named(steps, "Publish Features") == step_named(base_steps, "Publish Features"),
)
check(
    "REQ-006 name, if, runs-on, permissions unchanged",
    new.get("name") == base.get("name")
    and all(job.get(k) == base_job.get(k) for k in ("if", "runs-on", "permissions"))
    and sorted(new["jobs"]) == sorted(base["jobs"]),
)

sys.exit(0 if all(results) else 1)
EOF
```

スクリプトが見るのはparseした値と、バージョンのコメントの行だけ。行の並びや空白の確認は手順7のdiffの確認が受け持つ。

- [ ] **手順4: 確認スクリプトが失敗することを確かめる**

```bash
W="${TMPDIR:-/tmp}/release-workflow-app-token-check"
python3 "$W/check-release-workflow.py" .github/workflows/release.yaml "$W/release.main.yaml"; echo "exit=$?"
```

期待する結果（編集前）:

```text
FAIL REQ-001 on has workflow_dispatch and push only
FAIL REQ-001 push filter
FAIL REQ-002 first step is the App token step
FAIL REQ-002 version comment
FAIL REQ-003 checkout uses the App token
FAIL REQ-004 docs PR step uses GH_TOKEN only
PASS REQ-005 Publish Features unchanged
PASS REQ-006 name, if, runs-on, permissions unchanged
exit=1
```

`ModuleNotFoundError: No module named 'yaml'`が出たときは、PyYAMLが無い。このplanの作成時点ではPyYAML 6.0.3が入っている。無いときはリポジトリもDev Containerも変えずに止め、タスクの結果で報告する。

- [ ] **手順5: `release.yaml`を編集する**

3か所を正確な文字列で置き換える。Edit toolを使ってもよいが、33行目の空白だけの行を変えないために、次のスクリプトを推奨する。どの置き換え元も、ファイルの中にちょうど1回だけ出ることを確かめてから置き換える。

```bash
python3 - .github/workflows/release.yaml <<'EOF'
import sys

path = sys.argv[1]
with open(path, encoding="utf-8", newline="") as f:
    src = f.read()


def rep(old, new):
    global src
    if src.count(old) != 1:
        sys.exit(f"expected exactly one match for: {old!r}")
    src = src.replace(old, new)


rep(
    "on:\n  workflow_dispatch:\n",
    "on:\n"
    "  workflow_dispatch:\n"
    "  push:\n"
    "    branches: [main]\n"
    "    paths: ['src/**', '!src/**/README.md']\n",
)
rep(
    "    steps:\n      - uses: actions/checkout@v3\n",
    "    steps:\n"
    "      - uses: actions/create-github-app-token@64ab729a6294000f5aa4a4bc0b73d1f32bc45510 # v3.3.0\n"
    "        id: app-token\n"
    "        with:\n"
    "          app-id: ${{ vars.DOCS_APP_ID }}\n"
    "          private-key: ${{ secrets.DOCS_APP_PRIVATE_KEY }}\n"
    "\n"
    "      - uses: actions/checkout@v3\n"
    "        with:\n"
    "          token: ${{ steps.app-token.outputs.token }}\n",
)
rep(
    "        id: push_image_info\n        env:\n          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}\n",
    "        id: push_image_info\n"
    "        env:\n"
    "          GH_TOKEN: ${{ steps.app-token.outputs.token }}\n",
)

with open(path, "w", encoding="utf-8", newline="") as f:
    f.write(src)
EOF
```

編集後、ファイルの1〜44行目は次のとおりになる（33行目はスペース10個の行）。45行目からの`run:`の本体は変わらない。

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
          set -e
          echo "Start."
          # Configure git and Push updates
```

- [ ] **手順6: YAMLのparse、確認スクリプト、actionlintを実行する**

```bash
W="${TMPDIR:-/tmp}/release-workflow-app-token-check"
python3 -c 'import sys, yaml; yaml.safe_load(open(sys.argv[1]))' .github/workflows/release.yaml; echo "parse exit=$?"
python3 "$W/check-release-workflow.py" .github/workflows/release.yaml "$W/release.main.yaml"; echo "check exit=$?"
```

期待する結果: `parse exit=0`、`PASS`が8行、`check exit=0`。

次に、actionlintをリポジトリの外に取得して実行する（REQ-007の3）。ネットワークを使う`gh`には`net-retry`を付ける。取得したファイルは作業用ディレクトリの中の専用のディレクトリに置き、checksumを確かめてから使う。

```bash
W="${TMPDIR:-/tmp}/release-workflow-app-token-check"
AL="$W/actionlint-1.7.12"
mkdir -p "$AL"
V=1.7.12
case "$(uname -m)" in aarch64|arm64) A=arm64 ;; *) A=amd64 ;; esac
( cd "$AL" \
  && "$GC_CITY/assets/bin/net-retry" gh release download "v$V" --repo rhysd/actionlint \
       --pattern "actionlint_${V}_linux_${A}.tar.gz" --pattern "actionlint_${V}_checksums.txt" --clobber \
  && grep " actionlint_${V}_linux_${A}.tar.gz\$" "actionlint_${V}_checksums.txt" | sha256sum -c - \
  && tar -xzf "actionlint_${V}_linux_${A}.tar.gz" actionlint )
"$AL/actionlint" -version
"$AL/actionlint" -no-color "$W/release.main.yaml"; echo "main exit=$?"
"$AL/actionlint" -no-color .github/workflows/release.yaml; echo "edited exit=$?"
"$AL/actionlint" -no-color -ignore 'the runner of "actions/checkout@v3" action is too old' .github/workflows/release.yaml; echo "edited-ignore exit=$?"
```

期待する結果:
- checksumの行が`OK`、`-version`が`1.7.12`
- `main exit=1`で、報告は`the runner of "actions/checkout@v3" action is too old to run on GitHub Actions. ... [action]`の1件だけ（14行目）
- `edited exit=1`で、報告は同じメッセージの1件だけ（23行目）
- `edited-ignore exit=0`で、何も出ない

この結果なら、この編集でactionlintのエラーは増えていないので、合格とする（曖昧な点A-1、Decision Log D-4）。編集した版にだけほかの報告が出たときは、手順5の編集の誤りとして直す。`main`の版にも出る報告が増えていたとき（actionlintの版の違いなど）は、両方の出力をタスクの結果に書く。取得や検証が失敗したとき（ネットワーク、checksumの不一致）は、actionlintを実行しなかったことと、その理由をタスクの結果に書いて先へ進む。リポジトリやDev Containerにactionlintを入れない。

- [ ] **手順7: diffを確かめる**

```bash
git diff --name-only main
git diff --numstat main
git diff main -- .github/workflows/release.yaml
sed -n 33p .github/workflows/release.yaml | od -c | head -2
git status --short
```

期待する結果:
- `--name-only`は`.github/workflows/release.yaml`だけ
- `--numstat`は`12	1	.github/workflows/release.yaml`だけ
- `git diff`のハンクは、手順5の3つの挿入と1つの置き換えだけ。削除した行は`-          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}`の1行だけで、足した行はちょうど12行
- 33行目はスペース10個と改行（`od -c`で、スペースが10個並んだ後に`\n`）
- `git status --short`は` M .github/workflows/release.yaml`と、ある場合は`?? docs/`だけ

`--numstat`が`12	1`でないときは、空白か改行を変えている。`git diff`で原因を見つけて直してから、手順6に戻る。

- [ ] **手順8: 結果を記録する**

手順4・6・7の出力の要点を、タスクの結果（implementation summaryに渡る記録）に書く。publishステージは、この記録からPR本文のTestingを書く（Publish handoff P1）。書くことは次のとおり。
- YAMLのparseと確認スクリプトの結果（編集前の`FAIL`6行と、編集後の`PASS`8行）
- actionlintの版と3つの実行の結果。実行しなかったときは、その理由
- `git diff --numstat main`の出力
- 手順2で`git-spice upstack onto main`を使ったか

- [ ] **手順9: コミットする**

コミットの前に、次のコミットメッセージの日本語訳を示す（`git-spice-workflow` skillのルール。headlessのlaneでは、タスクの結果に書く）。日本語訳はコミットに含めない。

```bash
git add .github/workflows/release.yaml
git-spice commit create -m 'ci: run release on push to main and use a GitHub App token for the docs PR' -m 'Start the release workflow on pushes to main that change files under src/, skipping the generated src/**/README.md so that merging the automated docs PR does not start another release. Manual runs through workflow_dispatch still work.

Create a GitHub App installation token as the first step of the deploy job, and use it for the checkout and for the step that pushes the docs branch and opens the docs PR. Pushes and PRs made with GITHUB_TOKEN do not trigger other workflows, so the docs PR never got its PR checks; with the App token they run. Publish Features keeps GITHUB_TOKEN, which has packages: write from the job permissions.'
```

日本語訳（示すだけで、コミットしない）:

> ci: mainへのpushでreleaseを動かし、docs PRにGitHub App tokenを使う
>
> mainへのpushでsrc/の下のファイルが変わったときにrelease workflowを起動する。生成されたsrc/**/README.mdは除くので、自動のdocs PRをマージしても次のreleaseは起動しない。workflow_dispatchによる手動の実行も引き続きできる。
>
> deployジョブの最初のステップでGitHub Appのinstallation tokenを作り、checkoutと、docsのブランチのpushとdocs PRの作成を行うステップでそれを使う。GITHUB_TOKENで行ったpushやPRはほかのworkflowを起動しないので、docs PRではPRチェックが動かなかった。App tokenなら動く。Publish Featuresは、ジョブのpermissionsからpackages: writeを持つGITHUB_TOKENを使い続ける。

コミットの後で確かめる。

```bash
git log --format='%s%n%n%b' -1
git rev-list --count main..HEAD
git diff --numstat main...HEAD
git-spice ls
git status --short
```

期待する結果:
- subjectとbodyが上のとおり
- `1`
- `12	1	.github/workflows/release.yaml`
- `ci/release-on-push-with-app-token`の親が`main`
- `git status --short`は何も出さないか、`?? docs/`だけ

pushはしない（publishステージの作業）。

### Publish handoff（ライフサイクルの作業。タスクではない）

この節は、reviewとfinalizeの後にworkflowのpublishステージ（`push=true`、`open_pr=true`）が使う。実装タスクではないので、beadに分解しない。REQ-008のPRの部分、REQ-009、REQ-010を、正確な手順にしたもの。どの手順も、`ci/release-on-push-with-app-token`をcheckoutした作業ディレクトリで実行する。

**ネットワーク（City rule 4）。** ネットワークを使う`git`、`git-spice`、読み取りだけの`gh`のコマンドには、すべて前に`"$GC_CITY/assets/bin/net-retry"`を付ける。GitHubを変える`gh`のコマンド（コメントやAPIのPOSTなど）には付けない。失敗したら、効果がもう出ていないかをGitHubで確かめてから実行し直す。

**pushの前のゲート。** `git-spice branch submit --dry-run`を実行し、出力を読む。次のどれかに当たったら止める。pushせず、mayorへ報告する。
- G1: このブランチ以外のブランチをpushしようとしている
- G2: PRのbaseが`main`でない
- G3: レビュアーやassigneeを足そうとしている

**P0: 文書をコミットする（REQ-006、REQ-008）。** 次の3つを、`release.yaml`とは別の`docs:`コミットで、`git-spice commit create`を使ってこのブランチに足す（Decision Log D-9）。
- `docs/design/specs/release-workflow-app-token/requirements.md`
- `docs/design/specs/release-workflow-app-token/design-candidate.md`
- `docs/design/plans/active/release-workflow-app-token.md`

**P1: PRを作る（REQ-008、REQ-009、REQ-010）。** `git-spice branch submit`で、`main`をbaseとするPRを1つ作る。
- タイトル: `ci: run release on push to main and use a GitHub App token for the docs PR`（`ci:`コミットのsubjectと同じ）
- draftにしない（`--no-draft`）
- レビュアーを足さない
- マージしない

本文はリポジトリの外のファイルに書いてから渡す。本文を使う前に、Task 1手順8の記録と照らし合わせる。観察した結果が下の行と違うときは、観察した結果を書く。actionlintを実行しなかったときは、その行を「Not run: <理由>」に替える。本文は英語で書き、日本語の文字を含めない。

```markdown
### Summary

Run the release workflow automatically when a feature under `src/` changes on `main`, and push the docs branch and open the docs PR with a GitHub App token, so the docs PR gets its PR checks.

### Changes

- `on.push` runs the workflow on pushes to `main` that change `src/**`, except `src/**/README.md`. The generated READMEs are excluded so that merging the automated docs PR does not start another release. `workflow_dispatch` stays for manual runs.
- The first step of the `deploy` job creates a GitHub App installation token with `actions/create-github-app-token` (pinned to the v3.3.0 commit), from `vars.DOCS_APP_ID` and `secrets.DOCS_APP_PRIVATE_KEY`.
- `actions/checkout` gets that token, so `git push` of the docs branch runs as the App. Pushes made with `GITHUB_TOKEN` do not trigger other workflows; pushes made with the App token do.
- "Create PR for Documentation" uses `GH_TOKEN` from the App token instead of `GITHUB_TOKEN`, so `gh pr create` opens the docs PR as the App and `validate.yml`, `semantic-pull-request.yml` and `test.yaml` run on it.
- "Publish Features" keeps `GITHUB_TOKEN`, which has `packages: write` from the job permissions.
- The requirements, design and implementation plan for this change are added under `docs/design/`.

### Testing

Checked before opening this PR:

- `python3 -c 'import sys, yaml; yaml.safe_load(open(sys.argv[1]))' .github/workflows/release.yaml` exits 0.
- A script that loads the YAML and compares it with the file on `main` checks the trigger, the App token step (action SHA, `id`, inputs, version comment), the checkout `token`, the docs PR step's `env` (`GH_TOKEN` only, `run` unchanged), and that "Publish Features", `name`, `if`, `runs-on` and `permissions` are unchanged. It fails on `main` and passes on this branch.
- actionlint 1.7.12 reports one error on this branch, and the same error on `main`: the runner of `actions/checkout@v3` is too old. This PR does not change that step's version. With that message ignored, actionlint reports nothing.
- `git diff --numstat main -- .github` shows `12 1` for `.github/workflows/release.yaml` and no other file under `.github`.

To check after merge:

- (a) A push to `main` that changes a non-README file under `src/` starts this workflow.
- (b) A push to `main` that changes only `src/**/README.md` does not start it.
- (c) The docs PR is opened by the GitHub App, and its PR checks run.
- (d) A manual `workflow_dispatch` run still works.

### Related Documents

- ✅ Plan: docs/design/plans/active/release-workflow-app-token.md
- Spec: docs/design/specs/release-workflow-app-token/requirements.md

### Notes

Please confirm these before or right after merging. They could not be checked here, and the values of the variable and the secret were not read:

- `vars.DOCS_APP_ID` is set for this repository.
- `secrets.DOCS_APP_PRIVATE_KEY` is set for this repository.
- The GitHub App is installed on this repository with write access to contents and pull requests.
```

P1の後、`"$GC_CITY/assets/bin/net-retry" gh pr view ci/release-on-push-with-app-token --json number,state,isDraft,baseRefName,title,reviewRequests`で確かめる。期待する結果:
- `OPEN`
- `isDraft:false`
- `baseRefName`が`main`
- タイトルが上のとおり
- review requestが無い

タイトルと本文に日本語の文字が無いことも、読んで確かめる。

### ライフサイクルとの対応

| ライフサイクルのステップ | このplanに対して行うこと |
|--------------------------|--------------------------|
| plan-review | このplanをrequirementsと照らしてレビューする。 |
| decompose | Task 1から実装beadをちょうど1つ作る。「Publish handoff」とこの表はタスクではない。 |
| implement | `superpowers-development-item`でTask 1を、コミットまで実行する。 |
| review | `ci/release-on-push-with-app-token`の`ci:`コミットをレビューする。 |
| finalize | implementation summaryとfinal reportを書く。 |
| publish | Publish handoffを実行する。P0で文書をコミットし、ゲートG1-G3の後にP1。 |

## Non-Goals

- `actions/checkout@v3`や`devcontainers/action@v1`の更新、SHAでの固定。このファイルでも`validate.yml`でも行わない。actionlintが`checkout@v3`について報告するエラーも、ここでは直さない（tech-debtの提案としてmayorへ送ってある）。
- App tokenのステップの`app-id`を`client-id`に替えること（リスクR-2）。人間が`app-id`を指定している。
- ジョブの`permissions`、`if:`のガード、workflowの`name`、「Create PR for Documentation」の`run:`の本体を変えること。
- 「Publish Features」にApp tokenを使うこと（設計のApproach C）。
- 33行目の空白だけの行を消すことや、ほかの空白や書式の整理（設計のApproach B）。
- ほかのworkflow、この変更の文書3つ以外のdocs、`src/`の下のfeature、Dev Containerに触れること。
- `vars.DOCS_APP_ID`、`secrets.DOCS_APP_PRIVATE_KEY`、Appのインストールを設定すること、または値を読むこと。
- pushトリガーとApp tokenによるPR作成が動くことを、マージ前に証明すること（マージ後の確認(a)〜(d)にする）。
- PRのマージ、draft化、レビュアーの追加。
- 確認スクリプトやactionlintを、リポジトリやCIに入れること。

## Verification

完了条件（受け入れ基準）。PRを作る前の判定は`git-spice-workflow` skillに従う。PRのマージはこのplanの範囲外なので、マージ後の確認(a)〜(d)はPRのTestingに「To check after merge」として書き、このplanの完了条件にはしない（マージ後に判定）。

| 確認 | コマンド（`ci/release-on-push-with-app-token`のリポジトリの根で） | 期待する結果 | 要件 |
|------|-------------------------------------------------------------------|--------------|------|
| 構造 | `python3 "${TMPDIR:-/tmp}/release-workflow-app-token-check/check-release-workflow.py" .github/workflows/release.yaml "${TMPDIR:-/tmp}/release-workflow-app-token-check/release.main.yaml"` | `PASS`が8行、exit 0（編集前は`FAIL`が6行、exit 1） | REQ-001〜REQ-006 |
| YAMLのparse | `python3 -c 'import sys, yaml; yaml.safe_load(open(sys.argv[1]))' .github/workflows/release.yaml` | exit 0 | REQ-007 |
| actionlint | Task 1手順6の3つの実行 | `main`と同じ`checkout@v3`の1件だけ。`-ignore`付きでexit 0。または、実行しなかった理由の記録 | REQ-007 |
| 変更は`release.yaml`の12行と1行、文書3つだけ | `git diff --name-only main...HEAD`、`git diff --numstat main...HEAD -- .github` | `.github/workflows/release.yaml`とP0の文書3つだけ。`release.yaml`は`12	1` | REQ-006 |
| 空白だけの行が残っている | `sed -n 33p .github/workflows/release.yaml \| od -c` | スペース10個と`\n` | REQ-006 |
| ブランチと親 | `git-spice ls`、`git log --format=%s main..ci/release-on-push-with-app-token` | 親が`main`。`ci:`コミットが1つで、ほかは`docs:`コミットだけ | REQ-008 |
| コミットの文章 | `git log --format='%s%n%n%b' main..ci/release-on-push-with-app-token` | `ci:`コミットはTask 1手順9のsubjectとbody。どのコミットも英語だけ | REQ-008 |
| PRの状態 | `gh pr view ci/release-on-push-with-app-token --json state,isDraft,baseRefName,title,reviewRequests` | `OPEN`、draftでない、baseは`main`、タイトルが`ci:`コミットのsubject、レビュアーなし | REQ-008 |
| PRの本文 | `gh pr view ci/release-on-push-with-app-token --json body` | テンプレートのSummary、Changes、Testing、Related Documents（✅の付いたPlan行とSpec行に、この変更のplanとrequirementsのパス）、Notesがある。日本語の文字が無い | REQ-008 |
| Testing | 同上 | flowの中の確認の結果（実行しなかったものは理由）と、マージ後の確認(a)〜(d) | REQ-009 |
| Notes | 同上 | `vars.DOCS_APP_ID`、`secrets.DOCS_APP_PRIVATE_KEY`、Appのインストールと権限の確認を人間に頼んでいる | REQ-010 |
| 値を読んでいない | タスクとpublishの記録 | variableやsecretの値を読むコマンドを実行していない | REQ-010 |

### リスクと、記録しておく曖昧な点

- R-1: `actions/checkout@v3`は古いrunnerで動くactionで、actionlint 1.7.12がエラーとして報告する。この問題は`main`にもともとあり、このPRは版を変えない（REQ-006）。GitHubがこのactionの実行をやめると、マージ後の確認(a)と(d)で失敗として見つかる。
- R-2: `actions/create-github-app-token`のv3.3.0は、入力`app-id`を非推奨にしている（`Use 'client-id' instead.`）。動作には影響しないが、実行時に警告が出るかもしれない。人間がREQ-002で`app-id`を指定しているので、そのまま使う。`client-id`への切り替えは別の作業として、tech-debtの提案をmayorへ送る。
- R-3: `paths`のフィルターは、pushで変わったファイルのどれか1つが`src/**`に当たり、かつ`!src/**/README.md`で除かれないときに起動する。READMEとほかのファイルを同時に変えたpushは起動する（requirementsのRule R1のとおり）。
- 曖昧な点A-1: REQ-007の3は、actionlintを実行したら「このファイルについてエラーを報告しない」と書いている。しかし、actionlint 1.7.12は、`main`の版にもある`checkout@v3`のエラーを報告し、それを直すことはREQ-006とOut Of Scopeが禁じている。このplanでは、報告が`main`と同じその1件だけで、そのメッセージを除けば何も報告しないことを合格の条件とし、PRのTestingにそのとおり書く（Decision Log D-4）。
- 人間に残す質問は無い。

## Decision Log

- D-1: 実装タスクはTask 1の1つにする。理由: ソースの変更は1ファイルの4か所だけで、ブランチの作成、確認、コミットは切り離せない1つの作業単位。push、PR作成は、このformulaのpublishステージの作業なので`### Task`にせず、「Publish handoff」に書く（plan stepの指示の「ライフサイクルのステップを`### Task`にしない」に従う）。
- D-2: ブランチは`main`から切り、`--target main`を付けて作る。理由: `git-spice-workflow` skillとCity rule 1は、未マージのスタックがあればその上に積むよう求めている。しかし、人間が「`main`に対するPRで、スタックしない」と指示しており、承認済みのREQ-008がそれを要件にしている。人間の明示の指示を優先する。
- D-3: 失敗してから通るテストは、リポジトリの外の使い捨てのPythonスクリプトにする。理由: workflowのテストの置き場所がリポジトリに無く、テストのコミットはREQ-006の範囲外。スクリプトは`main`の版と比べるので、変えてはいけない部分（REQ-005、REQ-006）も同じ実行で確かめられる。
- D-4: actionlintは、`main`の版と編集した版の両方に実行して比べ、既存の`checkout@v3`のエラーだけを`-ignore`で除いた実行をexit 0の条件にする。理由: 曖昧な点A-1のとおり、REQ-007の文面どおりの「エラーなし」は、範囲外の変更をしない限り満たせない。このplanの作成時にこの比べ方を試し、編集でエラーが増えないことを確かめた。
- D-5: actionlintの版は1.7.12に固定し、GitHubのreleaseから`gh release download`で取得し、checksumを確かめる。理由: 2026-12-26時点の最新のreleaseで、手順を再現できる。取得用のシェルスクリプトを実行するより、取得するものが分かる。
- D-6: `release.yaml`の編集は、置き換え元がちょうど1回出ることを確かめるPythonスクリプトで行う。理由: 33行目の空白だけの行を含め、ほかの行をバイト単位で残す必要がある。このplanの作成時に、このスクリプトで`numstat`が`12	1`になることを確かめた。
- D-7: PR本文のRelated Documentsには、このplanとrequirementsのパスを書き、Plan行に✅を付ける。理由: 文書もPRに含め（D-9）、このPRでplanが終わるので、PRテンプレートの決まりに従う。
- D-8: このplanの作成時に、ユーザーへドラフトを示して同意を得る手順（`plans-maintenance`ルールの手順3）は行わない。理由: headlessのworkflowのlaneで、このplanの承認は次のplan-reviewステージが行う。
- D-9: 要件・設計の候補・計画の3つの文書も、このPRに含める。理由: Gas Cityのbuildの流れは、要件・設計の候補・計画の3つをPRに入れる決まりのため。`release.yaml`の変更とは目的が違うので、別の`docs:`コミットに分ける。
