---
schema: gc.build.requirements.v1
workflow:
  id: df-fbkl
  formula: build-basic
methodology:
  pack: gascity
  name: build-basic
producer:
  formula: build-basic
  stage: requirements
  attempt: 1
status: approved
trace:
  upstream:
    - path: beads/df-060s
      hash: bead:df-060s
      ids: [REQ-001, REQ-002, REQ-003, REQ-004, REQ-005, REQ-006, REQ-007]
    - path: beads/df-cuwu
      hash: bead:df-cuwu
    - path: .devcontainer.json
      hash: sha256:3e936849195b419060737ef0b90e2c8b9017445a9d67940efd1fe29f200239c0
    - path: .devcontainer-lock.json
      hash: sha256:fa717fee75bf3b5bcc0e3bf0b208d49066461a6762158279dc29bbd40fd3b276
    - path: src/claude-mem/devcontainer-feature.json
      hash: sha256:b7e03b87dff121b8b10480761ad4ccacec351308e5621bb6b4cc0b6250cbf1fb
    - path: src/claude-mem/NOTES.md
      hash: sha256:8e22bb119c9ccc5f0e1fe755572a5a74aaf44e749743f5ec0a1fafd747ebdf84
    - path: test/claude-mem/scenarios.json
      hash: sha256:304bceb6e62644eca454ffadfba4fceab5691d7baf32fb78e82084fed073a171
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
---

# Requirements: このリポジトリのDev ContainerでCodexからもclaude-memを使えるようにする

- Workflow root: `df-fbkl`（build-basic）。入力のconvoy: `df-cuwu`。入力のwork bead: `df-060s`
- 頼み（`df-060s`に引用、2027-01-02 00:53:27）: 「devcontainer-features で、`.devcontainer.json` の claude-mem の feature に、tascon-backend と同じく `"ide": "claude-code,codex-cli"` と `"provider": "by-source"` を指定し、Codex からも claude-mem を使えるようにしてください。」
- 対象: このリポジトリの根にある`.devcontainer.json`（このリポジトリ自身の開発用Dev Container）。`src/claude-mem/`のFeature本体ではない。
- この文書を書いた時点のHEAD: `e7c7837ae6a7e5179cc3f5917d6a5abfbc766f1d`（`main`）
- 計画の置き場所: `docs/design/plans/active/claude-mem-for-codex.md`

## Coverage

| ID | 要件 | Status |
| --- | --- | --- |
| REQ-001 | `.devcontainer.json`のclaude-memのFeatureに`ide`と`provider`の2つだけを指定する | covered |
| REQ-002 | `.devcontainer-lock.json`のclaude-memを、2つのoptionを持つ1.1.0に上げる。ほかのentryは変えない | covered |
| REQ-003 | by-sourceが要るclaude-codeとcodexのFeatureを残す。Featureを足さない | covered |
| REQ-004 | 変えるファイルは`.devcontainer.json`、`.devcontainer-lock.json`と、この変更の文書だけ | covered |
| REQ-005 | 実行できる確認（JSON、optionの値、lockのdigest、CIのscenario）を行い、その証拠をPRに書く | covered |
| REQ-006 | rebuildの後に人間が行うこと（ログインと、Codexから使えることの確かめ）をPRに書く | covered |
| REQ-007 | コミットとPRは、リポジトリの`git-spice-workflow` skillのルールに従い、`main`に向けた1つのPRにする | covered |

## Problem Statement

このリポジトリのDev Containerでは、claude-memのFeatureが`"ghcr.io/P-manBrown/devcontainer-features/claude-mem:1": {}`と、optionなしで指定されている。既定値は`ide=claude-code`、`provider=claude`なので、claude-memはClaude Codeにだけ登録され、Codexのセッションは記録されない。人間は、別のプロジェクト（tascon-backend）と同じ指定で、Codexからもclaude-memを使えるようにすることを頼んだ。

調べて分かった、頼みには書かれていない問題がある。`.devcontainer-lock.json`は、claude-memを`1.0.0`（`sha256:01abeec2277f2d4e58eab5eec42bf72f3b398cf32307f4141705b1f24f411bed`）に固定している。1.0.0の`ide`は`enum: ["claude-code", "codex-cli"]`で1つの値しか取らず、`provider`のoptionは無い（`git show 459f4ec:src/claude-mem/devcontainer-feature.json`）。カンマ区切りの`ide`と`provider`は、1.1.0（`c5b42f1`、#77）で入った。GHCRには`1.1.0`が公開されていて、タグ`1`と`1.1.0`はどちらも`sha256:baaf7f3f0026124514c272073ff6c2d28826aba47fb69dfcdf11e25a44b3526c`を指す（2027-01-02に匿名のGHCR APIで確かめた）。lockを上げないと、lockを使うDev Containerの実装は1.0.0を入れ、2つのoptionは効かないか、値が不正になる。

## W6H

| 問い | 答え |
| --- | --- |
| Who | このリポジトリのDev Containerで、Claude CodeとCodexの両方を使う開発者。変更は実装laneが行い、PRは人間がレビューする。 |
| What | `.devcontainer.json`のclaude-memのFeatureに`"ide": "claude-code,codex-cli"`と`"provider": "by-source"`を指定する。`.devcontainer-lock.json`のclaude-memのentryを1.1.0にする。 |
| When | 変更はDev Containerのrebuildで効く。コンテナの起動ごとに、claude-memのentrypointが両方のIDEを登録し、providerの振り分けを保存する。 |
| Where | リポジトリの根の`.devcontainer.json`と`.devcontainer-lock.json`。文書は`docs/design/specs/claude-mem-for-codex/`と`docs/design/plans/active/claude-mem-for-codex.md`。 |
| Why | Codexのセッションもclaude-memに記録し、CodexからもClaude Codeと同じ記憶を検索できるようにするため。by-sourceでは、Claude CodeのセッションはClaudeで、CodexのセッションはCodexで要約される。 |
| Which | 頼みに書かれた値をそのまま使う（`src/claude-mem/NOTES.md`の「Registering both IDEs」の例、`test/claude-mem/scenarios.json`の`with-by-source`と同じ指定）。ほかの組み合わせ（`provider=claude`、`provider=codex`）は採らない。 |
| How | JSONの2つの値を足し、lockのclaude-memのentryだけを1.1.0のdigestに書き換える。その後、REQ-005の確認を行い、結果をPRに書く。 |

## User Stories

- US-1: Codexを使う開発者として、Codexのセッションもclaude-memに記録され、Codexからも過去の記憶を検索できてほしい。Claude Codeと同じ記憶をCodexでも使えるようにするため。（REQ-001、REQ-002、REQ-003）
- US-2: Claude Codeを使う開発者として、今までどおりClaude Codeのセッションが記録され、Claudeで要約されてほしい。（REQ-001、REQ-003）
- US-3: レビューする人間として、変わるのがclaude-memの指定とそのlockだけで、ほかのFeatureのバージョンが一緒に変わらないPRがほしい。（REQ-002、REQ-004、REQ-007）
- US-4: rebuildする人間として、rebuildの後に自分で行うこと（ログイン）と、Codexから使えることを確かめる方法を、PRで知りたい。（REQ-005、REQ-006）

## Technical Stories

- TS-1: `.devcontainer.json`のclaude-memのentryを次のとおりにする。キーの参照`ghcr.io/P-manBrown/devcontainer-features/claude-mem:1`、Featureの並び、ほかのentry、インデント（スペース2つ）は変えない。（REQ-001、REQ-003、REQ-004）

  ```json
  "ghcr.io/P-manBrown/devcontainer-features/claude-mem:1": {
    "ide": "claude-code,codex-cli",
    "provider": "by-source"
  },
  ```

- TS-2: `.devcontainer-lock.json`のclaude-memのentryを次のとおりにする。ほかのentryのバイトは変えない。`devcontainer upgrade`をoptionなしで実行すると、ほかのFeature（たとえばclaude-codeの1.0.2から1.0.3）も上がるので、そのまま使わない。どの方法で書き換えるかは計画で決める。（REQ-002、REQ-004）

  ```json
  "ghcr.io/P-manBrown/devcontainer-features/claude-mem:1": {
    "version": "1.1.0",
    "resolved": "ghcr.io/p-manbrown/devcontainer-features/claude-mem@sha256:baaf7f3f0026124514c272073ff6c2d28826aba47fb69dfcdf11e25a44b3526c",
    "integrity": "sha256:baaf7f3f0026124514c272073ff6c2d28826aba47fb69dfcdf11e25a44b3526c"
  },
  ```

- TS-3: REQ-005の確認を、実装の手元で実行できるものについて行う。Dockerが無い環境では、コンテナのbuildと起動を行わず、それを確かめていないこととしてPRに書く。（REQ-005）
- TS-4: ネットワークを使う`git`・`git-spice`・読み取りだけの`gh`のコマンドの前には`$GC_CITY/assets/bin/net-retry`を付ける（City rule 4）。（REQ-005、REQ-007）

## Behavior Requirements

- REQ-001: `.devcontainer.json`の`features`の中の`ghcr.io/P-manBrown/devcontainer-features/claude-mem:1`のentryは、ちょうど2つのキーを持つ: `"ide": "claude-code,codex-cli"`と`"provider": "by-source"`（この順）。値は書かれたとおりで、空白を足さない。`version`のoptionは指定しない（既定の`latest`のまま）。Featureの参照（`:1`のメジャーバージョン）は変えない。
- REQ-002: `.devcontainer-lock.json`の`ghcr.io/P-manBrown/devcontainer-features/claude-mem:1`のentryは、`version`が`1.1.0`、`resolved`が`ghcr.io/p-manbrown/devcontainer-features/claude-mem@sha256:baaf7f3f0026124514c272073ff6c2d28826aba47fb69dfcdf11e25a44b3526c`、`integrity`が`sha256:baaf7f3f0026124514c272073ff6c2d28826aba47fb69dfcdf11e25a44b3526c`。実装の時点でGHCRの`1.1.0`のdigestがこれと違うなら、GHCRの値を使い、違ったことをPRに書く。lockのほかのentry（common-utils、git、git-spice、github-cli、bun、claude-code、codex、codebase-memory-mcp、rtk）は、1文字も変えない。
- REQ-003: `provider=by-source`は、Claude Code CLIとCodex CLIの両方を要る（`src/claude-mem/install.sh`の`by-source) needs_claude=true; needs_codex=true`）。`.devcontainer.json`の`ghcr.io/P-manBrown/devcontainer-features/claude-code:1`と`ghcr.io/P-manBrown/devcontainer-features/codex:3`は、今の指定（`{}`）のまま残す。Featureを足したり、消したりしない。
- REQ-004: `main`に対するPRのdiffで変わるのは、`.devcontainer.json`（足すのは2つのキーだけ）、`.devcontainer-lock.json`（claude-memのentryの3つの値だけ）と、`docs/design/`の下のこの変更の文書だけ。`src/`、`test/`、`README.md`、`.devcontainer/postCreateCommand.sh`、`.github/`は変えない。
- REQ-005: 実装で次の確認を行い、それぞれの結果と、確かめていないことを、PRのTestingセクションに書く。
  1. `.devcontainer.json`と`.devcontainer-lock.json`が、JSONとして読める（例: `python3 -m json.tool`か`jq`）。
  2. `jq`などで読んだclaude-memのentryが、REQ-001の2つのキーと値だけを持つ。
  3. GHCRに公開された1.1.0のFeatureのmetadata（OCIのlayerの中の`devcontainer-feature.json`か、manifestのannotation `dev.containers.metadata`）を読み、`ide`の2つの値がどちらも`claude-code`か`codex-cli`で、`provider`の`enum`に`by-source`があることを確かめる。
  4. GHCRの`1.1.0`のmanifestのdigestが、lockの`resolved`と`integrity`のdigestと同じ。
  5. `git diff main -- .devcontainer-lock.json`に、claude-memのentryの3行の変更だけが出る。
  6. PRのCI（`CI - Test Features`）の`claude-mem`のscenario、特に`with-by-source`（この変更と同じ指定）が通ったかを、PRに書く。これは`src/claude-mem`をテストするもので、公開された1.1.0そのものやこのリポジトリのDev Containerを試すものではないことも書く。
  7. 確かめていないこととして、少なくとも次を書く: このDev Containerのrebuildと起動、claude-memのentrypointの実行、Codexのフックの登録、Codexのセッションの記録と検索、Claude CodeとCodexのログイン。
- REQ-006: PRの本文に、rebuildの後に人間が行うことを書く。
  - remote user（`node`）で`codex login`を行う。by-sourceのCodexのproviderは、ファイルに保存されるChatGPTのログインを要り、API keyのログインは受け付けない（`src/claude-mem/NOTES.md`）。Codexの設定はcodexのFeatureのvolume（`codex-config-${devcontainerId}`）に残るので、同じvolumeを使うrebuildでは、もう一度ログインする必要はないはず。
  - Claude Codeがログインしたままであることを確かめる。
  - Codexから使えることを確かめる方法: `~/.claude-mem/settings.json`の`CLAUDE_MEM_PROVIDER_BY_SOURCE`が`{"claude":"claude","codex":"codex"}`であること、Codexにclaude-memが登録されていること、Codexのセッションの後にそのobservationがclaude-memに記録され、検索できること。
  - entrypointが失敗したときの直し方: 問題を直し、remote userで`/usr/local/share/claude-mem-init.sh`を実行し直すか、コンテナを再起動する（`src/claude-mem/NOTES.md`）。
- REQ-007: 作業は`main`から切った1つのブランチと、`main`に向けた1つのPRにする（City rule 1）。コミットのメッセージとPRのタイトル・本文は、リポジトリの`git-spice-workflow` skillのルール（Conventional Commitsのtypeの決め方と、文章の言語）に従う。PRはdraftでなく、openのままにし、マージしない。PRの本文には、`Changes`（2つのファイルの最終状態と、lockを上げる理由）、`Testing`（REQ-005）、rebuildの後に行うこと（REQ-006）、`Related Documents`（この文書と計画のパス）を書く。

## Example Mapping

**ルールR1: 指定は頼みの2つの値だけ（REQ-001、REQ-003）。**
- 例: claude-memのentryが`{"ide": "claude-code,codex-cli", "provider": "by-source"}`で、claude-code:1とcodex:3は`{}`のまま。合格。
- 反例: `"ide": "claude-code, codex-cli"`（空白あり）。Featureは空白を取り除くので動くが、頼みの値と違う。不合格。
- 反例: `"version": "15.17.1"`も足す、またはcodexのFeatureを消す。不合格。

**ルールR2: lockはclaude-memだけを1.1.0にする（REQ-002、REQ-004）。**
- 例: `git diff main -- .devcontainer-lock.json`が、claude-memの`version`・`resolved`・`integrity`の3行だけを変える。合格。
- 反例: `devcontainer upgrade`でclaude-codeも1.0.3に上がる。不合格。
- 反例: lockを変えず、1.0.0のまま。1.0.0には`provider`が無く、`ide`は1つの値だけなので、Codexから使えない。不合格。

**ルールR3: 確かめたことと確かめていないことを分けて書く（REQ-005、REQ-006）。**
- 例: Testingに、JSONの確認、公開された1.1.0のoptionの確認、digestの一致、CIの`with-by-source`の結果を書き、rebuildとログインとCodexでの記録は確かめていないと書く。合格。
- 反例: Dockerを使わずに「Codexから使える」と書く。確かめていないことを確かめたと書いているので不合格。

**ルールR4: ログインは人間が行う（REQ-006）。**
- 例: PRに、rebuildの後に`codex login`をChatGPTで行うことと、確かめる方法が書いてある。合格。
- 反例: `OPENAI_API_KEY`をcontainerEnvに足してログインを自動化する。スコープ外で、by-sourceのCodexのproviderはAPI keyを受け付けない。不合格。

## Acceptance Criteria

1. AC-1（REQ-001、REQ-003）: `jq '.features["ghcr.io/P-manBrown/devcontainer-features/claude-mem:1"]' .devcontainer.json`が、ちょうど`{"ide": "claude-code,codex-cli", "provider": "by-source"}`を返す。`jq '.features | keys'`が`main`と同じ10個のキーを返し、claude-code:1とcodex:3のentryは`{}`のまま。
2. AC-2（REQ-002）: `jq '.features["ghcr.io/P-manBrown/devcontainer-features/claude-mem:1"]' .devcontainer-lock.json`が、REQ-002の`version`・`resolved`・`integrity`を返し、そのdigestがGHCRの`1.1.0`のmanifestのdigestと同じ。
3. AC-3（REQ-002、REQ-004）: `git diff --stat main...HEAD`に出るのは、`.devcontainer.json`、`.devcontainer-lock.json`と、`docs/design/`の下のこの変更の文書だけ。`git diff main...HEAD -- .devcontainer.json`は、claude-memのentryの`{}`を2つのキーのオブジェクトにする変更だけを示す。`git diff main...HEAD -- .devcontainer-lock.json`は、claude-memの3行だけを変える。
4. AC-4（REQ-005）: PRのTestingセクションに、REQ-005の1〜6の確認の結果（実行したコマンドと出力の要点）と、7の確かめていないことが書いてある。CIの`with-by-source`が通っていない、または走っていないなら、そう書いてある。
5. AC-5（REQ-006）: PRの本文に、`codex login`（ChatGPTのログイン）と、Codexから使えることを確かめる3つの方法と、entrypointが失敗したときの直し方が書いてある。
6. AC-6（REQ-007）: `main`に向けた、openで、draftでなく、マージしていないPRが1つある。コミットとPRの文章は`git-spice-workflow` skillのルールに従っていて、本文に`Changes`・`Testing`・rebuildの後に行うこと・`Related Documents`がある。

## Out Of Scope

- `src/claude-mem/`のFeature本体の変更（install.sh、README、NOTES.md、テスト）と、Featureの新しいバージョンの公開。
- claude-mem以外のFeatureの指定やlockの更新（たとえば、lockのclaude-codeは1.0.2で、`src/claude-code`は1.0.3だが、上げない）。
- このリポジトリのDev Containerのrebuild、Claude CodeとCodexへのログイン、Codexでの記録と検索の実際の確かめ。これらはPRのマージの後に人間が行う（REQ-006）。
- ログインの自動化、API keyやtokenを`containerEnv`や`.devcontainer/postCreateCommand.sh`に足すこと。
- claude-memのweb UIの公開（`CLAUDE_MEM_WORKER_HOST`、`forwardPorts`）と、tascon-backendの設定のほかの部分の取り込み。
- tascon-backendのリポジトリの変更。

## Open Questions

- OQ-1: tascon-backendの`.devcontainer.json`は、このrigからは読めない（`rigs/`にはdevcontainer-featuresしか無い）。頼みに書かれた`ide`と`provider`の2つの値だけを「tascon-backendと同じ」指定とみなした。tascon-backendがほかのoption（`version`の固定など）やcontainerEnvも使っていても、この変更には入れない。違いがあれば、後で別に頼んでもらう。
- OQ-2: lockの更新の方法（手で3つの値を書き換えるか、`devcontainer upgrade --feature ... --target-version 1`などで1つのFeatureだけを更新するか）は、計画で決める。どちらでも、結果はREQ-002とAC-2・AC-3を満たさなければならない。
- OQ-3: Codexのログインがcodexのvolumeに残り、rebuildの後にもう一度ログインしなくてよいかは、このrigでは確かめていない。PRには「はず」として書き、人間がrebuildで確かめる。
- OQ-4: PRのCIの`with-by-source`が、upstreamのclaude-memの`latest`の変化やネットワークのせいで落ちることがある。そのときは、この変更（`.devcontainer.json`とlock）は`src/`を変えないので、落ちた理由と一緒にPRに書き、この作業では直さない。
