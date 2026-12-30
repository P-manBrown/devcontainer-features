# 設計の候補: `.devcontainer/postCreateCommand.sh`でgit-spiceのクローン設定を行う

- Workflow root: `df-2d7`（superpowers-build）。入力のwork bead: `df-gpk`
- Lane bead: `df-4yx`（requirements.brainstorm-design）、iteration 1、attempt 1
- 承認の方式: `autonomous`（rootの`gc.var.brainstorming_approval_mode`による）
- 承認の状態: **承認済み**（自律、設計の承認lane `df-ej7`、2026-12-26）。承認の根拠は「Autonomous approval basis」に書く。
- 承認の後の変更: この文書は設計の時点の記録。要件・設計の候補・計画の3つの文書もPRに含めることは、後で決めた（`docs/design/plans/active/devcontainer-git-spice-repo-init.md`のDecision Log D-7）。下の「変更は3行だけ」「コミットは1つ」「PR本文はChangesとTesting」という記述より、D-7を優先する。

## Brainstorming checklist state (stock items 1-5)

| # | 項目 | 状態 |
|---|------|------|
| 1 | プロジェクトの状況の調査 | 済み。「Project context」を参照。 |
| 2 | Visual Companionを使うかの判断 | 提案しない。見た目についての問いが無いため（シェルの3行の変更）。 |
| 3 | 確認の質問（1つずつ） | 不要。人間が、足す行、baseのPR、置き場所のルールを正確に指定し、残りはmayorのメモが決めている。laneが決めた点は、「Autonomous approval basis」に根拠とともに書く。 |
| 4 | 2〜3の案とトレードオフ、推奨 | 済み。「Approaches」を参照。 |
| 5 | 設計を節に分けて示す | 済み。「Design」を参照。 |

## Requested outcome

人間の依頼（2026-12-26 23:34 JST。`df-gpk`に引用）: openのPR #94（`chore/disable-git-spice-navigation-comment`。`spice.submit.navigationComment false`を足す）の上に、PRを1つ積む。そのPRで、`.devcontainer/postCreateCommand.sh`に次の3行を足す。

```bash
git-spice --no-prompt repo init --trunk main --remote origin
git config --local spice.experiment.merge true
git config --local spice.merge.method squash
```

この設定は、コンテナを作るたびに実行される。`--reset`を渡さないので、初期化済みのクローンで実行しても、追跡中のブランチを失ってはならない。一番上のブランチからdownstack submitして、1つのGitHub native stackにする（`--update-only --nav-comment=false`）。PRは、人間のレビューのためにopenのままにする。

## Constraints

- baseはPR #94のブランチ`chore/disable-git-spice-navigation-comment`（ローカルとoriginのheadは`eb88300`、baseは`main`、open、draftでない）。`main`からブランチを切らない。
- 変更は、`.devcontainer/postCreateCommand.sh`に3行を足すことだけ。#94の内容は変えない。
- `repo init`の行は、configの行より前、#94が足す設定の隣に置く。
- リポジトリの`git-spice-workflow` skillに従う。
  - ブランチは`<type>/<変更内容>`とし、`git-spice branch create --no-commit`で作ってから`git-spice commit create`でコミットする
  - コミットメッセージとPRの文章は英語で、bodyを付ける
  - PR本文のセクションはChangesとTesting
  - PRのタイトルと本文に日本語の文字を入れない
- pushの前にdry-runを行う。#94のブランチもpushされるなら、そのローカルブランチは、originの内容をrestackしただけのもの（patch-idが同じ）でなければならない。内容が違う、baseが変わる、レビュアーが足される、のどれかなら、pushせずに止めてmayorへ報告する。restackでconflictが起きたときも、解消せずに止める。
- git-spiceの認証: ghのtokenを、実行するコマンドだけに`GITHUB_TOKEN`として渡す（`GITHUB_TOKEN="$(gh auth token)" git-spice ...`）。保存しない。人間のログインを使わない。
- マージしない。PRはopenのままにする。
- ネットワークを使うgit・git-spice・読み取りだけのghのコマンドは、`$GC_CITY/assets/bin/net-retry`を通す（City rule 4）。

## Non-goals

- `repo init`の失敗（たとえばローカルの`main`が無い）を許すようにスクリプトを変えること。人間が行をそのまま指定しており、スクリプトは`set -eu`で動く。「Risks」を参照。
- スクリプトにコメントやほかの行を足すこと（「3行だけ」）。
- PR #94、dev-workflow-shared側の同じ変更（別のbeadとrig）、CI、`main`の上のほかのスタック（`ci/remove-pr-language-check`、`docs/openpencil-feature-df-d38if-2`、`feat/openpencil-feature`）を変えること。
- リポジトリのマージ手順を変えること。skillは引き続き`gh pr merge --squash`でマージする。この設定は、git-spice自身のmergeコマンドだけに効く。

## Project context (inspected)

- `.devcontainer.json`は、ワークスペースの根から`bash ./.devcontainer/postCreateCommand.sh`を実行する。スクリプトは`set -eu`で動く。
- #94のブランチでは、git-spiceブロックは次のとおり。
  ```bash
  echo 'Setting up git-spice...'
  # Stop git-spice from adding a stack navigation comment to pull requests.
  # .git/config is shared by every worktree, so setting it once here is enough.
  git config --local spice.submit.navigationComment false
  ```
  スクリプトの最後は、`echo 'Setting up Dev Container CLI...'`と`npm install -g @devcontainers/cli`。
- `.devcontainer/postCreateCommand.sh`は、dev-workflow-sharedから同期する共有ファイルではない（`.claude/shared-files.json`に載っていない）。
- このスクリプトを試すCIジョブは無い（`test.yaml`が試すのは`src/`の下のfeature）。`shellcheck`は手元に入っていない。
- git-spice 0.33.0。`repo init --help`には、次のように書かれている: "Re-run the command on an already initialized repository to change the trunk or remotes ... Re-run with --reset to discard all stored information and untrack all branches."
- ブレインストーミング中に、作業用リポジトリで確かめたこと（git-spice 0.33.0）
  - 最初のinit: rc=0
  - `branch create feat/a`、`feat/b`の後に同じフラグで再びinitするとrc=0で、`git-spice ls`には`feat/a` → `feat/b`が残る
  - 2つの`git config --local`のキーが残る
  - `origin`が届かないURLでもrc=0（initはネットワークを使わない）
  - ローカルの`main`が無い: rc=1、`not a branch: main`
  - gitリポジトリの外: rc=1

## Approaches

**A. 推奨: 3行を、人間が示した順のまま1つのまとまりとして、`echo 'Setting up git-spice...'`の直後、#94のコメントと設定の前に挿入する。**
- 利点: diffが純粋な3行の挿入になる。#94の行と、自分の設定のすぐ上にある#94のコメントに触れない。`repo init`がすべてのconfigの行より前に来る。
- 欠点: #94の設定には説明のコメントがあるのに、mergeの2つの設定には無い。変更を3行に限るため、受け入れる。

**B. `repo init`をechoの後に置き、mergeの2つの設定を#94の`navigationComment`の行の後に足す。**
- 利点: これも「設定の前にinit」の順を保つ。
- 欠点: #94のコメント（"Stop git-spice from adding a stack navigation comment..."）が3つの設定すべての上に来て、mergeの設定の説明のように読める。3行も分かれる。

**C. 説明のコメントや`|| echo`のfallbackを付けて挿入する。**
- 利点: 読みやすくなり、特殊な場合でもコンテナの作成が止まらない。
- 欠点: 「この3行だけ」を超え、人間が指定した行を変えてしまう。採らない。

## Design

### 1. スクリプトの変更

変更後の`.devcontainer/postCreateCommand.sh`のgit-spiceブロック:

```bash
echo 'Setting up git-spice...'
git-spice --no-prompt repo init --trunk main --remote origin
git config --local spice.experiment.merge true
git config --local spice.merge.method squash
# Stop git-spice from adding a stack navigation comment to pull requests.
# .git/config is shared by every worktree, so setting it once here is enough.
git config --local spice.submit.navigationComment false
```

ファイルのほかの部分は変えない。`--no-prompt`により、コンテナの作成中に入力を求めない。git-spiceのデータ（`refs/spice/data`）と`.git/config`は全worktreeで共有されるので、クローンごとに1回実行すれば足りる。

### 2. ブランチ、コミット、PR

- ブランチ: `chore/init-git-spice-in-post-create`。typeは#94と同じ`chore`。エンドユーザーには見えない開発環境の設定で、ほかに合うtypeが無い（buildでもciでもない）。`chore/disable-git-spice-navigation-comment`をcheckoutした状態で、`git-spice branch create --no-commit`で作る。skillに従い、先に`git-spice ls --all`を実行する。
- コミット: `git-spice commit create`で1つ作る。subjectは英語（例: `chore: initialize git-spice and enable squash merge in postCreateCommand.sh`）。bodyに理由を書く: 新しいコンテナごとにgit-spiceがすぐ使えるクローンが用意され、`--reset`が無いので再実行しても安全。skillが求めるとおり、コミットの前に日本語訳を示す。
- PR: タイトルはコミットのsubjectと同じ。本文のセクションは次のとおり。
  - Changes: 3行の最終状態と、それぞれがある理由。
  - Testing: 4節を参照。確かめられなかったことも書く。
  - baseは#94のブランチ。
- draftにしない: リポジトリの手順にdraftのルールは無く、#94もdraftではない。

### 3. submitの順序

1. 新しいブランチをcheckoutした状態で、pushの前にdry-runを行う。
   - `git-spice branch submit --dry-run --no-prompt --nav-comment=false`
   - `git-spice downstack submit --dry-run --update-only --nav-comment=false --no-prompt`
   #94のブランチがpushされるかを確かめる。されるなら、ローカルと`origin/chore/disable-git-spice-navigation-comment`の`git patch-id`を比べる（現在はどちらのSHAも`eb88300`）。
2. 新しいPRを作る。`--update-only`はPRを作らないので、これを先に行う: `git-spice branch submit --no-prompt --nav-comment=false`。タイトルと本文は2節のとおり、baseは#94のブランチ。
3. 新しい（一番上の）ブランチから、`git-spice downstack submit --update-only --nav-comment=false --no-prompt`を実行する。これで#94と新しいPRが1つのGitHub native stackになる。
4. 次のどれかが起きたら、それ以上pushせずに止め、mayorへ報告する。
   - patch-idの不一致
   - #94のbaseの変更
   - レビュアーの追加
   - restackのconflict
5. `GITHUB_TOKEN`は`gh auth token`から取り、コマンドごとに渡す。ネットワークを使うコマンドは`net-retry`で包む。

### 4. 確認（PRのTestingセクションに書く）

- `bash -n .devcontainer/postCreateCommand.sh`が通る。
- `git diff chore/disable-git-spice-navigation-comment`に出るのは足した3行だけで、git-spiceブロックでは`repo init`の行がすべての`git config`の行より前にある（`grep -n`）。
- 作業用のクローンで次を行う。
  1. initする
  2. 追跡されるブランチを2つ作る
  3. 3行をもう一度実行する
  4. `git-spice ls`でブランチがまだ追跡されていること、configのキーが設定されていることを確かめる
- 作業用のクローンで、`origin`に届かないときも`repo init`が成功することを確かめる。ネットワークが要らないことが分かる。
- 確かめていないこと。Testingセクションにもそう書く。
  - 実際のDev Containerのrebuild
  - shellcheck（手元に入っておらず、このスクリプトを試すCIジョブも無い）

### 5. エラーの扱い

`set -eu`は残す。`repo init`が失敗すると、スクリプトはDev Container CLIのインストールの前に止まり、エラーはpostCreateのログに出る。これが起きるのは2つの場合: ローカルの`main`ブランチが無い（たとえば、別のブランチのsingle-branch clone）か、ワークスペースがgitリポジトリでない。後者は、今ある`git config --local`の行がgitリポジトリの外で失敗するのと同じ。

## Acceptance criteria

1. 新しいブランチの親は`chore/disable-git-spice-navigation-comment`。その親とのdiffは、git-spiceブロックの中の、示された順の3行だけ。
2. `git-spice --no-prompt repo init --trunk main --remote origin`が、`git config --local spice.experiment.merge true`、`git config --local spice.merge.method squash`、`git config --local spice.submit.navigationComment false`より前にある。
3. #94のブランチの内容は変わらず（originとpatch-idが同じ）、そのPRのbaseは`main`のまま。
4. baseが#94のブランチの、新しいopenのPR（マージしていない）がある。タイトルと本文は英語で、日本語の文字が無く、コミット規約に従う。本文にChangesとTestingのセクションがある。
5. #94と新しいPRが、新しいブランチから`--update-only --nav-comment=false`でdownstack submitされ、GitHubで1つのnative stackとして表示される。
6. Testingセクションに次が書いてある。
   - 追跡中のブランチが残ることを示す、再初期化の確認
   - `bash -n`の結果
   - 確かめられなかったこと
7. tokenを保存しておらず、レビュアーを足していない。

## Risks

- ローカルの`main`が無いクローンでは、`set -eu`によりpostCreateが失敗するようになる。行をそのまま使うという制約により、受け入れる。必要ならPRのTestingか注記に書く。
- `spice.experiment.merge`は、git-spiceの実験的なコマンドを有効にする。git-spiceの今後の版で動作が変わるかもしれない。
- GitHub native stackの扱いは、git-spice 0.33.0の対応に依存する。downstack submitでnative stackにならなければ、止めてmayorへ報告する。

## Unresolved questions

なし。人間の回答は要らない。

## Autonomous approval basis

人間の依頼が、次を決めている。
- 足す行そのもの
- baseのPR
- 順序（設定の前にinit）
- submitのフラグ
- レビューまでで止めること

`df-gpk`にあるmayorのメモが、安全のために止まる条件、認証の扱い、確認の範囲を決めている。laneが決めたのは次の点。
- 置き場所（Approach A）
- コメントを付けないこと
- ブランチのtypeと名前
- draftにしないこと
- `--update-only`の前にPRを作ること

どれも、上の制約かリポジトリのskillから導かれる。要件を足すものは無い。

## Workflow note

setup lane `df-352`は`gc.outcome=fail`で閉じた。cityの`.gc/scripts`が読み取り専用で、`checks/design-review-approved.sh`を更新できなかったため。このlaneはそれでも動き、この候補をartifact rootの下に書いた。承認のゲートに影響するかもしれない。
