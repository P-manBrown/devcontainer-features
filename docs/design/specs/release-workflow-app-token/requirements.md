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
      hash: sha256:0b15d3702b0bcd98b67b1a389cc6cfac3f9e72de01e1b6c73b97e9c3c6c1c4bf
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

# Requirements: release workflowをpushで動かし、GitHub App tokenを使う

- Workflow root: `df-1or`（superpowers-build）。依頼元: `df-f6m`（input convoy `df-826`）。
- 作成したlane: `df-4cv`（requirements.write-requirements-spec）、iteration 1、attempt 1。
- 承認済み設計: `docs/design/specs/release-workflow-app-token/design-candidate.md`のApproach A。lane `df-xpn`が自律的に承認した。
- 設計文書の写し: なし。この文書は、すでにリポジトリのspecの置き場所（`docs/design/specs/`）にある。`docs/superpowers/specs/`にも置くと、リポジトリが使っていないディレクトリが増える。このlaneは何もコミットしない。

## Coverage

| ID | 要件 | Status |
|----|------|--------|
| REQ-001 | `on:`に`workflow_dispatch:`を残し、`main`への`push`を足す。対象は`src/**`で、`src/**/README.md`は除く | covered |
| REQ-002 | `deploy`の最初のステップでApp tokenを作る。actionのSHA、id、入力は指定どおり | covered |
| REQ-003 | `actions/checkout@v3`に`token: ${{ steps.app-token.outputs.token }}`を渡す | covered |
| REQ-004 | 「Create PR for Documentation」はApp tokenの`GH_TOKEN`を使い、`GITHUB_TOKEN`を持たない | covered |
| REQ-005 | 「Publish Features」は`GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}`のまま | covered |
| REQ-006 | ほかは変えない。変えるのは`release.yaml`とこの変更の文書3つだけで、`release.yaml`のほかの行はバイト単位で同じ | covered |
| REQ-007 | flowの中の確認: YAMLのparse、取得できれば`actionlint`、diffの確認 | covered |
| REQ-008 | `main`から切った`ci`ブランチを1つ（スタックしない）。`release.yaml`の`ci:`コミットを1つと、文書の`docs:`コミット。英語のPRを1つ、openで、draftでなく、マージしない | covered |
| REQ-009 | PRのTestingに、flowの中で行った確認と、マージ後に行う確認を書く | covered |
| REQ-010 | PRのNotesで、App、variable、secretの確認を人間に頼む。値は読まない | covered |

## Problem Statement

`.github/workflows/release.yaml`は、誰かが手動で起動したとき（`workflow_dispatch`）にしか動かない。また、生成したdocsのブランチのpushとdocs PRの作成に`GITHUB_TOKEN`を使っている。`GITHUB_TOKEN`で行ったpushやPRでは、GitHubがほかのworkflowを起動しないので、自動のdocs PRではPRチェックが動かない。人間は、次の4点を変える`main`へのPRを1つ作るよう依頼した（2026-12-27 00:07 JST、`df-f6m`に引用）。

1. `src/`を変える`main`へのpushでも、workflowを動かす。生成されたREADMEは対象にしない。
2. workflowでGitHub App tokenを作る。
3. checkoutでそのtokenを使う。
4. docs PRのステップでそのtokenを使う。

PRは、人間がレビューするまでopenのままにする。

## W6H

| 問い | 答え |
|------|------|
| Who | このリポジトリのfeatureをリリースするメンテナー。変更は実装laneが行い、PRは人間がレビューする。docsのブランチのpushとdocs PRの作成は、`vars.DOCS_APP_ID` / `secrets.DOCS_APP_PRIVATE_KEY`のGitHub Appが行う。 |
| What | `.github/workflows/release.yaml`への4か所の編集（REQ-001〜REQ-004）。PRには、`docs/design/`の下の要件・設計の候補・計画も足す。ほかは変えない（REQ-005、REQ-006）。 |
| When | マージ後は、`src/`の下のREADME以外のファイルを変える`main`へのpushのたびにworkflowが動く。手動でも引き続き起動できる。PRは今作る。 |
| Where | `.github/workflows/release.yaml`と、`docs/design/`の下の文書3つ。PRは`main`（現在は`53ae47f`）から切った新しいブランチで、baseは`main`。 |
| Why | featureが変わると、リリースが自動で始まるようになる。docs PRをAppが作るので、PRチェック（`validate.yml`、`semantic-pull-request.yml`、`test.yaml`）が動く。`src/**/README.md`を除くので、docs PRをマージしても次のリリースは始まらない。 |
| Which | 設計のApproach A（4か所の編集を文字どおりに行う）。Approach B（ほかのactionの更新や固定、空白の整理も行う）とApproach C（「Publish Features」にもApp tokenを使う）は採らない。 |
| How | ファイルを編集し、REQ-007の確認を行う。その後、リポジトリの`git-spice-workflow` skillに従ってコミット、push、PRの作成を行う（REQ-008）。PRの本文はREQ-009とREQ-010のとおりにする。 |

## User Stories

- US-1: メンテナーとして、`src/`の下のfeatureの変更を`main`にマージしたら、release workflowが自動で始まってほしい。手動で起動せずに済むようにするため。（REQ-001）
- US-2: メンテナーとして、自動のdocs PR（`src/**/README.md`だけを変える）をマージしても、次のリリースが始まらないでほしい。リリースがループしないようにするため。（REQ-001）
- US-3: メンテナーとして、自動のdocs PRのpushと作成をGitHub Appが行ってほしい。ほかのPRと同じようにPRチェックが動くようにするため。（REQ-002、REQ-003、REQ-004）
- US-4: メンテナーとして、featureの公開では、ジョブの`packages: write`を持つ`GITHUB_TOKEN`を使い続けてほしい。GHCRへの公開がこれまでどおり動くようにするため。（REQ-005）
- US-5: レビューする人間として、この4か所の編集とそれを説明する文書だけの、`main`への小さなPRが1つほしい。TestingとNotesには、マージ後に確かめることと、自分が確認すべきことを書いてほしい。安全にレビューとマージができるようにするため。（REQ-006〜REQ-010）

## Technical Stories

- TS-1: `.github/workflows/release.yaml`を編集し、編集後に下の部分がこのとおりになるようにする。ここに示していない行は、今のバイトのまま残す。`generate-docs: "true"`の次の、スペース10個だけの22行目も残す。「Create PR for Documentation」の`run:`の本体も変えない。（REQ-001〜REQ-006）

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

  足す行と置き換える行は、`push:`のブロック（3行追加）、App tokenのステップとその後の空行1つ（6行追加）、checkoutの`with:`と`token:`（2行追加）、docs PRのenvの行（1行置き換え）だけ。したがって、`git diff --numstat main -- .github/workflows/release.yaml`は`12	1`になる。
- TS-2: コミットの前に、編集したファイルに対してREQ-007の確認を行う。
- TS-3: リポジトリの`git-spice-workflow` skillに従う。
  1. `main`から、`git-spice branch create --no-commit`で新しいブランチを1つ作る。
  2. `git-spice commit create`で、`release.yaml`を1つの`ci:`コミットにし、`docs/design/`の下の文書を別の`docs:`コミットにする。skillのルールどおり、コミットの前に各メッセージの日本語訳を示す。
  3. ブランチを、`main`への1つのPRとしてsubmitする。

  ネットワークを使う`git`、`git-spice`、読み取りだけの`gh`のコマンドには、すべて前に`$GC_CITY/assets/bin/net-retry`を付ける（City rule 4）。（REQ-008）

## Behavior Requirements

- REQ-001: `on:`には次の2つだけがある。
  - `workflow_dispatch:`。今の行のまま。
  - `push:`。その直後に足す。`branches: [main]`と`paths: ['src/**', '!src/**/README.md']`を持ち、パターンはこの順にする。

  否定のパターンが最後にあるので、`src/**/README.md`に当たるファイルだけを変えるpushでは、workflowは動かない。
- REQ-002: `jobs.deploy.steps`の最初の項目は次のとおり。
  - `uses: actions/create-github-app-token@64ab729a6294000f5aa4a4bc0b73d1f32bc45510 # v3.3.0`。SHAとコメントはこのとおりにする。
  - `id: app-token`
  - `with.app-id: ${{ vars.DOCS_APP_ID }}`
  - `with.private-key: ${{ secrets.DOCS_APP_PRIVATE_KEY }}`

  `name:`キーと、ほかの入力は持たない。
- REQ-003: `actions/checkout@v3`のステップは2番目のままにする。版は変えない。`with.token: ${{ steps.app-token.outputs.token }}`を持ち、ほかの入力は持たない。
- REQ-004: 「Create PR for Documentation」のenvは、`GH_TOKEN: ${{ steps.app-token.outputs.token }}`だけにする。このステップから`GITHUB_TOKEN`を無くす。ステップの`name`、`id`、`run`の本体は変えない。
- REQ-005: 「Publish Features」は、`env.GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}`を含めて変えない。App tokenは使わない。
- REQ-006: ほかは変えない。
  - `git diff --name-only main...<new branch>`に出るのは、`.github/workflows/release.yaml`と、この変更の文書3つだけ。文書は`docs/design/plans/active/release-workflow-app-token.md`、`docs/design/specs/release-workflow-app-token/design-candidate.md`、`docs/design/specs/release-workflow-app-token/requirements.md`。
  - `release.yaml`で足す行と消す行は、TS-1に挙げたものだけ。workflowの`name`、ジョブの`if:`のガード、`runs-on`、`permissions`（`contents: write`、`pull-requests: write`、`packages: write`）、`devcontainers/action@v1`、`actions/checkout@v3`、空白だけの22行目、`run:`の本体は、どれも変えない。
  - ほかのworkflow、ほかのdocs、featureのソースは変えない。
- REQ-007: コミットの前に、実装laneが編集したファイルに対して次の確認を行う。
  1. YAMLのparse: `python3 -c 'import sys, yaml; yaml.safe_load(open(sys.argv[1]))' .github/workflows/release.yaml`がexit 0になる（PyYAML 6.0.3が使える）。
  2. 構造の確認: スクリプトでYAMLを読み込み、REQ-001〜REQ-005をフィールドごとに確かめる。PyYAMLは`on`キーを真偽値の`True`として読むので、スクリプトは`True`（または`'on'`）を探す。
  3. `actionlint`: リポジトリもdevcontainerも変えずに、リリース済みのバイナリをリポジトリの外の作業用ディレクトリに取得できるときだけ行う。今は入っていない。実行したときは、このファイルについてエラーを報告しない。取得できないときは、実行しなかったことをPRに書く。
  4. diffの確認: `git diff --name-only main -- .github`と`git diff --numstat main -- .github`がREQ-006とTS-1に合う。`git status --short`で、`release.yaml`のほかにステージまたは変更されたファイルが無い（`docs/design/`の下の文書はuntrackedのままでもよい。別にコミットする。REQ-008を参照）。
- REQ-008: ブランチ、コミット、PR。
  - git-spiceで`main`から新しいブランチを1つ切り、親を`main`として追跡する。ほかのブランチやPRの上には積まない。名前は`ci/`で始め、skillの命名ルールに従う。
  - コミットはすべて`git-spice commit create`で作る。`release.yaml`の変更は、ちょうど1つの`ci:`コミットに入れる。`docs/design/`の下の文書3つの追加と修正は、別の`docs:`コミットにする。`ci:`コミットのsubjectは、typeが`ci`の英語のConventional Commitにする。typeを`ci`にするのは、そのコミットがGitHub Actionsの設定だけを変え、SemVerに影響しないため（skillの「type判断基準」）。例: `ci: run release on push to main and use a GitHub App token for the docs PR`。bodyには理由を書く。featureが変わるとリリースが自動で始まること、Appが作るdocs PRではPRチェックが動くことの2つ。
  - PRのタイトルは`ci:`コミットのsubjectと同じにし、リポジトリのPRタイトルのチェックに通るようにする。
  - PRの本文は英語で書き、日本語の文字を含めない（読んで確かめる）。`.github/pull_request_template.md`の次のセクションを使う。
    - `Summary`
    - `Changes`: 4か所の編集の最終状態とそれぞれの理由、足した文書を書く。開発の経緯は書かない。
    - `Testing`: REQ-009を参照。
    - `Related Documents`: `- ✅ Plan: docs/design/plans/active/release-workflow-app-token.md`と`- Spec: docs/design/specs/release-workflow-app-token/requirements.md`。このPRでplanが終わるので、Plan行に✅を付ける。
    - `Notes`: REQ-010を参照。

    関連するissueは無いので、`Related Issues`は省く。
  - PRのbaseは`main`。draftにしない（人間がレビューできる状態を求めており、skillにもdraftのルールが無い）。レビュアーは足さない。openのままにし、マージしない。
- REQ-009: PRのTestingには次を書く。
  - REQ-007の確認のうち、行ったものとその結果
  - 行わなかったものとその理由（例: `actionlint`を取得できなかった）
  - マージ後にしかできない、次の確認
    - (a) `src/`の下のREADME以外のファイルを変える`main`へのpushで、このworkflowが始まる
    - (b) `src/**/README.md`だけを変える`main`へのpushでは始まらない
    - (c) docs PRをGitHub Appが作り、そのPRチェックが動く
    - (d) `workflow_dispatch`による手動の実行が引き続き動く
- REQ-010: PRのNotesには、マージの前か直後に人間が次の3つを確認する必要があると書く。
  - `vars.DOCS_APP_ID`がこのリポジトリに設定されている
  - `secrets.DOCS_APP_PRIVATE_KEY`がこのリポジトリに設定されている
  - Appがこのリポジトリにインストールされ、contentsとpull requestsへの書き込み権限を持っている

  これらはworkerには確かめられなかった。実装laneは、variableやsecretの値を、APIでもほかの方法でも読もうとしない。

## Example Mapping

**Rule R1: pushトリガーは、生成されたREADMEを無視する（REQ-001）。**
- 例: `src/git-spice/install.sh`を変える`main`へのマージで、workflowが始まる。
- 例: `src/git-spice/install.sh`と`src/git-spice/README.md`を変える`main`へのマージで、workflowが始まる。README以外のパスが1つ当たるため。
- 反例: `src/*/README.md`だけを変える自動のdocs PRをマージしても、workflowは始まらない。`'!src/**/README.md'`が無いか、`'src/**'`より前にあると始まってしまい、不合格になる。
- 反例: `main`以外のブランチへのpushでは始まらない（`branches: [main]`）。ジョブの`if:`のガードも残る。

**Rule R2: App tokenは最初に作り、checkoutとdocs PRだけで使う（REQ-002〜REQ-005）。**
- 例: ステップの順序は、App tokenのステップ、`token`を渡すcheckout、`GITHUB_TOKEN`を使う「Publish Features」、`GH_TOKEN`を使う「Create PR for Documentation」。`git push origin "$branch"`はcheckoutが保存したAppの認証情報を使い、`gh pr create`は`GH_TOKEN`を読む。
- 反例: App tokenのステップをcheckoutの後に置く。checkoutの時点で`steps.app-token.outputs.token`が空になり、不合格。
- 反例: 「Publish Features」をApp tokenに切り替える（Approach C）。不合格。
- 反例: docs PRのステップで、`GH_TOKEN`の横に`GITHUB_TOKEN`を残す。不合格（REQ-004は`GH_TOKEN`だけと定めている）。

**Rule R3: 最小のdiff（REQ-006）。**
- 例: `git diff --numstat main -- .github`に`12	1	.github/workflows/release.yaml`だけが出て、ほかのファイルは出ない。
- 反例: `actions/checkout@v3`をv4に上げる、SHAで固定する、または22行目の行末の空白を消す（Approach B）。不合格。

**Rule R4: マージ前に確かめられることと、確かめられないこと（REQ-007、REQ-009、REQ-010）。**
- 例: YAMLのparseと構造の確認がflowの中で通り、Testingに書かれている。マージ後の確認(a)〜(d)は、これから行うこととして挙げられている。
- 例: `actionlint`を取得できない。Testingに、実行しなかったこととその理由を書き、PRはそのまま進める。
- 反例: laneがGitHub APIを呼び、`vars.DOCS_APP_ID`やsecretの値を読む。不合格（REQ-010）。

## Acceptance Criteria

1. AC-1（REQ-006）: `git diff --name-only main...<new branch>`に出るのは、`.github/workflows/release.yaml`とREQ-006に挙げた文書3つだけ。`git diff --numstat`は、`release.yaml`について`12	1`になる。
2. AC-2（REQ-001）: parseしたYAMLで、`on`のキーは`workflow_dispatch`と`push`だけ。`on.push`は`{branches: [main], paths: ['src/**', '!src/**/README.md']}`と等しい。
3. AC-3（REQ-002）: `jobs.deploy.steps[0]`の`uses`は`actions/create-github-app-token@64ab729a6294000f5aa4a4bc0b73d1f32bc45510`と等しく、元の行は` # v3.3.0`で終わる。`id: app-token`を持ち、`with`は`{app-id: '${{ vars.DOCS_APP_ID }}', private-key: '${{ secrets.DOCS_APP_PRIVATE_KEY }}'}`と等しい。`name`は無い。
4. AC-4（REQ-003）: `jobs.deploy.steps[1]`は`uses: actions/checkout@v3`で、`with`は`{token: '${{ steps.app-token.outputs.token }}'}`と等しい。
5. AC-5（REQ-004）: 「Create PR for Documentation」というステップの`env`は`{GH_TOKEN: '${{ steps.app-token.outputs.token }}'}`と等しく、`run`の文字列は`main`と同じ。
6. AC-6（REQ-005、REQ-006）: 「Publish Features」というステップは、`env.GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}`を含めて`main`と同じ。ジョブの`if`、`runs-on`、`permissions`も`main`と同じ。
7. AC-7（REQ-007）: YAMLのparseと構造の確認が通る。`actionlint`は、通るか、実行しなかったことが理由とともに書かれている。
8. AC-8（REQ-008）: git-spiceが新しい`ci/`ブランチを、`main`を親として追跡している。`main`の上に`ci:`コミットがちょうど1つあり、ほかのコミットは、REQ-006に挙げた文書だけを変える`docs:`コミット。そのブランチから`main`へのPRが1つあり、openで、draftでなく、マージされていない。この作業で足したレビュアーはいない。タイトルは`ci:`コミットのsubjectと同じ。本文は英語で、日本語の文字が無く、REQ-008に挙げたテンプレートのセクションがある。`Related Documents`には、planのパス（✅付き）とspecのパスがある。
9. AC-9（REQ-009、REQ-010）: PRのTestingに、flowの中の確認の結果と、マージ後の確認(a)〜(d)がある。Notesで、variable、secret、Appのインストールと権限の確認を人間に頼んでいる。

## Out Of Scope

- `actions/checkout@v3`や`devcontainers/action@v1`の更新、SHAでの固定。このファイルでも`validate.yml`でも行わない。rigの`tech-debt-tracker`への提案として、mayorへ送ってある。
- ジョブの`permissions`、`if:`のガード、workflowの`name`、「Create PR for Documentation」の`run:`の本体を変えること。
- 「Publish Features」にApp tokenを使うこと。
- 空白だけの行を消すことや、ほかの空白や書式の整理。
- ほかのworkflow、この変更の文書3つ以外のdocs、featureのソース、devcontainerに触れること。
- `vars.DOCS_APP_ID`、`secrets.DOCS_APP_PRIVATE_KEY`、Appのインストールを設定すること、または値を読むこと。
- pushトリガーとApp tokenによるPRの作成が動くことを、マージ前に証明すること（代わりに、マージ後の確認として挙げる）。
- PRのマージ。
- このspecの写しを`docs/superpowers/specs/`に置くこと（冒頭を参照）。

## Open Questions

なし。`df-f6m`の人間の依頼は、変える値のすべて、base（`main`、スタックしない）、レビュー待ちで終えることを、文字どおりに指定している。`df-f6m`のmayorのメモは、範囲（変えるソースのファイルは`release.yaml`だけ）、PRの扱い、確認の分け方を決めている。設計に記録されていた2つの問いは、ここで決める。
- draftにするか: しない。人間がレビューできる状態のPRを求めており、skillにもdraftのルールが無い（REQ-008）。
- Related Documents: PRに含めるので、planとこのspecのパスを書く。Gas Cityのbuildの流れは、要件・設計の候補・計画をPRに入れる（REQ-008）。

workflowについてのメモ（要件ではない）: `git-spice-workflow` skillはリポジトリにPRテンプレートが無いと書いているが、`.github/pull_request_template.md`は存在する。このspecはテンプレートのファイルに従う。この食い違いはこのPRの範囲外で、tech-debtの提案としてmayorへ送る。
