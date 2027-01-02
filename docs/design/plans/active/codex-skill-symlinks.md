---
schema: gc.build.plan.v1
workflow:
  id: df-ysr6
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
    - path: docs/design/specs/codex-skill-symlinks/requirements.md
      hash: sha256:7dae26807335a18957d85df6646ba1c1d8b0f9b3a7f3513bc51b5a68b8720ef8
      ids: [REQ-001, REQ-002, REQ-003, REQ-004, REQ-005, REQ-006, REQ-007, REQ-008]
    - path: docs/design/specs/codex-skill-symlinks/design.md
      hash: sha256:e6b3084b04f32580ff74d7645353d8129fbda10c0123f123c809ba0fef3e2d75
    - path: .claude/skills/tech-debt-tracker/SKILL.md
      hash: sha256:6729ca7570fb2cc1c58fd4474a5f540871ca87a7585daaf69368d4c46280154a
    - path: .claude/skills/doc-gardening/SKILL.md
      hash: sha256:c0d9139c5e15b5e0fb3c981afd4f54fd2da45949291ea5c024c9a41a4a6f01ac
    - path: .github/pull_request_template.md
      hash: sha256:713fd0e0fa244a5947c901e93a5945f3dd285e7497aace874c3e1ec0f8b026a2
    - path: beads/df-1cvs
      hash: bead:df-1cvs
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
---

# Codexから参照できるべきプロジェクトのスキルを`.agents/skills/`へのsymlinkでそろえる 実装plan

Spec: docs/design/specs/codex-skill-symlinks/requirements.md

> **For agentic workers:** このplanは、Gas Cityの実装bead（`### Task N`ごとに1つのbead）を通して実行する。Taskは1つだけである。ステップの進み具合はチェックボックス（`- [ ]`）で追跡する。Taskはfeatureブランチへのローカルのコミットで終わる。push、PRの作成、PRの本文は、workflowのpublishのステップが行う。

**Goal:** `.agents/skills/`に、`tech-debt-tracker`と`doc-gardening`を指す相対のsymlinkを2つ足し、Codexから`git-spice-workflow`と同じ形で2つのスキルを使えるようにする。

**Architecture:** 新しいファイルは2つのsymlink（gitのmode `120000`）だけ。`.agents/skills/<name>`から`../../.claude/skills/<name>`を指し、スキルの本体は`.claude/skills/`の1か所のままにする。`.claude/`の下、`.gitignore`、`src/`、`test/`、既存の`.agents/skills/git-spice-workflow`は変えない。

**Tech Stack:** git（symlinkのmode `120000`）、`ln -s`、`readlink`、`codex-cli`（`codex debug prompt-input`、ログインなしで動く）、git-spice、`.lefthook/pre-commit/`のスクリプト。

- planの作成: 2027-01-02、planステップdf-fs5c（workflow root df-ysr6）、iteration 1、attempt 1。
- 入力: 要件`docs/design/specs/codex-skill-symlinks/requirements.md`（承認済み）と設計`docs/design/specs/codex-skill-symlinks/design.md`（承認済み、案A）。入力のwork bead`df-1cvs`。
- このplanを書いた時点のHEAD: `e7c7837ae6a7e5179cc3f5917d6a5abfbc766f1d`（`main`）。

## Summary

作業を再開するときの現在地（2027-01-02）: planを書いた段階で、実装はまだしていない。Task 1を行えばよい。

頼み（`df-1cvs`に引用された人間のメールの項目3）は、CodexでBMADとBMAD TEAを使って設計とレビューをする前提で、Codexから参照できないとおかしいプロジェクトのスキルを割り出し、`git-spice-workflow`と同じく`.agents/skills/`から`.claude/skills/`へのsymlinkでそろえることである。割り出しは要件の「割り出しの基準と判定」で済んでいて、足すのは`tech-debt-tracker`と`doc-gardening`の2つ、`plan-completion`は`SKILL.md`が無いので足さない（REQ-005、REQ-006）。

| ファイル | 変更 | Task |
|------|------|------|
| `.agents/skills/tech-debt-tracker` | 新規。`../../.claude/skills/tech-debt-tracker`を指す相対のsymlink（mode `120000`、blob `e2b3b70754762ae6b64bae440df9d07cd43c9bfc`） | Task 1 |
| `.agents/skills/doc-gardening` | 新規。`../../.claude/skills/doc-gardening`を指す相対のsymlink（mode `120000`、blob `0bbdeae55d5c8b301441e23f77094a4d2d2f5935`） | Task 1 |

blobの値は、symlinkの中身（末尾の改行なしの相対の道）を`printf '%s' '../../.claude/skills/<name>' | git hash-object --stdin`で計算したもの。既存の`git-spice-workflow`のblob `7f812bb1b4182bea6c8c94d26cb153e004886021`も同じ計算で一致することを確かめた。

ブランチは1つ（`docs/codex-skill-symlinks`）、PRは1つ（タイトル`docs: expose the tech-debt and doc-gardening skills to codex`）。コミットとPRの文章は英語（`git-spice-workflow` skill）。ブランチの土台については「Decision Log」を見る。

ライフサイクルについての注記（Taskではない）: requirements、plan、plan-review、decompose、implement、summarize-implementation、review、finalize、publishは、`superpowers-build` formula自身が実行する。PRを開くのはpublishのステップで、その本文に書くことは「Proposed Implementation」の「PRの本文に書くこと」にまとめた。要件・設計・このplanの3つの文書は、publishのステップがPRに入れる。

### Traceability

| 要件 | 実装する場所 | 検証する方法 |
|------|------|------|
| REQ-001 `tech-debt-tracker`のsymlink | Task 1 Step 3 | Task 1 Step 4（確認1・2） |
| REQ-002 `doc-gardening`のsymlink | Task 1 Step 3 | Task 1 Step 4（確認1・2） |
| REQ-003 `SKILL.md`が読め、Codexが3つを読み込む | Task 1 Step 3 | Task 1 Step 2（変更の前）、Step 4（確認3・4） |
| REQ-004 変えないもの | Task 1 Step 3（触らない） | Task 1 Step 4（確認5・6） |
| REQ-005 足すのは2つだけ | Task 1 Step 3 | Task 1 Step 4（確認1・7） |
| REQ-006 割り出しの基準と判定を文書に残す | 要件の「割り出しの基準と判定」、設計の「Approaches」（既に書かれている）。Taskでは`.claude/`に書かない | Task 1 Step 4（確認6）、reviewで2つの文書を読む |
| REQ-007 実行できる確認とその結果 | Task 1 Step 2・4・5 | Step 4・5の出力をimplementation summaryに残し、publishがPRの`Testing`に書く |
| REQ-008 1つのPRと本文の構成 | Task 1 Step 1・6、「PRの本文に書くこと」 | Task 1 Step 6（コミットの形）、publishの後のPR |

### Coverage

| ID | Status |
| --- | --- |
| REQ-001 | covered |
| REQ-002 | covered |
| REQ-003 | covered |
| REQ-004 | covered |
| REQ-005 | covered |
| REQ-006 | covered |
| REQ-007 | covered |
| REQ-008 | covered |

## Current System

`main`（`e7c7837`）の`.agents/`の下は、次の1つだけである。`.agents`と`.agents/skills`はふつうのディレクトリ。

```text
$ git ls-files -s .agents
120000 7f812bb1b4182bea6c8c94d26cb153e004886021 0	.agents/skills/git-spice-workflow
$ readlink .agents/skills/git-spice-workflow
../../.claude/skills/git-spice-workflow
```

`.claude/skills/`には`doc-gardening/`・`git-spice-workflow/`・`plan-completion/`・`tech-debt-tracker/`の4つのディレクトリがある。`plan-completion/`には`SKILL.md`が無く、`scripts/lib/markdown.jq`だけがある。`tech-debt-tracker`と`doc-gardening`は`.claude/shared-files.json`の`copy`に入った共通ファイルで、このリポジトリでは直さない。

planを書くときに確かめたこと（2027-01-02）:

- `codex --version`は`codex-cli 0.167.0`。リポジトリの直下で`codex debug prompt-input x`を実行すると、出力はJSONで、スキルの一覧は1つの文字列の中にある。`### Skill roots`に`` `r2` = `/Users/p-man_brown/.local/share/my-city/rigs/devcontainer-features/.agents/skills` ``があり、このリポジトリのスキルとして出るのは`(file: r2/git-spice-workflow/SKILL.md)`だけだった。別名（`r2`）とrootの道は、環境やworktreeで変わりうる。
- lefthookは、このコンテナに入っていない（`command -v lefthook`が何も返さない）。リポジトリには`.lefthook/pre-commit/`の3つのスクリプト（`check-docs.sh`・`check-links.sh`・`check-plan-completion.sh`）と`lib/index.sh`があるが、`lefthook.yml`は無く、`.git/hooks/`にもサンプル以外のhookが無い。そのため、`git commit`でpre-commitは動かない。Task 1 Step 5では、3つのスクリプトを直接実行して確かめる（Decision Log）。
- `git-spice ls --all`には、`main`の上の互いに別の未マージのブランチが3つある: `automated-documentation-update-43143161106`（#80、needs restack）、`build/claude-mem-for-codex`（PRなし、worktree `worktrees/df-i15y`）、`docs/tech-debt-install-curl-retry`（#107）。どれもこの変更と関係ない。
- 作業ツリーの`main`には、このbuildの文書を含む未追跡の`docs/design/`のファイルがある（`docs/design/plans/active/claude-mem-for-codex.md`、`docs/design/specs/bmad-feature-v7/`、`docs/design/specs/claude-mem-for-codex/`、`docs/design/specs/codex-skill-symlinks/`）。Task 1はこれらをコミットに入れない。

## Proposed Implementation

### Task 1: `tech-debt-tracker`と`doc-gardening`のsymlinkを足し、確かめてコミットする

**Files:**
- Create: `.agents/skills/tech-debt-tracker`（symlink → `../../.claude/skills/tech-debt-tracker`）
- Create: `.agents/skills/doc-gardening`（symlink → `../../.claude/skills/doc-gardening`）
- Test: このTaskに自動のテストのファイルは足さない。確かめはStep 2・4・5のコマンドで行う（変更はsymlink 2つだけで、`test/`を変えないことが要件（REQ-004）のため）。

- [ ] **Step 1: 作業用のブランチを用意する**

workflowがすでに作業用のブランチやworktreeを用意しているなら、そのブランチを使い、新しく作らない。用意されていないときだけ、次でブランチを作る。

```bash
$GC_CITY/assets/bin/net-retry git-spice repo sync
git-spice ls --all
git-spice branch create docs/codex-skill-symlinks --no-commit --target main
```

ブランチの土台（`main`か、未マージのほかのブランチか）はDecision Logの2027-01-02の項に従う。土台にしたブランチを、以後`BASE`と呼ぶ（`main`から切ったなら`BASE=main`）。土台を`git-spice`に聞くときは`git-spice branch info`（または`git-spice ls`の表示）を見る。

```bash
BASE=main   # 別のブランチに積んだなら、そのブランチ名にする
git merge-base --is-ancestor "$BASE" HEAD && echo base-ok
```

Expected: `base-ok`。作業ツリーで`git status --short`を見て、既存の未追跡の`docs/design/`のファイルのほかに変更が無いこと。

- [ ] **Step 2: 変更の前のCodexのスキルを記録する（REQ-003、REQ-007の4）**

リポジトリ（worktreeならそのworktree）の直下で実行する。

```bash
codex --version
prompt_out=$(timeout 120 codex debug prompt-input x 2>&1); echo "exit=$?"
printf '%s' "$prompt_out" | grep -oE '`r[0-9]+` = `[^`]*/\.agents/skills`'
printf '%s' "$prompt_out" | grep -oE '\(file: r[0-9]+/(git-spice-workflow|tech-debt-tracker|doc-gardening)/SKILL\.md\)'
```

Expected: `exit=0`。1つ目の`grep`は、このリポジトリ（またはworktree）の`.agents/skills`を指す行を1つ返す（例: `` `r2` = `/…/devcontainer-features/.agents/skills` ``）。2つ目の`grep`は`(file: r2/git-spice-workflow/SKILL.md)`だけを返す（`r2`は1つ目の別名と同じ）。

`codex`のコマンドが無い、または0以外で終わる場合は、そのことと出力の要点をimplementation summaryに書き、Step 3に進む（REQ-007の4）。

- [ ] **Step 3: 2つのsymlinkを作る（REQ-001、REQ-002、REQ-005）**

`.agents/skills/`のディレクトリの中で、相対の道で作る。絶対の道、ディレクトリのコピー、`.agents/skills`そのもののsymlinkにはしない。`plan-completion`と`bmad-`で始まる名前のsymlinkは作らない。

```bash
(cd .agents/skills && ln -s ../../.claude/skills/tech-debt-tracker tech-debt-tracker && ln -s ../../.claude/skills/doc-gardening doc-gardening)
git add .agents/skills/tech-debt-tracker .agents/skills/doc-gardening
```

- [ ] **Step 4: 確かめる（REQ-007の1〜5）**

```bash
# 確認1: 3つの項目がmode 120000で、git-spice-workflowのblobは同じ（index、つまりコミットするもの）
git ls-files -s .agents/skills

# 確認2: 2つのsymlinkの中身
readlink .agents/skills/tech-debt-tracker
readlink .agents/skills/doc-gardening

# 確認3: symlinkを通してSKILL.mdが読める
test -f .agents/skills/tech-debt-tracker/SKILL.md && test -f .agents/skills/doc-gardening/SKILL.md && echo skill-md-ok

# 確認4: Codexがこのリポジトリのスキルとして3つを読み込む
prompt_out=$(timeout 120 codex debug prompt-input x 2>&1); echo "exit=$?"
printf '%s' "$prompt_out" | grep -oE '`r[0-9]+` = `[^`]*/\.agents/skills`'
printf '%s' "$prompt_out" | grep -oE '\(file: r[0-9]+/(git-spice-workflow|tech-debt-tracker|doc-gardening)/SKILL\.md\)'

# 確認5: 変えないもの（.agents/skills/git-spice-workflow、.claude、.gitignore、src、test）と、.agentsがディレクトリのままであること
git diff --cached "$BASE" -- .agents/skills/git-spice-workflow .claude .gitignore src test
test ! -L .agents && test ! -L .agents/skills && echo dirs-ok

# 確認6: コミットに入る変更の一覧
git diff --cached --stat "$BASE"
git status --short

# 確認7: 足した項目の名前
git ls-files .agents/skills
```

Expected:
- 確認1: ちょうど次の3行（並びはこのとおり）。
  ```text
  120000 0bbdeae55d5c8b301441e23f77094a4d2d2f5935 0	.agents/skills/doc-gardening
  120000 7f812bb1b4182bea6c8c94d26cb153e004886021 0	.agents/skills/git-spice-workflow
  120000 e2b3b70754762ae6b64bae440df9d07cd43c9bfc 0	.agents/skills/tech-debt-tracker
  ```
- 確認2: `../../.claude/skills/tech-debt-tracker`と`../../.claude/skills/doc-gardening`。
- 確認3: `skill-md-ok`。
- 確認4: `exit=0`。1つ目の`grep`はこのリポジトリ（またはworktree）の`.agents/skills`を指す行を1つ返す。2つ目の`grep`は、その別名で`git-spice-workflow/SKILL.md`・`tech-debt-tracker/SKILL.md`・`doc-gardening/SKILL.md`の3つを返す（並びは問わない）。3つのうち1つでも欠けたら、Step 3の道とStep 2の出力を見直す。`codex`が無い・動かないなら、そう記録する。
- 確認5: `git diff`は何も出さない。`dirs-ok`。
- 確認6: `--stat`に出るのは`.agents/skills/doc-gardening`と`.agents/skills/tech-debt-tracker`の2つ（各`1 +`）だけ。`git status --short`の`A`は同じ2つだけで、ほかは既存の未追跡の`docs/design/`のファイル（`??`）だけ。
- 確認7: `doc-gardening`・`git-spice-workflow`・`tech-debt-tracker`の3つだけ。`plan-completion`も、`bmad-`で始まる項目も無い。

各確認のコマンドと出力の要点を、Step 2の結果と合わせてimplementation summaryに残す。publishのステップがPRの`Testing`に書く。

- [ ] **Step 5: pre-commitのスクリプトを確かめる（REQ-007の6）**

このコンテナにはlefthookが無く、`lefthook.yml`も無いので、`git commit`でpre-commitは動かない（Current System）。stageした状態で、`.lefthook/pre-commit/`の3つのスクリプトを直接実行する。

```bash
command -v lefthook || echo no-lefthook
bash .lefthook/pre-commit/check-docs.sh; echo "check-docs exit=$?"
bash .lefthook/pre-commit/check-links.sh; echo "check-links exit=$?"
bash .lefthook/pre-commit/check-plan-completion.sh; echo "check-plan-completion exit=$?"
```

Expected: 3つとも`exit=0`。lefthookが入っている環境なら、代わりに`lefthook run pre-commit`を実行してよい。

どれかが0以外で終わったら、出力を読む。原因がこのTaskの2つのsymlinkなら直す。原因がこのTaskで変えていない既存のファイル（たとえば未追跡の`docs/design/`のファイルを`check-docs.sh`が読む場合）なら、このTaskでは直さず、出力の要点と原因をimplementation summaryに書く。lefthook自身のpre-commitを動かしていないことも書く（「PRの本文に書くこと」の確かめていないこと）。

- [ ] **Step 6: コミットする（REQ-008）**

2つのsymlinkを1つのコミットにする。メッセージは英語で、body付き（`git-spice-workflow` skill）。hookを飛ばさない（`--no-verify`・`-n`を付けない）。pushしない。

```bash
git-spice commit create -m "$(cat <<'EOF'
docs: expose the tech-debt and doc-gardening skills to codex

Add relative symlinks .agents/skills/tech-debt-tracker and .agents/skills/doc-gardening pointing at ../../.claude/skills/<name>, in the same form as git-spice-workflow, so Codex loads both skills from this repository. The skill files stay in .claude/skills, so synced updates reach Codex without further changes.
EOF
)"
git show --stat --format='%H%n%s' HEAD
git ls-tree HEAD .agents/skills/
```

Expected: コミットが1つでき、`git show --stat`に出るのは2つのsymlinkだけ。`git ls-tree`は確認1と同じ3つの項目をmode `120000`で示す。コミットの後に`git status --short`を見て、`A`の項目が残っていないこと。

### リスクと戻し方

- 影響の範囲: 変わるのはCodexが読み込むこのリポジトリのスキルの一覧だけ。`src/`のFeature、公開されたFeatureの利用者、Claude Codeの動き（`.claude/skills/`から読む）には影響しない。
- リスク1: 絶対の道でsymlinkを作ると、ほかのclone・worktreeで宙に浮く。Step 3で`.agents/skills/`の中から相対の道で作り、確認1のblobの値と確認2の`readlink`で防ぐ。
- リスク2: 同期で`tech-debt-tracker`・`doc-gardening`が消えたり名前が変わったりすると、symlinkは宙に浮く。Codexは`SKILL.md`の無い項目を読み込まないだけで、ほかのスキルには影響しない（要件のOQ-1）。その場合は同期のPRでsymlinkも直す。
- 戻し方: このコミット（マージ後はそのマージのコミット）を`git revert`すれば、`.agents/skills/`は`git-spice-workflow`だけに戻る。データやほかのファイルへの影響は無い。

### PRの本文に書くこと（publishのステップ向け）

PRのタイトルは`docs: expose the tech-debt and doc-gardening skills to codex`。draftにせず、マージしない。本文は英語で（日本語の文字を入れない）、`.github/pull_request_template.md`の見出し（`Summary`、`Changes`、`Testing`、`Related Issues (Optional)`、`Related Documents`、`Notes (Optional)`）をこの順に使う。`git-spice-workflow` skillの「このリポジトリにPRテンプレートは無い」と、そこに書かれた本文の構成は古い（要件のOQ-3）ので使わない。同じskillのほかのルール（タイトルのtype、文章の言語、`Changes`に最終状態を書き時系列の経緯を書かないこと）には従う。

- `Summary`: Codexから`tech-debt-tracker`と`doc-gardening`を使えるようにすること（CodexでBMAD・BMAD TEAを使って設計とレビューをするとき、負債の記録と文書の陳腐化の確認を、Claude Codeと同じスキルで行えるようにする）。
- `Changes`: 足した2つのsymlink（`.agents/skills/tech-debt-tracker -> ../../.claude/skills/tech-debt-tracker`、`.agents/skills/doc-gardening -> ../../.claude/skills/doc-gardening`）が`git-spice-workflow`と同じ形であること。割り出しの基準の要約（`SKILL.md`がある、Claude Code専用の道具を前提にしない、Codexでの設計・レビューで使う場面がある）と判定（`git-spice-workflow`は既にある、`tech-debt-tracker`・`doc-gardening`を足す、`plan-completion`は`SKILL.md`が無いので足さない）。`.claude/`の下、`.gitignore`、`src/`、`test/`は変えていないこと。
- `Testing`: Task 1 Step 2（変更の前）とStep 4の確認1〜7、Step 5のコマンドと出力の要点（REQ-007の1〜6）。`codex`が無い・動かなかったなら、そう書く。確かめていないこと（REQ-007の7）: ログインしたCodexのセッションで、実際にスキルを選んで手順を最後まで行えること。BMAD・BMAD TEAと組み合わせた使い方（bmadはまだこのリポジトリのコンテナに入っていない）。lefthook自身のpre-commit（このコンテナにlefthookも`lefthook.yml`も無く、3つのスクリプトを直接実行した）。
- `Related Issues (Optional)`: 関連するissueは無いので、見出しごと消す。
- `Related Documents`: このPRでこのplanのTaskがすべて終わるので、Plan行に✅を付ける（テンプレートのコメント、要件のREQ-008）。

  ```markdown
  - ✅ Plan: docs/design/plans/active/codex-skill-symlinks.md
  - Spec: docs/design/specs/codex-skill-symlinks/requirements.md
  - Spec: docs/design/specs/codex-skill-symlinks/design.md
  ```

- `Notes (Optional)`: 書くことが無ければ見出しごと消す。ブランチを`main`でないブランチに積んだ場合は、その理由と、そのブランチが先にマージされる必要があることを書く。

## Non-Goals

- 頼みの項目1（bmadのfeatureをBMAD v7に合わせること）と項目2（このリポジトリのコンテナにbmadを入れること、`.gitignore`に`/.agents/skills/bmad-*/`を足すこと）。
- `.claude/`の下の変更。共通ファイルの`tech-debt-tracker`・`doc-gardening`の中身や説明の変更、`git-spice-workflow` skillのPRテンプレートの記述（要件のOQ-3）を含む。
- `plan-completion`のsymlinkと`SKILL.md`を作ること。`plans-maintenance`ルールが`plan-completion` skillに言及すること（要件のOQ-2）。
- `AGENTS.md`を作ること、`.claude/rules/`の規則をCodexに読ませる仕組みを作ること。
- `.claude/skills/`と`.agents/skills/`の食い違いを機械で見張るcheckを足すこと。`lefthook.yml`を足すこと、lefthookを入れること。
- 同じsymlinkを、dev-workflow-sharedを受け取るほかのリポジトリへ配ること。BMADのスキル（`bmad-*`）をsymlinkにすること。
- ログインしたCodexでスキルを実際に使って確かめること。

## Verification

PRを作る前（implementとreviewで判定）:

1. AC-1（REQ-001、REQ-002）: `git ls-files -s .agents/skills`が`.agents/skills/doc-gardening`と`.agents/skills/tech-debt-tracker`をmode `120000`で示し（blobは`0bbdeae55d5c8b301441e23f77094a4d2d2f5935`と`e2b3b70754762ae6b64bae440df9d07cd43c9bfc`）、`readlink`がそれぞれ`../../.claude/skills/doc-gardening`・`../../.claude/skills/tech-debt-tracker`を返す（Task 1 Step 4の確認1・2）。
2. AC-2（REQ-003）: `test -f .agents/skills/tech-debt-tracker/SKILL.md`と`test -f .agents/skills/doc-gardening/SKILL.md`が通る（確認3）。
3. AC-3（REQ-003）: リポジトリの直下で`codex debug prompt-input x`を実行すると、このリポジトリの`.agents/skills`を指す別名で、`git-spice-workflow`・`tech-debt-tracker`・`doc-gardening`の3つの`SKILL.md`が出る。変更の前は`git-spice-workflow/SKILL.md`だけ（Step 2、確認4）。
4. AC-4（REQ-004）: `git diff "$BASE"...HEAD -- .agents/skills/git-spice-workflow .claude .gitignore src test`が空で、`test ! -L .agents && test ! -L .agents/skills`が通る（確認5）。
5. AC-5（REQ-005）: `git ls-files .agents/skills`が`doc-gardening`・`git-spice-workflow`・`tech-debt-tracker`の3つだけを返す（確認7）。
6. AC-6（REQ-006）: 割り出しの基準（3つ）と4つのディレクトリの判定と理由が、`docs/design/specs/codex-skill-symlinks/requirements.md`の「割り出しの基準と判定」と`docs/design/specs/codex-skill-symlinks/design.md`の「Approaches」に書かれている。`.claude/`の下には書いていない（AC-4で確かめる）。
7. Task 1のコミットが1つで、変更は2つのsymlinkだけ。メッセージは英語、Conventional Commitsの`docs`で、body付き。hookを飛ばしていない（Step 5・6）。

PRを開いた後（publishとその後で判定）:

8. AC-7（REQ-007）: PRの`Testing`に、REQ-007の1〜6の確認の結果と、7の確かめていないこと（ログインしたCodexでの実際の使用、BMAD・BMAD TEAとの組み合わせ）が書いてある。`git diff --stat "$BASE"...HEAD`に出るのは、2つのsymlinkと、このbuildの3つの文書（`docs/design/specs/codex-skill-symlinks/requirements.md`・`docs/design/specs/codex-skill-symlinks/design.md`・`docs/design/plans/active/codex-skill-symlinks.md`）だけ（REQ-007の5。3つの文書はpublishが入れる）。
9. AC-8（REQ-008）: `main`に向けた、openで、draftでなく、マージしていないPRが1つある。本文はテンプレートの見出しを使い、`Summary`・`Changes`・`Testing`・`Related Documents`がある。`Related Documents`に`- ✅ Plan: docs/design/plans/active/codex-skill-symlinks.md`の行と、`requirements.md`・`design.md`を指す`- Spec:`の行がある。

マージ後に判定:

10. ログインしたCodexのセッションで、`tech-debt-tracker`・`doc-gardening`を選んで手順を行える（人間が行う。このbuildでは確かめない）。

## Decision Log

- 2027-01-02: Taskは1つにする。変更は2つのsymlinkだけで、2つとも同じ基準で足す同じ形のもの。`doc-gardening`は途中で`tech-debt-tracker`を呼ぶので、片方だけのコミットにするとCodexの中で手順が途切れる状態ができる。
- 2027-01-02: 自動のテストのファイルは足さない。要件のREQ-004が`test/`を変えないことを求め、確かめ方は要件のTS-3（`git ls-files -s`、`readlink`、`test -f`、`codex debug prompt-input`）で決まっている。TDDの「先に落ちるテスト」に当たるのは、Step 2で変更の前に`codex debug prompt-input`が`git-spice-workflow`だけを出すことを記録することとする。
- 2027-01-02: `codex debug prompt-input`の出力はJSONで、スキルの一覧がエスケープされた1つの文字列に入っている。そのため、このリポジトリのスキルは`grep -oE '\(file: r[0-9]+/<name>/SKILL\.md\)'`で、rootは`` grep -oE '`r[0-9]+` = `[^`]*/\.agents/skills`' ``で取り出す。別名とrootの道はworktreeや環境で変わるので、決まった別名や絶対パスでは探さない（要件のTS-3）。planを書くときに、変更の前の`main`でこの2つの`grep`が`r2`のrootと`(file: r2/git-spice-workflow/SKILL.md)`だけを返すことを確かめた。
- 2027-01-02: REQ-007の6（lefthookのpre-commitが通る）は、このコンテナにlefthookも`lefthook.yml`も無いので、そのままでは確かめられない。`.lefthook/pre-commit/`の3つのスクリプトをstageした状態で直接実行して代わりに確かめ、lefthook自身を動かしていないことをPRの`Testing`に確かめていないこととして書く。`lefthook.yml`を足すことはこのbuildの範囲の外なので、mayorへの提案として扱う。
- 2027-01-02: ブランチ名とPRのタイトルのtypeは`docs`にする。同じ形の変更（`.agents/skills/git-spice-workflow`のsymlinkを足しただけ）は`docs: expose the workflow skill to codex (#78)`で出している。Featureの利用者には影響しない（`src/`を変えない）ので、`feat`・`fix`にはしない。
- 2027-01-02（答えの出ていない点を記録）: ブランチの土台。要件のREQ-008とAC-8は`main`に向けた1つのPRを求める。一方、Gas Cityのルール1（「base branchが未マージのあいだ、sibling workはその上に1本の鎖として積む」）と`git-spice-workflow` skill（未マージのスタックの最上段に積む）は、未マージのブランチの上に積むことを求めうる。planを書いた時点の未マージのブランチ（#80の自動の文書更新、PRの無い`build/claude-mem-for-codex`、#107のtech-debtの記録）はどれもこの変更と関係なく互いに別の枝で、どれが土台かは決まらない。このplanでは、workflowが用意したブランチ（またはpublishのステップが決める土台）に従い、Task 1はその土台を`BASE`として確かめる。`main`から切れるなら`main`から切る（要件に合う）。`main`でない土台に積んだ場合は、PRの向き先がAC-8と食い違うので、publishのステップがそのことをPRの`Notes`とimplementation summaryに書く。
