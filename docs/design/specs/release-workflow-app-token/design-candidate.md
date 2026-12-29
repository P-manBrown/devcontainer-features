# 設計の候補: release workflowでpushトリガーとGitHub App tokenを使う

- Build root bead: df-1or（superpowers-build）
- 依頼元: df-f6m（input convoy df-826）
- ブレインストーミングのlane bead: df-92n（iteration 1、attempt 1）
- 承認の方式: 自律
- 承認の状態: **承認済み**（自律、承認lane df-xpn）。元の承認の根拠は下に書く。
- 承認の後の変更: この文書は設計の時点の記録。要件・設計の候補・計画の3つの文書もPRに含めることは、後で決めた（`docs/design/plans/active/release-workflow-app-token.md`のDecision Log D-9）。下の「`release.yaml`だけを変える」「成果物をPRに含めない」という記述より、D-9を優先する。

## Superpowers checklist (items 1-5)

| # | 項目 | 状態 |
|---|------|------|
| 1 | プロジェクトの状況の調査 | 済み。`.github/workflows/release.yaml`（現在の版）、ほかのworkflow（`validate.yml`、`test.yaml`、`semantic-pull-request.yml`）、`.github/pull_request_template.md`、`src/`の構成（生成された`README.md`を持つfeatureのディレクトリ）、ブレインストーミングの`context.md`、依頼のbead df-f6mを読んだ。`actionlint`と`yamllint`は、設定もバイナリもリポジトリとdevcontainerに無い。 |
| 2 | Visual Companionを使うかの判断 | 提案しない。見た目についての問いが無いため。変更は、1つのYAMLファイルの4か所のテキスト編集。 |
| 3 | 確認の質問 | 不要。人間の依頼が、すべての値（トリガー、ブランチ、paths、actionのSHA、ステップのid、入力名、variableとsecretの名前、変えるenvと変えないenv）を文字どおりに指定している。mayorのメモが、baseのブランチ、範囲、PRの扱いを決めている。 |
| 4 | 複数の案とトレードオフ | 済み（「Approaches」の節）。 |
| 5 | 推奨する設計を節に分けて示す | 済み（「Design」の節）。 |

## Requested outcome

`main`へのPR（何の上にもスタックしない）で、`.github/workflows/release.yaml`だけを次のように変える。

1. `src/`の下のファイルが変わったとき、`main`への`push`でもworkflowを動かす。生成された`src/**/README.md`は除く。`workflow_dispatch`は残す。
2. `deploy`ジョブの最初のステップで、GitHub Appのinstallation tokenを作る（`actions/create-github-app-token@64ab729a6294000f5aa4a4bc0b73d1f32bc45510 # v3.3.0`、`id: app-token`、`app-id: ${{ vars.DOCS_APP_ID }}`、`private-key: ${{ secrets.DOCS_APP_PRIVATE_KEY }}`。dev-workflow-sharedの`sync.yml`と同じ形）。
3. `actions/checkout`に`token: ${{ steps.app-token.outputs.token }}`を渡す。
4. 「Create PR for Documentation」で、`env.GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}`を`GH_TOKEN: ${{ steps.app-token.outputs.token }}`に置き換える。「Publish Features」は`GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}`のままにする。

PRは人間のレビューのためにopenのままにし、マージしない。

## Constraints

- 変えるのは`.github/workflows/release.yaml`だけで、上の1〜4のほかは何も変えない（mayorの判断。df-f6mに記録）。
- baseは`main`。ほかのPRやスタックの上には積まない。
- PRは、リポジトリのルールと`git-spice-workflow` skillに従って作る（Conventional Commitsのtype、英語のタイトルと本文、PRテンプレートのセクション。draftにするかはskillに従う）。マージしない。
- `vars.DOCS_APP_ID`と`secrets.DOCS_APP_PRIVATE_KEY`の値を読もうとしない。
- actionは完全なコミットSHAで固定し、バージョンのコメントは指定どおりに付ける。

## Non-goals

- `actions/checkout@v3`や`devcontainers/action@v1`の更新、SHAでの固定。
- ジョブの`permissions`、`if: github.ref == 'refs/heads/main'`のガード、「Create PR for Documentation」のシェルの本体を変えること。
- 「Publish Features」をApp tokenに切り替えること。
- ほかのworkflow、docs、featureのソースに触れること。
- pushトリガーとApp tokenによるPRの作成が動くことを、PRの時点で証明すること（マージ後にしかできない）。

## Approaches

### A. 1〜4だけを文字どおりに行う最小の編集（推奨）

4か所の編集だけを行い、ほかの行はすべてバイト単位で残す（`generate-docs`の後の空白だけの行など、今ある空白の癖も含む）。

- 利点: 人間の指示とmayorの範囲のメモにちょうど合う。レビューする範囲が最も小さい。diffで確かめやすい。
- 欠点: すでに分かっている古さ（`checkout@v3`、タグで固定されたaction）が残る。

### B. 最小の編集に、ついでの強化を加える

`actions/checkout`を今のリリースに上げてSHAで固定し、`devcontainers/action`も固定し、空白を整理する。

- 利点: 1つのPRでより多くを直せる。
- 欠点: 「1〜4のほかは何も変えない」に反する。関心事が混ざり、レビューが大きくなる。採らない。古さは範囲外で、mayorへの提案にする（City rule 2）。

### C. すべてのステップでApp tokenを使う（Publish Featuresを含む）

- 利点: 認証情報が1つで済む。
- 欠点: 人間が明示的に禁じている（「Publish Features の GITHUB_TOKEN は変えない」）。Appに`packages: write`が無いおそれもある。採らない。

## Design

### Section 1 — トリガー

```yaml
on:
  workflow_dispatch:
  push:
    branches: [main]
    paths: ['src/**', '!src/**/README.md']
```

- `on:`の中の順序は見た目だけの問題。`workflow_dispatch:`を先頭に残し（今の行に触れない）、その後に`push:`を足す。
- GitHubは`paths`のパターンを順に評価する。最後の否定のパターンが生成されたREADMEを除くので、自動のdocs PRをマージしてもリリースは再び起動しない（ループの防止）。
- 今あるジョブのガード`if: github.ref == 'refs/heads/main'`は残す。`branches: [main]`とも矛盾しない。

### Section 2 — App tokenのステップ（`deploy`の最初のステップ）

```yaml
    steps:
      - uses: actions/create-github-app-token@64ab729a6294000f5aa4a4bc0b73d1f32bc45510 # v3.3.0
        id: app-token
        with:
          app-id: ${{ vars.DOCS_APP_ID }}
          private-key: ${{ secrets.DOCS_APP_PRIVATE_KEY }}
```

`name:`キーは足さない（依頼に無く、指定された形に合わせるため）。

### Section 3 — App tokenでのcheckout

```yaml
      - uses: actions/checkout@v3
        with:
          token: ${{ steps.app-token.outputs.token }}
```

効果: checkoutがApp tokenをgitの認証情報として保存するので、後の`git push origin "$branch"`はAppとして行われる。App tokenで行ったpushやPRは、`GITHUB_TOKEN`と違ってほかのworkflowを起動するので、docs PRでPRチェック（`validate.yml`、`semantic-pull-request.yml`、`test.yaml`）が動く。

### Section 4 — docs PRのステップのtoken

```yaml
      - name: Create PR for Documentation
        id: push_image_info
        env:
          GH_TOKEN: ${{ steps.app-token.outputs.token }}
        run: |
          ...unchanged...
```

`gh`は`GITHUB_TOKEN`より`GH_TOKEN`を優先して読むので、`gh pr create`はAppとして動く。「Publish Features」は`GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}`のままにする（ジョブのpermissionsの`packages: write`が要る）。

### Section 5 — 確認とPRの内容

- flowの中の確認: YAMLがparseできる（例: `python3 -c 'import yaml,sys; yaml.safe_load(open(sys.argv[1]))' .github/workflows/release.yaml`）。リポジトリを変えずに取得できれば`actionlint`を実行する（devcontainerには入っていない）。`git diff --stat`に`.github/workflows/release.yaml`だけが出る。diffが1〜4に合い、ほかに何も無い。
- PRの「Testing」: flowの中で行った確認と、マージ後の次の確認を挙げる。(a) `src/**`（README以外）に触れる`main`へのpushで、release workflowが始まる。(b) `src/**/README.md`だけに触れるpushでは始まらない。(c) docs PRをAppが作り、そのPRチェックが動く。(d) `workflow_dispatch`が引き続き動く。
- PRの「Notes」: `vars.DOCS_APP_ID`と`secrets.DOCS_APP_PRIVATE_KEY`がこのリポジトリに設定されていること、Appがcontentsとpull requestsの書き込み権限付きでインストールされていることを、人間が確認する必要がある（workerには確かめられない。値は読んでいない）。
- PRの「Related Documents」: `docs/design/...`の下のbuildの成果物は、このPRに含めない（範囲はrelease.yamlだけで、`docs/`はrigのチェックアウトでuntracked）。そのため、planのlaneがplanやspecのファイルを公開すると決めない限り、後のPRのlaneは`N/A`と書く。その決定はspecとplanのlaneが行うもので、この設計では決めない。

## Acceptance criteria

1. `git diff main -- . ':!.github/workflows/release.yaml'`が空。
2. `on:`に`workflow_dispatch:`と`push: { branches: [main], paths: ['src/**', '!src/**/README.md'] }`がある。
3. `deploy`の最初のステップが`actions/create-github-app-token@64ab729a6294000f5aa4a4bc0b73d1f32bc45510 # v3.3.0`で、`id: app-token`、`app-id: ${{ vars.DOCS_APP_ID }}`、`private-key: ${{ secrets.DOCS_APP_PRIVATE_KEY }}`を持つ。
4. `actions/checkout@v3`のステップに`with.token: ${{ steps.app-token.outputs.token }}`がある。
5. 「Create PR for Documentation」のenvは`GH_TOKEN: ${{ steps.app-token.outputs.token }}`だけで、`GITHUB_TOKEN`は無い。
6. 「Publish Features」のenvに`GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}`が残っている。
7. ジョブの`permissions`、`if:`のガード、`run:`のスクリプトが変わっていない。
8. ファイルをYAMLとしてparseできる（`actionlint`を実行したときは、それも通る）。
9. PRが`main`に対して開かれ、スタックせず、マージされずにopenのまま。Section 5のとおり、Testing（マージ後の確認）とNotes（人間によるvariableとsecretの確認）がある。

## Unresolved questions

作業を妨げるものは無い。妨げないものとして、次を記録する。

- PRをdraftにするか: PRを作るときに`git-spice-workflow` skillに従って決める。
- Related Documentsの行の値: 後のlaneが決める（Section 5を参照）。

## Autonomous approval basis

人間の依頼は、変える値をすべて文字どおりに指定している。df-f6mのmayorのメモは、範囲（release.yamlだけ）、base（`main`、スタックしない）、PRの扱い（open、マージしない、リポジトリのルール）、確認の分け方（flowの中のlintと、マージ後の確認。variableとsecretは人間が確認する）を決めている。人間の答えが要る設計上の選択は残っていない。これらの制約に合うのはApproach Aだけ。

## Out-of-scope observations

- `release.yaml`（と`validate.yml`）の`actions/checkout@v3`と`devcontainers/action@v1`は、タグで固定されていて、`checkout@v3`は古い。rigの`tech-debt-tracker`への提案としてmayorへ送り、ここでは変えない。
