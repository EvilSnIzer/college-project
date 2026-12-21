# 16 — Critical Review: Academic Supervisor & Skeptical CTO (Deliverable 16)

## Verdict: conditional go for validation, not an unconditional project approval

### Does the problem genuinely exist?

**Yes, as a task class.** Peer-reviewed FIND (ACL 2026) demonstrates measurable failures
on long financial/professional documents; QN-Check's very recent preprint tests quantitative
claim verification under controlled oracle inputs. This establishes existence of the
technical problem. It does **not** establish how often real company filings contain
material contradictions, how many analysts would pay for a tool, or whether vendors
already solve it privately.

### Is it important?

Potentially, for assurance and research workflow. Materiality and regulatory impact are
not established by this project. A detected mismatch may be an extraction artifact,
restatement, omitted qualifier or legitimate scope difference. The proposed system must
not call a mismatch fraud or imply an investment consequence.

### Has someone already solved it?

Closest academic work is FIND and QN-Check. Product pages for Bloomberg/FactSet show
agentic retrieval and source attribution; they do not publicly describe this exact
verification pipeline, but private tools and audit services may exist. Current competitor
work was desk research only, not hands-on product testing, procurement or patent search.
**Answer: unknown; validation required.**

### Is the gap real?

The component gap is well evidenced: FIND evaluates long-doc LLM detection; QN-Check uses
oracle-normalized records. The combination (auto extraction + context alignment +
deterministic verification + abstention) is a plausible gap. But claiming it is novel
or commercially unserved requires exhaustive related-work search, product demos, patent
search, and possibly a narrower contribution. The gap is **provisionally defensible**, not
validated.

### Is AI actually necessary?

For arithmetic correctness, **no** — deterministic code is better. AI is justified for
layout understanding, claim extraction, metric/entity linking and evidence retrieval;
KG and ML should be retained only if ablation shows measurable benefit. The core is hybrid,
not “AI everywhere.” A fully deterministic XBRL/rule approach is a key baseline.

### Can data be accessed?

Public filings yes; ground truth no. Existing datasets test adjacent tasks, not the exact
research question. Human-labelled real inconsistency pairs require expert time and may be
small. FIND/QN-Check use/access terms and data availability must be confirmed. This is the
largest feasibility risk, not GPU compute.

### Can it be evaluated objectively?

Partially. Numeric checks and exact source spans are objective if context is correctly
annotated. Materiality, claim equivalence, accounting basis and omission are subjective.
Use expert annotation and report agreement. Separate seeded conflicts from natural cases.
Do not report false prevalence rates.

### Is it too ambitious?

The full wishlist (multilingual filings, scanned PDFs, BRSR, TKG, GraphRAG, MCP/A2A,
streaming, deployment) is too ambitious for an MCA project. The scoped MVP in `10` and
`12` is manageable if limited to English digital PDFs, two or three numerical conflict
types, one issuer-disjoint sample, and a small reviewer workflow. Do not implement Kafka,
Spark, multi-agent autonomy or trading data.

### What if the AI is wrong?

- The system abstains rather than guess where context/evidence is uncertain.
- Every flag carries exact spans, source file/hash, extraction confidence and numeric trace.
- Human reviewer accepts/dismisses/corrects; system does not alter filings.
- No automatic external communication or adverse decision.
- Audit all versions; model outputs are not ground truth.

### What convinces industry?

A small prospective pilot showing: low false-positive burden per report; high citation
correctness; reviewer time saved without missing known errors; explainable handling of
restatements and scope changes; security, data-rights and integration fit. A demo alone
or a high F1 on synthetic data will not convince.

## Rejection log for weaker concepts

| Concept | Reason rejected as primary |
|---|---|
| Order-book spoofing / manipulation | Public labels/order-level data inaccessible; strong existing GNN/graph systems; MCA replication risk |
| Buy/sell or price prediction | Explicitly prohibited; excluded regardless of feasibility |
| Earnings sentiment | Commercially mature and subjective; tone-to-price claims weak |
| Generic finance chatbot / GraphRAG | Commodity; naive RAG may outperform GraphRAG; no defensible task gap |
| Financial misinformation classifier | Existing FMDLlama/FinFact/challenge; limited labels and US-centric data |
| MSME credit-risk score | Private bank/GST data inaccessible; adverse credit decisions have high regulatory and fairness risk |
| Fully autonomous multi-agent finance workflow | Security, authorisation, reconciliation and liability beyond project; no financial execution |
| General AI hallucination detector | Too broad; vague ground truth; narrower numeric-verification task is testable |

## Recommendation to supervisor

Authorize **Phase 0 validation only**. Do not approve a thesis novelty claim yet. Require
written sign-off on literature/product/patent checks, annotation plan and data feasibility.
If validation fails, pivot to a reproducible evaluation benchmark (C10) or restrict to
BRSR only after a separate review.
