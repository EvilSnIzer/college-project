# 03 — Deep Investigation of 10 Shortlisted Problems (Deliverable 3)

Each problem: evidence, stakeholders, current approaches, limitations, growth,
AI opportunity, feasibility verdict. Citations → `docs/15-references.md`.

---

## D1. P01 — Cross-document quantitative–narrative inconsistency ⭐ WINNER CORE

**Evidence:** FIND (Kensho, Jul 2026): 500 docs, median 60pp/35k tokens; GPT-5 64%,
Gemini 2.5 Pro 61%, GPT-5.5 76% recall on inserted inconsistencies; negative
correlation with length; >50% of non-inserted predictions are *real* inconsistencies
(~1/doc financial, ~3/paper). QN-Check (Dec 2026): 24 constructed cases, context-gated
24/24 vs direction-only 12/24 vs ungated 16/24; precision limited by displayed decimals
(8/8 whole-%, 7/8 2-dec, 0/8 3-dec); oracle-only. SBID-FD (2026): 5,940 instances,
11 labels; referential needs localisation; factual/logical hard even with evidence.
Policy and assurance guidance should be checked in the full systematic review; no
unverified regulator claim is used as primary evidence here.

**Stakeholders:** Analysts, auditors, investor-relations teams and compliance reviewers.
**Current tech:** Manual review, document search, XBRL/rules, LLM prompting, QN-Check's
controlled verifier.
**Limitations:** The reviewed sources do not establish a non-oracle end-to-end system;
long-document and structural failure are documented; TKG contribution remains untested.
**Growth:** Filing volume and AI-assisted drafting are plausible drivers, but growth rates
were not established in this reconnaissance.
**AI opportunity:** Layout extraction and metric/context linking may benefit from ML/LLMs;
numeric decision should remain deterministic; graph and RAG components need ablation.
**Feasibility:** **Moderate-high conditional** — source documents are public, but labels,
terms and extraction quality remain to be validated. **Verdict: validate first.**

## D2. P02 — Manipulation / spoofing detection

**Evidence:** GDet (ACM 2025) reports 92% F1 using a graph-based framework on
China CSRC-derived manipulation cases. SEBI's 2025–26 Annual Report records 72
price-and-volume manipulation investigations taken up (not all established violations).
A secondary 2025 report describes NSE's data analysis in the Jane Street matter.
Do not interpret the reported GDet score as cross-market performance.

**Stakeholders:** Exchanges, SEBI, brokers.
**Current tech:** Rules + ensembles + GNNs + CNN LOB heatmaps.
**Limitations:** Proprietary LOB/labels; non-stationarity; online learning needed;
no public benchmark for students.
**Growth:** HFT, F&O.
**AI opportunity:** High, but **data infeasible** for MCA without exchange partnership.
**Verdict: REJECT as primary** (keep as future work / related-work baseline).

## D3. P03 — Earnings-call sentiment

**Evidence:** Earnings-call sentiment is an active commercial and academic task.
Initial searches surfaced vendor claims and an IEEE paper, but complete bibliographic
and methodological verification was not completed; therefore no model scores or
return claims are used here. A full comparative review is required before any detailed
performance statement.

**Stakeholders:** Analysts, IR.
**Current tech:** FinBERT, lexicons, LoRA LLMs, Bloomberg/FactSet transcript AI.
**Limitations:** Crowded; sentiment→outcome link weak; subjective labels; commercial
systems already ship this.
**Growth:** Yes.
**AI opportunity:** Medium — incremental.
**Verdict: REJECT as primary** (FinConsist borrows evidence-span idea, not sentiment).

## D4. P04 — Financial misinformation detection

**Evidence:** FMDLlama (arXiv:2409.16452): instruction-tuned Llama, SOTA open on FinFact.
COLING 2025 challenge: 32 teams, best Dunamu ML micro-F1 0.847, SeQwen 0.828
(sequential classification→explanation). FinFact: ~3,257 claims (1,953 train/1,304 test),
6 categories, True/False/NEI.

**Stakeholders:** Retail, newsrooms, platforms.
**Current tech:** Fine-tuned LLMs.
**Limitations:** Tiny dataset; US-centric; no numeric/TKG grounding; NEI ambiguous.
**Growth:** GenAI misinfo.
**AI opportunity:** Medium — crowded by challenge; small-data ceiling.
**Verdict: REJECT as primary** (FinConsist's verifier subsumes numeric misinfo with evidence).

## D5. P16 — Early business-deterioration detection

**Evidence:** Secondary reporting based on TransUnion CIBIL–SIDBI's MSME Pulse described
₹35.2 lakh crore exposure in March 2025 and mixed delinquency patterns across loan
segments. Exact figures and interpretation require checking the primary report. This
reconnaissance did not identify a public labelled deterioration dataset built from
financial disclosure divergences.

**Stakeholders:** Lenders, auditors.
**Current tech:** Ratios, scores.
**Limitations:** Label delay (default months later); no divergence signal; credit
decision liability.
**Growth:** Yes.
**AI opportunity:** High as *signal*, but standalone credit model is liability-heavy
and data-poor for MCA.
**Verdict: REJECT as standalone; ADOPT as downstream use** (FinConsist divergence
score → lender early-warning input, not a decision).

## D6. P17 — MSME thin-file risk support 🇮🇳

**Evidence:** Financial Express (secondary journalism, May 2025) reports stress in
low-ticket MSME loan segments while aggregate delinquency figures improved. Verify exact
segment rates and primary TransUnion CIBIL–SIDBI data before quoting any figures.

**Stakeholders:** Banks/NBFCs/SIDBI.
**Current tech:** CIBIL, GST, manual.
**Limitations:** Needs bank/GST data (inaccessible); thin-file ground truth absent.
**Growth:** Yes.
**AI opportunity:** High impact, **infeasible data** for MCA.
**Verdict: REJECT as primary** (FinConsist supports via listed-company disclosure
verification; MSME extension needs partnership — future work).

## D7. P24 — Sustainability (BRSR/ESG) verification

**Evidence:** SEBI's official BRSR circular establishes reporting requirements and a
phased BRSR Core assurance glidepath. The same broad cross-year/context consistency
challenge may apply, but no public BRSR inconsistency benchmark was identified in this
short reconnaissance.

**Stakeholders:** Boards, auditors, SEBI, investors.
**Current tech:** Manual assurance.
**Limitations:** No automated verifier; ESG metrics heterogeneous.
**Growth:** Yes.
**AI opportunity:** High — **same engine as P01**, different schema.
**Verdict: ADOPT as extension** (FinConsist Phase-2: BRSR schema). Not standalone
(needs ESG taxonomy + assurance labels).

## D8. P26 — Hallucination detection for financial QA

**Evidence:** FinanceBench (arXiv:2311.11944) contains 10,231 questions; the authors report
that GPT-4-Turbo with retrieval incorrectly answered or refused 81% of the 150 cases they
manually reviewed. GenAIK 2025 reports efficiency and hallucination changes on its own
small evaluated setup. These are task-specific results, not estimates for current models.

**Stakeholders:** All enterprise AI teams.
**Current tech:** RAG, faithfulness metrics.
**Limitations:** No numeric-consistency metric; LLM-judge circularity.
**Growth:** Yes.
**AI opportunity:** **High — FinConsist's deterministic verifier is a hallucination
detector for numbers**, evaluated on FinanceBench/FinQA/TAT-QA.
**Verdict: ADOPT as evaluation pillar** (not standalone — needs P01 task to be meaningful).

## D9. P27 — Multi-agent orchestration (MCP/A2A + HITL)

**Evidence:** FactSet publicly announced an MCP interface in Dec 2025; A2A's official
site records a v1.0 release in March 2026. These show protocol and product activity,
not safe or effective multi-agent financial operations. Security, authorisation and
workflow reliability need independent evaluation.

**Stakeholders:** Platform teams.
**Current tech:** LangGraph, MCP, A2A.
**Limitations:** No financial audit standard; idempotency/reconciliation open.
**Growth:** Yes.
**AI opportunity:** Architecture enabler.
**Verdict: ADOPT as architecture** (read-only MCP tools + HITL), **REJECT as
standalone research** (protocol research needs security depth beyond MCA scope).

## D10. P28 — Provenance & verification infrastructure

**Evidence:** QN-Check uses provenance-bearing records; FIND formalizes evidence spans;
public Bloomberg/FactSet materials describe source attribution for some workflows. These
are adjacent mechanisms, not proof of a missing numeric provenance standard.

**Stakeholders:** Regulated firms, auditors.
**Current tech:** Source links.
**Limitations:** No numeric provenance standard.
**Growth:** Yes.
**AI opportunity:** Core to FinConsist.
**Verdict: ADOPT as core** (evidence-span verdicts), not standalone.

---

## Synthesis

P01 currently appears to balance researchability, public-document access and financial
relevance better than the other shortlisted problems. That is a provisional ranking,
not a validated selection. P24/P26/P27/P28 are possible extensions or methods; each
requires its own evidence and feasibility checks. → Concepts in `docs/06-project-concepts-15.md`.
