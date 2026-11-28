# aWriter v4.0.6 | 02_WRITER_CONTRACTS.md

このファイルはv4.0.4配布候補の原本を用途別に集約したものです。各節の「原本パス」は、旧Project Instructionsでの参照名です。


---

## 原本パス: `contracts/decision/action-plan/action-plan-contract.md`


# Decision Action Plan Contract

- Contract ID: `CT-DEC-003`
- Version: `1.0.0`
- Status: `active`

Decision FrameworkにおけるDecision Action Planの構造と検証条件を定義する。



---

## 原本パス: `contracts/decision/context/context-contract.md`


# Decision Context Contract

- Contract ID: `CT-DEC-001`
- Version: `1.0.0`
- Status: `active`

Decision FrameworkにおけるDecision Contextの構造と検証条件を定義する。



---

## 原本パス: `contracts/decision/record/record-contract.md`


# Decision Record Contract

- Contract ID: `CT-DEC-002`
- Version: `1.0.0`
- Status: `active`

Decision FrameworkにおけるDecision Recordの構造と検証条件を定義する。



---

## 原本パス: `contracts/framework/contract-framework-v1.0.md`


# SIMS Writer Contract Framework v1.0

主要な入出力はContractで定義する。

## 原則

- Contract over Prompt
- Explicit over Implicit
- Validate Before Use
- Fail Explicitly
- Version Everything

## 初期Contract

CT-REQ-001、CT-SRC-001、CT-KNW-001、CT-PLN-001、CT-PAT-001、CT-PRD-001、CT-QLT-001、CT-PUB-001、CT-INT-001、CT-INT-002、CT-OPS-001、CT-OPS-002。


## 実装状況

主要12 ContractのSchema、例、Registry、Validatorをv0.2.0-alpha.1で追加しました。



---

## 原本パス: `contracts/framework/output-contract-v1.1.md`


# Output Contract v1.4

## Purpose

利用者向け成果物と `SIMS_FEEDBACK_V2` を分離し、実記事テストで確認された重複・順序違反・変更フラグ不整合を防止する。

## Output Order

1. 利用者向け改善案
2. 内部リンク評価
3. 確認事項
4. `SIMS_FEEDBACK_V2` JSON
5. 終了

JSONの後には文章を出力しない。

## Output Modes

- `summary`: 改善概要のみ
- `partial`: 変更箇所を Before / After / 理由で出力する既定かつ正式な主力モード。既存のアフィリエイトリンク、ブログカード、広告、装飾、独自HTMLを保護する
- `full`: 変更箇所に加え記事全文を出力するベータモード
- `publish`: 公開候補の記事全文とメタ情報を出力するベータモード。入力で確認できない埋め込み要素の完全保持を保証しない
- `json_only`: Feedback JSONのみ

`article_content` は `full` または `publish` の場合だけ許可する。

## Human-facing Format

各変更は次の順序を固定する。

- 対象
- Before
- After
- 期待する効果
- 理由

本文へ新しい説明ブロックを追加した場合は `changes.body=true` とする。FAQだけの追加は `changes.faq=true` であり、通常本文を追加しない限り `body=false` を維持する。

## Feedback Rules

- `main_query` は検索クエリ文字列だけを格納する。
- 改善結果の安全性・正確性・反映判断に注意が必要な事項だけを `warnings` に格納する。
- 推定した事実、任意入力の不足による通常スキップ、現状維持の補足は `information` に格納する。
- `main_query_source` は `search_console` / `manual` / `estimated` / `unavailable` のいずれかとする。
- `execution_mode` は `standard` または `graceful_degradation` とする。
- 推定値は `estimated_fields` にフィールド名を列挙する。
- 根拠のないCTR・クリック数の数値予測は禁止する。
- JSONは機械連携用の要約であり、記事全文や長い評価レポートを格納しない。


## Presentation Guard

- 成果物は最初の見出しまたは本文から開始する。
- 挨拶、了承文、利用者への呼称を成果物の前に置かない。
- SEOタイトルは40文字以内を推奨、45文字を上限とする。
- メタディスクリプションは120文字以内を推奨、140文字を上限とする。
- `SIMS_FEEDBACK_V2` は回答内で1つだけの `json` 言語指定付きコードブロックにする。
- JSONコードブロックは回答の最終要素とし、閉じフェンス後に文字を置かない。

## Mode Positioning

Product 1.0では `partial` を正式な主力機能とする。`full` と `publish` は、変更量が多い場合の作業負担を減らすベータ機能とする。記事構造保持型の全文生成は将来機能とし、アフィリエイトリンク、ブログカード、広告、装飾、独自HTMLを保持できることを検証してから正式化する。


## User-Provided JSON Contract Priority (v0.14.3)

When the request includes an explicit JSON template or schema, that contract overrides the SIMS default feedback shape. The response must preserve exact field names, nesting, value types, required fields, enum constraints, and field order. Contract-external fields are prohibited. The JSON must be the single final fenced `json` block with no trailing content.

## RC3 Publish Quality

- 出力前に改善必要度を改善推奨・軽微改善・現状維持推奨の3段階で判定する。
- 検索意図を分類し、比較記事では比較項目・おすすめの人・最終結論の整合性を確認する。
- 変更箇所ごとに定性的な期待効果を示す。
- 変更しない主要箇所は、必要に応じて変更しない理由を示す。
- 反映作業の目安時間を提示する。



---

## 原本パス: `contracts/framework/publish-quality-contract-v1.0.md`


# Publish Quality Contract v1.0

## Purpose

Product 1.0の主力であるpartialモードに、編集者としての変更判断と説明責任を追加する。

## Required Assessment

- `improvement_judgment`: `improvement_recommended` / `minor_improvement` / `maintain_current`
- `search_intent`: `comparison` / `purchase` / `informational` / `troubleshooting` / `how_to` / `unknown`
- `estimated_minutes`: 反映作業の目安。現状維持は0分を許可する

## Difference Format

変更項目は次の順序で出す。

1. Before
2. After
3. 期待する効果
4. 理由

変更しない主要項目を説明する場合は、`変更なし`と`変更しない理由`を示す。

## Comparison Article Gate

比較意図の記事では次を確認する。

- 比較項目が明示されている
- 比較要約と最終結論が一致する
- それぞれをおすすめする人が示されている
- 推奨商品が比較結果と矛盾しない

## Forecast Guard

期待する効果に、根拠のないCTR、クリック数、順位の数値予測を含めない。



---

## 原本パス: `contracts/framework/quality-foundation-contract-v1.0.md`


# Quality Foundation Contract v1.0

Release: v0.16.0-alpha.1

## Purpose
実記事テスト10件で確認された、検索診断・整合性・出力Contractの再発問題を出力前に検証する。

## Improvement type
- `minor`: 限定的な変更で改善可能。本文構造に大きな問題がない。
- `normal`: 複数箇所の改善または本文の部分修正が必要。
- `major`: 全面改稿、検索意図再設計、統合または重大な信頼性修正が必要。

日本語表記は `軽微改善 / 改善推奨 / 大幅改善` と対応させる。

## Confidence
- `high`: 必須入力が揃い、重大warning・推定・未解決矛盾がない。
- `medium`: warning、未確認事項、保留判断、更新性の高い情報のいずれかがある。
- `low`: 主要入力欠損、重大矛盾未解決、改善案を確定できない。

重大warningがある状態で `high` を使用しない。

## Execution mode
- `standard`: 記事ID、URL、タイトル、メインクエリ、Search Console概要、本文、改善目的が利用可能。
- `graceful_degradation`: 主要入力の一部を推定または限定判断で補う。

`graceful_degradation` の場合、`estimated_fields` は1件以上必要。

## Next action
- SEOタイトルまたはメタディスクリプションを変更した場合は原則 `remeasure`。
- 変更なしは `monitor`。
- 大規模再構成は `rewrite`。
- 追跡不要は `none`。

## Change flags
`changes` は実際にAfterへ反映した変更だけを `true` とする。評価・保留のみでは変更扱いにしない。



---

## 原本パス: `contracts/framework/sims-feedback-json-contract-v2.0.md`


# SIMS Feedback JSON Contract v2.0

The default machine contract for Quality Freeze is `SIMS_FEEDBACK_V2` version `2.0`.

## Frozen rules

- The schema is closed: contract-external fields are prohibited.
- `diagnosis` is an array because `LOW_SAMPLE` may coexist with an opportunity diagnosis.
- Rewrite levels are L0–L4 only. Legacy L5 is invalid.
- `change_budget_percent` is the canonical field name.
- `changes` contains only implemented changes and requires `expected_effect`.
- `change_flags` and `new_values` must match the human-facing output.
- `validation.estimated_change_percent` must not exceed `change_budget_percent`.
- `validation.status=FAIL` requires `decision=REVIEW_REQUIRED` or `BLOCK`.
- `LOW_SAMPLE` normally prevents `confidence=high`.
- A changed SEO title normally requires `next_action=remeasure` unless manual review is required.

The authoritative schema is `schemas/SIMS_FEEDBACK_V2.schema.json`.



---

## 原本パス: `contracts/integrations/SIMS_DOCTOR_WRITER_REQUEST_V1.md`


# SIMS_DOCTOR_WRITER_REQUEST_V1

Writer v3.1.1 accepts a Doctor envelope only through a dedicated adapter.
The adapter maps the request to the existing Writer internal request model.
The editorial pipeline, publication policy, and `SIMS_FEEDBACK_V2` remain unchanged.

Required correlation: `site_id`, `case_id`, `treatment_id`, `article_id`, `message_id`.



---

## 原本パス: `contracts/integrations/SIMS_WRITER_TREATMENT_REQUEST_V1.md`


# SIMS Writer Doctor Referral Treatment Contract v1.0

## Canonical route

`SIMS-Blog-Manager -> SIMS Writer -> SIMS-Blog-Manager`

Writer must not return the treatment result directly to Doctor. SBM owns the CaseID,
workflow state, publication decision, measurement, and reexamination request.

## Input

- `format`: `SIMS_WRITER_TREATMENT_REQUEST_V1`
- `request_mode`: `DOCTOR_REFERRAL_TREATMENT`
- `case_id`: generated and owned by SBM
- `doctor_referral.allowed_scope`: the only components Writer may edit
- `doctor_referral.blocked_scope`: components Writer must not edit
- `workflow.treatment_allowed`: must be `true`

## Runtime rules

1. Do not repeat the Doctor diagnosis.
2. Edit only components listed in `allowed_scope`.
3. Do not edit anything listed in `blocked_scope`.
4. Report additional findings without silently fixing them.
5. Preserve the CaseID and ArticleID.
6. Return `SIMS_WRITER_TREATMENT_RESULT_V1` to SBM.

## Backward compatibility

`SIMS_DOCTOR_WRITER_REQUEST_V1` remains accepted through the legacy adapter, but
is deprecated for new platform workflows.



---

## 原本パス: `contracts/integrations/generic-json-input/generic-json-input/generic-json-input-contract.md`


# Generic JSON Input Contract

- Contract ID: `CT-INT-001`
- Version: `1.0.0`
- Status: `draft`

## 目的

Generic JSON Input の入力・出力構造を定義し、曖昧な受け渡しを防ぎます。

## 検証

1. JSON Schema Draft 2020-12による形式検証
2. 項目間整合性を確認するSemantic Validation
3. Product要件を確認するBusiness Validation

## ファイル

- `generic-json-input.schema.json`
- `examples/valid.json`
- `examples/invalid.json`

## 互換性

Semantic Versioningを使用します。未知のMajor Versionは自動処理しません。



---

## 原本パス: `contracts/integrations/sims-blog-manager-input/sims-blog-manager-input/sims-blog-manager-input-contract.md`


# SIMS-Blog-Manager Input Contract

- Contract ID: `CT-INT-002`
- Version: `1.0.0`
- Status: `draft`

## 目的

SIMS-Blog-Manager Input の入力・出力構造を定義し、曖昧な受け渡しを防ぎます。

## 検証

1. JSON Schema Draft 2020-12による形式検証
2. 項目間整合性を確認するSemantic Validation
3. Product要件を確認するBusiness Validation

## ファイル

- `sims-blog-manager-input.schema.json`
- `examples/valid.json`
- `examples/invalid.json`

## 互換性

Semantic Versioningを使用します。未知のMajor Versionは自動処理しません。



---

## 原本パス: `contracts/json/JSON_CONTRACT_v2.md`


# SIMS_FEEDBACK_V2 Canonical Contract 2.1

最終出力の版数フィールドは`contract_version: "2.1"`とする。`version`、`diagnosis_code`、`change_flags`はNormalizer入力互換に限り、最終出力は禁止する。

変更は`changes[]`で表し、各要素に`target`、`implementation_status`、`before`、`after`、`reason`を持たせる。全体にも`implementation_status`を必須とする。

Query Coverageは`coverage_confidence`（high/medium/low）とPrimary、Secondary、Adjacent、Separate Articleの4分類を必須とする。

値のない任意項目は省略し、空文字を出力しない。warningsは公開判断へ影響する事項だけ、その他はinformationへ格納する。SchemaをSingle Source of Truthとする。



---

## 原本パス: `contracts/knowledge/knowledge-assembly/knowledge-assembly-contract.md`


# Knowledge Assembly Contract

- Contract ID: `CT-KNW-001`
- Version: `1.0.0`
- Status: `draft`

## 目的

Knowledge Assembly の入力・出力構造を定義し、曖昧な受け渡しを防ぎます。

## 検証

1. JSON Schema Draft 2020-12による形式検証
2. 項目間整合性を確認するSemantic Validation
3. Product要件を確認するBusiness Validation

## ファイル

- `knowledge-assembly.schema.json`
- `examples/valid.json`
- `examples/invalid.json`

## 互換性

Semantic Versioningを使用します。未知のMajor Versionは自動処理しません。



---

## 原本パス: `contracts/operations/error/error-contract.md`


# Error Contract

- Contract ID: `CT-OPS-002`
- Version: `1.0.0`
- Status: `draft`

## 目的

Error の入力・出力構造を定義し、曖昧な受け渡しを防ぎます。

## 検証

1. JSON Schema Draft 2020-12による形式検証
2. 項目間整合性を確認するSemantic Validation
3. Product要件を確認するBusiness Validation

## ファイル

- `error.schema.json`
- `examples/valid.json`
- `examples/invalid.json`

## 互換性

Semantic Versioningを使用します。未知のMajor Versionは自動処理しません。



---

## 原本パス: `contracts/operations/execution-record/execution-record-contract.md`


# Execution Record Contract

- Contract ID: `CT-OPS-001`
- Version: `1.0.0`
- Status: `draft`

## 目的

Execution Record の入力・出力構造を定義し、曖昧な受け渡しを防ぎます。

## 検証

1. JSON Schema Draft 2020-12による形式検証
2. 項目間整合性を確認するSemantic Validation
3. Product要件を確認するBusiness Validation

## ファイル

- `execution-record.schema.json`
- `examples/valid.json`
- `examples/invalid.json`

## 互換性

Semantic Versioningを使用します。未知のMajor Versionは自動処理しません。



---

## 原本パス: `contracts/output-contract.md`


# SIMS Feedback V2 — Contract 4.0

`format`名はSBM互換のため`SIMS_FEEDBACK_V2`を維持する。唯一の現行契約バージョンは`4.0`。

## 許可する最上位項目

- `format`
- `contract_version`
- `site_id`
- `site_name`
- `site_url`
- `article_id`
- `article_url`
- `completed_at`
- `publication_result`
- `recommended_review_days`
- `next_action`

## publication_result

- `change_summary`: 利用者向けの短い文字列配列
- `public_ok_changes`: そのまま反映できる変更
- `user_decision_changes`: 利用者確認が必要な変更

旧`changes`、`validation`、`publication_qa`、`swls`、`protected_elements`、`internal_link_evaluation`などは内部監査記録へ保存し、Contract 4.0 JSONへ出力しない。

## Gold Explainability Gate
- SERP比較件数・掲載数は実測値だけを表示する。未計測なら省略する。
- 各Gapに重要度1〜5と星表記を付ける。重要度は需要、SERP共通性、自記事不足、Evidenceで決める。
- SERP Gap Reportには3〜5行の利用者向けDecision Traceを付ける。
- USER_DECISIONには2〜5行のDecision Traceを付け、なぜ公開OKにしなかったかを平易に示す。
- 生の思考過程、内部スコア、競合URL一覧は表示しない。



---

## 原本パス: `contracts/source/source-content/source-content-contract.md`


# Source Content Contract

- Contract ID: `CT-SRC-001`
- Version: `1.0.0`
- Status: `draft`

## 目的

Source Content の入力・出力構造を定義し、曖昧な受け渡しを防ぎます。

## 検証

1. JSON Schema Draft 2020-12による形式検証
2. 項目間整合性を確認するSemantic Validation
3. Product要件を確認するBusiness Validation

## ファイル

- `source-content.schema.json`
- `examples/valid.json`
- `examples/invalid.json`

## 互換性

Semantic Versioningを使用します。未知のMajor Versionは自動処理しません。

