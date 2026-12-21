# 00 — Executive Summary & Decision Memo

**Provisional candidate:** FinConsist — Evidence-Grounded Temporal Alignment and
Rounding-Aware Verification of Quantitative Claims in Corporate Financial Disclosures
**Date:** 21 Dec 2026 · **Status:** Research dossier assembled; project gap not validated
**Domain:** Financial-market intelligence / disclosure verification; no investment advice

> **Phase-0 update (21 Dec 2026): NO-GO on the broad FinConsist novelty claim.**
> Direct academic, commercial, Indian-project and preprint precedents materially overlap
> the proposed method. The user's college brief requires secondary research, so the
> implementation-oriented candidate below is historical and must not be treated as the
> current recommendation. Read `docs/18-gap-validation-findings.md` first. A narrower
> India-focused secondary synthesis has not yet been validated either.

## Problem and evidence

Corporate disclosures combine tables, narrative, footnotes and year-to-year comparisons.
The research task of identifying internal inconsistencies is measurable. In the ACL
Findings 2026 FIND benchmark, GPT-5 recovered 64% of expert-inserted inconsistencies
in that test setting; performance worsened with longer documents. This is not a rate for
real-world company filings or current commercial products. The recent QN-Check
Research Square preprint tests a context-gated, rounding-aware numeric verifier on 24
controlled cases using manually normalised inputs. SBID-FD studies 11 labels in a
synthetic benchmark. Together, these sources motivate a hypothesis: automation of
claim extraction and context alignment may connect document-level detection with
numeric verification. They do not establish uniqueness or product-market need.

FinanceBench (preprint, 2023) is a separate financial question-answering benchmark;
its reported failure rate is specific to tested models/configurations. It is not direct
evidence of inconsistency prevalence. See `docs/04-literature-review-gap-matrix.md`.

## Provisional gap hypothesis

Investigate whether an end-to-end system can combine (1) layout-aware extraction of
quantitative claims, (2) alignment by entity/metric/period/scope/unit/accounting basis,
(3) deterministic rounding-aware checks, and (4) evidence-linked four-way verdicts
with abstention. QN-Check addresses verification with oracle-like inputs; FIND evaluates
LLM detection; financial RAG studies retrieval. The proposed combination is a question,
not an originality claim. Existing product capability, patents, dataset access and
annotation feasibility remain to be validated.

## Candidate system

FinConsist would ingest public annual reports, extract claims, connect comparable records
in a temporal graph, apply a deterministic verifier and surface evidence to a human
reviewer. It would output `SUPPORTED`, `CONTRADICTED`, `NOT_COMPARABLE` or `UNRESOLVED`.
A discrepancy is not a fraud determination, legal finding, materiality assessment or
investment signal.

## Project selection

Fifteen concepts were compared using the user's 100-point framework in `07`. FinConsist
scores highest (86) as a provisional choice because its task has public-document data,
component-level baselines, and a falsifiable evaluation plan. The score is judgemental;
other concepts, especially EvidenceOps, ClimateSignal and BRSR-Verity, remain viable.

## Scope guardrails

- Initial corpus: English digital annual reports; scanned PDFs and BRSR schema are future work.
- Initial task: numeric and temporal/scope comparability only.
- Read-only workflow with human review; no autonomous action.
- Exclude investment recommendations, stock picking, trading, price prediction, credit
  decisions, fraud/intent labels.
- Do not add GraphRAG, fine-tuning, MCP or agents unless the pilot demonstrates value.

## Validation gates before implementation

1. Full-text literature review and dataset/code/licence checks.
2. Patent search and vendor capability demonstrations/interviews.
3. 20-report extraction pilot and annotation feasibility assessment.
4. Supervisor approval of research gap, contribution, ethics and evaluation plan.

A failure at any gate means narrow or pivot. See `docs/09-final-recommendation.md` and
`docs/16-critical-review.md`.

## Feasibility

A 12–16-week MCA prototype is plausible after approval if limited to a small public corpus,
Python document tooling, relational storage, a deterministic numeric core, a modest
structured extractor and a simple evidence UI. No GPU is essential for arithmetic; model
fine-tuning is optional and conditional on labels. Streaming infrastructure is not justified.

## Decision requested

Approve **Phase 0 validation only**, not the final thesis novelty claim or implementation.
The conditional proposal draft is `docs/10-research-proposal.md`. All deliverables are
linked from the root README.
