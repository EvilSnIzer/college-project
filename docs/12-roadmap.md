# 12 — Technical Implementation Roadmap (Deliverable 12)

> **No implementation starts until Gates A–C in `09` validate the gap and dataset.**
> Estimates assume MCA student + supervisor, 12–16 weeks, access to a modest GPU or
> hosted notebook. Timeline is planning, not a promise.

## Phase 0 — Research validation (2–3 weeks; current stage)

| Work | Exit criteria |
|---|---|
| Read closest full papers and document licensing | Citation notes, benchmark access terms logged |
| Product/patent reconnaissance | Feature matrix, limits recorded, no unsupported novelty assertion |
| Data pilot: 20 public reports | At least 50 annotatable candidate claims; parser errors sampled |
| Stakeholder interviews | ≥3 documented interviews if feasible; not treated as prevalence |
| Supervisor gate | Signed scope, RQs, annotation/ethics plan |

**Stop/pivot** if product overlap is high, data inaccessible, extraction too unreliable,
or no expert annotation support.

## Phase 1 — Baseline & data protocol (Weeks 1–3 after approval)

- Freeze corpus selection and report hashes; license/terms matrix.
- Implement document ingestion + native-text extraction + table parser baseline.
- Define annotation handbook; annotate pilot 10 documents; report disagreement.
- Implement B0: regex/XBRL/rule comparison and B1: fixed LLM prompt baseline.
- Exit: reproducible raw→parsed pipeline; baseline runs; no test-set leakage.

## Phase 2 — Claim extraction & alignment (Weeks 4–6)

- Define canonical schema; XBRL mapping where available; structured extraction.
- Compare exact/lexical/embedding alignment with context-aware graph alignment.
- Store page/table/cell provenance; user-review correction interface.
- Exit: field-level error report; false alignment review; extraction threshold set on dev only.

## Phase 3 — Deterministic verifier (Weeks 7–9)

- Implement Decimal-based arithmetic and rounding interval library; unit conversion whitelist.
- Build `SUPPORTED / CONTRADICTED / NOT_COMPARABLE / UNRESOLVED` policy and reason codes.
- Differential tests against manually computed cases; fuzz boundaries; test rounding.
- Exit: complete unit tests; oracle baseline; policy reviewed by finance/accounting advisor.

## Phase 4 — End-to-end evaluation (Weeks 10–12)

- Integrate retrieval + KG + verifier; run pre-registered baselines.
- Perform ablations, length/error stratification, natural + seeded conflicts.
- Annotate/adjudicate held-out test set; compute confidence intervals.
- Exit: frozen test results, detailed failure analysis, reproducible experiment metadata.

## Phase 5 — Demo & dissertation (Weeks 13–16)

- Build FastAPI + simple React/Next UI for evidence report; add read-only MCP only if time.
- Security review and demo script; no public upload of private documents.
- Write thesis after validation/results; include negative findings and limitations.
- Exit: recorded demo, reproducible setup, thesis package, supervisor sign-off.

## MVP definition

1. Public digital PDF ingestion.
2. Extract selected numeric claims with page and table/text source.
3. Compare same-metric claims across narrative/table and current/prior period.
4. Rounding-aware deterministic verifier with four-way verdict and abstention.
5. Evidence view with one-click source page and review annotation.
6. Baseline comparison: rules, LLM-only, vanilla RAG, oracle verifier, full pipeline.

**Not MVP:** scanned PDFs, real-time streaming, stock prices, sentiment, surveillance,
fraud labels, multi-agent autonomy, customer data, BRSR full taxonomy.

## Technology stack (conditional)

- Python 3.11+; PyMuPDF/pdfplumber; Camelot/Docling benchmark selection.
- Pydantic, pandas, Decimal, scikit-learn; PyTorch/Transformers only if supervised model justified.
- PostgreSQL (SQLite for local proof); optional Neo4j; vector index (pgvector/FAISS).
- FastAPI; Next.js; pytest; Docker.
- Experiment tracking with MLflow or simple versioned manifests; Git LFS avoided unless needed.

No Kafka/Spark: batch filings do not justify streaming stack. No paid LLM dependency
for core veracity; optional API as a comparator only, with privacy and budget control.
