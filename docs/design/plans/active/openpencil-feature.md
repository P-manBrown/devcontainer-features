# `openpencil` Feature 実装plan

Spec: docs/design/specs/openpencil-feature.md

> **For agentic workers:** このplanは、Gas Cityの実装bead（`### Task N`ごとに1つのbead）を通して実行し、各beadの中ではSuperpowersのexecuting-plans / test-driven-developmentの方法論を使う。provider-nativeのsubagentは起動しない。ステップの進み具合はチェックボックス（`- [ ]`）で追跡する。Taskは順番に実行する。Task 2はTask 1に、Task 3はTask 2に依存する。3つのTaskはすべて同じfeatureブランチにコミットする。

**Goal:** 固定したv0.8.5のGitHub Releaseから、ZSeven-W/openpencilの`op` CLIとヘッドレスの`openpencil-desktop`バイナリを、SHA256で検証してインストールするdev container Feature `openpencil`を足す。あわせて、ヘッドレスの往復を証明するCIのシナリオを足す。

**Architecture:** 新しいFeatureのディレクトリ`src/openpencil/`（メタデータのJSON、`install.sh`、`NOTES.md`）と、そのテストのディレクトリ`test/openpencil/`（シナリオ1つ）を作る。`install.sh`は、リポジトリにあるGitHub Release用の形（`git-spice`、`rtk`）に従う。つまり、早く失敗するガード、`trap`で片付ける`mktemp -d`へのダウンロード、Releaseのチェックサムファイルからのアセットの行の`grep`、`sha256sum -c`、`install -m 0755`、`echo "Done!"`の順に行う。バイナリは`/usr/local/share/openpencil/`に置き、`/usr/local/bin/op`はシンボリックリンクにし、`containerEnv`で`OPENPENCIL_DESKTOP_BIN`をあらかじめ設定する。

**Tech Stack:** Bash（`set -eu`、タブのインデント）、dev container Featureの仕様（`devcontainer-feature.json`）、`dev-container-features-test-lib`を使う`devcontainer features test`（CIだけ）、`jq`、`sha256sum`、`getconf`、`ldd`、git-spice。

- planの作成: 2026-11-20、planステップdf-oe63h（workflow root df-d38if）、iteration 1、attempt 1。
- 入力: 要件`/workspaces/devcontainer-features/.gc-artifacts/openpencil-feature/requirements.md`（承認済み）、設計`/workspaces/devcontainer-features/.gc-artifacts/openpencil-feature/brainstorming/design.md`（承認済み）。どちらも作成時の作業用ファイルで、リポジトリには無い。内容は、上の`Spec:`のファイルにまとめてある。
- planの保存: 作成時は写しを置かない方針だったが、承認後に、このファイルとしてリポジトリに保存した（Decision Logの2026-11-21）。

## Summary

作業を再開するときの現在地（2026-12-30）: Task 1〜3の実装は終わり、このplanとspecのPR #90の上に積んだPR #91にある。残りは、人間によるレビューとマージだけ。Task 1〜3をやり直さない。下のチェックボックスは、実装の進み具合を反映していない。

PR #91のレビューで、既定の版を固定の`0.8.5`から`latest`に変え、ダウンロード元を改名後の`ZSeven-W/op-studio`にし、検査の抜けを直した（Decision Logの2026-12-30）。このplanのGoal、Task 1〜3の手順とコードブロック、`0.8.5`や`latest`の拒否についての記述は、変更前の記録である。今の要件はspecの「Behavior Requirements」を見る。

Featureのidは`openpencil`から`op-studio`に変えた（Decision Logの2026-12-30）。今のコードは`src/op-studio/`と`test/op-studio/`にあり、CIの項目は`test-scenarios (op-studio)`である。このplanの`openpencil`のパスと名前は、変更前の記録である。

#91を`main`にマージすると、`release.yaml`が自動で動き、FeatureがGHCRに公開される（Decision Logの2026-12-30）。

新しいファイル5つ、ブランチ1つ、PR1つ（`feat(openpencil)`）。既存のファイルは変えない。

| ファイル | 責務 | Task |
|------|----------------|------|
| `test/openpencil/scenarios.json` | `mcr.microsoft.com/devcontainers/base:ubuntu`（Ubuntu 24.04、glibc 2.39）、`remoteUser: vscode`で動く、CIのシナリオ1つ`openpencil-test` | Task 1 |
| `test/openpencil/openpencil-test.sh`（mode 0755） | 版、環境変数、共有ライブラリ、フォントの表記、ヘッドレスのstart/status/tools/stopの往復を確認する | Task 1 |
| `src/openpencil/devcontainer-feature.json` | Featureのid/version/name/description、固定した`version`オプション、`containerEnv`、`installsAfter` | Task 2 |
| `src/openpencil/install.sh`（mode 0755） | ガード、aptのランタイムライブラリ、ダウンロード、SHA256の確認、インストール後の配置、ビルド時の自己確認 | Task 2 |
| `src/openpencil/NOTES.md` | どのOpenPencilか、要件、版の方針、ヘッドレスでの使い方、競合、ライセンス（`release.yaml`が、生成するREADMEに取り込む） | Task 3 |

順序: 先にシナリオテストを書き（Task 1）、定まった受け入れの目標に対してFeatureを作る。Task 2はFeature本体を作り、ダウンロード前のすべてのガードを手元で証明する（スクリプトができる前は赤、できた後は緑）。Task 3は利用者向けの文書を足し、最終的な変更の範囲を確認する。CIのシナリオ（`test-scenarios`のmatrixの項目`openpencil`）と`all-tests`が、end-to-endの受け入れの証拠になる。これらは、workflowのpublishのライフサイクルがPRを開いた後に動き、このTaskの中では動かない。

ライフサイクルについての注記（Taskではない）: prepare、requirements、plan、plan-review、decompose、implement、summarize-implementation、review、finalize、publishは、`superpowers-build` formula自身が実行する。PRを開くのはそのライフサイクルの一部（workflowの変数`open_pr=false`、`push=true`）で、下のTaskはfeatureブランチへのローカルのコミットで終わる。

### Traceability

| 要件 | 実装する場所 | 検証する方法 |
|-------------|----------------|-------------|
| REQ-001 Featureのメタデータ | Task 2（JSON） | Task 2 Step 2/8（`jq`のアサーション）、CIの`validate.yml` |
| REQ-002 固定した版のオプション | Task 2（JSONのオプション、`install.sh`の版のガード） | Task 2 Step 6（手元での`latest`/`0.8`/空/`v0.8.5`の実行）、CIのシナリオの確認1 |
| REQ-003 ダウンロード元 | Task 2（`install.sh`のダウンロードのブロック） | Task 2 Step 9（URLのgrep）、Task 2 Step 10（手作業でのダウンロード） |
| REQ-004 展開前のSHA256 | Task 2（`install.sh`の検証のループが展開より前にある） | Task 2 Step 9（コードの順序の確認）、Task 2 Step 10（4つのアセットの`sha256sum -c`） |
| REQ-005 前提条件 | Task 2（`install.sh`のroot/curl/アーキテクチャ） | Task 2 Step 6（root以外での実行） |
| REQ-006 glibcのガード | Task 2（`install.sh`のglibcのブロック） | Task 2 Step 6（glibc 2.36でのsudoの実行、記録する） |
| REQ-007 ランタイムライブラリ | Task 2（`install.sh`のaptのブロック） | CIのシナリオの確認3（`ldd`） |
| REQ-008 インストール後の配置と環境変数 | Task 2（`install.sh`のインストールのブロック、`containerEnv`） | CIのシナリオの確認2と4 |
| REQ-009 既存の`op`のガード | Task 2（`install.sh`の、aptとダウンロードより前のガード） | Task 2 Step 9（ガードの位置のコードレビュー） |
| REQ-010 ビルド時の自己確認 | Task 2（`install.sh`のlddと版のブロック） | CIのビルドログ（`Installed: {"version":"0.8.5"}`、`Done!`） |
| REQ-011 NOTES、生成されるREADME | Task 3（`NOTES.md`。READMEは無し） | Task 3 Step 3（grepのアサーション）、Step 5（READMEが無いこと） |
| REQ-012 テストシナリオ | Task 1 | 手元ではTask 1 Step 3〜5、CIの`test-scenarios (openpencil)` |
| REQ-013 納品と検証 | Task 1〜3（コミット）、Task 3 Step 5（変更の範囲の確認） | Task 2 Step 6/10、Task 3 Step 5。PRとCIはpublishのライフサイクル |

### Coverage

| ID | Status |
|----|--------|
| REQ-001 | covered |
| REQ-002 | covered |
| REQ-003 | covered |
| REQ-004 | covered |
| REQ-005 | covered |
| REQ-006 | covered |
| REQ-007 | covered |
| REQ-008 | covered |
| REQ-009 | covered |
| REQ-010 | covered |
| REQ-011 | covered |
| REQ-012 | covered |
| REQ-013 | covered |

## Current System

実装者が必要とするリポジトリの事実（2026-11-20に、`main`のe71922bで確認）:

- Featureは`src/<id>/`にあり、`devcontainer-feature.json`、実行可能な`install.sh`（gitのmode 100755）、`##`の見出しを使う任意の`NOTES.md`を持つ。テストは`test/<id>/`にあり、`scenarios.json`と、シナリオごとに1つの実行可能な`<scenario>.sh`（同じく100755）を持つ。読むべき例: `src/git-spice/install.sh`、`src/rtk/install.sh`、`src/rtk/devcontainer-feature.json`、`test/rtk/scenarios.json`、`test/rtk/rtk-test.sh`。
- `.editorconfig`: `*.sh`はタブ、それ以外は2スペースのインデント。LF。ファイルの末尾に改行。
- シェルの慣習: `#!/usr/bin/env bash`、`set -eu`、赤でstderrに出力するヘルパー`err()`、rootの確認のメッセージのブロック、`curl --version`による有無の確認、`uname -m` → `x86_64` / `aarch64`（`arm64` → `aarch64`）、`ERROR: `で始まるエラー、最後の行は`echo "Done!"`。
- CI（`.github/workflows/test.yaml`）: `plan`ジョブがすべての`src/*/devcontainer-feature.json`を列挙するので、新しいFeatureは自動的に対象になる。`test-scenarios`は`devcontainer features test -f <id> --skip-autogenerated .`を実行する（シナリオだけ）。`all-tests`が必須のチェック。`validate.yml`は、PRですべての`devcontainer-feature.json`を検証する。
- `src/<id>/README.md`は`release.yaml`が生成する（このplanの作成時は手動の`workflow_dispatch`だけ。#103の後は、`src/**`（`src/**/README.md`を除く）の変更が`main`にpushされたときにも自動で動く）。新しいFeature（例: `bmad`）はコミットしていない。
- リポジトリのルートの`README.md`はテンプレートのもので、Featureを列挙していないので、変える必要は無い。
- このdev container: Debian 12、`aarch64`、glibc 2.36、Docker無し、`sudo`はパスワード無しで使える、`jq`/`curl`/`sha256sum`/`getconf`はある、`shellcheck`はインストールされていない。シナリオテストはここでは動かせない。

upstreamの事実（ZSeven-W/openpencil v0.8.5。2026-11-20に、このplanステップで再確認）:

- ReleaseのベースURL: `https://github.com/ZSeven-W/openpencil/releases/download/v0.8.5/`。v0.8.0..v0.8.5のリリースはすべてprerelease。
- `SHA256SUMS.txt`の行は`<64 hex>  <name>`。Linux用のtarballの行は次のとおり:
  - `47b6a85ae7508bc67c4508636fdb113679836d0be8d06ccea07c90217bffed29  op-cli-linux-aarch64.tar.gz`
  - `5bce59ac406048c08a4fd7f04a5f8761d0a29cfe0d3873743e916e642b4df5e4  op-cli-linux-x86_64.tar.gz`
  - `3ed57eab1239147ed861cd3f18b4df9fbe0544ae412fc763c41d4a1577c1be58  openpencil-desktop-linux-aarch64.tar.gz`
  - `0e554f611e6406d9819e35e204a640586cf656cb5b4ad051b0a31c2783046b24  openpencil-desktop-linux-x86_64.tar.gz`
- アーカイブの構成（aarch64のアセットの`tar -tzvf`による）: `op-cli-linux-<arch>.tar.gz`は、アーカイブのルートに`op`を持つ。`openpencil-desktop-linux-<arch>.tar.gz`は、アーカイブのルートに`openpencil-desktop`、`font-notices/NOTICE.txt`、`font-notices/OFL-Inter.txt`、`font-notices/OFL-NotoSansSC.txt`、`font-notices/OFL-PlusJakartaSans.txt`を持つ。エントリの所有者は`runner/runner`なので、`--no-same-owner`を付けて展開する。
- `op`のusageの文面（バイナリによる）: `op [--port N] <command> [options]`（グローバルの`--port`、既定値3100、コマンドの前に置く）、`op start --headless [--file path.op]`（"run the windowless file-backed MCP server (CI / display-less agents)"）、`op stop`、`op status`（"check whether MCP HTTP is reachable"）、`op [--port N] tools`。`op --version`は`{"version":"0.8.5"}`を出力する。`op status`は、サーバーが動いているかどうかにかかわらず0で終了し、`{"running":true,...}` / `{"running":false}`を出力する。
- 以前のコンテナでの調査（tascon-frontendのbead tf-uwqi5.1）では、`op start --headless --file X.op --port 7391`を実行し、toolを呼び出し、`op stop`でサーバーを止めた。これで、startコマンドが戻ってくることと、この手順がglibc 2.39で動くことを確認した。

## Proposed Implementation

workflowが割り当てた実装用のworktreeで作業する。すべてのコミットを1つのfeatureブランチに載せる。ブランチとコミットの操作には、すべてリポジトリのSkill `git-spice-workflow`を使う（コミットメッセージは英語でbody付き。ほかの変更が作業ツリーに残っている間は`git-spice commit create --no-restack`）。

### Task 1: `openpencil` Featureのテストシナリオ

CIのシナリオを先に書く。これがTask 2の受け入れの目標になる（REQ-012）。

**Files:**
- 作成: `test/openpencil/scenarios.json`
- 作成: `test/openpencil/openpencil-test.sh`（mode 0755）

**Acceptance criteria:**
- `scenarios.json`はちょうど1つのシナリオ`openpencil-test`を持ち、内容がREQ-012とバイト単位で一致する（`image`は`mcr.microsoft.com/devcontainers/base:ubuntu`、`remoteUser`は`vscode`、`features`は`{ "openpencil": {} }`）。
- `openpencil-test.sh`は、`dev-container-features-test-lib`をsourceし、REQ-012の項目（1〜4と5a〜5d）ごとに1回、計8回`check`を呼び出し、結果を無視して`op stop`を実行するEXITの`trap`を設定し、`reportResults`で終わる。
- `bash -n`が通る。gitのmodeは100755。

- [ ] **Step 0: ブランチを確認する**

実行: `git -C <worktree> status -sb`と`git-spice ls --all`。
期待する結果: worktreeが、この作業のfeatureブランチにある。`main`またはdetached HEADにある場合は、`git-spice-workflow` Skillのルールに従ってブランチを作る（`git-spice ls --all`が示す未マージの最上段のブランチに積む、`--no-commit`）。例:

```bash
git-spice branch create feat/openpencil --no-commit
```

- [ ] **Step 1: `test/openpencil/scenarios.json`を書く**

```json
{
  "openpencil-test": {
    "image": "mcr.microsoft.com/devcontainers/base:ubuntu",
    "remoteUser": "vscode",
    "features": {
      "openpencil": {}
    }
  }
}
```

- [ ] **Step 2: `test/openpencil/openpencil-test.sh`を書く**

タブでインデントする。シナリオは`vscode`（シナリオの`remoteUser`）として動くので、往復も`sudo`なしでそのユーザーで動く。`op start`に付けた`timeout 120`は、サーバーが想定外にフォアグラウンドで動いたときに、CIのジョブが固まる代わりに確認を失敗させる。`op start`が戻ってからサーバーが応答するまでに少し間があり得るので、statusの確認は最大30秒間再試行する。この確認はコロンの前後の空白を許すが、それでもREQ-012の値`"running":true`を必須とする。

```bash
#!/bin/bash
set -e

# Optional: Import test library
source dev-container-features-test-lib

install_dir="/usr/local/share/openpencil"
port=7391
work_dir="$(mktemp -d)"
trap 'op stop > /dev/null 2>&1 || true; rm -rf "${work_dir}"' EXIT

op_version() {
	op --version | grep -qF '0.8.5'
}
desktop_bin_env() {
	[[ "${OPENPENCIL_DESKTOP_BIN:-}" == "${install_dir}/openpencil-desktop" ]] \
		&& [[ -x "${OPENPENCIL_DESKTOP_BIN}" ]]
}
no_missing_libraries() {
	local bin output
	for bin in "${install_dir}/op" "${install_dir}/openpencil-desktop"; do
		output="$(ldd "${bin}")" || return
		if grep -q 'not found' <<< "${output}"; then
			printf '%s\n' "${output}" >&2
			return 1
		fi
	done
}
headless_start() {
	timeout 120 op --port "${port}" start --headless --file "${work_dir}/t.op"
}
headless_status() {
	local attempt
	for attempt in $(seq 1 30); do
		if op --port "${port}" status | grep -qE '"running"[[:space:]]*:[[:space:]]*true'; then
			return 0
		fi
		sleep 1
	done
	op --port "${port}" status >&2 || true
	return 1
}
headless_tools() {
	local output
	output="$(op --port "${port}" tools)" || return
	grep -qF '"name"' <<< "${output}"
}

# Definition specific tests
check "op_version" op_version
check "desktop_bin_env" desktop_bin_env
check "no_missing_libraries" no_missing_libraries
check "font_notices" test -f "${install_dir}/font-notices/NOTICE.txt"
check "headless_start" headless_start
check "headless_status_running" headless_status
check "headless_tools" headless_tools
check "headless_stop" op stop

# Report result
reportResults
```

- [ ] **Step 3: スクリプトを実行可能にし、構文を確認する**

```bash
chmod 0755 test/openpencil/openpencil-test.sh
bash -n test/openpencil/openpencil-test.sh && echo SYNTAX_OK
jq -e '(keys == ["openpencil-test"]) and (.["openpencil-test"].image == "mcr.microsoft.com/devcontainers/base:ubuntu") and (.["openpencil-test"].remoteUser == "vscode") and (.["openpencil-test"].features == {"openpencil": {}})' test/openpencil/scenarios.json
```

期待する結果: `SYNTAX_OK`、続けて`true`。

- [ ] **Step 4: テストが赤であることを確認する（Featureがまだ無い）**

実行: `test -f src/openpencil/devcontainer-feature.json && echo FEATURE_EXISTS || echo FEATURE_MISSING`
期待する結果: `FEATURE_MISSING`。Task 2がFeatureを足すまで、シナリオは通らない。（シナリオ自体はCIでだけ動く。このdev containerにはDockerが無い。）

- [ ] **Step 5: 任意のlint**

`shellcheck`がPATHにあれば、`shellcheck -S warning test/openpencil/openpencil-test.sh`を実行し、何も出力されないことを確かめる。インストールされていなければ（このdev containerの場合）、システムの一時ディレクトリの使い捨てのvenvにインストールするか、

```bash
t="$(mktemp -d)" && python3 -m venv "$t" && "$t/bin/pip" install -q shellcheck-py && "$t/bin/shellcheck" -S warning test/openpencil/openpencil-test.sh; rm -rf "$t"
```

beadのnotesに"shellcheck not installed"と記録する（REQ-013がこれを求めるのは、インストールされている場合だけ）。

- [ ] **Step 6: コミットする**

```bash
git add test/openpencil/scenarios.json test/openpencil/openpencil-test.sh
git ls-files -s test/openpencil/openpencil-test.sh   # expect mode 100755
git-spice commit create --no-restack -m "test(openpencil): add a headless round-trip scenario" -m "Check the op version, the OPENPENCIL_DESKTOP_BIN path, shared libraries, font notices, and a headless start/status/tools/stop round trip on base:ubuntu (glibc 2.39)."
```

（インストールされているgit-spiceが2つ目の`-m`を受け付けない場合は、subjectとbodyを空行で区切った1つのメッセージを渡す。）

### Task 2: Featureのメタデータと`install.sh`

Featureを作る。メタデータ（REQ-001、REQ-002）とインストールスクリプト（REQ-002〜REQ-010）。ダウンロード前の各ガードを手元で証明する。

**Files:**
- 作成: `src/openpencil/devcontainer-feature.json`
- 作成: `src/openpencil/install.sh`（mode 0755）
- テスト: `test/openpencil/openpencil-test.sh`（Task 1で作ったもの。CIで動く）と、Step 6の手元でのガードの実行

**Acceptance criteria:**
- JSONがStep 2の`jq`のアサーションを通る。
- `install.sh`の順序: 版のガード → root → `curl` → アーキテクチャ → glibc → 既存の`op`のガード → apt → ダウンロード → 両方のチェックサムの確認 → 展開 → インストール → `ldd`と版の自己確認 → `Done!`。glibcと既存の`op`のガードを通るまで、何もダウンロードせず、インストールせず、削除しない。
- スクリプトの中のURLは`https://github.com/ZSeven-W/openpencil/releases/download/v${VERSION}`だけ。
- Step 6の手元での実行が、期待するメッセージを出力して1で終了する。記録した出力をbeadのnotesに貼る。
- Linux用の4つのアセットの`sha256sum -c`が、`OK`の行を4つ出力する（Step 10）。

レビューのために記録する決定: 既存の`op`のガード（REQ-009）は、aptのステップの前に動かす。REQ-009が求めているのは「ダウンロードの前」だけで、設計のステップ6ではaptの後に挙げられていた。先に動かすと、競合する`/usr/local/bin/op`があるときに、パッケージを何も変えずにビルドが失敗する。

- [ ] **Step 1: 失敗する手元のガードの確認を書く**

次の内容を`$(mktemp -d)/guard-check.sh`として保存する（システムの一時ディレクトリ。コミットしない）。ダウンロードやファイルの変更の前に終了する経路だけを実行する。

```bash
#!/usr/bin/env bash
# usage: guard-check.sh <repo-or-worktree-root>
set -u
script="$1/src/openpencil/install.sh"
fail=0
expect() { # expect <label> <expected substring> <command...>
	local label="$1" want="$2"; shift 2
	local out code
	out="$("$@" 2>&1)"; code=$?
	if [[ ${code} -ne 0 && "${out}" == *"${want}"* ]]; then
		echo "PASS ${label}"
	else
		echo "FAIL ${label} (exit ${code}): ${out}"; fail=1
	fi
}
expect latest   "'latest' is not supported" env VERSION=latest bash "${script}"
expect short    "'latest' is not supported" env VERSION=0.8 bash "${script}"
expect empty    "'latest' is not supported" env VERSION= bash "${script}"
expect nonroot  "Script must be run as root" env VERSION=0.8.5 bash "${script}"
expect glibc    "OpenPencil 0.8.5 requires glibc 2.39 or later (found: glibc 2.36). Use a base image such as Ubuntu 24.04 or Debian 13." sudo env VERSION=0.8.5 bash "${script}"
expect vprefix  "OpenPencil 0.8.5 requires glibc 2.39" sudo env VERSION=v0.8.5 bash "${script}"
if [[ -e /usr/local/share/openpencil || -e /usr/local/bin/op ]]; then
	echo "FAIL side-effects: /usr/local/share/openpencil or /usr/local/bin/op exists"; fail=1
else
	echo "PASS no-side-effects"
fi
exit "${fail}"
```

- [ ] **Step 2: `src/openpencil/devcontainer-feature.json`を書く**

```json
{
  "id": "openpencil",
  "version": "1.0.0",
  "name": "OpenPencil (ZSeven-W)",
  "documentationURL": "https://github.com/P-manBrown/devcontainer-features/tree/main/src/openpencil",
  "licenseURL": "https://github.com/P-manBrown/devcontainer-features/blob/main/LICENSE",
  "description": "Install the ZSeven-W/openpencil 'op' CLI and the headless 'openpencil-desktop' binary from GitHub Releases. Requires glibc 2.39 or later. This is not openpencil.dev.",
  "options": {
    "version": {
      "type": "string",
      "proposals": ["0.8.5"],
      "default": "0.8.5",
      "description": "Exact ZSeven-W/openpencil release version (e.g. '0.8.5'). 'latest' is not supported: upstream publishes only prereleases."
    }
  },
  "containerEnv": {
    "OPENPENCIL_DESKTOP_BIN": "/usr/local/share/openpencil/openpencil-desktop"
  },
  "installsAfter": [
    "ghcr.io/devcontainers/features/common-utils"
  ]
}
```

確認する:

```bash
jq -e '.id == "openpencil" and .version == "1.0.0" and .name == "OpenPencil (ZSeven-W)"
  and .options.version.type == "string" and .options.version.default == "0.8.5"
  and .options.version.proposals == ["0.8.5"]
  and .containerEnv == {"OPENPENCIL_DESKTOP_BIN": "/usr/local/share/openpencil/openpencil-desktop"}
  and .installsAfter == ["ghcr.io/devcontainers/features/common-utils"]
  and ([keys[] | select(. == "entrypoint" or . == "mounts" or test("Command$"))] | length == 0)
  and (.description | test("ZSeven-W/openpencil") and test("glibc 2.39") and test("openpencil.dev"))' \
  src/openpencil/devcontainer-feature.json
```

期待する結果: `true`。

- [ ] **Step 3: ガードの確認を実行し、失敗することを確かめる**

実行: `bash <tmp>/guard-check.sh <worktree root>`
期待する結果: ガードの行がすべて`FAIL`を出力し（bashが`install.sh`について`No such file or directory`を報告する）、1で終了する。`PASS no-side-effects`は出力される。

- [ ] **Step 4: `src/openpencil/install.sh`を書く**

タブでインデントする（ヒアドキュメントの`<<-EOF`が取り除くのは、行頭のタブだけ）。`_REMOTE_USER`は参照しない（手元でのガードの実行では設定されておらず、スクリプトにも必要ない）。

```bash
#!/usr/bin/env bash
set -eu

VERSION="${VERSION-0.8.5}"

err() {
	printf '\e[31m%s\e[m\n' "$*" >&2
}

# Check
## Version
VERSION="${VERSION#v}"
version_re='^[0-9]+\.[0-9]+\.[0-9]+([-.][0-9A-Za-z.]+)?$'
if [[ "${VERSION}" == "latest" ]] || [[ ! "${VERSION}" =~ ${version_re} ]]; then
	err "ERROR: Invalid version '${VERSION}'. 'latest' is not supported: ZSeven-W/openpencil publishes only prereleases. Set an exact version such as '0.8.5'."
	exit 1
fi
## User
if [[ "$(id -u)" -ne 0 ]]; then
	message="$(
		cat <<-EOF
		--------------------------------------------------------
		  Script must be run as root.
		  Use sudo, su, or add "USER root" to your Dockerfile.
		--------------------------------------------------------
		EOF
	)"
	err "${message}"
	exit 1
fi
## curl
if ! curl --version > /dev/null 2>&1; then
	err "ERROR: Install 'curl' before running this script."
	exit 1
fi

# Detect architecture
case "$(uname -m)" in
	x86_64)
		arch="x86_64"
		;;
	aarch64|arm64)
		arch="aarch64"
		;;
	*)
		err "ERROR: Unsupported architecture: $(uname -m)"
		exit 1
		;;
esac

# Check glibc
glibc_required="2.39"
glibc_found="$(getconf GNU_LIBC_VERSION 2> /dev/null)" || glibc_found=""
glibc_version=""
if [[ "${glibc_found}" == "glibc "* ]]; then
	glibc_version="${glibc_found#glibc }"
fi
if [[ -z "${glibc_version}" ]] \
	|| [[ "$(printf '%s\n' "${glibc_required}" "${glibc_version}" | sort -V | head -n 1)" != "${glibc_required}" ]]; then
	err "OpenPencil ${VERSION} requires glibc ${glibc_required} or later (found: ${glibc_found:-unknown}). Use a base image such as Ubuntu 24.04 or Debian 13."
	exit 1
fi

# Check for another op
install_dir="/usr/local/share/openpencil"
op_link="/usr/local/bin/op"
if [[ -e "${op_link}" || -L "${op_link}" ]]; then
	if [[ ! -L "${op_link}" || "$(readlink "${op_link}")" != "${install_dir}/op" ]]; then
		err "ERROR: Another 'op' (for example the 1Password CLI) is installed at ${op_link}. It was not changed. Remove it before installing OpenPencil."
		exit 1
	fi
fi

# Install runtime libraries
if command -v apt-get > /dev/null 2>&1; then
	apt-get update
	apt-get install -y --no-install-recommends \
		libfontconfig1 libfreetype6 zlib1g libstdc++6 ca-certificates
	rm -rf /var/lib/apt/lists/*
fi

# Download and verify
cli_asset="op-cli-linux-${arch}.tar.gz"
desktop_asset="openpencil-desktop-linux-${arch}.tar.gz"
download_url="https://github.com/ZSeven-W/openpencil/releases/download/v${VERSION}"
tmp_dir="$(mktemp -d)"
trap 'rm -rf "${tmp_dir}"' EXIT

for file in "${cli_asset}" "${desktop_asset}" SHA256SUMS.txt; do
	curl -fsSL "${download_url}/${file}" -o "${tmp_dir}/${file}"
done

for asset in "${cli_asset}" "${desktop_asset}"; do
	if ! checksum_line="$(
		grep -E "^[[:xdigit:]]{64}[[:space:]]+\\*?${asset//./\\.}$" "${tmp_dir}/SHA256SUMS.txt"
	)"; then
		err "ERROR: Checksum not found for ${asset}."
		exit 1
	fi
	printf '%s\n' "${checksum_line}" | (cd "${tmp_dir}" && sha256sum -c -)
done

# Install
extract_dir="${tmp_dir}/extract"
mkdir -p "${extract_dir}"
tar -xzf "${tmp_dir}/${cli_asset}" --no-same-owner -C "${extract_dir}"
tar -xzf "${tmp_dir}/${desktop_asset}" --no-same-owner -C "${extract_dir}"
for file in op openpencil-desktop; do
	if [[ ! -f "${extract_dir}/${file}" ]]; then
		err "ERROR: ${file} was not found in the downloaded archives."
		exit 1
	fi
done

rm -rf "${install_dir}"
mkdir -p "${install_dir}"
install -m 0755 "${extract_dir}/op" "${install_dir}/op"
install -m 0755 "${extract_dir}/openpencil-desktop" "${install_dir}/openpencil-desktop"
cp -R "${extract_dir}/font-notices" "${install_dir}/font-notices"
ln -sfn "${install_dir}/op" "${op_link}"

# Self-check
for bin in "${install_dir}/openpencil-desktop" "${install_dir}/op"; do
	if missing="$(ldd "${bin}" | grep 'not found')"; then
		err "ERROR: Missing shared libraries for ${bin}:"
		err "${missing}"
		exit 1
	fi
done

installed_version="$("${op_link}" --version)"
echo "Installed: ${installed_version}"
if [[ "${installed_version}" != *"${VERSION}"* ]]; then
	err "ERROR: Version mismatch: expected ${VERSION}, got ${installed_version}."
	exit 1
fi

echo "Done!"
```

実装者への注記:
- `VERSION="${VERSION-0.8.5}"`（コロン無し）は、明示的に空にした値を空のまま残す。そのため、REQ-002の「空」の場合は、黙って既定値になるのではなく拒否される。
- 版のエラーの文面には`'latest' is not supported`が含まれ、ガードの確認は、無効な入力3つすべてでこれと照合する。
- REQ-006のメッセージは、REQ-006の文とちょうど同じになるように、`ERROR: `の接頭辞を付けずに出力する。
- チェックサムのパイプラインに`pipefail`は無いが、`sha256sum`が最後のコマンドなので、不一致があれば`set -e`によってスクリプトが終了する。最初の`tar`の前に、両方のアーカイブを確認する。

- [ ] **Step 5: 実行可能にし、構文を確認する**

```bash
chmod 0755 src/openpencil/install.sh
bash -n src/openpencil/install.sh && echo SYNTAX_OK
```

期待する結果: `SYNTAX_OK`。

- [ ] **Step 6: ガードの確認を実行し、通ることを確かめる**

実行: `bash <tmp>/guard-check.sh <worktree root>`
期待する結果（終了コード0）:

```
PASS latest
PASS short
PASS empty
PASS nonroot
PASS glibc
PASS vprefix
PASS no-side-effects
```

REQ-013の手作業での確認も直接実行し、出力をbeadのnotesに貼る:

```bash
sudo env VERSION=0.8.5 bash src/openpencil/install.sh; echo "exit=$?"
```

期待する結果: 赤い行`OpenPencil 0.8.5 requires glibc 2.39 or later (found: glibc 2.36). Use a base image such as Ubuntu 24.04 or Debian 13.`と`exit=1`。その前に`apt-get`や`curl`の出力が無い。

- [ ] **Step 7: 任意のlint**

Task 1 Step 5と同じことを`src/openpencil/install.sh`に行う。警告が無いことを確かめるか、"shellcheck not installed"と記録する。

- [ ] **Step 8: JSONの確認をもう一度実行する**

Step 2の`jq -e`のコマンドを実行する。期待する結果: `true`。

- [ ] **Step 9: ダウンロード元と順序を見直す**

```bash
grep -nE 'https?://' src/openpencil/install.sh
grep -nE '^# |sha256sum -c|tar -xzf|apt-get update|readlink|getconf' src/openpencil/install.sh
```

期待する結果: URLは`https://github.com/ZSeven-W/openpencil/releases/download/v${VERSION}`だけ。行番号は`getconf` → `readlink`（既存の`op`のガード） → `apt-get update` → `sha256sum -c` → 2つの`tar -xzf`の行の順に増える。`api.github.com`、`openpencil.dev`、`brew`、`install-op.sh`は無い。

- [ ] **Step 10: Releaseのアセットを手作業で検証する（REQ-013）**

```bash
d="$(mktemp -d)" && cd "$d"
base=https://github.com/ZSeven-W/openpencil/releases/download/v0.8.5
for f in SHA256SUMS.txt op-cli-linux-x86_64.tar.gz op-cli-linux-aarch64.tar.gz openpencil-desktop-linux-x86_64.tar.gz openpencil-desktop-linux-aarch64.tar.gz; do
	curl -fsSL "$base/$f" -o "$f"
done
grep -E '  (op-cli|openpencil-desktop)-linux-(x86_64|aarch64)\.tar\.gz$' SHA256SUMS.txt | sha256sum -c -
tar -tzf op-cli-linux-aarch64.tar.gz; tar -tzf openpencil-desktop-linux-aarch64.tar.gz
cd - > /dev/null; rm -rf "$d"
```

期待する結果: `: OK`の行が4つ。一覧には、アーカイブのルートに`op`が、続けて`openpencil-desktop`と`font-notices/`のエントリが表示される。`sha256sum -c`の出力をbeadのnotesに貼る。（ダウンロードは約165 MB。）

- [ ] **Step 11: コミットする**

```bash
git add src/openpencil/devcontainer-feature.json src/openpencil/install.sh
git ls-files -s src/openpencil/install.sh   # expect mode 100755
git-spice commit create --no-restack -m "feat(openpencil): install op and openpencil-desktop from a pinned release" -m "Download op-cli and openpencil-desktop for the pinned ZSeven-W/openpencil version, verify both archives against the release SHA256SUMS.txt before unpacking, and install them under /usr/local/share/openpencil with an op symlink. Reject latest, glibc older than 2.39, and an existing non-OpenPencil op before any download."
```

### Task 3: `NOTES.md`と最終的な変更の範囲の確認

`release.yaml`が生成するREADMEに取り込む、利用者向けのNOTESを書く（REQ-011）。その後、ブランチがREQ-013の5つのファイルだけを含むことを確かめる。

**Files:**
- 作成: `src/openpencil/NOTES.md`

**Acceptance criteria:**
- `NOTES.md`が、REQ-011の6つのセクションを`##`の見出しとして、Which OpenPencil、Requirements、Version、Headless use、Conflicts、Licensesの順に持つ。
- `src/openpencil/README.md`をコミットしていない。
- `main`に対するブランチのdiffが、ちょうど5つのファイルを列挙し、ほかのパスを含まない。このリポジトリの`.devcontainer.json`は変わっていない。

- [ ] **Step 1: 失敗する内容の確認を書く**

```bash
check_notes() {
	local f=src/openpencil/NOTES.md
	test -f "$f" || { echo "FAIL missing $f"; return 1; }
	local h
	h="$(grep -E '^## ' "$f" | tr '\n' '|')"
	[[ "$h" == "## Which OpenPencil|## Requirements|## Version|## Headless use|## Conflicts|## Licenses|" ]] || { echo "FAIL headings: $h"; return 1; }
	for s in 'https://github.com/ZSeven-W/openpencil' 'openpencil.dev' 'Danila Poyarkov' 'Homebrew' 'glibc 2.39' 'Ubuntu 24.04' 'Debian 13' 'node:22-bookworm' '0.8.5' 'latest' 'SHA256SUMS.txt' 'op start --headless --file design.op' 'op status' 'op tools' 'op stop' 'OPENPENCIL_DESKTOP_BIN' '1Password' '/usr/local/share/openpencil/font-notices/'; do
		grep -qF -- "$s" "$f" || { echo "FAIL missing text: $s"; return 1; }
	done
	echo PASS
}
check_notes
```

ここで実行する。期待する結果: `FAIL missing src/openpencil/NOTES.md`。

- [ ] **Step 2: `src/openpencil/NOTES.md`を書く**

````markdown
## Which OpenPencil

This Feature installs [ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil): the `op` CLI and the windowless `openpencil-desktop` binary from its GitHub Releases. It is not openpencil.dev (Danila Poyarkov) or the Homebrew core `openpencil` cask, which are different projects with the same name.

## Requirements

- glibc 2.39 or later, for example Ubuntu 24.04 or Debian 13 base images.
- x86_64 or aarch64 Linux.

Debian 12-based images (for example `node:22-bookworm`, glibc 2.36) fail at build time with a message that names the glibc found.

## Version

The `version` option is pinned to `0.8.5` because upstream publishes only prereleases. `latest` is not accepted; set an exact version. Each downloaded archive is checked against the Release's `SHA256SUMS.txt` before it is unpacked.

## Headless use

```bash
op start --headless --file design.op
op status
op tools
op <tool> key=value
op stop
```

`OPENPENCIL_DESKTOP_BIN` is preset to `/usr/local/share/openpencil/openpencil-desktop`, so `op start --headless` finds the desktop binary without extra setup.

## Conflicts

The install fails if another `/usr/local/bin/op` (for example the 1Password CLI) is present. The existing file is left unchanged.

## Licenses

The font notices shipped with `openpencil-desktop` are kept in `/usr/local/share/openpencil/font-notices/`.
````

- [ ] **Step 3: 内容の確認を実行し、通ることを確かめる**

`check_notes`をもう一度実行する。期待する結果: `PASS`。

- [ ] **Step 4: コミットする**

```bash
git add src/openpencil/NOTES.md
git-spice commit create --no-restack -m "docs(openpencil): add notes on identity, requirements and headless use" -m "Explain which OpenPencil this is, the glibc 2.39 requirement, the pinned prerelease version, headless commands, the op name conflict, and where the font notices are kept. release.yaml merges these notes into the generated README."
```

- [ ] **Step 5: 最終的な変更の範囲を確認する（REQ-013）**

```bash
git diff --name-status main...HEAD
git ls-files -s src/openpencil/install.sh test/openpencil/openpencil-test.sh
test ! -e src/openpencil/README.md && echo NO_README
git diff --quiet main...HEAD -- .devcontainer.json .devcontainer && echo DEVCONTAINER_UNCHANGED
jq . src/openpencil/devcontainer-feature.json test/openpencil/scenarios.json > /dev/null && echo JSON_OK
bash -n src/openpencil/install.sh && bash -n test/openpencil/openpencil-test.sh && echo SYNTAX_OK
git status --porcelain
```

期待する結果:

```
A	src/openpencil/NOTES.md
A	src/openpencil/devcontainer-feature.json
A	src/openpencil/install.sh
A	test/openpencil/openpencil-test.sh
A	test/openpencil/scenarios.json
100755 ... src/openpencil/install.sh
100755 ... test/openpencil/openpencil-test.sh
NO_README
DEVCONTAINER_UNCHANGED
JSON_OK
SYNTAX_OK
```

さらに、`git status --porcelain`の出力が空であること。ブランチが別の未マージのブランチに積まれている場合は、`main`の代わりにその親ブランチと比べ、同じ5行になることを確かめる。summarizeとreviewのステージが引用できるように、Task 2のStep 6とStep 10、およびこのステップの出力をbeadのnotesに記録する。

## Non-Goals

- FeatureのGHCRへの公開の作業。このplanの作成時は、人間が`release.yaml`を手動で実行する前提だった。#103の後は、`src/**`（`src/**/README.md`を除く）の変更が`main`にpushされたときにも自動で動くので、#91のマージで公開される。
- これらのTaskの中でPRを開くことやマージすること。workflowのpublish/finalizeのライフサイクルが行う。
- tascon-frontendの変更（依頼の項目2と3）。
- MCPサーバーまたはskillとしてのOpenPencilの登録（`op install`）と、`entrypoint`やライフサイクルコマンド。
- 2.39より古いglibc（shimもソースからのビルドも行わない）、glibc以外のベース、x86_64/aarch64以外のアーキテクチャへの対応。
- GUIやライブエディター、`op start --web`、`.deb`/AppImageのパッケージ、VS Codeの拡張機能、AI機能。
- `openpencil-desktop`を省くオプション。
- 期待するSHA256の値を`install.sh`に直接書き込むこと（設計のApproach B。要件のQ1の答えは「しない」）。
- このリポジトリの`.devcontainer.json`へのFeatureの追加や、`src/openpencil/README.md`のコミット。
- glibcが古すぎる場合の経路のシナリオ（テストライブラリに、失敗を期待するシナリオの仕組みが無い。Task 2 Step 6が手作業で確認する）。

## Verification

手元（実装用のworktreeで行い、beadのnotesに記録する）:

| 確認 | 場所 | 期待する結果 |
|-------|-------|----------|
| 両方のスクリプトの`bash -n` | Task 1 Step 3、Task 2 Step 5、Task 3 Step 5 | `SYNTAX_OK` |
| 使える場合は、両方のスクリプトの`shellcheck -S warning` | Task 1 Step 5、Task 2 Step 7 | 警告が無い、または"not installed"を記録 |
| 両方のJSONファイルの`jq`（内容のアサーション付き） | Task 1 Step 3、Task 2 Step 2/8、Task 3 Step 5 | `true` / `JSON_OK` |
| ダウンロード前のガード（`latest`、`0.8`、空、root以外、glibc 2.36、`v0.8.5`）と、副作用が無いこと | Task 2 Step 6 | `PASS`の行が7つ |
| rootでのglibcのガードの手作業での実行（REQ-013） | Task 2 Step 6 | REQ-006のメッセージ、`exit=1`、apt/curlの出力が無い |
| ダウンロード元とステップの順序 | Task 2 Step 9 | ZSeven-WのURLが1つだけ。ガード → apt → 検証 → 展開の順 |
| Linux用の4つのアセットの手作業での`sha256sum -c` | Task 2 Step 10 | `OK`の行が4つ |
| `NOTES.md`のセクションと内容 | Task 3 Step 3 | `PASS` |
| 変更がちょうど5つのファイルで、modeが100755、READMEが無く、`.devcontainer.json`が変わっていない | Task 3 Step 5 | 列挙した出力、クリーンな作業ツリー |

CI（publishのライフサイクルがPRを開いた後。REQ-012とAC-5/AC-8の受け入れの証拠）:

- `test-scenarios (openpencil)`: ビルドログに`Installed: {"version":"0.8.5"}`と`Done!`があり、8回の`check`の呼び出し（`op_version`、`desktop_bin_env`、`no_missing_libraries`、`font_notices`、`headless_start`、`headless_status_running`、`headless_tools`、`headless_stop`）がすべて通る。
- `validate.yml`が`src/openpencil/devcontainer-feature.json`を受け入れる。
- `all-tests`が通る。PRのタイトルは`feat(openpencil): ...`（semantic PR titleのチェック）で、タイトルと本文は英語（`git-spice-workflow` Skillのルール。作成時にあったCIのPRの言語のチェックは、今は無い）。

リスクと代替策（headlessモードの決まりに従い、解消していない曖昧さをここに記録する）:

- `op start --headless`は、`--file`に指定したファイルが無いときに、それを作らないかもしれない。以前の調査では`.op`ファイルに書き込んだが、そのファイルが先に存在したかどうかは記録していない。CIで`headless_start`がファイルが無いというエラーで失敗したら、OpenPencil自身がファイルを作るようにテストを変え（例: `--file`なしで`op start --headless`を実行し、ほかはNOTESの使い方に合わせる）、変更を記録する。影響するのはREQ-012のaの行だけ。
- `--port`を付けない`op stop`は、既定以外のポートで起動したサーバーを見つけられないかもしれない。`headless_stop`が失敗したら、確認とtrapの両方で`op --port "${port}" stop`を使い、REQ-012のdに書かれたコマンドからの逸脱として記録する。
- CIのコンテナでポート7391が使われているかもしれない（要件のQ2）。REQ-012は別の固定ポートを許している。テストの`port=`だけを変える。
- `op start --headless`はフォアグラウンドで動くかもしれない。`timeout 120`により、その場合はジョブが固まらず`headless_start`の確認が失敗する。そのときの修正は、バックグラウンドで起動し（`op ... start --headless ... &`）、statusの再試行のループを残すこと。
- CIのrunnerはx86_64なので、CIが試すのはx86_64のアセットだけ。aarch64の経路は、Task 2 Step 10の手作業でのチェックサムとアーカイブの一覧の確認と、共通のコードの経路で補う。

## Decision Log

- 2026-11-21: plan-review で計画を承認。正式な plan/spec を保存する方針を採用。保存しない旨の旧記述はこの決定で変更。出典: /workspaces/devcontainer-features/.gc-artifacts/openpencil-feature/requirements.md, /workspaces/devcontainer-features/.gc-artifacts/openpencil-feature/brainstorming/design.md, /workspaces/devcontainer-features/.gc-artifacts/openpencil-feature/implementation-plan.md。
- 2026-12-30: planとspecを日本語に翻訳した。plans-maintenanceルールが、planを日本語で書くと定めているため。コードブロック、コマンド、引用したメッセージ、定型の見出しは原文のまま残した。
- 2026-12-30: 作成後に変わった前提を、注記で補った（PR #90のレビューでユーザーが承認）。`release.yaml`が`src/**`の`main`へのpushでも動くようになり（#103）、#91のマージがそのまま公開につながるため。あわせて、セクション名をplans-maintenanceルールに合わせた（`Context/Purpose`を`Summary`に、`Validation and Acceptance`を`Verification`に変更）。
- 2026-12-30: 既定の版を`0.8.5`の固定から`latest`に変えた（PR #91のレビューでユーザーが決定）。固定の理由は、upstreamがprereleaseしか公開せず`releases/latest`で解決できないことだったが、v0.10.0（2026-12-20）から安定版が公開され、理由が無くなったため。ほかのFeatureの既定値とも揃う。固定のままv0.11.1に上げる案は、手作業の更新が続くので採らなかった。
- 2026-12-30: ダウンロード元を`ZSeven-W/op-studio`にした。upstreamがv0.10.0でOP Studioに改名し、旧URLは転送で動いているだけのため。Featureのid `openpencil`は変えていない。バイナリ名と環境変数に`openpencil`が残っているため。
- 2026-12-30: PR #91のレビューで見つかった検査の抜けを直した（ユーザーが承認）。PATH上の別の`op`も拒否する。`ldd`自体の失敗、`font-notices/`が無いアーカイブ、版の部分一致をエラーにする。版の形式は、2つ目以降のハイフンとビルドメタデータ（`+`）も受け付ける。テストは`op stop`の後に状態も確かめる。
- 2026-12-30: シナリオの版の確認は、特定の版ではなく形式だけを見るようにした。既定値が`latest`で版が変わるため。要求した版との一致は`install.sh`の自己確認が見る。
- 2026-12-30: Featureのidを`openpencil`から`op-studio`に変えた（ユーザーが決定。idを変えないとした同日の決定を取り消す）。upstreamの改名に合わせるため。公開前なので、利用者の移行は要らない。インストール先は`/usr/local/share/op-studio/`にした。`openpencil-desktop`と`OPENPENCIL_DESKTOP_BIN`は、upstreamが今も使う名前なので変えない。push済みのブランチとこのplan・specのファイル名も変えない。
