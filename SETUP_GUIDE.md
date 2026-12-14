# aWriter v4.1.0-PC — プロジェクトコーディネーター対応正式配布版（2026-12-14）

内部製品バージョン: 4.1.0。配布識別: PC。配布正本は distribution/。Instructions 1件（9254文字）、コンテキスト 8件。正式Claude配布ZIPと同一内容。既存契約・Shared・過去の開発資料を維持。旧分割ソースからの再ビルドおよび正式番号での実機再試験は未実施。

以下は旧版の参考資料です。現行の導入手順は `distribution/はじめにお読みください.txt` を優先してください。

---

> v4.0.0: Manager正規依頼受付ゲートを追加。Claude Project Instructionsの更新が必須。詳細: docs/SIMS_WRITER_REQUEST_GATE_V4.md

# Claude Project更新手順

Version: 0.15.3-alpha.1

1. ClaudeでSIMS WriterのProjectを開きます。
2. 現在登録されている旧`CLAUDE_PROJECT_INSTRUCTIONS.md`の内容を削除します。
3. 本パッケージの`CLAUDE_PROJECT_INSTRUCTIONS.md`をProject Instructionsへ全文貼り付けます。
4. 旧Knowledge Packを削除します。
5. `knowledge/SIMS_WRITER_KNOWLEDGE_PACK.md`をProject Knowledgeへアップロードします。
6. 旧版と新版が同時に参照されていないことを確認します。
7. `partial`モードで実記事再テストを行います。
