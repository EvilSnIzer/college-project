# 15 — Research References with Verified Links (Deliverable 15)

**Verification note:** Links below were checked through live web search on 21 Dec 2026
or retained from the initial research session. “Verified” means the bibliographic page
or abstract was discoverable; it does **not** mean full-text access, independent replication,
or peer review unless explicitly stated. Any source not actually inspected in full is
identified accordingly. Search-results snippets were not treated as a substitute for a
full paper's methods/limitations.

## A. Core inconsistency / verification research

1. Lovering, C. J., Ebner, S., Smock, B., Krumdick, M., Rabbani, S., Muhammad, A., Reddy,
   V., & Tanner, C. (2026). **On Finding Inconsistencies in Documents.** Findings of ACL 2026,
   pp. 33523–33564. Peer-reviewed proceedings. [ACL PDF](https://aclanthology.org/2026.findings-acl.1675.pdf) ·
   [arXiv:2512.18601](https://arxiv.org/abs/2512.18601) ·
   [Kensho project / dataset summary](https://kensho.com/news/can-llms-be-trusted-to-automatically-detect-inconsistencies-within-documents).
   Findings cited: 500 docs (125 dev, 375 test), median 35k tokens, GPT-5 64% recall;
   prompt-model benchmark; long-context and structural failure modes. Commercial research
   page reports later GPT-5.5 76%; not the original peer-reviewed model comparison.
2. **QN-Check: Quantitative–Narrative Inconsistency Detection in Corporate Reports.**
   Research Square preprint, submitted 20 Dec 2026 (provisional citation; authors/publication
   metadata to confirm from page). [Research Square](https://www.researchsquare.com/article/rs-12084664/v1).
   Search result abstract verified 20 Dec 2026. Oracle/manual-normalised inputs, 24 constructed
   cases; not peer-reviewed as of this research checkpoint. Use cautiously; verify full text
   and version before citing in final thesis.
3. Kumar, A., Vidyaratne, L., Ghosh, D. D., Chakrabarti, A., & Farahat, A. K. (2026).
   **Diagnosing Fine-Grained Inconsistency Classification in Financial Disclosure Text.**
   arXiv:2607.26368. Preprint. [arXiv abstract](https://arxiv.org/abs/2607.26368) ·
   [HTML](https://arxiv.org/html/2607.26368v1). Snapshot of synthetic SBID-FD, 5,940 cases,
   11 labels; version updated Oct 2026. Not peer-reviewed status verified here.

## B. Financial QA, tables and numerical reasoning

4. Islam, P., Kannappan, A., Kiela, D., Qian, R., Scherrer, N., & Vidgen, B. (2023).
   **FinanceBench: A New Benchmark for Financial Question Answering.** arXiv:2311.11944.
   Preprint/benchmark. [arXiv](https://arxiv.org/abs/2311.11944). Search result confirms 10,231
   questions, tested 16 model configurations on a 150-case manually reviewed sample; reported
   GPT-4-Turbo+RAG 81% incorrect/refused on that evaluated subset. Do not generalise to all
   current models or tasks.
5. Zhu, F., Lei, W., Huang, Y., Wang, C., Zhang, S., Lv, J., Feng, F., & Chua, T.-S. (2021).
   **TAT-QA: A Question Answering Benchmark on a Hybrid of Tabular and Textual Content in Finance.**
   ACL 2021. Peer-reviewed. [ACL Anthology](https://aclanthology.org/2021.acl-long.254/) ·
   [arXiv:2105.07624](https://arxiv.org/abs/2105.07624) ·
   [dataset repository](https://github.com/NExTplusplus/TAT-QA). 16,552 questions, mixed table/text.
6. Chen, Z. et al. (2021). **FinQA: A Dataset of Numerical Reasoning over Financial Data.**
   EMNLP 2021. Peer-reviewed. [ACL Anthology](https://aclanthology.org/2021.emnlp-main.300/) ·
   [GitHub dataset/code](https://github.com/czyssrs/FinQA). Bibliographic record should be
   confirmed before final thesis use; exact result values omitted here pending full paper check.
7. Chen, Z. et al. (2022). **ConvFinQA: Exploring the Chain of Numerical Reasoning in
   Conversational Finance Question Answering.** EMNLP 2022. Peer-reviewed. [ACL Anthology](https://aclanthology.org/2022.emnlp-main.421/).

## C. Financial RAG / GraphRAG

8. Edge, D. et al. (2024). **From Local to Global: A Graph RAG Approach to Query-Focused
   Summarization.** arXiv:2404.16130. Preprint / Microsoft Research. [arXiv](https://arxiv.org/abs/2404.16130) ·
   [Microsoft Research overview](https://www.microsoft.com/en-us/research/blog/graphrag-new-tool-for-complex-data-discovery-now-on-github/).
9. Shukla, N. K. et al. (2025). **GraphRAG Analysis for Financial Narrative Summarization
   and A Framework for Optimizing Domain Adaptation.** FinNLP/FNP workshop, COLING 2025.
   Peer-reviewed workshop proceedings. [ACL Anthology PDF](https://aclanthology.org/2025.finnlp-1.2.pdf).
   Reported result: naïve RAG beats default GraphRAG on their summarisation metrics; domain
   adaptation narrows gap. This is not a universal GraphRAG ranking.
10. Barry, M. et al. (2025). **GraphRAG: Leveraging Graph-Based Efficiency to Minimize
    Hallucinations in LLM-Driven RAG for Finance Data.** GenAIK workshop, COLING 2025.
    Peer-reviewed workshop proceedings. [ACL Anthology PDF](https://aclanthology.org/2025.genaik-1.6.pdf).
    Authors report efficiency and hallucination results on a small FinanceBench subset and
    regulatory-document comparison; treat reported numbers as task-specific.

## D. Financial misinformation and surveillance

11. Liu, Z. et al. (2024; revised 2025). **FMDLlama: Financial Misinformation Detection
    based on Large Language Models.** arXiv:2409.16452. Preprint. [arXiv](https://arxiv.org/abs/2409.16452) ·
    [HTML](https://arxiv.org/html/2409.16452v1) · [code](https://github.com/lzw108/FMD).
12. Islam, P. et al. (2025). **SeQwen at the Financial Misinformation Detection Challenge
    Task: Sequential Learning for Claim Verification and Explanation Generation in Financial
    Domains.** COLING 2025 FMD challenge paper. [arXiv HTML](https://arxiv.org/html/2412.00549v1).
    Workshop/challenge paper; reported results are benchmark-specific.
13. Xu, J. & Lin, J. (2025). **GDet: Leveraging Graph Neural Networks for Intelligent
    Detection of Trade-Based Market Manipulation.** ICBAR 2024 proceedings, published 2025.
    Peer-reviewed ACM conference proceedings. [ACM DOI](https://doi.org/10.1145/3718751.3718866).
    Authors report 92% F1 on China CSRC-derived case data; access/reproducibility limitations
    must be checked before comparison.
14. Khodabandehlou, S. & Golpayegani, A. H. (2024). **FiFrauD: Unsupervised Financial Fraud
    Detection in Dynamic Graph Streams.** ACM Transactions on Knowledge Discovery from Data,
    18(5), Article 111. Peer-reviewed journal. [ACM DOI](https://doi.org/10.1145/3641857).

## E. India regulatory and industry evidence

15. Securities and Exchange Board of India (SEBI). (2026). **Annual Report 2025–26, Chapter 10:
    Regulatory Action, Supervision and Enforcement.** Official regulator report. [PDF](https://www.sebi.gov.in/reports-and-statistics/publications/aug-2026/Chapter%2010.pdf).
    Reports ASM/GSM movement and investigation cases; figures should be read with notes and
    not conflated with confirmed violations.
16. SEBI. (2023, 12 July). **BRSR Core – Framework for assurance and ESG disclosures for value chain.**
    Official circular. [PDF](https://www.sebi.gov.in/sebi_data/attachdocs/jul-2023/1689166456465.pdf).
17. Business Today (2025, 5 July). **NSE provided core data and analysis in SEBI probe into
    alleged market misconduct.** Secondary journalism, not a regulator finding. [Article](https://www.businesstoday.in/india/story/nse-provided-core-data-and-analysis-in-sebis-probe-into-js-groups-alleged-market-misconduct-483248-2025-07-05).
18. Financial Express (2025, 22 May). **MSME delinquencies hit five-year low** (reports segment-level
    stress; secondary journalism citing TransUnion CIBIL–SIDBI). [Article](https://www.financialexpress.com/business/sme-msme-delinquencies-hit-five-year-low-3854217/).
    Not a peer-reviewed source. Cross-check primary MSME Pulse report before quoting exact values.
19. Scienaptic (2025, 23 Jun). **Traditional Credit Models Failing To Capture Early MSME Risk,
    Experts Say.** Industry commentary, not independent peer review. [Article](https://www.scienaptic.ai/news-global/traditional-credit-models-failing-to-capture-early-msme-risk%2C-experts-say).

## F. Commercial product evidence (vendor claims, not independent research)

21. FactSet (2025, 16 Dec). **FactSet Meets Demand for AI-Ready Data, First to Announce MCP.**
    Vendor press release. [FactSet IR](https://investor.factset.com/news-releases/news-release-details/factset-meets-demand-ai-ready-data-first-announce).
22. Bloomberg (2026). **Meet ASKB: Bloomberg Introduces Agentic AI to the Bloomberg Terminal.**
    Vendor announcement. [Bloomberg](https://www.bloomberg.com/company/stories/meet-askb-bloomberg-introduces-agentic-ai-to-the-bloomberg-terminal/).
23. Kensho FIND project summary (2026). Commercial research team's benchmark explanation.
    [Kensho](https://kensho.com/news/can-llms-be-trusted-to-automatically-detect-inconsistencies-within-documents).
    Cite ACL paper as primary research; vendor page only for later model update details.

## G. Protocols and standards

24. Model Context Protocol (MCP). Official specification and documentation. [MCP docs](https://modelcontextprotocol.io/).
    Exact specification version must be pinned when implementation begins.
25. Agent2Agent (A2A). Official protocol documentation and 2026 release archive. [A2A latest](https://a2a-protocol.org/latest/) ·
    [2026 archive](https://a2a-protocol.org/latest/blog/archive/2026/). Standards documentation,
    not independent evidence of reliability/security.

20. U.S. Securities and Exchange Commission. **EDGAR Application Programming Interfaces (APIs)** and **Accessing EDGAR Data**. Official API/fair-access documentation. [API overview](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) · [Accessing data](https://www.sec.gov/search-filings/edgar-search-assistance/accessing-edgar-data). Check current policies and User-Agent requirements before any scripted collection.
21. Liu, Z. et al. (2025). **FinNLP-FNP-LLMFinLegal-2025 Shared Task: Financial Misinformation Detection Challenge Task.** ACL Anthology workshop paper. [ACL Anthology](https://aclanthology.org/2025.finnlp-1.30/). The proceedings report task setup and participant results; scores apply to that shared-task test set.

## Citation caveats / cleanup before thesis submission

- Do not use marketing/blog estimates of Bloomberg, FactSet, LSEG or AlphaSense price as
  verified current prices; prices vary by seats, entitlements, geography and contracts.
- Initial reconnaissance contained a duplicate Business Today URL attributed once to
  Economic Times; duplicate removed from claims and one source listed above.
- The earlier working notes mentioned an IEEE earnings-call paper and SSRN spoofing paper,
  but complete author/title/DOI verification was not completed in this pass; they are not
  part of the reference list and must not be cited until independently verified.
- “Research Square QN-Check” and “SBID-FD” are very recent preprints; verify full text,
  authorship, version, and whether peer review has begun before formal academic use.
- A link being live does not prove dataset access or license; check repo license and
  original paper's data statement.
