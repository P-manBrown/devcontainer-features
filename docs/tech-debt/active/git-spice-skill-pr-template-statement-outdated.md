# git-spice-workflowスキルが「PRテンプレートは無い」と書いているが、実際には存在する
- **Status:** Open
- **Priority:** Medium
- **Category:** Documentation
- **Area:** `.claude/skills/git-spice-workflow/SKILL.md`（「プルリクエスト作成ルール」）、`.github/pull_request_template.md`
- **Detected:** 2026-12-26
- **Description:** `git-spice-workflow`スキルの「プルリクエスト作成ルール」は「このリポジトリにPRテンプレートは無い」と書き、変更内容・テスト・関連Issue・特記事項の独自構成を指示している。しかし`.github/pull_request_template.md`が実在し、Summary・Changes・Testing・Related Issues・Related Documents・Notesの節を定めている。スキルの記述と実際の状態が食い違っている。
- **Impact:** スキルに従うエージェントがテンプレートを使わずに独自構成でPR本文を書くため、テンプレートが求める節（特にRelated Documentsのplan・spec行）が抜け、PR本文の形式が揃わない。放置すると、スキルとテンプレートのどちらが正かが不明なまま、PRごとに書式がぶれる。
- **Proposed Resolution:** `.github/pull_request_template.md`の内容を確認したうえで、スキルの記述を「テンプレートに沿って書く」内容へ改める。スキルの独自構成のうち、テンプレートと矛盾せず残すべき指示（最終状態の記述、時系列の経緯の禁止など）は残す。
- **Related:** —
