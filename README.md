# aWriter v4.1.0-PC — プロジェクトコーディネーター対応正式配布版（2026-12-14）

内部製品バージョン: 4.1.0。配布識別: PC。配布正本は distribution/。Instructions 1件（9254文字）、コンテキスト 8件。正式Claude配布ZIPと同一内容。既存契約・Shared・過去の開発資料を維持。旧分割ソースからの再ビルドおよび正式番号での実機再試験は未実施。

以下は旧版の参考資料です。現行の導入手順は `distribution/はじめにお読みください.txt` を優先してください。

---


# aWriter

既存記事を、検索意図・Search Console・SERP・根拠・既存価値の保全に基づいて改善する、SIMS Editorial Platformの治療専門製品です。

- Product Version: `4.0.6`
- Platform Compatibility: `SIMS Editorial Platform 1.x`
- Shared Version: `3.5.1`
- Repository Type: `Product`

## 責務

- SBMの日次改善依頼を処理する
- SBMがDoctor Referralから生成したWriter Treatment Requestを処理する
- 公開OK／利用者判断のBefore・Afterを生成する
- Doctor Referralを含む全PUBLIC_OK変更を、対象／Before／After／理由／期待効果のHuman Presentation Standardで表示する
- Winner Query、独自体験、広告・アフィリエイト要素などの保護対象を維持する
- Treatment ResultをSBMへ返す

Writerは診断Caseを管理せず、新記事作成や記事統合を直接実行しません。CreatorまたはMergeが適切な場合は、SBM向けFollow-up Referral候補を返します。

## Platform Contract

標準経路：

- `SIMS_WRITER_TREATMENT_REQUEST_V1`
- `SIMS_WRITER_TREATMENT_RESULT_V1`
- `SIMS_PUBLICATION_RESULT_V1`

既存運用との互換として、`SIMS_FEEDBACK_V2` Contract 2.1／3.0／4.2を継続サポートします。

## Repository境界

Claude配布正本は本Repositoryの `distribution/` です。旧配布資産は archive/v4.0.4 に保存しています。Doctor実装・Doctor診断Runtimeは本Repositoryに含めません。

## Test

```bash
pytest -q tests/platform tests/publication-qa/test_official_regression_suite.py
```
