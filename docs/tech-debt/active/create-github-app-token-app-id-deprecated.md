# create-github-app-tokenのapp-id入力が非推奨で、client-idへの切り替えが要る
- **Status:** Open
- **Priority:** Low
- **Category:** Dependency
- **Area:** `.github/workflows/release.yaml`（`actions/create-github-app-token`のステップ）
- **Detected:** 2026-12-26
- **Description:** `actions/create-github-app-token`のv3.3.0（`64ab729a6294000f5aa4a4bc0b73d1f32bc45510`）は、入力`app-id`に`deprecationMessage: "Use 'client-id' instead."`を付けて非推奨にしている。`release-workflow-app-token`のplanは、要件で`app-id: ${{ vars.DOCS_APP_ID }}`と指定されていたため、`app-id`のまま使い、`client-id`への切り替えを範囲外とした。
- **Impact:** 動作には影響しないが、ワークフローの実行時に非推奨の警告が出るおそれがある。今後のメジャーバージョンで`app-id`が削除されると、`deploy`ジョブがApp tokenを作れずに失敗する。
- **Proposed Resolution:** App tokenのステップの`app-id`を`client-id`に替える。値には、GitHub Appの設定画面にあるClient IDを入れる。その値を入れたリポジトリ変数（現在の`DOCS_APP_ID`に代わるもの）を用意し、`release.yaml`と、このステップを検証する仕組みがあればそれも合わせて直す。
- **Related:** `docs/design/plans/active/release-workflow-app-token.md`（リスクR-2）
