# release.yamlにconcurrencyが無く重複の文書PRが出うる点と、GitHub Appのtokenの権限を絞っていない点
- **Status:** Open
- **Priority:** Medium
- **Category:** Infrastructure
- **Area:** `.github/workflows/release.yaml`、リリース用GitHub Appのtoken
- **Detected:** 2026-12-26
- **Description:** `release.yaml`に`concurrency`が設定されていない。リリースが同時に複数走ると、それぞれが`automated-documentation-update-$GITHUB_RUN_ID`ブランチを作り、同じ内容の文書更新PRが重複して出うる。また、リリース用GitHub Appのtokenは、使う操作（コミットのpush、PRの作成など）に必要な権限だけに絞られていない。
- **Impact:** 重複した文書PRが出ると、マージ時にコンフリクトが起きたり、レビューの手間が増えたりする。tokenの権限が広いままだと、ワークフローの不具合や侵害が起きたときに、リポジトリへの影響範囲が必要以上に大きくなる。
- **Proposed Resolution:** `release.yaml`に`concurrency`（`group`を固定し、`cancel-in-progress: false`でリリースを直列化する）を追加する。GitHub Appのtokenは、発行時に`permission-*`入力で必要な権限だけを指定し、Appのインストール権限も最小限に見直す。
- **Related:** —
