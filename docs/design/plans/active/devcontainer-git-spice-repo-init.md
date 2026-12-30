---
schema: gc.build.plan.v1
workflow:
  id: df-2d7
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
    - path: docs/design/specs/devcontainer-git-spice-repo-init/requirements.md
      hash: sha256:466766311782a4c6811966eb274f8fee9aa68935cc720451240af881ebd55159
      ids: [REQ-001, REQ-002, REQ-003, REQ-004, REQ-005, REQ-006, REQ-007, REQ-008, REQ-009, REQ-010, REQ-011]
    - path: docs/design/specs/devcontainer-git-spice-repo-init/design-candidate.md
      hash: sha256:670c0ec135785a5fc8e57128a0d1a15235edf894f0107ab5be39976facb74b18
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

# `.devcontainer/postCreateCommand.sh`でのgit-spiceクローン設定 実装plan

Spec: docs/design/specs/devcontainer-git-spice-repo-init/requirements.md

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. Gas Cityでは、drainされた`superpowers-development-item` formulaがこの手順を与える。provider-nativeのsubagentは起動しない。

**Goal:** 新しいDev Containerを作るたびに`git-spice repo init`を実行し、git-spiceのmergeコマンドをsquashに設定する。スクリプトの変更は、PR #94の上に積んだ新しいブランチの1つの`chore:`コミットにし、要件・設計の候補・計画の3つの文書は、同じブランチの別の`docs:`コミットで足す。

**Architecture:** `.devcontainer/postCreateCommand.sh`のgit-spiceブロックへ3行を挿入する（承認済み設計のApproach A）。3行は`echo 'Setting up git-spice...'`の直後、PR #94のコメントと`spice.submit.navigationComment`の設定の前に置く。変更はブランチ`chore/init-git-spice-in-post-create`に載せ、git-spiceはその親を`chore/disable-git-spice-navigation-comment`として追跡する。pushとPR作成はworkflowのpublishステージが行う。このplanは、そのステージが使う正確なコマンドと停止条件を「Publish handoff」に書く。

**Tech Stack:** Bash（`set -eu`）、git、git-spice 0.33.0、GitHub CLI（`gh`。tokenの取得だけに使う）

---

- Workflow root: `df-2d7`（superpowers-build）、入力のwork bead: `df-gpk`、plan step bead: `df-s0r`、attempt 1
- 承認済みrequirements: `docs/design/specs/devcontainer-git-spice-repo-init/requirements.md`（REQ-001〜REQ-011）
- 承認済み設計: `docs/design/specs/devcontainer-git-spice-repo-init/design-candidate.md`

## Summary

このplanの実装タスクはTask 1の1つだけで、ソースの作業はすべてTask 1で行う。

- スタックしたブランチを作る
- 3行を足す
- 確認を実行する
- スクリプトの変更を1つの`chore:`コミットにする

ほかはこのformulaが自分のステップとして実行するライフサイクルの作業で、`### Task`にはしない（plan-review、decompose、implement、review、finalize、publish）。push、PR作成、downstack submitの手順は、dry-runとpatch-idの確認を含めて、下の「Publish handoff」に文章と表で書く。

作業を再開するときの現在地（2026-12-30）: Task 1とPublish handoffは終わり、#94のブランチへのPR #100がopen。3つの文書もPRにコミット済み（Decision Log D-7）。残りは、人間によるレビューとマージだけ。Task 1をやり直さない。本文中の#94のhead `eb88300`は、このplanの作成時点の値で、その後のrestackで変わっている。

承認済みrequirementsの対応表:

| ID | 要件（要約） | このplanでの場所 | Status |
|----|--------------|------------------|--------|
| REQ-001 | 決められた3行を1つのまとまりで、git-spiceのechoの後、#94のコメントの前に置く | Task 1 手順5-6 | covered |
| REQ-002 | `repo init`をすべての`git config --local spice.*`行より前に置く | Task 1 手順3・6（順序の確認） | covered |
| REQ-003 | 初期化済みのクローンで再実行しても追跡中のブランチが残る（`--reset`なし） | Task 1 手順3・6（再初期化の確認） | covered |
| REQ-004 | スクリプトの3行と文書3つのほかは変えない。#94に触れない | Task 1 手順6（numstatの確認）、Publish handoff ゲートG1 | covered |
| REQ-005 | ブランチ`chore/init-git-spice-in-post-create`をgit-spiceで#94のブランチの上に作る | Task 1 手順1-2 | covered |
| REQ-006 | 英語の`chore:`コミット1つと、文書の`docs:`コミット。PRの文章のルール。PRはopen、draftでない、マージしない | Task 1 手順8（コミット）、Publish handoff P0（文書のコミット）とP1（PRの文章） | covered |
| REQ-007 | pushの前にdry-runとpatch-idの確認。停止条件 | Publish handoff ゲートG1-G5 | covered |
| REQ-008 | 先にPRを作り、その後`downstack submit --update-only --nav-comment=false` | Publish handoff P1-P2 | covered |
| REQ-009 | コマンドごとの`GITHUB_TOKEN`。何も保存しない。レビュアーを足さない | Publish handoff「認証とネットワーク」 | covered |
| REQ-010 | 確認を実行し、PRのTestingセクションで報告する | Task 1 手順6-7（結果の記録）、Publish handoff P1（Testingの文面） | covered |
| REQ-011 | `set -eu`を残し、fallbackを足さない。ローカル`main`が無いときのリスクをPRに書く | Task 1 手順6（`set -eu`とfallbackが無いことの確認）、Publish handoff P1（注記の行） | covered |

## Current System

- `.devcontainer.json`は、コンテナ作成時にワークスペースの根から`bash ./.devcontainer/postCreateCommand.sh`を実行する。スクリプトは`set -eu`で始まり、インデントはタブ。足す3行はトップレベルなので、インデントしない。
- `chore/disable-git-spice-navigation-comment`（PR #94）では、スクリプトの17-23行目は次のとおり。

  ```bash
  echo 'Setting up git-spice...'
  # Stop git-spice from adding a stack navigation comment to pull requests.
  # .git/config is shared by every worktree, so setting it once here is enough.
  git config --local spice.submit.navigationComment false

  echo 'Setting up Dev Container CLI...'
  npm install -g @devcontainers/cli
  ```

- PR #94（2026-12-26に`gh pr view 94`で確認）: `OPEN`、draftでない、headは`chore/disable-git-spice-navigation-comment`の`eb88300a7a03bf4d2c045b250c57a84dc045cbd2`、baseは`main`。ローカルと`origin`のheadはどちらも`eb88300a7a03bf4d2c045b250c57a84dc045cbd2`。
- rigで`git-spice ls --all`を実行すると、`chore/disable-git-spice-navigation-comment`は`main`の上で追跡されているが、**PR番号が表示されない**。ほかのスタック（`ci/remove-pr-language-check` #89、`docs/openpencil-feature-df-d38if-2` #90、`feat/openpencil-feature` #91）には番号が出る。つまり、git-spiceはまだ#94とそのブランチを結び付けていない（リスクR-2）。
- `chore/init-git-spice-in-post-create`は、ローカルにもoriginにもまだ無い。
- このスクリプトを試すCIジョブは無い（`test.yaml`が試すのは`src/`の下のfeature）。`shellcheck`は手元に入っていない。PRのチェックは`Validate PR title`（`.github/workflows/semantic-pull-request.yml`）で、PRのタイトルと本文に日本語の文字が無いことを調べるCIジョブは無い。英語で書くルールは、読んで確かめる。
- リポジトリの`git-spice-workflow` skill（`.claude/skills/git-spice-workflow/SKILL.md`）のルール:
  - ブランチは`git-spice branch create --no-commit`で作る
  - コミットは`git-spice commit create`で作る
  - コミットメッセージとPRの文章は英語で、bodyを付ける
  - コミットの前にコミットメッセージの日本語訳を示す。日本語訳はコミットに含めない
  - PR本文のChangesとTestingは最終状態を書く
- git-spice 0.33.0の動作。このplanを書くときに、3行を足したスクリプトの写しに対してTask 1手順3の確認スクリプトを実行し、次を確かめた。
  - 同じフラグで`repo init`を再実行するとexit 0で、`feat/a<-main`と`feat/b<-feat/a`が残る
  - 2つのconfigキーは`true`と`squash`
  - `origin`が届かないURLでも、`repo init`はexit 0
  - 変更前の#94のスクリプトでは、ブロックの確認が失敗する
- `docs/design/`の下のworkflowの成果物は、このplanの作成時点では、rigのチェックアウトでuntracked。要件・設計の候補・計画の3つは、Publish handoff P0でPRのブランチにコミットする（REQ-006、Decision Log D-7）。

## Proposed Implementation

### ファイル構成

| ファイル | 変更 | 役割 |
|----------|------|------|
| `.devcontainer/postCreateCommand.sh` | 変更: 17行目（`echo 'Setting up git-spice...'`）の後に3行を挿入 | コンテナのセットアップ。git-spiceブロックが、#94のnavigation commentの設定の前に、クローンを初期化してmergeコマンドを設定する。 |
| `<作業用ディレクトリ>/check-git-spice-block.sh` | リポジトリの外に作る。コミットしない | REQ-001〜REQ-003とREQ-010を確かめる使い捨てのスクリプト。失敗してから通るテストとして使う。このスクリプトのテストを置く場所はリポジトリに無く、作ることは範囲外。 |

Task 1では、ほかのファイルを作らず、変えない。文書3つはPublish handoff P0で足す。

### Task 1: Initialize git-spice and enable squash merge in `postCreateCommand.sh`

**範囲:** 入力bead `df-gpk`のソースの作業。REQ-001、REQ-002、REQ-003、REQ-004、REQ-005、REQ-006（コミットの部分）、REQ-010、REQ-011を扱う。

**依存:** なし。実装タスクはこれだけ。

**Files:**
- Modify: `.devcontainer/postCreateCommand.sh:17`（この行の後に3行を挿入）
- Test（作業用。コミットしない）: `<作業用ディレクトリ>/check-git-spice-block.sh`

**受け入れ基準:**
- AC-1: git-spiceブロックが手順5の結果と完全に一致する。`git diff --numstat chore/disable-git-spice-navigation-comment`の出力は`3	0	.devcontainer/postCreateCommand.sh`だけ。
- AC-2: 確認スクリプトが4つの`PASS`行（block、order、reinit、offline）を出してexit 0になる。
- AC-3: `bash -n .devcontainer/postCreateCommand.sh`がexit 0。`set -eu`は2行目のまま。足した行に`||`のfallbackが無い。
- AC-4: `git-spice ls`で`chore/init-git-spice-in-post-create`が`chore/disable-git-spice-navigation-comment`の上にある。`git rev-list --count chore/disable-git-spice-navigation-comment..chore/init-git-spice-in-post-create`が`1`を出す。
- AC-5: 1つのコミットを`git-spice commit create`で作っている。subjectは`chore: initialize git-spice and enable squash merge in postCreateCommand.sh`、bodyは手順8の英文で、日本語の文字を含まない。
- AC-6: ローカルの`chore/disable-git-spice-navigation-comment`は`eb88300a7a03bf4d2c045b250c57a84dc045cbd2`のまま。何もpushしていない。

- [x] **手順1: スタックとbaseブランチを確かめる**

タスクの作業ディレクトリで実行する。このクローンのどのworktreeでもよい（git-spiceのデータと`.git/config`は全worktreeで共有される）。

```bash
git-spice ls --all
git rev-parse chore/disable-git-spice-navigation-comment
git status --short -- .devcontainer/
```

期待する結果:
- 一覧で、`chore/disable-git-spice-navigation-comment`が`main`の直上にあり、その上には何も無い
- SHAが`eb88300a7a03bf4d2c045b250c57a84dc045cbd2`
- `git status`は`.devcontainer/`について何も出さない

#94のブランチの上に別のブランチがある、またはSHAが違うときは、止めてタスクの結果で報告する。`main`から切らない（リポジトリのskillのスタックのルールとREQ-005が親を決めている）。

- [x] **手順2: #94のブランチの上にブランチを作る**

```bash
git checkout chore/disable-git-spice-navigation-comment
git-spice branch create chore/init-git-spice-in-post-create --no-commit
git-spice ls
```

期待する結果: `git-spice ls`で、`chore/init-git-spice-in-post-create ◀`が`chore/disable-git-spice-navigation-comment`の上にある。

#94のブランチが別のworktreeでcheckoutされていて`git checkout`が拒否されたときは、今いる場所から次のようにブランチを作る。追跡される親は同じになる。この方法を使ったことをタスクの結果に書く。

```bash
git-spice branch create chore/init-git-spice-in-post-create --no-commit --target chore/disable-git-spice-navigation-comment
```

- [x] **手順3: 失敗する確認スクリプトを書く**

確認スクリプトはリポジトリの外、たとえば`"${TMPDIR:-/tmp}/df-gpk-check/"`に作る。スクリプトは実物のスクリプトから3行を読み出して実行するので、写しではなくコミットする文面そのものを試す。

```bash
mkdir -p "${TMPDIR:-/tmp}/df-gpk-check"
cat > "${TMPDIR:-/tmp}/df-gpk-check/check-git-spice-block.sh" <<'EOF'
#!/usr/bin/env bash
# Usage: check-git-spice-block.sh <path to .devcontainer/postCreateCommand.sh>
# Checks REQ-001/REQ-002/REQ-003 of devcontainer-git-spice-repo-init.
set -eu
script="$(cd "$(dirname "$1")" && pwd)/$(basename "$1")"

expected="$(printf '%s\n' \
	"echo 'Setting up git-spice...'" \
	'git-spice --no-prompt repo init --trunk main --remote origin' \
	'git config --local spice.experiment.merge true' \
	'git config --local spice.merge.method squash' \
	'# Stop git-spice from adding a stack navigation comment to pull requests.' \
	'# .git/config is shared by every worktree, so setting it once here is enough.' \
	'git config --local spice.submit.navigationComment false')"
actual="$(sed -n "/^echo 'Setting up git-spice\.\.\.'\$/,/^git config --local spice\.submit\.navigationComment false\$/p" "$script")"
if [ "$actual" != "$expected" ]; then
	echo 'FAIL block: git-spice block differs from the expected block'
	diff <(printf '%s\n' "$expected") <(printf '%s\n' "$actual") || true
	exit 1
fi
echo 'PASS block: git-spice block matches exactly'

init_line="$(grep -n '^git-spice --no-prompt repo init --trunk main --remote origin$' "$script" | cut -d: -f1)"
for n in $(grep -n '^git config --local spice\.' "$script" | cut -d: -f1); do
	if [ "$init_line" -ge "$n" ]; then
		echo "FAIL order: repo init (line $init_line) is not before git config line $n"
		exit 1
	fi
done
echo "PASS order: repo init (line $init_line) comes before every git config --local spice.* line"

# The 3 lines exactly as they are in the script.
lines="$(grep -E '^(git-spice --no-prompt repo init |git config --local spice\.experiment\.merge |git config --local spice\.merge\.method )' "$script")"
[ "$(printf '%s\n' "$lines" | wc -l)" -eq 3 ] || { echo 'FAIL lines: expected exactly 3 setup lines'; exit 1; }

work="$(mktemp -d)"
trap 'rm -rf "$work"' EXIT
git init -q --bare "$work/origin.git"
git init -q -b main "$work/repo"
cd "$work/repo"
git config user.name scratch
git config user.email scratch@example.invalid
git commit -q --allow-empty -m init
git remote add origin "$work/origin.git"
git push -q origin main
git-spice --no-prompt repo init --trunk main --remote origin > /dev/null 2>&1
git-spice --no-prompt branch create feat/a -m 'feat a' > /dev/null
git-spice --no-prompt branch create feat/b -m 'feat b' > /dev/null
bash -eu -c "$lines" > /dev/null 2>&1 || { echo 'FAIL reinit: the 3 lines exited non-zero on an initialized clone'; exit 1; }
tracked="$(git-spice ls --json | python3 -c '
import json, sys
for line in sys.stdin:
    b = json.loads(line)
    if b.get("down"):
        print(b["name"] + "<-" + b["down"]["name"])
')"
[ "$tracked" = "$(printf '%s\n' 'feat/a<-main' 'feat/b<-feat/a')" ] || { echo "FAIL reinit: tracked branches changed: $tracked"; exit 1; }
[ "$(git config --local --get spice.experiment.merge)" = true ] || { echo 'FAIL config: spice.experiment.merge'; exit 1; }
[ "$(git config --local --get spice.merge.method)" = squash ] || { echo 'FAIL config: spice.merge.method'; exit 1; }
echo 'PASS reinit: re-running the 3 lines exits 0 and keeps feat/a<-main and feat/b<-feat/a; spice.experiment.merge=true, spice.merge.method=squash'

git init -q -b main "$work/offline"
cd "$work/offline"
git config user.name scratch
git config user.email scratch@example.invalid
git commit -q --allow-empty -m init
git remote add origin https://unreachable.invalid/repo.git
git-spice --no-prompt repo init --trunk main --remote origin > /dev/null 2>&1 || { echo 'FAIL offline: repo init failed with an unreachable origin'; exit 1; }
echo 'PASS offline: repo init exits 0 with an unreachable origin URL'
EOF
chmod +x "${TMPDIR:-/tmp}/df-gpk-check/check-git-spice-block.sh"
```

コンテナにgitのglobalなidentityが無いこともあるので、作業用リポジトリにはローカルの`user.name`と`user.email`を設定する。作業用リポジトリは終了時に消える。

- [x] **手順4: 確認スクリプトが失敗することを確かめる**

タスクの作業ディレクトリのリポジトリの根で実行する。

```bash
"${TMPDIR:-/tmp}/df-gpk-check/check-git-spice-block.sh" .devcontainer/postCreateCommand.sh; echo "rc=$?"
```

期待する結果（このplanを書くときに観察した出力）:

```text
FAIL block: git-spice block differs from the expected block
2,4d1
< git-spice --no-prompt repo init --trunk main --remote origin
< git config --local spice.experiment.merge true
< git config --local spice.merge.method squash
rc=1
```

- [x] **手順5: 3行を挿入する**

`.devcontainer/postCreateCommand.sh`で、次の文字列を

```bash
echo 'Setting up git-spice...'
# Stop git-spice from adding a stack navigation comment to pull requests.
```

次のように置き換える。

```bash
echo 'Setting up git-spice...'
git-spice --no-prompt repo init --trunk main --remote origin
git config --local spice.experiment.merge true
git config --local spice.merge.method squash
# Stop git-spice from adding a stack navigation comment to pull requests.
```

コメント、空行、インデント、`--reset`、`||`のfallbackは足さない。ほかの行には触れない。

- [x] **手順6: 確認スクリプトと静的な確認が通ることを確かめる**

```bash
"${TMPDIR:-/tmp}/df-gpk-check/check-git-spice-block.sh" .devcontainer/postCreateCommand.sh; echo "rc=$?"
bash -n .devcontainer/postCreateCommand.sh; echo "bash-n rc=$?"
sed -n 2p .devcontainer/postCreateCommand.sh
grep -n -E '^(git-spice|git config --local spice\.)' .devcontainer/postCreateCommand.sh
grep -c -E '^(git-spice --no-prompt repo init|git config --local spice\.(experiment\.merge|merge\.method)).*\|\|' .devcontainer/postCreateCommand.sh
git diff --numstat chore/disable-git-spice-navigation-comment
git diff chore/disable-git-spice-navigation-comment -- .devcontainer/postCreateCommand.sh
```

期待する結果:

```text
PASS block: git-spice block matches exactly
PASS order: repo init (line 18) comes before every git config --local spice.* line
PASS reinit: re-running the 3 lines exits 0 and keeps feat/a<-main and feat/b<-feat/a; spice.experiment.merge=true, spice.merge.method=squash
PASS offline: repo init exits 0 with an unreachable origin URL
rc=0
bash-n rc=0
set -eu
18:git-spice --no-prompt repo init --trunk main --remote origin
19:git config --local spice.experiment.merge true
20:git config --local spice.merge.method squash
23:git config --local spice.submit.navigationComment false
0
3	0	.devcontainer/postCreateCommand.sh
```

続くdiffは、`@@ -17,6 +17,9 @@`のhunkの中で、`+`の行がちょうど3つ、`-`の行が無い。`grep -c`は`0`を出してexit 1になる。これはfallbackが見つからなかったという意味で、期待どおり。

出力が1つでも違うときは、手順5の編集を直してこの手順をやり直す。通すために確認スクリプトを変えない。

- [x] **手順7: 確認の結果を記録する**

手順6の出力を、タスクのimplementation summaryのVerificationに写す。publishステージはそれを元にPRのTestingセクションを書く（REQ-010）。次も記録する。
- 手順2でどちらのbranch createのコマンドを使ったか
- 確かめていない項目: 実際のDev Containerのrebuild、shellcheck（手元に無く、このスクリプトを試すCIジョブも無い）
- 受け入れたリスク（REQ-011）: `set -eu`なので、クローンにローカルの`main`ブランチが無いと（例: 別のブランチのsingle-branch clone）、postCreateは`repo init`で止まり、Dev Container CLIのインストールが実行されない

- [x] **手順8: git-spiceでコミットする**

スクリプトだけをステージする。untrackedの`docs/`の成果物は、このコミットには含めない（Publish handoff P0で別にコミットする）。

```bash
git add .devcontainer/postCreateCommand.sh
git status --short
```

期待する結果: ステージされているのは`M  .devcontainer/postCreateCommand.sh`だけ。untrackedの`?? docs/...`の行が出てもよい。それはステージしないまま残す。

コミットの前に、メッセージ全文の日本語訳をタスクの結果に書く。リポジトリのskillは、コミット前に日本語訳を示すことを求めている。訳はタスクの結果に書き、コミットには含めない。

```text
chore: postCreateCommand.shでgit-spiceを初期化し、squash mergeを有効にする

新しいDev Containerごとに、git-spiceがすぐ使えるクローンを用意する。trunkをmain、remoteをoriginとしてリポジトリを初期化し、git-spiceのmergeコマンドを有効にしてsquash mergeを使うようにする。これはこのリポジトリのPRのマージ方法に合わせたもの。--resetを渡さないので、初期化済みのクローンで再実行しても、追跡中のブランチはすべて保たれる。
```

それからコミットする。`-m`の1つが1段落になる。

```bash
git-spice commit create \
  -m 'chore: initialize git-spice and enable squash merge in postCreateCommand.sh' \
  -m 'Every new Dev Container now gets a clone that git-spice is ready to use: the repository is initialized with trunk main and remote origin, and git-spice'"'"'s merge command is enabled and set to squash-merge, which matches how this repository merges pull requests. Re-running the setup on an initialized clone keeps every tracked branch, because --reset is not passed.'
```

確かめる。

```bash
git log --format='%s%n%n%b' -1
git rev-list --count chore/disable-git-spice-navigation-comment..HEAD
git diff --stat chore/disable-git-spice-navigation-comment..HEAD
git rev-parse chore/disable-git-spice-navigation-comment
git-spice ls
git status --short -- .devcontainer/
```

期待する結果:
- subjectとbodyが上のとおり
- `1`
- ` .devcontainer/postCreateCommand.sh | 3 +++`と`1 file changed, 3 insertions(+)`
- `eb88300a7a03bf4d2c045b250c57a84dc045cbd2`
- 新しいブランチが#94のブランチの上にある
- `.devcontainer/`について何も出ない

pushしない。pushは下のpublishステージが行う。

### Publish handoff（ライフサイクルの作業。タスクではない）

この節は、reviewとfinalizeの後にworkflowのpublishステージ（`push=true`、`open_pr=true`）が使う。実装タスクではないので、beadに分解しない。REQ-006（PRの部分）、REQ-007、REQ-008、REQ-009を、正確な手順にしたもの。どの手順も、`chore/init-git-spice-in-post-create`をcheckoutした作業ディレクトリで実行する。

**認証とネットワーク（REQ-009、City rule 4）。** tokenはそのコマンド1つだけに渡す。ネットワークを使う`git`・`git-spice`・読み取りだけの`gh`のコマンドには、すべて前に`net-retry`を付ける。

```bash
GITHUB_TOKEN="$(gh auth token)" "$GC_CITY/assets/bin/net-retry" git-spice <subcommand> ...
```

`GITHUB_TOKEN`をexportしない。ファイルやgit configに書かない。`git-spice auth login`を実行しない。`--reviewer`、`--assign`、`--draft`、`--force`を渡さない。

**pushの前のゲート（REQ-007）。** 2つのdry-runを実行し、出力を読む。

```bash
GITHUB_TOKEN="$(gh auth token)" "$GC_CITY/assets/bin/net-retry" git-spice branch submit --dry-run --no-prompt --nav-comment=false
GITHUB_TOKEN="$(gh auth token)" "$GC_CITY/assets/bin/net-retry" git-spice downstack submit --dry-run --update-only --nav-comment=false --no-prompt
```

次のゲートのどれかに当たったら止める。それ以上pushせず、mayorへ報告し、回避策を試さない（AC-9）。ここで止まったときは、PRを作らずに終わる。

| ゲート | 確認すること | 通る条件 |
|--------|--------------|----------|
| G1 | dry-runが`chore/disable-git-spice-navigation-comment`をpushしようとするなら、`git diff main...chore/disable-git-spice-navigation-comment \| git patch-id --stable`と`git diff main...origin/chore/disable-git-spice-navigation-comment \| git patch-id --stable`を比べる（先に`net-retry`付きでoriginをfetchする） | 2つのpatch-idが等しい。現時点では両方のheadが`eb88300a7a03bf4d2c045b250c57a84dc045cbd2`なので、#94のブランチのpushは起きない見込み。 |
| G2 | #94のbase | #94のbaseを`main`から変える行が、どのdry-runにも無い。 |
| G3 | レビュアー | レビュアーやassigneeを足す行が、どのdry-runにも無い。 |
| G4 | restack | restackのconflictが出ていない。conflictは解決しない。 |
| G5 | #94との結び付き（リスクR-2） | downstackのdry-runが、`chore/disable-git-spice-navigation-comment`について#94を更新し（`#94`が出る）、そのブランチに新しいPRを作ろうとしない。 |

**P0: 文書をコミットする（REQ-006）。** 次の3つを、スクリプトとは別の`docs:`コミットで、`git-spice commit create`を使ってこのブランチに足す（Decision Log D-7）。

- `docs/design/specs/devcontainer-git-spice-repo-init/requirements.md`
- `docs/design/specs/devcontainer-git-spice-repo-init/design-candidate.md`
- `docs/design/plans/active/devcontainer-git-spice-repo-init.md`

**P1: 新しいPRを作る（REQ-006、REQ-008の手順1）。** `--update-only`はPRを作らないので、これを先に行う。

```bash
GITHUB_TOKEN="$(gh auth token)" "$GC_CITY/assets/bin/net-retry" git-spice branch submit --no-prompt --nav-comment=false --no-draft \
  --title 'chore: initialize git-spice and enable squash merge in postCreateCommand.sh' \
  --body "$(cat <pr-body-file>)"
```

`<pr-body-file>`は、下の本文をリポジトリの外に書いたファイル。使う前に、Task 1手順7で記録した結果と照らし合わせる。観察した結果が本文の行と違うときは、観察した結果を書く。PRのbaseは`chore/disable-git-spice-navigation-comment`でなければならない。PRの本文は英語で書く（日本語の文字を含めない）。

```markdown
## Changes

- `.devcontainer/postCreateCommand.sh` runs `git-spice --no-prompt repo init --trunk main --remote origin` at the start of its git-spice block, so every new container gets a clone that git-spice already tracks with trunk `main` and remote `origin`. `--reset` is not passed, so re-running it on an initialized clone keeps every tracked branch, and `--no-prompt` keeps container creation non-interactive.
- `git config --local spice.experiment.merge true` enables git-spice's experimental merge command.
- `git config --local spice.merge.method squash` makes that command squash-merge, which matches how this repository merges pull requests.

## Testing

- `bash -n .devcontainer/postCreateCommand.sh` passes.
- `git diff` against `chore/disable-git-spice-navigation-comment` shows 3 insertions and no deletions in this file, and `grep -n` shows the `repo init` line (18) before every `git config --local spice.*` line (19, 20, 23).
- In a scratch repository with a local `main` and an `origin` remote: after `repo init` and two tracked branches (`feat/a` on `main`, `feat/b` on `feat/a`), running the 3 lines again exits 0, `git-spice ls` still shows both branches with their parents, and `spice.experiment.merge` and `spice.merge.method` read `true` and `squash`.
- In a scratch repository whose `origin` points at an unreachable URL, `repo init` exits 0, so it needs no network.
- Not verified: an actual Dev Container rebuild, and shellcheck (not installed locally, and no CI job covers this script).
- Note: the script keeps `set -eu` with no fallback, so postCreate now stops at `repo init` when the clone has no local `main` branch (for example, a single-branch clone of another branch), and the Dev Container CLI install does not run.

## Related Documents

- ✅ Plan: docs/design/plans/active/devcontainer-git-spice-repo-init.md
- Spec: docs/design/specs/devcontainer-git-spice-repo-init/requirements.md
```

P1の後、`"$GC_CITY/assets/bin/net-retry" gh pr view chore/init-git-spice-in-post-create --json number,state,isDraft,baseRefName,title,reviewRequests`で確かめる。期待する結果:
- `OPEN`
- `isDraft:false`
- `baseRefName`が`chore/disable-git-spice-navigation-comment`
- タイトルが上のとおり
- review requestが無い

タイトルと本文に日本語の文字が無いことも、読んで確かめる。

**P2: 1つのnative stackとしてdownstack submitする（REQ-008の手順2）。** 新しいブランチで実行する。

```bash
GITHUB_TOKEN="$(gh auth token)" "$GC_CITY/assets/bin/net-retry" git-spice downstack submit --update-only --nav-comment=false --no-prompt
```

その後で確かめる。
- `gh pr view 94 --json baseRefName,headRefOid`が、base `main`、head `eb88300a7a03bf4d2c045b250c57a84dc045cbd2`のまま（G1でpushを認めたときは、同じpatch-id）
- `git-spice ls`に両方のPR番号が出る
- GitHubで、#94と新しいPRが1つのnative stackとして表示される
- どちらのPRにもnavigation commentが無い

1つのスタックにならないときは、止めてmayorへ報告する。P1で作ったPRは、openのまま変えずに残す（AC-9）。どちらのPRもマージしない。

### ライフサイクルとの対応

| ライフサイクルのステップ | このplanに対して行うこと |
|--------------------------|--------------------------|
| plan-review | このplanをrequirementsと照らしてレビューする。 |
| decompose | Task 1から実装beadをちょうど1つ作る。「Publish handoff」とこの表はタスクではない。 |
| implement | `superpowers-development-item`でTask 1を、コミットまで実行する。 |
| review | `chore/init-git-spice-in-post-create`の`chore:`コミットをレビューする。 |
| finalize | implementation summaryとfinal reportを書く。 |
| publish | Publish handoffを実行する。P0、ゲートG1-G5、P1、P2の順。 |

## Non-Goals

- `repo init`の失敗を許すようにスクリプトを変えること（`||`のfallbackやブランチの有無の確認。REQ-011。人間が行をそのまま指定している）。
- コメント、空行、3行以外の行を足すこと。
- PR #94の内容、コミット、タイトル、本文、baseを変えること。
- dev-workflow-sharedでの同じ変更（#28の上のPR）。別のrigの別のbead。
- CIの変更、shellcheckの導入、`.devcontainer/postCreateCommand.sh`のテストのコミット。Task 1の確認スクリプトは作業用のファイルで、コミットしない。
- `main`の上のほかのスタック（`ci/remove-pr-language-check`、`docs/openpencil-feature-df-d38if-2`、`feat/openpencil-feature`）。
- リポジトリのマージ手順を変えること。`git-spice-workflow` skillは引き続き`gh pr merge --squash`でマージする。
- どちらかのPRのマージ、PRのdraft化、レビュアーの追加。
- `docs/design/`の下の、要件・設計の候補・計画の3つ以外のworkflowの成果物を、PRのブランチにコミットすること。

## Verification

完了条件（受け入れ基準）。PRを作る前の判定は`git-spice-workflow` skillに従う。mainへのマージはこのplanの範囲外なので、マージ後に判定する項目は無い。

| 確認 | コマンド（`chore/init-git-spice-in-post-create`のリポジトリの根で） | 期待する結果 | 要件 |
|------|----------------------------------------------------------------------|--------------|------|
| ブロック・順序・再初期化・オフライン | `"${TMPDIR:-/tmp}/df-gpk-check/check-git-spice-block.sh" .devcontainer/postCreateCommand.sh` | `PASS`が4行、exit 0（編集前は`FAIL block`、exit 1） | REQ-001、REQ-002、REQ-003、REQ-010 |
| 構文 | `bash -n .devcontainer/postCreateCommand.sh` | exit 0 | REQ-010 |
| スクリプトの変更は3行だけで、ほかは文書3つだけ | `git diff --numstat chore/disable-git-spice-navigation-comment...HEAD` | `3	0	.devcontainer/postCreateCommand.sh`と、`docs/design/`の下の文書3つだけ | REQ-004 |
| `set -eu`が残り、fallbackが無い | `sed -n 2p .devcontainer/postCreateCommand.sh`、Task 1手順6の`grep -c ... \|\|` | `set -eu`、`0` | REQ-011 |
| ブランチと親 | `git-spice ls`、`git log --format=%s chore/disable-git-spice-navigation-comment..chore/init-git-spice-in-post-create` | 新しいブランチが#94のブランチの上。`chore:`コミットが1つと、文書の`docs:`コミットだけ | REQ-005、REQ-006 |
| コミットの文章 | `git log --format='%s%n%n%b' chore/disable-git-spice-navigation-comment..chore/init-git-spice-in-post-create` | `chore:`コミットはTask 1手順8のsubjectとbody。どのコミットも英語だけ | REQ-006 |
| #94に触れていない | ゲートG1 | patch-idが等しい（headのSHAは、restackで変わってよい） | REQ-004、REQ-007 |
| PRの状態 | `gh pr view chore/init-git-spice-in-post-create --json state,isDraft,baseRefName,title,reviewRequests` | `OPEN`、draftでない、baseは#94のブランチ、レビュアーなし | REQ-006、REQ-009 |
| 1つのnative stack | P2の後: `gh pr view 94 --json baseRefName`、`git-spice ls`、GitHubのPRページ | #94のbaseは`main`、両方のPR番号が出る、1つのスタック、navigation commentなし | REQ-008 |
| tokenを保存していない | `git config --show-origin --get-regexp 'token\|GITHUB_TOKEN'`、新しいshellで`env \| grep -c GITHUB_TOKEN` | 何も見つからない、`0` | REQ-009 |
| 確かめていない項目 | （PRのTestingセクションで報告） | Dev Containerのrebuildとshellcheckを、確かめていない項目として挙げている | REQ-010 |

### リスクと、記録しておく曖昧な点

- R-1: ローカルの`main`が無いクローンでは、postCreateが失敗する（`not a branch: main`、exit 1、`set -eu`）。受け入れたリスクで（REQ-011）、PRに書く。
- R-2: git-spiceは、`chore/disable-git-spice-navigation-comment`に#94の番号をまだ表示しない。git-spice 0.33.0はsubmitのときにheadブランチからopenのPRを見つけるはずだが、dry-runはpublishステージの作業なので、ここでは確かめていない。それ以外の結果になれば、ゲートG5で止まり、mayorへ報告する。
- R-3: `spice.experiment.merge`はgit-spiceの実験的なコマンドを有効にする。git-spiceの今後の版で動作が変わるかもしれない。
- 曖昧な点A-1: REQ-005は、ブランチを「#94のブランチをcheckoutした状態で」作ると書いている。worktreeの配置のせいでそのcheckoutができないときは、Task 1手順2で`--target chore/disable-git-spice-navigation-comment`を使ってよい。記録される親は同じ。どちらを使ったかをタスクの結果に書く。
- 曖昧な点A-2（解決済み）: `plans-maintenance`ルールはPR本文にPlan行を求めるが、作成時点では、このplanファイルをPRにコミットしない予定だった。文書もPRに含めると決めたので（Decision Log D-7）、Related DocumentsにPlan行とSpec行を書く。
- 人間に残す質問は無い。

## Decision Log

- D-1: 3行は`echo 'Setting up git-spice...'`の直後に、1つのまとまりとして置く（設計のApproach A）。理由: diffが純粋な3行の挿入になり、#94のコメントがそのすぐ下の自分の設定を説明したまま残る。また、`repo init`がすべてのconfigの行より前に来る。決めたのは設計の承認lane `df-ej7`。このplanはそれに従う。
- D-2: 実装タスクはTask 1の1つにする。理由: ソースの変更は1ファイルの3行だけで、ブランチの作成、確認、コミットは切り離せない1つの作業単位。push、PR作成、downstack submitは、このformulaのpublishステージの作業なので`### Task`にせず、「Publish handoff」に書く（plan stepの指示の「ライフサイクルのステップを`### Task`にしない」に従う）。
- D-3: 失敗してから通るテストは、リポジトリの外の使い捨ての確認スクリプトにする。理由: このスクリプトのテストの置き場所がリポジトリに無く、テストのコミットはrequirementsの範囲外（Out Of Scope）。スクリプトは実物から3行を読み出して実行するので、コミットする文面そのものを試せる。
- D-4: 確認スクリプトの作業用リポジトリには、ローカルの`user.name`と`user.email`を設定する。理由: このplanを書くとき、gitのglobalなidentityが無い環境で`git commit`がexit 128で失敗した。
- D-5（D-7で置き換え）: P1のPR本文はChangesとTestingだけにし、Related DocumentsのPlan行を入れない。理由: 作成時点では、このplanファイルをPRにコミットしない予定で、Plan行がリンク先の無い参照になるため。
- D-6: このplanの作成時に、ユーザーへドラフトを示して同意を得る手順（`plans-maintenance`ルールの手順3）は行わない。理由: headlessのworkflowのlaneで、このplanの承認は次のplan-reviewステージが行う。
- D-7: 要件・設計の候補・計画の3つの文書も、このPRに含める。PR本文のRelated Documentsに、このplan（✅付き）とrequirementsのパスを書く。理由: Gas Cityのbuildの流れは、この3つをPRに入れる決まりで、先にマージしたPR #103（`docs/design/plans/active/release-workflow-app-token.md`のD-9）と扱いを揃えるため。スクリプトの変更とは目的が違うので、別の`docs:`コミットに分ける。
- D-8: requirementsとdesign-candidateは日本語で書く。理由: PR #100のレビューでのユーザーの指示（2026-12-30）。PR #103の同じ文書も日本語で書かれている。
