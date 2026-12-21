# Automated Verification of Corporate Disclosures in India: A Critical Review

**Project report — secondary research**
**Student name:** [Enter name]
**Enrollment number:** [Enter enrollment number]
**Programme:** Master of Computer Applications (MCA)
**Institution:** Amity University Online
**Faculty guide:** [Enter guide name]
**Submission date:** 21 December 2026

**Report body word count:** approximately 2,385 words including tables and excluding title page, extended abstract and references. Confirm the college's counting rules in its submission portal.

## Extended abstract

Indian listed companies publish annual financial statements and Business Responsibility and Sustainability Reports (BRSR) containing structured figures, narrative explanations, comparative periods and, increasingly, machine-readable XBRL data. An apparent discrepancy may indicate a real inconsistency, but it may also result from comparing different entities, measures, reporting periods, organizational boundaries, units or accounting bases. This critical secondary review maps how automated systems and evaluation studies address disclosure verification, and assesses what the available evidence can support for Indian reporting contexts.

The review uses a structured, purposive search and source-screening approach. It compares selected peer-reviewed studies, recent preprints, institutional BRSR analyses, public software repositories, commercial product descriptions and XBRL guidance. Sources are classified by task and evidence strength: narrative–table matching, contradiction detection, long-document inconsistency discovery, structured-statement verification, BRSR consistency checks and product claims. No performance meta-analysis is attempted because the tasks, datasets, labels, jurisdictions and metrics are not comparable. No software was built, no product was independently tested and no new company-level data were collected.

The literature demonstrates that the broad premise of automated disclosure verification is established. Research has matched narrative KPIs to financial tables, detected contradictions, and tested LLMs on seeded long-document errors. Newer benchmarks examine XBRL statement consistency and financial-document errors. Indian BRSR research documents material context issues, including units, calculation denominators and changes between standalone and consolidated reporting. Indian projects and vendors also advertise page-level verification, XBRL comparison and BRSR validation rules. However, evidence quality varies sharply: some academic datasets are proprietary or synthetic; recent preprints use manually normalized or controlled inputs; open-source results are self-reported; vendor descriptions are not independent evaluations; and reported metrics measure different tasks.

The review therefore rejects a claim that a new general-purpose financial-disclosure checker is novel or that no Indian tools exist. A narrower, defensible contribution is an evidence map that distinguishes what systems claim from what has been independently evaluated, and identifies how context and abstention are handled. The main unresolved issue is not whether validation features exist, but whether independent evidence demonstrates reliable end-to-end performance across Indian financial and BRSR disclosures. A larger database search and supervisor review are required before claiming that this is a literature gap. The report concludes with recommendations for evaluating context-safe verification, reporting limitations, and keeping human review responsible for final judgments.

**Keywords:** financial disclosure; BRSR; XBRL; consistency checking; verification; artificial intelligence; India

## 1. Introduction

Corporate reports communicate through financial tables, explanatory notes, management discussion, and year-on-year comparisons. Repeated figures and claims can become inconsistent during drafting, revision or conversion between document formats. Automated checks could help reviewers locate possible mismatches, but a comparison is valid only when the evidence refers to the same entity, metric, period, scope, unit and accounting basis. Similar issues arise in BRSR: a change in reporting boundary or measurement method can create an apparent trend even when operational performance has not changed.

The research problem is not simply arithmetic. A value in a narrative may use a different measure from a similarly named table row; a BRSR intensity may use a different denominator; and a PDF may not agree with its structured XBRL instance. A system that flags any difference as a contradiction risks false alarms. A system that assumes a match without checking context risks false reassurance. Consequently, verification systems should expose evidence, distinguish a contradiction from non-comparability or missing information, and allow human review.

This report investigates the current evidence on automated verification of corporate financial and sustainability disclosures, with attention to Indian reporting. It is a secondary-research review, not a software proposal or a performance evaluation. The college guideline requires secondary research. Accordingly, the report does not claim that a prototype was implemented, does not present new experiments, and does not treat product marketing as independent evidence.

### 1.1 Objectives

1. Classify the main automated disclosure-verification tasks and their evidence sources.
2. Compare selected studies on data, metrics, limitations and reproducibility.
3. Map Indian financial/BRSR reporting context to existing academic, project and commercial approaches.
4. Distinguish demonstrated results from preprint, repository and vendor claims.
5. Recommend a defensible evaluation agenda without asserting an unverified novelty claim.

## 2. Methodology

A structured, purposive search was conducted on 21 December 2026 using web-indexed scholarly and publisher pages, arXiv, ACL Anthology, DOI records, Research Square, GitHub project pages, institutional BRSR reports and product pages. Search concepts combined financial/annual reports, corporate disclosures or BRSR with consistency, contradiction, validation, verification, cross-checking, reconciliation, XBRL and units/boundaries. Reference lists and citations in directly relevant papers were used to identify earlier work, including numerical formula extraction and table/text matching.

Sources were included when they directly studied, implemented, evaluated or specified a check on corporate financial or sustainability disclosures, or supplied Indian reporting-context evidence needed to interpret such checks. Financial question-answering, fraud prediction, sentiment analysis and generic report summarization were excluded unless they had a direct verification component. Vendor pages and repository READMEs were retained only as market/project descriptions, not as peer-reviewed performance evidence.

For each source, the review recorded publication status, jurisdiction, input representation, unit of analysis, task, context fields, dataset construction, evaluation metric, data/code access, and limitations. Evidence was grouped into (a) peer-reviewed research, (b) preprints, (c) Indian reporting-quality studies, (d) public projects, (e) vendor claims, and (f) standards or institutional materials. The sources were synthesized descriptively. Scores were not pooled because accuracy, micro-F1, recall, extraction precision and seeded-error detection measure different tasks over different datasets.

This is a rapid critical review, not a registered or exhaustive systematic review. University database searches in Scopus and Web of Science, duplicate screening by two reviewers, and a full-text audit of every search result were not completed. Very recent preprints may change status, and search coverage may omit work not indexed by the sources consulted. These limits constrain any claim about absence or novelty.

## 3. Findings

### 3.1 Verification is an established, multi-task research area

Earlier work already demonstrates numerical comparison between narrative statements and tables. Hillebrand et al. (2022) describe KPI-Check, which extracts KPIs from German financial-report sentences, links them to balance-sheet or profit-and-loss table entries, and then compares values with unit and scale information. It reports 73.00% micro-F1 for matching. The study uses 7,548 annual reports and a random document split, but withholds its dataset and code because of an industrial project. It also limits tables to balance sheets and profit-and-loss statements; its automatically generated labels can miss real mismatches when the values themselves disagree. These features make it a close precedent, while its language, table scope and data-release limits constrain generalization.

Ali et al. (2023) also directly address table–text consistency in German financial documents. Their pipeline embeds table and text KPIs and checks whether they refer to the same measure. The publisher abstract reports 72.81% accuracy for an experiment using English-translated KPIs with Tabbie table embeddings. This result measures a narrow matching task, not end-to-end report error detection, and should not be directly compared with KPI-Check's micro-F1.

Cao, Li, Luo, and Yao (2018) describe formula extraction from verbal financial claims and numerical cross-checking against table data, showing that the general numerical claim/table problem predates current LLM systems. CoFiTCheck (Pang, Cao, Zhou, Li, and Luo, 2025) studies repeated numerical mentions across tables in disclosure documents using a coarse-to-fine LLM approach. Together these works make an unqualified claim that automated numerical cross-checking is new untenable.

A related but distinct line detects semantic contradictions between financial-report passages. Deußer et al. (2023a) report 89.55% F1 on a financial contradiction dataset. Their task is sentence/paragraph contradiction classification, not necessarily extraction and context alignment across a complete report. The final dataset has 626 pairs, including manually constructed contradictions and matched paragraph pairs; the authors describe proprietary or confidential data, limiting independent replication. A later IEEE BigData paper by Deußer et al. (2023b) uses LLMs and paragraph-embedding clustering in zero-shot evaluation over three datasets, but does not report one common quantitative score in the abstract. These studies show that text contradiction detection also has prior art, while task definitions and public-data limits complicate comparison.

### 3.2 Newer benchmarks test different parts of the problem

Lovering et al.'s (2026) FIND benchmark contains 125 development and 375 test documents with expert-inserted inconsistencies and requires evidence spans. The best reported model recovered 64% of planted inconsistencies. The paper also reports that reviewers judged 136 of 196 model suggestions on 50 original research papers to be legitimate inconsistencies. FIND is valuable for long-document discovery and evidence localization, but its main benchmark uses inserted errors and explicitly excludes inconsistencies requiring external database checks.

FinVerBench (Panda, 2026) tests numerical consistency in SEC XBRL financial statements for 43 S&P 500 firms using controlled perturbations. Its study emphasizes calibration and observability: rendering and rounding alter apparent recall, and prompts can produce excessive false positives on clean statements. Because it uses structured statements and seeded errors, it does not establish performance on narrative-to-table extraction or Indian filings.

FinED-Bench (He et al., 2026) covers a wider set of financial-document error types and reports weaker results on reasoning errors than on simpler categories. Its benchmark uses generated or modified errors with model-based filtering and human review; it remains a preprint. A separate SBID-FD study (Kumar, Vidyaratne, Ghosh, Chakrabarti, & Farahat, 2026) classifies already-inconsistent synthetic passages into 11 categories. Its best fine-tuned encoder reaches 61.9% accuracy, rising to 65.3% with reference evidence spans. That is evidence about error typing and localization, not an end-to-end detector that discovers errors in arbitrary reports.

A December 2026 Research Square preprint on quantitative–narrative inconsistency makes comparison context explicit through entity, metric, period, scope, unit and accounting-basis fields; it applies rounding-aware checks and separates contradiction from insufficient or incomparable evidence (Jain, 2026). It reports 24 correct outcomes in 24 constructed cases using manually normalized inputs. The work directly addresses context-safe verification as a method, but does not evaluate automatic extraction, natural error prevalence, or performance on arbitrary Indian reports. It is a recent preprint, not established evidence of general system performance.

### 3.3 Indian reporting context and available approaches

Indian reporting introduces practical context dimensions: standalone versus consolidated information, Ind AS disclosures, Indian number grouping and units, and BRSR boundaries and sector-specific metrics. CFA Institute and CFA Society India (2026) analyzed BRSR disclosures from 300 listed companies over FY2022–23 to FY2024–25 and consulted market participants. Their report identifies the need for consistent units, stable calculation methods and transparent reporting boundaries. Gokhale (2024) similarly describes unit ambiguity and inconsistent intensity denominators in sampled BRSR disclosures. These studies document data-quality and comparability problems; they do not test AI verifier accuracy.

An October 2026 Research Square preprint, *The Gap between ESG Disclosure and Actual Performance: Evidence from India’s BRSR Core Reporting* (2026), evaluates disclosure quality using NSE XBRL filings for 99 NIFTY-50 firm-years. It examines completeness, comparability and accuracy alongside sector-adjusted KPI performance, and recommends machine-readable checks. This is a small, two-year preprint study rather than a validated AI system, but it shows that BRSR data quality has already been studied directly.

Public software projects narrow any claim that Indian tools are absent. FinLens describes Indian annual-report extraction, page/quote verification, unit-aware calculations and XBRL comparison (Vinit230606, 2026). Its README reports 91.9% extraction accuracy within ±0.5% on 99 figures from 11 companies and 98.9% precision among figures marked verified. The same README documents a capex definition mismatch and weak total-liabilities coverage. These are self-reported results, not an independent benchmark. GRASP is a public BRSR/XBRL analysis project that describes principle classification, claim-versus-figure signals, periods, assurance flags and consistency-review outputs (PurabKeshwani, 2026). Its README reports classifier agreement with taxonomy-derived weak labels; it does not establish end-to-end numerical auditing accuracy.

Commercial product descriptions also overlap the proposed scope. Indian BRSR vendors including RSustain advertise completeness, unit, boundary, period and cross-field validation. Because these pages are written by vendors, they establish advertised presence only; product performance, supported edge cases and actual customer use were not independently tested (RSustain, n.d.). The appropriate conclusion is neither “the market has solved this” nor “no product exists.” Rather, the public evidence shows overlapping offerings but does not establish independently verified coverage or reliability.

## 4. Comparative interpretation

**Table 1. Task and evidence comparison**

| Approach | Primary task | Evidence/input | Main reported result or status | Key limitation |
|---|---|---|---|---|
| KPI-Check | Narrative KPI ↔ statement table matching | German reports; text and balance-sheet/P&L tables | 73.00% micro-F1 | Restricted tables; private data/code; random document split |
| Ali et al. | Text KPI ↔ table KPI matching | German documents and translated KPIs | 72.81% accuracy on one model/translation setup | Narrow task; not directly comparable with KPI-Check |
| Deußer et al. | Passage contradiction classification | Financial report sentence/paragraph pairs | 89.55% F1 on proprietary financial set | Not end-to-end report extraction; limited reproducibility |
| FIND | Long-document inconsistency discovery and evidence spans | Expert-inserted document errors | 64% recall for best reported model | Seeded benchmark; excludes external database verification |
| FinVerBench | Numerical statement consistency | SEC XBRL plus controlled perturbations | Calibration-sensitive; rendering changes recall | Structured US statements, not narrative extraction or India |
| FinED-Bench / SBID-FD | Broad error detection / known-conflict typing | Modified documents / synthetic passages | Preprint results are task-specific | Generated errors; SBID-FD assumes conflict already known |
| QN-Check | Context-gated quantitative–narrative verification | Manually normalized claims/facts | 24/24 constructed cases | Oracle/manual inputs; preprint, no end-to-end performance |
| FinLens / GRASP | Indian annual-report / BRSR analysis | Reports, PDF or XBRL | Public projects with author-reported evaluations | No independent full-system benchmark |
| BRSR validators | Filing readiness and disclosure rules | Structured user-entered data / XBRL | Vendor pages advertise rule coverage | No independent performance evaluation |

The table reveals why “best accuracy” is not a meaningful conclusion across this landscape. KPI-Check evaluates semantic matching; Deußer et al. evaluate passage-level contradiction labels; FIND evaluates discovery and evidence localization; FinVerBench tests seeded numerical violations in structured data; and SBID-FD assumes a conflict and predicts its type. Each has a different unit of analysis, benchmark construction and denominator. A comparative review should map those distinctions rather than make a leaderboard.

The Indian setting also weakens a simple “missing technology” argument. There are research studies on BRSR data quality, public projects, and vendors advertising validation features. The defensible research question is about evidence quality and contextual coverage: which checks have been independently measured, on what data, with which context fields, and where results remain unverified? The present scan suggests an evidence gap, but does not yet prove that no prior review has already mapped this intersection. Existing broad reviews of AI in financial reporting and BRSR must be screened in full before asserting originality.

## 5. Recommendations

1. **Treat context as part of the validation target.** Record entity, metric definition, period, scope or organizational boundary, unit/scale and accounting basis. For BRSR, retain methodology and reporting-boundary changes. If a context field is absent, return “not comparable” or “unresolved” rather than “contradicted.”
2. **Separate task-level evaluation.** Report extraction, matching, numeric comparison, contradiction discovery, evidence localization and abstention separately. Define denominators and class balance; do not compare headline metrics across unrelated datasets.
3. **Prefer authoritative structured evidence when appropriate, but reconcile representations.** XBRL enables rule-based checks, yet PDF and XBRL can diverge. Document which representation is authoritative for each test and treat disagreement as a review signal, not automatic proof of error.
4. **Disclose evidence quality.** Mark peer-reviewed results, preprints, source-code projects, vendor claims and standards separately. Report data access, splits, annotation procedures, failures, licenses and external-validity limits.
5. **Keep human judgment responsible.** A system flag is not a fraud finding, materiality judgment or assurance opinion. Reviewers need traceable evidence and a route to challenge or resolve each alert.
6. **Do not claim a novel Indian verifier yet.** A full database search, full-text review of adjacent studies, and supervisor validation are prerequisites for finalizing a research-gap claim.

## 6. Conclusion

Automated corporate-disclosure verification is not a new general idea. Prior academic systems match narrative and tabular KPIs, detect financial passage contradictions, search long documents for inserted inconsistencies, and test numerical consistency in structured statements. Indian BRSR reporting studies describe unit, denominator and boundary issues; public projects and vendors also advertise India-specific verification features.

The evidence is fragmented rather than directly comparable. Some systems use private datasets, some use generated errors, some evaluate one component, and product pages make claims without independent benchmarks. Therefore, this report does not conclude that current tools are accurate or that the practical problem is solved. It concludes that a broad novelty claim is unsupported and that any useful next study should critically map task definitions, context coverage and evidence strength.

A structured secondary review appears compatible with the college brief, but the research gap remains provisional until Scopus/Web of Science or equivalent database searches, reference chaining, full-text screening and supervisor review are complete. No implementation or new empirical evaluation is claimed.

## References

Ali, S. M., Deußer, T., Houben, S., Hillebrand, L., Metzler, T., & Sifa, R. (2023). Automatic consistency checking of table and text in financial documents. *Proceedings of the Northern Lights Deep Learning Workshop, 4*. doi:10.7557/18.6816

Cao, Y., Li, H., Luo, P., & Yao, J. (2018). Towards automatic numerical cross-checking: Extracting formulas from text. In *Proceedings of the 2018 World Wide Web Conference* (pp. 1795–1804). doi:10.1145/3178876.3186166

CFA Institute, & CFA Society India. (2026). *The current state of BRSR in corporate India 2.0: Improving sustainability disclosures, better data consistency, and enhanced reporting quality*. doi:10.56227/26.1.11

Deußer, T., Pielka, M., Pucknat, L., Jacob, B., Dilmaghani, T., Nourimand, M., Kliem, B., Loitz, R., Bauckhage, C., & Sifa, R. (2023a). Contradiction detection in financial reports. *Proceedings of the Northern Lights Deep Learning Workshop, 4*. doi:10.7557/18.6799

Deußer, T., Leonhard, D., Hillebrand, L., Berger, A., Khaled, M., Heiden, S., Dilmaghani, T., Kliem, B., Loitz, R., Bauckhage, C., & Sifa, R. (2023b). Uncovering inconsistencies and contradictions in financial reports using large language models. In *Proceedings of the 2023 IEEE International Conference on Big Data* (pp. 2814–2822). doi:10.1109/BigData59044.2023.10386673

Gokhale, S. (2024, November 27). *Improving Business Responsibility and Sustainability Reporting by Indian listed entities*. Prayas (Energy Group). Retrieved from https://energy.prayaspune.org/power-perspectives/improving-business-responsibility-and-sustainability-reporting-by-indian-listed-entities

He, Y., Gu, Z., Hu, Z., Zhou, Y., Shen, H., Liang, J., Dai, Z., Ma, S., Yu, F., Xiao, Y., & Li, Z. (2026). Are large language models reliable reviewers? A benchmark for error detection in financial documents [Preprint]. arXiv:2608.12342. Retrieved from https://arxiv.org/abs/2608.12342

Hillebrand, L., Deußer, T., Dilmaghani, T., Kliem, B., Loitz, R., Bauckhage, C., & Sifa, R. (2022). Towards automating numerical consistency checks in financial reports. In *Proceedings of the 2022 IEEE International Conference on Big Data*. Retrieved from https://arxiv.org/abs/2211.06112

Jain, D. (2026, December 20). *Quantitative–narrative inconsistency detection in corporate reports* [Preprint]. Research Square. doi:10.21203/rs.3.rs-12084664/v1

Kumar, A., Vidyaratne, L., Ghosh, D. D., Chakrabarti, A., & Farahat, A. K. (2026). Diagnosing fine-grained inconsistency classification in financial disclosure text [Preprint]. arXiv:2607.26368. Retrieved from https://arxiv.org/abs/2607.26368

Lovering, C. J., Ebner, S., Smock, B., Krumdick, M., Rabbani, S., Muhammad, A., Reddy, V., & Tanner, C. (2026). On finding inconsistencies in documents. *Findings of the Association for Computational Linguistics: ACL 2026*, 33523–33564. doi:10.18653/v1/2026.findings-acl.1675

Panda, S. (2026). FinVerBench: Benchmark validity and calibration in large language model financial statement verification [Preprint]. arXiv:2605.29586. Retrieved from https://arxiv.org/abs/2605.29586

Pang, C., Cao, Y., Zhou, G., Li, H., & Luo, P. (2025). Document-level tabular numerical cross-checking: A coarse-to-fine approach [Preprint]. arXiv:2506.13328. Retrieved from https://arxiv.org/abs/2506.13328

PurabKeshwani. (2026). *GRASP: BRSR analysis and transparency scoring* [Computer software]. Retrieved from https://github.com/PurabKeshwani/brsr-ai

RSustain. (n.d.). *Pre-assurance validator*. Retrieved December 21, 2026, from https://india.rsustain.com/pre-assurance-validator/

*The gap between ESG disclosure and actual performance: Evidence from India’s BRSR Core reporting*. (2026, October 20). [Preprint]. Research Square. doi:10.21203/rs.3.rs-11408132/v1

Vinit230606. (2026). *FinLens: Verified AI for Indian annual reports* [Computer software]. Retrieved from https://github.com/Vinit230606/finlens
