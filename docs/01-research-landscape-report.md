# 01 — Research Landscape Report (Deliverable 1)

**Checkpoint:** 21 Dec 2026 (UTC). This is an evidence-led landscape reconnaissance,
not a systematic review. Search protocol and limitations: `research/methodology.md`.
Sources and classifications: `docs/15-references.md`. Bibliographic links were checked;
full-text access is not claimed where noted.

## 1. Financial AI landscape

### 1.1 Commercial workflow direction

Public vendor materials show major vendors investing in conversational and agentic
research workflows. Bloomberg announced ASKB for sourced research across its content;
FactSet announced an MCP interface to financial data. Those are vendor descriptions,
not independent benchmarks. A desk review cannot establish whether these products have
private numeric consistency features. Product demonstrations and user interviews remain
part of the validation gate.

**Landscape hypothesis:** Public materials readily describe search, retrieval and
synthesis. Whether quantitative–narrative verification is unserved is not established.
The gap must be checked directly, not inferred from lack of a public web page.

### 1.2 Research evidence relevant to the project

| Evidence | What it shows | Caveat |
|---|---|---|
| FIND (ACL Findings 2026) | A long-document inconsistency detection task with evidence spans; GPT-5 recovered 64% of expert-inserted inconsistencies in the reported benchmark; performance declined on longer documents | Benchmark setting, not real-world prevalence or current commercial capability |
| QN-Check (Research Square, Dec 2026) | Context-gated, rounding-aware verifier returned expected outcomes on 24 controlled cases | Very recent preprint; manually normalized inputs; tiny constructed sample; full-text/release terms need confirmation |
| SBID-FD study (arXiv 2026) | Synthetic 5,940-case benchmark examines 11 inconsistency classes; localization is a challenge | Preprint and synthetic snapshot; not proof of real-world class frequency |
| FinanceBench (2023 preprint) | Evaluates open-book financial QA; authors report limitations among tested model configurations | QA task, not contradiction detection; results apply to tested models/date |
| TAT-QA (ACL 2021) | Hybrid table/text numerical QA is difficult; symbolic evidence extraction and arithmetic are useful | QA, not disclosure consistency |
| GraphRAG financial narrative study (FinNLP 2025) | Naive RAG outperformed default GraphRAG on the paper's financial summarization metrics; domain optimization narrowed gap | Task-specific; discourages indiscriminate GraphRAG use |
| FactRAG/HybridRAG (GenAIK 2025) | Graph-based methods evaluated for financial QA and regulatory contradiction retrieval | Workshop study; results depend on small tested settings; not a universal gain |
| GDet (ACM, 2025) | GNN-based trade manipulation detection reported 92% F1 on CSRC-derived data | Exchange-specific labels/data; does not demonstrate public Indian-market reproducibility |
| FiFrauD (ACM TKDD, 2024) | Unsupervised dynamic graph approach for financial fraud detection | Different task/data; not a candidate solution for disclosure verification |
| SEBI Annual Report 2025–26 | Reports surveillance measures and cases taken up, including price/volume manipulation and front-running categories | Cases taken up are not all confirmed violations; figures are regulatory context only |

### 1.3 Technology directions: use only when justified

- **RAG / vector search:** Common architecture for document QA, but retrieval relevance
  does not ensure numeric correctness or context compatibility.
- **Knowledge graphs / GraphRAG:** Potentially useful for entity/metric/period links and
  multi-hop retrieval; financial narrative evidence shows that graphs can underperform
  simpler RAG in some tasks. FinConsist must prove graph value in ablation.
- **Temporal KGs:** Conceptually suited to changing financial values, but graph schema,
  provenance, conflict policy and update evaluation need care.
- **MCP:** FactSet publicly announced a financial-data MCP server in Dec 2025. Protocol
  availability does not settle authorization, auditing or tool security; a student demo
  should remain read-only and optional.
- **A2A:** The protocol's official site reports v1.0 in Mar 2026. Multi-agent collaboration
  is unnecessary for the core verifier; avoid protocol stacking.
- **Small/domain models and LoRA:** Candidate for extraction/classification only if
  labelled data justifies fine-tuning; compare against rules and prompting.
- **Time-series ML, GNN surveillance, Kafka/Spark, federated learning, RL:** Relevant to
  some domains but not justified for a batch filing-verification MVP.
- **AI observability / evaluation:** Source-linked outputs, versioning, abstention,
  reproducible tests and human review are necessary. No claim of a single industry
  standard is made here.

### 1.4 India-specific context

- **Market surveillance:** SEBI Annual Report 2025–26 documents ASM/GSM activity and
  investigations. A separate secondary Business Today report discusses NSE data and
  analysis in the 2025 Jane Street matter; treat this as journalism, not a substitute for
  SEBI's order or evidence of project demand.
- **BRSR:** SEBI's 2023 BRSR Core circular defines disclosures and a phased assurance
  glidepath. This makes BRSR a plausible future extension, not part of the initial scope.
- **MSME credit:** Secondary news reports based on TransUnion CIBIL–SIDBI data discuss
  growing exposure and segment-level delinquency. Exact figures need confirmation against
  the primary MSME Pulse report before thesis use. Credit decisions and risk scoring are
  excluded from the proposed project.
- **Data constraint:** Order-level surveillance and banking records are not assumed
  accessible; public filings offer a more feasible MCA research corpus.

## 2. Landscape conclusion

The current evidence supports **a research question**, not a final claim of novelty:
Can automatic document extraction, context-aware temporal alignment, deterministic
rounding-aware checks and evidence-linked abstention improve end-to-end financial
disclosure consistency verification over existing baselines? FIND and QN-Check provide
complementary starting points; product overlap, data feasibility and contribution must
still pass Phase 0 validation.

→ 30 problems: `docs/02-problems-30.md`; ten deep dives: `docs/03-deep-investigation-10.md`.
