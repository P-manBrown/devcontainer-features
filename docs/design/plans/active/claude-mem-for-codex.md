---
schema: gc.build.plan.v1
workflow:
  id: df-fbkl
  formula: build-basic
methodology:
  pack: gascity
  name: build-basic
producer:
  formula: build-basic
  stage: plan
  attempt: 1
status: approved
trace:
  upstream:
    - path: docs/design/specs/claude-mem-for-codex/requirements.md
      hash: sha256:f6f43e5c76f3ef4975fa1876c52914f6c881dac3e345f72b4607fc781efddf43
      ids: [REQ-001, REQ-002, REQ-003, REQ-004, REQ-005, REQ-006, REQ-007]
    - path: .devcontainer.json
      hash: sha256:3e936849195b419060737ef0b90e2c8b9017445a9d67940efd1fe29f200239c0
    - path: .devcontainer-lock.json
      hash: sha256:fa717fee75bf3b5bcc0e3bf0b208d49066461a6762158279dc29bbd40fd3b276
    - path: beads/df-060s
      hash: bead:df-060s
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

# このリポジトリのDev ContainerでCodexからもclaude-memを使えるようにする 実装plan

Spec: docs/design/specs/claude-mem-for-codex/requirements.md

> **For agentic workers:** このplanは、Gas Cityの実装bead（`### Task N`ごとに1つのbead）を通して実行する。Taskは1つだけである。ステップの進み具合はチェックボックス（`- [ ]`）で追跡する。Taskはfeatureブランチへのローカルのコミットで終わる。push、PRの作成、PRの本文は、workflowのpublishのステップが行う。

**Goal:** リポジトリの根の`.devcontainer.json`で、claude-memのFeatureに`"ide": "claude-code,codex-cli"`と`"provider": "by-source"`を指定し、`.devcontainer-lock.json`のclaude-memのentryだけを、この2つのoptionを持つ1.1.0に上げる。

**Architecture:** 変えるのはJSONの2つのファイルだけ。`.devcontainer.json`はclaude-memのentryの`{}`を2つのキーのオブジェクトにする。`.devcontainer-lock.json`はclaude-memのentryの`version`・`resolved`・`integrity`の3つの値だけを手で書き換える。`devcontainer upgrade`は使わない（Decision Logの2027-01-02）。

**Tech Stack:** JSON、dev container Featureのlockファイル、`jq`、`python3 -m json.tool`、`curl`（GHCRの匿名のregistry API）、git-spice。

- planの作成: 2027-01-02、planステップdf-hmbv（workflow root df-fbkl）、iteration 1、attempt 1。
- 入力: 要件`docs/design/specs/claude-mem-for-codex/requirements.md`（承認済み）。入力のwork bead`df-060s`。
- このplanを書いた時点のHEAD: `e7c7837ae6a7e5179cc3f5917d6a5abfbc766f1d`（`main`）。

## Summary

作業を再開するときの現在地（2027-01-02）: planを書き、plan-review（df-u4v2）で直した段階で、実装はまだしていない。Task 1を行えばよい。

頼み（`df-060s`）は、このリポジトリ自身の開発用Dev Container（根の`.devcontainer.json`）で、claude-memのFeatureにtascon-backendと同じ`"ide": "claude-code,codex-cli"`と`"provider": "by-source"`を指定し、Codexからもclaude-memを使えるようにすることである。`src/claude-mem/`のFeature本体は変えない。

頼みに書かれていない必要な変更が1つある。`.devcontainer-lock.json`はclaude-memを1.0.0に固定していて、1.0.0には`provider`が無く、`ide`は1つの値しか取らない。2つのoptionは1.1.0で入ったので、lockのclaude-memのentryを1.1.0に上げる。ほかのFeatureのlockは1文字も変えない。

| ファイル | 変更 | Task |
|------|------|------|
| `.devcontainer.json` | claude-memのentryの`{}`を`{"ide": "claude-code,codex-cli", "provider": "by-source"}`にする | Task 1 |
| `.devcontainer-lock.json` | claude-memのentryの`version`・`resolved`・`integrity`を1.1.0の値にする | Task 1 |

ブランチは1つ（`build/claude-mem-for-codex`、`main`から切る）、PRは1つ（タイトル`build: register claude-mem for codex in the dev container`、`main`に向ける）。コミットとPRの文章は英語（`git-spice-workflow` skill）。

ライフサイクルについての注記（Taskではない）: requirements、plan、plan-review、decompose、implement、review、publishは、`build-basic` formula自身が実行する。PRを開くのはpublishのステップで、その本文に書くことは「Proposed Implementation」の「PRの本文に書くこと」にまとめた。

### Traceability

| 要件 | 実装する場所 | 検証する方法 |
|------|------|------|
| REQ-001 claude-memの2つのoption | Task 1 Step 3 | Task 1 Step 5（確認1・2） |
| REQ-002 lockのclaude-memを1.1.0に | Task 1 Step 2・4 | Task 1 Step 2（GHCRのdigest）、Step 5（確認4・5） |
| REQ-003 claude-code:1とcodex:3を残す | Task 1 Step 3（触らない） | Task 1 Step 5（確認2） |
| REQ-004 変えるファイルを限る | Task 1 Step 6 | Task 1 Step 6（`git diff --stat`） |
| REQ-005 実行できる確認とその証拠 | Task 1 Step 2・5 | Task 1 Step 5の出力をimplementation summaryに残し、publishがPRのTestingに書く |
| REQ-006 rebuildの後に人間が行うこと | 「PRの本文に書くこと」 | reviewとpublishでPRの本文を見る |
| REQ-007 1つのブランチと1つのPR、skillのルール | Task 1 Step 1・7、「PRの本文に書くこと」 | Task 1 Step 7（コミットの形）、publishの後のPR |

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

## Current System

`.devcontainer.json`（`main`、`e7c7837`）の`features`には10個のentryがあり、claude-memは次のとおりoptionなしで指定されている。既定値は`ide=claude-code`、`provider=claude`なので、claude-memはClaude Codeにだけ登録され、Codexのセッションは記録されない。

```json
    "ghcr.io/P-manBrown/devcontainer-features/claude-code:1": {},
    "ghcr.io/P-manBrown/devcontainer-features/claude-mem:1": {},
    "ghcr.io/P-manBrown/devcontainer-features/codex:3": {},
```

`.devcontainer-lock.json`のclaude-memのentryは次のとおり。

```json
    "ghcr.io/P-manBrown/devcontainer-features/claude-mem:1": {
      "version": "1.0.0",
      "resolved": "ghcr.io/p-manbrown/devcontainer-features/claude-mem@sha256:01abeec2277f2d4e58eab5eec42bf72f3b398cf32307f4141705b1f24f411bed",
      "integrity": "sha256:01abeec2277f2d4e58eab5eec42bf72f3b398cf32307f4141705b1f24f411bed"
    },
```

planを書くときに確かめたこと（2027-01-02）:

- GHCRの`claude-mem:1.1.0`のmanifestの`docker-content-digest`は`sha256:baaf7f3f0026124514c272073ff6c2d28826aba47fb69dfcdf11e25a44b3526c`（要件のTS-2と同じ）。
- そのmanifestのannotation `dev.containers.metadata`は、`version: 1.1.0`、`ide`が`type: string`で`proposals: ["claude-code", "codex-cli", "claude-code,codex-cli"]`（`enum`ではない）、`provider`が`enum: ["claude", "codex", "host", "by-source"]`。
- 手元の作業用の写しで`devcontainer upgrade --workspace-folder . --dry-run`を実行すると、claude-memのほかに、common-utils（2.7.1→2.7.2）、claude-code（1.0.2→1.0.3）、git-spice（1.1.0→1.1.2）、rtk（1.0.2→1.0.4）も上がる。REQ-002に反するので使えない。
- `by-source`はClaude Code CLIとCodex CLIの両方を要る。`.devcontainer.json`には`claude-code:1`と`codex:3`がすでにある。
- CIの`CI - Test Features`（`.github/workflows/test.yaml`）の`plan`のjobは、変わったファイルが`src/*/README.md`だけのときにだけテストを飛ばす。このPRは`.devcontainer.json`などを変えるので、`test-scenarios`（`claude-mem`の`with-by-source`を含む）と`test-global`が走る。これらは`src/claude-mem`をテストするもので、公開された1.1.0やこのリポジトリのDev Containerを試すものではない。
- 手元にはDockerが無い（`docker`のコマンドが無い）。`devcontainer`、`jq`、`python3`、`curl`はある。
- `git-spice ls --all`には、`main`の上の、互いに別の未マージのブランチが2つある（`automated-documentation-update-43143161106`（#80、needs restack）と`docs/tech-debt-install-curl-retry`（#107））。どちらもこの変更とは関係ない。

## Proposed Implementation

### Task 1: claude-memのoptionとlockを更新し、確かめてコミットする

**Files:**
- Modify: `.devcontainer.json`
- Modify: `.devcontainer-lock.json`

- [ ] **Step 1: ブランチを作る**

`main`が最新であることを確かめ、`main`から`build/claude-mem-for-codex`を作る（Decision Logの2027-01-02）。

```bash
$GC_CITY/assets/bin/net-retry git-spice repo sync
git-spice branch create build/claude-mem-for-codex --no-commit --target main
```

workflowがすでに作業用のブランチやworktreeを用意しているなら、そのブランチを使い、新しく作らない。ただしそのブランチの土台は`main`でなければならない（`git merge-base --is-ancestor main HEAD`）。

- [ ] **Step 2: GHCRの1.1.0のdigestとmetadataを確かめる**

```bash
scratch=$(mktemp -d)
tok=$(curl -fsS "https://ghcr.io/token?scope=repository:p-manbrown/devcontainer-features/claude-mem:pull" | jq -r .token)
curl -fsS -D "$scratch/headers.txt" -o "$scratch/manifest.json" \
  -H "Authorization: Bearer $tok" \
  -H "Accept: application/vnd.oci.image.manifest.v1+json" \
  https://ghcr.io/v2/p-manbrown/devcontainer-features/claude-mem/manifests/1.1.0
grep -i '^docker-content-digest' "$scratch/headers.txt"
jq -r '.annotations["dev.containers.metadata"]' "$scratch/manifest.json" \
  | jq '{version, ide: .options.ide, provider: .options.provider, installsAfter, dependsOn}'
```

`headers.txt`と`manifest.json`は`mktemp -d`で作ったリポジトリの外の場所に置き、コミットしない（作業ツリーに置くと、Step 6の`git status --short`に出て、誤ってコミットに入るおそれがある）。

Expected: digestが`sha256:baaf7f3f0026124514c272073ff6c2d28826aba47fb69dfcdf11e25a44b3526c`。`version`が`1.1.0`。`ide.proposals`に`claude-code`と`codex-cli`があり、`ide.description`がカンマ区切りを受け付けると書いている。`provider.enum`に`by-source`がある。`installsAfter`は1.0.0と同じ（claude-codeとcodex）で、`dependsOn`は`null`（lockにentryを足す必要が無い）。

digestが違うなら、GHCRの値をStep 4で使い、違ったことをimplementation summaryに書く（REQ-002）。`by-source`が無いなど、optionが要件と合わないなら、変更をやめ、実装のステップの失敗として報告する。

- [ ] **Step 3: `.devcontainer.json`を書き換える**

claude-memの1行だけを次にする。インデントはスペース2つ、ほかの行とFeatureの並びは変えない。

```json
    "ghcr.io/P-manBrown/devcontainer-features/claude-mem:1": {
      "ide": "claude-code,codex-cli",
      "provider": "by-source"
    },
```

- [ ] **Step 4: `.devcontainer-lock.json`を書き換える**

claude-memのentryの3つの値だけを、エディタ（Editの道具）で書き換える。`jq`で書き直さない（ほかのentryのバイトや並びが変わるおそれがある）。

```json
    "ghcr.io/P-manBrown/devcontainer-features/claude-mem:1": {
      "version": "1.1.0",
      "resolved": "ghcr.io/p-manbrown/devcontainer-features/claude-mem@sha256:baaf7f3f0026124514c272073ff6c2d28826aba47fb69dfcdf11e25a44b3526c",
      "integrity": "sha256:baaf7f3f0026124514c272073ff6c2d28826aba47fb69dfcdf11e25a44b3526c"
    },
```

- [ ] **Step 5: 確かめる（REQ-005の1〜5）**

```bash
# 確認1: JSONとして読める
python3 -m json.tool .devcontainer.json >/dev/null && python3 -m json.tool .devcontainer-lock.json >/dev/null && echo json-ok

# 確認2: claude-memのentryが2つのキーだけを持ち、ほかのentryは変わらない
jq -c '.features["ghcr.io/P-manBrown/devcontainer-features/claude-mem:1"]' .devcontainer.json
jq -c '.features | keys_unsorted' .devcontainer.json
diff <(git show main:.devcontainer.json | jq -S 'del(.features["ghcr.io/P-manBrown/devcontainer-features/claude-mem:1"])') \
     <(jq -S 'del(.features["ghcr.io/P-manBrown/devcontainer-features/claude-mem:1"])' .devcontainer.json) && echo others-unchanged
jq -c '.features["ghcr.io/P-manBrown/devcontainer-features/claude-code:1"], .features["ghcr.io/P-manBrown/devcontainer-features/codex:3"]' .devcontainer.json

# 確認4: lockのdigestがGHCRのdigestと同じ
jq -c '.features["ghcr.io/P-manBrown/devcontainer-features/claude-mem:1"]' .devcontainer-lock.json

# 確認5: lockの変更はclaude-memの3行だけ、ほかのentryは同じ
git diff main -- .devcontainer-lock.json
diff <(git show main:.devcontainer-lock.json | jq -S 'del(.features["ghcr.io/P-manBrown/devcontainer-features/claude-mem:1"])') \
     <(jq -S 'del(.features["ghcr.io/P-manBrown/devcontainer-features/claude-mem:1"])' .devcontainer-lock.json) && echo lock-others-unchanged
```

Expected:
- 確認1: `json-ok`。
- 確認2: `{"ide":"claude-code,codex-cli","provider":"by-source"}`。キーは`main`と同じ10個で同じ並び。`others-unchanged`。claude-code:1とcodex:3はどちらも`{}`。
- 確認3: Step 2の出力（GHCRの1.1.0のoptionに`by-source`とカンマ区切りの`ide`がある）。
- 確認4: `version`が`1.1.0`で、`resolved`と`integrity`のdigestがStep 2のdigestと同じ。
- 確認5: diffの`-`と`+`がclaude-memの`version`・`resolved`・`integrity`の3行ずつだけ。`lock-others-unchanged`。

各確認のコマンドと出力の要点を、implementation summaryに残す。publishのステップがPRのTestingに書く。

- [ ] **Step 6: 変わるファイルを確かめる（REQ-004）**

```bash
git status --short
git diff --stat main
```

Expected: 変わったのは`.devcontainer.json`と`.devcontainer-lock.json`だけ。`src/`、`test/`、`README.md`、`.devcontainer/postCreateCommand.sh`、`.github/`は変わっていない。要件とこのplanの文書（`docs/design/specs/claude-mem-for-codex/requirements.md`、`docs/design/plans/active/claude-mem-for-codex.md`）は、workflowのpublishがPRに入れる。

- [ ] **Step 7: コミットする**

2つのファイルを1つのコミットにする。メッセージは英語で、body付き（`git-spice-workflow` skill）。フックは飛ばさない。

```bash
git add .devcontainer.json .devcontainer-lock.json
git-spice commit create -m "$(cat <<'EOF'
build: register claude-mem for claude code and codex in the dev container

Set ide=claude-code,codex-cli and provider=by-source on the claude-mem Feature so Codex sessions are recorded too and each session is summarized by its own CLI. Bump only the claude-mem lock entry to 1.1.0, the first version with a comma-separated ide and the provider option; the other locked Features stay as they are.
EOF
)"
```


### リスクと戻し方

- 影響の範囲: 変えるのはこのリポジトリの開発用Dev Containerの指定とlockだけ。`src/`のFeatureと、公開されたFeatureの利用者には影響しない。公開インターフェースの変更、データのmigrationは無い。
- リスク1: 2つのファイルの片方だけが変わると、1.0.0にカンマ区切りの`ide`と無い`provider`を渡す壊れた状態になる。1つのコミットにして防ぐ（Decision Log）。
- リスク2: lockのdigestの書き間違い。Dev Containerの実装は、lockの`integrity`と取ってきたFeatureが合わないとbuildを止める。Step 2とStep 5の確認4で、GHCRのdigestとの一致を確かめて防ぐ。
- リスク3: rebuildの後、claude-memのentrypointが失敗する、またはCodexのChatGPTのログインが無く、by-sourceのCodexの要約が動かない。手元にDockerが無いので、このplanでは確かめられない（Verificationの8）。PRの本文に、ログインと直し方を書いて人間に渡す。
- 戻し方: このコミット（マージ後はそのマージのコミット）を`git revert`すれば、2つのファイルは`main`の`e7c7837`の状態（claude-mem 1.0.0、optionなし）に戻り、rebuildで1.0.0が入る。volumeや`~/.claude-mem`に残ったCodexの登録・`CLAUDE_MEM_PROVIDER_BY_SOURCE`の設定が、戻した後にどうなるかは確かめていない。戻したときは、rebuildの後にそれらを見る。

### PRの本文に書くこと（publishのステップ向け）

PRのタイトルは`build: register claude-mem for codex in the dev container`、`main`に向け、draftにせず、マージしない。本文は英語で（日本語の文字を入れない）、`.github/pull_request_template.md`の見出し（`Summary`、`Changes`、`Testing`、`Related Issues (Optional)`、`Related Documents`、`Notes (Optional)`）をこの順に使い、次を書く。

- `Summary`: このリポジトリのDev Containerのclaude-memを、Claude CodeとCodexの両方に登録し、by-sourceで要約するようにすること。

- `Changes`: 2つのファイルの最終状態。`.devcontainer.json`のclaude-memに`ide=claude-code,codex-cli`と`provider=by-source`を指定したこと。`.devcontainer-lock.json`のclaude-memだけを1.1.0（`sha256:baaf7f3f…3526c`）にしたことと、その理由（1.0.0には`provider`が無く、`ide`が1つの値しか取らない）。ほかのFeatureのlockは変えていないこと。
- `Testing`: Task 1 Step 5の確認1〜5のコマンドと出力の要点。CIの`CI - Test Features`の`test-scenarios (claude-mem)`（`with-by-source`を含む）の結果と、それが`src/claude-mem`をテストするもので、公開された1.1.0やこのDev Containerを試すものではないこと。CIが落ちた、または走っていないなら、その理由（要件のOQ-4）。確かめていないこと: このDev Containerのrebuildと起動、claude-memのentrypointの実行、Codexのフックの登録、Codexのセッションの記録と検索、Claude CodeとCodexのログイン（手元にDockerが無い）。
- `Related Issues (Optional)`: 関連するissueは無いので、見出しごと消す。
- `Notes (Optional)`の中に`After rebuilding the dev container`という小見出しを置き、rebuildの後に行うこと（REQ-006）を書く:
  - remote user（`node`）で`codex login`をChatGPTのアカウントで行う。by-sourceのCodexのproviderは、ファイルに保存されるChatGPTのログインを要り、API keyのログインは受け付けない。Codexの設定はcodexのFeatureのvolume（`codex-config-${devcontainerId}`）に残るので、同じvolumeを使うrebuildではもう一度ログインしなくてよいはず（確かめていない）。
  - Claude Codeがログインしたままであることを確かめる。
  - Codexから使えることを確かめる: `~/.claude-mem/settings.json`の`CLAUDE_MEM_PROVIDER_BY_SOURCE`が`{"claude":"claude","codex":"codex"}`であること、Codexにclaude-memが登録されていること、Codexのセッションの後にそのobservationがclaude-memに記録され、検索できること。
  - entrypointが失敗したら、問題を直し、remote userで`/usr/local/share/claude-mem-init.sh`を実行し直すか、コンテナを再起動する。
- `Related Documents`: テンプレートのコメントに従い、次の2行にする。このPRでこのplanのTaskがすべて終わるので、Plan行に✅を付ける。

  ```markdown
  - ✅ Plan: docs/design/plans/active/claude-mem-for-codex.md
  - Spec: docs/design/specs/claude-mem-for-codex/requirements.md
  ```

## Non-Goals

- `src/claude-mem/`のFeature本体（install.sh、README、NOTES.md、テスト）の変更と、Featureの新しいバージョンの公開。
- claude-mem以外のFeatureの指定とlockの更新（claude-code、common-utils、git-spice、rtkに新しいバージョンがあっても上げない）。
- claude-memの`version`のoptionの固定（既定の`latest`のまま）。
- このリポジトリのDev Containerのrebuild、Claude CodeとCodexへのログイン、Codexでの記録と検索の実際の確かめ。これらはマージの後に人間が行う。
- ログインの自動化、API keyやtokenを`containerEnv`や`.devcontainer/postCreateCommand.sh`に足すこと。
- claude-memのweb UIの公開（`CLAUDE_MEM_WORKER_HOST`、`forwardPorts`）と、tascon-backendの設定のほかの部分の取り込み。tascon-backendのリポジトリの変更。

## Verification

PRを作る前（implementとreviewで判定）:

1. AC-1: `jq '.features["ghcr.io/P-manBrown/devcontainer-features/claude-mem:1"]' .devcontainer.json`がちょうど`{"ide": "claude-code,codex-cli", "provider": "by-source"}`を返す。`jq '.features | keys'`が`main`と同じ10個のキーを返し、claude-code:1とcodex:3は`{}`のまま（Task 1 Step 5の確認2）。
2. AC-2: lockのclaude-memのentryが`version: 1.1.0`と、GHCRの`1.1.0`のmanifestのdigestと同じ`resolved`・`integrity`を持つ（Task 1 Step 2、Step 5の確認4）。
3. AC-3: `git diff --stat main...HEAD`に出るのは`.devcontainer.json`、`.devcontainer-lock.json`と、`docs/design/`の下のこの変更の文書だけ。`.devcontainer.json`の差分はclaude-memの`{}`を2つのキーにするものだけ、lockの差分はclaude-memの3行だけ（Task 1 Step 5の確認5、Step 6）。
4. コミットが1つで、メッセージが英語、Conventional Commitsの`build`で、body付き（Task 1 Step 7）。

PRを開いた後（publishとその後で判定）:

5. AC-4: PRのTestingに、REQ-005の1〜6の結果と、7の確かめていないことが書いてある。CIの`with-by-source`が通っていない、または走っていないなら、そう書いてある。
6. AC-5: PRの本文に、`codex login`（ChatGPTのログイン）、Codexから使えることを確かめる3つの方法、entrypointが失敗したときの直し方が書いてある。
7. AC-6: `main`に向けた、openで、draftでなく、マージしていないPRが1つある。本文はテンプレートの見出しを使い、`Summary`・`Changes`・`Testing`・rebuildの後に行うこと（`Notes`の中）・`Related Documents`（✅の付いたPlan行とSpec行）がある。

マージ後に判定:

8. rebuildの後、Codexのセッションがclaude-memに記録され、Codexから検索できる（人間が行う。REQ-006）。

## Decision Log

- 2027-01-02: lockは手で3つの値を書き換える（要件のOQ-2）。`devcontainer upgrade --dry-run`は、claude-memのほかにcommon-utils・claude-code・git-spice・rtkも上げ、REQ-002に反する。`--feature`と`--target-version`で1つだけを上げる方法は、`.devcontainer.json`のFeatureの参照も書き換えうるうえに、手で書いた結果と同じになることを別に確かめる必要がある。書き換えは3行だけで、Task 1 Step 2とStep 5でGHCRのdigestとの一致とほかのentryの不変を確かめられるので、手で書き換える方が単純で確かめやすい。
- 2027-01-02: ブランチは`main`から切る。`git-spice-workflow` skillは、未マージのスタックがあればその最上段に積むとするが、今ある未マージのブランチは互いに別の2つ（#80の自動の文書更新、#107のtech-debtの記録）で、どちらもこの変更と関係なく、どちらが「最上段」かも決まらない。積むとPRの土台がそのブランチになり、要件のREQ-007とAC-6（`main`に向けた1つのPR）に反し、そのブランチのマージを待つことになる。要件が`main`を明示しているので、要件に従う。
- 2027-01-02: PRのタイトルとコミットのtypeは`build`にする。このリポジトリのDev Containerの指定とlockの変更は、これまで`build:`（#70、#74）で出している。Featureの利用者には影響しない（`src/`を変えない）ので、`feat`・`fix`にはしない。
- 2027-01-02: 頼みの「tascon-backendと同じ」は、頼みに書かれた2つの値だけとみなす（要件のOQ-1）。tascon-backendの`.devcontainer.json`はこのrigからは読めない。
- 2027-01-02: Taskは1つにする。変更は2つのJSONファイルの合わせて数行で、分けると、片方だけのコミットが、optionを1.0.0で使う壊れた状態を作る。
- 2027-01-02（plan-review df-u4v2）: PRの本文は`.github/pull_request_template.md`の見出しに従い、rebuildの後に行うことは`Notes`に入れる。`plans-maintenance`ルールはPlan行の印の書き方を`plan-completion` skillに任せるが、このリポジトリの`plan-completion`には`SKILL.md`が無い（`scripts/lib/markdown.jq`だけ）。そのため、テンプレートのコメント（planを終えるPRのPlan行にだけ✅を付ける）に従う。Taskは1つで、このPRでplanが終わるので✅を付ける。
- 2027-01-02（plan-review df-u4v2）: Step 2のGHCRの応答は、`mktemp -d`の場所に置く。作業ツリーに置くと、コミットに入るおそれがある。あわせて、1.1.0の`installsAfter`と`dependsOn`が1.0.0と変わらず、lockにentryを足す必要が無いことを確かめる（plan-reviewの時点で、`installsAfter`はclaude-codeとcodex、`dependsOn`は`null`だった）。
