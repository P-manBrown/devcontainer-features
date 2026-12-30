# openpencil-feature 仕様

## Approved requirements

## Requirements: `openpencil` dev container Feature

- Workflow root: df-d38if（`superpowers-build`）。依頼: gc-gsidのパート1（bead df-mu87x）。
- 元の設計（承認済み、自律、lane df-m9j7e）: `/workspaces/devcontainer-features/.gc-artifacts/openpencil-feature/brainstorming/design.md`
- 設計の承認の要約: `/workspaces/devcontainer-features/.gc-artifacts/openpencil-feature/brainstorming/design-approval.md`
- 上の2つは作成時の作業用ファイルで、リポジトリには無い。設計の内容は、下の「Adopted design」にある。
- specの保存: 作成時は写しを置かない方針だったが、計画の承認後に、このファイルとしてリポジトリに保存した（planのDecision Logの2026-11-21）。
- 作成後に変わった前提: 作成時の`release.yaml`は`workflow_dispatch`だけで動いた。#103の後は、`src/**`（`src/**/README.md`を除く）の変更が`main`にpushされたときにも自動で動く。そのため、実装のPR（#91）を`main`にマージすると、FeatureがGHCRに公開される。
- 作成後に変わった前提（2026-12-30に確認）: upstreamはv0.10.0から安定版を公開し、`GET /releases/latest`の転送先が得られるようになった。同じv0.10.0で、OpenPencilはOP Studioに改名され、リポジトリは`ZSeven-W/op-studio`に移った（旧URLは転送される）。`op`コマンド、`OPENPENCIL_DESKTOP_BIN`、Linux用のアセットの名前、glibc 2.39の要件は、v0.11.1でも変わらない。
- 要件の変更（2026-12-30、PR #91のレビューでユーザーが承認）: 既定の版を`latest`に変え、レビューで見つかった検査の抜けを直した。下の「Behavior Requirements」から「Acceptance Criteria」までは、変更後の要件である。「Problem Statement」の事実と「Adopted design」は、作成時の記録として残す。
- Featureの改名（2026-12-30、ユーザーが決定）: Featureのidを`openpencil`から`op-studio`に変えた。「W6H」から「Open Questions」までは改名後の名前で書く。このファイルの名前、冒頭の見出し、「Problem Statement」、「Adopted design」は、作成時の名前のまま残す。
- 作成: 2026-11-20、write-requirements-spec lane df-x2kl2、iteration 1、attempt 1。

### Problem Statement

人間が、ZSeven-W/openpencil（https://github.com/ZSeven-W/openpencil）のOpenPencilを採用すると決めた。openpencil.dev（Danila Poyarkov）は同じ名前の別のプロジェクトで、使ってはならない。依頼の項目1:

> devcontainer-features に、ZSeven-W/openpencil の op CLI と、ヘッドレスで動かすための openpencil-desktop（Linux 版）を入れる Feature を作る。配布物は ZSeven-W/openpencil の GitHub Releases から取り、SHA256 で確かめる。最新は v0.8.5 で prerelease なので、版を固定する。

このリポジトリには、そのためのFeatureが無い。Featureが無いと、ヘッドレスのOpenPencilを使いたいdev containerごとに、2つのバイナリを手作業でダウンロードし、検証し、配置しなければならない。tascon-frontend（依頼の項目2、bead tf-n64tm）がこのFeatureを待っている。

解決策を左右する事実（2026-11-20に、公開中のv0.8.5のReleaseとソースで確認）:

- upstreamのv0.8.0からv0.8.5までのリリースはすべてprereleaseなので、`GET /releases/latest`はリリースを返さない。
- Linux用のアセット: `op-cli-linux-{x86_64,aarch64}.tar.gz`（`op`を含む）と`openpencil-desktop-linux-{x86_64,aarch64}.tar.gz`（`openpencil-desktop`と`font-notices/`を含む）。`SHA256SUMS.txt`は、すべてのアセットを`<64 hex>  <name>`の形で列挙する。
- どちらのバイナリもGLIBC_2.39を必要とする。`openpencil-desktop`は、libz、libstdc++、libfontconfig、libfreetypeにもリンクしている。
- `op`は、デスクトップのバイナリをまず`OPENPENCIL_DESKTOP_BIN`で探し、次に自分の実行ファイルの隣で探す。
- `op --version`は`{"version":"0.8.5"}`を出力する。`op start --headless [--file X.op]`、`op status`、`op tools`、`op stop`がある。`--port N`はグローバルのフラグ（既定値3100）。`--port`を渡すと、`op status`と`op tools`は、検出を行わずにそのポートを直接使う。
- `op status`は、サーバーが動いているかどうかにかかわらず0で終了する。OpenPencilのサーバーが応答すれば`{"running":true,...}`を、それ以外は`{"running":false}`を出力する。
- 1Password CLIも`op`という名前のバイナリをインストールする。

### W6H

| 問い | 答え |
|----------|--------|
| Who | ヘッドレスのOP Studioを必要とするdev containerの開発者とAIエージェント。最初はtascon-frontend。このリポジトリのメンテナーがレビューしてマージする。 |
| What | 新しいFeature `op-studio`（`src/op-studio/`）と、そのテストシナリオ（`test/op-studio/`）。ZSeven-W/op-studio（旧`ZSeven-W/openpencil`）のReleaseから`op`と`openpencil-desktop`をインストールする。 |
| When | dev containerのイメージのビルド時。シナリオテストはPRのCIで動く。 |
| Where | コンテナ内のパス`/usr/local/share/op-studio/`と`/usr/local/bin/op`。ダウンロード元は`https://github.com/ZSeven-W/op-studio/releases/download/v<version>/`だけ。 |
| Why | 依頼が、SHA256の確認を備えたFeatureを求めている。版の固定も求めていたが、その理由（安定版が無いこと）が無くなったため、既定値は`latest`にした。これにより、コンテナ内で手作業なしに`op start --headless`が動く。 |
| Which | ZSeven-W/op-studioだけ。Linuxのx86_64とaarch64だけ。glibc 2.39以降のベース（例: Ubuntu 24.04、Debian 13）だけ。 |
| How | 設計のApproach Aを基に、既定値を`latest`に変えた`version`オプションを持ち、各アーカイブを同じReleaseの`SHA256SUMS.txt`と`sha256sum -c`で照合する。インストールの形は`git-spice`、`rtk`、`codebase-memory-mcp`に合わせる。 |

### User Stories

- US-1: 開発者として、glibc 2.39以降のdev containerに`"ghcr.io/P-manBrown/devcontainer-features/op-studio": {}`を足すと、ビルド後は追加の設定なしに、`op start --headless --file design.op`でヘッドレスのMCPサーバーが起動する。
- US-2: 古いベース（例: Debian 12、glibc 2.36）を使う開発者として、後からシンボル不足のエラーで失敗するのではなく、今のglibcの版と必要な版を示すメッセージとともに、ビルドが早い段階で失敗する。
- US-3: セキュリティを重視するメンテナーとして、インストールされたバイナリがすべてZSeven-W/op-studioのReleaseから来たもので、展開前にそのReleaseのSHA256の一覧と一致したことが分かる。
- US-4: すでに1Password CLIの`op`を持つ利用者として、Featureがそれを黙って置き換えることはない。
- US-5: 開発者として、既定では最新の安定版が入り、再現性が必要なときは`version`に正確な版を指定して固定できる。

### Technical Stories

- TS-1: `src/op-studio/devcontainer-feature.json`が、id、version、オプション、`containerEnv`を宣言する（REQ-001、REQ-002）。
- TS-2: `src/op-studio/install.sh`が、ダウンロードの前に入力と環境を検証する（REQ-002、REQ-005、REQ-006、REQ-009）。
- TS-3: `install.sh`が、ランタイムライブラリをインストールし、ファイルをダウンロード、検証、展開、配置してから、自己確認をする（REQ-003、REQ-004、REQ-007、REQ-008、REQ-010）。
- TS-4: `src/op-studio/NOTES.md`が、どのOP Studioか、要件、版の方針、ヘッドレスでの使い方、競合、ライセンスを説明する（REQ-011）。
- TS-5: `test/op-studio/scenarios.json`と`test/op-studio/op-studio-test.sh`が、インストールとヘッドレスの往復をCIで証明する（REQ-012）。
- TS-6: 変更は、`git-spice-workflow` Skillを通して`main`への1つのPRとして届ける（REQ-013）。

### Behavior Requirements

要件のIDは承認済みの設計に由来する。それぞれが、実装が満たさなければならない規則である。

#### REQ-001 Featureのメタデータ

`src/op-studio/devcontainer-feature.json`は次を含む。
- `id: "op-studio"`、`version: "1.0.0"`、`name: "OP Studio"`。
- `description`。ZSeven-W/op-studioの`op` CLIとヘッドレスの`openpencil-desktop`バイナリをGitHub Releasesからインストールすること、glibc 2.39以降が必要なこと、openpencil.devではないことを書く。
- `documentationURL`は`https://github.com/P-manBrown/devcontainer-features/tree/main/src/op-studio`、`licenseURL`は`https://github.com/P-manBrown/devcontainer-features/blob/main/LICENSE`。ほかのFeatureと同じ形にする。
- `containerEnv`: `{"OPENPENCIL_DESKTOP_BIN": "/usr/local/share/op-studio/openpencil-desktop"}`。
- `installsAfter`: `["ghcr.io/devcontainers/features/common-utils"]`。
- `entrypoint`、`mounts`、`postCreateCommand`、`postStartCommand`、その他のライフサイクルコマンドは置かない。

#### REQ-002 版のオプション

- `options.version`: `type: "string"`、`default: "latest"`、`proposals: ["latest", "0.11.1"]`、descriptionは`Version to install: 'latest' or an exact release version (e.g. '0.11.1').`
- `install.sh`は`VERSION`（未設定または空なら`latest`）を読み、先頭の`v`を1つ取り除く。
- 結果が`latest`でなく、拡張正規表現`^[0-9]+\.[0-9]+\.[0-9]+([-.+][0-9A-Za-z.+-]+)?$`にも一致しない場合、スクリプトはダウンロードの前に0以外で終了する。メッセージには、`latest`か`0.11.1`のような正確な版を指定することを書く。
- `latest`は、`https://github.com/ZSeven-W/op-studio/releases/latest`の転送先のタグから解決する（`git-spice`、`rtk`と同じ方法。GitHub APIは使わない）。解決は、`ca-certificates`が入るREQ-007の後に行う。転送先が`*/releases/tag/v?*`の形でなければ、エラーで0以外で終了する。

#### REQ-003 ダウンロード元

- ダウンロードのベースURLは`https://github.com/ZSeven-W/op-studio/releases/download/v${VERSION}/`だけ。改名後のURLを使い、旧URLの転送に頼らない。
- スクリプトは、そこからちょうど3つのファイル`op-cli-linux-${arch}.tar.gz`、`openpencil-desktop-linux-${arch}.tar.gz`、`SHA256SUMS.txt`を`curl -fsSL`でダウンロードする（404などのHTTPエラーでビルドが失敗するように）。
- ファイルは`tmp_dir="$(mktemp -d)"`に置き、`trap 'rm -rf "${tmp_dir}"' EXIT`で削除する。
- openpencil.dev、Homebrewの`openpencil` cask、upstreamの`install-op.sh`、GitHub APIにはリクエストを送らない。

#### REQ-004 展開前のSHA256の検証

- 2つのアーカイブのそれぞれについて、スクリプトは`SHA256SUMS.txt`から該当する行を`grep -E "^[[:xdigit:]]{64}[[:space:]]+\*?${asset//./\\.}$"`で取り出す。
- 一致する行が無ければ、`Checksum not found for <asset>`を出して0以外で終了する。
- あれば、その行を`(cd "${tmp_dir}" && sha256sum -c -)`にパイプで渡す。一致しなければ0以外で終了する。
- 両方の確認が通るまで、どちらのアーカイブも展開しない。

#### REQ-005 前提条件

ダウンロードの前に、次の順で確認する。
- スクリプトがrootで動いていること。そうでなければ、ほかのFeatureと同じメッセージのブロックを出して終了する。
- `curl`がPATHにあること。無ければ、`curl`の名前を挙げたエラーで終了する。
- `uname -m`の値を対応付ける。`x86_64`は`x86_64`に、`aarch64`と`arm64`は`aarch64`にする。ほかの値なら、その値を挙げたエラーで終了する。

#### REQ-006 glibcのガード

- ダウンロードの前（aptのステップよりも前）に、スクリプトは`getconf GNU_LIBC_VERSION`を実行する。
- コマンドが失敗した場合、出力が`glibc `で始まらない場合（例: musl/Alpine）、または版が`2.39`より低い場合（`sort -V`で比較）、スクリプトは次のメッセージを出して0以外で終了する: `OP Studio <version> requires glibc 2.39 or later (found: <found value or "unknown">). Use a base image such as Ubuntu 24.04 or Debian 13.`

#### REQ-007 ランタイムライブラリ

- `apt-get`がPATHにあれば、スクリプトは`apt-get update`、`apt-get install -y --no-install-recommends libfontconfig1 libfreetype6 zlib1g libstdc++6 ca-certificates`、`rm -rf /var/lib/apt/lists/*`の順に実行する。
- `apt-get`がPATHに無ければ、このステップを飛ばす。その場合、足りないライブラリはREQ-010が検出する。

#### REQ-008 インストール後の配置と環境変数

- スクリプトは両方のアーカイブを`${tmp_dir}/extract`に展開する。アーカイブが置くはずの場所に`op`、`openpencil-desktop`、`font-notices/`のどれかが無ければ、既存のインストールを削除する前に、足りないものの名前を挙げて0以外で終了する。
- `/usr/local/share/op-studio/`があれば削除してから作り直す。別の版で再ビルドしたときに古いファイルが残らないようにするため。
- `op`と`openpencil-desktop`を`install -m 0755`でそこにインストールし、アーカイブの`font-notices/`ディレクトリをそのままそこにコピーし、`ln -sfn /usr/local/share/op-studio/op /usr/local/bin/op`を実行する。
- 結果の配置:

```
/usr/local/bin/op -> /usr/local/share/op-studio/op
/usr/local/share/op-studio/op
/usr/local/share/op-studio/openpencil-desktop
/usr/local/share/op-studio/font-notices/   (NOTICE.txt and the OFL texts from the archive)
OPENPENCIL_DESKTOP_BIN=/usr/local/share/op-studio/openpencil-desktop   (containerEnv, REQ-001)
```

#### REQ-009 既存の`op`のガード

- ダウンロードの前に、`/usr/local/bin/op`が（ファイルまたはシンボリックリンクとして）存在し、かつ`/usr/local/share/op-studio/op`を指すシンボリックリンクでなければ、スクリプトは0以外で終了する。メッセージには、別の`op`（例: 1Password CLI）が`/usr/local/bin/op`にインストールされていることと、それを変更していないことを書く。
- PATH上のほかの場所に`op`がある場合も（1Password CLIのaptパッケージは`/usr/bin/op`に入れる）、実体が`/usr/local/share/op-studio/op`でなければ、その場所を挙げて同じように終了する。
- すでに`/usr/local/share/op-studio/op`を指すシンボリックリンク（再ビルドの場合）は許し、置き換える。

#### REQ-010 ビルド時の自己確認

- `ldd /usr/local/share/op-studio/openpencil-desktop`と`ldd /usr/local/share/op-studio/op`は、0で終了し、`not found`を含む行を出力してはならない。`ldd`が失敗した場合や`not found`の行がある場合、スクリプトは`ldd`の出力を表示して0以外で終了する。
- スクリプトは`/usr/local/bin/op --version`を実行して`Installed: <output>`を出力し、その出力に、二重引用符で囲んだ`"${VERSION}"`が含まれなければ（`0.8.5`の指定で`0.8.50`を受け入れないため）、版の不一致のエラーで0以外で終了する。
- 成功したときにスクリプトが最後に出力する行は`Done!`。

#### REQ-011 NOTESと生成されるREADME

`src/op-studio/NOTES.md`は、次の短いセクションを持つ。
- **Which OP Studio**: v0.10.0でOP Studioに改名されたこと、ZSeven-W/op-studio（旧ZSeven-W/openpencil）とそのURL。openpencil.dev（Danila Poyarkov）でも、Homebrew coreの`openpencil` caskでもない。
- **Requirements**: glibc 2.39以降（例: Ubuntu 24.04、Debian 13）、x86_64またはaarch64。Debian 12ベースのイメージ（例: `node:22-bookworm`）は、ビルド時に分かりやすいメッセージを出して失敗する。
- **Version**: 既定値は`latest`（ビルド時の最新の安定版）。再現性が必要な場合やprereleaseを使う場合は、正確な版を指定する。各アーカイブはReleaseの`SHA256SUMS.txt`と照合する。
- **Headless use**: `op start --headless --file design.op`、続けて`op status`、`op tools`、`op <tool> key=value`、`op stop`。`OPENPENCIL_DESKTOP_BIN`は設定済み。
- **Conflicts**: `/usr/local/bin/op`またはPATH上のほかの場所に別の`op`（例: 1Password CLI）があると、インストールは失敗する。このFeatureより後に入る`op`は検出しない。
- **Licenses**: `openpencil-desktop`に同梱されたフォントの表記は、`/usr/local/share/op-studio/font-notices/`に残す。

`src/op-studio/README.md`はコミットしない。`release.yaml`が生成する。

#### REQ-012 テストシナリオ

`test/op-studio/scenarios.json`は、ちょうど1つのシナリオを持つ。

```json
{
  "op-studio-test": {
    "image": "mcr.microsoft.com/devcontainers/base:ubuntu",
    "remoteUser": "vscode",
    "features": { "op-studio": {} }
  }
}
```

`test/op-studio/op-studio-test.sh`（`#!/bin/bash`、`set -e`、`source dev-container-features-test-lib`、`check`の呼び出し、`reportResults`）は、次をそれぞれ1回の`check`の呼び出しで確認する。
1. `op --version`の出力に、`"version":"<数字>.<数字>.<数字>`の形の版が含まれる（既定値が`latest`なので、特定の版とは比べない。要求した版との一致はREQ-010が確かめる）。
2. `OPENPENCIL_DESKTOP_BIN`が`/usr/local/share/op-studio/openpencil-desktop`と等しく、そのファイルが実行可能である。
3. どちらのバイナリでも、`ldd`が`not found`の行を出力しない。
4. `/usr/local/share/op-studio/font-notices/NOTICE.txt`が存在する。
5. ヘッドレスの往復。シナリオの`vscode`ユーザーで、`mktemp -d`で作ったディレクトリの中で、固定のポート`7391`を使って実行する（CIで7391が使われている場合、実装者は別の固定ポートを選んでよい。a〜cでは同じポートを使う）。
   - a. `op --port 7391 start --headless --file "$dir/t.op"`が0で終了する。
   - b. `op --port 7391 status`の出力に`"running":true`が含まれる。`op status`はサーバーが動いていなくても0で終了するので、終了コードだけでは足りない。
   - c. `op --port 7391 tools`が0で終了し、出力に`"name"`が含まれる。
   - d. `op stop`が0で終了し、その後の`op --port 7391 status`の出力に`"running":false`が含まれる。`op stop`はサーバーが見つからなくても0で終了するので、終了コードだけでは足りない。
   スクリプトは、終了時に`op stop`を（結果を無視して）実行する`trap`を設定する。確認が失敗しても、サーバーが動いたまま残らないようにするため。

glibcが古すぎる場合の経路にはシナリオが無い。テストライブラリに、失敗を期待するシナリオの仕組みが無いためである。手作業で確認する（REQ-013）。

#### REQ-013 納品と検証

- 変更するファイルは、ちょうど`src/op-studio/devcontainer-feature.json`、`src/op-studio/install.sh`（mode 0755）、`src/op-studio/NOTES.md`、`test/op-studio/scenarios.json`、`test/op-studio/op-studio-test.sh`とする。ほかのFeatureのファイルは変えない。このリポジトリ自身の`.devcontainer.json`にも、このFeatureを足さない（glibcが2.36のため）。
- リポジトリの`git-spice-workflow` Skillを通して、1つのブランチと、`main`への1つのPRにする。Conventional Commitのtypeとscopeは`feat(op-studio)`。
- PRの前に、実装者は次を実行して記録する。両方のスクリプトの`bash -n`。インストールされている場合は、両方のスクリプトの`shellcheck`。両方のJSONファイルの`jq .`。v0.8.5のReleaseからの、Linux用の4つのアセットと`SHA256SUMS.txt`の手作業でのダウンロードと、それらに対する`sha256sum -c`。glibcのガードの手作業での確認（このdev container（Debian 12、glibc 2.36）で、`VERSION=0.8.5`を付けて`install.sh`をrootで実行し、ダウンロードの前にREQ-006のメッセージを出して0以外で終了することを確かめる）。
- シナリオテストはCIでだけ動く（このdev containerにはDockerが無い）。`op-studio`に対するCIの`test-scenarios`の項目と、`all-tests`のチェックが、REQ-012の受け入れの証拠になる。

#### Coverage

| ID | 要件 | Status |
|----|-------------|--------|
| REQ-001 | Featureのメタデータ | covered |
| REQ-002 | 版のオプション | covered |
| REQ-003 | ダウンロード元 | covered |
| REQ-004 | 展開前のSHA256の検証 | covered |
| REQ-005 | 前提条件 | covered |
| REQ-006 | glibcのガード | covered |
| REQ-007 | ランタイムライブラリ | covered |
| REQ-008 | インストール後の配置と環境変数 | covered |
| REQ-009 | 既存の`op`のガード | covered |
| REQ-010 | ビルド時の自己確認 | covered |
| REQ-011 | NOTESと生成されるREADME | covered |
| REQ-012 | テストシナリオ | covered |
| REQ-013 | 納品と検証 | covered |

### Example Mapping

| 規則 | 例 | 期待する結果 |
|------|---------|-----------------|
| REQ-002 既定の版 | オプションを設定しない、または空 | 最新の安定版をインストールする（2026-12-30の時点では0.11.1） |
| REQ-002 先頭の`v` | `version: "v0.8.5"` | `0.8.5`として扱う |
| REQ-002 `latest`の解決の失敗 | `releases/latest`がタグへ転送されない | `Failed to resolve the latest OP Studio version`を出してビルドが失敗する |
| REQ-002 形式の誤り | `version: "0.8"` | ダウンロードの前にビルドが失敗する |
| REQ-003 存在しないタグ | `version: "9.9.9"` | `curl -f`が404を受け取り、ビルドが失敗する |
| REQ-004 チェックサムの不一致 | アーカイブのバイト列が`SHA256SUMS.txt`と異なる | `sha256sum -c`が失敗する。何も展開されず、ビルドが失敗する |
| REQ-004 行が無い | アセットが`SHA256SUMS.txt`に載っていない | `Checksum not found for <asset>`を出し、ビルドが失敗する |
| REQ-005 アーキテクチャ | `uname -m` = `arm64` | `aarch64`のアセットをダウンロードする |
| REQ-005 アーキテクチャ | `uname -m` = `riscv64` | `riscv64`の名前を挙げてビルドが失敗する |
| REQ-006 古いglibc | Debian 12（glibc 2.36） | ダウンロードの前に、`glibc 2.36`を示すREQ-006のメッセージを出してビルドが失敗する |
| REQ-006 glibc以外 | Alpine（musl。`getconf GNU_LIBC_VERSION`が失敗する） | `found: unknown`を出してビルドが失敗する |
| REQ-006 OK | `base:ubuntu`（Ubuntu 24.04、glibc 2.39） | ガードを通過する |
| REQ-009 1Passwordの`op`がある | `/usr/local/bin/op`が通常のファイル | ビルドが失敗する。ファイルは変わらない |
| REQ-009 aptの1Password CLIがある | `/usr/bin/op`が通常のファイル | `/usr/bin/op`を挙げてビルドが失敗する。ファイルは変わらない |
| REQ-009 再ビルド | `/usr/local/bin/op` -> `/usr/local/share/op-studio/op` | 許す。リンクを作り直す |
| REQ-008 版の変更 | 別の有効な版で再ビルドする | `/usr/local/share/op-studio/`を丸ごと置き換える |
| REQ-010 ライブラリの不足 | aptもlibfontconfigも無いベース | `ldd`が`not found`を示す。それを列挙してビルドが失敗する |
| REQ-012 statusの確認 | サーバーが動いていない | `op --port 7391 status`は`{"running":false}`を出力して0で終了する。`"running":true`が無いので確認は失敗する |

### Acceptance Criteria

| AC | 基準 | 証拠 | 要件 |
|----|-----------|----------|--------------|
| AC-1 | `src/op-studio/`に、`devcontainer-feature.json`（id `op-studio`、version `1.0.0`、`version`の既定値`latest`、`containerEnv.OPENPENCIL_DESKTOP_BIN`）、実行可能な`install.sh`、`NOTES.md`があり、`README.md`が無い。 | PRのdiff、`jq .`、`git ls-files -s`のmode 100755 | REQ-001, REQ-002, REQ-011 |
| AC-2 | `install.sh`は`github.com/ZSeven-W/op-studio/releases/download/v<version>/`からだけダウンロードし、どちらのアーカイブも展開する前に、両方をそのReleaseの`SHA256SUMS.txt`と`sha256sum -c`で照合する。 | `install.sh`のコードレビュー、4つのアセットの手作業での`sha256sum -c` | REQ-003, REQ-004 |
| AC-3 | `version`の形式が誤っていれば、REQ-002のメッセージを出してビルドが失敗する。既定値では最新の安定版をインストールする。 | コードレビュー、CIのシナリオ（`op --version`） | REQ-002 |
| AC-4 | glibcが2.39未満なら、ダウンロードの前にREQ-006のメッセージを出してビルドが失敗する。 | このdev containerでの手作業の実行の、記録した出力 | REQ-005, REQ-006 |
| AC-5 | `mcr.microsoft.com/devcontainers/base:ubuntu`で、`op-studio-test`のシナリオがCIで通る。`op status`が`"running":true`を返すヘッドレスの往復を含む。 | CIの`test-scenarios`（op-studio）の結果 | REQ-007, REQ-008, REQ-010, REQ-012 |
| AC-6 | OP Studioのものではない既存の`op`を、上書きすることも、黙って隠すこともない。 | REQ-009のガードのコードレビュー（ダウンロードの前に動く） | REQ-009 |
| AC-7 | `NOTES.md`が、ZSeven-Wの名前を挙げ、openpencil.devとHomebrew coreのcaskについて注意し、glibc 2.39の要件と版の指定方法を書いている。 | PRのdiff | REQ-011 |
| AC-8 | CIの`all-tests`が通り、PRが列挙した5つのファイルだけを変え、PRが`git-spice-workflow`を通してtype `feat(op-studio)`で作られている。 | PRのチェックとファイルの一覧 | REQ-013 |

### Out Of Scope

- FeatureのGHCRへの公開の作業。作成時の`release.yaml`は`workflow_dispatch`だけで動き、人間が実行する前提だった（今は`main`へのpushでも動く。冒頭の「作成後に変わった前提」を参照）。
- tascon-frontendの変更（ベースイメージ、Featureの利用、docs）。これらは依頼の項目2と3。
- Claude CodeやCodexのMCPサーバーまたはskillとしてのOP Studioの登録（`op install`）と、entrypointやライフサイクルのフック。
- 2.39より古いglibcへの対応。shimもソースからのビルドも行わない。
- GUIやライブエディター（`--headless`を付けない`op start`、`op start --web`）、`.deb`とAppImageのパッケージ、VS Codeの拡張機能、AI機能。
- `openpencil-desktop`を省くオプション。
- このリポジトリ自身の`.devcontainer.json`へのFeatureの追加。
- `src/op-studio/README.md`のコミット。
- 期待するSHA256の値を`install.sh`に書き込むこと（設計のApproach B）。Open Questionsを参照。

### Open Questions

計画や実装を妨げるものは無い。それぞれに答えを記録してあり、レビュアーはそれを覆せる。

- Q1: upstreamがReleaseのアセットを`SHA256SUMS.txt`の行ごと差し替えたことを検出するために、`install.sh`にも期待するSHA256の値を4つ持たせるべきか（設計のApproach B）。今回のビルドでの答え: 持たせない。依頼が求めているのはSHA256の確認だけで、Approach Aはリポジトリの既存の形に合う。後からBを採用しても、Featureのインターフェースは変わらない。
- Q2: CIのシナリオのコンテナで、ポート7391は空いているか。空いていると仮定する（ほかのサービスが無い新しいコンテナのため）。使われていれば、実装者が別の固定ポートを選び、REQ-012のa〜cで使う。

## Adopted design

## 設計の候補: `openpencil` dev container Feature

- Root bead: df-d38if（superpowers-build）。Lane bead: df-jol04。依頼: gc-gsidのパート1（df-mu87x）。
- Iteration: 1（attempt 1）。承認の方式: 自律。
- 承認の状態: **承認済み（自律、design-approval lane df-m9j7e、2026-11-20）。** 承認の要約の`design-approval.md`は作成時の作業用ファイルで、リポジトリには無い。

### Checklist state (Superpowers brainstorming items 1-5)

| # | 項目 | 状態 |
|---|------|-------|
| 1 | プロジェクトの状況の調査 | 済み。「Project context」を参照。 |
| 2 | Visual Companionを使うかの判断 | 提案しない。見た目についての問いが無いため（CLIをインストールするFeatureで、UIが無い）。 |
| 3 | 確認の質問 | 人間に聞く必要のあるものは無い。依頼とupstreamの事実で、すべての決定が定まる。仮定は「Decisions taken autonomously」に列挙する。 |
| 4 | 複数の案とトレードオフ | 済み。3つの案を挙げ、Aを推奨する。 |
| 5 | 節に分けた設計 | 済み。下の節1〜6。 |

### Requested outcome

依頼の本文（人間のメールgc-wisp-c62lv4。df-mu87xに引用されている）:

> OpenPencil を導入する（人の決定）。使うのは ZSeven-W/openpencil（作者 ZSeven-W、https://github.com/ZSeven-W/openpencil）。openpencil.dev（作者 Danila Poyarkov）は同じ名前の別物で、使わない。
> 1. devcontainer-features に、ZSeven-W/openpencil の op CLI と、ヘッドレスで動かすための openpencil-desktop（Linux 版）を入れる Feature を作る。配布物は ZSeven-W/openpencil の GitHub Releases から取り、SHA256 で確かめる。最新は v0.8.5 で prerelease なので、版を固定する。

このパートは、FeatureのPRが`main`にマージされた時点で完了する。その後、tascon-frontendのパート（依頼の項目2、bead tf-n64tm）が、glibc 2.39以降のベースでこのFeatureを使う。

要するに、`src/openpencil`と`test/openpencil`を足す。このFeatureは、ZSeven-W/openpencil v0.8.5のGitHub Releaseから`op` CLIとLinux用の`openpencil-desktop`バイナリをインストールし、各アーカイブをSHA256で確かめ、追加の設定なしで`op start --headless`が動くようにする。

### Project context（2026-11-20に確認）

リポジトリ:
- Featureは`src/<id>/`にある（`devcontainer-feature.json`、`install.sh`、任意の`NOTES.md`）。テストは`test/<id>/`にある（`scenarios.json`と、シナリオごとに1つの`<scenario>.sh`）。CIは`devcontainer features test -f <id> --skip-autogenerated .`を実行するので、動くのはシナリオだけ。新しいFeatureは自動的に対象になる（`plan`ジョブが`src/*/devcontainer-feature.json`を列挙する）。
- `src/<id>/`の下の`README.md`は、`release.yaml`（作成時はworkflow_dispatchだけで動き、人間が実行した。今は`main`へのpushでも動く）が、JSONと`NOTES.md`から生成する。新しく足したFeature（例: `bmad`）はREADMEをコミットしていない。
- GitHub Releasesのバイナリを扱う形（`git-spice`、`rtk`、`codebase-memory-mcp`）: rootの確認、`curl`の有無の確認、`uname -m` → アセットのアーキテクチャ（`x86_64`/`aarch64`）の対応付け、`trap`で片付ける`mktemp -d`へのアセットとリリースのチェックサムファイルのダウンロード、アセットに該当する行の`grep`、`sha256sum -c`の実行、`install -m 0755`でのインストール、最後に`echo "Done!"`。スクリプトは`set -eu`、タブのインデント、赤で出力するヘルパー`err()`を使う。
- テストシナリオは、`remoteUser: vscode`で`mcr.microsoft.com/devcontainers/base:ubuntu`を使う。このイメージはUbuntu 24.04（glibc 2.39）。
- このdev container（Debian 12、glibc 2.36）にはDockerが無い。シナリオテストはCIでしか動かせない。glibcが古すぎるので、リポジトリ自身の`.devcontainer.json`にこのFeatureを足してはならない。

upstreamのZSeven-W/openpencil v0.8.5（公開中のReleaseで確認）:
- v0.8.0からv0.8.5までのリリースは、すべてprereleaseとされている。そのため`GET /releases/latest`が返せる安定版のリリースが無く、このリポジトリでいつも使う`latest`の解決は機能しない。
- Linux用のアセット: `op-cli-linux-{x86_64,aarch64}.tar.gz`（`op`のバイナリだけ、約3.5 MB）と`openpencil-desktop-linux-{x86_64,aarch64}.tar.gz`（`openpencil-desktop`のバイナリ、展開後162〜173 MBと、OFLの本文とNOTICE.txtを含む`font-notices/`）。
- `SHA256SUMS.txt`は、すべてのアセットを`<64 hex>  <name>`の形式で列挙する。2026-11-20に、Linux用の4つのtarballすべてを`sha256sum -c`で検証し、OKだった。
  - `op-cli-linux-aarch64.tar.gz` 47b6a85ae7508bc67c4508636fdb113679836d0be8d06ccea07c90217bffed29
  - `op-cli-linux-x86_64.tar.gz` 5bce59ac406048c08a4fd7f04a5f8761d0a29cfe0d3873743e916e642b4df5e4
  - `openpencil-desktop-linux-aarch64.tar.gz` 3ed57eab1239147ed861cd3f18b4df9fbe0544ae412fc763c41d4a1577c1be58
  - `openpencil-desktop-linux-x86_64.tar.gz` 0e554f611e6406d9819e35e204a640586cf656cb5b4ad051b0a31c2783046b24
- ELFの要件（`readelf`による。両アーキテクチャ）: `op`はlibc、libm、libgcc_s、GLIBC_2.39を必要とする。`openpencil-desktop`はそれに加えてlibz、libstdc++、libfontconfig、libfreetypeを必要とし、同じくGLIBC_2.39を必要とする。
- `op`は次のようにデスクトップのバイナリを探す（`crates/op-cli/src/app_control_cli.rs`の`find_desktop_binary`）。`OPENPENCIL_DESKTOP_BIN`が設定されていればそれを使う（そのファイルが無ければエラーにする）。設定されていなければ、`current_exe()`の隣の`openpencil-desktop`または`OpenPencil`を探し、次に`./target/{debug,release}/`を探す。
- `op --version`があり、`{"version":"0.8.5"}`を出力する（`command_helpers.rs`の`version_json()`が`CARGO_PKG_VERSION`を使う。この文字列はバイナリの中にもある）。`op start --headless [--file X.op] [--port N]`、`op status`、`op stop`がある（usage.txt）。
- 以前の調査（tascon-frontendのtf-uwqi5.1、tf-uwqi5.2）で、glibc 2.39があれば、`op start --headless`が179個のtoolを持つMCPをHTTPで提供し、`.op`ファイルを書き、`--item`でPNGをエクスポートできることを確認した。
- 名前の衝突: 1Password CLIも`op`という名前のバイナリをインストールする。

### Constraints

- ダウンロードは`https://github.com/ZSeven-W/openpencil/releases/download/v<version>/`からだけ行う。openpencil.dev、Homebrewの`openpencil` cask、`install-op.sh`のcurl|bashの経路からは決して行わない。
- ダウンロードしたアーカイブは、すべて展開する前にSHA256で確かめる。
- 版を固定する。既定値は`0.8.5`で、`latest`には対応しない。
- 対象のイメージはglibc ≥ 2.39で、x86_64またはaarch64のLinuxだけ。
- 上に挙げた、既存のFeatureのスクリプトの慣習に従う。

### Non-goals

- GHCRへの公開の作業。作成時の`release.yaml`は手動で、人間が実行する前提だった（今は`main`へのpushでも動く）。
- tascon-frontendの変更（ベースイメージ、Featureの利用、docs）。これは依頼の項目2と3。
- Claude CodeやCodexのMCPサーバーまたはskillとしてのOpenPencilの登録（`op install`）と、entrypointやpostStartのフック。
- 古いglibcへの対応。glibcのshimもソースからのビルドも行わない。
- GUIやライブエディター（`--headless`を付けない`op start`、`op start --web`）、`.deb`/AppImageのパッケージ、VS Codeの拡張機能、AI機能。
- デスクトップのバイナリを省くオプション。依頼は両方を求めている。
- このリポジトリ自身の`.devcontainer.json`へのFeatureの追加。
- `src/openpencil/README.md`のコミット。リリース時に生成される。

### Approaches

**A. `version`オプションを0.8.5に固定し、リリースの`SHA256SUMS.txt`と照合する（推奨）。**
`install.sh`は、固定したタグから両方のtarballと`SHA256SUMS.txt`をダウンロードし、各アセットに該当する行を`grep`し、`sha256sum -c`を実行する。`version`オプションの既定値は`0.8.5`。利用者は別のタグも指定でき、そのタグはそのタグ自身の`SHA256SUMS.txt`と照合される。
- 利点: git-spice、rtk、codebase-memory-mcpと同じ仕組みなので、レビュアーとメンテナーがすでに知っている。upstreamの新しいリリースに移るときは、既定値を1つ変えてFeatureのバージョンを上げるだけで済む。「SHA256 で確かめる」と「版を固定する」を満たす。
- 欠点: チェックサムがアーカイブと同じReleaseから来る。upstreamのメンテナーがアセットを`SHA256SUMS.txt`の行ごと差し替えた場合、この確認では検出できない。この確認が防ぐのは破損と転送中の改ざんで、Release自体の変更ではない。

**B. 期待するSHA256の値を`install.sh`に書き込み、版をenumで固定する。**
`install.sh`が0.8.5の4つのハッシュの表を持ち（`version`は`enum: ["0.8.5"]`）、それと照合する。upstream自身の`install-op.sh`が`op`に対して行っている方法である。
- 利点: 固定が最も強い。Releaseのアセットが後から変わると、ビルドが失敗する。
- 欠点: 版を上げるたびに、4つのハッシュを手で写す必要がある。Featureの新しいリリースが無いと、利用者は別の版を選べない。リポジトリの既存の形から外れ、手で写したハッシュの表という新しい種類のレビュー対象が増える。

**C. upstreamの`.deb`（GUIのパッケージ）と`install-op.sh`をインストールする。**
- 利点: upstreamのパッケージを使う。
- 欠点: `.deb`はデスクトップのGUIアプリで、必要のない依存関係一式を伴う。また、`op start --headless`の動作を確かめた`openpencil-desktop`のヘッドレスのバイナリとは別の成果物である。`install-op.sh`はcurl|bashで、固定するのは`op`だけで、デスクトップのバイナリは固定しない。却下。

**推奨: A。** 書かれた要件をすべて満たし、リポジトリの定着した形に合い、版を上げる作業が1行の変更で済む。Bの追加の保護が対象とする脅威（upstreamのメンテナーによるアセットの差し替え）には、依頼は触れていない。BはFeatureのインターフェースを変えずに後から採用できるので、要件ではなく選択肢として記録する（「Unresolved questions」を参照）。

### Design

#### 1. Featureのメタデータ — `src/openpencil/devcontainer-feature.json`

- `id: "openpencil"`、`version: "1.0.0"`、`name: "OpenPencil (ZSeven-W)"`。
- `description`: ZSeven-W/openpencilの`op` CLIとヘッドレスの`openpencil-desktop`バイナリをGitHub Releasesからインストールする。glibc 2.39以降が必要なことと、openpencil.devではないことを書く。
- `documentationURL`、`licenseURL`はほかのFeatureに合わせる（`.../tree/main/src/openpencil`、`.../blob/main/LICENSE`）。
- `options.version`: `type: string`、`default: "0.8.5"`、`proposals: ["0.8.5"]`、descriptionは"Exact ZSeven-W/openpencil release version (e.g. '0.8.5'). 'latest' is not supported: upstream publishes only prereleases."
- `containerEnv`: `OPENPENCIL_DESKTOP_BIN=/usr/local/share/openpencil/openpencil-desktop`。`current_exe()`がシンボリックリンクをどう解決するかに左右されずに、`op start --headless`がバイナリを見つけられるようにする。
- `installsAfter`: `ghcr.io/devcontainers/features/common-utils`。
- `entrypoint`、`mounts`、ライフサイクルコマンドは置かない。

#### 2. インストールスクリプト — `src/openpencil/install.sh`

次のステップを順に実行する。失敗したら、問題を示すメッセージを`err()`で出し、0以外で終了する。

1. `VERSION`（既定値`0.8.5`）を読み、先頭の`v`を1つ取り除く。値が`latest`か空である場合、または`[0-9]+\.[0-9]+\.[0-9]+([-.][0-9A-Za-z.]+)?`の形でない場合は、upstreamがprereleaseしか出しておらず正確な版が必要なことを伝えるエラーで終了する。
2. スクリプトがrootで動いていること（ほかのFeatureと同じメッセージのブロック）と、`curl`があることを確認する。
3. `uname -m`を対応付ける: `x86_64` → `x86_64`、`aarch64|arm64` → `aarch64`。それ以外はエラー。
4. glibcを確認する。`getconf GNU_LIBC_VERSION`を読む（期待する形は`glibc X.Y`）。コマンドが失敗した場合、出力が`glibc`で始まらない場合（musl/Alpine）、または`X.Y`が2.39より古い場合（`sort -V`で比較）は、"OpenPencil <ver> requires glibc 2.39 or later (found: …). Use a base image such as Ubuntu 24.04 or Debian 13."を出して終了する。これはダウンロードの前に行う。
5. ランタイムライブラリ。`apt-get`があれば、`apt-get update`と`apt-get install -y --no-install-recommends libfontconfig1 libfreetype6 zlib1g libstdc++6 ca-certificates`を実行し、続けて`rm -rf /var/lib/apt/lists/*`を実行する。`apt-get`が無ければインストールを飛ばし、足りないライブラリの検出はステップ9に任せる。
6. 名前の衝突の確認。`/usr/local/bin/op`があり、`/usr/local/share/openpencil/op`へのシンボリックリンクでなければ、別の`op`（例: 1Password CLI）がインストールされていることを伝えるエラーで終了する。上書きはしない。
7. `https://github.com/ZSeven-W/openpencil/releases/download/v${VERSION}/`から、`tmp_dir="$(mktemp -d)"`（`trap 'rm -rf "${tmp_dir}"' EXIT`）に次をダウンロードする。
   `op-cli-linux-${arch}.tar.gz`、`openpencil-desktop-linux-${arch}.tar.gz`、`SHA256SUMS.txt`。
   各アーカイブについて、`grep -E "^[[:xdigit:]]{64}[[:space:]]+\\*?${asset//./\\.}$"`で行を取り出す。無ければ"Checksum not found for <asset>"を出して終了し、あれば`(cd "${tmp_dir}" && sha256sum -c -)`にパイプで渡す。両方の確認が通るまで、どのアーカイブも展開しない。
8. インストール。両方のアーカイブを`${tmp_dir}/extract`に展開する。別の版で再ビルドしたときに古いファイルが残らないように、`/usr/local/share/openpencil/`を丸ごと置き換える（`rm -rf`、続けて`mkdir -p`）。`op`と`openpencil-desktop`を`install -m 0755`でそこにインストールし、OFLの表記を残すために`font-notices/`をそのままそこにコピーし、`ln -sfn /usr/local/share/openpencil/op /usr/local/bin/op`を実行する。期待するファイルのどちらかがアーカイブに無ければ、エラーで終了する。
9. ビルド時の自己確認:
   - `ldd /usr/local/share/openpencil/openpencil-desktop`と`ldd …/op`に`not found`の行が含まれてはならない。含まれる場合は、足りないライブラリを列挙して終了する。
   - `/usr/local/bin/op --version`を実行し、`Installed: <output>`を出力する。出力には`${VERSION}`が含まれなければならない。含まれなければ、版の不一致のエラーで終了する。
10. `echo "Done!"`.

インストール後の配置:
```
/usr/local/bin/op -> /usr/local/share/openpencil/op
/usr/local/share/openpencil/op
/usr/local/share/openpencil/openpencil-desktop
/usr/local/share/openpencil/font-notices/{NOTICE.txt,OFL-*.txt}
ENV OPENPENCIL_DESKTOP_BIN=/usr/local/share/openpencil/openpencil-desktop
```

#### 3. NOTES — `src/openpencil/NOTES.md`

短いセクションで構成する。生成されるREADMEに取り込まれる。
- **Which OpenPencil**: これはZSeven-W/openpencil（https://github.com/ZSeven-W/openpencil）である。openpencil.dev（Danila Poyarkov）でも、Homebrew coreの`openpencil` caskでもない。これらは同じ名前の別のプロジェクトである。
- **Requirements**: glibc 2.39以降（例: Ubuntu 24.04、Debian 13）、x86_64またはaarch64。Debian 12ベースのイメージ（例: `node:22-bookworm`）は、ビルド時に分かりやすいメッセージを出して失敗する。
- **Version**: upstreamがprereleaseしか公開しないため、0.8.5に固定する。`latest`は受け付けない。各アーカイブはReleaseの`SHA256SUMS.txt`と照合する。
- **Headless use**: `op start --headless --file design.op`、続けて`op status`、`op tools`、`op <tool> key=value`、`op stop`。`OPENPENCIL_DESKTOP_BIN`は設定済み。
- **Conflicts**: 別の`/usr/local/bin/op`（例: 1Password CLI）があると、インストールは失敗する。
- **Licenses**: `openpencil-desktop`に同梱されたフォントの表記は、`/usr/local/share/openpencil/font-notices/`に残す。

#### 4. テスト — `test/openpencil/`

`scenarios.json`:
```json
{
  "openpencil-test": {
    "image": "mcr.microsoft.com/devcontainers/base:ubuntu",
    "remoteUser": "vscode",
    "features": { "openpencil": {} }
  }
}
```
`openpencil-test.sh`（`source dev-container-features-test-lib`、続けて`check`の呼び出し、続けて`reportResults`）:
- `op`がPATHにあり、`op --version`に`0.8.5`が含まれる。
- `OPENPENCIL_DESKTOP_BIN`が`/usr/local/share/openpencil/openpencil-desktop`に設定され、そのファイルが実行可能である。
- どちらのバイナリでも、`ldd`が`not found`を示さない。
- `font-notices/NOTICE.txt`が存在する。
- ヘッドレスの往復。`vscode`ユーザーで、`mktemp -d`のディレクトリの中で、使われていない固定のポート（例: 7391）を使う。
  1. `op start --headless --file "$dir/t.op" --port 7391`が成功する。
  2. `op status`が、到達できると報告する。
  3. `op tools`が、少なくとも1つのtoolを列挙する。
  4. `op stop`が成功する。
  スクリプトは`trap`の中でサーバーを止め、確認が失敗してもサーバーが動いたまま残らないようにする。各ステップを1回の`check`の呼び出しにする。

glibcが古すぎる場合の失敗を扱うシナリオは無い。テストライブラリに、失敗を期待するシナリオの仕組みが無く、ガードも単純なためである。実装者が、このdev container（glibc 2.36）でガードを手作業で確認する。使い捨てのシェルで`VERSION=0.8.5`を付けて`install.sh`をrootで実行し、ステップ4の終了メッセージが出ることを確かめ、出力を記録する。

#### 5. エラー処理のまとめ

| 条件 | 結果 |
|-----------|--------|
| `version`が`latest`、空、または形式の誤り | ダウンロードの前にビルドが失敗する。メッセージは、正確な版が必要なことを説明する。 |
| rootでない、または`curl`が無い | ビルドが失敗する（ほかのFeatureと同じメッセージ）。 |
| 対応していないアーキテクチャ | `uname -m`の値を挙げてビルドが失敗する。 |
| glibcが2.39未満、またはglibc以外 | ダウンロードの前に、見つかった版を挙げてビルドが失敗する。 |
| 別の`/usr/local/bin/op`がある | ビルドが失敗する。何も上書きしない。 |
| ダウンロードが404（版の誤り） | `curl -f`がビルドを失敗させる。 |
| チェックサムの行が無い、または不一致 | ビルドが失敗する。何も展開しない。 |
| 共有ライブラリの不足 | `not found`の行を列挙してビルドが失敗する。 |
| `op --version`が一致しない | ビルドが失敗する。 |

#### 6. 納品

- ファイル: `src/openpencil/devcontainer-feature.json`、`src/openpencil/install.sh`（実行可能）、`src/openpencil/NOTES.md`、`test/openpencil/scenarios.json`、`test/openpencil/openpencil-test.sh`。
- リポジトリの`git-spice-workflow` Skillを通して、1つのブランチと、`main`への1つのPRにする。Conventional Commitのtypeは`feat(openpencil)`。
- PRの前の検証: 両方のスクリプトの`bash -n`と`shellcheck`（使える場合）、JSONファイルの`jq .`、上に書いたglibcのガードの手作業での確認、4つのアセットの手作業でのダウンロードと`sha256sum -c`。シナリオテストはCIで動く（`test-scenarios`のmatrixの項目`openpencil`）。CIの結果が、ヘッドレスの往復の受け入れの証拠になる。

### Acceptance criteria

1. `src/openpencil/`に、`devcontainer-feature.json`（id `openpencil`、version `1.0.0`、`version`オプションの既定値`0.8.5`、`containerEnv.OPENPENCIL_DESKTOP_BIN`）、実行可能な`install.sh`、`NOTES.md`がある。コミットされた`README.md`は無い。
2. `install.sh`は`github.com/ZSeven-W/openpencil/releases/download/v<version>/`からだけダウンロードし、どちらのアーカイブも展開する前に、両方をそのReleaseの`SHA256SUMS.txt`と`sha256sum -c`で照合する。
3. `version`が`latest`（または空か形式の誤り）なら、分かりやすいメッセージを出してビルドが失敗する。既定値では0.8.5をインストールする。
4. glibcが2.39未満なら、ダウンロードの前に、設計のステップ4のメッセージを出してビルドが失敗する。これは、このdev containerでの手作業の実行で示す。
5. `mcr.microsoft.com/devcontainers/base:ubuntu`で、`openpencil-test`のシナリオがCIで通る。`op --version`が0.8.5を示し、`OPENPENCIL_DESKTOP_BIN`が実行可能な`openpencil-desktop`を指し、足りない共有ライブラリが無く、`op start --headless` → `op status` → `op tools` → `op stop`がすべて成功する。
6. OpenPencilのものではない既存の`/usr/local/bin/op`を上書きすることはない。
7. `NOTES.md`が、作者としてZSeven-Wの名前を挙げ、openpencil.devとHomebrew coreのcaskについて注意し、glibc 2.39の要件と固定した版を書いている。
8. CIの`all-tests`のチェックが通り、ほかのFeatureのファイルが変わらない。

### Decisions taken autonomously（仮定）

- チェックサムの出どころはReleaseの`SHA256SUMS.txt`とする（Approach A）。依頼は、出どころを指定せずにSHA256の確認を求めている。Approach Aはリポジトリの形に合う。
- `version`オプションは、無くすのではなく、既定値を固定して残し、`latest`を拒否する。版を固定しつつ、ほかのFeatureとの違いが最も小さい。
- 依頼が両方のバイナリを求めているので、`openpencil-desktop`を省くオプションは設けない。
- ランタイムライブラリは、`apt-get`があるときにaptでインストールする。aptの無いベースでは`ldd`の確認に頼る。
- インストール先は`/usr/local/share/openpencil/`とし、`/usr/local/bin/op`のシンボリックリンクと、デスクトップのパスのための`containerEnv`を置く。
- 既存の`op`のガードは、ほかのバイナリを上書きせず、ビルドを失敗させる。

### Autonomous approval basis

依頼は、元のリポジトリ、2つの成果物、版、チェックサムの要件、対象のリポジトリを指定している。upstreamの事実（アセットの名前、`SHA256SUMS.txt`の形式、glibc 2.39、`op`が`openpencil-desktop`を探す方法）は、2026-11-20に、公開中のv0.8.5のReleaseとソースで確認した。残りの構成は、リポジトリのFeatureの慣習で定まる。依頼と文脈で定まらず、人間の好みを聞く必要のある決定は残っていない。上の項目は、レビュアーが覆せる仮定として記録する。

### Unresolved questions

作業を妨げるものは無い。1つはレビューに開いているが、進めるのに人間の答えは要らない。
- upstreamによるReleaseのアセットの差し替えを検出するために、期待するSHA256の値4つも`install.sh`に固定するべきか（Approach B）。今の答えは「しない」（Approach A）。後からBを採用しても、Featureのインターフェースは変わらない。

