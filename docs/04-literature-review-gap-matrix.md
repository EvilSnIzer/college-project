# 04 — Literature Review & Research Gap Matrix (Deliverable 4)

**Scope:** 2021–2026 primary + foundational older work. Peer-reviewed vs preprint vs
commercial labelled. **No fabricated citations** — every entry verified Dec 2026.
Full links in `docs/15-references.md`.

---

## 1. Key papers (structured)

### L1. FIND — Finding Inconsistencies in Documents (Kensho/S&P Global, Jul 2026) [Industry research, not peer-reviewed]
- **Objective:** Benchmark LLM inconsistency detection in professional docs (500 docs, median 60pp).
- **Method:** Expert-inserted inconsistencies (numeric/non-numeric/structural; table/text; near/far spans); prompt models to return all inconsistencies with evidence spans + descriptions.
- **Dataset:** BLS reports, S&P presale reports, 10-Qs, MSRB bond disclosures, Gutenberg books + arXiv papers.
- **Results:** GPT-5 64%, Gemini 2.5 Pro 61%, GPT-5.5 76% recall; length negatively correlated; >50% of extra predictions = real inconsistencies (~1/fin-doc).
- **Limitations:** Fixing harder than finding (needs external ground truth); long-doc/late-span/structural failures remain.
- **Future work:** Mature tooling; better long-doc reasoning.
- **Relevance:** **Core baseline + motivation.** FinConsist must beat 64% with KG+numeric engine, or at least match with far lower cost + traceability.

### L2. QN-Check — Quantitative–Narrative Inconsistency Detection (Research Square, Dec 2026) [Preprint]
- **Objective:** Evidence-constrained verification (not sentiment): claim/fact tuples `(entity, metric, period, scope, unit, basis)` + rounding-aware intervals + context gating.
- **Method:** Deterministic core on manually normalised observations; 24 constructed cases from 2 annual reports.
- **Results:** Context-gated 24/24 vs direction-only 12/24 vs ungated 16/24; precision: 8/8 whole-%, 7/8 2-dec, 0/8 3-dec; sensitivity ~0.1% transcription tolerance.
- **Limitations:** Oracle inputs only; no auto extraction; no prevalence estimate; no fraud claim.
- **Future work:** Automatic extraction + statistical validation (explicitly stated).
- **Relevance:** **Direct predecessor.** FinConsist = QN-Check + automatic extraction + TKG + HybridRAG. Gap is explicitly acknowledged by authors.

### L3. SBID-FD — Diagnosing Fine-Grained Inconsistency Classification (arXiv:2607.26368, 2026) [Preprint]
- **Objective:** 11-label inconsistency taxonomy (numerical, temporal, referential, factual, normative, logical…) with paired evidence spans.
- **Method:** 5,940-instance synthetic snapshot; compare frozen embeddings, fine-tuned encoders, evidence-augmented classifiers, prompted LLMs, LoRA generative models.
- **Results:** Referential sensitive to localisation; factual/logical hard even with evidence; types need different reasoning.
- **Limitations:** Synthetic; fixed snapshot.
- **Relevance:** Taxonomy + evaluation design for FinConsist (report per-type F1).

### L4. FinanceBench (Islam et al., arXiv:2311.11944, 2023) [Preprint/benchmark]
- **Objective:** Open-book financial QA benchmark (10,231 Qs, S&P 500 filings).
- **Method:** 16 configs (GPT-4-Turbo, Llama2, Claude2 × vector/long-context); manual review n=2,400.
- **Results:** GPT-4-Turbo+RAG 81% incorrect/refused; hallucinations limit enterprise use.
- **Relevance:** Hallucination baseline; FinConsist evaluated for faithfulness on FinanceBench subset.

### L5. FinQA / TAT-QA / ConvFinQA (2022–2023) [Peer-reviewed benchmarks]
- **FinQA:** 8,281 QA pairs, multi-step numeric reasoning over tables (Exact Match).
- **TAT-QA:** 16,552 Qs over 2,757 hybrid table-text contexts; TAGOP 50.1 EM/58.0 F1 vs human 84.1/90.8.
- **Relevance:** Numeric-reasoning baselines; FinConsist must not regress on these.

### L6. GraphRAG — From Local to Global (Edge et al., arXiv:2404.16130, 2024/25) [Preprint, Microsoft Research]
- **Objective:** Query-focused summarisation over 1M-token corpora via LLM-built entity graph + community summaries.
- **Results:** Beats vanilla RAG on global sensemaking (comprehensiveness/diversity).
- **Limitations:** Expensive indexing; ~65% entity coverage (Han et al.); underperforms vanilla RAG on single-hop (GraphRAG-Bench).
- **Relevance:** FinConsist uses *hybrid* routing (vanilla for single-hop, KG for multi-hop/temporal) — not naive GraphRAG.

### L7. GraphRAG for Financial Narrative Summarisation (Shukla et al., FinNLP 2025) [Peer-reviewed workshop]
- **Objective:** FNS dataset (~4,000 LSE annual reports 2002–22); naive RAG vs GraphRAG.
- **Results:** Naive RAG wins (comprehensiveness 79.8 vs 57.7); domain-optimised GraphRAG 75.5 — still below naive.
- **Relevance:** Proves domain adaptation + hybrid needed; FinConsist's entity/relation optimisation follows this.

### L8. FactRAG / HybridRAG (GenAIK 2025) [Peer-reviewed workshop]
- **Objective:** Graph-based RAG for finance/regulatory retrieval; FinanceBench eval.
- **Results:** −6% hallucinations, −80% tokens; contradiction detection O(n²)→O(k·n), 734× token saving (1.97M→2,690 calls).
- **Relevance:** Efficiency + contradiction-clustering design adopted by FinConsist.

### L9. FMDLlama + COLING 2025 FMD Challenge (Liu et al. 2024; ACL 2025) [Preprint + challenge]
- **Objective:** Financial misinformation detection (FinFact True/False/NEI) + explanations.
- **Results:** FMDLlama SOTA open; challenge best micro-F1 0.847 (Dunamu ML), SeQwen 0.828.
- **Relevance:** Related-work baseline; FinConsist differs (cross-doc numeric vs single-claim fact-check).

### L10. GDet — GNN for Trade-Based Manipulation (ACM ICBAR 2025) [Peer-reviewed]
- **Objective:** Autoencoder features + GNN dependency graph + MLP classifier.
- **Results:** 92% F1 (91% P, 93% R) on 300 stocks, CSRC labels, RESSET data; ablations show each module matters.
- **Relevance:** Strongest manipulation baseline; FinConsist cites but does not compete (different data/task).

### L11. MCP / A2A specifications [Standards]
- **Relevance:** Architecture standards for possible read-only tool access and agent delegation. Protocol specifications do not demonstrate reliability, security or a need to use agents. Exact version should be pinned if implemented.

### Source-search limitations
- An initial search surfaced an IEEE earnings-call paper and a spoofing working paper, but full bibliographic details and methods were not verified in this pass. They are deliberately excluded from the evidence table and bibliography until verified.
- Commercial earnings-call performance/return claims are not used as research evidence.

---

## 2. Research Gap Matrix

| # | Gap type | Gap statement | Evidence (multi-source) | FinConsist response |
|---|---|---|---|---|
| G1 | **Technical architecture** | No automatic end-to-end inconsistency verifier (extraction→TKG→numeric→evidence) | FIND (LLM-only 64%) + QN-Check (oracle-only) + SBID-FD (synthetic) | Full pipeline, non-oracle |
| G2 | **Evaluation & reliability** | No per-type (11-label) + per-length + faithfulness evaluation on real filings | FIND (aggregate recall) + SBID-FD (synthetic per-type) + FinanceBench (QA only) | Per-type/length/faithfulness on real + inserted |
| G3 | **Data quality** | Table extraction loses headers/units/footnotes → wrong comparisons | QN-Check (context gating critical) + FIND (structural failures) | Layout-aware extraction + page coords + *Unresolved* |
| G4 | **Industry implementation (hypothesis)** | Public product materials reviewed do not establish whether financial terminals provide end-to-end numeric contradiction verification | Vendor announcements + FIND + QN-Check | Product demos/interviews required before asserting a gap |
| G5 | **Academic** | GraphRAG naive fails on finance; hybrid + numeric engine untested | Shukla 2025 + GraphRAG-Bench + GenAIK 2025 | Hybrid routing + deterministic engine, ablated |
| G6 | **Unverified hypothesis** | Divergence score predicts deterioration/restatement (not tested) | MSME early-default data (suggestive, not causal) | Explicitly *not* claimed; future work with labels |

**Defensibility:** G1–G5 each supported by ≥2 independent sources. G6 is labelled
hypothesis, not claimed as contribution. Novelty = conjunction + automatic operation
+ India+global filings + per-type evaluation — not a new project name.
