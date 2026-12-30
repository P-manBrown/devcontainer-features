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
    - path: docs/design/specs/devcontainer-git-spice-repo-init/design-candidate.md
      hash: sha256:670c0ec135785a5fc8e57128a0d1a15235edf894f0107ab5be39976facb74b18
      ids: [REQ-001, REQ-002, REQ-003, REQ-004, REQ-005, REQ-006, REQ-007, REQ-008, REQ-009, REQ-010, REQ-011]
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

# Requirements: `.devcontainer/postCreateCommand.sh`でgit-spiceのクローン設定を行う

- Workflow root: `df-2d7`（superpowers-build）。入力のwork bead: `df-gpk`
- 作成したlane: `df-a67`（requirements.write-requirements-spec）、iteration 1、attempt 1
- 承認済み設計: `docs/design/specs/devcontainer-git-spice-repo-init/design-candidate.md`（lane `df-ej7`が自律的に承認した）
- 設計文書の写し: なし。この文書は、すでにリポジトリのspecの置き場所（`docs/design/specs/`）にある。`docs/superpowers/specs/`にも置くと、リポジトリが使っていないディレクトリが増える。このlaneは何もコミットしない。
- 承認の後の変更: 要件・設計の候補・計画の3つの文書もPRに含めることを、後で決めた（`docs/design/plans/active/devcontainer-git-spice-repo-init.md`のDecision Log D-7）。REQ-004、REQ-006と、それに対応する受け入れ基準は、この決定に合わせてある。

## Coverage

| ID | 要件 | Status |
|----|------|--------|
| REQ-001 | 指定の3行を、1つのまとまりで、示された順に、`echo 'Setting up git-spice...'`の直後に挿入する | covered |
| REQ-002 | `repo init`は、すべての`git config --local spice.*`の行より前に来る | covered |
| REQ-003 | 初期化済みのクローンで設定を再実行しても、追跡中のブランチが残る（`--reset`なし） | covered |
| REQ-004 | ほかは変えない。変えるのはスクリプトの3行とこの変更の文書3つだけで、PR #94の内容とスクリプトの残りはそのまま | covered |
| REQ-005 | ブランチは`chore/init-git-spice-in-post-create`の1つ。PR #94のブランチの上に、git-spiceで作って積む | covered |
| REQ-006 | スクリプトの`chore:`コミットを1つと、文書の`docs:`コミット。どちらも英語。PRはリポジトリのPRのルールに従い、openで、draftでなく、マージしない | covered |
| REQ-007 | pushの前に、dry-runとpatch-idの確認を行う。止まる条件は下のとおり | covered |
| REQ-008 | PRを作ってから、`--update-only --nav-comment=false`でdownstack submitし、#94と新しいPRを1つのnative stackにする | covered |
| REQ-009 | 認証は、`gh auth token`から取った`GITHUB_TOKEN`をコマンドごとに渡す。何も保存しない。レビュアーを足さない | covered |
| REQ-010 | 確認を実行し、確かめたことと確かめていないことをPRのTestingセクションに書く | covered |
| REQ-011 | `set -eu`を残し、失敗時のfallbackを付けない。ローカルの`main`が無いときのリスクをPRに書く | covered |

## Problem Statement

新しいDev Containerのクローンは、git-spiceで初期化されておらず、git-spiceのmergeコマンドも設定されていない。各自が、`git-spice repo init`の実行とmergeの設定を手で行う必要がある。人間は、コンテナを作るたびに`.devcontainer/postCreateCommand.sh`がこれを行うよう依頼した（2026-12-26 23:34 JST。`df-gpk`に引用）。変更は、openのPR #94（`chore/disable-git-spice-navigation-comment`。`spice.submit.navigationComment false`を足す）の上に1つのPRとして積み、人間のレビューのためにopenのままにする。

## W6H

| 問い | 答え |
|------|------|
| Who | このリポジトリのDev Containerを作る開発者。変更は実装laneが行い、PRは人間がレビューする。 |
| What | `.devcontainer/postCreateCommand.sh`に3行を足す: `git-spice --no-prompt repo init --trunk main --remote origin`、`git config --local spice.experiment.merge true`、`git config --local spice.merge.method squash`。PRには、`docs/design/`の下の要件・設計の候補・計画も足す。 |
| When | 3行は、コンテナを作るたびに実行される（postCreate）。PRは今、openのPR #94の上に作る。 |
| Where | `.devcontainer/postCreateCommand.sh`のgit-spiceブロックと、`docs/design/`の下の文書3つ。ブランチは`chore/init-git-spice-in-post-create`で、親は`chore/disable-git-spice-navigation-comment`（この文書の作成時点で、ローカルとoriginのheadは`eb88300a7a03bf4d2c045b250c57a84dc045cbd2`、PRのbaseは`main`）。 |
| Why | 新しいコンテナごとに、git-spiceがすぐ使えるクローンが用意される。git-spice自身のmergeコマンドはsquash mergeになる。 |
| Which | 設計のApproach A: 3行を1つのまとまりとして、git-spiceのechoと、#94のコメントと設定の間に挿入する。Approach B（行を分ける）とApproach C（コメントやfallbackを足す）は採らない。 |
| How | `git-spice branch create --no-commit`、`git-spice commit create`、dry-run、PRを作る`git-spice branch submit`の順に行い、その後、新しいブランチから`git-spice downstack submit --update-only --nav-comment=false --no-prompt`を実行する。 |

## User Stories

- US-1: 開発者として、Dev Containerを作ったら、クローンがtrunk `main`、remote `origin`でgit-spice用に初期化されていてほしい。git-spiceをすぐに使えるようにするため。（REQ-001、REQ-002）
- US-2: すでにgit-spiceでブランチを追跡しているクローンを持つ開発者として、コンテナを作り直しても、それらのブランチが追跡されたままであってほしい。（REQ-003）
- US-3: 開発者として、git-spiceのmergeコマンドが有効で、squash mergeをするようになっていてほしい。リポジトリのsquash mergeに合わせるため。（REQ-001）
- US-4: レビューする人間として、#94の上に積まれたopenのPRが1つほしい。#94と1つのGitHub native stackになり、#94の内容が変わらないこと。スタック全体をレビューできるようにするため。（REQ-004〜REQ-008）

## Technical Stories

- TS-1: 新しいブランチで`.devcontainer/postCreateCommand.sh`のgit-spiceブロックを編集し、下のとおりにする。ファイルのほかの部分は変えない。（REQ-001、REQ-002、REQ-004）

  ```bash
  echo 'Setting up git-spice...'
  git-spice --no-prompt repo init --trunk main --remote origin
  git config --local spice.experiment.merge true
  git config --local spice.merge.method squash
  # Stop git-spice from adding a stack navigation comment to pull requests.
  # .git/config is shared by every worktree, so setting it once here is enough.
  git config --local spice.submit.navigationComment false
  ```

- TS-2: リポジトリの`git-spice-workflow` skillに従う。（REQ-005、REQ-006）
  1. `git-spice ls --all`を実行する。
  2. `chore/disable-git-spice-navigation-comment`をcheckoutし、`git-spice branch create chore/init-git-spice-in-post-create --no-commit`を実行する。
  3. `git-spice commit create`で、スクリプトの変更を1つのコミットにする。文書は別の`docs:`コミットにする。skillが求めるとおり、コミットの前にメッセージの日本語訳を示す。
- TS-3: pushの前に、2つのdry-runを実行する。#94のブランチもpushされるなら、ローカルとoriginの`git patch-id`を比べる。（REQ-007）
  - `git-spice branch submit --dry-run --no-prompt --nav-comment=false`
  - `git-spice downstack submit --dry-run --update-only --nav-comment=false --no-prompt`
- TS-4: 次の順でsubmitする。（REQ-008）
  1. `git-spice branch submit --no-prompt --nav-comment=false`でPRを作る。タイトルと本文はREQ-006のとおり、baseは#94のブランチ。`--update-only`はPRを作らないので、これを先に行う。
  2. 新しいブランチから、`git-spice downstack submit --update-only --nav-comment=false --no-prompt`を実行する。
- TS-5: ネットワークを使う`git`・`git-spice`・読み取りだけの`gh`のコマンドには、すべて前に`$GC_CITY/assets/bin/net-retry`を付ける（City rule 4）。tokenはそのコマンドだけに渡す。例: `GITHUB_TOKEN="$(gh auth token)" "$GC_CITY/assets/bin/net-retry" git-spice ...`。（REQ-009）

## Behavior Requirements

- REQ-001: スクリプトに、次の3行が、書かれたとおりに、連続した1つのまとまりとして、この順にある。場所は`echo 'Setting up git-spice...'`の直後、#94のコメント行`# Stop git-spice from adding a stack navigation comment to pull requests.`の直前。
  1. `git-spice --no-prompt repo init --trunk main --remote origin`
  2. `git config --local spice.experiment.merge true`
  3. `git config --local spice.merge.method squash`

  コメントやほかの行は一緒に足さない。
- REQ-002: git-spiceブロックで、`repo init`の行は、3つの`git config --local spice.*`の行（`spice.experiment.merge`、`spice.merge.method`、`spice.submit.navigationComment`）のすべてより前に来る。
- REQ-003: `repo init`の行は`--reset`を渡さない。初期化済みのクローンでgit-spiceブロックをもう一度実行するとexit 0になり、追跡中のブランチとその親がすべて残る。
- REQ-004: 新しいブランチと`chore/disable-git-spice-navigation-comment`のdiffは、スクリプトに足した3行（3 insertions、0 deletions）と、`docs/design/`の下の要件・設計の候補・計画の3つの文書だけ。#94のブランチのコミットと内容は変えず、#94のPRのbaseは`main`のまま。
- REQ-005: 新しいブランチの名前は`chore/init-git-spice-in-post-create`。#94のブランチをcheckoutした状態で`git-spice branch create --no-commit`で作り、git-spiceは親を`chore/disable-git-spice-navigation-comment`として追跡する。`main`からは切らない。
- REQ-006: コミットとPRの文章:
  - スクリプトの変更は、`git-spice commit create`で作ったちょうど1つのコミットにする。文書は別の`docs:`コミットにする。
  - スクリプトのコミットのsubjectは、typeが`chore`の英語のConventional Commit。例: `chore: initialize git-spice and enable squash merge in postCreateCommand.sh`。
  - そのbodyに理由を書く: 新しいコンテナごとに、git-spiceがすぐ使えるクローンが用意される。`--reset`を渡さないので、再実行しても安全。
  - PRのタイトルは、スクリプトのコミットのsubjectと同じ。
  - PRの本文は英語で、`Changes`セクション（最終状態。3行とそれぞれがある理由）、`Testing`セクション（REQ-010）、`Related Documents`セクション（計画とこの文書のパス）を持つ。
  - PRのタイトルと本文に、日本語の文字を入れない。
  - PRのbaseは#94のブランチ。PRはdraftでなく、openのままで、マージしない。
- REQ-007: pushの前に、TS-3の2つのdry-runを実行する。どちらかで#94のブランチがpushされると分かったら、ローカルの`chore/disable-git-spice-navigation-comment`と`origin/chore/disable-git-spice-navigation-comment`の`git patch-id --stable`が等しくなければならない。次のどれかなら、laneは止まり、それ以上pushせず、mayorへ報告する。
  - patch-idが違う
  - #94のPRのbaseが変わる
  - レビュアーが足される
  - restackでconflictが起きる。laneはconflictを解消しない。
- REQ-008: 先に`git-spice branch submit`でPRを作る（TS-4の手順1）。その後、新しいブランチから`git-spice downstack submit --update-only --nav-comment=false --no-prompt`を実行し、#94と新しいPRが1つのGitHub native stackとして表示される。そうならなければ、laneは止まり、mayorへ報告する。
- REQ-009: git-spiceの認証には`GITHUB_TOKEN="$(gh auth token)"`を使い、実行するコマンドだけに設定する。tokenを、ファイル、config、コマンドの後まで残る環境に書かない。人間のログインは使わない。どちらのPRにもレビュアーを足さない。
- REQ-010: 実装で次の確認を行い、それぞれの結果をPRのTestingセクションに書く。
  - `bash -n .devcontainer/postCreateCommand.sh`が通る。
  - `git diff chore/disable-git-spice-navigation-comment -- .devcontainer/postCreateCommand.sh`に出るのは足した3行だけで、`grep -n`では、`repo init`の行がgit-spiceブロックのすべての`git config`の行より前にある。
  - ローカルの`main`と`origin`のremoteを持つ、作業用のgitリポジトリで次を行う。
    1. `repo init`を実行する
    2. 追跡されるブランチを2つ作る
    3. 3行をもう一度実行する
    4. `git-spice ls`に、両方のブランチが親とともに残っていることを確かめる
    5. `git config --local --get spice.experiment.merge`が`true`、`git config --local --get spice.merge.method`が`squash`を返すことを確かめる
  - 作業用リポジトリで、`origin`が届かないURLを指していても`repo init`がexit 0になる。ネットワークが要らないことが分かる。
  - Testingセクションに、確かめていないことを書く: 実際のDev Containerのrebuildと、shellcheck（手元に入っておらず、このスクリプトを試すCIジョブも無い）。
- REQ-011: スクリプトは`set -eu`を残し、`||`のfallbackを足さない。PR（Testingか注記の行）に、受け入れたリスクを書く: クローンにローカルの`main`ブランチが無いと（たとえば、別のブランチのsingle-branch clone）、postCreateは`repo init`で止まるようになり、Dev Container CLIのインストールが実行されない。

## Example Mapping

**ルールR1: 3行は、echoの後、#94のコメントの前に、1つのまとまりとして挿入する（REQ-001、REQ-002、REQ-004）。**
- 例: 新しいブランチのgit-spiceブロックはTS-1のとおりで、#94のブランチに対する`git diff --stat -- .devcontainer/`は`1 file changed, 3 insertions(+)`を示す。
- 反例: `repo init`を`spice.submit.navigationComment`の後に置く、またはmergeの設定を#94の行の後に足す（Approach B）。不合格。
- 反例: 3行の上にコメントを足す（Approach C）。不合格。

**ルールR2: 再実行しても安全（REQ-003）。**
- 例: 作業用リポジトリで、`repo init`、`branch create feat/a`、`feat/b`の後に3行をもう一度実行するとexit 0になり、`git-spice ls`には`feat/a` → `feat/b`が残る。ブレインストーミング中に、git-spice 0.33.0で確かめた。
- 例: `origin`が届かないURLでも、`repo init`はexit 0。
- 反例: 行に`--reset`があると、追跡中のブランチが失われる。不合格。

**ルールR3: ローカルの`main`が無いクローンでは、postCreateが止まる（REQ-011）。**
- 例: `repo init`は`not a branch: main`でexit 1になり、`set -eu`がスクリプトを止め、エラーはpostCreateのログに出る。これは受け入れ、PRに書く。
- 例: gitリポジトリの外では、`repo init`はexit 1。今ある`git config --local`の行の動作と同じ。

**ルールR4: #94が変わっていないときだけpushする（REQ-007）。**
- 例: dry-runで#94のブランチがpushされると分かり、ローカルとoriginのpatch-idが同じ（この文書の作成時点ではどちらも`eb88300`）。続ける。
- 反例: patch-idが違う、またはdry-runにbaseの変更かレビュアーの追加が出る。止まり、何もpushせず、mayorへ報告する。
- 反例: restackのconflict。解消せずに止まり、mayorへ報告する。

**ルールR5: 1つのnative stack（REQ-008）。**
- 例: TS-4の後、GitHubで#94（baseは`main`）と新しいPR（baseは#94のブランチ）が1つのnative stackとして表示され、どちらのPRにもnavigation commentが無い。
- 反例: 新しいPRができる前に`downstack submit --update-only`を実行する。PRは作られないので、TS-4の順序が必要。

## Acceptance Criteria

1. AC-1（REQ-001、REQ-002、REQ-004）: `git diff chore/disable-git-spice-navigation-comment...chore/init-git-spice-in-post-create`で変わるのは、`.devcontainer/postCreateCommand.sh`と、`docs/design/`の下の文書3つだけ。スクリプトには、`echo 'Setting up git-spice...'`と#94のコメント行の間に、ちょうど3行が示された順で足されている。`grep -n`では、`repo init`の行番号がすべての`git config --local spice.`の行番号より小さい。
2. AC-2（REQ-003）: REQ-010の、作業用リポジトリでの再初期化の確認が通る。追跡中の両方のブランチが残り、2つのconfigのキーが`true`と`squash`を返す。
3. AC-3（REQ-004、REQ-007）: origin上の#94のブランチのpatch-idが、作業の前（headが`eb88300a7a03bf4d2c045b250c57a84dc045cbd2`の内容）と同じで、#94のPRのbaseは`main`のまま。
4. AC-4（REQ-005、REQ-006）: `git-spice ls`で、`chore/init-git-spice-in-post-create`の親が`chore/disable-git-spice-navigation-comment`になっている。親の上には、スクリプトの`chore:`コミットがちょうど1つと、文書の`docs:`コミットだけがある。
5. AC-5（REQ-006）: `chore/init-git-spice-in-post-create`から`chore/disable-git-spice-navigation-comment`への、openで、draftでなく、マージしていないPRが1つある。タイトルは`chore:`コミットのsubjectと同じ。本文は英語で、`Changes`・`Testing`・`Related Documents`のセクションがあり、日本語の文字が無い（読んで確かめる）。
6. AC-6（REQ-008）: 新しいブランチから`downstack submit --update-only --nav-comment=false --no-prompt`を実行し、#94と新しいPRが1つのGitHub native stackとして表示される。
7. AC-7（REQ-009）: どのファイルにもgit configにもtokenが無く、どちらのPRにも、この作業が足したレビュアーがいない。
8. AC-8（REQ-010、REQ-011）: Testingセクションに次が書いてある。
   - `bash -n`の結果
   - diffと順序の確認
   - 再初期化と、届かないremoteの確認
   - 確かめていないこと（Dev Containerのrebuild、shellcheck）
   - ローカルの`main`が無いときのリスク（Testingか注記の行）
9. AC-9（REQ-007）: REQ-007かREQ-008の止まる条件のどれかが起きたら、それ以上pushせず、mayorへ報告する。dry-run（TS-3）の間に止まったときは、PRを作らずに終わる。downstack submit（TS-4の手順2）で止まったときは、TS-4の手順1で作ったPRをopenのまま変えずに残す。どちらの場合も、回避策を試さない。

## Out Of Scope

- `repo init`の失敗を許すようにスクリプトを変えること（`||`のfallback、ブランチの有無の確認）。人間が行をそのまま指定しており、スクリプトは`set -eu`で動く。
- スクリプトに、コメントや、この3行以外の行を足すこと。
- PR #94の内容、タイトル、本文、baseを変えること。
- dev-workflow-shared側の同じ変更（#28の上のPR）。別のrigの別のbead。
- CIの変更、shellcheckの導入、`.devcontainer/postCreateCommand.sh`のテスト。
- `main`の上のほかのスタック（`ci/remove-pr-language-check`、`docs/openpencil-feature-df-d38if-2`、`feat/openpencil-feature`）。
- リポジトリのマージ手順を変えること。`git-spice-workflow` skillは引き続き`gh pr merge --squash`でマージする。この設定は、git-spice自身のmergeコマンドだけに効く。
- どちらかのPRをマージすること。
- この文書の写しを`docs/superpowers/specs/`に置くこと（冒頭を参照）。

## Open Questions

なし。人間の依頼が、次を決めている。
- 足す行そのもの
- baseのPR
- 順序
- submitのフラグ
- レビューまでで止めること

`df-gpk`にあるmayorのメモが、安全のために止まる条件、認証の扱い、確認の範囲を決めている。設計の承認（`df-ej7`）で、未解決の質問は見つからなかった。

workflowについての注記（要件ではない）: setup lane `df-352`は、cityの`.gc/scripts`が読み取り専用のため、`gc.outcome=fail`で閉じた。この要件には影響しない。
