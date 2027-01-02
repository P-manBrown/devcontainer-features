# lefthook.ymlが無くlefthookも入っておらず、pre-commitのcheckが動かない
- **Status:** Open
- **Priority:** Medium
- **Category:** Infrastructure
- **Area:** `.lefthook/pre-commit/`・`lefthook.yml`（未作成）・`.devcontainer/`
- **Detected:** 2027-01-02
- **Description:** リポジトリには共通ファイルの`.lefthook/pre-commit/`（`check-docs.sh`・`check-links.sh`・`check-plan-completion.sh`・`lib/index.sh`）があるが、これらを呼び出す`lefthook.yml`がリポジトリに無い。コンテナにもlefthookが入っていない（`command -v lefthook`が空）。`.git/hooks`にも`*.sample`以外のhookが無く、`core.hooksPath`も未設定。確認した時点（2027-01-02、`main`とコンテナ）で、この状態は成り立っていた。
- **Impact:** `git commit`でpre-commitのcheck（ドキュメント・リンク・planの完了状態の検証）が一度も動かない。そのため、これらのcheckが検出するはずの不整合が、コミット・PRの時点まで検出されない。`.claude/rules/shared/hooks-authoring.md`と`scripts-authoring.md`は`lefthook.yml`を対象にしているが、実体が無く、ルールと実態がずれている。現状は、計画の作業者が3つのスクリプトを直接実行して代わりに確かめている（flow df-ysr6の計画での方針）。この手作業に頼る運用は、実行し忘れやすい。
- **Proposed Resolution:** `lefthook.yml`を追加して`.lefthook/pre-commit/`の3つのcheckを`pre-commit`に登録する。devcontainerにlefthookを入れ、`lefthook install`でhookを有効にする（コンテナ作成時の`postCreateCommand.sh`で実行する案）。導入後、`git commit`でcheckが動くことを確かめる。
- **Related:** flow df-ysr6（計画のワーカーから2027-01-02にmayorへ届いた知らせ）
