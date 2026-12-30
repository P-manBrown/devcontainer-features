# 各Featureのinstall.shのダウンロード用curlに再試行が無い
- **Status:** Open
- **Priority:** Medium
- **Category:** Bug
- **Area:** `src/*/install.sh`（bmad, bruno-cli, claude-code, claude-mem, codebase-memory-mcp, codex など、curlでダウンロードする各Feature）
- **Detected:** 2026-12-30
- **Description:** 各Featureの`install.sh`は`curl -fsSL`でNode.js・uv・インストーラ・チェックサムなどをダウンロードしているが、`--retry`などの再試行が指定されていない。
- **Impact:** 一時的な通信エラー（接続断・タイムアウト・5xx）が1回起きただけで、Featureのインストールが失敗する。devcontainerのビルドが失敗し、利用者は手動で再ビルドしなければならない。
- **Proposed Resolution:** ダウンロード用のcurlに`--retry`（必要に応じて`--retry-delay`・`--retry-connrefused`・`--retry-all-errors`）を付ける。各Featureで同じ指定を繰り返さないよう、共通の方法（変数や関数）にまとめるかも検討する。
- **Related:** —
