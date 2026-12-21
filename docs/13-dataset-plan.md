# 13 — Dataset Acquisition Plan (Deliverable 13)

## Principles

- Verify terms before downloading/reuse; public availability is not automatically a reuse licence.
- Do not scrape behind authentication or bypass rate limits. Record source, retrieval date, hash, and licence.
- Separate public source documents, benchmark labels, synthetic perturbations, and expert annotations.
- No private bank, order-book or exchange surveillance data assumed.
- Never estimate real-world inconsistency prevalence from artificially inserted conflicts.

## Candidate datasets and sources

| Source | Intended role | Access | Constraints / checks |
|---|---|---|---|
| SEC EDGAR filings and XBRL company facts | Public US 10-K/10-Q docs; structured ground truth comparator | Public SEC APIs/files | Follow SEC fair-access policy; retain accession IDs; API terms; XBRL != narrative gold truth |
| BSE/NSE issuer filings | India annual reports/results/BRSR | Exchange/company public filing pages | Confirm site terms and redistribution rights; manual permitted download pilot; PDFs may vary |
| FIND (Lovering et al., 2026) | Inconsistency benchmark and long-document baseline | Paper/dataset publication; author repo terms must be checked | Expert-seeded; mostly US/English; benchmark task not cross-year comparison; obtain exact licence/access |
| QN-Check (Research Square, Dec 2026) | Method specification and controlled cases | Preprint page; data/code availability must be confirmed | Oracle input; only 24 constructed cases; do not treat as external test set unless permitted |
| SBID-FD | 11-type taxonomy/classification research | arXiv/repo availability to verify | Synthetic dataset; version/snapshot terms; not natural prevalence |
| FinanceBench | Financial QA / evidence faithfulness component baseline | Paper + public sample/repo | Open sample licensing differs from full corpus; inspect CC BY-NC / repository terms |
| FinQA | Numeric reasoning component baseline | Official GitHub/paper | Confirm license and split; QA not inconsistency labels |
| TAT-QA | Hybrid table-text extraction/reasoning baseline | Official GitHub; CC BY 4.0 noted in repository | QA task, not inconsistency; use only permitted split |
| SEC public enforcement / restatement documents | Candidate natural-conflict context / external events | Official EDGAR/SEC material | A restatement is not by itself an internal inconsistency; human adjudication required |

## Acquisition workflow

1. Create a `dataset_manifest.csv`: `doc_id, issuer, period, source_url, fetched_utc,
   sha256, licence/terms, language, PDF type, parser version, inclusion decision`.
2. Pilot 20 reports: 10 Indian listed companies (industries diversified) + 10 SEC
   reports for comparative document diversity, subject to terms and supervisor approval.
3. Stratify by length, table density, report year; avoid selecting only known errors.
4. Store immutable source file separately from derived text; encrypt if annotation data
   contains reviewer identity.
5. Capture exact PDF page/text/table/cell coordinates. Keep extraction output separate
   from ground-truth annotation.
6. For benchmarks, pin version/commit and hash; record license/attribution and splits.
7. Ensure issuers, not pages/chunks, are held out between train/dev/test; if few issuers,
   use issuer-disjoint cross-validation and report limitation.

## Annotation design

### Unit
A candidate pair of claims, each with verbatim span/cell, source location and context.

### Labels
`SUPPORTED`, `CONTRADICTED`, `NOT_COMPARABLE`, `UNRESOLVED`; separate flags for
`extraction_error`, `restatement`, `forecast`, `rounding_boundary`, `missing_scope`,
`possible omission`. Do not use `fraud`.

### Annotator guidance
- Record values exactly as printed; preserve signs, scale and currency.
- Mark all context fields unknown rather than infer from nearby text.
- Label a contradiction only if same metric/entity/period/scope/basis and intervals do not overlap.
- Use unresolved if data insufficient; not comparable if positive mismatch known.
- Annotate natural examples and seeded perturbations as distinct subsets.
- Seeded perturbations should reflect plausible edits (unit, year, percent, table total,
  scope) but remain clearly flagged and never included as estimates of prevalence.

### Quality
Two independent annotations for a subset; third adjudicator; report agreement by field
and label. Maintain audit log and versioned guidelines. Supervisor approves ethics review
requirements before any interviews or identifiable reviewer data collection.

## Sample-size planning

Do not claim fixed power without variance estimates. Start pilot n=20 reports and 50–100
candidate pairs to estimate annotation rate, agreement, and extraction error. Then perform
power/precision calculation for primary endpoint (contradiction precision/recall) with
supervisor/statistician. If only a small set is feasible, label work explicitly as a pilot
and report confidence intervals rather than generalising.
