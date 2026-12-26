# workflowのactionがタグで固定されていて古い（checkout v3など）
- **Status:** Open
- **Priority:** Medium
- **Category:** Dependency
- **Area:** `.github/workflows/test.yaml`・`.github/workflows/validate.yml`・`.github/workflows/release.yaml`・`.github/workflows/semantic-pull-request.yml`
- **Detected:** 2026-12-26
- **Description:** workflowが使うactionをコミットSHAではなくタグ（`actions/checkout@v3`、`devcontainers/action@v1`、`amannn/action-semantic-pull-request@v5`など）で固定している。`actions/checkout`は`v3`のままで、新しいメジャーバージョンに追従できていない。
- **Impact:** 古いactionは、Node.jsランタイムの非推奨化に伴う警告や動作停止の原因になる。また、タグは付け替えられるため、固定が不変でなく、サプライチェーン上のリスクがある。
- **Proposed Resolution:** 各actionの最新の安定版を確認し、コミットSHAで固定して、末尾のコメントにバージョンを書く。固定したSHAをDependabotなどで自動更新する仕組みも合わせて検討する。
- **Related:** —
