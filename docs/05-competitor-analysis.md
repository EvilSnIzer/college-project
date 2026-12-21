# 05 — Existing Product & Competitor Analysis (Deliverable 5)

**Basis:** Public product pages / announcements located in a short reconnaissance.
This is not an exhaustive market study; only functionality described publicly is recorded.
No current prices are provided because enterprise quotes vary by seat, data entitlements,
region and contract. Product demos and patent searches remain open work.

## 1. Large financial data and research platforms

### Bloomberg Terminal / ASKB
- **Publicly described:** Bloomberg announced ASKB as an agentic conversational interface
  over Bloomberg data, documents, news, research and analytics, with source attribution
  and workflow support.
- **User:** Financial research professionals and institutional users.
- **Strengths:** Broad proprietary content, structured data, workflow context.
- **Weaknesses / unknowns:** Public announcement does not establish numeric contradiction
  verification or independent accuracy. Entitlement/cost not assessed here.
- **FinConsist implication:** Potential complementary source/research interface; confirm
  actual overlapping feature in product demo before making a competitive claim.

### FactSet Workstation / MCP
- **Publicly described:** FactSet announced a production MCP server exposing selected
  financial datasets to AI workflows. This is a company press release and should be
  treated as a vendor claim.
- **Strengths:** Structured financial intelligence and governed data connectivity.
- **Weaknesses / unknowns:** Public release is not evidence of filing-level contradiction
  verification. Product capability and access terms need direct validation.
- **FinConsist implication:** Could be a data connector in future; MCP itself is not a
  research contribution.

### LSEG Workspace; S&P Capital IQ Pro / Kensho
- **Publicly described:** Market data, news, company information and research tools.
  Kensho's FIND work is a benchmark contribution, not in itself evidence of a shipped
  inconsistency verifier.
- **Strengths:** Enterprise datasets and professional workflows.
- **Weaknesses / unknowns:** No hands-on test conducted; do not infer that the vendors
  lack features based on public product pages.

## 2. AI-native research platforms

AlphaSense, Quartr, Brightwave and Octus publicly market AI-enabled search or research
workflow products in different coverage areas. This reconnaissance did not verify their
full feature sets, prices, architectures, accuracy or consistency-check functionality.
A product comparison should record product edition/date, corpus entitlement, task prompt,
source references, numeric verification and reproducibility. No absence claim is justified.

## 3. Market surveillance and manipulation tools

- **NSE/SEBI surveillance:** Regulatory reports document exchange surveillance frameworks
  and cases. The exact proprietary system architecture is not publicly assessed here.
- **Academic systems:** GDet (ACM 2025) and FiFrauD (ACM TKDD 2024) are research systems
  using graph methods for manipulation/fraud detection. They are not equivalent to a
  commercial platform feature and address trading activity, not disclosure text.
- **Differentiation for FinConsist:** Different problem and corpus; no claim that market
  surveillance products lack other capabilities.

## 4. Research prototypes / benchmarks

| System | Publicly described role | Key boundary |
|---|---|---|
| FIND | Long-document inconsistency benchmark | Does not itself establish an automatic financial filing product |
| QN-Check | Controlled quantitative verifier (preprint) | Uses manually normalized input; data/code availability needs confirmation |
| SBID-FD | Synthetic fine-grained inconsistency benchmark | Synthetic and classification-oriented |
| FinanceBench | Open-book financial QA benchmark | QA, not contradiction detection |
| FinQA / TAT-QA | Numeric and hybrid table-text QA datasets | Evaluate answer reasoning, not cross-claim consistency |
| FMDLlama / FinFact | Financial misinformation classification/explanation | External claim verification, not internal disclosure consistency |
| FactRAG / HybridRAG | Financial/regulatory GraphRAG experiments | Retrieval methods, not a complete numeric verifier |

## 5. Competitive differentiation hypothesis (to validate)

| Dimension | Publicly visible market direction | Proposed FinConsist question |
|---|---|---|
| Main workflow | Search, retrieval, summaries, assistant workflows | Can a verifier flag conflicts with direct source evidence? |
| Numeric handling | Product capabilities not independently assessed | Does deterministic interval checking lower arithmetic error? |
| Context alignment | Not assessed in product trials | Does explicit period/scope/unit/basis alignment improve precision? |
| Evidence | Some vendors advertise sourced answers | Can every claim, comparison and calculation be replayed? |
| India reports | Product-specific coverage unknown | Can BSE/NSE annual-report format be handled reproducibly? |
| Access | Commercial data licenses and entitlements may apply | Can a public-data student prototype be evaluated independently? |

**Conclusion:** FinConsist's differentiation remains a hypothesis until vendor capability
checks, patent search and user interviews are complete. It is safer to position the work as
an independent academic evaluation of an end-to-end verification workflow, not as a claim
that incumbents cannot do it.
