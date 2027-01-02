# 設計: Codexから参照できるべきプロジェクトのスキルを`.agents/skills/`へのsymlinkでそろえる

- Workflow root: `df-ysr6`（superpowers-build）。入力のwork bead: `df-1cvs`
- 承認の状態: **承認済み**（2027-01-02、承認lane `df-7al1`が自律的に承認。rootの`gc.var.brainstorming_approval_mode`は`autonomous`）。判定の根拠は「Approval」に書く。
- 要件: `docs/design/specs/codex-skill-symlinks/requirements.md`。計画: `docs/design/plans/active/codex-skill-symlinks.md`

## Requested outcome

人間の依頼（2027-01-02 00:53、mayor宛てのメール`mc-wisp-1n3ftc`。`df-1cvs`に引用）は3つの項目からなる。このbuildが扱うのは項目3だけで、項目1・2は別のbeadが扱う。

> 3. Codex で BMAD と BMAD TEA を使って設計とレビューをする前提で、Codex から参照できないとおかしいスキルを割り出す。それを git-spice-workflow と同じく .agents/skills/ から .claude/skills/ への symlink にそろえて、Codex から使えるようにする。

求める結果は次の2つ。

1. `.claude/skills/`にあるプロジェクトのスキルのうち、Codexから参照できないとおかしいものを、基準を決めて割り出す。その基準と、各スキルの判定を文書に残す。
2. 割り出したスキルを、`git-spice-workflow`と同じ形（`.agents/skills/<name>`から`../../.claude/skills/<name>`へのsymlink）で置き、Codexから使えるようにする。

## Project context

調べたこと（2027-01-02、`main`の`e7c7837`）:

- `.agents/skills/`には`git-spice-workflow -> ../../.claude/skills/git-spice-workflow`のsymlinkだけがある。足したのは`e022642`（`docs: expose the workflow skill to codex (#78)`）で、変更はこのsymlinkの1ファイルだけだった。
- `.claude/skills/`にあるディレクトリは4つ。
  - `git-spice-workflow/SKILL.md`: 既にCodexから見える。
  - `tech-debt-tracker/SKILL.md`: 技術的負債を`docs/tech-debt/`に1件1ファイルで記録する。BMADが後回しにした項目を書く`_bmad-output/implementation-artifacts/deferred-work.md`から、項目をすべてtech-debtへ移す手順を持つ。
  - `doc-gardening/SKILL.md`: `ARCHITECTURE.md`・`docs/decisions/`・`docs/design/plans/`・`docs/tech-debt/`が実装と食い違っていないかを調べ、直し方を示す。途中で見つけた負債は`tech-debt-tracker`で記録する。
  - `plan-completion/`: `SKILL.md`が無い。中身は`scripts/lib/markdown.jq`だけで、lefthookの`check-plan-completion.sh`が使う。`SKILL.md`はこのリポジトリの履歴に一度も無い（`git log --all`で確認）。
- `tech-debt-tracker`と`doc-gardening`は、dev-workflow-sharedから同期で配る共通ファイル（`.claude/shared-files.json`の`copy`、`.claude/rules/shared/shared-files.md`）。このリポジトリでは直さない。`.agents/skills/`の下は共通ファイルに含まれないので、このリポジトリで足してよい。
- 2つのスキルの手順は、Claude Code専用の道具（サブエージェント、Skillツール、hook等）を前提にしない。ファイルの読み書きと、`.claude/rules/shared/`の規則のファイルを読むことだけでできる。
- Claude Codeでは、Stop hookの`.claude/hooks/record-check.sh`が、作業を終える前に`tech-debt-tracker`での記録が要らないかを確かめさせる。Codexにはこのhookが無いので、Codexが負債を記録するにはスキルとして見えていることが要る。
- Codex（`codex-cli 0.167.0`、このコンテナに入っている）は、ログインしていなくても`codex debug prompt-input`でモデルへ渡す入力を出せる。リポジトリの直下で実行すると、このリポジトリのスキルとして`git-spice-workflow/SKILL.md`だけが出る。`tech-debt-tracker`と`doc-gardening`は出ない。
- bmadのfeatureの設定の処理（`src/bmad/`、試しは`test/bmad/path-safety.py`）は、`.agents`や`.agents/skills`そのものがsymlinkだと処理を拒む（`test_symlink_in_each_path_component`）。BMADのスキルは`.agents/skills/bmad-*`に書かれ、BMADが置いたものでない項目（`unrelated`）には手を出さない。項目2は、このリポジトリの`.gitignore`に`/.agents/skills/bmad-*/`を足す予定（依頼の本文）。
- このリポジトリには`AGENTS.md`・`.claude/CLAUDE.md`・`ARCHITECTURE.md`・`docs/decisions/`が無い。
- `claude-md-maintenance`ルールの比較テストの対象は`.claude/CLAUDE.md`・`AGENTS.md`・`.claude/rules/`・`.claude/skills/`のファイル。`.agents/skills/`のsymlinkは対象に含まれない。

## Constraints

- symlinkの形は`git-spice-workflow`と同じにする。`.agents/skills/<name>`に、相対の`../../.claude/skills/<name>`を指すsymlinkを置く。gitにはsymlink（mode `120000`）として記録する。
- `.claude/`の下は変えない。`tech-debt-tracker`・`doc-gardening`は共通ファイルなので、このリポジトリでは直さない。
- `.agents`と`.agents/skills`はふつうのディレクトリのままにする。bmadのfeatureがsymlinkのディレクトリを拒むため。
- symlinkの名前を`bmad-`で始めない。項目2が足す`.gitignore`の`/.agents/skills/bmad-*/`に当たらないようにするため。
- 依頼の項目1・2（bmadのfeatureをv7に合わせること、このリポジトリのコンテナにbmadを入れること）は行わない。

## Non-goals

- `AGENTS.md`を作ること、`.claude/rules/`の規則をCodexに読ませる仕組みを作ること。依頼はスキルをそろえることに限る。
- `.claude/skills/`と`.agents/skills/`の食い違いを機械で見張るcheck（lefthook等）を足すこと。いまそろえる対象は2つで、スキルが増える頻度も低い（YAGNI）。
- `plan-completion`の`SKILL.md`を作ること。スキルとしてまだ無いものを作るのは、この依頼の範囲の外。
- 同じsymlinkを他のリポジトリ（dev-workflow-sharedを受け取る側）へ配ること。
- BMADのスキル（`bmad-*`）をsymlinkにすること。BMADの公式の手順が`.agents/skills/`へ直接書く。

## Approaches

### 案A（推奨）: `SKILL.md`を持ち、道具を選ばないプロジェクトのスキルを、スキルごとのsymlinkですべてそろえる

割り出しの基準を次の3つにし、すべてに当たるスキルをそろえる。

1. `.claude/skills/<name>/SKILL.md`がある（スキルとして読み込まれる）。
2. 手順がClaude Code専用の道具を前提にしない（Codexでもそのまま行える）。
3. CodexでBMAD・BMAD TEAを使って設計とレビューをするときに、使う場面がある。BMADの出力やレビューが直接そのスキルを求める場合と、設計・レビューの文書（`docs/design/`、`docs/tech-debt/`）を扱う場合の両方を含む。

判定:

| スキル | 1 | 2 | 3 | 判定 |
|--------|---|---|---|------|
| `git-spice-workflow` | 当たる | 当たる | 当たる（設計・レビューの結果のコミット・PR） | 既にそろっている。変えない |
| `tech-debt-tracker` | 当たる | 当たる | 当たる（BMADの`deferred-work.md`の移し替え、レビューで見つけた負債の記録） | **足す** |
| `doc-gardening` | 当たる | 当たる | 当たる（設計・計画・負債の文書が実態と合っているかのレビュー） | **足す** |
| `plan-completion` | 当たらない（`SKILL.md`が無い） | - | - | 足さない |

- 良い点: 割り出しの基準が1つで、同じ基準を将来のスキルにも当てはめられる。`doc-gardening`は途中で`tech-debt-tracker`を呼ぶので、2つをそろえるとCodexの中で手順が途切れない。Codexに「doc-gardeningを実行して」と頼んだときに、スキルが見つからないことが無い。
- 悪い点: 案Bより、Codexの入力に載るスキルの説明が1つ多い。

### 案B: `tech-debt-tracker`だけをそろえる

BMADの出力が直接求めるスキル（`deferred-work.md`の移し替え）だけに絞る。

- 良い点: 変更が最も小さい。
- 悪い点: `doc-gardening`は人に頼まれたときに使うスキルで、道具を選ばないのに、Codexでは使えないまま残る。依頼の「参照できないとおかしい」の判断が、「BMADが直接呼ぶか」という狭い基準になり、設計とレビューで文書を扱う場面を外す。

### 案C: ディレクトリごとsymlinkにする（`.agents/skills -> ../.claude/skills`）

- 良い点: スキルが増えても、何もしないでそろう。
- 悪い点: bmadのfeatureの設定の処理が、symlinkの`.agents/skills`を拒む（`test/bmad/path-safety.py`）。拒まれなくても、BMADがCodex向けに置くスキルが`.claude/skills/`に入り、Claude Code側で重なる。項目2の`.gitignore`の`/.agents/skills/bmad-*/`も意味を変える。`git-spice-workflow`の形（スキルごとのsymlink）とも違い、依頼の「git-spice-workflow と同じく」に反する。採らない。

推奨は案A。依頼が求める「割り出し」を、理由を書ける基準で行え、BMADの設定の処理とも項目2とも衝突しないため。

## Design

### 変更するもの

新しいファイルは2つのsymlinkだけ。

```text
.agents/skills/tech-debt-tracker -> ../../.claude/skills/tech-debt-tracker
.agents/skills/doc-gardening     -> ../../.claude/skills/doc-gardening
```

- 既存の`.agents/skills/git-spice-workflow`は変えない。
- `.claude/`の下、`.gitignore`、`src/`、`test/`は変えない。
- 割り出しの基準と各スキルの判定は、このbuildの文書（`docs/design/specs/codex-skill-symlinks/requirements.md`・`docs/design/specs/codex-skill-symlinks/design.md`・`docs/design/plans/active/codex-skill-symlinks.md`の3つ）に残す。スキルやルールには書かない（`claude-md-maintenance`ルールの「理由・経緯は書かない」）。

### 動き

- Codexは、リポジトリの中の`.agents/skills/<name>/SKILL.md`をスキルとして読み込む。symlinkをたどって`.claude/skills/<name>/SKILL.md`を読むことは、`git-spice-workflow`で既に動いている。
- スキルの中身は1か所（`.claude/skills/`）のままなので、dev-workflow-sharedからの同期で中身が変わっても、Codex側は何もしないで追従する。
- symlinkはworktreeごとにgitから作られる。相対の道なので、どのworktreeでもそのworktreeの`.claude/skills/`を指す。

### 失敗したとき

- 同期で`tech-debt-tracker`や`doc-gardening`が消えたり名前が変わったりすると、symlinkは宙に浮く。Codexは`SKILL.md`の無い項目を読み込まないだけで、他のスキルには影響しない。この場合は同期のPRでsymlinkも直す。機械の見張りは足さない（Non-goals）。
- bmadのfeatureは、BMADが置いたものでない`.agents/skills/`の項目に手を出さない。2つのsymlinkは`bmad-`で始まらないので、BMADの入れ直しで消えない。

### 確かめ方

- `git ls-files -s .agents/skills`で、3つの項目がmode `120000`であること。
- `readlink .agents/skills/<name>`が`../../.claude/skills/<name>`であり、`test -f .agents/skills/<name>/SKILL.md`が通ること（`tech-debt-tracker`・`doc-gardening`）。
- リポジトリの直下で`codex debug prompt-input x`を実行し、このリポジトリのスキルとして`git-spice-workflow/SKILL.md`・`tech-debt-tracker/SKILL.md`・`doc-gardening/SKILL.md`が出ること。出力ではスキルの場所が`(file: r2/git-spice-workflow/SKILL.md)`のような短い別名で出るので、`<name>/SKILL.md`の部分で見分け、その別名（例の`r2`）が`### Skill roots`の表でこのリポジトリの`.agents/skills`を指すことを確かめる。変更の前は`git-spice-workflow/SKILL.md`だけが出る（2027-01-02に確認）。
- `git diff --stat main...HEAD`で、変わったのが2つのsymlinkと、このbuildの文書（上の3つ）だけであること。
- lefthookのpre-commitが通ること。

## Acceptance criteria

- AC-1: `.agents/skills/tech-debt-tracker`と`.agents/skills/doc-gardening`が、それぞれ`../../.claude/skills/tech-debt-tracker`・`../../.claude/skills/doc-gardening`を指す相対のsymlinkとして、gitに（mode `120000`で）記録されている。
- AC-2: 2つのsymlinkを通して、それぞれの`SKILL.md`が読める。
- AC-3: リポジトリの直下で`codex debug prompt-input`を実行すると、`git-spice-workflow`・`tech-debt-tracker`・`doc-gardening`の3つのスキルが出る。
- AC-4: `.agents/skills/git-spice-workflow`、`.claude/`の下、`.gitignore`、`src/`、`test/`は変わらない。`.agents`と`.agents/skills`はふつうのディレクトリのまま。
- AC-5: `plan-completion`のsymlinkは足さない。
- AC-6: 割り出しの基準（3つ）と、`.claude/skills/`の4つのディレクトリそれぞれの判定と理由が、`requirements.md`とこの文書に書かれている。

## Autonomous approval basis

- どのスキルをそろえるかは、依頼が示す前提（CodexでBMADとBMAD TEAを使って設計とレビューをする）と、`.claude/skills/`の4つのディレクトリの中身で決まる。スキルは4つしか無く、各スキルの判定は「Approaches」の表のとおり、ファイルの有無と手順の中身から読み取れる。
- symlinkの形は、依頼が「git-spice-workflow と同じく」と指定している。
- 案Cを採らないことは、bmadのfeatureの試し（`test/bmad/path-safety.py`）と、依頼の指定の両方から決まる。
- 案Aと案Bの違いは`doc-gardening`を含めるかで、人の好みではなく、「道具を選ばず、設計・レビューの文書を扱う場面で使うスキルが、Codexで使えないのはおかしい」という依頼の言葉の読み方で決まる。`doc-gardening`は`tech-debt-tracker`を呼ぶので、含めても依存は増えない。
- 人間に聞かなければ決まらない点は残っていない。

## Approval

判定: **承認**（2027-01-02、承認lane `df-7al1`、autonomous）。

判定の根拠:

- 答えの出ていない問いが無い。「Unresolved questions」は「なし」で、範囲の外で気づいた点（`plan-completion`の`SKILL.md`が無いこと）はmayorへの提案として扱うと決めている。
- 仮の値・書きかけの箇所が無い。変更するもの（2つのsymlink）、変えないもの、確かめ方、受け入れ基準（AC-1〜AC-6）がすべて具体的に書かれている。
- 要件を作り足さずに進められる。割り出しの基準（3つ）と4つのディレクトリの判定が、ファイルの有無と手順の中身から決まっている。

承認のときに確かめた事実（2027-01-02）:

- `git ls-files -s .agents`は`.agents/skills/git-spice-workflow`（mode `120000`）だけ。
- `.claude/skills/`は`doc-gardening`・`git-spice-workflow`・`plan-completion`・`tech-debt-tracker`の4つ。`plan-completion`には`SKILL.md`が無い。
- `tech-debt-tracker`と`doc-gardening`は`.claude/shared-files.json`の`copy`に入っている（共通ファイル）。
- 2つのスキルの`SKILL.md`は、サブエージェントやSkillツールを前提にしない。
- `codex debug prompt-input x`をリポジトリの直下で実行すると、このリポジトリのスキルとして出るのは`git-spice-workflow/SKILL.md`だけ。
- `.claude/rules/shared/plans-maintenance.md`は`plan-completion` skillに言及する。

## Unresolved questions

- なし（人間の答えを待つ問いは無い）。
- 範囲の外で気づいたこと: `.claude/rules/shared/plans-maintenance.md`は「マージ後の判定は`plan-completion` skillに従う」と書くが、このリポジトリに`plan-completion`の`SKILL.md`は無い（Claude Codeからも使えない）。このbuildでは扱わず、mayorへの提案として扱う。
