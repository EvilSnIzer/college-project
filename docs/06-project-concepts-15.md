# 06 — Fifteen AI/ML/GenAI Project Concepts (Deliverable 6)

**Stage:** Generated only after research into problems P01–P30, ten problem deep-dives,
literature and competitor review. These are **research hypotheses**, not originality
claims. Scores in `07`; detailed top five in `08`.

A 16-field concept is documented in each compact card: **name / problem / users /
existing approaches / solution / AI / architecture / data / gap / contribution /
impact / complexity / time / risks / applications**.

---

## C01. FinConsist — Temporal Evidence Graph for Disclosure Verification
- **Problem:** Quantitative and narrative claims in corporate filings can conflict, while long-document LLM detection is unreliable.
- **Users:** Analysts, auditors, IR, compliance, regulators.
- **Existing:** Manual review, XBRL rules, QN-Check oracle prototype, FIND benchmark, terminal search.
- **Solution:** Extract table/text claims; align by entity/metric/period/scope/unit/basis; check arithmetic with rounding-aware intervals; return four-way evidence-linked verdict.
- **AI/ML:** Layout-aware extraction + NER/LLM structured extraction + temporal KG + hybrid retrieval + deterministic numeric reasoning; optionally LoRA for claim typing.
- **Architecture:** PDF parser → claim extractor → TKG/relational store → retrieval/router → verifier → evidence report/HITL.
- **Data:** SEC filings, BSE/NSE annual reports, FinanceBench, FinQA/TAT-QA for component tests, FIND (license/access to check), controlled mutations.
- **Gap:** QN-Check is oracle-input; FIND shows end-to-end LLM limits; no public benchmark combines auto extraction + temporal comparability + numeric verification + evidence spans.
- **Contribution hypothesis:** Non-oracle hybrid pipeline plus explicit abstention and cross-year metric alignment; **must validate against current products/patents before novelty claim**.
- **Impact:** Lower manual review burden, higher traceability; no investment decision.
- **Complexity/time:** High; 12–16 weeks for focused prototype.
- **Risks:** PDF extraction; data rights; synthetic mutations ≠ natural prevalence; scope creep.
- **Applications:** Listed-company filings, BRSR extension, lender due diligence (verification only), audit workpapers.

## C02. OrderTrace — Self-Supervised GNN for Market Surveillance (not selected)
- **Problem:** Spoofing/layering in order books; public labels scarce.
- **Users:** Exchanges, regulators, brokers.
- **Existing:** Rules, GDet, FiFrauD, MOEX models.
- **Solution:** Self-supervised temporal graph anomaly learner with interpretable motifs.
- **AI:** Temporal GNN + contrastive pretraining + calibrated anomaly scoring.
- **Architecture:** LOB events → event graph → SSL encoder → motif explanations → analyst queue.
- **Data:** LOBSTER (licensed), MOEX spoofing (publication-specific), synthetic simulator.
- **Gap:** Robust cross-market domain shift and labels; not established until access is negotiated.
- **Contribution:** Transfer calibration across venue/session (hypothesis).
- **Impact:** Surveillance efficiency.
- **Complexity/time:** Very high; 16–24 weeks.
- **Risks:** Data access, legal, false positives; lacks MCA feasibility.
- **Applications:** Exchange surveillance only.

## C03. CallLens — Evidence-Linked Hierarchical Earnings-Call Signals
- **Problem:** Sentiment/stance varies by speaker, section, aspect; model summaries can lose evidence.
- **Users:** Research analysts, IR.
- **Existing:** FinBERT, Bloomberg/FactSet transcript assistants, 2026 LoRA paper.
- **Solution:** Hierarchical aspect/uncertainty/credibility extraction with cited utterance spans.
- **AI:** LoRA domain model + speaker diarization + hierarchical classifier.
- **Architecture:** Audio/transcript → speaker/section segmentation → aspect model → quote audit.
- **Data:** Public transcripts where rights permit, existing paper benchmark (verify availability).
- **Gap:** Better evidence/uncertainty labels; crowded and labels subjective.
- **Contribution:** Robust calibration across speaker/section; hypothesis only.
- **Impact:** Faster research.
- **Complexity/time:** Medium-high; 10–14 weeks.
- **Risks:** Transcript licensing, sentiment-to-outcome misuse, crowding.
- **Applications:** Research prep, compliance monitoring.

## C04. ClaimGuard-Fin — Financial Claim Verification with Temporal Evidence
- **Problem:** Claims in social/news content require current, contextual evidence and NEI handling.
- **Users:** Newsrooms, platforms, regulators.
- **Existing:** FinFact/FMDLlama, COLING FMD shared task.
- **Solution:** Match claim to filing/news evidence; temporal KG; three-way True/False/NEI + citations.
- **AI:** Claim decomposition, bi-encoder retrieval, cross-encoder, contradiction model.
- **Architecture:** Claim ingest → entity/time resolution → evidence retrieval → calibrated verifier.
- **Data:** FinFact/FMD-B and permitted news/filings; limited, largely US-focused.
- **Gap:** Temporal grounding and Indian company coverage.
- **Contribution:** India-centric temporal evidence set (requires annotation permission).
- **Impact:** Misinformation triage.
- **Complexity/time:** Medium; 10–12 weeks.
- **Risks:** Small labels, defamation risk, false certainty.
- **Applications:** Newsroom, investor education (not advice).

## C05. ReportGraph-QA — Adaptive GraphRAG for Financial Filings
- **Problem:** Multi-hop, global questions over filings vs vanilla RAG's local retrieval.
- **Users:** Analysts, enterprise research.
- **Existing:** Bloomberg ASKB, FactSet, GraphRAG, FinanceBench.
- **Solution:** Route single-hop to vector, multi-hop/temporal to KG; source citations.
- **AI:** Query-type router + GraphRAG + evaluator.
- **Architecture:** Filing index → graph + vector → adaptive retrieval → answer verifier.
- **Data:** FinanceBench, SEC EDGAR; public India filings.
- **Gap:** Finance GraphRAG task-fit; existing financial narrative study found naïve RAG often better.
- **Contribution:** Query-level routing evaluation, not simply adopting GraphRAG.
- **Impact:** More reliable document research.
- **Complexity/time:** Medium-high; 12–15 weeks.
- **Risks:** Not necessarily better; graph build costs.
- **Applications:** Internal research Q&A.

## C06. BRSR-Verity — ESG Disclosure Claim Audit
- **Problem:** BRSR narrative and metric consistency, year-on-year basis and scope drift.
- **Users:** Auditors, ESG assurance providers, listed companies.
- **Existing:** Manual assurance, ESG data providers, checklists.
- **Solution:** Adapt C01 claim schema to BRSR Core and evidence chain.
- **AI:** Layout extraction + ESG taxonomy linker + unit/scope verifier.
- **Architecture:** BRSR PDFs → taxonomy mapping → temporal KG → rules + reviewer.
- **Data:** Public BRSR reports; assurance quality labels likely need expert annotation.
- **Gap:** No validated public inconsistency benchmark identified in this reconnaissance.
- **Contribution:** Benchmark + schema adaptation (conditional).
- **Impact:** Assurance traceability.
- **Complexity/time:** High; 12–16 weeks.
- **Risks:** ESG definitions drift; unsupported impact claims.
- **Applications:** Assurance / compliance.

## C07. MSME-Signal — Explainable Business Deterioration Signals
- **Problem:** Static historical ratios miss evolving operational stress in thin-file firms.
- **Users:** Lenders, NBFCs, MSMEs.
- **Existing:** Credit scores, GST signals, manual review.
- **Solution:** Flag changes in public business disclosures and separate verified evidence from risk inference.
- **AI:** Temporal anomaly model + graph entity linking.
- **Architecture:** Public filings/news → event graph → unsupervised change detection → analyst review.
- **Data:** Public company reports only; private MSME payment/GST data unavailable.
- **Gap:** Evidence divergence as early warning unvalidated.
- **Contribution:** Test whether inconsistency precedes restatement/distress; prospective labels required.
- **Impact:** Early review signals.
- **Complexity/time:** High; 16–20 weeks.
- **Risks:** No causal inference, data bias, regulated lending impact.
- **Applications:** Due diligence — no credit decisions.

## C08. VendorPulse — Supplier Risk Temporal Knowledge Graph
- **Problem:** Supplier risk signals fragmented across filings, news, sanctions, shipment updates.
- **Users:** Procurement, insurers, lenders.
- **Existing:** ERP + risk vendors.
- **Solution:** Link events and evidence temporally; provide risk explanations, not scores alone.
- **AI:** Event extraction + temporal KG + change-point detection.
- **Architecture:** Licensed/public sources → entity resolution → graph → alert + evidence.
- **Data:** Public filings, sanctions lists; private supplier maps unavailable.
- **Gap:** Cross-source evidence freshness and provenance.
- **Contribution:** Evaluated entity resolution / propagation under partial data.
- **Impact:** Procurement resilience.
- **Complexity/time:** High; 16 weeks.
- **Risks:** Coverage bias, data licensing.
- **Applications:** Supply chain / trade finance.

## C09. ContractClock — Temporal Obligations & Invoice Reconciliation
- **Problem:** Obligations, renewal clauses, invoice terms, and amendments drift across document versions.
- **Users:** SME finance/legal, procurement.
- **Existing:** OCR + contract lifecycle software.
- **Solution:** Extract obligations as temporal graph; compare invoices and amendments.
- **AI:** Layout-aware OCR, clause classifier, entity/time graph, deterministic reconciliation.
- **Architecture:** Upload → version/clauses → obligations graph → invoice checks → exceptions.
- **Data:** CUAD/LEDGAR and synthetic invoice pairs; domain validation needed.
- **Gap:** Multi-document version-aware obligation checks.
- **Contribution:** Evaluate extraction + reconciliation on version changes.
- **Impact:** Fewer missed terms.
- **Complexity/time:** Medium-high; 12–16 weeks.
- **Risks:** Contract privacy, legal interpretation, synthetic mismatch.
- **Applications:** Procurement / AP automation.

## C10. EvidenceOps — Provenance-Aware AI Evaluation Harness
- **Problem:** Enterprise AI answers can be fluent yet unsupported; current evaluation lacks claim-level provenance.
- **Users:** AI governance teams, auditors.
- **Existing:** RAGAS, FinanceBench, LLM-as-judge tools.
- **Solution:** Evaluate answer atomic claims against source spans and deterministic checks.
- **AI:** Claim segmentation + entailment model + numeric verifier.
- **Architecture:** Model outputs → claim graph → evidence checker → eval dashboard.
- **Data:** FinanceBench, SEC-QA, annotated synthetic adversarial examples.
- **Gap:** Metrics for numeric grounding and abstention quality.
- **Contribution:** Evaluation protocol and benchmark subset.
- **Impact:** Better model governance.
- **Complexity/time:** Medium; 10–14 weeks.
- **Risks:** Evaluator bias, construct validity.
- **Applications:** Regulated enterprise QA.

## C11. RegWatch-KG — Change-Aware SEBI/RBI Circular Intelligence
- **Problem:** Regulatory updates and amendments are hard to map to current obligations.
- **Users:** Compliance teams, academics, fintech.
- **Existing:** Legal search vendors, keyword alerts.
- **Solution:** Change graph connecting amended rule, effective dates, affected entity, obligation.
- **AI:** Document diff + obligation extraction + temporal KG.
- **Architecture:** Official circular monitor → version store → graph diff → citation-grounded query.
- **Data:** SEBI/RBI official circulars, public; manual label set.
- **Gap:** Update-aware traceability and source/version history.
- **Contribution:** Measure change extraction precision and temporal QA.
- **Impact:** Faster compliance triage.
- **Complexity/time:** Medium; 10–14 weeks.
- **Risks:** Legal advice boundary; missed update.
- **Applications:** Compliance / policy research.

## C12. AuditAgent — Human-Governed Research Workflow using MCP
- **Problem:** Tool-using agents make opaque or unreviewable research steps.
- **Users:** Research and compliance teams.
- **Existing:** MCP/A2A frameworks, LangGraph.
- **Solution:** Read-only agent tools with policy checks, provenance log, idempotent review queue.
- **AI:** Planning agent + specialist extract/verifier tools.
- **Architecture:** Orchestrator → MCP tools → policy gate → event log → HITL.
- **Data:** FinConsist filings + test scenarios.
- **Gap:** Finance-specific audit/replay and denial handling.
- **Contribution:** Evaluate reproducibility/attack resistance, not protocol novelty.
- **Impact:** Safer research agents.
- **Complexity/time:** High; 14–18 weeks.
- **Risks:** Tool poisoning, auth, overstated autonomy.
- **Applications:** Read-only research automation.

## C13. DataLineage-Fin — Corporate Data Provenance and Restatement Graph
- **Problem:** Metrics change across filings/restatements without transparent lineage.
- **Users:** Data vendors, analysts, auditors.
- **Existing:** XBRL, fundamentals platforms, version history.
- **Solution:** Track metric provenance, units, source spans, restated values and temporal validity.
- **AI:** XBRL parsing + entity/metric alignment + anomaly checks.
- **Architecture:** Filing stream → XBRL+PDF fusion → temporal KG → lineage API.
- **Data:** SEC XBRL APIs, public; BSE XBRL availability to assess.
- **Gap:** Narrative-text + structured XBRL lineage alignment.
- **Contribution:** Quantify alignment/reconciliation quality.
- **Impact:** Reproducible research datasets.
- **Complexity/time:** High; 14–18 weeks.
- **Risks:** XBRL extension taxonomy and coverage.
- **Applications:** Research/data engineering.

## C14. ClimateSignal — Multimodal Climate Claim Verification
- **Problem:** Corporate climate targets, emissions tables and visual charts may disagree across years.
- **Users:** ESG auditors, regulators, supply-chain buyers.
- **Existing:** ESG data providers, manual assurance.
- **Solution:** Extract chart/table/text claims and compare target progress with compatible scope.
- **AI:** Vision-language table/chart parsing + temporal KG + arithmetic verifier.
- **Architecture:** Report ingestion → image/layout understanding → claim graph → verifier.
- **Data:** Public sustainability reports; ground truth needs expert annotation.
- **Gap:** Multimodal cross-year scope/metric consistency.
- **Contribution:** Benchmark chart/table/text evidence alignment.
- **Impact:** Climate reporting transparency.
- **Complexity/time:** Very high; 16–20 weeks.
- **Risks:** Standards mismatch, OCR errors, sustainability claims misinterpreted.
- **Applications:** ESG assurance.

## C15. LabReplicate — Scientific Claim Reproducibility Agent
- **Problem:** Research claims fail replication and evidence extraction is time-consuming.
- **Users:** Researchers, journals, funders.
- **Existing:** Semantic Scholar, Elicit, Papers with Code, FIND.
- **Solution:** Map numeric claims to tables/figures/methods; flag internal mismatches and missing evidence.
- **AI:** Multimodal extraction + claim graph + statistical consistency rules.
- **Architecture:** Paper PDF → figure/table parser → claim graph → checks → reviewer.
- **Data:** FIND's arXiv subset, public papers, replication datasets.
- **Gap:** Claim-to-result traceability beyond abstract summarisation.
- **Contribution:** Evidence-grounded reproducibility audit benchmark.
- **Impact:** Research integrity.
- **Complexity/time:** High; 16–20 weeks.
- **Risks:** Author intent/materiality cannot be inferred; full paper data scale.
- **Applications:** Journal screening / replication.

---

**Note:** Names are working labels, not trademark or novelty claims. The leading
candidate is C01; selection remains conditional on supervisor/data-access review
and direct validation against QN-Check, FIND, and current commercial functionality.
