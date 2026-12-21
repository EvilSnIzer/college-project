# 08 — Deep Investigation of the Top Five (Deliverable 8)

Top five **by the scoring framework**: C01, C10, C14, C06, C15. OrderTrace is
also examined briefly because it is the highest-impact alternative, but ranks
below these on accessibility. Searches were a focused public-web reconnaissance,
not exhaustive patent freedom-to-operate analysis.

---

## 1. C01 FinConsist (recommended candidate)

- **Novelty status:** Potential research contribution, not validated novelty. Closest
  work is FIND (ACL 2026, single-doc, expert-inserted conflicts, long-context) and
  QN-Check (Research Square preprint, Dec 2026, manually normalised/oracle records).
  FinConsist's differentiating question: can automatic extraction + comparability
  alignment + deterministic numerical checks improve evidence-grounded detection
  without catastrophic false positives?
- **Products:** Bloomberg ASKB and FactSet AI Document Search provide source-linked
  research retrieval; they are not publicly described as numeric consistency
  verification products. AlphaSense and ESG assurance vendors adjacent. Absence
  from public materials is not proof of absence; direct product trials/interviews needed.
- **Papers:** FIND; QN-Check; SBID-FD; FinanceBench; TAT-QA; GraphRAG/financial RAG.
- **Gap defensibility:** Strong evidence for component gaps; unknown whether commercial
  or private audit tools already solve some pieces. Validate via vendor demos,
  patent search (Lens/Google Patents, USPTO/IPO) and interviews.
- **Data:** SEC EDGAR filings and XBRL; BSE/NSE corporate filings; public benchmark
  data; synthetic seeded conflicts only as stress tests.
- **Baselines:** LLM-only long context; vanilla RAG; QN-Check-like numeric verifier
  with gold records; rules/XBRL; FinConsist ablations.
- **Metrics:** span-level recall/precision; verdict macro-F1; abstention coverage-risk;
  numeric tolerance; evidence precision; calibration; latency/cost; per-doc length.
- **Challenges:** OCR, extraction errors, accounting scopes, restatements, disclosures
  whose two values are both correct under different definitions, and annotation reliability.
- **Actual contribution:** End-to-end non-oracle evaluation on real public financial
  reports, with extraction error propagation and abstention analysed separately.

## 2. C10 EvidenceOps (provenance-aware evaluation harness)

- **Novelty:** Several RAG evaluation suites exist; novel angle would be financial
  claim-level evidence span + arithmetic consistency + abstention calibration.
- **Products:** RAGAS, LangSmith/Arize/Phoenix, vendor observability, FinanceBench.
  Need feature-by-feature product validation; likely crowded in general enterprise AI.
- **Gap:** Crosswalk from generated answer atomic claim to source evidence, numeric
  correctness, and contextual comparability.
- **Data:** FinanceBench (open sample restrictions), FinQA/TAT-QA, synthetic adversarial
  pairs. Could reuse FinConsist modules.
- **Baseline:** RAGAS faithfulness, LLM judge, exact-match numeric, human annotation.
- **Validation:** Correlation with expert judgements; judge agreement; metric sensitivity
  to hallucinated but well-cited outputs.
- **Risk:** Metrics can be gamed; circular LLM evaluator; limited standalone product
  differentiation. Strong as a sub-contribution, not primary project.

## 3. C14 ClimateSignal (multimodal climate disclosure consistency)

- **Novelty:** ESG assurance is active; specific chart/table/text temporal consistency
  evaluation may be underdeveloped, but no exhaustive literature/patent review done.
- **Products:** ESG data platforms and assurance firms; manual assurance remains relevant.
- **Gap:** Join emissions scope, units, base year and narrative targets across annual
  reports, potentially figures/charts.
- **Data:** Public sustainability reports/BRSR; high annotation burden and heterogeneous
  frameworks. BRSR Core assurance glidepath; public documents do not provide conflict labels.
- **Baselines:** OCR/table extraction, visual language models, deterministic unit checks,
  human audit.
- **Metrics:** Cell/claim extraction F1; alignment F1; unit conversion correctness;
  contradiction recall/precision; assurance reviewer agreement.
- **Risk:** Framework changes, materiality/context ambiguity, greenwashing accusation
  sensitivity; expensive image parsing. Better as extension of C01 after core validation.

## 4. C06 BRSR-Verity (ESG schema adaptation)

- **Novelty:** Similar core to C01; not independent novelty unless benchmark/schema
  contribution is grounded. SEBI's BRSR Core applicability is phased to top 1,000
  for assurance FY2026–27 (official 2023 circular; confirm current amendments).
- **Products:** ESG data vendors and assurance providers, mainly extraction/scoring;
  verify actual functionality via demos. No checked public evidence yet for full verifier.
- **Gap:** ESG metric consistency needs explicit material topic, scope, boundary,
  unit, period and assurance status.
- **Data:** BRSR PDFs, company websites; assurance reports; manually annotated samples.
- **Baselines:** XBRL/rule checks, LLM extraction, manual audit.
- **Metrics:** Claim extraction, taxonomy alignment, unit/scope comparison, inter-annotator agreement.
- **Risk:** ESG taxonomy and assurance interpretation; may be too broad for standalone MCA.
- **Verdict:** FinConsist extension once financial core works; don't lead with it.

## 5. C15 LabReplicate (scientific paper consistency)

- **Novelty:** FIND directly benchmarks internal inconsistencies in academic papers; this
  project risks duplicating the benchmark. Differentiation would require claim→figure/table
  provenance and external results reproducibility, beyond inconsistency detection.
- **Products:** Elicit, Semantic Scholar, Papers with Code, screening tools; not exhaustive.
- **Gap:** Reproducibility traceability across code/data, not simply internal contradiction.
- **Data:** FIND paper subset, public arXiv and open benchmark corpora; licensing and
  annotator rights must be checked.
- **Baselines:** FIND model baselines, PDF extraction, SciBERT/LLM.
- **Metrics:** Evidence spans, numeric claim extraction, computed-result agreement,
  reviewer judgement.
- **Risk:** Very broad; statistical interpretation and missing code/data make evaluation hard.
- **Verdict:** High publication potential but less India/industry fit than C01.

## Additional alternative: C02 OrderTrace

FiFrauD (ACM TKDD 2024) offers unsupervised dynamic graph fraud detection on five real
and synthetic datasets, while GDet reports 92% F1 on exchange-derived labels. This makes
novelty harder and the data barrier decisive. Without formal access to order-level data
and labels, reject as primary MCA project.

## Overall

C01 dominates due to *researchable end-to-end contribution*, public documents,
clear falsifiable baselines and immediate India relevance. It is still conditional:
if QN-Check has an associated full system/dataset, or a commercial demo reveals the
same automatic pipeline, narrow or pivot before implementation.
