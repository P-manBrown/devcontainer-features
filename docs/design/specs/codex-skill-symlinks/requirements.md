---
schema: gc.build.requirements.v1
workflow:
  id: df-ysr6
  formula: superpowers-build
methodology:
  pack: superpowers
  name: superpowers-brainstorming
producer:
  formula: superpowers-brainstorming
  stage: write-requirements-spec
  attempt: 2
status: approved
trace:
  upstream:
    - path: docs/design/specs/codex-skill-symlinks/design.md
      hash: sha256:e6b3084b04f32580ff74d7645353d8129fbda10c0123f123c809ba0fef3e2d75
      ids: [REQ-001, REQ-002, REQ-003, REQ-004, REQ-005, REQ-006, REQ-007, REQ-008]
    - path: beads/df-1cvs
      hash: bead:df-1cvs
    - path: .claude/skills/tech-debt-tracker/SKILL.md
      hash: sha256:6729ca7570fb2cc1c58fd4474a5f540871ca87a7585daaf69368d4c46280154a
    - path: .claude/skills/doc-gardening/SKILL.md
      hash: sha256:c0d9139c5e15b5e0fb3c981afd4f54fd2da45949291ea5c024c9a41a4a6f01ac
    - path: .claude/shared-files.json
      hash: sha256:d5638ac00a90611230d2b3ab9346afbaae3c5224337118d6c768c1c2f3564ca1
    - path: test/bmad/path-safety.py
      hash: sha256:c4d4a97269110b969ab63749e3f97acd8bfa1264353f8bf993697838ae9d04fc
    - path: .github/pull_request_template.md
      hash: sha256:713fd0e0fa244a5947c901e93a5945f3dd285e7497aace874c3e1ec0f8b026a2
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

# Requirements: Codexから参照できるべきプロジェクトのスキルを`.agents/skills/`へのsymlinkでそろえる

- Workflow root: `df-ysr6`（superpowers-build）。入力のwork bead: `df-1cvs`
- 頼み（人間からmayor宛てのメール`mc-wisp-1n3ftc`、2027-01-02 00:53。`df-1cvs`に引用）の項目3: 「Codex で BMAD と BMAD TEA を使って設計とレビューをする前提で、Codex から参照できないとおかしいスキルを割り出す。それを git-spice-workflow と同じく .agents/skills/ から .claude/skills/ への symlink にそろえて、Codex から使えるようにする。」
- 同じメールの項目1（bmadのfeatureをBMAD v7に合わせること）と項目2（このリポジトリのコンテナにbmadを入れること）は別のbeadが扱い、このbuildでは扱わない。
- 採った設計: 案A（`SKILL.md`を持ち、道具を選ばず、設計とレビューで使う場面があるスキルを、スキルごとのsymlinkですべてそろえる）。設計はlane `df-7al1`が自律的に承認した（2027-01-02）。設計の文書は`docs/design/specs/codex-skill-symlinks/design.md`。
- この文書を書いた時点のHEAD: `e7c7837ae6a7e5179cc3f5917d6a5abfbc766f1d`（`main`）
- 計画の置き場所: `docs/design/plans/active/codex-skill-symlinks.md`

## Coverage

| ID | 要件 | Status |
| --- | --- | --- |
| REQ-001 | `.agents/skills/tech-debt-tracker`を、`../../.claude/skills/tech-debt-tracker`を指す相対のsymlink（mode `120000`）として足す | covered |
| REQ-002 | `.agents/skills/doc-gardening`を、`../../.claude/skills/doc-gardening`を指す相対のsymlink（mode `120000`）として足す | covered |
| REQ-003 | 2つのsymlinkを通して`SKILL.md`が読め、Codexがこのリポジトリのスキルとして3つを読み込む | covered |
| REQ-004 | 既存のsymlink、`.claude/`の下、`.gitignore`、`src/`、`test/`を変えない。`.agents`と`.agents/skills`はふつうのディレクトリのまま | covered |
| REQ-005 | `plan-completion`のsymlinkも、ほかの項目も足さない。名前を`bmad-`で始めない | covered |
| REQ-006 | 割り出しの基準（3つ）と`.claude/skills/`の4つのディレクトリの判定を、このbuildの文書に残し、スキルやルールには書かない | covered |
| REQ-007 | 実行できる確認を行い、結果と確かめていないことをPRに書く | covered |
| REQ-008 | `main`に向けた1つのPRにし、本文は`.github/pull_request_template.md`の節で書き、`Related Documents`は✅を付けたPlan行と、要件・設計を指すSpec行にする | covered |

## Problem Statement

このリポジトリでは、プロジェクトのスキルの本体は`.claude/skills/`にあり、Claude Codeはそこから読み込む。Codexはリポジトリの中の`.agents/skills/<name>/SKILL.md`を読み込むので、Codexから使えるのは`.agents/skills/`に置いたスキルだけになる。いま`.agents/skills/`にあるのは`git-spice-workflow -> ../../.claude/skills/git-spice-workflow`のsymlinkだけ（`e022642`、#78で足した）。

2027-01-02に、リポジトリの直下で`codex debug prompt-input x`（`codex-cli 0.167.0`、ログインなしで動く）を実行すると、このリポジトリのスキルとして出るのは`git-spice-workflow/SKILL.md`だけだった。`tech-debt-tracker`と`doc-gardening`は出ない。

人間は、CodexでBMADとBMAD TEAを使って設計とレビューをするつもりでいる。そのとき、BMADが後回しにした項目（`_bmad-output/implementation-artifacts/deferred-work.md`）を`docs/tech-debt/`へ移す`tech-debt-tracker`や、設計・計画・負債の文書が実態と合っているかを調べる`doc-gardening`が、Codexから見えないと使えない。Claude Codeでは、Stop hookの`.claude/hooks/record-check.sh`が作業の終わりに`tech-debt-tracker`での記録が要らないかを確かめさせるが、Codexにはこのhookが無いので、スキルとして見えていることがなおさら要る。

### 割り出しの基準と判定

次の3つの基準にすべて当たるスキルを、Codexから参照できないとおかしいスキルとする。

1. `.claude/skills/<name>/SKILL.md`がある（スキルとして読み込まれる）。
2. 手順がClaude Code専用の道具（サブエージェント、Skillツール、hook等）を前提にしない。ファイルの読み書きと、`.claude/rules/shared/`の規則のファイルを読むことだけで行える。
3. CodexでBMAD・BMAD TEAを使って設計とレビューをするときに、使う場面がある。BMADの出力やレビューが直接そのスキルを求める場合と、設計・レビューの文書（`docs/design/`、`docs/tech-debt/`）を扱う場合の両方を含む。

| スキル | 基準1 | 基準2 | 基準3 | 判定 |
| --- | --- | --- | --- | --- |
| `git-spice-workflow` | 当たる | 当たる | 当たる（設計・レビューの結果のコミットとPR） | 既にそろっている。変えない |
| `tech-debt-tracker` | 当たる | 当たる | 当たる（BMADの`deferred-work.md`の移し替え、レビューで見つけた負債の記録） | 足す |
| `doc-gardening` | 当たる | 当たる | 当たる（設計・計画・負債の文書が実態と合っているかのレビュー。途中で見つけた負債は`tech-debt-tracker`で記録する） | 足す |
| `plan-completion` | 当たらない（`SKILL.md`が無く、中身はlefthookの`check-plan-completion.sh`が使う`scripts/lib/markdown.jq`だけ。`SKILL.md`はこのリポジトリの履歴に一度も無い） | 判定しない | 判定しない | 足さない |

採らなかった案:

- 案B（`tech-debt-tracker`だけをそろえる）: 基準3を「BMADが直接求めるか」に狭めると、設計とレビューで文書を扱う場面で使う`doc-gardening`が、道具を選ばないのにCodexで使えないまま残る。`doc-gardening`は`tech-debt-tracker`を呼ぶので、含めても依存は増えない。
- 案C（`.agents/skills -> ../.claude/skills`のようにディレクトリごとsymlinkにする）: bmadのfeatureの設定の処理は、`.agents`や`.agents/skills`そのものがsymlinkだと処理を拒む（`test/bmad/path-safety.py`の`test_symlink_in_each_path_component`）。拒まれなくても、BMADがCodex向けに置くスキルが`.claude/skills/`に入りClaude Code側で重なり、項目2で足す`.gitignore`の`/.agents/skills/bmad-*/`の意味も変わる。頼みの「git-spice-workflow と同じく」（スキルごとのsymlink）にも反する。

## W6H

| 問い | 答え |
| --- | --- |
| Who | このリポジトリでCodexを使い、BMAD・BMAD TEAで設計とレビューをする開発者。変更は実装laneが行い、PRは人間がレビューする。 |
| What | `.agents/skills/`に、`tech-debt-tracker`と`doc-gardening`を指す相対のsymlinkを2つ足す。 |
| When | symlinkはgitの操作（clone、checkout、worktreeの作成）で作られ、Codexは次に起動したセッションから読み込む。 |
| Where | `.agents/skills/tech-debt-tracker`と`.agents/skills/doc-gardening`。文書は`docs/design/specs/codex-skill-symlinks/`と`docs/design/plans/active/codex-skill-symlinks.md`。 |
| Why | Codexで設計とレビューをするときに、負債の記録と文書の陳腐化の確認を、Claude Codeと同じスキルの手順で行えるようにするため。 |
| Which | 「割り出しの基準と判定」の3つの基準にすべて当たる2つのスキル。`git-spice-workflow`は既にそろっていて、`plan-completion`はスキルとして読み込まれないので足さない。 |
| How | `git-spice-workflow`と同じ形（`.agents/skills/<name>`から`../../.claude/skills/<name>`への相対のsymlink）で足す。スキルの本体は`.claude/skills/`の1か所のままなので、dev-workflow-sharedからの同期で中身が変わっても、Codex側は何もしないで追従する。 |

## User Stories

- US-1: CodexでBMADを使う開発者として、BMADが`deferred-work.md`に後回しの項目を書いたときに、Codexから`tech-debt-tracker`の手順で`docs/tech-debt/`へ移したい。Claude Codeと同じ形で負債を追えるようにするため。（REQ-001、REQ-003）
- US-2: CodexでBMAD TEAを使ってレビューをする開発者として、Codexに「doc-gardeningを実行して」と頼んだときに、スキルが見つかり、途中で見つけた負債も`tech-debt-tracker`で記録できてほしい。（REQ-002、REQ-003）
- US-3: レビューする人間として、変わるのが2つのsymlinkと、このbuildの文書だけのPRがほしい。共通ファイル（`.claude/`の下）やbmadのfeatureが一緒に変わらないようにするため。（REQ-004、REQ-005、REQ-008）
- US-4: 後でスキルを足す開発者として、どのスキルをCodexにそろえるかの基準と、いまの判定を、文書で知りたい。（REQ-006）

## Technical Stories

- TS-1: symlinkは、`.agents/skills/`のディレクトリの中で`ln -s ../../.claude/skills/<name> <name>`のように、相対の道で作る。絶対の道を使わない。gitには`120000`のmodeで記録され、blobの中身は`../../.claude/skills/<name>`（末尾の改行なし）になる。（REQ-001、REQ-002）
- TS-2: 既存の`.agents/skills/git-spice-workflow`（blob `7f812bb1b4182bea6c8c94d26cb153e004886021`）はそのまま残す。（REQ-004）
- TS-3: 確かめには`git ls-files -s .agents/skills`、`readlink`、`test -f`、`codex debug prompt-input`を使う。`codex debug prompt-input`はログインなしで動く。出力ではスキルの場所が`(file: r2/git-spice-workflow/SKILL.md)`のような短い別名で出るので、このリポジトリのスキルは`<name>/SKILL.md`の部分で見分け、その別名（例の`r2`）が`### Skill roots`の表でこのリポジトリの`.agents/skills`を指すことを確かめる。絶対パスでは探さない。（REQ-003、REQ-007）

## Behavior Requirements

- REQ-001: `.agents/skills/tech-debt-tracker`は、`../../.claude/skills/tech-debt-tracker`を指す相対のsymlinkで、gitにmode `120000`で記録されている。`readlink .agents/skills/tech-debt-tracker`は`../../.claude/skills/tech-debt-tracker`を返す。
- REQ-002: `.agents/skills/doc-gardening`は、`../../.claude/skills/doc-gardening`を指す相対のsymlinkで、gitにmode `120000`で記録されている。`readlink .agents/skills/doc-gardening`は`../../.claude/skills/doc-gardening`を返す。
- REQ-003: 2つのsymlinkを通して、それぞれの`SKILL.md`が読める（`test -f .agents/skills/<name>/SKILL.md`が通る）。リポジトリの直下で`codex debug prompt-input x`を実行すると、このリポジトリのスキルとして`git-spice-workflow/SKILL.md`・`tech-debt-tracker/SKILL.md`・`doc-gardening/SKILL.md`の3つが出る。変更の前は`git-spice-workflow/SKILL.md`だけが出る。
- REQ-004: 次のものは変えない。
  - `.agents/skills/git-spice-workflow`（mode `120000`、同じblob）。
  - `.claude/`の下のすべて。`tech-debt-tracker`と`doc-gardening`はdev-workflow-sharedから同期で配る共通ファイル（`.claude/shared-files.json`の`copy`）なので、このリポジトリでは直さない。
  - `.gitignore`、`src/`、`test/`。
  - `.agents`と`.agents/skills`は、ふつうのディレクトリのまま（symlinkにしない）。
- REQ-005: `.agents/skills/`に足すのは、REQ-001とREQ-002の2つだけ。`plan-completion`のsymlinkは足さない。BMADのスキル（`bmad-*`）をsymlinkにしない。足す項目の名前は`bmad-`で始まらない（項目2で足す予定の`.gitignore`の`/.agents/skills/bmad-*/`に当たらないようにするため）。
- REQ-006: 割り出しの基準（3つ）と、`.claude/skills/`の4つのディレクトリ（`git-spice-workflow`・`tech-debt-tracker`・`doc-gardening`・`plan-completion`）それぞれの判定と理由を、このbuildの要件の文書（この文書の「割り出しの基準と判定」）と設計の文書（`docs/design/specs/codex-skill-symlinks/design.md`）に書く。スキル（`SKILL.md`）やルール（`.claude/rules/`）には書かない（`claude-md-maintenance`ルールの「理由・経緯は書かない」）。
- REQ-007: 実装で次の確認を行い、それぞれの結果（実行したコマンドと出力の要点）と、確かめていないことを、PRの`Testing`セクションに書く。
  1. `git ls-files -s .agents/skills`が、`doc-gardening`・`git-spice-workflow`・`tech-debt-tracker`の3つの項目をmode `120000`で示す。`git-spice-workflow`のblobは`7f812bb1b4182bea6c8c94d26cb153e004886021`のまま。
  2. `readlink`が、2つのsymlinkについてREQ-001・REQ-002の値を返す。
  3. `test -f .agents/skills/tech-debt-tracker/SKILL.md`と`test -f .agents/skills/doc-gardening/SKILL.md`が通る。
  4. リポジトリの直下で`codex debug prompt-input x`を実行し、このリポジトリのスキルとして3つの`SKILL.md`が出る。`codex`のコマンドが無い、または動かない環境では、そう書く。
  5. `git diff --stat main...HEAD`に出るのが、2つのsymlinkと、このbuildの文書（`docs/design/specs/codex-skill-symlinks/requirements.md`・`docs/design/specs/codex-skill-symlinks/design.md`・`docs/design/plans/active/codex-skill-symlinks.md`の3つ）だけ。
  6. lefthookのpre-commitが、hookを飛ばさずに通る。
  7. 確かめていないこととして、少なくとも次を書く: ログインしたCodexのセッションで、実際にスキルを選んで手順を最後まで行えること。BMAD・BMAD TEAと組み合わせた使い方（bmadはまだこのリポジトリのコンテナに入っていない）。
- REQ-008: 変更は`main`に向けた1つのPRにする。コミットのメッセージとPRのタイトル・本文は、リポジトリの`git-spice-workflow` skillのルール（Conventional Commitsのtypeの決め方と、文章の言語）に従う。PRはdraftでなくopenのままにし、マージしない。PRの本文は`.github/pull_request_template.md`の節（`Summary`・`Changes`・`Testing`・`Related Documents`。`Related Issues`・`Notes`は任意）で書く。
  - `Summary`: 変更の目的（Codexから`tech-debt-tracker`・`doc-gardening`を使えるようにする）。
  - `Changes`: 足す2つのsymlinkと、割り出しの基準と判定の要約。
  - `Testing`: REQ-007。
  - `Related Documents`: このPRで計画を完了させるので、Plan行に✅を付け、Spec行で要件と設計の文書を指す（`.claude/rules/shared/plans-maintenance.md`の、planとPRの対応をPlan行で持つ規則による）。
    ```text
    - ✅ Plan: docs/design/plans/active/codex-skill-symlinks.md
    - Spec: docs/design/specs/codex-skill-symlinks/requirements.md
    - Spec: docs/design/specs/codex-skill-symlinks/design.md
    ```
  - `git-spice-workflow` skillの「このリポジトリにPRテンプレートは無い」と、そこに書かれた本文の構成（変更内容・テスト・関連Issue・特記事項）は古い（OQ-3）。本文の節の構成はテンプレートに従う。同じskillのほかのルール（PRタイトルのtypeの決め方、文章の言語、`Changes`に最終状態を書き時系列の経緯を書かないこと）には従う。

## Example Mapping

**ルールR1: symlinkは`git-spice-workflow`と同じ形にする（REQ-001、REQ-002、REQ-004）。**
- 例: `.agents/skills/tech-debt-tracker -> ../../.claude/skills/tech-debt-tracker`（mode `120000`）。合格。
- 反例: `/Users/.../.claude/skills/tech-debt-tracker`のような絶対の道。ほかのclone・worktreeで宙に浮くので不合格。
- 反例: `.claude/skills/tech-debt-tracker`をコピーしたふつうのディレクトリ。同期で中身が変わっても追従しないので不合格。
- 反例: `.agents/skills -> ../.claude/skills`（ディレクトリごとsymlink）。bmadのfeatureが拒むので不合格。

**ルールR2: 基準の3つにすべて当たるスキルだけを足す（REQ-005、REQ-006）。**
- 例: `tech-debt-tracker`と`doc-gardening`を足し、`git-spice-workflow`はそのまま。合格。
- 反例: `plan-completion`のsymlinkも足す。`SKILL.md`が無いのでCodexは読み込まず、宙に浮いた項目が増えるだけなので不合格。
- 反例: `tech-debt-tracker`だけを足す。`doc-gardening`が基準にすべて当たるのに外れるので不合格。

**ルールR3: 共通ファイルとbmadの領分に触れない（REQ-004、REQ-005）。**
- 例: `git diff --stat main...HEAD`に、2つのsymlinkとこのbuildの文書（`requirements.md`・`design.md`・`docs/design/plans/active/codex-skill-symlinks.md`）だけが出る。合格。
- 反例: `.claude/skills/doc-gardening/SKILL.md`の説明に「Codexからも使える」と書き足す。共通ファイルを直しているので不合格。
- 反例: `.gitignore`に`/.agents/skills/bmad-*/`を足す。項目2の作業なので不合格。

**ルールR4: 確かめたことと確かめていないことを分けて書く（REQ-007）。**
- 例: `Testing`に、`git ls-files -s`・`readlink`・`test -f`・`codex debug prompt-input`の結果を書き、ログインしたCodexでの実際の使用とBMADとの組み合わせは確かめていないと書く。合格。
- 反例: `codex debug prompt-input`の結果だけで「CodexでBMADと一緒に使える」と書く。確かめていないことを確かめたと書いているので不合格。

## Acceptance Criteria

AC-1〜AC-6は、設計の文書（`docs/design/specs/codex-skill-symlinks/design.md`）の「Acceptance criteria」のAC-1〜AC-6と同じ番号で同じことを確かめ、確かめるコマンドを決めたもの。AC-7・AC-8は、設計の「確かめ方」の結果をPRに書くこと（REQ-007）とPRの形（REQ-008）を確かめるために、この文書で足した。

1. AC-1（REQ-001、REQ-002）: `git ls-files -s .agents/skills`が、`.agents/skills/doc-gardening`と`.agents/skills/tech-debt-tracker`をmode `120000`で示し、`readlink`がそれぞれ`../../.claude/skills/doc-gardening`・`../../.claude/skills/tech-debt-tracker`を返す。
2. AC-2（REQ-003）: `test -f .agents/skills/tech-debt-tracker/SKILL.md`と`test -f .agents/skills/doc-gardening/SKILL.md`が通る。
3. AC-3（REQ-003）: リポジトリの直下で`codex debug prompt-input x`を実行すると、このリポジトリのスキルとして`git-spice-workflow`・`tech-debt-tracker`・`doc-gardening`の3つの`SKILL.md`が出る。
4. AC-4（REQ-004）: `git diff main...HEAD -- .agents/skills/git-spice-workflow .claude .gitignore src test`が空。`.agents`と`.agents/skills`はsymlinkでない（`test ! -L .agents && test ! -L .agents/skills`が通る）。
5. AC-5（REQ-005）: `git ls-files .agents/skills`が、`doc-gardening`・`git-spice-workflow`・`tech-debt-tracker`の3つだけを返す。`plan-completion`も、`bmad-`で始まる項目も無い。
6. AC-6（REQ-006）: 割り出しの基準（3つ）と、`.claude/skills/`の4つのディレクトリそれぞれの判定と理由が、この文書と`docs/design/specs/codex-skill-symlinks/design.md`に書かれている。`.claude/`の下には書かれていない（AC-4で確かめる）。
7. AC-7（REQ-007）: PRの`Testing`セクションに、REQ-007の1〜6の確認の結果と、7の確かめていないことが書いてある。
8. AC-8（REQ-008）: `main`に向けた、openで、draftでなく、マージしていないPRが1つある。コミットとPRの文章は`git-spice-workflow` skillのルールに従っている。本文の節の構成は、skillの古い構成ではなく`.github/pull_request_template.md`に従い（REQ-008）、`Summary`・`Changes`・`Testing`・`Related Documents`がある。`Related Documents`に`- ✅ Plan: docs/design/plans/active/codex-skill-symlinks.md`の行と、`requirements.md`・`design.md`を指す`- Spec:`の行がある。

## Out Of Scope

- 頼みの項目1（bmadのfeatureをBMAD v7に合わせること）と項目2（このリポジトリのコンテナにbmadを入れること、`.gitignore`に`/.agents/skills/bmad-*/`を足すこと）。
- `.claude/`の下の変更。共通ファイルの`tech-debt-tracker`・`doc-gardening`の中身や説明の変更を含む。
- `AGENTS.md`を作ること、`.claude/rules/`の規則をCodexに読ませる仕組みを作ること。
- `.claude/skills/`と`.agents/skills/`の食い違いを機械で見張るcheck（lefthook等）を足すこと。
- `plan-completion`の`SKILL.md`を作ること。
- 同じsymlinkを、dev-workflow-sharedを受け取るほかのリポジトリへ配ること。
- BMADのスキル（`bmad-*`）をsymlinkにすること。BMADの公式の手順が`.agents/skills/`へ直接書く。

## Open Questions

- OQ-1: 同期で`tech-debt-tracker`や`doc-gardening`が消えたり名前が変わったりすると、symlinkは宙に浮く。Codexは`SKILL.md`の無い項目を読み込まないだけで、ほかのスキルには影響しない。その場合は同期のPRでsymlinkも直すことにし、機械の見張りは足さない（Out Of Scope）。
- OQ-2: `.claude/rules/shared/plans-maintenance.md`は「マージ後の判定は`plan-completion` skillに従う」と書くが、このリポジトリに`plan-completion`の`SKILL.md`は無く、Claude Codeからも使えない。これは共通ファイルとdev-workflow-sharedの側の問題で、このbuildでは扱わない。mayorへの提案として扱う。
- OQ-3: `.claude/skills/git-spice-workflow/SKILL.md`の「このリポジトリにPRテンプレートは無い」は、`.github/pull_request_template.md`と食い違う。これは既に技術的負債として`docs/tech-debt/active/git-spice-skill-pr-template-statement-outdated.md`に記録されている（#98）。`.claude/`の下は変えない（REQ-004）ので、このbuildでは直さず、新しい記録も提案も足さない。このbuildのPRの本文は、REQ-008のとおりテンプレートに従う。
- 人間の答えを待つ問いは無い。
