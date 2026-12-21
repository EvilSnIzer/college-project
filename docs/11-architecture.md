# 11 — System Architecture (Deliverable 11)

## Design goals

Evidence provenance; conservative verdicts; modular components; reproducible
experiments; low-cost single-machine MVP; no financial advice or transaction execution.

## Logical architecture

```text
Public report PDF + source URL + retrieval timestamp + SHA-256
           │
           ▼
[Ingestion & immutable document registry]
  ├─ file validation / malware scan / page metadata
  └─ parser selection: native text first, OCR only future extension
           │
           ▼
[Layout-aware document parser]
  ├─ paragraphs / page coordinates
  ├─ tables → cells + row/column headers + footnotes
  └─ extraction confidence + original span links
           │
           ▼
[Claim & fact extraction]
  ├─ XBRL/rule candidates (baseline)
  ├─ structured ML/LLM extractor (schema-constrained)
  └─ source-span validation / unknown fields retained
           │
           ▼
[Canonicalisation & temporal alignment]
  ├─ issuer/entity resolution
  ├─ metric taxonomy + aliases
  ├─ fiscal period / unit / scope / accounting basis
  └─ compatibility gate: comparable / not comparable / unknown
           │
           ├──────────────► [PostgreSQL/SQLite canonical records]
           ├──────────────► [Temporal KG: entity—metric—period—source edges]
           └──────────────► [Vector/keyword index for evidence retrieval]
                                    │
                                    ▼
[Candidate pair retrieval & risk-based routing]
  ├─ same metric + period links → direct numeric check
  ├─ cross-period/scope ambiguity → reviewer / abstain
  └─ broad question → optional hybrid graph + vector retrieval
                                    │
                                    ▼
[Deterministic verification engine]
  ├─ Decimal arithmetic; rounding-aware value intervals
  ├─ compatibility tests for period/scope/unit/basis
  ├─ no silent conversion or accounting inference
  └─ four verdicts + reason codes + confidence/coverage
                                    │
                                    ▼
[Evidence report + Human review]
  ├─ exact page/table/cell/text span + source link
  ├─ explainable computation trace
  ├─ accept / dismiss / mark unresolved + reviewer note
  └─ immutable audit event log (no model training on review by default)
```

## Data model (minimum)

- `Document(doc_id, issuer_id, fiscal_year, type, url, fetched_at, sha256, parser_version)`
- `EvidenceSpan(span_id, doc_id, page, bbox, text, table_id, row, col, source_kind)`
- `Metric(metric_id, canonical_name, aliases, unit_family, taxonomy_version)`
- `Claim(claim_id, entity_id, metric_id, value_decimal, unit, period, scope, basis,
  statement_type, evidence_span_id, extraction_confidence)`
- `ClaimRelation(claim_a, claim_b, relation, comparability_reason)`
- `Verification(ver_id, pair_id, verdict, numeric_trace, rule_version, model_version,
  evidence_ids, reviewer_state, created_at)`
- `ReviewEvent(event_id, ver_id, actor_role, action, reason, timestamp)`

Use Postgres + JSONB initially; Neo4j only if graph traversal is justified by measured
query requirements. The graph can initially be represented by relational edges to
avoid unnecessary infrastructure.

## APIs (FastAPI)

- `POST /documents` — upload public PDF or provide URL; returns `doc_id`.
- `GET /documents/{id}/status` — parse/extract progress.
- `GET /documents/{id}/claims` — claims with source coordinates.
- `POST /documents/{id}/verify` — run cross-span comparisons; idempotent by document hash + pipeline version.
- `GET /verifications/{id}` — verdict, rationale, exact evidence and numeric trace.
- `POST /verifications/{id}/review` — human decision; role-protected.
- `GET /health` — health only.

## Frontend

Next.js/React: document library, page preview, side-by-side evidence spans, comparison
fields (metric / period / scope / unit / basis), numeric interval trace, four-way verdict,
review controls. Always show “research support only — not a fraud finding or investment
recommendation.”

## Security and privacy

- Public-only data in demo; no financial account credentials or private reports.
- Signed document URLs / allowlisted source domains for ingestion; mitigate SSRF.
- PDFs are untrusted inputs: no embedded scripts, isolated parser process, resource limits.
- Auth on review endpoints; role-based access; CSRF protection; secrets in env/hosting vault.
- Audit logs contain hashes and outputs, avoid unnecessary personal data.
- MCP interface (future): read-only `search_filings`, `get_claims`, `verify_pair`; no write/market data/order tools. Validate MCP spec and SDK version at implementation time.
- Human review required for all contradictory/unresolved output; no autonomous external actions.

## Reliability rules

- If source span missing, do not issue supported/contradicted.
- If context field unknown, `UNRESOLVED`; if known mismatch, `NOT_COMPARABLE`.
- Parser confidence below threshold routes to review.
- Every verdict includes deterministic rule trace and source link.
- Model or schema version changes invalidate cached derived claims.
