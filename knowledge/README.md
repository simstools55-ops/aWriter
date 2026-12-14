# aWriter v4.1.0-PC — プロジェクトコーディネーター対応正式配布版（2026-12-14）

内部製品バージョン: 4.1.0。配布識別: PC。配布正本は distribution/。Instructions 1件（9254文字）、コンテキスト 8件。正式Claude配布ZIPと同一内容。既存契約・Shared・過去の開発資料を維持。旧分割ソースからの再ビルドおよび正式番号での実機再試験は未実施。

以下は旧版の参考資料です。現行の導入手順は `distribution/はじめにお読みください.txt` を優先してください。

---

# SIMS Article Doctor Clinical Knowledge Base v1.0

`knowledge/` is the declarative source of truth for Doctor's clinical workflow.

## Layer rule

1. Observation records facts and does not evaluate them.
2. Evidence extracts diagnostically meaningful facts.
3. Vital Signs express health on a 0–100 scale.
4. Findings describe phenomena and carry severity.
5. Differential Diagnosis lists competing hypotheses.
6. Final Diagnosis selects the supported diagnosis.
7. Treatment Recommendation selects a treatment direction.
8. Referral creates a product-specific referral request.

## Runtime rule

Thresholds, code registries, classifications, and allowed transitions belong here.
Runtime code must load and validate this knowledge instead of duplicating it.

## Sprint3.1 boundary

This release implements registries and the loading/validation foundation.
It does not calculate SEO scores, create findings, or produce diagnoses yet.
