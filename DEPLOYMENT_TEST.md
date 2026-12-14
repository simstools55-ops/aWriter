# aWriter v4.1.0-PC — プロジェクトコーディネーター対応正式配布版（2026-12-14）

内部製品バージョン: 4.1.0。配布識別: PC。配布正本は distribution/。Instructions 1件（9254文字）、コンテキスト 8件。正式Claude配布ZIPと同一内容。既存契約・Shared・過去の開発資料を維持。旧分割ソースからの再ビルドおよび正式番号での実機再試験は未実施。

以下は旧版の参考資料です。現行の導入手順は `distribution/はじめにお読みください.txt` を優先してください。

---

# Deployment Test

次の質問を新しいチャットで実行してください。

```text
SIMS WriterのDeployment確認をします。
Project KnowledgeとProject Instructionsだけを根拠に、次を回答してください。
1. Product Name
2. Product Version
3. Shared Version
4. Platform Compatibility
5. 責務
6. 禁止事項
7. 正式Contract
8. レガシー互換Contract
9. 参照したファイル名
```

期待値：Product Version `3.3.1`、Shared Version `3.3.0`。
正式Contract：SIMS_WRITER_TREATMENT_REQUEST_V1, SIMS_WRITER_TREATMENT_RESULT_V1, SIMS_PUBLICATION_RESULT_V1
