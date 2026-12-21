# 14 — Experimental Validation Framework (Deliverable 14)

## Objective
Test whether a non-oracle, evidence-grounded pipeline detects compatible numerical
inconsistencies more reliably than simpler baselines, and identify when it should abstain.
No performance results exist yet; all results in this document are prospective.

## Experimental protocol

- **Unit of analysis:** A claim-pair (with report/issuer identifiers) and document-level aggregation.
- **Splits:** issuer-disjoint; temporal holdout if sample permits. No chunks from one report across splits.
- **Pre-registration:** Define one primary endpoint, inclusion rules, operating threshold,
  benchmark versions and analysis script before test-set use.
- **Primary endpoint:** Contradiction precision at a pre-set review capacity (e.g., top K flags
  per report) alongside recall; determine K through user interviews, not assumed.
- **Secondary:** Macro-F1 over four verdicts; coverage-risk curve; extraction field F1;
  alignment pair F1; evidence span F1; runtime/cost; subgroup results.

## Baseline matrix

| ID | Baseline | Purpose |
|---|---|---|
| B0 | Manual rules / XBRL checks | Strong deterministic baseline for standard facts |
| B1 | Long-context LLM, FIND-style prompt | General LLM inconsistency baseline |
| B2 | Vanilla chunk + vector RAG + LLM answer/verdict | Test conventional RAG |
| B3 | Gold/manual claim context + deterministic verifier | Oracle ceiling; isolates verifier |
| B4 | Automatic extraction + lexical/embedding alignment + verifier | Tests extraction without graph |
| B5 | Full temporal KG + routing + verifier + abstention | Proposed system |

Use the same underlying model where possible between B1/B2/B5; otherwise report model,
prompt, context window, date/version, temperature, and API. Include a small open-weight
model baseline for reproducibility. Do not compare vendor versions without timestamp.

## Component evaluation

1. **Document parsing:** table/cell structure accuracy; text span retention; page coordinate validity.
2. **Claim extraction:** exact match on value, unit, fiscal period, scope, basis, entity, metric; span IoU.
3. **Metric linking:** canonical metric and alias resolution accuracy.
4. **Context alignment:** pairwise comparability precision/recall, confusion by field mismatch.
5. **Numeric engine:** property tests for rounding intervals, interval overlap, Decimal arithmetic,
   scaling, sign, negatives, currencies; hand-verified oracle set.
6. **Verdict generation:** per-label precision/recall/F1; contradiction precision; abstention performance.
7. **Evidence:** source-span correctness, page/cell citation correctness, rationale faithfulness.
8. **Operations:** time per report, failure rate, inference/API cost; reproducibility of logs.

## Ablation study

- Full pipeline vs remove temporal graph.
- Full pipeline vs remove deterministic verifier (LLM arithmetic only).
- Full pipeline vs no context gating.
- No rounding intervals vs exact equality / fixed tolerance.
- Tables only vs text only vs both.
- Automatic extraction vs oracle extraction.
- Vector-only retrieval vs hybrid graph/vector; graph routing disabled/enabled.
- No abstention vs four-way abstention taxonomy.

Report ablation changes with paired bootstrap or appropriate test; don't overfit thresholds
on the test split.

## Robustness and stress testing

- Round displayed values to 0, 1, 2, 3 decimals.
- Unit/scaling: thousand/million/crore; percent vs percentage points; currency.
- Fiscal year label shifted; quarter vs annual; consolidated vs standalone; segment scope.
- Restatement, revised comparative period, discontinued operations, change in accounting basis.
- Evidence distance (adjacent section, distant page, footnote/table cross-reference).
- OCR/extraction noise; missing header; duplicated table row; negative parentheses.
- Distractor evidence from another issuer/year; forecast vs historical claim.
- Prompt injection embedded in source text; ensure treated as data.

## Human judgement and uncertainty

Human raters adjudicate a sample using written rubric. Report agreement and disagreements.
Materiality, intent, fraud, and whether disclosure is legally misleading are not labels
for this model. Reviewer UI must allow dismiss, correct context, and mark unresolved.

## Statistical reporting

- Report sample counts, class imbalance, exact split and versioned data manifest.
- Show confidence intervals (bootstrap by issuer/report, not by overlapping claim pair).
- Do not report only aggregate accuracy; include per-class metrics and subgroup caveats.
- Compare cost and quality at equal review budget where possible.
- Treat small samples as exploratory; no unsupported significance or production claims.
- Maintain a results log in `experiments/README.md`; do not pre-fill imagined scores.

## Success / pivot criteria (set with supervisor after pilot)

Continue only if (a) extraction has a measurable path to usable quality, (b) context
alignment improves pair matching versus non-graph baseline or yields interpretability
benefit, (c) contradiction precision is useful at a reviewer-acceptable coverage, and
(d) human reviewers can adjudicate. If TKG has no measurable gain, remove it. If the
full system cannot beat LLM-only on at least one pre-registered reliability measure,
report the negative finding or pivot to benchmark/metric research rather than claiming
success.
