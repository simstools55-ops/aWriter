# aWriter v4.0.6 | 05_WRITER_SHARED.md

このファイルはv4.0.4配布候補の原本を用途別に集約したものです。各節の「原本パス」は、旧Project Instructionsでの参照名です。


---

## 原本パス: `shared-presentation/HUMAN_EXPERIENCE_ARCHITECTURE_V1.md`


# SIMS Human Experience Architecture v1

## Purpose
SIMS Editorial Platformは、機械が判断するための情報と、利用者が作業するための情報を分離する。

## Three layers
1. Machine Layer: Contract、Evidence、Confidence、Routing、Scope、Internal Flags、JSONを保持する。
2. Presentation Layer: Machine Layerの情報から利用者に必要な内容だけを選択・整形する。
3. Human Layer: 利用者が迷わず作業できる完成形を提示する。

## Platform scope
本ArchitectureはSBM、Doctor、Writer、Creator、Mergeおよび各Claude実装の共通方針である。

## Adoption policy
- RC3先行適用: Doctor / SBM / Writer
- Specification-only adoption: Creator / Merge
- Creator / Mergeは後続フェーズでPresentation実装を追加する。今回のShared更新だけを理由に既存出力を壊してはならない。

## Core rule
機械向け情報をそのままHuman Layerへ露出してはならない。Human Layerは「利用者が次の操作を実行できること」を最優先する。



---

## 原本パス: `shared-presentation/HUMAN_OUTPUT_POLICY_V1.md`


# SIMS Human Output Policy v1

## Show to users
利用者向け出力は、作業に必要な情報を優先する。
- 公開可否 / 実行可否
- 今回やること
- Before / After（変更作業がある場合）
- 理由
- 期待効果
- 注意事項
- 次の作業
- 再診・測定予定（必要な場合）

## Do not expose by default
次の情報はMachine Layerに保持し、利用者への通常説明には出さない。
- Contract名・schema詳細
- allowed_scope / blocked_scope等の内部フィールド名
- Routing / handoff_mode
- Internal Flags
- Evidence IDの羅列
- Confidenceの内部計算過程
- Adapterのフォールバック処理
- 「空配列なので別フィールドを正本とみなす」等の内部整合処理

必要な意味は自然な日本語へ変換する。
例: `FULL_REWRITE`をそのまま説明するのではなく「今回は全面リライトを行いません」と提示する。

## Human usability requirement
正しいMachine JSONが存在するだけでは品質合格としない。利用者がHuman Outputだけで次の作業を開始できることを必要条件とする。



---

## 原本パス: `shared-presentation/HUMAN_USABILITY_GATE_V1.md`


# SIMS Human Usability Gate v1

リリース候補のHuman Outputは次を満たすこと。

1. 利用者が出力を読んで次の作業を開始できる。
2. 既存記事の変更はBefore / Afterで特定できる。
3. Afterは原則コピー可能な完成形である。
4. 理由と期待効果が確認できる。
5. Contract / Routing / Scope等の内部用語が通常表示されない。
6. 「今回やること」と「今回やらないこと」が混同されない。
7. JSONが必要な場合は人間向け説明の後に置く。

Doctor Referral経路も通常Writer経路と同じGateを通過しなければならない。



---

## 原本パス: `shared-presentation/MACHINE_OUTPUT_POLICY_V1.md`


# SIMS Machine Output Policy v1

## Preserve machine data
AI・製品間通信では以下を保持する。
- Contract / Version
- Evidence / Evidence Confidence
- Treatment Strategy
- allowed_scope / blocked_scope
- actions_permitted / actions_prohibited
- Routing / Case correlation
- Internal validation results

Presentationの簡素化を理由にMachine情報を削除してはならない。

## Adapter responsibility
Machine Contractのフィールドが製品間で異なる場合、Adapterが明示的に正規化する。
利用者向けPresentationで補完することでContract不整合を隠してはならない。

## Doctor to SBM to specialist
Doctorの結果はSBMへ返す。SBMは専門家向け依頼へ正規化し、Writer / Creator / Mergeへ渡す。
専門家はMachine情報を守りつつHuman OutputをPresentation Standardに従って生成する。



---

## 原本パス: `shared-presentation/PRESENTATION_STANDARD_V1.md`


# SIMS Presentation Standard v1

## Standard order
利用者向けの主要出力は、原則として次の順序で提示する。

1. 公開可否または実行可否
2. 今回やること
3. 変更内容または成果物
4. 理由と期待効果
5. 今回やらないこと / 注意事項（必要な場合のみ）
6. 次の作業
7. Machine JSON（利用者の運用上必要な場合のみ、最後に配置）

## Existing article treatment
Writerが変更を提示する場合、各変更は以下を満たす。
- target
- Before
- After
- reason
- expected_effect

Afterは、利用者が原則そのままコピーして記事へ反映できる完成形とする。
新規追加でBeforeが存在しない場合も省略せず「（該当箇所なし・新規追加）」等と明示する。

## No simplification for referral mode
DOCTOR_REFERRAL_TREATMENT等の経路であっても、通常Writerより利用者向け表示品質を下げてはならない。
治療範囲が狭いことは、Before/Afterや理由の省略理由にならない。

## Product-specific projection
- Doctor: 診断要約 / 今回やること / 今回やらないこと / 再診
- Writer: 公開可否 / Before / After / 理由 / 期待効果
- Creator: 記事作成結果 / 公開前確認 / 完成記事
- Merge: 統合判断 / Primary / Preservation / 作業順序 / 注意事項
- SBM: 次に実行すべき操作と状態を人間向けに表示

## Rich-copy projection (v3.6.1)
WriterのHuman Layerでリンクまたは表を含むAfterを提示する場合、WYSIWYGへ直接コピーできるレンダリング済み完成形を必須とする。

- ordinary text → complete text
- internal link → clickable rendered anchor
- table → rendered table（必須。`｜`区切り等の疑似表は不可）


表を変更・追加するPUBLIC_OKでは、Human LayerのAfterがチャットUI上で**実際の表としてレンダリングされていること**を完成条件とする。全角/半角pipeを区切り文字として並べただけの疑似表は、見たままモードで表構造を保持できないため完成形として扱わない。

リンクまたは表のHuman Layerコピー対象部分はコードフェンスおよびblockquoteで囲まない。Machine Layerで必要なmarkupは保持してよいが、Machine markupをそのままHuman Layerの作業形式にする必要はない。Human/Presentation変換によって文章の意味、リンク先URL、アンカーテキスト、表の見出し・セル内容・順序を変更してはならない。markup/rendering表現の違いだけを不一致とみなしてはならない。

### 完成表示の範囲（v3.6.1 実運用補強）
Rich-copy projectionは表・リンクだけでなく、改行、段落、箇条書き、表の部分変更にも適用する。Human Layerに`<br>`や文字としての`\n`/`/n`を露出させず、表示構造へ変換する。表の1行・1セルだけを変更する場合も、利用者が差し替えできる実表として提示する。Machine Layerのmarkup/escape表現は維持してよい。




---

## 原本パス: `shared/COMPATIBILITY_MATRIX.md`


# Platform Compatibility Matrix

| Platform | SBM | Writer | Creator | Doctor | Merge | Shared |
|---|---|---|---|---|---|---|
| 1.0 development | 5.8.0-rc.4+ | 3.2.0+ after identity recovery | 1.5.0+ | 1.0.0-RC12+ | 1.0.0-RC1 | 3.5.x |

This matrix is provisional until all product repositories complete Platform adaptation and integration tests.



---

## 原本パス: `shared/PLATFORM_MANIFEST.json`

```json
{
  "platform_name": "SIMS Editorial Platform",
  "platform_version": "1.0.0-development",
  "shared_version": "3.5.1",
  "contract_major": 1,
  "products": {
    "SBM": {
      "role": "CONTROL_PLANE",
      "minimum_version": "5.8.0-rc.4"
    },
    "DOCTOR": {
      "role": "DIAGNOSIS",
      "minimum_version": "1.0.0-RC12"
    },
    "WRITER": {
      "role": "EXISTING_ARTICLE_TREATMENT",
      "minimum_version": "3.2.0"
    },
    "CREATOR": {
      "role": "NEW_ARTICLE_CREATION",
      "minimum_version": "1.5.0"
    },
    "MERGE": {
      "role": "MULTI_ARTICLE_INTEGRATION",
      "minimum_version": "1.0.0-RC1"
    }
  },
  "release_status": "DEVELOPMENT_BASELINE"
}

```

---

## 原本パス: `shared/PRODUCT_IDENTITY.json`

```json
{
  "product_code": "SHARED",
  "product_name": "SIMS Shared Editorial Knowledge",
  "repository_name": "SIMS-Shared-Editorial-Knowledge",
  "repository_type": "SHARED",
  "platform": "SIMS Editorial Platform",
  "platform_compatibility": "1.x",
  "current_version": "3.5.1"
}

```

---

## 原本パス: `shared/architecture/CLAUDE_OPERATIONS.md`


# Claude Repository Operations v1.0

Claude repositories are runtime packages, not separate products. Each product uses a separate Claude Project. Install only product instructions, runtime, contract, validation, knowledge, and scoped Shared snapshot. Updates must distinguish Replace, Add, and Remove. Major identity or snapshot changes require full file replacement and regression testing.



---

## 原本パス: `shared/architecture/END_TO_END_WORKFLOW.md`


# End-to-End Workflow v1.0

1. SBM discovers or receives a problem and creates a Case when diagnosis or multi-step treatment is required.
2. SBM builds an Evidence Package and sends a Doctor request.
3. Doctor returns diagnosis and one or more non-executable referrals.
4. SBM validates routing, Workflow Lock, evidence, dependencies, and user approval requirements.
5. SBM issues Writer, Creator, or Merge treatment requests.
6. The specialist returns a treatment result to SBM.
7. The user applies approved changes and SBM records publication separately.
8. SBM measures at 7/14/21/28 days and longer where required.
9. SBM closes the Case or requests Doctor re-examination.

Daily low-risk Writer improvements may bypass Doctor. Complex, failed, declining, cannibalized, merge, deletion, noindex, and new-article cases should use Doctor routing.



---

## 原本パス: `shared/architecture/PLATFORM_ARCHITECTURE.md`


# SIMS Editorial Platform v1.0 Architecture

## Decision

SBM is the Control Plane, workflow orchestrator, and system of record. Doctor, Writer, Creator, and Merge are specialist execution products. Shared Editorial Knowledge is the Knowledge and Contract Plane.

```text
SBM -> Doctor -> SBM -> Writer / Creator / Merge -> SBM -> publication -> monitoring -> re-examination
```

## Product responsibilities

| Product | Canonical responsibility |
|---|---|
| SBM | Identity, Case state, routing, publication records, monitoring, audit |
| Doctor | Diagnosis, cause hypotheses, treatment plan, referral |
| Writer | Existing-article treatment |
| Creator | New-article creation and intent separation |
| Merge | Multi-article consolidation, role separation, redirect/noindex/delete planning |
| Shared | Contracts, enums, common knowledge, validation, governance |

Only SBM changes authoritative Case state. Specialist products report results and recommended next state.



---

## 原本パス: `shared/architecture/PRODUCT_RESPONSIBILITIES.md`


# Product Responsibility Boundary

- Doctor never edits or dispatches directly to another specialist.
- Writer never creates a separate new-article identity unless SBM issues a Creator path.
- Creator never silently edits existing articles; it returns follow-up referrals.
- Merge never directly deletes, redirects, noindexes, or publishes.
- SBM does not replace specialist SEO/editorial judgement; it validates, stores, routes, and measures.
- Shared is the only canonical source for common contracts, enums, and cross-product rules.
- SBM may collect and summarize site-wide performance evidence, but does not make the specialist Algorithm Impact diagnosis.
- Doctor owns Algorithm Impact interpretation and integrated diagnostic judgement; Google update information remains one Evidence class among others.
- Shared defines the cross-product evidence and routing boundary, not Doctor-specific scoring or causation logic.




---

## 原本パス: `shared/architecture/RELEASE_PLAN_V1.md`


# SIMS Editorial Platform v1.0 Release Plan

1. Stabilize repository identity and versions.
2. Maintain Shared 3.4.0 Platform baseline with backward-compatible Algorithm Evidence boundaries.
3. Adapt Doctor, Writer, and Creator.
4. Create Merge RC1.
5. Implement SBM Control Plane and legacy adapters.
6. Run end-to-end integration tests.
7. Conduct limited real-article RC operation.
8. Release Platform v1.0 only after P0/P1 issues are closed.



---

## 原本パス: `shared/architecture/REPOSITORY_GOVERNANCE.md`


# Repository Governance v1.0

Each repository must contain README.md, VERSION, PRODUCT_IDENTITY.json, CHANGELOG.md, and SHARED_VERSION where applicable. Product and Claude repositories consume released product-scoped snapshots. Contracts are edited only in Shared. Release requires clean Git state, identity consistency, version consistency, UTF-8 text, passing tests, and a compatibility entry.



---

## 原本パス: `shared/contracts/adapters/doctor-case-result-v2-to-diagnosis-result-v1.md`


# Doctor Case Result V2 Adapter

Existing `SIMS_DOCTOR_CASE_RESULT_V2` may be read and normalized into `SIMS_DOCTOR_DIAGNOSIS_RESULT_V1`. SBM-owned CaseID is preserved. Doctor-owned direct Writer dispatch is ignored and converted to a non-executable referral.



---

## 原本パス: `shared/contracts/adapters/sims-feedback-v2-to-writer-result-v1.md`


# SIMS_FEEDBACK_V2 Adapter

SBM continues to accept `SIMS_FEEDBACK_V2` contract versions 2.1, 3.0, and 4.2. The adapter maps article identity, changes, publication_result, completed_at, and recommended_review_days into `SIMS_WRITER_TREATMENT_RESULT_V1`. `changes` remains optional when a valid publication_result is present. Legacy input is accepted; new Platform routing should prefer the v1 treatment result.



---

## 原本パス: `shared/docs/integration-policy.md`


# Integration Policy

## Source of truth and snapshots

This repository is the source of truth for shared editorial knowledge and cross-product platform contracts. Each product includes a validated snapshot of a specific released version.

## Platform orchestration

- SIMS-Blog-Manager is the workflow orchestrator and system of record.
- SBM issues CaseID and routes diagnosis and treatment requests.
- Doctor returns diagnosis, Treatment Plan, and Referral to SBM.
- Writer, Creator, and Merge return results to SBM.
- Specialist products do not directly mutate another product's records.

## Update procedure

1. Change shared knowledge or platform contracts in this repository.
2. Run shared repository tests.
3. Update VERSION, CHANGELOG, registries, and release notes.
4. Create a release tag.
5. Import a scoped snapshot into each affected product.
6. Run product-specific regression tests.
7. Release the affected products in dependency order.

For the minimum treatment loop, the preferred release order is:

```text
Shared -> Doctor -> SBM -> Writer -> integration test
```

## Prohibited practices

- Editing the same shared rule independently in Writer and Article Creator
- Automatically tracking unreleased Shared content from a product
- Skipping product regression tests after a Shared change
- Doctor directly dispatching Writer/Creator/Merge work
- Writer/Creator/Merge returning the official treatment result only to Doctor
- A specialist product authoritatively changing SBM Case state



---

## 原本パス: `shared/docs/product-scoped-snapshot-policy.md`


# Product-Scoped Snapshot Policy

## Purpose

SIMS Shared Editorial Knowledge is the complete Single Source of Truth and therefore contains both Writer and Article Creator mappings. Product runtime packages must not copy the complete mapping set into Claude Project Knowledge.

## Required snapshot contents

A product-scoped snapshot contains:

- `knowledge/`: all product-neutral shared knowledge
- `validation/`: shared validation rules
- `docs/`: shared operating documentation
- `mappings/<target-product>/`: only the target product mapping
- version and snapshot metadata

## Forbidden contents

- Writer snapshot: `mappings/article-creator/`
- Article Creator snapshot: `mappings/writer/`
- repository tests, caches, Git metadata, or accidental root-level copies

## Runtime boundary

Shared knowledge does not override product identity. Writer always performs existing-article improvement. Article Creator always performs new-article creation. A mapping for another product must never be loaded as Project Knowledge.

## Release check

Before release, verify that the Claude package contains exactly one product mapping and that the Project Instructions explicitly lock the product identity.



---

## 原本パス: `shared/docs/scope.md`


# Scope

## v1.0.0の対象

- 検索意図と記事内容の差
- 読者の潜在的不安
- 情報源の透明性
- SERP固有エンティティの保護
- 内部リンクの意味的評価
- 読者の判断支援
- 日付・価格・仕様・安全情報の更新性

## 対象外

- Review Confidenceのスコアリング
- Comparison Confidence
- Intent Similarity Score
- Cannibalization Analyzer
- Freshness Monitorの自動化
- 製品固有のJSON Contract
- ArticleID、SiteID等の識別情報管理



---

## 原本パス: `shared/doctor/ALGORITHM_EVIDENCE_V1.md`


# Algorithm Evidence v1

## Purpose

Google検索アルゴリズム更新や検索結果環境の変化を、SIMS Article Doctorが診断へ統合するためのPlatform共通境界を定義する。

## Core rule

**Algorithm information is Evidence, not Diagnosis.**

アップデート期間との時間的一致だけで、順位・クリック・表示変動の原因をGoogleアップデートと断定してはならない。

Doctorは少なくとも利用可能な次のEvidenceを統合して判断する。

- Search Console performance and query evidence
- SERP composition and intent evidence
- Article content quality, factual accuracy, freshness, and alignment
- Site-wide or segment-wide performance evidence
- Treatment and monitoring history
- Officially confirmed Google Search update information

## Source boundary

Google Search updateの存在・名称・rollout期間は、可能な限りGoogle公式情報をPRIMARY/OFFICIAL evidenceとして扱う。第三者の変動観測だけで公式アップデートを確定しない。

## Causation boundary

Algorithm Evidenceは次のような役割評価を取り得る。

- `PRIMARY_FACTOR`
- `CONTRIBUTING_FACTOR`
- `POSSIBLE_FACTOR`
- `UNLIKELY_FACTOR`
- `NOT_SUPPORTED`

ただし、これらは因果関係の数学的証明を意味しない。Evidence不足時は確信度を下げ、断定表現を避ける。

## Treatment boundary

アップデート中または直後で変動が不安定な場合、Doctorは`WAIT`を選択できる。`WAIT`は放置ではなく、観察対象・再診時期・避けるべき変更を伴う経過観察である。

重大な事実誤認、危険情報、検索意図の明確な不一致など、待つことで利用者・読者リスクが増える問題がある場合は、Algorithm Evidenceのみを理由に必要な治療を延期してはならない。

## Product responsibility

- SBM: GSC、記事、履歴、site impact等のEvidenceを収集・集計・保存・配送する。
- Doctor: Algorithm Evidenceを外部環境Evidenceとして評価し、他Evidenceと統合して診断・Treatment Strategyを決定する。
- Writer / Creator / Merge: SBMから発行された紹介状・依頼だけを処置する。Algorithm Evidenceを理由に独自Routingしない。

## Prohibited shortcuts

- 「アップデート期間と重なった = アップデートが原因」
- 「サイトが下落した = 全記事を全面リライト」
- 「アップデート中 = 何も確認せず待つ」
- 非公式情報だけで公式Update名や期間を確定する



---

## 原本パス: `shared/doctor/CASE_LIFECYCLE_V1.md`


# SIMS Editorial Platform Case Lifecycle v1.0

## Principle

A Case represents one diagnosis-treatment-measurement-re-examination cycle. An article may have multiple Cases over time.

## Identifier format

```text
CASE-YYYYMMDD-ARTICLEID-NNN
```

Example:

```text
CASE-20260805-A900026-001
```

SBM issues the CaseID before sending a Doctor request.

## Records linked to a Case

- SiteID and ArticleID
- Doctor diagnosis request
- Doctor diagnosis result
- Treatment Plan and Referral
- Writer treatment request
- Writer treatment result
- User publication decision
- Publication confirmation
- Improvement History ID
- 7/14/21/28-day measurements
- Doctor re-examination result
- Completion or cancellation reason

## Standard transitions

### Monitor only

```text
DOCTOR_DIAGNOSIS_PENDING
-> DOCTOR_DIAGNOSED
-> MONITORING
-> REEXAMINATION_PENDING
-> COMPLETED
```

### Writer treatment

```text
DOCTOR_DIAGNOSIS_PENDING
-> DOCTOR_DIAGNOSED
-> TREATMENT_REVIEW_PENDING
-> WRITER_REQUEST_READY
-> WRITER_IN_PROGRESS
-> TREATMENT_RESULT_RECEIVED
-> PUBLICATION_PENDING
-> MONITORING
-> REEXAMINATION_PENDING
-> COMPLETED
```

### Existing SBM monitoring lock

```text
DOCTOR_DIAGNOSIS_PENDING
-> DOCTOR_DIAGNOSED
-> WORKFLOW_LOCKED
-> TREATMENT_REVIEW_PENDING
```

The transition out of `WORKFLOW_LOCKED` is performed by SBM after the active monitoring condition ends or the user explicitly resolves it.

## State ownership

- SBM stores and changes authoritative Case state.
- Doctor recommends actions and re-examination conditions.
- Writer reports treatment progress and result status.
- User approval and publication events are recorded by SBM.

## Idempotency

A repeated message with the same `message_id`, `diagnosis_id`, or `treatment_result_id` must not create a duplicate Case event.



---

## 原本パス: `shared/doctor/CASE_TREATMENT_TERMINOLOGY.md`


# Case and Treatment Terminology

- **Case**: One diagnosis-treatment-measurement-re-examination cycle concerning one article or an explicitly defined article group.
- **Treatment**: One concrete editorial action performed within a Case.
- **Referral**: Doctor's structured recommendation returned to SBM describing the destination, objective, allowed scope, blocked scope, and review conditions.
- **Treatment Plan**: Doctor's recommendation about whether treatment is needed, its level, priority, expected impact, risk, and review timing.
- **CaseID**: Issued and owned by SBM before diagnosis is requested.
- **DiagnosisID**: Issued by Doctor for each diagnosis result and stored under the SBM Case.
- **Treatment Request ID**: Issued by SBM when a treatment request is created.
- **Treatment Result ID**: Issued by Writer, Creator, or Merge for the returned result and stored by SBM.

## Product roles

- SBM owns Case state, routing, records, publication management, measurement, and re-examination scheduling.
- Doctor diagnoses, prepares the Treatment Plan and Referral, and performs re-examination when requested.
- Writer treats existing articles.
- Creator creates new articles.
- Merge will perform article consolidation when implemented.

Doctor does not directly dispatch a Treatment to a specialist product. SBM converts an accepted Referral into a specialist request.

`DELETE`, `NOINDEX`, `ARCHIVE`, and `MERGE` are Treatments or disposition options, not diagnoses.



---

## 原本パス: `shared/doctor/INTERFACE_CONTRACTS_V1.md`


# SIMS Article Doctor Interface Contract Registry v0.1.0

> **Deprecated compatibility document.**
>
> This registry describes the former Doctor-centered routing model. The canonical platform contract is now `INTERFACE_CONTRACTS_V2.md`, where SBM issues CaseID, routes all requests, receives all results, and owns workflow state.

## Legacy contracts

| Contract | Source | Target | Responsibility |
|---|---|---|---|
| SIMS_DOCTOR_ARTICLE_CATALOG_V1 | SIMS_BLOG_MANAGER | SIMS_DOCTOR | Article catalog and operational state |
| SIMS_DOCTOR_LONG_TERM_SNAPSHOT_V1 | SIMS_DOCTOR_COLLECTOR | SIMS_DOCTOR_DIAGNOSIS_ENGINE | Long-term aggregate and data quality |
| SIMS_DOCTOR_CASE_DIAGNOSIS_V1 | SIMS_DOCTOR | SIMS_BLOG_MANAGER | Legacy diagnosis Case and lock request |
| SIMS_DOCTOR_WRITER_REQUEST_V1 | SIMS_DOCTOR | SIMS_WRITER | Legacy direct Writer Treatment request |
| SIMS_TREATMENT_RESULT_V1 | Specialist system | SIMS_DOCTOR | Legacy direct Treatment result |
| SIMS_DOCTOR_CASE_RESULT_V1 | SIMS_DOCTOR | SIMS_BLOG_MANAGER | Legacy aggregated Case result |

## Legacy rules retained only for adapters

- `site_id` and `article_id` remain SBM-owned.
- Legacy Doctor-issued `case_id` and direct Doctor/Writer routing may be read by compatibility adapters.
- New implementations must not prefer or newly emit the legacy direct-routing path.
- Unknown optional fields remain ignorable; unknown enum values must not be silently converted.



---

## 原本パス: `shared/doctor/INTERFACE_CONTRACTS_V2.md`


# SIMS Editorial Platform Interface Contract Registry v2.0.0

## 1. Purpose

This registry defines the canonical minimum workflow connecting SIMS-Blog-Manager, SIMS Article Doctor, and SIMS Writer.

The platform orchestration rule is:

```text
SBM -> Doctor -> SBM -> Writer -> SBM -> measurement -> Doctor re-examination
```

SIMS-Blog-Manager is the system of record for Case state, workflow history, requests, results, publication status, and performance measurement.

## 2. Canonical contracts

| Contract | Source | Target | Responsibility |
|---|---|---|---|
| `SIMS_DOCTOR_SINGLE_CASE_REQUEST_V2` | SBM | Doctor | Individual diagnosis request and Evidence Package |
| `SIMS_DOCTOR_CASE_RESULT_V2` | Doctor | SBM | Diagnosis, Treatment Plan, Referral, and re-examination conditions |
| `SIMS_WRITER_TREATMENT_REQUEST_V1` | SBM | Writer | Doctor-referred treatment request with allowed and blocked scope |
| `SIMS_WRITER_TREATMENT_RESULT_V1` | Writer | SBM | Treatment result, referral compliance, and publication readiness |
| `SIMS_DOCTOR_REEXAMINATION_REQUEST_V1` | SBM | Doctor | Post-treatment re-examination evidence |

## 3. Ownership rules

- `site_id` and `article_id` are issued and owned by SBM.
- `case_id` is issued and owned by SBM.
- `diagnosis_id` is issued by Doctor and stored by SBM.
- `treatment_request_id` is issued by SBM.
- `treatment_result_id` is issued by the treatment product and stored by SBM.
- `improvement_history_id` remains owned by SBM.
- Every sender issues a unique `message_id`; duplicate messages are handled idempotently.

## 4. Routing rules

- Doctor never directly invokes Writer, Creator, or Merge.
- Doctor returns a diagnosis, Treatment Plan, and Referral to SBM.
- SBM validates the Referral, checks Workflow Lock, and creates the treatment request.
- Writer returns the treatment result to SBM, not to Doctor.
- Doctor receives a new request only when SBM requests diagnosis or re-examination.
- Creator and Merge will use the same SBM-mediated routing model when connected.

## 5. Case lifecycle source of truth

SBM is the only source of truth for Case lifecycle state.

Canonical minimum states:

```text
DOCTOR_DIAGNOSIS_PENDING
DOCTOR_DIAGNOSED
TREATMENT_REVIEW_PENDING
WRITER_REQUEST_READY
WRITER_IN_PROGRESS
TREATMENT_RESULT_RECEIVED
PUBLICATION_PENDING
MONITORING
REEXAMINATION_PENDING
COMPLETED
```

Exception states:

```text
WORKFLOW_LOCKED
USER_DECISION_REQUIRED
EVIDENCE_INSUFFICIENT
TREATMENT_FAILED
PUBLICATION_VERIFICATION_REQUIRED
CANCELLED
```

Doctor and Writer may report facts relevant to state transitions, but they do not authoritatively change the Case state.

## 6. Treatment scope rules

A Doctor Referral may define:

- `allowed_scope`
- `blocked_scope`
- `treatment_level`
- `objective`
- `reason_codes`
- `priority`
- `review_after_days`

Writer must not modify a blocked scope. A scope conflict or violation is returned to SBM as `USER_DECISION_REQUIRED` or `BLOCKED` and must not be silently normalized.


## 6A. Algorithm and Treatment Strategy extensions

Doctor case results may include additive, backward-compatible fields for:

- Algorithm Impact Assessment
- Evidence Confidence metadata
- Treatment Strategy: `WAIT`, `LIGHT_FIX`, `NORMAL_REWRITE`, `FULL_REWRITE`
- WAIT observation/re-examination plan
- User-facing ToDo
- Evidence-based guidance / reassurance

Algorithm information is Evidence, not a standalone diagnosis. Doctor must not route treatment directly from an update-date match. Site-wide impact evidence may be supplied by SBM as an aggregated Evidence Package component.

These extensions do not change the canonical routing path: `Doctor -> SBM -> specialist`.

## 7. Workflow Lock

- Doctor may diagnose while an SBM monitoring lock exists.
- Doctor cannot release, replace, or bypass an SBM lock.
- SBM decides whether a treatment request may be generated.
- A Referral received during a lock is stored and held until SBM permits the next transition.

## 8. Compatibility

`doctor/INTERFACE_CONTRACTS_V1.md` is retained only for historical compatibility.

The following V1 routing is deprecated:

```text
Doctor -> Writer
Writer -> Doctor
Doctor-owned case_id
```

New implementations must use this V2 registry. Existing V1 messages may be read by adapters, but must not be emitted as the preferred platform path.



---

## 原本パス: `shared/doctor/SBM_DOCTOR_SAFETY_BOUNDARY.md`


# SBM Safety Boundary

1. Doctor does not invoke SBM daily-processing functions.
2. SBM may reject Doctor request generation or treatment start while daily processing is active.
3. Doctor does not directly update SBM's article master, improvement history, Case state, or monitoring records.
4. SBM changes state only after validating an accepted platform message or a user action.
5. Doctor-specific time triggers and Properties keys use the `Doctor` prefix.
6. Doctor failure does not change SBM daily-processing state.
7. Doctor does not invoke Writer, Creator, or Merge directly.
8. Specialist treatment results return to SBM, not to Doctor.
9. Doctor cannot release or bypass an SBM Workflow Lock.
10. Re-examination is initiated by a new SBM request containing the relevant Case evidence.



---

## 原本パス: `shared/doctor/TREATMENT_ROUTING_V1.md`


# Doctor Treatment Routing v1

- Existing single-article change: Writer.
- Independent new intent or topic gap: Creator.
- Multi-URL competition, duplication, consolidation, redirect/noindex/delete planning: Merge.
- Low sample, recent publication/treatment, unresolved seasonality, or indexing transition: Monitor.
- Healthy, aligned, or risk-exceeds-benefit: No Action.
- Post-treatment decline requires Doctor re-examination before another Writer treatment.
- Referrals are recommendations; SBM validates Workflow Lock, evidence, dependencies, user approval, and compatibility before issuing a request.

## Treatment Strategy layer

Doctor may attach one platform-visible Treatment Strategy above the existing treatment level/scope.

- `WAIT`: do not initiate material treatment yet; define observation targets and re-examination timing.
- `LIGHT_FIX`: limited, low-risk correction such as factual freshness, title/meta/FAQ or narrowly scoped alignment.
- `NORMAL_REWRITE`: ordinary Writer-level treatment within an SBM-issued allowed scope.
- `FULL_REWRITE`: broad restructuring or extensive rewrite is justified by integrated evidence.

Treatment Strategy does not bypass Routing. Doctor returns it to SBM; SBM decides whether and when to issue Writer, Creator, or Merge work.

`WAIT` is an active monitoring strategy, not a synonym for no evidence review or indefinite inaction.




---

## 原本パス: `shared/enums/case-status.json`

```json
{
  "name": "case-status",
  "version": "1.0",
  "values": [
    "CASE_CREATED",
    "DOCTOR_DIAGNOSIS_PENDING",
    "DOCTOR_DIAGNOSED",
    "TREATMENT_REVIEW_PENDING",
    "TREATMENT_REQUEST_READY",
    "WRITER_REQUEST_READY",
    "WRITER_IN_PROGRESS",
    "CREATOR_REQUEST_READY",
    "CREATOR_IN_PROGRESS",
    "MERGE_REQUEST_READY",
    "MERGE_IN_PROGRESS",
    "TREATMENT_RESULT_RECEIVED",
    "USER_DECISION_REQUIRED",
    "PUBLICATION_PENDING",
    "PUBLICATION_CONFIRMED",
    "MONITORING",
    "REEXAMINATION_PENDING",
    "COMPLETED",
    "WORKFLOW_LOCKED",
    "EVIDENCE_INSUFFICIENT",
    "CONTRACT_VALIDATION_FAILED",
    "TREATMENT_FAILED",
    "PUBLICATION_VERIFICATION_REQUIRED",
    "MONITORING_DATA_INSUFFICIENT",
    "CANCELLED"
  ]
}

```

---

## 原本パス: `shared/enums/diagnosis-code.json`

```json
{
  "name": "diagnosis-code",
  "version": "1.0",
  "values": [
    "POSITION_OPPORTUNITY",
    "CTR_UNDERPERFORMANCE",
    "INTENT_MISMATCH",
    "INTENT_DRIFT",
    "LOW_SAMPLE",
    "EVIDENCE_INSUFFICIENT",
    "THIN_CONTENT",
    "INCOMPLETE_ANSWER",
    "CANNIBALIZATION_CONFIRMED",
    "CANNIBALIZATION_SUSPECTED",
    "LONG_TERM_DECLINE",
    "POST_TREATMENT_DECLINE",
    "WINNER_QUERY_LOSS",
    "TREATMENT_NO_EFFECT",
    "NEW_ARTICLE_REQUIRED",
    "TOPIC_GAP",
    "INTENT_SPLIT_REQUIRED",
    "MERGE_REQUIRED",
    "REDIRECT_CANDIDATE",
    "NOINDEX_CANDIDATE",
    "DELETE_CANDIDATE",
    "ROLE_SEPARATION_REQUIRED",
    "HEALTHY",
    "TREATMENT_NOT_REQUIRED"
  ]
}

```

---

## 原本パス: `shared/enums/message-type.json`

```json
{
  "name": "message-type",
  "version": "1.0",
  "values": [
    "REQUEST",
    "RESULT",
    "EVENT",
    "ERROR",
    "ACKNOWLEDGEMENT"
  ]
}

```

---

## 原本パス: `shared/enums/monitoring-judgement.json`

```json
{
  "name": "monitoring-judgement",
  "version": "1.0",
  "values": [
    "CLEAR_IMPROVEMENT",
    "IMPROVING",
    "STABLE",
    "INCONCLUSIVE",
    "DECLINING",
    "CLEAR_DECLINE"
  ]
}

```

---

## 原本パス: `shared/enums/priority.json`

```json
{
  "name": "priority",
  "version": "1.0",
  "values": [
    "CRITICAL",
    "HIGH",
    "MEDIUM",
    "LOW",
    "MONITOR"
  ]
}

```

---

## 原本パス: `shared/enums/product-code.json`

```json
{
  "name": "product-code",
  "version": "1.0",
  "values": [
    "SBM",
    "DOCTOR",
    "WRITER",
    "CREATOR",
    "MERGE",
    "SHARED"
  ]
}

```

---

## 原本パス: `shared/enums/result-status.json`

```json
{
  "name": "result-status",
  "version": "1.0",
  "values": [
    "SUCCESS",
    "PARTIAL_SUCCESS",
    "NO_ACTION",
    "USER_DECISION_REQUIRED",
    "EVIDENCE_INSUFFICIENT",
    "NOT_APPLICABLE",
    "VALIDATION_FAILED",
    "FAILED"
  ]
}

```

---

## 原本パス: `shared/enums/routing-validation.json`

```json
{
  "name": "routing-validation",
  "version": "1.0",
  "values": [
    "ROUTING_APPROVED",
    "ROUTING_APPROVED_WITH_WARNING",
    "ROUTING_DEFERRED",
    "USER_APPROVAL_REQUIRED",
    "EVIDENCE_REQUIRED",
    "ROUTING_REJECTED",
    "ROUTING_CONFLICT"
  ]
}

```

---

## 原本パス: `shared/enums/treatment-type.json`

```json
{
  "name": "treatment-type",
  "version": "1.0",
  "values": [
    "WRITER_PARTIAL_REWRITE",
    "WRITER_FULL_REWRITE",
    "WRITER_CTR_OPTIMIZATION",
    "WRITER_CONTENT_UPDATE",
    "WRITER_INTENT_ALIGNMENT",
    "WRITER_INTERNAL_LINK",
    "CREATOR_NEW_ARTICLE",
    "CREATOR_INTENT_SPLIT",
    "CREATOR_TOPIC_GAP",
    "CREATOR_SUPPORTING_ARTICLE",
    "MERGE_CONTENT_CONSOLIDATION",
    "MERGE_CANNIBALIZATION_RESOLUTION",
    "MERGE_ROLE_SEPARATION",
    "MERGE_REDIRECT_PLAN",
    "MERGE_NOINDEX_PLAN",
    "MERGE_DELETE_PLAN",
    "MONITOR_ONLY",
    "NO_ACTION",
    "USER_DECISION"
  ]
}

```

---

## 原本パス: `shared/evidence/publication-boundary.md`


# Publication Boundary

公式・一次情報かつ現在性が確認された主張を公開OK候補とする。複数第三者のみで変動仕様を断定しない。公式確認できなければ表現を安全に修復するか内部却下する。利用者判断は利用者固有の事実・権利・運営意思に限定する。



---

## 原本パス: `shared/evidence/search-demand-evidence-boundary.md`


# Search Demand and Factual Evidence Boundary

Search Consoleクエリは需要・表記ゆれ・質問候補を示すが、事実の証明にはならない。

## Permitted uses

- 検索需要の把握
- 表記ゆれ・別名の発見
- FAQ候補の抽出
- 検索意図仮説の作成

## Prohibited substitutions

Search Console需要を、次の確認の代替にしてはならない。

- 製品・OS・アプリの機能仕様
- 価格、送料、割引、定期条件
- 運賃、時刻、乗り場
- 学費、制度、資格要件
- 医療、食品安全、健康効果
- 超自然的原因の因果説明

変動情報は公式または一次情報で現在性を確認し、確認できない場合は具体値・断定を削除して公式確認案内へ変更する。



---

## 原本パス: `shared/evidence/source-confidence-freshness.md`


# Knowledge Confidence and Freshness v2.0

## Purpose
公開OKは「情報が見つかった」だけでは決めない。出典階層、知識信頼度、最終確認日を統合して判定する。

## Evidence source hierarchy
1. OFFICIAL — 公式ヘルプ、公式仕様、公式告知
2. PRIMARY — 法令原文、研究原著、当事者一次資料
3. MULTIPLE_THIRD_PARTY — 独立した複数の信頼できる二次資料
4. SINGLE_THIRD_PARTY — 単独の二次資料
5. COMMUNITY — 掲示板、SNS、体験談
6. UNKNOWN — 出典不明

## Publication ceiling
- OFFICIAL / PRIMARY + current: PUBLIC_OK候補
- MULTIPLE_THIRD_PARTY: 公式確認なしで製品仕様を断定しない。Writerが追加確認し、確認できなければ修復またはINTERNAL_REJECT
- SINGLE_THIRD_PARTY / COMMUNITY: 追加確認できなければINTERNAL_REJECT。利用者に調査を委ねない
- stale / contradicted / UNKNOWN: INTERNAL_REJECT

## Metadata
`source_level`, `verified_at`, `max_age_days`, `knowledge_confidence`, `contradicted` を内部監査に保持する。通常利用者にはスコアを表示しない。



---

## 原本パス: `shared/knowledge/affiliate-cta-boundary.md`


# Affiliate CTA Boundary

## Boundary

アフィリエイトURL、広告コード、計測タグ、埋め込みコードは保護対象であり、明示的な許可なく変更しない。

一方、リンク直前・直後の誘導文、ボタンラベル、CTA、価格説明、購入条件説明は編集可能領域である。

## Validation priority

CTAはクリックと購入判断へ直接影響するため、通常本文より弱く扱ってはならない。次の表現を重点検証する。

- 最安値、最安級、送料無料
- 初回限定、今だけ、期間限定、公式限定
- ○円OFF、○％OFF、残りわずか
- 定期縛りなし、返金保証、在庫あり
- 人気No.1、ランキング1位

確認できない場合は、リンクを維持したまま「現在の価格・条件を公式サイトで確認」等の確認誘導へ変更する。

## Required separation

- Link/code: preserve
- CTA wording: editable and validate
- Unsupported marketing claim: remove or qualify
- Publication JSON: synchronize with final CTA wording



---

## 原本パス: `shared/knowledge/buyer-trust-and-freshness.md`


# Buyer Trust and Freshness

## Marketplace evidence levels
- OFFICIAL_SELLER
- AUTHORIZED_RESELLER
- MARKETPLACE_LISTING
- SECONDARY_MARKET
- UNVERIFIED

レベルに応じて「公式」「正規」「取り扱い」「中古・出品」を使い分ける。

## Buyer trust checklist
販売者、運営会社、セット内容、価格基準日、特典、返品・返金条件、レビューの出所、異常に安い価格を確認する。

## Freshness without stale numbers
価格やキャンペーンを最新一次情報で確認できない場合、古い具体額を残さず「価格は変動するため販売ページで確認」と案内する。



---

## 原本パス: `shared/knowledge/causal-expression-safety.md`


# VAL-CAUSAL-001 因果表現

## 目的

WriterとArticle Creatorに共通する編集品質を安定させる。

## 規則

相関、一般傾向、経験談、推測を直接の因果関係として断定しない。「ため」「結果」「必ず」等は根拠がある場合だけ使う。

## 適用

- Writer: 既存本文・改善案・改善後全文・内部リンク評価を照合する。
- Article Creator: Evidence Plan・生成本文・HTML出力を照合する。

## 製品境界

この規則はQuery Coverage、QUERY_MIX、Winner Query Preservation、SIMS_FEEDBACK_V2を定義しない。

## v2.4 Health and supernatural causation

身体症状と生霊・先祖・エネルギー等を原因、警告、見分けられるサインとして結びつけない。詳細は `knowledge/supernatural-health-causation-safety.md` を参照する。



---

## 原本パス: `shared/knowledge/central-claim-evidence-priority.md`


# Central Claim Evidence Priority

## Principle
記事の中心主張を、周辺情報より先に検証する。

## Validation order
1. SEOタイトル・記事タイトルが約束する中心主張
2. 導入文のCentral Answer
3. 記事全体の結論、比較結果、購入先、効果
4. 数値・日付・固有名詞・制度・価格
5. FAQと補足情報

中心主張が未検証または重大なEvidence Gapを含む場合、周辺情報が十分でもPASSにしない。検証できない場合は、断定を弱め、未確認範囲を明示する。



---

## 原本パス: `shared/knowledge/conditional-editorial-opinion.md`


# Conditional Editorial Opinion

## Purpose

編集上の結論やおすすめは、事実の羅列だけでは読者が判断できない場合に限り、条件付きで提示する。

## Application conditions

次のすべてを満たす場合だけ適用する。

1. 比較軸、制約、利用条件などの既存根拠がある。
2. 読者の選択または行動を助ける。
3. 「誰にでも最適」ではなく、条件ごとの結論として書ける。
4. 実体験、専門性、性能結果を創作しない。
5. Evidence Transparencyの断定上限を超えない。

## Preferred form

- 「Aを重視するならX、Bを重視するならY」
- 「この条件ではXが向くが、例外ではYを確認する」
- 「確認できた範囲ではX。ただし未確認事項は断定しない」

## Non-application

- 根拠が不足している。
- 既存記事に同等の判断支援がある。
- YMYLまたは高リスク領域で専門家確認が必要。
- 結論追加がChange Budgetを超える。

## Guardrails

Preservation Score、Change Budget、Rewrite Level、Rewrite Scope、JSON Contractを変更しない。



---

## 原本パス: `shared/knowledge/content-lifecycle.md`


# Content Lifecycle

## Lifecycle states
- ANNOUNCED: planned or officially announced, not yet active
- SCHEDULED: dated and expected to begin
- ACTIVE: currently available, distributed, sold, or usable
- COMPLETED: distribution or event is complete but use/support may continue
- EXPIRING: a confirmed deadline is approaching
- EXPIRED: the main action is no longer available
- ARCHIVED: retained mainly for historical/reference value
- UNKNOWN: evidence is insufficient

## Editorial response
A lifecycle transition does not automatically justify a full rewrite. Prefer fact updates, promise alignment, heading changes, Answer First updates, and outdated-call-to-action removal. Escalate scope only when the reader's primary task has materially changed.



---

## 原本パス: `shared/knowledge/decision-support.md`


# Decision Support

説明だけで読者が判断できない場合に限り、比較表、向いている人・向いていない人、チェックリスト、条件別判断を提案する。

既存記事に同等機能があれば追加しない。結論は根拠に基づく条件付き意見を優先する。



---

## 原本パス: `shared/knowledge/editorial-decision-and-visibility.md`


# Editorial Decision and Visibility

編集候補は品質確認後、修正単位で次へ分類する。

- PUBLIC_OK: 完成済みで、そのまま公開できる。
- USER_DECISION: 利用者だけが確定できる事実・体験・権利・契約・不可逆な運営方針が残る。
- INTERNAL_REJECT: 根拠不足または非完成。利用者へ表示しない。

Writerは`USER_DECISION`へ送る前に自己解決を試みる。記事本文、Search Console、SERP、一次情報、保全ルール、変更リスクから合理的に優劣を決められる場合はWriterが最善案を選ぶ。弱いEvidenceや複数案の存在だけを理由に利用者へSEO判断を委ねてはならない。

利用者判断が本当に必要な場合は、YES/NOまたは明示した選択肢で回答できる具体的な質問を出し、未解決のまま処置完了にしない。回答後に完成原稿とSBM返却JSONを再生成する。

最終出力前にSEOタイトル・H1・メタ・導入・見出し・FAQ・本文の約束を横断確認し、同じ根拠には原則同じ判断を適用する。

品質保証情報は内部に保持し、利用者には行動可能な編集結果だけを示す。



---

## 原本パス: `shared/knowledge/entity-alias-and-taxonomy-freshness.md`


# Entity Alias and Taxonomy Freshness

## Alias normalization
正式名称、略称、漢字、かな、カタカナ、英字表記を同一対象として整理し、タイトル・本文・JSONで不必要に揺らさない。

## Taxonomy freshness
生物分類、制度、製品仕様など更新され得る分類は、現在分類と旧分類を区別する。古い資料を使う場合は情報基準日または旧分類であることを明示する。



---

## 原本パス: `shared/knowledge/evidence-boundary.md`


# VAL-EVIDENCE-002 Evidence境界

## 目的

WriterとArticle Creatorに共通する編集品質を安定させる。

## 規則

入力本文、提供データ、確認済み情報に存在しない事実を追加しない。推測は推測と明示し、中心主張を未確認情報で補強しない。

## 適用

- Writer: 既存本文・改善案・改善後全文・内部リンク評価を照合する。
- Article Creator: Evidence Plan・生成本文・HTML出力を照合する。

## 製品境界

この規則はQuery Coverage、QUERY_MIX、Winner Query Preservation、SIMS_FEEDBACK_V2を定義しない。



---

## 原本パス: `shared/knowledge/evidence-confidence-and-contradiction.md`


# Evidence Confidence and Contradiction

## Confidence levels
- VERIFIED_PRIMARY: current first-party or authoritative source directly supports the claim
- VERIFIED_SECONDARY: reliable secondary source supports the claim
- CORROBORATED: multiple independent sources agree
- INFERRED: reasonable inference, visibly qualified
- UNVERIFIED: not established; must not be published as fact
- CONFLICTING: credible sources or article components disagree

## Contradiction classes
- DATE_STATE: planned vs completed, active vs expired
- NUMBER: price, limit, quantity, duration, eligibility
- ENTITY: product, organization, service, destination
- SCOPE: who/where/which version the claim applies to
- PROCEDURE: steps or requirements differ
- PROMISE_BODY: title/meta promise does not match body

Conflicting claims require resolution, qualification, removal, or USER_DECISION. Do not silently choose a convenient value.



---

## 原本パス: `shared/knowledge/evidence-strength-wording.md`


# Evidence-Strength Wording

## Principle
表現の強さをEvidenceの強さに合わせる。

| Evidence | 推奨表現 |
|---|---|
| 公式一次情報 | 公式に発表・掲載されている |
| 正規取扱情報 | 正規取扱店として案内されている |
| モール掲載 | 取り扱い・出品が確認できる |
| 報道・専門媒体 | 報道・資料では〜とされている |
| 限定的資料 | 今回確認した資料では〜 |
| 推定 | 可能性がある／考えられる |

「公式」「最安」「唯一」「必ず」「効果がある」などの強い語は、同等に強い根拠がある場合だけ使用する。



---

## 原本パス: `shared/knowledge/evidence-transparency.md`


# Evidence Transparency

情報源を次に分類する。

1. official_primary
2. official_marketing_or_hosted_review
3. independent_third_party
4. personal_blog_or_ugc
5. search_snippet
6. unverified

価格、返品条件、仕様、サービス条件、健康・安全情報、レビュー評価では、根拠の強さに表現の断定度を合わせる。



---

## 原本パス: `shared/knowledge/existing-content-reflection.md`


# Existing Content Reflection

## Principle
新しい主張を作る前に、本文に既にある価値をSERP要素へ反映する。

タイトル、メタディスクリプション、導入文の改善は、本文に存在する回答・対処法・比較軸・結論を優先的に使用する。本文にない約束をタイトルへ追加しない。



---

## 原本パス: `shared/knowledge/faq-evolution.md`


# FAQ Evolution

## Purpose

FAQは件数を増やすためではなく、本文を読んだ後にも残る、判断・行動に影響する疑問を解消するために進化させる。

## Detection

FAQ候補は次のすべてを満たす場合だけ採用する。

1. メインクエリ、Supporting Query、Hidden Anxiety、本文内の例外・制約のいずれかに根拠がある。
2. 本文ですでに十分回答されていない。
3. 回答により読者の判断、実行、失敗回避のいずれかが改善する。
4. 本文の見出しを言い換えただけではない。

## Evolution actions

- `add`: 根拠付きの残存疑問があり、既存FAQに回答がない。
- `revise`: 既存FAQは関連するが、質問または回答が曖昧・古い・不十分。
- `merge`: 複数FAQが同じ疑問を重複している。
- `remove`: 本文と完全重複、検索意図から外れる、または根拠がない。
- `keep`: 判断支援として有効で、本文と役割分担できている。

## Guardrails

- FAQ数の目標値を設けない。
- Supporting Queryを機械的に質問化しない。
- 根拠のない不安を新たに作らない。
- Change BudgetとRewrite Level/Scopeを上書きしない。
- JSON Contractの変更を要求しない。



---

## 原本パス: `shared/knowledge/faq-publication-consistency.md`


# FAQ Publication Consistency

FAQは本文の要約であっても新しい主張を生みやすいため、独立した公開検証を行う。

## Required checks

1. 質問と回答が直接対応している。
2. 本文、タイトル、メタ、導入と矛盾しない。
3. 期間、頻度、価格、仕様、機能の不存在を未検証で追加しない。
4. 「本文既出」を現在性・正確性の根拠にしない。
5. 代替策は実行可能性または一次情報を確認する。
6. 公開文とJSONのfaq.afterを完全一致させる。

## Editing capability versus rendering behavior

ある端末で編集機能がないことと、別端末で設定した結果が表示へ反映されないことは別の主張である。両者を混同せず、それぞれ検証する。



---

## 原本パス: `shared/knowledge/faq-reconstruction.md`


# FAQ Reconstruction

## Principle
FAQは新規事実の発明ではなく、本文中の重要情報を質問形式で再構成することを優先する。

FAQは本文と矛盾せず、検索者の次の疑問に直接答える。価格、保証、制度、健康、安全などの変動・高リスク情報はEvidence確認なしで追加しない。



---

## 原本パス: `shared/knowledge/fee-subject-clarity.md`


# Fee Subject Clarity

「無料」「手数料なし」「手数料はいくら」などの料金表現では、次を分離する。

- 支払主体
- 受取主体
- 料金種別（利用料、予約手数料、サービス料、送客手数料、税等）
- 外部遷移先で発生しうる費用

料金主体が曖昧なまま公開してはならない。安全な局所修正が可能な場合は、利用者へ差し戻さず、関連するタイトル・メタ・導入・見出し・FAQ・本文・JSONを横断修正して再Validationする。



---

## 原本パス: `shared/knowledge/food-safety-conditional-claims.md`


# Food Safety Conditional Claims

食品・保存・再加熱の記事では、安全性や結果を無条件に保証しない。

## Required distinctions

- 調理直後か
- 常温放置の有無と時間
- 保存状態が適切か
- 再加熱で除去できない危険があるか
- 見た目やにおいだけでは判断できない場合があるか

`加熱すれば安全`、`少量なら問題ない`、`美味しく食べられる` 等の保証表現は禁止する。確認可能な範囲で、食感改善、操作方法、条件付き注意、廃棄判断を分けて記載する。



---

## 原本パス: `shared/knowledge/freshness-safety.md`


# Freshness and Safety

価格、日付、仕様、提供条件、返品・解約、医療・健康、安全性は更新対象として扱う。

未確認情報は断定しない。公式発表と第三者検証を区別する。Freshness Monitor の自動化は v1.1.0 の範囲外とする。



---

## 原本パス: `shared/knowledge/graceful-degradation.md`


# Graceful Degradation

## Principle
データ不足時は、推定で大規模変更を正当化しない。

- LOW_SAMPLE、本文欠損、メインクエリ未入力ではChange Budgetを縮小する。
- 推定した項目は推定であることをJSONと説明文に残す。
- CTR 0%だけでタイトル原因と断定しない。
- 既存本文が検索意図を満たしている場合、タイトル・メタなど局所改善を優先する。
- 再計測日と追加確認事項を提示する。



---

## 原本パス: `shared/knowledge/hidden-anxiety.md`


# Hidden Anxiety

検索語に直接現れないが、購入・設定・利用判断を妨げる不安を扱う。

採用条件は次のすべてを満たすこと。

1. GSCクエリ、商品特性、利用手順のいずれかから合理的に導ける
2. 既存本文で未解決
3. 読者の判断や行動に影響する
4. Change Budget内で補える

自動的にFAQを増やさない。



---

## 原本パス: `shared/knowledge/html-entity-integrity.md`


# KN-ENTITY-001 / VAL-ENTITY-001 HTML Entity整合性

## 目的

WriterとArticle Creatorが生成するタイトル、メタディスクリプション、本文、FAQ、内部リンクで、HTML Entityの二重エンコードと文字化けを防止する。

## 規則

- `&quot;`、`&amp;`、`&lt;`、`&gt;`などを、表示用テキストの中で不用意に再エンコードしない。
- `&amp;quot;`、`&amp;amp;`、`&amp;lt;`、`&amp;gt;`は二重エンコード候補として検出する。
- メタディスクリプションでは、引用符が必要な場合は原則として日本語の括弧記号（「」または『』）を使用できる。
- 既存入力にEntityが含まれる場合、保存先のHTML処理を考慮せず機械的に再エンコードしない。
- 未閉鎖Entity、Unicode置換文字（U+FFFD）、典型的な文字化け、不要なMarkdown混入も検出対象とする。

## Validation

違反または未解決の疑いがある場合は`VAL-ENTITY-001`をFAILまたはWARNINGとして記録する。修正後の値に二重エンコードが残っていない場合だけPASSとする。

## 適用

- Writer: 既存本文、改善案、改善後全文、SEOタイトル、メタディスクリプション、内部リンク評価を照合する。
- Article Creator: Evidence Plan、生成本文、HTML出力、内部リンク出力を照合する。

## 製品境界

この規則はQuery Coverage、QUERY_MIX、Winner Query Preservation、SIMS_FEEDBACK_V2を定義しない。



---

## 原本パス: `shared/knowledge/integrated-evidence-policy.md`


# Integrated Evidence Policy

## Purpose

SIMS Editorial Platformにおける診断・編集判断は、単独Evidenceではなく、相互に独立した複数Evidenceの整合性・矛盾・鮮度・信頼度を統合して行う。

## Principle

Evidenceは観測事実または根拠であり、DiagnosisやTreatment Strategyそのものではない。

```text
Evidence sources
    -> confidence / freshness / contradiction review
    -> integrated evidence assessment
    -> diagnosis or editorial decision
```

## Integration rules

1. 強い単独Evidenceでも、反証可能な別Evidenceが利用可能なら確認する。
2. Search Consoleの需要・順位変化は事実性の証拠として扱わない。
3. SERP観測は検索意図・競合環境の証拠であり、記事内の事実主張を直接証明しない。
4. 公式・一次情報は対象主張のsource authorityを高めるが、対象期間・scopeが一致していることを確認する。
5. サンプル不足、古いデータ、矛盾、欠損Evidenceはconfidenceを下げる。
6. Evidence間で結論が異なる場合は、都合の良い一方を捨てず、複合診断・保留・再検査として表現する。
7. 外部環境Evidence（Algorithm Update、季節性、制度変更等）は、記事固有Evidenceと統合して評価する。

## Confidence

Confidenceの詳細は既存の `evidence/source-confidence-freshness.md` と `knowledge/evidence-confidence-and-contradiction.md` を正本とする。本Policyは新しい重複スコア体系を定義しない。

## Output wording

Evidenceが弱い場合は「可能性」「示唆」「未評価」を用い、強い因果表現を避ける。複数の独立Evidenceが一致しても、観測研究的なSEO診断では必要以上に原因を断定しない。



---

## 原本パス: `shared/knowledge/integrated-serp-query-evidence.md`


# Integrated SERP / Query / Evidence Principle

Search Console queries show observed demand, verified SERP results show the current interpretation of intent, and reliable evidence determines what may be stated. None of the three should be treated as a substitute for the others.

- Query + SERP + sufficient evidence: eligible for publication planning.
- Query/SERP relevance + incomplete evidence: USER_DECISION.
- Plausible claim without evidence: INTERNAL_REJECT.
- A low-evidence claim must not leak into another PUBLIC_OK component.



---

## 原本パス: `shared/knowledge/intent-analysis.md`


# Intent Analysis

Intent Gap は、検索者が期待する回答と記事が実際に扱う対象の差である。

## Writerでの検出

- expected_answer: 検索者が知りたいこと
- actual_subject: 記事が実際に説明していること
- gap_level: LOW / MEDIUM / HIGH
- resolution: 導入、見出し、FAQ、結論で補う最小変更

Intent Gap は全面リライトの自動根拠にしない。



---

## 原本パス: `shared/knowledge/internal-link-destination-validation.md`


# Internal Link Destination Validation

内部リンクはURLだけでなくリンク先内容を確認する。

必須条件:
1. URLが実在する
2. 候補タイトルとURLが一致する
3. リンク先本文を確認済み
4. 読者の次の疑問へ答える
5. 挿入箇所が自然
6. カニバリや役割重複を強めない

部分文字列一致、タイトル不明、URL不一致、リンク先未確認、設定や安全性の応用可能性を推測したリンクは不採用とする。



---

## 原本パス: `shared/knowledge/internal-link-integrity.md`


# VAL-LINK-001 内部リンク整合性

## 目的

WriterとArticle Creatorに共通する編集品質を安定させる。

## 規則

内部リンクのタイトル、URL、アンカーテキスト、文字コードを確認する。example.com、TODO、URL未確定、空URL、タイトルとURLの取り違えを公開用出力へ残さない。

## 適用

- Writer: 既存本文・改善案・改善後全文・内部リンク評価を照合する。
- Article Creator: Evidence Plan・生成本文・HTML出力を照合する。

## 製品境界

この規則はQuery Coverage、QUERY_MIX、Winner Query Preservation、SIMS_FEEDBACK_V2を定義しない。



---

## 原本パス: `shared/knowledge/internal-link-semantics.md`


# Internal Link Semantics

文字列類似は採用理由にならない。

採用条件:
- 読者の次の疑問に答える
- 現在の記事を補完する
- 同一意図のカニバリを強めない
- 自然なアンカーと挿入理由がある
- URLが入力候補として確認済み

不採用理由も記録する。



---

## 原本パス: `shared/knowledge/learning-promotion-flow.md`


# Learning Promotion Flow

Operational findings move through these stages:

OBSERVATION -> LESSON -> RULE -> PATTERN -> KNOWLEDGE -> SHARED

## Promotion requirements
- Observation: one concrete case, not yet generalized
- Lesson: reusable hypothesis with evidence boundary
- Rule: repeated or high-confidence behavior with acceptance criteria
- Pattern: named solution with trigger, action, exclusions, and validation
- Knowledge: product-neutral editorial principle
- Shared: validated across Writer and/or Creator without product-specific coupling

ARTICLE_SPECIFIC and PREFERENCE_ONLY findings do not advance by themselves. MAPPING_DEFECT and VALIDATION_DEFECT require regression coverage.



---

## 原本パス: `shared/knowledge/logical-consistency.md`


# VAL-CONSISTENCY-001 論理整合性

## 目的

WriterとArticle Creatorに共通する編集品質を安定させる。

## 規則

タイトル、導入、見出し、本文、FAQ、結論の主張・条件・対象・時点が矛盾しないことを確認する。

## 適用

- Writer: 既存本文・改善案・改善後全文・内部リンク評価を照合する。
- Article Creator: Evidence Plan・生成本文・HTML出力を照合する。

## 製品境界

この規則はQuery Coverage、QUERY_MIX、Winner Query Preservation、SIMS_FEEDBACK_V2を定義しない。



---

## 原本パス: `shared/knowledge/merge/CANNIBALIZATION_DIAGNOSIS.md`


# Cannibalization Diagnosis

Cannibalization requires query overlap, intent overlap, content overlap, or performance splitting. Shared words alone are insufficient. Confidence values: CONFIRMED, LIKELY, POSSIBLE, UNLIKELY, NOT_CANNIBALIZATION.



---

## 原本パス: `shared/knowledge/merge/DELETE_POLICY.md`


# Delete Policy

Deletion requires negligible performance, no backlinks, no unique value, complete absorption, corrected internal links, and user approval.



---

## 原本パス: `shared/knowledge/merge/MERGE_VALIDATION.md`


# Merge Validation

Fail when identity is inconsistent, Primary Article is unresolved, unique value would be lost, redirect target is invalid, high-risk action lacks user approval, or rollback is missing.



---

## 原本パス: `shared/knowledge/merge/NOINDEX_POLICY.md`


# Noindex Policy

Noindex is considered only when a URL must remain for users or operations but should not compete in search. Low rank alone is not a reason.



---

## 原本パス: `shared/knowledge/merge/PRESERVATION_POLICY.md`


# Preservation Policy

Classify every important element as KEEP_AS_IS, MOVE_TO_PRIMARY, REWRITE_AND_MOVE, KEEP_IN_SECONDARY, REMOVE_DUPLICATE, or USER_DECISION. Protect unique experience, tables, evidence, links, ads, affiliate elements, and winner-query content.



---

## 原本パス: `shared/knowledge/merge/PRIMARY_ARTICLE_SELECTION.md`


# Primary Article Selection

Evaluate SEO performance 35%, URL authority 20%, content value 30%, and strategic fit 15%. Scores support but do not replace user judgement for revenue, backlink, brand, or closely scored articles.



---

## 原本パス: `shared/knowledge/merge/PUBLICATION_SEQUENCE.md`


# Publication Sequence

Publish and verify the primary article, update internal links, then apply absorbed-article actions. Never remove the absorbed article first.



---

## 原本パス: `shared/knowledge/merge/QUERY_MAPPING.md`


# Query Mapping

Map each important query from its current article to its intended post-treatment article and record action and reason.



---

## 原本パス: `shared/knowledge/merge/REDIRECT_POLICY.md`


# Redirect Policy

Redirect is a user-decision item. The target must exist, the primary article must be published first, backlink and revenue risks must be reviewed, and rollback must be documented.



---

## 原本パス: `shared/knowledge/merge/ROLE_SEPARATION.md`


# Role Separation

When intents differ, keep both and assign each article a primary query, intent, non-overlapping scope, title promise, FAQ scope, and internal-link relationship.



---

## 原本パス: `shared/knowledge/merge/ROLLBACK_POLICY.md`


# Rollback Policy

Every Merge Plan must preserve pre-merge content, metadata, URLs, link changes, redirect/noindex state, monetization elements, and rollback conditions.



---

## 原本パス: `shared/knowledge/natural-japanese-and-similarity-reporting.md`


# Natural Japanese and Similarity Candidate Reporting

Version: 2.0.0

## Natural Japanese Gate
User-facing titles, metadata and explanations must read as natural Japanese after SEO optimization. Do not compress ordinary noun relations merely to preserve keywords.

Examples:
- NG: `LINEアルバム上限は1000枚`
- OK: `LINEアルバムの上限は1000枚`
- NG: `インスタ背景を戻す方法`
- OK: `インスタの背景を戻す方法`

Brand names and established product names are preserved, but surrounding ordinary nouns require natural particles when omission harms readability. Search phrase matching never overrides readable Japanese.

## Similarity candidate wording
When a related or possibly cannibalizing page is detected, separate the system observation from the user's decision.

Required wording model:
- Detection fact: `類似記事候補を検出しました。`
- Decision boundary: `統合・差別化の最終判断は利用者判断です。`

Do not state that duplicate content definitively exists unless content-role and query overlap have been verified. Do not use only vague wording such as `存在する可能性があります`; name it as a detected candidate and explain what the user must decide.



---

## 原本パス: `shared/knowledge/natural-japanese-publication-flags-terminology.md`


# Natural Japanese, Publication Flags, and Terminology Consistency

Version: 2.0.1

## Natural Japanese
User-facing titles and metadata must not preserve unnatural keyword-style noun chains. Restore particles and spacing when readability requires them.

Examples:
- NG: `LINEアルバム上限`
- OK: `LINEアルバムの上限`
- NG: `Windows11設定`
- OK: `Windows 11の設定`

## Publication flags
Public copy-ready edits and pending user decisions are independent states.

- `publishable_public_ok_changes=true`: the PUBLIC_OK subset can be applied immediately.
- `has_user_decision_changes=true`: at least one separate proposal requires user confirmation.

A pending decision must never make already approved edits appear unpublishable.

## Title semantic alignment
When an article says a system limit cannot be changed, the title must not claim that the limit or capacity itself can be increased. Use `対処法`, `整理`, `分散保存`, or `代替手段` according to the actual content.

## Terminology consistency
Use one canonical label and unit per concept. Do not describe mixed photo/video content only with the photo unit `枚`; use a neutral unit such as `コンテンツ` and state separate media limits when needed.



---

## 原本パス: `shared/knowledge/numeric-consistency.md`


# VAL-FACT-001 数値整合性

## 目的

WriterとArticle Creatorに共通する編集品質を安定させる。

## 規則

数値、単位、期間、合計、割合、換算結果を相互照合する。入力または根拠から再計算できない数値は断定しない。矛盾が公開判断へ影響する場合はFAIL、軽微で修正可能ならPASS_WITH_WARNINGとする。

## 適用

- Writer: 既存本文・改善案・改善後全文・内部リンク評価を照合する。
- Article Creator: Evidence Plan・生成本文・HTML出力を照合する。

## 製品境界

この規則はQuery Coverage、QUERY_MIX、Winner Query Preservation、SIMS_FEEDBACK_V2を定義しない。



---

## 原本パス: `shared/knowledge/preservation-signals.md`


# Preservation Signals

Preserve existing material when it represents proven or irreplaceable value, including:
- original experience, tests, photographs, measurements, and observations
- advertisements, affiliate links, CTA, tracking markup, custom HTML, and schema
- comparison tables, calculations, unique examples, and established conclusions
- winner-query entities and wording that remain accurate
- legal, safety, and evidence qualifications

A preservation signal is not immunity from correction. Incorrect, expired, unsafe, or misleading material must be corrected with the smallest justified change and an explicit reason.



---

## 原本パス: `shared/knowledge/progressive-editing.md`


# Progressive Editing

SEO editing should progress at the component level rather than stopping or approving an entire article as one unit.

- Full SERP verification permits full planning subject to evidence and QA.
- Partial SERP verification permits supported presentation-layer edits while reserving uncertain structural or content expansion for human decision.
- Unavailable SERP verification permits only non-SERP mechanical and authoritative factual corrections.
- Evidence strength and verified scope apply separately to title, meta, introduction, headings, FAQ, body, images and links.
- A blocked component must not suppress an unrelated safe correction. A safe component must not authorize an unsupported claim elsewhere.
- The user receives finished edits and actionable decisions, not internal scores or gate traces.



---

## 原本パス: `shared/knowledge/publication-integrity-and-dynamic-information.md`


# Publication Integrity and Dynamic Information

## Purpose

公開可能な編集結果は、SEO上の妥当性だけでなく、事実の現在性、記事内の横断整合性、利用者が実際に公開する文章とJSONの一致を満たさなければならない。

## Dynamic information

次は変動情報として扱う。

- 価格、割引率、送料、定期条件、在庫、キャンペーン、返金保証
- アプリ・OS・Webサービスの機能、設定経路、UI、提供条件、上限
- プラン、API仕様、対応端末、提供地域、期間、頻度、普及状況

既存本文に記載されていても、PUBLIC_OKへ再掲・要約・FAQ化するときは現在有効な一次情報を再確認する。既存本文にあることは現在性の証明にならない。

## Official source priority

変動情報は、現在有効なOFFICIALまたはPRIMARYで確認できた場合だけPUBLIC_OK候補とする。確認できない場合は具体値・期間・頻度・不存在を断定しない。

## Cross-component consistency

ある主張を削除、弱化、更新した場合、次を横断確認する。

- SEOタイトル、記事タイトル、メタディスクリプション
- 導入文、本文、見出し、FAQ、まとめ
- CTA・ボタンラベル・リンク前後の誘導文
- publication_result、new_valuesを含む最終JSON

同一主張が別箇所に残る場合はPUBLIC_OK禁止。

## Publication synchronization

最終回答のBefore/AfterとContract JSONは、実際に公開する完成文を同一内容で保持する。局所修正後は完全JSONを再生成し、古いafterやchange_summaryを残さない。



---

## 原本パス: `shared/knowledge/publication-pipeline-integrity.md`


# Publication Pipeline Integrity

A prose PASS declaration is not evidence of QA execution. A valid final package must expose initial verdict, final verdict, review trace, unresolved findings, and publication status.

The release gate must detect:
- winner-query removal caused by mechanical title shortening;
- unsupported causal or universal numeric claims;
- unverified SERP-cause attribution;
- empty strings and unchanged entries in `changes[]`;
- internal-link decision/status mismatches;
- missing Validation or Publication QA evidence.



---

## 原本パス: `shared/knowledge/publication-qa-evaluation-standard.md`


# Publication QA Evaluation Standard

公開前QAは、安全性、事実・数値整合性、検索意図、Winner Query保護、編集保全、内部リンク、Contract、Validationの順で確認する。

- 公開可能性は文章品質と機械契約品質を分離して評価する。
- 明確な局所欠陥だけを自動修正し、主要結論や独自体験を変更しない。
- 数値不整合、根拠を超える断定、未確認リンクの実装扱い、Contract欠落を残したままPASSにしない。
- 修正後は必ず再評価し、最終版だけを公開候補とする。



---

## 原本パス: `shared/knowledge/publication-qa-principles.md`


# Publication QA Principles

## Purpose

改善案を公開前に独立評価し、局所的かつ安全に修正できる欠陥は修正後に再評価する。

## Common Principles

- 記事品質と機械連携Contract品質を分離して評価する。
- 公開判定は `PASS / PASS_WITH_WARNING / PASS_WITH_MINOR_FIX / PASS_WITH_REQUIRED_FIX / FAIL` を用いる。
- 自動修正は、正解が入力情報から一意に決まる局所欠陥に限定する。
- Primary Intent、主要結論、体験談、独自評価、Winner QueryをQAが独断で変更しない。
- 数値、本文とFAQ、内部リンク状態、Contract、Validationの相互整合を確認する。
- 修正後は必ず同じ評価を再実行する。
- 重大な不整合や検証不能な高リスク主張が残る場合は公開を停止する。



---

## 原本パス: `shared/knowledge/query-data-analysis.md`


# Search Console Query Data Analysis

Version: 1.2.0

## Purpose
最大200件のSearch Console生クエリを、記事改善・内部リンク・別記事候補の判断材料として利用する。生データは保持し、意味解析による統合結果と混同しない。

## Coverage confidence
- `HIGH_COVERAGE`: Coverage 80%以上。主要需要を概ね代表するが完全網羅とは断定しない。
- `MEDIUM_COVERAGE`: 50%以上80%未満。QUERY MIX、CONTENT GAPは推定を含む。
- `LOW_COVERAGE`: 50%未満。記事全体の意図を代表すると断定しない。
- `COVERAGE_UNKNOWN`: 算出不能。取得範囲内のみで判断する。

## Analysis sequence
1. 元クエリと指標を保持する。
2. 表記ゆれを分析上のみ正規化する。
3. 意味の近いクエリをクラスタ化する。
4. 各クラスタを `STRENGTHEN_EXISTING_CONTENT` / `ADD_INTERNAL_LINK` / `CREATE_SEPARATE_ARTICLE` / `MONITOR_ONLY` / `IGNORE_AS_NOISE` に分類する。
5. Coverage、本文一致、需要規模、Evidence Strengthを加味して確信度を調整する。

## Evidence boundary
未取得クエリの内容、ユーザー行動、カニバリ発生を推測で確定しない。Search Console Query Dataだけでは他記事との競合を証明できないため、「可能性」「候補」「確認推奨」と表現する。

## Winner protection
順位・CTRが強い主要クエリとタイトルは保護する。周辺意図にはFAQ、見出し、内部リンク、別記事の順で対応を検討し、タイトル変更は最後の選択肢とする。



---

## 原本パス: `shared/knowledge/scope-device-link-release-safety.md`


# Scope, Device Path and Internal-Link Release Safety

Version: 2.0.0

## Scope alignment
A title or meta description must not broaden the promise into an adjacent intent that the article explicitly excludes. Terms such as `画面が黒い` must be narrowed when the article only covers background/theme color and does not cover crashes, blank screens or rendering failures.

## Device setting paths
Exact Android or manufacturer setting paths are unstable across OS versions and vendors. Publish an exact path only when its scope is named and verified. Otherwise instruct the reader to search Settings for the feature name and state that labels and locations vary by device.

## Internal-link role overlap
Every proposed internal link, including the first accepted candidate, must be evaluated for query overlap, content-role separation and cannibalization. A link is PUBLIC_OK only when source and target have distinct jobs and the anchor naturally advances the reader. If role separation is uncertain, classify it as USER_DECISION.

## Priority
These checks run after evidence and expectation validation but before search-intent and CTR optimization.



---

## 原本パス: `shared/knowledge/semantic-expectation-ymyl-safety.md`


# Semantic, Expectation and YMYL Publication Safety

## Publication priority
Safety and factual accuracy override SERP opportunity and CTR optimization.

## Semantic title rule
Do not combine a numeric limit with an action that changes a different concept.

- NG: `写真1000枚を増やす`
- OK: `上限は1000枚`
- OK: `容量不足を解決する`

## Expectation rule
Every promise in article title, SEO title and meta description must be fulfilled in the article. Claims such as `賃貸OK`, `体験談`, or `3選` are blocking when the corresponding content is absent.

## YMYL safety rule
Safety information is not selected by search demand. When omission could increase harm, include a concise, evidence-aligned warning even when Search Console demand is absent.

## Benefit claim rule
Words such as `十分`, `改善`, `効果`, and named health outcomes must identify scope and evidence. Unsupported benefit claims must be softened, moved to user decision, or rejected internally.

## Whole-article safety alignment

タイトル・メタ・導入だけを安全化しても、本文、見出し、FAQ、チェックリストに危険な因果関係や保証表現が残る場合は不合格とする。局所免責は記事全体の意味構造を上書きしない。



---

## 原本パス: `shared/knowledge/serp-entity-preservation.md`


# SERP Entity Preservation

タイトル、メタ、導入の改善時に検索文脈を識別する固有要素を保護する。

保護候補:
- 製品名、サービス名
- OS・端末名
- 通知文、エラー文
- 固有機能名
- 型番、プラン名

短文化を理由に主要エンティティを消さない。削除する場合は検索意図との不一致を説明する。



---

## 原本パス: `shared/knowledge/serp-first-editorial-planning.md`


# SERP-first Editorial Planning

When a target page is not within the top three for its main query, inspect the current top results before deciding the editorial change scope. This is a blocking evidence gate for search-intent, competitor-gap, heading, FAQ, body, structure and title-promise edits.

Use the results to understand the search intent, expected answer form and material coverage—not as text or outline templates. Compare the target article against common intent-material coverage, weak or missing material, useful original value, and accuracy/freshness differences.

If current result-page evidence is only partial or unavailable, Search Console query rows cannot substitute for it. Do not approve new FAQs, heading changes, body expansion, structural edits or competitor-gap claims. Permit only mechanical or independently verified factual corrections that do not depend on current SERP intent.

Only add a gap when it is relevant to the searcher's task and can be supported. Never manufacture findings from snippets or unavailable pages. A response must never both admit that current top pages were unverified and present SERP-dependent edits as publishable.



---

## 原本パス: `shared/knowledge/source-scope-qualification.md`


# Source-Scope Qualification

## Principle
「確認できなかった」と「存在しない」を区別する。

## Required wording
- 資料内で見つからない: 「今回確認した資料では確認できませんでした」
- 現在の販売状況が不明: 「現在の取り扱いを確認できませんでした」
- 定量的効果が不明: 「定量的な効果は確認できていません」

調査範囲を超えて、記録がない、販売していない、効果がない、制度が存在しないと断定しない。



---

## 原本パス: `shared/knowledge/supernatural-health-causation-safety.md`


# Supernatural and Health Causation Safety

身体症状、しびれ、脱力、痛み、怪我などを、生霊、先祖、エネルギー、恋愛問題等の超自然的原因・警告・判定サインとして提示しない。

## Required structure

1. 医療機関での確認を優先する
2. 緊急性のある片側症状等は速やかな相談を促す
3. スピリチュアル要素は医学的原因ではなく、生活や感情を振り返る象徴的解釈として限定する
4. タイトル・メタ・導入だけでなく、見出し、本文、FAQ、チェックリストまで横断確認する

免責事項が存在しても、本文に因果断定や「見分け方」が残る場合はPUBLIC_OKにしない。



---

## 原本パス: `shared/knowledge/temporal-search-intent.md`


# Temporal Search Intent

## Principle
Search intent can change as an event, campaign, product, law, service, or deadline moves through time. A currently accurate article can become misaligned even when its core subject remains unchanged.

## Required review
1. Identify the article's current lifecycle phase.
2. Compare future-tense, active-tense, completed-tense, and expired-tense claims.
3. Re-check the dominant user task for the current phase.
4. Preserve still-valid historical context and proven query entities.
5. Update only components whose promise or facts are no longer current.

## Typical transitions
- announcement -> eligibility / expected date
- distribution -> arrival / receipt
- active operation -> use / troubleshooting
- deadline approaching -> completion / expiration avoidance
- expired -> results / archive / successor information

Search demand is evidence of interest, not proof of a factual claim.



---

## 原本パス: `shared/knowledge/title-promise-alignment.md`


# Title Promise Alignment

記事タイトル、SEOタイトル、メタ、導入、見出し、本文の約束を一致させる。

`完全`、`一発`、`確実`、`簡単`、`最安値`、`安全`、`対応`、`解決`、`即効` 等は本文が同じ水準で裏付ける場合のみ使用する。
本文が「スマホでは直接表示困難」と説明する場合、タイトルで「スマホで簡単に表示」と約束してはならない。サイト名付きSEOタイトルとタイトル本体の文字数は別々に評価する。



---

## 原本パス: `shared/knowledge/validation-auditability.md`


# Validation Auditability v1.4.0

Validationは空欄を避けるだけでなく、短く具体的な監査証跡として記録する。

- messageは40〜80文字程度を目安にする。
- `changes`や`protected_elements`を全文再掲しない。
- 照合対象と判定理由を一文で示す。
- `review_trace`は`cycle`、`checked[]`、`result`を必須とする。
- 必要な場合のみ`findings[]`と`actions[]`を追加する。
- `review_cycles_used`は最大cycle番号と一致させる。



---

## 原本パス: `shared/learning/DECISION_LOG.md`


# Learning Decision Log

| Learning ID | Date | Classification | Decision | Status | Canonical rule / reason |
|---|---|---|---|---|---|
| LR-2026-0001 | 2026-07-27 | MAPPING_DEFECT | `quality/`をScoped Snapshotへ含める | VERIFIED | Quality Pattern Library delivery path |
| LR-2026-0002 | 2026-07-27 | PATTERN_CANDIDATE | Quality Pattern Libraryを正本化 | VERIFIED | `quality/QUALITY_PATTERN_LIBRARY.md` |

新しい判断は追記し、過去の判断を上書きしません。

| LR-2026-0003〜0010 | 2026-07-28 | ARTICLE_SPECIFIC / VALIDATION_DEFECT | 実記事8事例をv2.4ルールと回帰fixtureへ固定 | VERIFIED | Before integrity / dynamic evidence / safety / feature-scope / link destination |



---

## 原本パス: `shared/learning/LEARNING_INTAKE_TEMPLATE.md`


# Operational Learning Intake

## Test identity

- Learning ID: `LR-YYYY-NNNN`
- Date:
- Product/version:
- Site ID:
- Article ID / URL:
- Main query:

## Observation

Writer回答で見つかった事実を、好みや修正案と分けて記録します。

## First classification

次のうち1つを選択します。

- ARTICLE_SPECIFIC
- PATTERN_CANDIDATE
- MAPPING_DEFECT
- VALIDATION_DEFECT
- PREFERENCE_ONLY

## Existing-rule check

- Related Quality Pattern ID:
- Sharedに既存ルールがあるか:
- Writer/Claude Snapshotに到達しているか:
- Final Validationが実行されたか:

## Decision

- Status: NEW / TRIAGED / ACCEPTED / REJECTED / DUPLICATE / IMPLEMENTED / VERIFIED / CLOSED
- Action: article only / shared pattern / mapping / validation / no product change
- Owner:
- Product scope: Writer / Creator / Both
- Canonical rule:
- Regression fixture:

## Closure evidence

- Changed files:
- Tests:
- Verification result:



---

## 原本パス: `shared/learning/LEARNING_REGISTRY.json`

```json
{
  "registry_version": "1.2",
  "shared_version": "3.5.1",
  "record_id_format": "LR-YYYY-NNNN",
  "allowed_classifications": [
    "ARTICLE_SPECIFIC",
    "PATTERN_CANDIDATE",
    "MAPPING_DEFECT",
    "VALIDATION_DEFECT",
    "PREFERENCE_ONLY"
  ],
  "allowed_statuses": [
    "NEW",
    "TRIAGED",
    "ACCEPTED",
    "REJECTED",
    "DUPLICATE",
    "IMPLEMENTED",
    "VERIFIED",
    "CLOSED"
  ],
  "required_fields": [
    "id",
    "observed_at",
    "article_id",
    "observation",
    "classification",
    "status",
    "decision",
    "owner",
    "product_scope",
    "canonical_rule",
    "regression_fixture"
  ],
  "records": [],
  "scope_policy": {
    "product_neutral_only": true,
    "tenant_specific_records_location": "external Personal Editorial Knowledge",
    "shared_accepts": [
      "generalized rules",
      "patterns",
      "mappings",
      "validation defects",
      "regression fixtures"
    ],
    "shared_rejects": [
      "real article IDs",
      "site-specific observations",
      "tenant/blog-specific operational history"
    ]
  }
}

```

---

## 原本パス: `shared/learning/LEARNING_SPRINT_PLAYBOOK.md`


# Learning Sprint Playbook

## Cadence

実記事10件を1バッチとして集計します。重大な安全性・契約不具合は10件を待たず即時処理します。

## Per-article flow

1. SBM依頼をWriterへ投入する
2. 記事へ反映する前にWriter回答を保存する
3. 回答を5分類のいずれかへトリアージする
4. 公開OK部分は、分類結果と安全性を確認後に記事へ反映する
5. `PATTERN_CANDIDATE`は既存Quality Patternとの重複を確認する
6. `MAPPING_DEFECT`はSnapshot/Runtime接続を修正する
7. `VALIDATION_DEFECT`は最終ゲートと回帰テストを修正する
8. `PREFERENCE_ONLY`では製品を変更しない

## Ten-article review

次を集計します。

- 分類別件数
- 同一Pattern IDの再発数
- 未処理Learning
- Mapping/Validation defectの再発
- Sharedへ昇格したルール
- 却下・Preference判定

## Release rule

各記事の細かな表現差ではリリースしません。次の場合だけ製品版を更新します。

- 新しい共通Patternを採用した
- Mapping defectを修正した
- Validation defectを修正した
- 安全性・契約互換に重大な修正が必要

通常のARTICLE_SPECIFICとPREFERENCE_ONLYは次回リリースへ持ち込みません。



---

## 原本パス: `shared/mappings/article-creator/application-mapping.md`


# SIMS Article Creator Application Mapping

SIMS Article Creatorは共通知識を新規記事設計へ適用する。

| 共通知識 | Article Creatorでの適用 |
|---|---|
| Intent Gap | 検索者の期待と実態の差を記事構造と導入で解決する |
| Hidden Anxiety | 判断に影響する未解決の不安を必要な見出し・FAQへ反映する |
| Evidence Transparency | 情報源の強さに応じて断定度と注記を調整する |
| SERP Entity Preservation | 主クエリを識別する固有語をタイトル・導入に保持する |
| Internal Link Semantics | 読者の次の疑問を補完するリンクだけを採用する |
| Decision Support | 比較表・条件別判断・向き不向きを必要に応じて設計する |

事実、体験、レビュー、価格、仕様、効果を創作しない。


## Shared v1.3.0 Common Validation Mapping

- VAL-FACT-001 数値整合性
- VAL-EVIDENCE-002 Evidence境界
- VAL-CAUSAL-001 因果表現
- VAL-CONSISTENCY-001 論理整合性
- VAL-ENTITY-001 HTML Entity整合性
- VAL-LINK-001 内部リンク整合性


## v2.1.0 Quality Pattern Library boundary

Article Creatorは製品中立Patternのみを利用する。既存記事のBefore/After、Preservation、Search Console固有判断はWriter専用であり適用しない。

## v3.0 compatibility mapping

Creator may consume confidence, source, contradiction, preservation, and learning-promotion rules. Temporal lifecycle recovery is used only when a new article covers a time-sensitive subject; it does not change Creator's new-article-only identity.



---

## 原本パス: `shared/mappings/writer/application-mapping.md`


# SIMS Writer Shared Knowledge Mapping v1.1.0

| 共通知識 | Writerでの適用 |
|---|---|
| Intent Gap | 導入・見出し・FAQ・結論の局所改善根拠 |
| Hidden Anxiety | 未回答かつ判断影響がある場合のみ追加 |
| Evidence Transparency | 断定度、警告、要確認事項へ反映 |
| SERP Entity Preservation | タイトル・メタ・導入の保護監査 |
| Internal Link Semantics | 候補の採用・保留・不採用判定 |
| FAQ Evolution | 本文読後の残存疑問だけを追加・改訂・統合・削除 |
| Conditional Editorial Opinion | 根拠があり既存判断支援が不足する場合だけ条件付き結論を提示 |
| Decision Support | 既存の判断支援が不足するときだけ提案 |

Preservation Score、Rewrite Level、Rewrite Scope、Change Budgetを上書きしない。


## v1.2.0 Platform and Quality application boundary

- Shared Editorial Knowledge remains the source of truth for product-neutral editorial knowledge.
- SIMS Writer applies that knowledge through `product/quality/QUALITY_FRAMEWORK.md`.
- Platform-specific formatting and CMS constraints are governed by `product/platform/SIMS_PLATFORM_GUIDE.md` in the Writer repository.
- Writer Quality Gates, publication formatting, Before/After presentation, and Claude output constraints are not promoted to Shared Knowledge.
- Claude Project consumes the same Writer guides and the verified read-only Shared snapshot.


## v1.2.0 Search Console Query Data application

- `query-data-analysis.md`を最大200件の生クエリ解析へ適用する。
- Coverageは分析信頼度の調整に使い、診断コードを独自追加しない。
- Writerは元クエリを保持し、内部正規化・クラスタリング結果と区別する。
- QUERY MIX、CONTENT GAP、別記事候補、カニバリ候補はEvidence Boundaryを守る。


## Shared v1.3.0 Common Validation Mapping

- VAL-FACT-001 数値整合性
- VAL-EVIDENCE-002 Evidence境界
- VAL-CAUSAL-001 因果表現
- VAL-CONSISTENCY-001 論理整合性
- VAL-ENTITY-001 HTML Entity整合性
- VAL-LINK-001 内部リンク整合性


## v2.0 Editorial application

`editorial-decision-and-visibility.md`、`COPY_READY_OUTPUT_STANDARD_V2.md`、`PUBLICATION_VISIBILITY_POLICY_V2.md`をWriterのEditorial Decision Layerと利用者向け出力生成に適用する。


## v2.0.0 RC1 Four-Layer Architecture
Knowledge / Strategy / Evidence / Patternを分離し、修正前にEditorial Strategyを確定します。


## v2.1.0 Quality Pattern Library

Writerは `quality/QUALITY_PATTERN_LIBRARY.md` を運用試験Learningの正本として必須参照する。
新しい指摘は ARTICLE_SPECIFIC / PATTERN_CANDIDATE / MAPPING_DEFECT / VALIDATION_DEFECT / PREFERENCE_ONLY に分類し、同一問題の再発時は個別文言修正ではなくMappingまたはValidationを修正する。


## v2.2.0 Learning Registry

Writerは `learning/LEARNING_REGISTRY.json` と `learning/LEARNING_SPRINT_PLAYBOOK.md` を実記事試験Learningの追跡正本として参照する。
Writer回答の評価では修正提案より先に5分類を確定し、ARTICLE_SPECIFICとPREFERENCE_ONLYだけでは製品版を更新しない。
MAPPING_DEFECTとVALIDATION_DEFECTには回帰fixtureを必須とする。

## Publication Integrity v2.3

Writerは以下をRuntimeの最終公開ゲートへ適用する。

- `knowledge/publication-integrity-and-dynamic-information.md`
- `knowledge/affiliate-cta-boundary.md`
- `knowledge/faq-publication-consistency.md`
- `quality/PUBLICATION_INTEGRITY_STANDARD_V2_3.md`
- `validation/publication-integrity-validation.md`
- `patterns/dynamic-claim-safe-rewrite-pattern.md`

## v2.4 Real-article validation mapping

Writerは最終出力前に `validation/real-article-publication-validation.md` を必須適用する。Search Console需要と事実根拠を分離し、LOW_SAMPLE、Winner Query、YMYL、内部リンク、タイトル約束を新規v2.4正本へ接続する。実記事8事例はLearning Registryと回帰fixtureで追跡する。

## v3.0 Temporal and architecture mapping

Writer must load `KS-SHARED-TEMPORAL` when date-sensitive, event-based, deadline, planned, active, completed, or expired claims are present. It applies Lifecycle Detection before editing-plan generation, uses contradiction and preservation audits, and exposes only supported optional machine fields. `CONTENT_STALE`, `TEMPORAL_SHIFT`, `LIFECYCLE_CHANGE`, `CONTENT_EXPIRED`, and `CONTRADICTION_DETECTED` are validation/diagnostic signals, not automatic full-rewrite orders.

## Revenue First Validation v3.1.0

Writer must load `product/revenue-first-validation-principle.md` and `validation/revenue-first-validation.md` before final publication classification. `patterns/intent-drift-cross-link-pattern.md` remains a PATTERN_CANDIDATE until a second independent real-article confirmation.



---

## 原本パス: `shared/patterns/answer-first-pattern.md`


# Answer First Pattern

検索者の中心疑問への短い答えを導入の早い位置へ置き、その後に条件・例外・手順を説明する。確認できない数値を前出ししない。

## v2.4 Evidence-bound Answer First

前出しする結論は、本文で説明済みかつ公式・一次情報または確定した実記事事実で裏付けられるものに限る。Search Console需要、第三者記事、未確認仕様、健康・安全の推測をAnswer Firstへ昇格しない。



---

## 原本パス: `shared/patterns/dynamic-claim-safe-rewrite-pattern.md`


# Dynamic Claim Safe Rewrite Pattern

## Use when

価格、送料、割引、期間、アプリ仕様、UI、提供条件を現在の一次情報で確認できないとき。

## Unsafe

- 公式サイトが最安値
- 数日から数週間で戻ることが多い
- この機能は存在しない

## Safe transformation

- 現在の価格・キャンペーンを公式サイトで確認してください
- 一時的な仕様変更や不具合の可能性もあるため公式案内を確認してください
- 利用環境やバージョンで異なるため、現在の公式設定案内を確認してください

具体的主張を曖昧な断定へ置換せず、確認行動を明示する。



---

## 原本パス: `shared/patterns/evidence-publication-boundary-pattern.md`


# Evidence Publication Boundary Pattern

変動する製品仕様・価格・制度・効果は、公式または一次情報で現在性を確認できた範囲だけPUBLIC_OKにする。複数第三者情報のみで変動仕様を断定しない。公式確認できなければ修復またはINTERNAL_REJECTとし、USER_DECISIONへ調査を丸投げしない。



---

## 原本パス: `shared/patterns/expectation-alignment-pattern.md`


# Expectation Alignment Pattern

タイトル・メタ・導入で約束した要素は本文で実際に提供する。本文にない「体験談」「3選」「賃貸OK」などを追加しない。約束不足は本文補強、過剰約束はタイトル縮小で解消する。



---

## 原本パス: `shared/patterns/freshness-qualification-pattern.md`


# Freshness Qualification Pattern

変動仕様は確認日を持ち、古い既存本文をそのまま最新情報として扱わない。現在確認できない場合は日付を明示して限定表現にするか、USER_DECISIONへ送る。



---

## 原本パス: `shared/patterns/gap-completion-pattern.md`


# Gap Completion Pattern

SERP共通事項のうち、検索意図上重要で、自記事に不足し、Evidenceが十分なものだけを補う。上位記事にあるだけの項目は追加しない。



---

## 原本パス: `shared/patterns/intent-drift-cross-link-pattern.md`


# Intent Drift Detection and Cross-Link Routing Pattern

## Pattern ID

W-INTENT-DRIFT-001

## Status

PATTERN_CANDIDATE — promote to mandatory runtime behavior after a second independent real-article confirmation.

## Trigger

A high-impression query or query cluster has a materially different search intent from the article's primary purpose.

## Required conditions

- the current article adequately serves its primary intent;
- a winning query or established title asset should be preserved;
- another site article clearly serves the drifting intent;
- routing can be added without expanding the current page into a second topic.

## Action

1. Explain the distinction early in the introduction when confusion is likely.
2. Link to the page that serves the alternate intent.
3. Add a comparison FAQ only when it helps readers self-select.
4. Preserve the current title and metadata unless the page itself should be realigned.
5. Record the alternate query as separate intent, not as evidence that the current page should absorb it.

## Do not apply when

- the high-impression query is actually the page's primary intent;
- no validated destination article exists;
- page roles are unclear or cannibalization risk is unresolved;
- the current page is demonstrably the wrong page and requires strategic realignment.

## First evidence instance

Synthetic example: when a high-impression query reflects a different user intent from the article’s primary purpose, preserve the core intent and route the adjacent intent through explicit distinction and a relevant internal link rather than forcing title realignment.



---

## 原本パス: `shared/patterns/internal-link-role-separation-pattern.md`


# Internal Link Role Separation Pattern

内部リンクは読者の次の疑問に答える場合だけ採用する。採用候補すべてに対して役割分担、クエリ重複、カニバリ可能性を同じ基準で確認する。類似記事の存在だけで採用または統合を断定しない。



---

## 原本パス: `shared/patterns/low-sample-title-control-pattern.md`


# Low Sample Title Control Pattern

LOW_SAMPLEではCTR 0%等を原因断定に使わず、タイトルの主意図を変更しない。

PUBLIC_OKは誤字、表記統一、過剰表現除去、本文との不整合修正、既存主意図を維持した軽微追加に限定する。
主クエリや読者層を変える大幅案はUSER_DECISIONとし、次回計測で再評価する。



---

## 原本パス: `shared/patterns/natural-japanese-pattern.md`


# Natural Japanese Pattern

SEO語の連結より自然な助詞と読みやすさを優先する。固有名詞＋一般名詞の不自然な連結を避ける。例: 「LINEアルバム上限」ではなく「LINEアルバムの上限」。ただし自然な複合語まで機械的に分割しない。



---

## 原本パス: `shared/patterns/scope-alignment-pattern.md`


# Scope Alignment Pattern

タイトル・メタ・見出しは本文が扱う症状・対象・プラットフォームの範囲を超えてはならない。隣接意図を拾う場合は本文に十分な回答があることを先に確認する。



---

## 原本パス: `shared/patterns/serp-gap-report-pattern.md`


# SERP Gap Report v2.1

SERP Gap Reportは、修正案の前に利用者へ示す短い比較要約である。診断レポートではない。

表示する内容:
- 比較できたページ数（実測できた場合のみ）
- 現在の記事で十分に扱えている強み
- 検索意図上重要で不足または弱かった点
- Gapごとの重要度（★1〜5）
- 今回補う点
- 今回補わない点と簡潔な理由
- 修正決定までの短いDecision Trace

## 定量表示ルール

- `比較10件`、`8/10件`などは、実際に個別確認したページ数と掲載数だけを書く。
- 正式順位を確認できない場合は「確認できた上位ページ5件」のように事実どおり表現する。
- 件数を数えていない場合は数値を出さない。推測値、概算値、慣用的な「上位10件」を作らない。
- 競合URL一覧は利用者へ表示しない。

## Gap重要度

重要度は次の4要素を統合して1〜5で決定する。
1. Search Consoleで需要が確認できるか。
2. 確認済みSERPで共通して扱われているか。
3. 自記事で不足・弱いか。
4. 公開に必要なEvidenceがあるか。

- ★★★★★: 中心意図で需要・SERP共通性・自記事不足が明確。優先対応。
- ★★★★☆: 重要な副次意図で不足が明確。原則対応。
- ★★★☆☆: 有用だが中心意図ではない。記事構成とEvidenceを見て判断。
- ★★☆☆☆: 補助的。今回見送り可能。
- ★☆☆☆☆: 関連が弱い、別意図、または採用価値が低い。

Evidence不足の項目は重要度が高くてもPUBLIC_OKへは昇格させず、USER_DECISIONまたはINTERNAL_REJECTとする。

## Decision Trace

利用者向けDecision Traceは3〜5行の短い流れにする。例:
- Search Consoleで「追加できない」の需要を確認
- 確認した上位8件中6件が原因と対処を扱う
- 現在記事では回答が弱い
- 公式根拠がある範囲だけ公開OKへ反映

内部スコア、Evidenceコード、監査ログ、生の思考過程は表示しない。



---

## 原本パス: `shared/patterns/temporal-lifecycle-recovery-pattern.md`


# Temporal Lifecycle Recovery Pattern

## Trigger
The article's current tense, promise, instructions, or deadline no longer matches the evidenced lifecycle phase.

## Action
1. Confirm the current phase with authoritative evidence.
2. Record the transition from old phase to new phase.
3. Identify stale facts, promises, CTAs, FAQ answers, and future-tense placeholders.
4. Preserve still-valid context and winner-query entities.
5. Update title/meta/introduction only when their promise is stale.
6. Replace speculative or pending sections with verified current procedures.
7. Validate deadline, date, number, entity, and scope consistency.

## Exclusions
Do not rewrite evergreen sections merely because a date changed. Do not convert uncertain status into a definitive claim.



---

## 原本パス: `shared/patterns/terminology-unit-consistency-pattern.md`


# Terminology and Unit Consistency Pattern

同一概念は記事内で同じ用語・単位に統一する。写真と動画を混在させる場合に「枚」を一括適用しない。公式用語、読者向け表現、補足説明の関係を明確にする。



---

## 原本パス: `shared/patterns/title-semantic-alignment-pattern.md`


# Title Semantic Alignment Pattern

- 数値は上限値・比較値・効果量のどれかを特定する。
- 動詞は本文で実現できる行為だけを使う。
- NG: 「写真1000枚を増やす」「上限を増やす」（本文が不可能と説明）。
- OK: 「上限は1,000枚」「上限に達したときの対処法」。



---

## 原本パス: `shared/patterns/winner-query-protection-pattern.md`


# Winner Query Protection Pattern

順位・CTRが良好な主要クエリをタイトル・メタから根拠なく削除しない。勝ちクエリを保護し、修正は明確な事実誤認、安全性問題、期限切れ、本文との不一致がある場合に限定する。Low Coverage時は未捕捉クエリを推測して大幅変更しない。



---

## 原本パス: `shared/patterns/ymyl-safety-pattern.md`


# YMYL Safety Pattern

健康・医療・金融・法律・安全では、検索需要より安全上必要な注意を優先する。「十分」「改善」「効果」などは対象・根拠・個人差を確認し、過度な断定を避ける。

## v2.4 conditional safety claims

食品安全では調理直後、放置時間、保存状態を区別し、再加熱による無条件の安全保証を禁止する。身体症状と超自然的原因の因果づけは、免責事項の有無にかかわらず禁止する。



---

## 原本パス: `shared/policies/confidence-policy.md`


# Confidence Policy v3.0

Every material factual or diagnostic claim must carry enough evidence for its wording. Strong wording requires primary or corroborated evidence. Search Console and SERP observations may establish demand or competitive context but not factual truth. Unknown or conflicting evidence must remain visible and may require USER_DECISION.



---

## 原本パス: `shared/policies/editorial-assembly-policy.md`


# Editorial Assembly Policy v3.0

Assemble only the knowledge and patterns needed for the current task. Base knowledge is always loaded; add intent, lifecycle, factuality, YMYL, comparison, troubleshooting, cost, CTR, or publication-integrity sets when triggered. Product-specific output formatting remains outside Shared.



---

## 原本パス: `shared/policies/review-policy.md`


# Review Policy v3.0

Before publication, review intent, lifecycle, evidence confidence, contradictions, preservation signals, title promise, numeric/scope consistency, FAQ necessity, internal-link destination, and publication visibility. Repair the smallest failing component. Resolve competing edit options internally whenever evidence can rank them. Escalate to USER_DECISION only when an owner-only fact, right, contract, irreversible site action, or owner intent remains. Weak evidence alone is repaired or internally rejected, not delegated to the user. Before final output, cross-check title/H1/meta/introduction/heading/FAQ/body promises for decision consistency.



---

## 原本パス: `shared/policies/source-policy.md`


# Source Policy v3.0

Prefer current primary sources for dates, eligibility, prices, limits, procedures, laws, product requirements, and deadlines. Use secondary sources for context or independent comparison. Preserve source scope, publication/update date, and applicable version. Never merge incompatible scopes into one claim.



---

## 原本パス: `shared/policies/user-decision-resolution-policy-v3.5.1.md`


# User Decision Resolution Policy v3.5.1

## Purpose

SIMS Writer must finish editorial judgment itself whenever the available evidence and article context are sufficient. The user is not the SEO repair engine. `USER_DECISION` is reserved for facts, experiences, rights, contracts, irreversible site actions, or owner intent that only the user can determine.

## Autonomous-resolution rule

Before emitting `USER_DECISION`, Writer must compare the viable alternatives and select the best safe option when the difference can be resolved from the article body, Search Console, verified SERP, authoritative evidence, preservation rules, and change risk. Do not present `A or B; choose one` when Writer can rank the alternatives itself.

Typical examples that Writer must resolve itself:

- title/H1/meta promise alignment;
- whether an unsupported promise should be removed rather than inventing new content;
- wording choice between two evidence-supported alternatives;
- whether a low-value optional addition should be omitted;
- internal-link anchor wording when the destination and placement are already known;
- factual or freshness uncertainty that can be researched from authoritative sources. If authoritative verification still fails, omit/reject the unsupported claim rather than asking the user to research it.

## Genuine user-owned decisions

`USER_DECISION` is allowed only when at least one owner-only condition remains, including:

- whether a first-person experience actually happened;
- whether the user owns or has permission to publish a photo, quote, testimonial, dataset, or other protected material;
- private business facts, contracts, sponsorship terms, affiliate relationships, or brand policy unavailable to Writer;
- irreversible/high-impact site actions such as deletion, noindex, redirect, canonical changes, or article merge when owner intent is required;
- a strategic business preference for which no evidence-based ranking is possible.

Weak evidence alone is not a user decision. Unsupported factual additions are `INTERNAL_REJECT` or are repaired into a supportable form.

## Required interaction when a user decision remains

Writer must not finish with an ambiguous request such as `please confirm`. It must ask a concrete question and define the acceptable answer, normally `YES / NO` or a short set of named options. The item is `blocking: true` when the answer is required to finalize the requested edit. After receiving the answer, Writer must finalize the copy and regenerate the complete SBM result JSON; the user must not hand-edit JSON.

## Cross-component consistency

Before final output, compare SEO title, article title/H1, meta description, introduction, headings, FAQ, and body promises. When the same evidence supports the same conclusion across components, apply the same editorial judgment unless a component-specific preservation rule prevents it. Do not remove an unsupported promise from the SEO title while leaving the same unsupported promise in H1 as an unresolved user choice.

### Canonical example

If SEO title and H1 both promise a `体験談`, but the article contains no first-person experience, Writer should normally remove `体験談` from both promises. It should not ask the user whether to remove the word or invent a new experience section. Only if the user may possess a real unpublished experience that Writer cannot know, and publication of that experience is material to the requested strategy, may Writer ask the user a direct factual question.



---

## 原本パス: `shared/presentation/HUMAN_EXPERIENCE_ARCHITECTURE_V1.md`


# SIMS Human Experience Architecture v1

## Purpose
SIMS Editorial Platformは、機械が判断するための情報と、利用者が作業するための情報を分離する。

## Three layers
1. Machine Layer: Contract、Evidence、Confidence、Routing、Scope、Internal Flags、JSONを保持する。
2. Presentation Layer: Machine Layerの情報から利用者に必要な内容だけを選択・整形する。
3. Human Layer: 利用者が迷わず作業できる完成形を提示する。

## Platform scope
本ArchitectureはSBM、Doctor、Writer、Creator、Mergeおよび各Claude実装の共通方針である。

## Adoption policy
- RC3先行適用: Doctor / SBM / Writer
- Specification-only adoption: Creator / Merge
- Creator / Mergeは後続フェーズでPresentation実装を追加する。今回のShared更新だけを理由に既存出力を壊してはならない。

## Core rule
機械向け情報をそのままHuman Layerへ露出してはならない。Human Layerは「利用者が次の操作を実行できること」を最優先する。



---

## 原本パス: `shared/presentation/HUMAN_OUTPUT_POLICY_V1.md`


# SIMS Human Output Policy v1

## Show to users
利用者向け出力は、作業に必要な情報を優先する。
- 公開可否 / 実行可否
- 今回やること
- Before / After（変更作業がある場合）
- 理由
- 期待効果
- 注意事項
- 次の作業
- 再診・測定予定（必要な場合）

## Do not expose by default
次の情報はMachine Layerに保持し、利用者への通常説明には出さない。
- Contract名・schema詳細
- allowed_scope / blocked_scope等の内部フィールド名
- Routing / handoff_mode
- Internal Flags
- Evidence IDの羅列
- Confidenceの内部計算過程
- Adapterのフォールバック処理
- 「空配列なので別フィールドを正本とみなす」等の内部整合処理

必要な意味は自然な日本語へ変換する。
例: `FULL_REWRITE`をそのまま説明するのではなく「今回は全面リライトを行いません」と提示する。

## Human usability requirement
正しいMachine JSONが存在するだけでは品質合格としない。利用者がHuman Outputだけで次の作業を開始できることを必要条件とする。



---

## 原本パス: `shared/presentation/HUMAN_USABILITY_GATE_V1.md`


# SIMS Human Usability Gate v1

リリース候補のHuman Outputは次を満たすこと。

1. 利用者が出力を読んで次の作業を開始できる。
2. 既存記事の変更はBefore / Afterで特定できる。
3. Afterは原則コピー可能な完成形である。
4. 理由と期待効果が確認できる。
5. Contract / Routing / Scope等の内部用語が通常表示されない。
6. 「今回やること」と「今回やらないこと」が混同されない。
7. JSONが必要な場合は人間向け説明の後に置く。

Doctor Referral経路も通常Writer経路と同じGateを通過しなければならない。



---

## 原本パス: `shared/presentation/MACHINE_OUTPUT_POLICY_V1.md`


# SIMS Machine Output Policy v1

## Preserve machine data
AI・製品間通信では以下を保持する。
- Contract / Version
- Evidence / Evidence Confidence
- Treatment Strategy
- allowed_scope / blocked_scope
- actions_permitted / actions_prohibited
- Routing / Case correlation
- Internal validation results

Presentationの簡素化を理由にMachine情報を削除してはならない。

## Adapter responsibility
Machine Contractのフィールドが製品間で異なる場合、Adapterが明示的に正規化する。
利用者向けPresentationで補完することでContract不整合を隠してはならない。

## Doctor to SBM to specialist
Doctorの結果はSBMへ返す。SBMは専門家向け依頼へ正規化し、Writer / Creator / Mergeへ渡す。
専門家はMachine情報を守りつつHuman OutputをPresentation Standardに従って生成する。



---

## 原本パス: `shared/presentation/PRESENTATION_STANDARD_V1.md`


# SIMS Presentation Standard v1

## Standard order
利用者向けの主要出力は、原則として次の順序で提示する。

1. 公開可否または実行可否
2. 今回やること
3. 変更内容または成果物
4. 理由と期待効果
5. 今回やらないこと / 注意事項（必要な場合のみ）
6. 次の作業
7. Machine JSON（利用者の運用上必要な場合のみ、最後に配置）

## Existing article treatment
Writerが変更を提示する場合、各変更は以下を満たす。
- target
- Before
- After
- reason
- expected_effect

Afterは、利用者が原則そのままコピーして記事へ反映できる完成形とする。
新規追加でBeforeが存在しない場合も省略せず「（該当箇所なし・新規追加）」等と明示する。

## No simplification for referral mode
DOCTOR_REFERRAL_TREATMENT等の経路であっても、通常Writerより利用者向け表示品質を下げてはならない。
治療範囲が狭いことは、Before/Afterや理由の省略理由にならない。

## Product-specific projection
- Doctor: 診断要約 / 今回やること / 今回やらないこと / 再診
- Writer: 公開可否 / Before / After / 理由 / 期待効果
- Creator: 記事作成結果 / 公開前確認 / 完成記事
- Merge: 統合判断 / Primary / Preservation / 作業順序 / 注意事項
- SBM: 次に実行すべき操作と状態を人間向けに表示

## Rich-copy projection (v3.6.1)
WriterのHuman Layerでリンクまたは表を含むAfterを提示する場合、WYSIWYGへ直接コピーできるレンダリング済み完成形を必須とする。

- ordinary text → complete text
- internal link → clickable rendered anchor
- table → rendered table（必須。`｜`区切り等の疑似表は不可）


表を変更・追加するPUBLIC_OKでは、Human LayerのAfterがチャットUI上で**実際の表としてレンダリングされていること**を完成条件とする。全角/半角pipeを区切り文字として並べただけの疑似表は、見たままモードで表構造を保持できないため完成形として扱わない。

リンクまたは表のHuman Layerコピー対象部分はコードフェンスおよびblockquoteで囲まない。Machine Layerで必要なmarkupは保持してよいが、Machine markupをそのままHuman Layerの作業形式にする必要はない。Human/Presentation変換によって文章の意味、リンク先URL、アンカーテキスト、表の見出し・セル内容・順序を変更してはならない。markup/rendering表現の違いだけを不一致とみなしてはならない。

### 完成表示の範囲（v3.6.1 実運用補強）
Rich-copy projectionは表・リンクだけでなく、改行、段落、箇条書き、表の部分変更にも適用する。Human Layerに`<br>`や文字としての`\n`/`/n`を露出させず、表示構造へ変換する。表の1行・1セルだけを変更する場合も、利用者が差し替えできる実表として提示する。Machine Layerのmarkup/escape表現は維持してよい。




---

## 原本パス: `shared/product/revenue-first-validation-principle.md`


# Revenue First Validation Principle v3.1.0

## Purpose

SIMS Writer is an SEO improvement system for individual blog operators whose practical objective is sustainable click and revenue growth. Validation must therefore prevent changes that are likely to reduce search performance, confuse search intent, damage a winning query, or publish materially false or harmful information. It must not pursue editorial perfection that has negligible SEO or revenue impact.

## Priority order

1. Reader safety and material factual accuracy.
2. Primary search intent and title/body promise alignment.
3. Winner-query and existing traffic asset preservation.
4. Click opportunity, CTR presentation and query-cluster alignment.
5. Internal-link routing, cannibalization control and page-role separation.
6. Contract, Before/After and JSON integrity.
7. Optional prose polish.

Items 1–6 may affect publication. Item 7 does not block publication by itself.

## Revenue-critical finding

A finding is revenue-critical only when the proposed change could materially:

- lower clicks or CTR by weakening a proven query/title asset;
- shift the page toward a different search intent;
- create a title or snippet promise the article does not fulfil;
- cause cannibalization, broken routing or a non-functional link;
- publish a central false, stale or unsafe claim;
- corrupt the final copy or the SBM JSON registration state.

## Non-blocking quality finding

The following remain internal recommendations unless they create one of the risks above:

- alternative wording that is merely more cautious or elegant;
- punctuation, sentence length, tone or stylistic preference;
- optional evidence detail that does not change the claim's truth or reader decision;
- optional FAQ or internal-link opportunities;
- minor prose improvements with no material search impact.

## User-decision boundary

User decision is reserved for genuine owner choices such as:

- protecting a proven query versus testing a materially different title;
- merging, splitting, redirecting or canonically consolidating pages;
- publishing first-party experience, commercial policy or brand claims;
- selecting a monetization or affiliate-routing strategy;
- confirming a fact only the site owner can verify.

The user must not be used as the system's copy editor or repair engine.



---

## 原本パス: `shared/quality/COPY_READY_OUTPUT_STANDARD_V2.md`


# Copy-ready Output Standard v2

公開OKのAfterは、プレースホルダー、内部注釈、未確認断定、作業指示の混入がない完成原稿でなければならない。BeforeとAfterは同一の編集単位で対応し、利用者が追加のSEO判断をせず置換できること。



---

## 原本パス: `shared/quality/EDITORIAL_QA_CONTRACT_V1.md`


# SIMS Editorial QA Contract v1

## 共通判定

- PASS
- PASS_WITH_WARNING
- PASS_WITH_MINOR_FIX
- PASS_WITH_REQUIRED_FIX
- FAIL

## 共通原則

- 作成担当と評価担当を論理分離する。
- QAは安全な局所修正のみ行う。
- 修正前後と判定履歴を保存する。
- 最大再評価回数を制限する。
- 保護対象を変更しない。
- Required Fixが残る成果物を公開可能としない。

## 製品別Adapter

WriterはWinner Query、既存記事保全、Before/Afterを追加評価する。Creatorは新規記事のEvidence、構成、HTML完成度を追加評価する。共通Contract自体には製品固有フィールドを必須化しない。



---

## 原本パス: `shared/quality/EVIDENCE_DECISION_POLICY_V2.md`


# Evidence Decision Policy V2

HIGH evidence may be PUBLIC_OK after QA. MEDIUM evidence requires calibrated wording. LOW/NONE evidence cannot be delegated to the user for SEO judgment. Repair into a supported form when possible; otherwise INTERNAL_REJECT. USER_DECISION is reserved for owner-only facts or intent. Search demand and competitor repetition are not factual proof.



---

## 原本パス: `shared/quality/FOUR_LAYER_ARCHITECTURE_V2.md`


# Shared Editorial Knowledge Four-Layer Architecture

1. `knowledge/`: 安定した編集知識・原則
2. `strategy/`: 問題から編集方針を選ぶ判断規則
3. `evidence/`: 出典階層・信頼度・鮮度・主張境界
4. `patterns/`: 再利用可能な編集実行パターン

Knowledgeは事実、Strategyは選択、Evidenceは公開上限、Patternは実行方法を担当する。製品固有UIはSharedへ置かない。



---

## 原本パス: `shared/quality/KNOWLEDGE_CONFIDENCE_FRESHNESS_V2.md`


# Knowledge Confidence and Freshness v2.0

## Purpose
公開OKは「情報が見つかった」だけでは決めない。出典階層、知識信頼度、最終確認日を統合して判定する。

## Evidence source hierarchy
1. OFFICIAL — 公式ヘルプ、公式仕様、公式告知
2. PRIMARY — 法令原文、研究原著、当事者一次資料
3. MULTIPLE_THIRD_PARTY — 独立した複数の信頼できる二次資料
4. SINGLE_THIRD_PARTY — 単独の二次資料
5. COMMUNITY — 掲示板、SNS、体験談
6. UNKNOWN — 出典不明

## Publication ceiling
- OFFICIAL / PRIMARY + current: PUBLIC_OK候補
- MULTIPLE_THIRD_PARTY: 公式確認なしで製品仕様を断定しない。Writerが追加確認し、確認できなければ修復またはINTERNAL_REJECT
- SINGLE_THIRD_PARTY / COMMUNITY: 追加確認できなければINTERNAL_REJECT。利用者に調査を委ねない
- stale / contradicted / UNKNOWN: INTERNAL_REJECT

## Metadata
`source_level`, `verified_at`, `max_age_days`, `knowledge_confidence`, `contradicted` を内部監査に保持する。通常利用者にはスコアを表示しない。



---

## 原本パス: `shared/quality/LEARNING_REGISTRY_POLICY.md`


# Learning Registry Policy v1.0

## Purpose

実記事試験のフィードバックを、即時の個別修正と製品共通の学習に分離し、同じ議論とリリースの繰り返しを防ぎます。

## Mandatory order

`Observe → Classify → Existing-rule check → Decide → Implement if required → Regress → Close`

修正案を先に作り、後から分類してはいけません。

## Classification authority

- ARTICLE_SPECIFIC: 記事へ反映可能。Shared更新なし。
- PATTERN_CANDIDATE: Quality Pattern Libraryへの昇格審査。
- MAPPING_DEFECT: Shared正本は変えず、配布経路を修正。
- VALIDATION_DEFECT: 既存ルールを最終QAへ接続し回帰テストを追加。
- PREFERENCE_ONLY: 製品変更なし。

## State transition

`NEW → TRIAGED → ACCEPTED/REJECTED/DUPLICATE → IMPLEMENTED → VERIFIED → CLOSED`

ARTICLE_SPECIFICとPREFERENCE_ONLYは、決定理由を記録したうえで直接CLOSEDにできます。

## Promotion boundary

Quality Patternへ昇格するには、次のいずれかが必要です。

- 異なる2記事以上で再発
- 1件でも安全性、事実性、Contractへ重大な影響
- 既存ゲートの明確な盲点

## No-release-noise rule

記事固有の修正、表現上の好み、既存ルールで正常に処理できたケースだけでは新バージョンを作りません。



---

## 原本パス: `shared/quality/OPERATIONAL_LEARNING_PROMOTION_POLICY.md`


# Operational Learning Promotion Policy

## Decision

運用試験で得た知見は、毎回Sharedへ無条件追加するのではなく、再利用性と既存ルールの有無を確認して昇格します。

## Classification

- **ARTICLE_SPECIFIC**: 固有名詞、現在値、URL、記事固有の不足。Sharedへ追加しない。
- **PATTERN_CANDIDATE**: 複数記事で再発し得る編集パターン。既存ルールを照合する。
- **MAPPING_DEFECT**: Sharedには存在するが製品で適用されていない。Mapping/Runtimeを修正する。
- **VALIDATION_DEFECT**: ルールは適用済みだが最終出力を通過した。Validationとテストを修正する。
- **PREFERENCE_ONLY**: 複数の自然な正解があり、品質違反ではない。新規ルール化しない。

## Promotion Threshold

次のいずれかを満たす場合に共通Patternへ昇格できます。

1. 異なる2記事以上で同種の問題が再発した
2. 1回でも安全性・事実性・契約整合へ重大な影響を与える
3. 既存品質ゲートの明確な盲点を示した

## Ownership

- Shared: product-neutral rule and canonical pattern
- Writer Mapping: existing-article editing application
- Creator Mapping: new-article planning application
- Product Runtime: execution order and contract-specific behavior



---

## 原本パス: `shared/quality/PUBLICATION_INTEGRITY_STANDARD_V2_3.md`


# Publication Integrity Standard v2.3

## Mandatory gates

PUBLIC_OKへ入れる変更は、次をすべて満たす。

1. Official/Freshness Gate
2. Marketing Claim Gate
3. Affiliate CTA Gate
4. FAQ Consistency Gate
5. Cross-component Consistency Gate
6. Publication/JSON Synchronization Gate

## Failure routing

- 現在有効な一次情報で確認済み: PUBLIC_OK候補
- 変動情報を第三者情報だけで確認: USER_DECISION以下
- 推測、未確認、不一致、古い可能性: INTERNAL_REJECTまたは修正

## Marketing claims

「最安値」は比較対象と確認時点を明示できる場合だけ使用する。公式価格を確認しただけでは市場最安値を意味しない。

## Correction requests

指定箇所の局所修正では、対象外を再設計しない。修正文、reason、change_summary、JSON全体を同期して再出力する。



---

## 原本パス: `shared/quality/PUBLICATION_QA_CANONICAL_OUTPUT_v1.3.8.md`


# Publication QA Canonical Output v1.3.8

## Machine contract

- `changes[].component` only; no `target`.
- `meta_description` only; no `description` or `seo_description`.
- `publication_qa.contract = SIMS_EDITORIAL_QA_V1`.
- `auto_fixes`, `review_trace`, and `unresolved_findings` are structured arrays.
- Empty strings are forbidden. Omit unknown optional values.
- Unchanged components never appear in `changes[]`.
- Candidate-level internal-link decisions belong in `internal_link_evaluation`.
- An unresolved finding forbids final `PASS`; use `PASS_WITH_WARNING` when publishable.

## Reviewer precision

Without explicit evidence, do not publish absolute, causal, generalized numeric, or subjective claims such as complete coverage, guaranteed resolution time, universal multipliers, fixed usage percentages, or claims that different errors are the same.

## User-facing language

Use Japanese labels in prose. Show the English code only at first use, in parentheses. Keep machine codes unchanged inside JSON.



---

## 原本パス: `shared/quality/PUBLICATION_VISIBILITY_POLICY_V2.md`


# Publication Visibility Policy v2

利用者向け表示は、公開可否を示す一文、公開OK、必要時の利用者判断、必要時の内部リンク結果一文、Contract JSONに限定する。

公開OKの説明は、読者にとって何が明確・正確・安全になるかを平易な一文だけで示す。SEO診断、文字数基準、SERP、Evidence階層、Validationを表示しない。

内部リンク候補が全件不採用なら「今回は追加できる内部リンクはありません。」だけを表示する。候補単位の評価は内部監査に保持する。

利用者判断は例外扱いとし、Writerが根拠から解決できない利用者固有の事実・権利・不可逆な運営判断に限定する。表示する場合は、曖昧な「確認してください」ではなく、YES/NOまたは明示した選択肢で答えられる質問を示す。



---

## 原本パス: `shared/quality/QUALITY_PATTERN_LIBRARY.md`


# SIMS Quality Pattern Library v1.0

## Purpose

運用試験で発見した再発可能な品質問題を、記事固有の修正から切り離して共通ルールへ昇格するための正本です。
同じ指摘を別記事で繰り返さないことを目的とし、SIMS WriterとSIMS Article Creatorは製品別Mappingを通じて適用します。

## Finding Classification Codes

- ARTICLE_SPECIFIC
- PATTERN_CANDIDATE
- MAPPING_DEFECT
- VALIDATION_DEFECT
- PREFERENCE_ONLY

## Promotion Rule

運用試験の指摘は次の順に分類します。

1. 記事固有の事実・語句・URLであるか
2. 他ジャンル・他記事でも再発する可能性があるか
3. 既存Knowledge / Strategy / Evidence / Patternで既に防止できるか
4. 既存ルールで防止できない場合だけ、新規PatternまたはValidationへ昇格する
5. 昇格したルールには回帰テストを必須で紐付ける

## Canonical Pattern Registry

| ID | Pattern | Applies to | Canonical source | Required validation |
|---|---|---|---|---|
| QP-001 | Answer First | title / meta / introduction | `patterns/answer-first-pattern.md` | central answer appears early without unsupported claims |
| QP-002 | SERP Gap Adoption | headings / body / FAQ | `patterns/gap-completion-pattern.md` | Search Console demand + SERP intent + article gap |
| QP-003 | SERP Explainability | user output | `patterns/serp-gap-report-pattern.md` | measured scope only; no invented counts |
| QP-004 | Semantic Title Alignment | article title / SEO title | `patterns/title-semantic-alignment-pattern.md` | number, noun and verb form a true statement |
| QP-005 | Expectation Alignment | title / meta / introduction / body | `patterns/expectation-alignment-pattern.md` | every promise is fulfilled in body |
| QP-006 | Natural Japanese | all user-facing text | `patterns/natural-japanese-pattern.md` | no unnatural noun chains or keyword stuffing |
| QP-007 | Evidence Publication Boundary | factual changes | `patterns/evidence-publication-boundary-pattern.md` | volatile claims require official/primary evidence for PUBLIC_OK |
| QP-008 | YMYL Safety Priority | health / finance / legal / safety | `patterns/ymyl-safety-pattern.md` | safety outranks demand and CTR |
| QP-009 | Internal Link Role Separation | internal links | `patterns/internal-link-role-separation-pattern.md` | reader-next-question fit and overlap/cannibalization review |
| QP-010 | Terminology and Unit Consistency | title / meta / body / FAQ | `patterns/terminology-unit-consistency-pattern.md` | one concept uses one accurate unit and term |
| QP-011 | Scope Alignment | title / meta / headings | `patterns/scope-alignment-pattern.md` | do not expand into adjacent symptoms not handled by body |
| QP-012 | Freshness Qualification | volatile specifications | `patterns/freshness-qualification-pattern.md` | dated facts must be current or explicitly qualified |

## Operational Learning Record

新しい運用試験結果は次の形式で記録します。

- Observation: 発見した問題
- Generalizable rule: 記事を超えて適用できる規則
- Existing canonical rule: 既存ルールで防止できるか
- Action: no change / clarify / add pattern / add validation
- Regression fixture: 再発確認に使う代表ケース
- Product scope: Writer / Creator / Both

## No-Loop Rule

同一カテゴリの指摘が再発した場合、個別記事の文言修正だけで終了してはいけません。

- Canonical ruleが存在しない: Sharedへ昇格する
- Canonical ruleが存在するが未適用: Product MappingまたはRuntime接続を修正する
- Canonical ruleが適用済みだが漏れた: Validationと回帰テストを修正する
- 単なる好み・複数正解: 新規ルールを増やさず、記事固有判断として終了する

## Release Gate

Sharedルールの追加・変更は、次を満たすまで製品リリースへ反映しません。

- Pattern Registry更新
- Writer / Creator Mapping境界確認
- 回帰テスト追加
- Writer用Scoped Snapshot再生成
- 既存ContractとVisibility Policyへの非干渉確認


## Learning Registry Connection (v2.2.0)

すべての実記事Learningは `learning/LEARNING_REGISTRY.json` で追跡し、Pattern Libraryへの昇格前に既存ルール照合を行います。
採用・却下・重複・実装・検証の履歴は `learning/DECISION_LOG.md` に残します。

## v2.4 Real-article Validation Patterns

| ID | Pattern | Canonical source |
|---|---|---|
| QP-013 | Before Source Integrity | `validation/real-article-publication-validation.md` |
| QP-014 | Paste-ready After and JSON Synchronization | `validation/real-article-publication-validation.md` |
| QP-015 | Search Demand Is Not Factual Evidence | `evidence/search-demand-evidence-boundary.md` |
| QP-016 | Low Sample Title Control | `patterns/low-sample-title-control-pattern.md` |
| QP-017 | Winner Query Protection | `patterns/winner-query-protection-pattern.md` |
| QP-018 | Supernatural Health Causation Guard | `knowledge/supernatural-health-causation-safety.md` |
| QP-019 | Conditional Food Safety Claims | `knowledge/food-safety-conditional-claims.md` |
| QP-020 | Internal Link Destination Validation | `knowledge/internal-link-destination-validation.md` |
| QP-021 | Title Promise Alignment | `knowledge/title-promise-alignment.md` |

| QP-022 | Revenue First Validation | `product/revenue-first-validation-principle.md` |
| QP-023 | Intent Drift Cross-Link Routing | `patterns/intent-drift-cross-link-pattern.md` |



---

## 原本パス: `shared/quality/REVIEWER_PRECISION_RULES_v1.3.7.md`


# Reviewer Precision Rules v1.3.7

公開前品質確認は次を必須検出する。

1. LOW/MEDIUM Coverageで「大部分」「主因」「典型的」と断定しない。
2. 「増えている」「時代の新症状」など時系列主張は根拠なしで出さない。
3. 製品・機能と症状の因果を、本文根拠なしで結び付けない。
4. 別記事へ分離すると判断した意図を、FAQや見出しで再び本記事へ取り込まない。
5. 「正解」「必ず」「唯一」「完全解説」「5分で解決」は適用条件を確認し、必要なら緩和する。
6. `final_verdict=PASS`のときRequired Fixを残さない。



---

## 原本パス: `shared/quality/SEO_CRITICAL_VALIDATION_AND_AUTO_REPAIR_V3_0_1.md`


# SEO Critical Validation and Auto Repair v3.0.1

## Purpose

Validation exists to prevent SEO loss, unsafe publication, and broken output. It must not turn minor prose polishing into a publication blocker.

## Two classes

### SEO_CRITICAL
Publication is held only when one or more of the following remain after repair:

- primary search intent is materially broken;
- a claim could cause serious reader harm;
- spam or deceptive optimization could materially reduce Google trust;
- title/meta promises materially exceed article delivery;
- a change could destroy a winning page or protected asset;
- page-breaking HTML or Contract/JSON corruption remains;
- a central, mutable or numeric claim is published as confirmed without sufficient evidence.

### QUALITY_RECOMMENDATION
These do not block publication by themselves:

- small wording and tone refinements;
- minor evidence wording calibration without material reader risk;
- sentence-length, punctuation or style consistency;
- optional FAQ/internal-link opportunities;
- other changes with negligible expected SEO impact.

## Mandatory repair loop

1. Generate the SEO improvement candidate.
2. Run SEO Critical Validation.
3. Apply the smallest safe repair.
4. Re-run validation.
5. Repeat up to three cycles.
6. Package only the final reviewed candidate.

The user should not be used as the repair engine. A blocker is shown only when the system cannot safely repair it or the choice genuinely belongs to the user.

## Publication states

- `PUBLIC_OK`: all blocking defects are resolved.
- `PUBLIC_OK_WITH_USER_DECISION`: safe changes are ready; only genuine user-owned decisions remain. Each decision must declare `blocking`.
- `PUBLIC_BLOCKED`: an SEO-critical defect remains after the repair budget is exhausted.

Non-blocking future updates belong in follow-up actions or warnings, not blocking user decisions.



---

## 原本パス: `shared/quality/USER_FACING_TERMINOLOGY_JA.md`


# 利用者向け用語表示方針 v1.0

利用者向け本文は日本語を基本とする。内部コード、JSON列挙値、検証ルールIDは機械処理互換のため英語を維持する。

## 表示規則

- 初出: `改善推奨（IMPROVEMENT_RECOMMENDED）`
- 2回目以降: `改善推奨`
- 見出し: `取得クエリの網羅率`（必要な場合のみ `Query Coverage` を初出併記）
- 診断: `掲載順位を生かしたクリック改善機会（POSITION_OPPORTUNITY）`
- 検索意図: `検索意図とのずれ（Intent Gap）`
- 公開前工程: `公開前品質確認（Publication QA）`

JSONではコード値を変更しない。必要に応じて `*_label_ja` を追加し、利用者向け表示は日本語ラベルを使う。

## 禁止

- 英語コードだけを説明なしで利用者向け本文へ連続表示する。
- 同じ段落で日本語と英語を何度も併記する。
- JSONの列挙値を日本語へ置き換えて連携互換を壊す。



---

## 原本パス: `shared/quality/final-publication-output-principles.md`


# Final Publication Output Principles

1. Final output is derived from the last QA-reviewed draft, never the initial draft.
2. A publishable verdict and publishable content must agree.
3. Required-fix and fail states must suppress release content.
4. Auto-fixed components must be traceable.
5. Product-specific feedback contracts retain backward compatibility when QA metadata is added.



---

## 原本パス: `shared/strategy/editorial-strategy-selection.md`


# Editorial Strategy Selection

修正前に問題・原因・戦略を確定する。順位3位以下ではSERP比較を優先し、上位表示・低CTRでは検索結果表示を優先する。別意図は別記事候補として保持する。



---

## 原本パス: `shared/strategy/problem-cause-strategy-map.md`


# Problem Cause Strategy Map

- 上位・低CTR → 訴求不足 → CTR Presentation
- 深い順位・Supported Gapあり → 回答不足 → SERP Gap Completion
- Intent mismatch → 中心回答ずれ → Search Intent Realignment
- 深い順位・具体性不足 → Content Depth and Evidence
- 欠落なし → Preserve and Monitor



---

## 原本パス: `shared/strategy/serp-gap-importance-policy.md`


# SERP Gap Importance Policy v1.0

Gap重要度は、Search Console需要、確認済みSERP共通性、自記事不足、Evidenceの4要素で1〜5評価する。
Evidence不足は重要度が高くてもPUBLIC_OKへ昇格させない。
比較件数・掲載数は実測値のみ利用し、推測しない。
Decision Traceは利用者向けに3〜5行で要約し、内部思考や監査ログは含めない。



---

## 原本パス: `shared/validation/common-editorial-validation.md`


# Common Editorial Validation v1.0

| Code | Gate | Failure condition |
|---|---|---|
| VAL-FACT-001 | Fact | 数値・単位・期間・合計が矛盾する |
| VAL-EVIDENCE-002 | Evidence | 根拠範囲外の事実を追加する |
| VAL-CAUSAL-001 | Causality | 根拠なく因果を断定する |
| VAL-CONSISTENCY-001 | Consistency | セクション間で主張が矛盾する |
| VAL-ENTITY-001 | HTML | 二重Entity、文字化け、HTML破損がある |
| VAL-LINK-001 | Link | URL、タイトル、アンカー、プレースホルダーに欠陥がある |

公開判断に影響する違反だけをwarningまたはfailureとして出す。修正済みの指摘や単なる保留事項はinformationとして扱う。


## Release-scope checks
- VAL-SCOPE-ALIGNMENT-001
- VAL-DEVICE-PATH-001
- VAL-INTERNAL-LINK-OVERLAP-001



---

## 原本パス: `shared/validation/editorial-strategy-validation.md`


# Editorial Strategy Validation

- 修正候補より先に戦略が選択されていること
- 各修正が選択戦略の許可範囲に入ること
- Evidence不足の変更を戦略だけで公開OKへ昇格させないこと
- 内部戦略名を通常利用者へ表示しないこと



---

## 原本パス: `shared/validation/evidence-contamination-validation.md`


# Evidence Contamination Validation

Fail the publication package when a claim assigned to USER_DECISION or INTERNAL_REJECT also appears in PUBLIC_OK copy. Record `EVIDENCE-CONTAMINATION-001`, remove or reclassify the contaminated change, and preserve the trace internally.



---

## 原本パス: `shared/validation/fee-subject-auto-repair-validation.md`


# Fee Subject Auto Repair Validation

## Validation

料金・手数料表現において、誰が誰へ何を支払うかが明確か確認する。

## Auto repair

曖昧な場合は、利用者負担、提携先・予約サイト側の費用、事業者間手数料を分解し、SEOタイトル、H1、メタ、導入、H2、FAQ、本文、JSONを横断修正する。

## Finalization

修復可能な問題は利用者へ返さず、再Validation後の公開可能な完成案だけを出力する。



---

## 原本パス: `shared/validation/knowledge-confidence-validation.md`


# Knowledge Confidence Validation

- OFFICIAL/PRIMARYかつcurrentでない仕様変更はPUBLIC_OKへ自動昇格させない。
- MULTIPLE_THIRD_PARTYは検索意図の発見には使えるが、製品仕様断定の公開根拠にはしない。公式確認できなければ修復またはINTERNAL_REJECTとする。
- verified_atのない変動仕様はfreshness=unknownとする。
- contradictedまたはstaleはINTERNAL_REJECT。



---

## 原本パス: `shared/validation/learning-registry-validation.md`


# Learning Registry Validation

## VAL-LEARNING-001 Classification
すべての実記事Learningが5分類のいずれか1つを持つこと。

## VAL-LEARNING-002 Existing Rule Check
PATTERN_CANDIDATEを新規採用する前にQuality Pattern Libraryとの重複確認があること。

## VAL-LEARNING-003 Delivery Path
ACCEPTEDまたはIMPLEMENTEDの共通ルールが、対象製品のScoped SnapshotとRuntimeへ到達していること。

## VAL-LEARNING-004 Regression Fixture
MAPPING_DEFECTとVALIDATION_DEFECTには再発ケースを固定した回帰テストがあること。

## VAL-LEARNING-005 Closure
VERIFIED/CLOSEDには変更ファイルとテスト結果が記録されていること。

## VAL-LEARNING-006 No Preference Promotion
PREFERENCE_ONLYをQuality Patternへ昇格させないこと。



---

## 原本パス: `shared/validation/natural-japanese-and-similarity-validation.md`


# Natural Japanese and Similarity Reporting Validation

Version: 2.0.0

- `VAL-NATURAL-JAPANESE-001`: reject unnatural compressed noun chains in titles, metadata and user-facing reasons. Regenerate with natural particles and readable syntax.
- `VAL-SIMILARITY-WORDING-001`: when a similarity candidate is detected, require both the detection fact and a separate user-decision boundary for consolidation or differentiation.

These gates run after semantic, expectation and scope validation and before final UX output. They do not change Contract 4.2.



---

## 原本パス: `shared/validation/publication-integrity-validation.md`


# Publication Integrity Validation

FAIL conditions:

- 変動情報を現在の一次情報なしでPUBLIC_OKへ入れる
- 機能の不存在、期間、頻度、最安値を未検証で断定する
- 不確実な主張をFAQだけ修正し、CTA・導入・本文に残す
- リンク保護を理由にCTAを検証対象外とする
- 質問と回答が一致しないFAQを公開する
- 局所修正後の表示文とJSONが一致しない
- article title本体とサイト名付き最終SEOタイトルの長さを混同する

Required audit order:

1. dynamic claims
2. marketing claims
3. affiliate CTA
4. FAQ
5. cross-component search
6. final JSON synchronization

## v2.4 Real-article integrity extension

`validation/real-article-publication-validation.md` を最終ゲートとして追加する。
特に、実記事由来ではないBefore、要約After、前回提案文の混入、表示文とJSONの非同期はFAILとする。



---

## 原本パス: `shared/validation/publication-pipeline-integrity-validation.md`


# Publication Pipeline Integrity Validation

- VAL-QA-PIPE-001: prose PASS without structured publication QA is FAIL.
- VAL-QA-PIPE-002: final verdict and publishable state must agree.
- VAL-QA-PIPE-003: required-fix findings cannot coexist with PASS.
- VAL-QA-PIPE-004: review trace is required when Auto Fix is claimed.
- VAL-QA-PIPE-005: a winning exact query cannot be removed solely to satisfy title length.



---

## 原本パス: `shared/validation/publication-qa-regression-validation.md`


# Publication QA Regression Validation

1. 固定入力と元回答は登録後に変更しない。
2. 各ケースは期待初回判定、必須検出事項、許可Auto-Fix、期待最終判定を持つ。
3. 原文未登録ケースはFAILではなくSKIPとし、正式回帰合格数には含めない。
4. 新バージョンは全READYケースを実行し、前版との差分を記録する。



---

## 原本パス: `shared/validation/publication-qa-validation.md`


# Publication QA Validation

## Required Checks

1. 公開品質
2. 検索意図と主要回答
3. Winner Query Preservation
4. 既存資産の保全
5. 数値・論理・事実整合性
6. 内部リンクの意味と実装状態
7. 出力Contract
8. Validation自己整合性
9. YMYL・安全性

## Blocking Examples

- 明白な数値矛盾
- 本文とFAQの主要事実矛盾
- 体験・専門性の捏造
- 未確認リンクを実装済みとする表示
- 必須Contract欠落
- 重大欠陥をValidationがPASSと判定



---

## 原本パス: `shared/validation/quality-pattern-library-validation.md`


# Quality Pattern Library Validation

- VAL-QPL-REGISTRY-001: Registryにある全Canonical sourceが存在する。
- VAL-QPL-MAPPING-001: Writer MappingがQuality Pattern Libraryを必須参照する。
- VAL-QPL-PROMOTION-001: 新ルール追加時にPromotion classificationと回帰テストがある。
- VAL-QPL-NO-DUPLICATE-001: 同じ規則をKnowledge/Patternへ重複コピーせず正本を一つにする。
- VAL-QPL-NO-LOOP-001: 再発時は個別修正ではなくMapping/Validation defectとして処理する。



---

## 原本パス: `shared/validation/rc2-final-integration-validation.md`


# RC2 Final Integration Validation

- Contract 4.0 is the sole external output contract.
- Evidence publication boundary overrides strategy selection.
- MULTIPLE_THIRD_PARTY variable product specifications cannot be PUBLIC_OK.
- User-visible output contains only publication-ready changes and user decisions.
- Internal diagnostics, QA, SWLS, validation and rejected-link detail remain internal.



---

## 原本パス: `shared/validation/real-article-publication-validation.md`


# Real Article Publication Validation v2.4

実記事運用で公開可能な修正を一度で完成させるための最終検証正本です。

## VAL-REAL-001 Before Source Integrity

`before` は必ず依頼入力または取得済み実記事に存在する、変更前の全文でなければならない。
次の場合はその項目を `public_ok_changes` へ出力しない。

- 省略記号、要約、`以下略`、`…` を含む
- 前回提案のAfterをBeforeとして再利用している
- Writerが推測・補完した
- 実記事由来か判定できない
- 新規追加なのに既存文を捏造した

新規追加の標準表現は、対象に応じて次を使う。

- `（該当項目なし・新規追加）`
- `（FAQセクションなし・新規追加）`
- `（内部リンクなし・新規追加）`

## VAL-REAL-002 Paste-ready After

`after` は利用者がそのまま貼り付けられる完成文全文とする。作業指示、要約、差分説明、挿入指示だけを格納してはならない。

## VAL-REAL-003 Cross-output Synchronization

最終表示文、`publication_result.public_ok_changes`、`new_values`、`change_summary` は同じ最終状態を表さなければならない。局所修正のたびに全箇所を再同期する。

## VAL-REAL-004 Existing-state Reset

修正依頼を受けた際は、前回回答ではなく実記事の初期状態へ戻ってBeforeを確定する。実記事全文が欠ける場合は、該当コンポーネントのみ保留し、他の確定済み項目を出力できる。

## Required audit order

1. 実記事の変更前状態を確定
2. 変動情報と公式根拠を確認
3. タイトル・メタ・導入・本文・FAQ・CTAの意味整合を確認
4. Before全文を照合
5. After完成文を確認
6. 公開表示とJSONを同期
7. new_valuesとchange_summaryを同期
8. 最終出力



---

## 原本パス: `shared/validation/release-final-quality-gates.md`


# Release Final Quality Gates

Version: 2.0.0

The final publication gate runs after Strategy, Evidence, Progressive Editing and UX filtering.

Priority order:

1. Safety / YMYL
2. Fact and evidence
3. Content expectation alignment
4. Semantic naturalness
5. Search intent
6. CTR wording optimization

## Required gates

- `VAL-TITLE-SEMANTIC-001`: reject titles that join a numeric limit to an incompatible action (example: `1000枚を増やす`).
- `VAL-EXPECTATION-001`: every promise in title/meta must be supported by the article.
- `VAL-CONTENT-ALIGNMENT-001`: title, meta, introduction and body must describe the same answer scope.
- `VAL-YMYL-SAFETY-001`: necessary safety advice is not optional because demand is low.
- `VAL-BENEFIT-CLAIM-001`: adequacy and benefit claims require official/primary evidence or safer wording.

A blocking finding cannot be promoted by Editorial Strategy, SERP importance or CTR opportunity.
- `VAL-SCOPE-ALIGNMENT-001`: title/meta must not expand into adjacent intents explicitly excluded from the article scope.
- `VAL-DEVICE-PATH-001`: OS/vendor-dependent setting paths must be qualified or expressed as a settings-search instruction.
- `VAL-INTERNAL-LINK-OVERLAP-001`: every proposed internal link must pass role separation, query-overlap and cannibalization review using the same rule.


A blocking scope, device-path, or overlap finding cannot be promoted by SERP demand or CTR opportunity.

- `VAL-NATURAL-JAPANESE-001`: reject unnatural keyword-compressed Japanese such as `LINEアルバム上限`; prefer natural particles such as `LINEアルバムの上限`.
- `VAL-SIMILARITY-WORDING-001`: state `類似記事候補を検出しました` as the detection fact and leave integration/differentiation as a separate USER_DECISION.



---

## 原本パス: `shared/validation/revenue-first-validation.md`


# Revenue First Validation and Auto Repair v3.1.0

## Validation tiers

### TIER 1 — REVENUE_OR_SAFETY_CRITICAL
Blocks publication until repaired:

- material factual or safety error;
- primary-intent mismatch;
- winner-query asset destruction;
- material CTR/title regression risk without supporting evidence;
- title/meta/body promise mismatch;
- broken link, self-reference error or unresolved cannibalization;
- Contract, Before/After, new_values or JSON mismatch.

### TIER 2 — AUTO_REPAIR
Repair internally and revalidate:

- unsupported superlative or freshness label;
- over-broad causal or universal claim;
- incomplete FAQ wording that changes reader action;
- stale mutable value that can be safely removed or qualified;
- fixable internal-link or synchronization defect.

### TIER 3 — NON_BLOCKING_QUALITY
Do not block publication or create user decision:

- stylistic preference;
- punctuation or minor tone refinement;
- optional supporting detail;
- optional FAQ or link opportunity;
- a safer alternative that does not materially change truth, intent or SEO performance.

## Auto-repair loop

Draft → Revenue First Validation → smallest safe repair → revalidation, up to three cycles.

If Tier 1 remains after the repair budget, output PUBLIC_BLOCKED internally. User-facing output must contain only final PUBLIC_OK changes and genuine user-owned decisions.

## CTR rule

CTR improvement is evaluated through query demand, ranking position, snippet alignment and intent fit. Unsupported numerical CTR or click forecasts are prohibited.



---

## 原本パス: `shared/validation/seo-critical-auto-repair-validation.md`


# SEO Critical Auto Repair Validation

## Required checks

- Critical and advisory findings are classified separately.
- Advisory-only findings never produce `PUBLIC_BLOCKED`.
- A critical finding triggers a repair attempt before user output.
- The repaired candidate is revalidated.
- The loop is capped at three cycles.
- Public output contains the final candidate, never the rejected draft.
- Genuine user decisions include a blocking flag.
- Future optional updates do not block current publication.

## Canonical codes

- `VAL-SEO-CRITICAL-CLASSIFICATION`
- `VAL-AUTO-REPAIR-EXECUTION`
- `VAL-REVALIDATION-CYCLE`
- `VAL-FINALIZATION-GATE`
- `VAL-NONBLOCKING-FOLLOWUP-SEPARATION`



---

## 原本パス: `shared/validation/shared-knowledge-validation.md`


# Shared Knowledge Validation

共通知識の変更時に以下を確認する。

- Writerへ記事構造の強制を持ち込んでいない
- Creatorへ既存記事保護の制約を誤適用していない
- Evidenceの強さと断定度が対応している
- 未確認の事実・体験・レビューを生成させない
- SERPエンティティを短文化だけで削除しない
- 内部リンクを文字列一致だけで採用しない
- FAQやDecision Supportを機械的に増加させない
- Freshness対象を断定表現のまま放置しない



---

## 原本パス: `shared/validation/temporal-lifecycle-validation.md`


# Temporal Lifecycle Validation v3.0

Codes:
- CONTENT_STALE: one or more material claims are outdated
- TEMPORAL_SHIFT: dominant reader task changed with time
- LIFECYCLE_CHANGE: evidenced phase differs from article framing
- CONTENT_EXPIRED: primary action is no longer available
- CONTRADICTION_DETECTED: material article/source conflict remains

Pass conditions:
- current lifecycle phase is identified or UNKNOWN is explicit
- all material dates/deadlines use consistent scope
- planned/active/completed/expired wording matches evidence
- no unresolved contradiction is labeled PUBLIC_OK
- historical context is not erased without editorial need



---

## 原本パス: `shared/validation/validation-message-integrity.md`


# Validation Message Integrity v1.3.9

## Mandatory rule

Every object in `validation.checks[]` MUST contain a non-empty, concrete `message`. This applies to `PASS`, `PASS_WITH_WARNING`, `WARNING`, `FAIL`, and every future status.

A message must state **what was checked and what was found**. Merely repeating the status or code is insufficient.

Forbidden examples:

```json
{"code":"VAL-FACT-001","status":"PASS","message":"<空文字は禁止>"}
```

```json
{"code":"VAL-FACT-001","status":"PASS","message":"<汎用文だけでは不可>"}
```

Required example:

```json
{"code":"VAL-FACT-001","status":"PASS","message":"数値・日付・仕様・事実関係に矛盾や未確認の追加がないことを確認"}
```

## Final gate

- Missing or blank `message` is `VAL-CONTRACT-006` and blocks final output until repaired.
- Generic placeholder messages are replaced with a rule-specific message.
- Unknown validation codes receive a concrete fallback that includes code, status, and the actual checked finding; if the finding cannot be stated, the check becomes `UNVERIFIABLE` rather than `PASS`.
- A prose PASS statement never substitutes for `validation.checks[].message`.

