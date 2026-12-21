# 02 — 34 Real-World Problems (Deliverable 2)

**Rule:** Problem before technology. Each problem scored on the 10 mission fields.
India-specific problems marked 🇮🇳. No statistics invented — figures only where
verified in `docs/15-references.md`.

> Format per problem: **What / Who / Frequency / Consequences / Cause / Why unsolved /
> Current tech / Limitations / Growing? / AI opportunity?**

---

## DOMAIN A — Stock / Financial Market Technology (P01–P15)

### P01. Cross-document quantitative–narrative inconsistency in disclosures ⭐ SHORTLISTED
- **What:** Table numbers vs narrative text vs prior-year filings contradict (value, growth %, period, scope, unit).
- **Who:** Equity analysts, auditors, IR teams, lenders, SEBI compliance.
- **Frequency:** Every earnings season; FIND: ~1 undiscovered inconsistency per financial doc (GPT-5 avg).
- **Consequences:** Misleading investors, restatements, audit risk, regulatory action.
- **Cause:** Multi-team drafting, copy-paste across years, AI-drafted sections, rounding/scope drift.
- **Why unsolved:** LLMs 64% recall, fail long docs; QN-Check needs oracle inputs; no TKG+numeric engine.
- **Current tech:** Manual review; document search; rule-based XBRL checks; LLM prompting.
- **Limitations:** No automatic extraction + temporal alignment + deterministic checks + evidence spans together.
- **Growing?** Yes — AI drafting + more filings + retail participation.
- **AI opportunity?** **High** — hybrid extraction + TKG + GraphRAG + deterministic verifier. → **FinConsist**

### P02. Trade-based manipulation / spoofing detection in LOB ⭐ SHORTLISTED
- **What:** Spoofing, layering, wash trades hidden in order-book sequences.
- **Who:** Exchanges (NSE/BSE), SEBI, brokers, surveillance vendors.
- **Frequency:** Daily; SEBI: 72 price/volume manipulation cases taken up (2025-26).
- **Consequences:** False price discovery, retail harm, market-integrity loss.
- **Cause:** HFT, coordinated entities, expiry-day strategies (Jane Street pattern).
- **Why unsolved:** Sequence matters, not single orders; non-stationary data; labels scarce/proprietary.
- **Current tech:** Rule-based alerts (VPIN, cancel ratios); RF/XGBoost ensembles; GNNs (GDet 92% F1 on CSRC data).
- **Limitations:** Needs LOBSTER/MOEX/RESSET proprietary data; poor generalisation; no student-accessible ground truth.
- **Growing?** Yes — HFT + derivatives growth.
- **AI opportunity?** High technically, **low feasibility** for MCA (data). Ranked #2 but not chosen.

### P03. Earnings-call sentiment that separates material signal from noise ⭐ SHORTLISTED
- **What:** Lexicons miss hedged/strategic language ("growth slowed less than expected" = positive).
- **Who:** Analysts, IR, research desks.
- **Frequency:** Quarterly per company; thousands of calls/season.
- **Consequences:** Misread guidance, slow research, crowded trades.
- **Cause:** Ambiguous, multi-party, segment-specific language; tone ≠ investor response (inversions observed).
- **Why unsolved:** Results depend on task, labels, speaker segmentation and context; benchmark metrics are not interchangeable or necessarily predictive of research value.
- **Current tech:** FinBERT, lexicons, LLM prompts, fine-tuned models and commercial transcript assistants. Detailed 2025–26 paper metrics are excluded until bibliographic verification is complete.
- **Limitations:** S&P/Bloomberg already commercialise; sentiment→price link weak; evaluation subjective.
- **Growing?** Yes.
- **AI opportunity?** Medium — crowded, weak ground truth. Ranked #3.

### P04. Financial misinformation / false claims in news & social media ⭐ SHORTLISTED
- **What:** False income/profit/tax/debt claims circulating as news.
- **Who:** Retail investors, newsrooms, platforms, SEBI investor-education.
- **Frequency:** Continuous; FinFact covers 6 categories.
- **Consequences:** Panic, pump-and-dump, retail losses.
- **Cause:** AI-generated content, coordinated amplification, low verification.
- **Why unsolved:** NEI class hard; explanations need evidence; dataset small (~3k).
- **Current tech:** FMDLlama (SOTA open), sequential fine-tuning (SeQwen micro-F1 0.83), challenge best 0.85.
- **Limitations:** Small data, US-centric, no temporal KG, no cross-doc numeric checks.
- **Growing?** Yes — GenAI amplification.
- **AI opportunity?** Medium — crowded by challenge. Ranked #5.

### P05. Annual-report / filing document understanding at scale
- **What:** 60–130-page PDFs (median 35k tokens) with tables, footnotes, XBRL tags.
- **Who:** Analysts, auditors, data vendors.
- **Frequency:** Annual + quarterly per listed co.
- **Consequences:** Slow research, extraction errors, missed disclosures.
- **Cause:** Heterogeneous layouts, scanned tables, inconsistent taxonomies.
- **Why unsolved:** Long-context latency/cost; table-structure loss; FinanceBench 81% failure for GPT-4-Turbo+RAG.
- **Current tech:** LayoutLM, Camelot, vector RAG, long-context LLMs.
- **Limitations:** No layout+numeric+temporal joint model; enterprise latency.
- **Growing?** Yes.
- **AI opportunity?** High as component, medium as standalone (enabler for P01).

### P06. Corporate-event & information-relationship discovery
- **What:** M&A, leadership change, guidance revision, regulatory action — who/what/when links across news + filings.
- **Who:** Research desks, compliance, newsrooms.
- **Frequency:** Daily.
- **Consequences:** Missed linkages, slow event studies, incomplete timelines.
- **Cause:** Entity ambiguity, temporal drift, multi-source fragmentation.
- **Why unsolved:** Entity resolution + temporal KG freshness; LLM graphs incomplete (~65% entities).
- **Current tech:** NER + KG (Bloomberg, LSEG); GraphRAG community summaries.
- **Limitations:** Expensive indexing; stale graphs; no verification layer.
- **Growing?** Yes.
- **AI opportunity?** High — component of FinConsist TKG.

### P07. Unusual volume / volatility pattern detection (non-manipulation)
- **What:** Abnormal volume spikes, volatility regime shifts without clear manipulation label.
- **Who:** Risk desks, exchanges, researchers.
- **Frequency:** Intraday/daily.
- **Consequences:** Missed risk, false alarms.
- **Cause:** News, expiry, illiquidity, genuine repricing.
- **Why unsolved:** No clean labels; regime change; multivariate anomaly tuning.
- **Current tech:** Isolation Forest, LSTM autoencoders, VPIN/Kyle's Lambda.
- **Limitations:** Label scarcity; threshold sensitivity; explainability weak.
- **Growing?** Yes.
- **AI opportunity?** Medium — evaluation problem.

### P08. Options-chain structure analytics (India F&O)
- **What:** Abnormal OI build-up, put-call skew, expiry-day distortions (NIFTY/BANKNIFTY).
- **Who:** Derivatives desks, surveillance, researchers.
- **Frequency:** Daily, expiry-intensive.
- **Consequences:** Distorted hedging, retail losses, surveillance gaps.
- **Cause:** Large directional bets, hedging flows, manipulative layering.
- **Why unsolved:** High-dimensional chain; regime-dependent; needs tick data.
- **Current tech:** Rule-based OI alerts; CNN on LOB heatmaps.
- **Limitations:** Data access; no public labelled set; crowded by HFT firms.
- **Growing?** Yes — India F&O retail surge.
- **AI opportunity?** Medium-high, feasibility low-medium.

### P09. Cross-market information intelligence (NSE↔global, news↔price)
- **What:** Overnight global moves, ADR/GDR, commodity/FX spillovers not linked to India open.
- **Who:** India research desks, risk.
- **Frequency:** Daily.
- **Consequences:** Late repricing, missed context.
- **Cause:** Time-zone gaps, fragmented feeds, entity mapping.
- **Why unsolved:** Alignment + causality vs correlation; licensing.
- **Current tech:** Correlation dashboards; news sentiment feeds.
- **Limitations:** No causal KG; licensing walls.
- **Growing?** Yes.
- **AI opportunity?** Medium.

### P10. Financial data-quality & anomaly detection in vendor feeds
- **What:** Stale prices, bad ticks, corporate-action errors in feeds.
- **Who:** Data teams, quant researchers, exchanges.
- **Frequency:** Continuous.
- **Consequences:** Bad backtests, wrong analytics, compliance risk.
- **Cause:** Upstream errors, late corrections, unit/split mishandling.
- **Why unsolved:** Silent errors; no cross-source reconciliation.
- **Current tech:** Rule checks; Great Expectations; manual ops.
- **Limitations:** No ML reconciliation across vendors.
- **Growing?** Yes.
- **AI opportunity?** Medium — ops-heavy, low publication value.

### P11. Institutional research workflow automation (pre-earnings, meeting prep)
- **What:** Analysts spend hours assembling previews, transcripts, estimates.
- **Who:** Buy/sell-side analysts, bankers.
- **Frequency:** Every earnings season.
- **Consequences:** Slow turnaround, inconsistent quality.
- **Cause:** Fragmented sources, manual synthesis.
- **Why unsolved:** Source-linking + hallucination control; entitlement complexity.
- **Current tech:** Bloomberg ASKB, FactSet Mercury, AlphaSense — **already commercialised**.
- **Limitations:** Cost, entitlement, generic summaries.
- **Growing?** Yes.
- **AI opportunity?** Low — crowded, no gap.

### P12. Financial knowledge-graph freshness & contradiction handling
- **What:** KGs go stale; duplicate/contradictory statements accumulate.
- **Who:** Platform teams (Bloomberg, LSEG), AI teams.
- **Frequency:** Continuous.
- **Consequences:** Confident wrong answers under old law/terms.
- **Cause:** Incomplete LLM extraction, no update pipeline.
- **Why unsolved:** Extraction incomplete; schema ownership; freshness metrics absent.
- **Current tech:** Manual curation; LLM extraction.
- **Limitations:** No temporal validity + contradiction resolution.
- **Growing?** Yes.
- **AI opportunity?** High as research component.

### P13. Market-event detection & classification (news → structured events)
- **What:** Classify news into earnings, M&A, regulatory, leadership, etc. with entities/dates.
- **Who:** News desks, surveillance, researchers.
- **Frequency:** Thousands/day.
- **Consequences:** Missed events, slow alerts.
- **Cause:** Volume + ambiguity.
- **Why unsolved:** Fine-grained taxonomy; temporal grounding.
- **Current tech:** Classifiers + NER; LLM prompting.
- **Limitations:** Taxonomy drift; evaluation.
- **Growing?** Yes.
- **AI opportunity?** Medium.

### P14. AI compliance monitoring for financial firms
- **What:** Detect AI-generated misleading disclosures, unapproved advice, hallucinated numbers.
- **Who:** Compliance, legal, SEBI/RBI supervised entities.
- **Frequency:** Continuous as AI drafting grows.
- **Consequences:** Regulatory penalty, reputational harm.
- **Cause:** Ungoverned GenAI use in reporting/research.
- **Why unsolved:** Public reconnaissance did not establish a common assertion-level provenance standard; needs policy/product review.
- **Current tech:** Manual review; keyword filters.
- **Limitations:** No claim→source traceability.
- **Growing?** Yes — **directly supports P01/FinConsist**.
- **AI opportunity?** High (governance angle).

### P15. Financial research reproducibility & verification
- **What:** Research claims (sentiment, anomaly) not reproducible — no data/code/evidence trail.
- **Who:** Academia, quant teams, reviewers.
- **Frequency:** Pervasive.
- **Consequences:** Untrustworthy results, failed replication.
- **Cause:** Proprietary data, undocumented prompts, no evidence spans.
- **Why unsolved:** No benchmark + harness standard.
- **Current tech:** FinanceBench harness (partial).
- **Limitations:** Narrow coverage.
- **Growing?** Yes.
- **AI opportunity?** Medium — meta-research.

## DOMAIN B — Business Intelligence & Corporate Tech (P16–P25)

### P16. Early detection of business deterioration (listed + unlisted) ⭐ SHORTLISTED
- **What:** Distress signals (margin squeeze, working-capital stress) missed until default.
- **Who:** Lenders, credit analysts, investors, auditors.
- **Frequency:** Continuous; MSME early defaults rising (see P17).
- **Consequences:** NPA, loss, contagion.
- **Cause:** Backward-looking statements, thin files, late signals.
- **Why unsolved:** No forward-looking disclosure-consistency signals; label delay.
- **Current tech:** Ratios, credit scores, rule alerts.
- **Limitations:** Lagging; no narrative-vs-numbers divergence signal.
- **Growing?** Yes.
- **AI opportunity?** High — FinConsist divergence score is an input (not a credit decision).

### P17. 🇮🇳 MSME early-risk / thin-file underwriting support ⭐ SHORTLISTED
- **What:** Secondary reporting describes segment-level early MSME credit stress despite improving aggregate delinquency; verify primary TransUnion CIBIL–SIDBI report before quoting rates.
- **Who:** Banks, NBFCs, SIDBI, fintech lenders.
- **Frequency:** Continuous; ₹35.2L crore exposure.
- **Consequences:** Early defaults and potential lender pullback; exact magnitudes not asserted here.
- **Cause:** Thin files, informal data, static scores.
- **Why unsolved:** No alternative-data + disclosure-consistency signals; human judgment needed.
- **Current tech:** CIBIL scores, GST data, manual review.
- **Limitations:** Backward-looking; no early-warning narrative signals.
- **Growing?** Yes.
- **AI opportunity?** High — but credit decision is out of scope; verification support only.

### P18. Supply-chain disruption prediction
- **What:** Supplier failure, logistics delay, input-price shock.
- **Who:** Manufacturers, procurement, lenders.
- **Frequency:** Continuous.
- **Consequences:** Stockouts, margin loss.
- **Cause:** Multi-tier opacity, geopolitical shocks.
- **Why unsolved:** Tier-2/3 data absent; event linkage hard.
- **Current tech:** ERP alerts, news monitoring.
- **Limitations:** No KG propagation.
- **Growing?** Yes.
- **AI opportunity?** Medium-high, data-heavy.

### P19. Competitor intelligence (pricing, launches, filings)
- **What:** Track competitor moves across filings, calls, news.
- **Who:** Strategy, product, IR teams.
- **Frequency:** Continuous.
- **Consequences:** Late response.
- **Cause:** Fragmented sources.
- **Why unsolved:** Entity + temporal alignment; volume.
- **Current tech:** AlphaSense, manual trackers.
- **Limitations:** No cross-doc contradiction/consistency view.
- **Growing?** Yes.
- **AI opportunity?** Medium (GraphRAG).

### P20. Customer churn / behaviour analysis (B2B + retail finance)
- **What:** Predict churn from usage, complaints, service signals.
- **Who:** Banks, SaaS, telecom.
- **Frequency:** Continuous.
- **Consequences:** Revenue loss.
- **Cause:** Silent dissatisfaction.
- **Why unsolved:** Label delay; privacy.
- **Current tech:** RF/XGBoost churn models.
- **Limitations:** Feature drift; explainability.
- **Growing?** Yes.
- **AI opportunity?** Medium — crowded.

### P21. Fraud & operational anomaly detection (payments, onboarding) 🇮🇳
- **What:** Mule accounts, synthetic IDs, impersonation and other payment/bank fraud; quantify only from primary RBI/MHA reporting after verification.
- **Who:** Banks, UPI platforms, RBI-supervised entities.
- **Frequency:** Continuous, organised patterns.
- **Consequences:** Direct losses, trust erosion.
- **Cause:** Automation + AI by fraudsters; fixed rules failing.
- **Why unsolved:** Adversarial drift; cross-institution signals.
- **Current tech:** Rule engines + ML scoring.
- **Limitations:** No adaptive + explainable stack.
- **Growing?** Yes.
- **AI opportunity?** High, but needs bank data (infeasible for MCA).

### P22. Contract & invoice intelligence
- **What:** Extract obligations, payment terms, anomalies from contracts/invoices.
- **Who:** Finance, legal, procurement, MSME lenders.
- **Frequency:** Thousands/month.
- **Consequences:** Leakage, disputes, missed covenants.
- **Cause:** Unstructured PDFs, varied formats.
- **Why unsolved:** Layout + clause reasoning; no KG.
- **Current tech:** OCR + rules; LLM prompting.
- **Limitations:** No temporal obligation graph.
- **Growing?** Yes.
- **AI opportunity?** Medium-high — adjacent to P01 extraction.

### P23. Revenue leakage detection
- **What:** Under-billing, missed renewals, pricing errors.
- **Who:** CFOs, rev-ops.
- **Frequency:** Continuous.
- **Consequences:** Silent margin loss.
- **Cause:** System fragmentation, manual pricing.
- **Why unsolved:** Cross-system reconciliation.
- **Current tech:** BI dashboards, rules.
- **Limitations:** No ML reconciliation.
- **Growing?** Yes.
- **AI opportunity?** Medium.

### P24. Sustainability-reporting verification (BRSR / ESG)
- **What:** ESG claims vs numbers vs prior years contradict; greenwashing risk.
- **Who:** Boards, auditors, SEBI (BRSR), investors.
- **Frequency:** Annual.
- **Consequences:** Greenwashing penalty, investor mistrust.
- **Cause:** Narrative ESG without numeric grounding.
- **Why unsolved:** Same as P01 but ESG taxonomy; no verifier.
- **Current tech:** Manual assurance; checklists.
- **Limitations:** No automated cross-span checks.
- **Growing?** Yes — BRSR mandatory.
- **AI opportunity?** **High — FinConsist extends to BRSR** (same engine, ESG schema).

### P25. Vendor / supplier risk assessment
- **What:** Score supplier financial health from filings + news + payment behaviour.
- **Who:** Procurement, lenders, insurers.
- **Frequency:** Continuous.
- **Consequences:** Disruption, default.
- **Cause:** Opaque private firms.
- **Why unsolved:** Data sparsity.
- **Current tech:** Scores + manual review.
- **Limitations:** No disclosure-consistency signal.
- **Growing?** Yes.
- **AI opportunity?** Medium.

## DOMAIN C — Unconventional / Emerging (P26–P30)

### P26. AI hallucination detection & evaluation for financial QA ⭐ SHORTLISTED
- **What:** LLMs hallucinate numbers, refuse, or mis-cite in financial QA (81% failure FinanceBench).
- **Who:** Every enterprise AI team in finance.
- **Frequency:** Every deployment.
- **Consequences:** Wrong decisions, compliance breach.
- **Cause:** Parametric memory, retrieval gaps, no numeric grounding.
- **Why unsolved:** No faithfulness + numeric-consistency metric standard.
- **Current tech:** RAG, self-consistency, human review.
- **Limitations:** No deterministic numeric layer.
- **Growing?** Yes.
- **AI opportunity?** **High — FinConsist's verifier IS the hallucination detector for numbers.**

### P27. Multi-agent research orchestration with MCP/A2A + human-in-the-loop
- **What:** Coordinate extractor, KG, verifier, reviewer agents via MCP/A2A with audit trails.
- **Who:** Research platforms, banks.
- **Frequency:** Emerging.
- **Consequences:** Untraceable agent actions, tool poisoning.
- **Cause:** No governance standard; protocol ≠ authorisation.
- **Why unsolved:** Security + idempotency + reconciliation open.
- **Current tech:** Agent orchestration frameworks, MCP and A2A protocol implementations; public adoption evidence is emerging, but deployment volume was not independently quantified here.
- **Limitations:** No financial audit standard.
- **Growing?** Yes — **FinConsist uses MCP + HITL, read-only**.
- **AI opportunity?** High as architecture, medium as standalone research.

### P28. Data provenance & verification infrastructure
- **What:** Trace every AI output to source span/record for audit.
- **Who:** Regulated firms, auditors.
- **Frequency:** Continuous.
- **Consequences:** Unverifiable AI.
- **Cause:** No span-level provenance.
- **Why unsolved:** No standard.
- **Current tech:** Source-linked search (FactSet, Bloomberg).
- **Limitations:** No numeric provenance.
- **Growing?** Yes.
- **AI opportunity?** High — core to FinConsist.

### P29. Cybersecurity intelligence for financial firms (threat + fraud linkage)
- **What:** Phishing, deepfake CFO fraud, API abuse linked to market/fraud events.
- **Who:** CISOs, fraud teams.
- **Frequency:** Continuous.
- **Consequences:** Losses, market abuse.
- **Cause:** AI-enabled attacks.
- **Why unsolved:** Cross-domain signals.
- **Current tech:** SIEM, rules.
- **Limitations:** No market linkage.
- **Growing?** Yes.
- **AI opportunity?** Medium, data-infeasible.

### P30. Scientific / regulatory research automation (SEBI/RBI/NSE corpus RAG)
- **What:** Researchers manually search SEBI circulars, RBI reports, NSE/BSE filings.
- **Who:** Academics, compliance, policy teams.
- **Frequency:** Continuous.
- **Consequences:** Slow, incomplete literature/policy review.
- **Cause:** Fragmented PDFs, no KG.
- **Why unsolved:** No domain GraphRAG with citations.
- **Current tech:** Keyword search; vanilla RAG.
- **Limitations:** No multi-hop/temporal reasoning.
- **Growing?** Yes.
- **AI opportunity?** Medium — enabler, not standalone novelty.

---

## Shortlist (10 for deep investigation)

**P01, P02, P03, P04, P16, P17, P24, P26, P27, P28** (+ P05/P06/P12/P14 as components).
Deep dives in `docs/03-deep-investigation-10.md`.

## ADDITIONAL EMERGING / UNCONVENTIONAL OPPORTUNITIES (P31–P34)

These four additions bring the portfolio mix to 25 financial-market/BI problems and 9 emerging-technology problems (approximately 74% / 26%). They remain discovery candidates, not shortlisted project choices.

### P31. Climate and environmental signal integrity
- **What:** Environmental claims are fragmented across satellite imagery, weather observations, industrial sensors and company disclosures.
- **Who:** Regulators, municipalities, insurers, utilities and climate researchers.
- **Frequency:** Continuous sensing; periodic reporting and incident response.
- **Consequences:** Late risk response, unreliable emissions accounting, or poorly targeted adaptation.
- **Cause:** Multimodal and spatial data are heterogeneous, noisy and unevenly sampled.
- **Why unsolved:** Ground truth is sparse; domain boundaries and measurement methods vary.
- **Current tech:** Remote sensing, GIS, physical models, dashboards and specialized ML.
- **Limitations:** Data gaps, model transferability, attribution and uncertainty communication.
- **Growing/changing?:** Climate hazards and reporting demands change over time; local evidence requires careful verification.
- **AI opportunity?:** Multimodal fusion, spatiotemporal anomaly detection and uncertainty-aware evidence summaries; public datasets exist but access and licence need evaluation.

### P32. Industrial predictive maintenance under sparse failure labels
- **What:** Equipment failures are difficult to anticipate when machines rarely fail and sensor fleets differ.
- **Who:** Manufacturers, utilities, mining and transport operators.
- **Frequency:** Continuous telemetry; failures are rare but potentially costly.
- **Consequences:** Unplanned downtime, safety incidents, maintenance waste.
- **Cause:** Imbalanced labels, domain shift, changing operating conditions and sensor faults.
- **Why unsolved:** Models trained at one site may not generalize; labels are proprietary and intervention-dependent.
- **Current tech:** Threshold alarms, SCADA, vibration analytics, supervised classifiers.
- **Limitations:** False alarms, poor transfer, opaque maintenance recommendations.
- **Growing/changing?:** Increasing sensor instrumentation and edge AI, but operating data remain private.
- **AI opportunity?:** Self-supervised representation learning, drift detection and causal fault isolation; feasibility requires a public benchmark or industrial partner.

### P33. Multimodal scientific evidence extraction and reproducibility
- **What:** Numerical results are split across manuscript prose, tables, plots, supplementary files and code.
- **Who:** Researchers, journals, funders and meta-science teams.
- **Frequency:** Every research publication; replication is selective.
- **Consequences:** Errors remain difficult to locate; synthesis and replication are costly.
- **Cause:** PDFs and supplementary artifacts are not structured consistently; methods lack machine-readable linkage.
- **Why unsolved:** Extraction errors, missing data/code and ambiguous statistical interpretation.
- **Current tech:** OCR, scholarly search, paper summarizers, domain repositories.
- **Limitations:** A summary does not establish that a result is reproducible; evidence links and methods vary.
- **Growing/changing?:** Preprint and publication volume increase the workload, but impact scale not quantified here.
- **AI opportunity?:** Vision-language extraction linking claims to figure/table values, with deterministic arithmetic/statistical checks and human adjudication.

### P34. AI agent tool-use governance and prompt-injection resistance
- **What:** Tool-using agents can act on untrusted content, misuse permissions or create non-replayable workflows.
- **Who:** Enterprise AI platform/security teams, regulated organizations, developers of agents.
- **Frequency:** Each deployment and every tool invocation; incident frequency not established here.
- **Consequences:** Data leakage, unauthorized actions, corrupted outputs and audit gaps.
- **Cause:** Separation between tool protocol, identity, authorization and policy enforcement is incomplete in application designs.
- **Why unsolved:** Threat models and agent evaluation are evolving; tool outputs and instructions may be confused.
- **Current tech:** Sandboxing, allowlists, OAuth, policy engines, prompt filters, audit logs and MCP/A2A implementations.
- **Limitations:** Controls are stack-specific; protocol conformance alone is not a security guarantee.
- **Growing/changing?:** Agent/tool ecosystem is evolving; deployment-specific evidence is needed.
- **AI opportunity?:** Adversarial benchmarks, policy-aware planning, least-privilege tool selection and replayable traces. For MCA, a read-only benchmark is more feasible than autonomous production actions.
