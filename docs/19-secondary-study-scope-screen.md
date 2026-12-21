# 19 — Secondary-Study Scope Screen (Phase 0B)

**Checkpoint:** 21 Dec 2026 UTC
**Decision:** The original build remains **NO-GO**. A focused secondary-study topic is **conditionally plausible**, but the novelty/gap claim is **not yet validated**.
**Purpose:** Decide the next research question and a search protocol before writing a proposal or college report.

## 1. Updated finding

The targeted follow-up materially broadens the counterevidence found in `docs/18-gap-validation-findings.md`:

- Numerical cross-checking across narrative and tables dates back at least to Cao et al. (2018), which extracts formulas from text and compares them with financial indicators in tables. Its publisher page could not be fetched in this pass; the abstract/metadata surfaced in search and the paper is cited by later work. Treat the exact dataset/results as a lead pending full-text verification.
- Hillebrand et al. (2022), Ali et al. (2023), Deußer et al. (2023), FIND (2026), FinVerBench (2026), FinED-Bench (2026), and the SBID-FD classification study address different parts of financial-document verification. The tasks and labels are not interchangeable; some detect, some match, some verify structured statements, and some classify an already-known conflict.
- An additional table-to-table numerical matching paper, CoFiTCheck (2025 preprint), works on repeated quantitative facts across tables in disclosure documents. It is another direct methodological precedent, not a solved end-to-end narrative verifier.
- Indian BRSR software vendors publicly market cross-field calculations, units, reporting-boundary, prior-period and assurance-readiness checks. These are vendor claims, not independently validated results.
- Public Indian projects include FinLens (annual-report extraction and XBRL comparison) and GRASP (BRSR/XBRL classification and consistency-review signals). Their code/README claims matter to landscape coverage, but their self-reported evaluation has limitations and does not establish production reliability.
- BRSR disclosure-quality studies already evaluate reporting completeness, unit consistency, calculation accuracy, boundaries and comparability. A 2026 preprint analyzes machine-readable BRSR Core data for 99 NIFTY-50 firm-years and explicitly recommends machine-readable consistency checks. Thus “India has no validation methods or consistency studies” is not supportable.
- Broader AI/accounting and BRSR literature reviews already exist. This blocks an unqualified “first review” claim. A narrowly defined evidence map at the intersection of verification task, Indian reporting context and evidence quality may still be useful, but its distinctiveness must be checked against full review texts and database searches.

## 2. Candidate secondary-study question (working only)

**Working title (9 words):** *Automated Disclosure Validation in India: An Evidence-Mapping Review*

**Primary question:** What automated validation tasks and evidence are reported for corporate financial and BRSR disclosures, and how do published methods, Indian projects, commercial claims and Indian reporting requirements address context (entity, metric, period, scope/boundary, unit and accounting basis)?

**Possible subquestions:**
1. Which task is being checked: arithmetic, repeated-fact matching, narrative-to-table reconciliation, contradiction classification, cross-statement reconciliation, XBRL validation, BRSR completeness, or cross-period comparability?
2. What is the evidence source: human-readable PDF/text, structured XBRL, both, or external data?
3. What comparison context is retained or required (entity, metric definition, reporting period, standalone/consolidated, segment, unit/scale, accounting basis, BRSR boundary/methodology)?
4. What evaluation is reported (dataset/source, split, labels, metrics, abstention, error analysis, data/code availability), and what does it actually establish?
5. Which India-specific context conditions have empirical evidence, and which are mentioned only in a standard, vendor page or research proposal?

This should be a **critical scoping/evidence-mapping review**, not a meta-analysis and not a claim that an unserved product opportunity has been proven. In 2,000–3,500 words, the project could synthesize a bounded corpus, explain task non-comparability and identify where evidence is absent or weak. It must not imply absence merely because a search result was not found.

## 3. Preliminary evidence map

| Evidence stream | Examples checked | What can be synthesized | Main limit |
|---|---|---|---|
| Narrative/table numerical consistency | Cao et al. 2018 (formula extraction; publisher page fetch failed); KPI-Check 2022; Ali et al. 2023 | KPI extraction/matching, numeric comparison, unit/scale handling, table constraints | Older work often German/Chinese or restricted table types; proprietary/non-public data is common |
| Financial-report contradiction and long-document detection | Deußer et al. 2023; IEEE BigData 2023; FIND 2026; FinED-Bench 2026 | Sentence-pair semantic contradiction vs seeded document-level error discovery; evidence spans and task limits | Benchmarks differ; many use inserted/constructed errors; not necessarily India-specific or real-world prevalence |
| Structured statement verification | FinVerBench 2026; XBRL validation rules | Accounting identities, controlled perturbations, observability, calibration, taxonomy/business rules | Structured data and US-centric; not equivalent to finding narrative mismatches in arbitrary PDFs |
| Fine-grained inconsistency classification | SBID-FD study 2026 | Type taxonomy, localization/typing distinction | Synthetic passages; assumes an inconsistency is already present; not full-report detection |
| Context-aware numeric verification | QN-Check preprint (20 Dec 2026) | Context-gated evidence matching, rounding intervals and abstention | 24 constructed cases on manually normalized/oracle inputs; preprint, not end-to-end extraction |
| India annual-report tools/projects | FinLens; GRASP | How current Indian prototypes describe entity/scope/page evidence, deterministic calculation and structured filings | README/self-reported claims; not independent comparison; GRASP labels and numerical evaluation are bounded |
| India BRSR validation products | RSustain validator/XBRL generator; EcoActive product page | Market claims around units, boundaries, periods, cross-field checks and assurance readiness | Vendor pages only; no product access or verified feature/performance tests in this study |
| India BRSR reporting-quality studies | CFA Institute/NSE/CFA Society India 2024/2026; Prayas 2024; Research Square 2026 preprint | Real reporting context: unit ambiguity, standalone/consolidated boundary, denominators, methodology changes and XBRL quality | Studies evaluate data/report quality, not usually AI-system efficacy; samples and definitions differ |
| Existing reviews | AI/blockchain reporting SLR (Information, 2026); AI/accounting SLR (Research Horizon, 2026); BRSR review articles | Adjacent review coverage and duplication guardrail | Broad reviews vary in scope and quality; full-text comparison needed before novelty wording |

## 4. Preliminary source quality rules

Keep evidence types separate in the final synthesis:

- **Peer-reviewed research:** use full papers where possible; record task, data, unit of analysis, metrics and limitations.
- **Preprints:** eligible as current signals only if clearly labelled; do not treat as settled consensus.
- **Open-source projects:** record repository documentation, release/code status, data licence and reproducibility separately from peer-reviewed evidence. Do not repeat README metrics without the author-claim caveat.
- **Vendor pages:** use only to document advertised presence/capabilities. Do not infer accuracy, market share or actual use from marketing copy.
- **Regulatory/standards and institutional reports:** use to define Indian reporting context and rule-based validation requirements, not as AI performance evidence.
- **Search-result snippets:** leads only. Cite or extract the primary page/PDF before using a factual claim. Patent aggregators are not a basis for legal conclusions.

Never compare 73% micro-F1, 72.81% accuracy, 89.55% F1, 64% recall, extraction precision or seeded-error accuracy as if they were a common leaderboard. Their tasks, denominators, data, label construction, context and test distributions differ.

## 5. Preliminary review protocol to test feasibility

1. **Databases:** Scopus and Web of Science via university access if available; Google Scholar/Crossref for citation chasing; ACL Anthology, IEEE Xplore, ACM DL, arXiv and publisher repositories for computer-science primary work; Research Square for labelled preprints; official SEBI/NSE/BSE/XBRL sources for Indian reporting context.
2. **Search blocks:**
   - (financial report OR annual report OR corporate disclosure OR BRSR) AND (consistency OR contradiction OR verification OR validation OR cross-check OR reconciliation)
   - (table-text OR narrative-to-table OR quantitative-narrative OR numerical cross-check) AND (financial OR report)
   - (BRSR OR Indian ESG disclosure OR Indian XBRL) AND (validation OR consistency OR data quality OR unit OR boundary)
   - (XBRL OR iXBRL) AND (financial statement validation OR calculation rule OR consistency check)
3. **Time window:** 2018–21 Dec 2026, with seminal older work retained by citation chaining. Include English sources; record language and country as study attributes, not implicit exclusions.
4. **Inclusion:** a source must directly evaluate, describe, standardize or systematically synthesize a check applied to corporate financial/sustainability disclosures, or provide Indian rules/data-quality evidence needed to interpret such checks.
5. **Exclusion:** investment prediction, fraud scoring, sentiment-only studies, generic financial QA without a verification judgment, accounting-process automation unrelated to disclosure validation, and unsupported vendor claims presented as research evidence. Vendor pages can remain in a separate market-landscape appendix.
6. **Screening/extraction:** deduplicate; screen title/abstract; full-text screen; keep an exclusion log; extract jurisdiction, reporting type, task, evidence sources, context fields, labels, dataset size/source, split, metrics, code/data access, publication status, limitations and source type. Use one second reviewer (supervisor/classmate) for a sample if feasible; otherwise report single-reviewer screening as a limitation.
7. **Synthesis:** descriptive evidence map and task taxonomy; do not pool scores. Separate (a) systems tested on real reports, (b) controlled synthetic/injected benchmarks, (c) rule checks on XBRL, (d) prototypes/vendor claims, and (e) BRSR data-quality studies.

This protocol is **provisional**; final search strings and inclusion rules require supervisor agreement. Do not call the project a PRISMA systematic review unless the search, screening and reporting actually meet that standard. A scoping review/evidence map is a better fit for heterogeneous methods and source types.

## 6. Decision and next gate

**Conditional GO only for the review-protocol feasibility check; NO-GO on any “no one has built this” claim.** A review can fit the college's secondary-research requirement without building a prototype. The review's defensible contribution would be a transparent comparison of task definitions, India-context coverage and evidence quality—not invention of a new verifier.

Before approving even this study:

- Run the planned database searches and full-text screen; check cited review papers and references of key systems.
- Verify the 2018 Cao paper and relevant newer full texts (including CoFiTCheck and the 2023 IEEE LLM paper).
- Check whether the 2026 BRSR preprints and project papers are real, stable, properly cited and eligible under the college/supervisor's standards.
- Confirm that the resulting corpus contains enough credible, directly relevant sources to sustain the 2,000–3,500-word report.
- Ask the supervisor whether a secondary scoping/evidence-mapping review satisfies the project brief and whether product pages may be used only as contextual evidence.

Until these checks pass, keep the title and question as working options. Do not write the final report, claim novelty, or resume implementation.

## Primary links checked in this screen

- [KPI-Check (2022)](https://arxiv.org/abs/2211.06112)
- [Automatic Consistency Checking of Table and Text (2023)](https://doi.org/10.7557/18.6816)
- [Financial Report Contradiction Detection (2023)](https://doi.org/10.7557/18.6799)
- [Cao et al., formula extraction for numerical cross-checking (2018)](https://doi.org/10.1145/3178876.3186166)
- [CoFiTCheck table cross-checking (2025 preprint)](https://arxiv.org/abs/2506.13328)
- [FIND (2026)](https://aclanthology.org/2026.findings-acl.1675/)
- [FinVerBench (2026 preprint)](https://arxiv.org/abs/2605.29586)
- [FinED-Bench (2026 preprint)](https://arxiv.org/abs/2608.12342)
- [SBID-FD classification study (2026 preprint)](https://arxiv.org/abs/2607.26368)
- [QN-Check (2026 preprint)](https://www.researchsquare.com/article/rs-12084664/v1)
- [FinLens repository](https://github.com/Vinit230606/finlens)
- [GRASP BRSR analysis repository](https://github.com/PurabKeshwani/brsr-ai)
- [RSustain pre-assurance validator](https://india.rsustain.com/pre-assurance-validator/)
- [BRSR Core data-quality study (2026 preprint)](https://www.researchsquare.com/article/rs-11408132/v1)
- [CFA Institute/CFA Society India BRSR 2.0 report](https://rpc.cfainstitute.org/research/reports/2026/current-state-brsr-corporate-india)
- [AI and blockchain in financial reporting SLR (2026)](https://doi.org/10.3390/info17040390)
- [AI in accounting and financial reporting SLR (2026)](https://doi.org/10.54518/rh.6.3.2026.1132)
