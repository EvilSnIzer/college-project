# 09 — Final Project Recommendation (Deliverable 9)

## Phase-0 status update (21 Dec 2026)

> **NO-GO: do not accept the provisional FinConsist recommendation below.** The
> gap-validation pass found direct precedent for numerical table/text consistency,
> contradiction detection, explicit context-gated quantitative–narrative verification,
> commercial financial validation workflows, and Indian-report checking. The proposed
> system is not validated as novel, and the implementation scope does not match the
> college's secondary-research-only requirement. See `docs/18-gap-validation-findings.md`.
> The original recommendation is retained below as a historical proposal, not current
> advice. A secondary-review topic is still to be formulated and gap-checked.

## Historical recommendation (superseded; provisional pending gap validation)

**FinConsist: Evidence-Grounded Temporal Knowledge Graph for Quantitative–Narrative
Consistency Verification in Corporate Financial Disclosures.**

### Why this is the strongest candidate

1. **Real problem, documented twice:** The ACL 2026 FIND paper evaluates long-document
   inconsistency detection and finds current LLMs miss many expert-inserted conflicts;
   the Dec 2026 QN-Check preprint demonstrates a useful deterministic numeric core but
   explicitly uses oracle-normalised records. These are complementary evidence, not
   proof that no product exists.
2. **Researchable gap:** Automatic evidence extraction + context comparability +
   rounding-aware checking + traceable abstention across annual-report sections/years.
3. **Strong MCA feasibility:** Public disclosures + benchmarks avoid proprietary
   exchange LOB data. A 12–16-week prototype can implement a bounded subset.
4. **Technical depth:** Document AI, structured extraction, temporal entity/metric
   linking, hybrid retrieval, numeric reasoning, uncertainty/abstention, evaluation.
5. **India relevance:** BSE/NSE annual reports and BRSR; no need to claim regulator
   endorsement or make credit/investment decisions.
6. **Publication path:** Benchmark/evaluation contribution is possible if dataset
   annotations are reliable, contribution survives baseline comparison, and venue
   novelty checks pass.

### Scope to approve

- **Input:** English annual reports and results filings (initially public, digitally
  born PDFs; no scanned filings in MVP).
- **Conflict types:** Numeric and temporal/scope comparability only; not legal,
  causal, fraud, or intent judgments.
- **Output:** Supported / Contradicted / Not Comparable / Unresolved + cited source spans.
- **Use:** Human review queue, read-only.
- **Non-goals:** Investment advice, stock ranking, price predictions, trading, credit
  decisions, fraud accusations, autonomous filing corrections.

### Validation gates before implementation

**Gate A — Literature & product validation (1–2 weeks):**
- Read full FIND, QN-Check, SBID-FD, and closest table-text consistency papers.
- Confirm FIND and QN-Check task/dataset permissions and whether QN-Check releases code.
- Search Lens/Google Patents and Indian patent database using claims/feature terms.
- Demo current vendor tools (Bloomberg/FactSet/AlphaSense if access) and interview ≥3
  analysts/auditors/IR professionals; document evidence, not anecdotes as prevalence.

**Gate B — Data feasibility (1 week):**
- Download 20 BSE/NSE reports (or SEC if India extraction quality blocks), test table
  extraction and locate at least 50 candidate numerical claims with clear source spans.
- Get supervisor/expert agreement on annotation rubric and permissions.

**Gate C — Research gap decision (formal):**
Proceed only if (a) pipeline not already publicly/commercially demonstrated end-to-end;
(b) public documents can be processed with acceptable extraction accuracy; (c) human
reviewers can adjudicate labels; (d) target contribution is nontrivial beyond engineering.
Otherwise pivot to C10 (benchmarking/evaluation) or C06 (BRSR scope) after equivalent
review. This package is not a substitute for supervisor validation.

### Why not the closest alternatives

- **Manipulation detection:** Very important, but order-level data and labels are
  generally controlled/paid; GDet/FiFrauD already strong. Poor MCA replicability.
- **Financial misinformation:** FinFact/FMDLlama and COLING challenge make it crowded;
  small benchmark and NEI labels complicate generalisation.
- **Earnings sentiment:** Bloomberg/FactSet already ship assistance; tone-to-outcome
  link is not a defensible verification target.
- **Generic GraphRAG:** Financial narrative research shows naïve RAG can win; no reason
  to add graph unless it improves metric-period comparability in the measured task.

### Recommendation confidence

**Moderate, not high.** Problem existence and technical motivation are well-supported;
product gap is not fully verified, annotation effort is unknown, and the closest
preprint was published only one day before this research checkpoint. Treat the
project title/contribution as provisional until Gates A–C are complete.
