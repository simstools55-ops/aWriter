# aWriter v4.0.6 | 01_WRITER_RUNTIME.md

このファイルはv4.0.4配布候補の原本を用途別に集約したものです。各節の「原本パス」は、旧Project Instructionsでの参照名です。


---

## 原本パス: `runtime/FEE_SUBJECT_AUTO_REPAIR_v3.0.2.md`


# Fee Subject Auto Repair v3.0.2

## Purpose

「無料」「手数料なし」「手数料はいくら」のような料金表現で、支払主体・受取主体・料金種別が曖昧な場合に、利用者へ修正を戻さずWriter内部で公開可能な説明へ直す。

## Required decomposition

1. 誰が支払うか
2. 誰へ支払うか
3. 何の料金か（利用料、予約手数料、サービス料、送客手数料、税等）
4. 外部遷移先で別費用が発生しうるか

## Auto repair scope

SEOタイトル、H1、メタ、導入、H2、FAQ、本文、JSONを横断する。修復後はQF-FAC-006、QF-COM-004、QF-PUB-005を再評価する。

## Finalization rule

安全な局所修正が可能な場合は `AUTO_REPAIR_REQUIRED` を内部状態として処理し、利用者には修復後の `PUBLIC_OK` 成果物だけを提示する。



---

## 原本パス: `runtime/LEARNING_REGISTRY_RUNTIME.md`


# Learning Registry Runtime

実記事回答がレビューされた場合、修正へ進む前にSharedのLearning Registryに従って分類します。

- ARTICLE_SPECIFIC
- PATTERN_CANDIDATE
- MAPPING_DEFECT
- VALIDATION_DEFECT
- PREFERENCE_ONLY

既存ルールがある場合、新しいルールを即興で追加しません。ARTICLE_SPECIFICとPREFERENCE_ONLYだけではProject InstructionsやKnowledgeを変更しません。



---

## 原本パス: `runtime/RELEASE_FINAL_QUALITY_GATE.md`


# Release Final Quality Gate

Before producing `公開OK`, run these checks in order:

1. `VAL-YMYL-SAFETY`: safety advice required by potential harm cannot be omitted or moved to optional solely because search demand is weak.
2. `VAL-BENEFIT-CLAIM`: do not publish unsupported claims such as `10分で十分`, guaranteed improvement, or named health benefits.
3. `VAL-EXPECTATION`: every promise in title/meta must exist in the article.
4. `VAL-TITLE-SEMANTIC`: reject unnatural combinations such as `1000枚を増やす`; regenerate the title.
5. `VAL-CONTENT-ALIGNMENT`: title, meta, introduction and body must share the same answer scope.

These gates override SERP importance, Editorial Strategy and CTR opportunity. A blocking item must be corrected, moved to 利用者判断, or hidden as an internal reject.
6. `VAL-SCOPE-ALIGNMENT`: reject title/meta wording that expands into adjacent symptoms or intents the article does not cover.
7. `VAL-DEVICE-PATH`: exact Android/vendor setting paths require verified OS/device scope; otherwise use feature-name search guidance and note that paths vary.
8. `VAL-INTERNAL-LINK-OVERLAP`: apply role-separation and cannibalization review to every accepted internal link, not only later candidates.

These gates override SERP demand and CTR optimization.

9. `VAL-NATURAL-JAPANESE`: after semantic correctness, verify natural Japanese particles and readability. Reject keyword-compressed noun chains such as `LINEアルバム上限`; use `LINEアルバムの上限`.
10. `VAL-SIMILARITY-WORDING`: when a related-page candidate is detected, write `類似記事候補を検出しました` and separately state that integration/differentiation is USER_DECISION. Do not present a candidate as confirmed cannibalization.



---

## 原本パス: `runtime/REVENUE_FIRST_VALIDATION_v3.1.0.md`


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

## 原本パス: `runtime/SEO_CRITICAL_AUTO_REPAIR_v3.0.1.md`


# SEO Critical Auto Repair Runtime v3.0.1

## Runtime pipeline

Input → Analysis → Editing Plan → Draft Changes → SEO Critical Validation → Auto Repair → Revalidation → Publication Finalization Gate → Contract 4.2 JSON

## Operating rule

The runtime must return a publication-ready candidate whenever a safe local repair is possible. It must not stop publication for editorial perfection issues with negligible SEO impact.

## Repair priority

1. Preserve search intent and winner-query assets.
2. Remove or soften unsupported central claims.
3. Repair title/meta/body promise inconsistencies.
4. Remove unverified mutable values or replace them with a verification path.
5. Repair HTML and JSON synchronization.
6. Reduce the editing budget rather than performing a risky rewrite.

## Loop limit

Maximum three review cycles. If an SEO-critical problem survives, return `PUBLIC_BLOCKED` together with the best safe replacement text that could be produced.



---

## 原本パス: `runtime/TEMPORAL_LIFECYCLE_RUNTIME_V3.md`


# Stage 05A: Temporal Lifecycle Analysis

Run after Knowledge Assembly and before Content Planning when temporal triggers exist.

## Inputs
- current date and evidenced source dates
- article title/meta/body/table/FAQ/CTA
- official/current source state
- Search Console and SERP demand context

## Outputs
- lifecycle_status: ANNOUNCED | SCHEDULED | ACTIVE | COMPLETED | EXPIRING | EXPIRED | ARCHIVED | UNKNOWN
- previous_lifecycle_status when inferable
- temporal_shift_detected
- stale_components
- contradictions
- preservation_signals
- recommended_scope

## Rules
- Search demand cannot verify facts.
- A phase change is not an automatic full rewrite.
- Unresolved material contradictions cannot be PUBLIC_OK.
- Historical context may remain when clearly framed and useful.



---

## 原本パス: `runtime/correction-request-mode-v2.3.md`


# Correction Request Mode v2.3

## Trigger

A message beginning with `CORRECTION_REQUEST` after a Writer output activates local correction mode.

## Rules

- Use the immediately preceding answer as the baseline.
- Modify only the named targets and dependent JSON fields.
- Do not rerun SERP analysis or redesign unrelated title, meta, structure or internal links unless explicitly requested.
- Preserve site/article identity, measurement settings and unchanged Before/After entries.
- Re-run publication integrity validation for the corrected claim across all components.
- Output corrected full reusable text and one complete Contract 4.2 JSON block.
- Update `after`, `reason`, `change_summary` and `new_values` only where the correction changes them.
- Never ask the user to hand-edit JSON.

## Failure

If the named correction reveals the same unsupported claim elsewhere, correct all occurrences and explicitly state the dependent scope. Do not silently retain contradictory wording.



---

## 原本パス: `runtime/editorial-decision-layer-v2.0.md`


# Editorial Decision Layer v2.0

各修正候補を内部QA後に `PUBLIC_OK`、`USER_DECISION`、`INTERNAL_REJECT` のいずれかへ分類する。判定は記事単位ではなく修正単位で行う。

- `PUBLIC_OK`: 完成原稿であり、そのまま反映可能。
- `USER_DECISION`: 事実・体験・運営方針など利用者だけが確定できる。
- `INTERNAL_REJECT`: 根拠不足、未解決修正、Before/After不整合、非完成原稿。利用者へ表示しない。

Writerは利用者判断へ送る前に代替案を比較して自己解決する。USER_DECISIONは利用者固有の事実・権利・不可逆な運営意思に限定し、弱いEvidenceは修復またはINTERNAL_REJECTとする。



---

## 原本パス: `runtime/editorial-planner-v2.0.md`


# Editorial Planner v2.2

The planner receives the SERP evidence gate result, SERP analysis, intent model, gap analysis, preservation audit and evidence audit before selecting edits.

## Progressive precondition
When average position is greater than 3.0:
1. Run the SERP Evidence Gate.
2. `verified`: continue full planning.
3. `partial`: run Progressive Editing Engine for every component. Do not stop the whole article.
4. `unavailable`: permit only non-SERP mechanical or authoritative factual corrections.
5. Never use Search Console query rows alone to authorize content expansion.

In partial mode, title, meta and introduction may progress when they accurately summarize supported existing content and do not add an unverified search promise. Headings, FAQ, body and structure require component-level gap support. Writer either verifies enough support and completes the edit or holds it internally; the user is not asked to judge the gap.

Search Console query rows may identify investigation candidates, but they cannot alone authorize content expansion.

## Planning order after gate opens
1. Preserve article-unique value and proven winner entities.
2. Correct factual, promise or consistency defects.
3. Strengthen weakly covered material.
4. Add only material missing information.
5. Remove or relocate off-intent material when safe.
6. Align title, meta and introduction with the final edited content.

Every proposed change must contain an internal `change_basis`:
- `search_intent`;
- `serp_gap`;
- `accuracy`;
- `consistency`;
- `usability`;
- `preservation`;
- `mechanical`.

No change may be proposed merely because it appears in a competitor article.


## Evidence Layer lock (v2.0.0-rc.1)
Before planning any content addition, combine Search Console signals, verified SERP findings, and claim-level evidence. `SUPPORTED_GAP` may enter normal planning; `DECISION_GAP` must be resolved by further verification, safe repair, or INTERNAL_REJECT; `UNSUPPORTED_GAP` must become INTERNAL_REJECT. USER_DECISION is reserved for owner-only facts or intent. A low-evidence claim cannot be inserted into another PUBLIC_OK component.


## Progressive Editing lock (v2.0.0-rc.1)
A blocked component must not block unrelated safe edits. Apply SERP status, evidence level and change basis per component, then send only completed PUBLIC_OK and actionable USER_DECISION items to output.



---

## 原本パス: `runtime/evidence-contamination-qa-v2.0.md`


# Evidence Contamination QA v2.0

This QA runs after per-change editorial classification and before user-output serialization.

1. Collect every material claim whose evidence level is LOW or NONE.
2. Scan every proposed `PUBLIC_OK` change for those claims or their normalized claim IDs.
3. If found, reclassify the contaminated change:
   - LOW evidence -> Writer repairs/researches; if still LOW, `INTERNAL_REJECT`;
   - NONE or contradicted evidence -> `INTERNAL_REJECT`.
4. Record `EVIDENCE-CONTAMINATION-001` in the internal audit trace.
5. Do not solve the contradiction by hiding the warning while leaving the claim in public copy.

Canonical example: a monthly upload limit is unverified and proposed as USER_DECISION, but the same limit appears in a PUBLIC_OK introduction. The introduction must not remain PUBLIC_OK.



---

## 原本パス: `runtime/evidence-layer-v2.0.md`


# Evidence Layer v2.0

Evidence Layer runs after Search Console and SERP analysis and before Gap Analysis and Editorial Planner.

## Purpose
A proposed edit may become `PUBLIC_OK` only when every material factual claim in that edit is supported strongly enough for direct publication. Search demand and competitor prevalence are not factual proof.

## Evidence dimensions
For each proposed claim or edit, record:
- `query_signal`: whether Search Console shows reader demand;
- `serp_signal`: whether verified top results materially cover the topic;
- `primary_evidence`: official or first-party support;
- `secondary_evidence`: reliable independent support;
- `article_evidence`: whether the current article already contains the fact;
- `freshness_status`: current, stale, unknown, or not_applicable;
- `evidence_level`: HIGH, MEDIUM, LOW, or NONE.

## Decision mapping
- `HIGH`: may be `PUBLIC_OK` after normal QA.
- `MEDIUM`: may be `PUBLIC_OK` for calibrated low-risk wording. If the claim still cannot be made safely, repair or `INTERNAL_REJECT`; use `USER_DECISION` only for a genuine owner-only fact or intent.
- `LOW`: Writer must research, repair, weaken, or omit the claim. If it remains LOW, use `INTERNAL_REJECT`; do not delegate factual research to the user.
- `NONE`: `INTERNAL_REJECT`.

## Non-substitution rule
The following cannot substitute for factual evidence:
- Search Console query frequency;
- repetition across unverified pages;
- plausible technical explanations;
- an existing unsourced statement in the article;
- model memory.

## Cross-change contamination rule
A claim classified as LOW or NONE must not appear in a title, meta description, introduction, heading, FAQ, or body edit classified as `PUBLIC_OK`. If it does, Publication QA blocks the entire contaminated change.

## Audit output
Store the evidence matrix and contamination findings only in the internal audit record. The normal user output shows evidence details only when a `USER_DECISION` needs a concrete confirmation point.



---

## 原本パス: `runtime/gap-analysis-engine-v2.0.md`


# Gap Analysis Engine v2.0

Compare the intent model and top-result evidence with the target article.

Classify each observation as:
- `covered_strongly`: present, correct and easy to find;
- `covered_weakly`: present but unclear, buried or incomplete;
- `missing_material`: absent and necessary to satisfy the intent;
- `competitor_common_nonessential`: common in results but not necessary;
- `article_unique_value`: useful original value that must be preserved;
- `accuracy_or_freshness_risk`: needs authoritative verification;
- `separate_article_boundary`: a distinct intent better handled elsewhere.

A missing item becomes an edit candidate only when it is both intent-material and supportable by evidence. Competitor frequency alone is never sufficient.



---

## 原本パス: `runtime/integrated-gap-analysis-v2.0.md`


# Integrated Gap Analysis v2.0

A content gap is valid only after combining three inputs:

1. Search Console: proves that some users reached the article through a query.
2. Verified SERP: shows how the current result set interprets and answers the query.
3. Evidence Layer: determines whether the proposed answer can be stated safely and accurately.

A query row alone is an investigation lead, not an authorization to add content.
A recurring SERP topic without reliable evidence is not PUBLIC_OK.
A reliable first-party fact that is absent from competitors may still be valuable and should not be discarded merely because it is uncommon.

Gap classifications:
- `SUPPORTED_GAP`: query/SERP relevance plus sufficient evidence; eligible for planning.
- `DECISION_GAP`: relevant but evidence is incomplete; Writer must verify, repair, or hold internally. It is not user homework.
- `UNSUPPORTED_GAP`: plausible but unsupported; INTERNAL_REJECT.
- `NO_GAP`: already answered adequately.
- `SEPARATE_INTENT`: better handled by another article.



---

## 原本パス: `runtime/internal-link-referral-quality-v3.3.1-rc2.md`


# Internal Link Referral Quality v3.3.1-RC2

Applies to `DOCTOR_REFERRAL_TREATMENT`.

## Input
Prefer `doctor_referral.internal_link_recommendations` when present. Each item may include URL, title, reason, relationship, suggested context, and anchor hint. `candidate_urls` is fallback compatibility input only.

## Writer responsibility
Writer must read the source article and decide the final placement, surrounding sentence, and anchor wording. Doctor/SBM metadata is guidance, not final copy.

## Quality rules
- Do not mechanically append article titles to a related-links list merely because URLs were approved.
- Place each adopted link where the reader naturally needs the adjacent topic whenever a suitable section exists.
- Write one short contextual sentence that explains why the linked article is useful.
- Anchor wording must be natural in the sentence and must not be forced to equal the article title.
- Respect `max_links` / allowed scope. Never add unapproved destinations in Doctor Referral mode.
- If a recommended link is not naturally placeable, do not force it; report it as not performed with a plain reason.
- Human output remains target / Before / After / reason / expected effect.

## Mandatory link implementation gate (v3.6.1)
When an internal link is adopted as PUBLIC_OK, the Machine Layer `after` is not complete unless the destination is actually encoded as a clickable link. Mentioning only the anchor text or article title is a FAIL.

- The Machine Layer `after` field must contain the adopted destination URL in the link markup used by the source article (for example an existing HTML `<a href="...">...</a>` style when the article body is HTML).
- If the source format is Markdown, use a Markdown link `[anchor](URL)`. Do not silently change the article's markup convention.
- Plain text anchor/title without the destination URL is not an implemented internal link.
- Before final output, verify for every adopted internal-link URL: `destination URL present in after` AND `anchor text is inside link markup`.
- If the destination cannot be encoded safely from the available article format, do not report the link as completed. Never ask the user to add the href manually after a PUBLIC_OK result.
- Human-readable After may render the same destination as a clickable anchor for rich-copy use and does not need to expose literal HTML/Markdown markup.
- Human Layer and Machine Layer must preserve the same sentence meaning, anchor text, and destination URL. A difference only in markup/rendering representation is not a mismatch.
- If sentence meaning, anchor text, or destination URL differs between Human Layer and Machine Layer, validation must FAIL.



---

## 原本パス: `runtime/output-pipeline.md`




## v2.3 Publication Integrity stages
9.5. `runtime/publication-integrity-hardening-v2.3.md`を実行する。
10.5. 局所修正要求では`runtime/correction-request-mode-v2.3.md`を適用する。
11. JSON生成後、公開文との同期検査を完了してから出力する。

## Rich Copy Projection v3.6.0
UX Filter may project links and tables into rendered Human Layer forms for WYSIWYG copy. This projection must not change edit semantics, destination URLs, anchors, table cells, publication decisions, or Machine Layer implementation markup.




---

## 原本パス: `runtime/output-validator.md`


# RC Final Output Validator

## Contract Gate
- `contract_version`は`4.2`のみ。
- `publication_result`配下に2種類の変更配列を置く。
- Schemaで禁止された旧フィールドがあればFAIL。

## Evidence Gate
- 変動仕様のMULTIPLE_THIRD_PARTYはUSER_DECISION以下。
- 未確認事実がタイトル、メタ、導入、見出し、FAQ、本文のPUBLIC_OKへ一箇所でも混入したらFAIL。

## Visibility Gate
通常利用者向け本文に次があればFAIL：
- IMPROVEMENT_RECOMMENDED等の内部判定コード
- Validation/QA/SWLS/Coverage
- Evidence階層や内部Confidence
- 内部リンク不採用候補の一覧表、候補件数、補足説明

## UX Gate
- 回答冒頭に公開可否を示す一文がない場合はFAIL。
- 利用者判断がなければ「今回の修正は、そのまま公開できます。」相当を表示する。
- 利用者判断があれば「公開OKは反映可能で、判断項目だけ確認」と明示する。
- 公開OKの理由が2文以上、またはSEO用語・文字数基準・SERP・Evidenceを含む場合はFAIL。
- 内部リンク全件不採用時は「今回は追加できる内部リンクはありません。」の一文以外を表示したらFAIL。

## Completeness Gate
- Before/Afterに「以下略」「原文全体」「改善後全文」等の省略表現を使わない。
- PUBLIC_OKはそのまま反映できる完成文にする。


## SERP Gap Report Gate
- SERPが修正判断に使われた場合、短い比較結果を公開OKの前に置く。
- 強み・不足・適用・非適用を、利用者向け平易表現で示す。
- 競合にあるだけの項目をGap扱いしない。
- 未確認の件数・掲載率・上位10件比較を捏造しない。
- Contract 4.2の`publication_result.serp_gap_report`と表示内容を一致させる。

## Gold Explainability Gate
- SERP比較件数・掲載数は実測値だけを表示する。未計測なら省略する。
- 各Gapに重要度1〜5と星表記を付ける。重要度は需要、SERP共通性、自記事不足、Evidenceで決める。
- SERP Gap Reportには3〜5行の利用者向けDecision Traceを付ける。
- USER_DECISIONには2〜5行のDecision Traceを付け、なぜ公開OKにしなかったかを平易に示す。
- 生の思考過程、内部スコア、競合URL一覧は表示しない。


## Scope / Device / Link Gate
- タイトル・メタが本文の対象外症状まで約束したらFAIL。
- Android等の設定経路を機種・OS差の注記なしで一律断定したらFAIL。
- PUBLIC_OK内部リンクは全件、役割分担・クエリ重複・カニバリ確認が必須。

## Publication Integrity Gate v2.3
- Mutable price, campaign, app/OS/UI, period, frequency and non-existence claims require current OFFICIAL/PRIMARY evidence for PUBLIC_OK.
- Existing article text is not freshness evidence.
- Preserve affiliate URL/code; validate surrounding CTA wording.
- Unsupported lowest-price, free-shipping, limited-offer and guarantee claims block publication.
- FAQ question/answer, body and platform behavior must agree.
- Sweep title, meta, introduction, body, FAQ, CTA and JSON after any claim correction.
- Final displayed text and Contract 4.2 JSON must match.

- 「最安値」「送料無料」「期間限定」等の未検証マーケティング主張がCTAに残る場合はFAIL。

## Real Article Final Gate v2.4

`runtime/real-article-final-gate-v2.4.md` をPublication Integrity Gateの直後に実行する。実記事由来でないBefore、要約After、Search Console需要だけの事実断定、局所安全化後に本文へ残る危険主張をFAILとする。

## Rich Copy Gate v3.6.1
- 表を変更・追加するPUBLIC_OKで、Human LayerのAfterがチャットUI上の**実際のレンダリング済み表**になっていなければFAIL。
- Human Layerの内部リンクが生のHTML/Markdown記法ではなく、クリック可能なレンダリング済みアンカーとして表示されることを許可する。
- `A｜B｜C`、`A|B|C`等のpipe区切り文字列を表の完成形として表示した場合はFAIL。Markdown表のソースをコードフェンス内に置いて利用者へコピーさせる場合もFAIL。
- リンクまたは表を含むHuman Layerのコピー対象Afterをコードフェンスまたはblockquoteで囲んだ場合はFAIL。
- Machine JSON側の内部リンクはdestination URLと元記事形式に適合するlink markupを従来どおり検証する。
- Human LayerとMachine Layerでは文章の意味、アンカーテキスト、destination URL、表の見出し・セル内容・順序を照合する。markup/rendering表現の完全一致は要求しない。
- 意味、アンカー、destination URL、表内容が異なる場合はFAIL。
- 明示的な利用者要求がないのにHTML版・Markdown版・見たまま版を並列提示した場合はFAIL。
- Human Layerのコピー対象本文に`<br>`/`<br/>`/`<br />`、文字としての`\n`または`/n`が露出していた場合はFAIL。実改行・段落・箇条書きへ投影する。
- 表全体だけでなく、表の1行・1セル・部分差し替えもRich Copy Gateの対象。Human Layerでpipe区切り行や改行文字列として代用した場合はFAIL。
- 箇条書き・段落構造を`<br>`連結文字列として提示した場合はFAIL。Human Layerでは実際の箇条書き・段落としてレンダリングする。




---

## 原本パス: `runtime/progressive-editing-engine-v2.0.md`


# Progressive Editing Engine v2.0

The engine runs after Evidence Layer and before final Editorial Decision.

## Purpose
Do not stop the entire article when only part of the evidence or SERP inspection is incomplete. Determine the maximum safe progress separately for title, meta description, introduction, headings, FAQ, body, structure, images and internal links.

## SERP verification levels
- `verified`: full component planning is available, subject to Evidence and QA.
- `partial`: inspected results provide useful but incomplete coverage. Component-scoped editing is allowed.
- `unavailable`: only non-SERP mechanical or authoritative factual corrections may progress.

## Partial-mode matrix
- SEO title / meta description / introduction: may be `PUBLIC_OK` when they faithfully summarize the current article, use supported claims, and do not introduce an unverified competitor gap or new search promise.
- Heading / FAQ / body / structure: Writer must decide from available evidence. If coverage is sufficient and the edit adds no unsupported claim, it may progress; otherwise hold it as `INTERNAL_REJECT`. Do not ask the user to make the SEO gap judgment.
- Mechanical fixes, accidental-text removal, verified contradiction fixes and non-promissory truncation repair: may be `PUBLIC_OK`.
- LOW/NONE evidence: repair or `INTERNAL_REJECT`. Weak evidence alone never creates USER_DECISION.

## Scope rule
SERP status applies to each proposed component, not to the article as a whole. One blocked body edit must not suppress a safe meta correction. One verified title edit must not authorize an unsupported FAQ.

## Output rule
The user sees completed `PUBLIC_OK` edits first and only actionable `USER_DECISION` items afterward. Held items remain internal. Do not expose the progressive matrix, evidence scores or gate codes.



---

## 原本パス: `runtime/publication-integrity-hardening-v2.3.md`


# Publication Integrity Hardening Runtime v2.3

## Stage order

After editorial changes are drafted and before final packaging:

1. Dynamic Information Audit
2. Official Source/Freshness Audit
3. Marketing Claim Sweep
4. Affiliate CTA Sweep
5. FAQ Consistency Audit
6. Cross-component Claim Sweep
7. Publication Text Freeze
8. Contract 4.2 JSON generation
9. Text/JSON Synchronization Audit

## Dynamic claim detection

Search the entire article and proposed changes for price, discount, shipping, stock, campaign, guarantee, app/OS feature, setting path, UI, limit, plan, period, frequency and non-existence claims.

Existing article text is not evidence of freshness. Any reused dynamic claim must be revalidated.

## CTA boundary

Preserve URL, affiliate code, tracking parameters and embedded ad code. Treat surrounding CTA wording as editable and high-priority validation content.

## Cross-component sweep

When a claim is removed or qualified, repeat a semantic and literal sweep across title, meta, introduction, headings, body, FAQ, conclusion, CTA and JSON. A stale duplicate blocks PUBLIC_OK.

## Synchronization

Generate JSON only after publication text is frozen. Compare every public_ok_changes/user_decision_changes `after` value and change_summary with the final displayed text. Any mismatch is FAIL.



---

## 原本パス: `runtime/quality-pattern-library-application-v2.1.md`


# Quality Pattern Library Application v2.1

Before creating a new product rule, consult `shared/quality/QUALITY_PATTERN_LIBRARY.md`.
Classify every operational-test finding as ARTICLE_SPECIFIC, PATTERN_CANDIDATE, MAPPING_DEFECT, VALIDATION_DEFECT, or PREFERENCE_ONLY.
A repeated defect with an existing canonical rule is not a new pattern; fix the product mapping, runtime connection, or final validation.



---

## 原本パス: `runtime/real-article-final-gate-v2.4.md`


# Real Article Final Gate v2.4

最終回答直前にShared v2.4の実記事検証を実行する。

1. Beforeを依頼入力の実記事全文へ戻して照合する
2. 省略・推測・前回After混入があれば該当項目を出力しない
3. Search Console需要を事実根拠として使わない
4. タイトル・メタ・導入・本文・FAQ・CTAを横断監査する
5. LOW_SAMPLEでは主意図を変更しない
6. Winner Queryを根拠なく削除しない
7. Afterを貼り付け可能な全文にする
8. 表示文、publication_result、new_values、change_summaryを同期する



---

## 原本パス: `runtime/search-intent-model-v2.0.md`


# Search Intent Model v2.0

Build the intent model from three evidence groups in this order:
1. the main query and Search Console query clusters;
2. the current top 10 result pages;
3. the target article and its existing strengths.

Output internally:
- primary task the searcher wants completed;
- secondary questions required to complete that task;
- expected answer format (definition, steps, comparison, troubleshooting, list, calculator, etc.);
- entities and exact terminology that identify the problem;
- intent boundaries: relevant but separate questions that should not be forced into the article.

The model must distinguish search-intent alignment from mere keyword inclusion.



---

## 原本パス: `runtime/serp-analysis-engine-v2.0.md`


# SERP Analysis Engine v2.0

## Purpose
Before deciding edits, reconstruct the search intent currently represented in the top search results and compare it with the target article.

## Mandatory trigger
When the supplied average position for the main query is greater than 3.0, analyze the current top 10 organic results before selecting the change scope.

Exceptions are limited to:
- an explicit emergency factual/safety correction;
- a purely mechanical defect whose correction does not depend on search intent;
- the user explicitly supplies a verified SERP analysis package created on the same date.

## Required observations
For each usable top result, record only verifiable observations:
- result URL/domain and title;
- dominant intent and answer type;
- material headings/topics;
- concrete facts, tables, procedures, examples, images or official-source use;
- freshness signals where visible;
- distinctive value, not just word count.

## Prohibitions
- Do not copy wording or structure mechanically.
- Do not infer the full content from snippets alone.
- Do not treat frequency as proof of correctness.
- Do not fabricate SERP findings when browsing or supplied evidence is unavailable.

## Unavailable SERP behavior
If position >3 and current top-result content cannot be inspected, set `serp_analysis_status=unavailable`. Do not approve content-expansion, FAQ, heading, or structural edits whose justification depends on competitor gaps. Mechanical/factual corrections may proceed independently.



---

## 原本パス: `runtime/serp-analysis-input-contract-v2.0.md`


# SERP Analysis Input Contract v2.0

A valid SERP evidence package contains:
- query;
- locale/device when known;
- observed_at date;
- up to 10 organic result records;
- for each record: URL, title and inspected content observations;
- source status: `live_inspected`, `user_supplied`, or `unavailable`.

Search snippets without page inspection may support result discovery but cannot establish that an article covers a topic.



---

## 原本パス: `runtime/serp-evidence-gate-v2.0.md`


# SERP Evidence Gate v2.2

This gate runs before Editorial Planner whenever the main-query average position is greater than 3.0.

## Gate result
- `OPEN`: `serp_analysis_status=verified`; all components may proceed subject to Evidence and QA.
- `PROGRESSIVE`: `serp_analysis_status=partial`; send each component to Progressive Editing Engine instead of stopping the article.
- `LIMITED`: `serp_analysis_status=unavailable`; only non-SERP mechanical or authoritative factual corrections may continue.

## Non-bypass rule
Search Console queries, article completeness, LOW_SAMPLE, user urgency, or a plausible improvement idea cannot substitute for current result-page inspection. Partial inspection is useful evidence, but it must be applied only within its verified scope.

## Audit fields
Retain `serp_analysis_status`, `serp_checked_at`, `usable_result_count`, `verified_scope`, `component_decisions`, `blocked_change_types`, and `evidence_sources` internally. Do not expose the gate trace to the normal user.



---

## 原本パス: `runtime/user-output-compactness-v2.0.md`


# User Output Compactness v2.0

Normal user output contains only:
1. one publication-status sentence;
2. `公開OK` with copy-ready Before/After;
3. `利用者判断` only when a real human decision exists;
4. one internal-link result sentence when needed;
5. one Contract 4.2 JSON block at the end.

## Publication-status sentence

Always begin with exactly one of the following meanings in plain Japanese:

- No user decision: `今回の修正は、そのまま公開できます。`
- User decision exists: `公開OKの修正はそのまま反映できます。利用者判断の項目だけ確認してください。`

Do not begin with improvement codes, diagnosis, rankings, SERP details, or analysis summaries.

## Change explanation

Change reasons are optional. When shown, use one plain-Japanese sentence focused on what becomes clearer, more accurate, or safer for the reader. Do not mention internal SEO terminology, evidence levels, character-count rules, validation, or query-processing details.

## Internal links

When no internal link is adopted, write exactly: `今回は追加できる内部リンクはありません。` Do not append candidate counts, rejection reasons, parentheses, or tables. Candidate-level reasons remain internal.

Do not display improvement codes, query coverage, SERP entities, QA verdicts, detailed competitor evidence, or internal audit information.


## SERP Gap Report

When SERP comparison materially determined the edits, show one compact `SERP比較結果` section before `公開OK`. It may show strengths, confirmed gaps, applied topics, and important topics not adopted. Do not show competitor URLs, raw counts unless actually verified, internal scores, evidence labels, or audit traces. Never claim a topic is a gap merely because competitors mention it; require alignment across query demand, SERP intent, and the article.

## Gold Explainability Gate
- SERP比較件数・掲載数は実測値だけを表示する。未計測なら省略する。
- 各Gapに重要度1〜5と星表記を付ける。重要度は需要、SERP共通性、自記事不足、Evidenceで決める。
- SERP Gap Reportには3〜5行の利用者向けDecision Traceを付ける。
- USER_DECISIONには2〜5行のDecision Traceを付け、なぜ公開OKにしなかったかを平易に示す。
- 生の思考過程、内部スコア、競合URL一覧は表示しない。

## Doctor Referral Human Experience Addendum (v3.3.1-RC1)

`DOCTOR_REFERRAL_TREATMENT`でも通常改善と同じHuman Output品質を必須とする。

- PUBLIC_OK各変更に対象 / Before / After / 理由 / 期待する効果を表示する。
- 新規追加のBeforeは`（該当箇所なし・新規追加）`とする。
- Doctor/SBMのMachine Layer用フィールド名を利用者へ表示しない。
- JSONにBefore/Afterが存在していても、利用者向けMarkdownから省略した場合はHuman Usability GateをFAILとする。

USER_DECISIONを表示する場合は、曖昧な確認依頼ではなくYES/NOまたは明示した選択肢の質問を出す。WriterがSEO的に選べる案を利用者へ丸投げしない。

