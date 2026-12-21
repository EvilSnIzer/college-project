# 10 — Draft Academic Research Proposal (Deliverable 10)

> **Status: conditional proposal, not final thesis report.** Submission should follow
> supervisor approval of the research gap and data plan (validation gates in `09`).
> The contribution is a hypothesis, not a novelty assertion.
>
> **Phase-0 update (21 Dec 2026): the FinConsist implementation/evaluation proposal
> below is superseded and should not be submitted.** The broad research gap failed the
> initial validation, and an implementation-centered empirical study conflicts with the
> college's secondary-research-only requirement. Read `docs/18-gap-validation-findings.md`.
> A new secondary-study proposal must follow only after its topic and gap are validated.

## Working title (within college's 12-word limit; secondary-research scope)

**AI Methods for Verifying Financial Disclosure Inconsistencies: A Secondary Study**

Word count: 10. The final title must reflect the validated research scope and actual work. The college brief says the project is based on secondary research; therefore this title describes an investigation and recommendation, not a claim that a software system has already been implemented or experimentally validated.

## Abstract

Financial disclosures combine narrative statements, tables, footnotes and year-over-year comparisons. A statement and a displayed value may appear to conflict even when they refer to different periods, scopes, units or accounting bases. Existing long-context LLMs remain imperfect at internal inconsistency detection, while a recent quantitative–narrative verification prototype demonstrates deterministic checks only with manually normalised input records. This proposal investigates whether a hybrid system can improve automated detection of numeric/temporal disclosure inconsistencies by combining layout-aware evidence extraction, context-aware entity/metric/period alignment, rounding-aware arithmetic checks, and evidence-linked abstention. The system will process a bounded corpus of public annual reports and compare against (i) LLM-only long-context prompting, (ii) vanilla RAG, (iii) deterministic verifier using gold evidence records, and (iv) full automatic pipeline. Evaluation will separate extraction, alignment, verdict, evidence-span, and end-to-end performance, stratified by document length and conflict type. No claim is made that a discrepancy proves fraud, materiality, or investment relevance. The expected contribution is an empirically evaluated, reproducible non-oracle verification workflow; it will be retained only if supervisor-led product, patent and literature validation confirms an unresolved research question.

## 1. Background and significance

Financial reports contain claims expressed in prose and tables, with units, segment
boundaries, comparative periods and rounding conventions. A mismatch can arise from
simple error, restatement, omitted context, extraction failure or genuinely conflicting
information. Human review is valuable but expensive. FIND (ACL 2026) evaluates LLMs
on long documents containing expert-inserted inconsistencies and finds the best model
recovers 64% in the paper's reported evaluation; results degrade with document length.
QN-Check (Research Square preprint, Dec 2026) formalises claim-fact context fields and
rounding-aware checks but its controlled study uses manually normalised inputs. The
proposed work investigates the extraction/alignment gap between those lines of work.

India is relevant because listed companies publish annual reports and BRSR disclosures,
and SEBI defines mandatory BRSR reporting and a phased BRSR Core assurance glidepath.
This project begins with ordinary financial metrics; BRSR is a future extension, not
part of the MVP.

## 2. Problem statement

Given one or more public financial report PDFs, automatically identify pairs of
quantitative claims that plausibly refer to the same underlying metric, entity, period,
scope, unit and accounting basis; assess whether their values are compatible under
reported precision; and return a calibrated, auditable verdict with source evidence.
Current evidence suggests two weaknesses: long-context language models miss many
internal inconsistencies, while deterministic verification depends on clean structured
inputs. It remains to be established whether a full automatic hybrid pipeline improves
over simpler baselines under realistic extraction errors.

## 3. Research gap (provisional)

- **Established:** Long-report inconsistency is measurable; evidence spans are useful;
  context gating and rounding matter; financial RAG does not uniformly benefit from
  GraphRAG; extraction errors remain a major weakness.
- **Unresolved:** End-to-end automatic extraction + temporal comparability + deterministic
  verification with explicit abstention, evaluated on public real reports and controlled
  perturbations, with component-level failure attribution.
- **Gap class:** Architecture + evaluation/reliability + data/annotation.
- **Evidence:** FIND (ACL 2026); QN-Check (preprint Dec 2026); financial GraphRAG
  comparison (FinNLP 2025); FinanceBench (arXiv 2023); full matrix in `04`.
- **Uncertainty:** Product/patent landscape not exhaustively searched. Do not use
  “first”, “novel” or “no one has” until validation gates pass.

## 4. Research questions

**RQ1.** Can automatic layout-aware extraction recover numeric claims and their
context fields (metric, entity, period, scope, unit, basis) from selected filing PDFs
with sufficient precision for verification?

**RQ2.** Does temporal KG alignment improve the precision/recall of identifying
comparable evidence pairs over lexical and embedding-only matching?

**RQ3.** Does a deterministic rounding-aware numeric verifier with a four-way verdict
improve end-to-end accuracy and reduce unsupported contradictions versus LLM-only
and vanilla RAG baselines?

**RQ4.** How do document length, table/text location, rounding precision, extraction
confidence and conflict type affect error rates and abstention?

## 5. Hypotheses (falsifiable)

- **H1:** KG-aware context alignment will improve comparable-pair F1 over lexical and
  embedding-only matching on an expert-labelled sample. Null: no improvement.
- **H2:** On cases with correctly extracted values and context, deterministic interval
  checks will achieve higher numeric-verdict accuracy than direct LLM arithmetic.
- **H3:** The full pipeline will improve evidence-grounded precision or recall over
  long-context LLM and vanilla RAG baselines at a pre-registered operating point, but
  may have lower coverage due to abstention.
- **H4:** Long documents and table/footnote dependencies will reduce recall; explicit
  context/abstention will lower false contradiction rate on non-comparable cases.

No target improvement is asserted before measurement. Do not promise a performance
percentage in the thesis proposal.

## 6. Objectives

1. Define a numerical disclosure claim schema and annotation protocol.
2. Build PDF extraction preserving page, table, row/column headers, units and span coordinates.
3. Link claims across sections/years with temporal entity/metric context.
4. Implement interval arithmetic and verdict/abstention policy.
5. Evaluate component and end-to-end baselines with reproducible splits.
6. Quantify errors, costs, human adjudication agreement and limitations.

## 7. Related work (concise synthesis)

- **Inconsistency:** FIND (Lovering et al., ACL Findings 2026) defines evidence-span
  inconsistency in long docs; single-document benchmark includes expert-seeded cases.
- **Numeric claim verification:** QN-Check (preprint, Research Square, Dec 2026) uses
  structured context, rounding intervals and abstention; oracle-input result is not an
  end-to-end extraction evaluation.
- **Document QA:** FinanceBench (Islam et al., 2023 preprint) shows limitations of
  tested models; TAT-QA / FinQA evaluate hybrid/table arithmetic, not contradiction
  verification itself.
- **Graph retrieval:** GraphRAG (Edge et al.) supports global synthesis but has indexing
  cost. Financial narrative work (Shukla et al., FinNLP 2025) finds naïve RAG stronger
  on reported summarisation measures; FinConsist therefore uses graphs only for
  entity/metric/period links and tests whether this helps.
- **Financial fact-checking:** FMDLlama and FinFact address claim verification using
  contextual evidence, but not internal quantitative consistency between disclosures.
- **Disclosure standards:** SEBI BRSR circular creates an adjacent India application;
  not used to infer errors or fraud.

## 8. Methodology

### 8.1 Design

Design-science prototype + controlled comparative experiments. Pre-register corpus
selection, annotation rules, splits, baselines, primary metrics and stopping criteria
before final test evaluation. Split by issuer and fiscal year to prevent company/report
leakage. Use only public documents and respect terms/licences.

### 8.2 Claim schema

`claim_id, issuer_id, metric_id, metric_surface, value, unit, currency, period_start,
period_end, comparison_period, scope/segment, accounting_basis, statement_type
(historical/forecast), source_doc, page, table/cell or character span, extractor_confidence`.
Unknown fields remain null; do not silently infer.

### 8.3 Verification policy

Map displayed decimals to an interval of values compatible with stated rounding. Compare
only when entity, metric, period, scope, unit and basis are compatible. Output:
- `SUPPORTED`: available compatible evidence is numerically consistent.
- `CONTRADICTED`: available compatible evidence decisively conflicts.
- `NOT_COMPARABLE`: one or more context dimensions differ.
- `UNRESOLVED`: extraction/evidence/interpretation insufficient.
A `CONTRADICTED` verdict is not a fraud/intent/materiality finding. Forecasts are not
compared with realised history absent an explicit target-period contract.

### 8.4 Models and system components

- Parsing: PyMuPDF text/spans + pdfplumber/Camelot/Docling table candidate; evaluate
  native digital PDFs first, no scanned documents in MVP.
- Extraction: rule/XBRL-assisted extraction baseline; structured LLM or fine-tuned
  encoder/decoder for metric, context, values; constrained JSON schema + source spans.
- Alignment: canonical metric dictionary + entity ID + deterministic context gates;
  compare exact, lexical, embedding, and KG approach.
- Retrieval: vector/keyword for candidate spans; graph neighborhood for temporal/entity
  links; only include GraphRAG if an ablation supports it.
- Verifier: Python Decimal interval engine; no generative model computes final arithmetic.
- Optional fine-tuning: LoRA only if labelled data supports enough supervised examples;
  otherwise evaluate prompted extraction and smaller encoder baseline. Avoid model
  training simply to claim AI.

### 8.5 Data engineering

Ingest PDF + source URL + retrieval date + hash; preserve immutable raw documents;
normalise text/tables; store report/claim/evidence edges in SQLite/PostgreSQL first,
Neo4j optional; vector index for retrieval; each output logs model/version/prompt/data
hash. Avoid introducing Kafka/Spark for a static corpus.

### 8.6 Safety and governance

Read-only; no buy/sell/price outputs. Private documents excluded from MVP. Encryption
at rest for annotations; remove personal data; least-privilege; rate limits; prompt
injection treated as document text, not instruction. Human reviewer approves all flags.

## 9. Experimental design

### Data

Pilot 20 reports from public BSE/NSE or SEC EDGAR. For broader reproducibility, use
FIND only subject to dataset terms, QN-Check's cited reports/input if released, and
FinanceBench/FinQA/TAT-QA for component QA tests (not as if they were inconsistency
labels). Build a small expert-annotated sample and controlled perturbation suite.

### Baselines

B0: Keyword/rule/XBRL consistency rules.
B1: Long-context LLM with a fixed prompt (FIND-style).
B2: Vanilla vector RAG + LLM verdict.
B3: Deterministic verifier with oracle claims/evidence (upper bound; QN-Check-like).
B4: Automatic extraction + lexical/embedding matching + deterministic verifier.
B5: Full temporal KG + hybrid retrieval + verifier + abstention.

### Metrics

Extraction: field exact-match and span IoU/F1. Alignment: pair precision/recall/F1.
Verdict: macro-F1, per-class precision/recall, contradiction precision at fixed review
budget, coverage-risk curve, abstention rate. Evidence: source-span precision/recall
and citation correctness. Calibration: Brier/ECE for confidence if probabilities are
calibrated. Numeric: exact compatible/contradicted decision by rounding policy.
Operational: per-document runtime, token/API cost, failure rate. Report 95% bootstrap
confidence intervals where sample size permits; don't overstate underpowered results.

### Ablations and robustness

Remove TKG; remove deterministic verifier; disable rounding; remove context gating;
text-only vs tables; short vs long; native vs extraction-noisy PDF; perturb rounding,
units, fiscal years, scope; distractor evidence; hallucinated but fluent claims;
restatement and forecast cases. Measure adversarial prompt-injection resilience.

### Human review

Two annotators (at least one finance/accounting-informed reviewer) adjudicate a subset;
report Cohen's kappa or Krippendorff's alpha appropriate to label type, disagreements
and resolution. No claims about population prevalence from a convenience sample.

## 10. Expected contribution and outcomes

Potential contribution: a validated non-oracle end-to-end architecture and evaluation
protocol that identifies when numeric comparisons are safe, unsafe or unresolved.
Expected *outcomes* are hypotheses only: fewer false conflict alerts than LLM-only
approaches; better evidence recall than direct prompting; explicit handling of
non-comparable contexts. A negative result (no significant improvement, or extraction
error dominates) remains reportable and may invalidate the graph component.

## 11. Limitations

Public-document sample may not represent all filings; controlled inserted conflicts
do not estimate real prevalence; PDF parsing is brittle; metric mapping requires
expert judgement; financial reporting standards change; labels are costly; no causal
claims about restatements/business distress; no legal or fraud determinations.

## 12. Work plan

See `docs/12-roadmap.md`. Estimated 12–16 weeks after validation. Supervisor approval
and ethics/data terms review precede annotation and deployment.

## References

See `docs/15-references.md`; citations distinguish peer-reviewed paper, preprint,
commercial/vendor claim and official regulatory material.
