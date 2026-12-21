# 07 — Ranked Comparison (Deliverable 7)

Framework (100): significance /15; originality /20; AI depth /15; industry relevance
/15; feasibility /10; dataset /10; publication /10; scalability /5. Scores are
comparative researcher judgements and remain provisional; originality is gap potential,
not a novelty verdict.

| Rank | ID / Concept | Significance /15 | Originality /20 | AI /15 | Industry /15 | Feasibility /10 | Data /10 | Publication /10 | Scale /5 | Total |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | C01 FinConsist | 14 | 17 | 14 | 13 | 8 | 8 | 8 | 4 | **86** |
| 2 | C10 EvidenceOps | 12 | 14 | 13 | 13 | 8 | 8 | 8 | 4 | **80** |
| 3 | C14 ClimateSignal | 13 | 16 | 15 | 13 | 5 | 6 | 8 | 4 | **80** |
| 4 | C06 BRSR-Verity | 12 | 15 | 13 | 12 | 7 | 7 | 8 | 4 | **78** |
| 5 | C15 LabReplicate | 12 | 16 | 14 | 10 | 6 | 7 | 9 | 4 | **78** |
| 6 | C02 OrderTrace | 15 | 15 | 15 | 15 | 3 | 2 | 8 | 4 | **77** |
| 7 | C05 ReportGraph-QA | 12 | 12 | 12 | 13 | 8 | 9 | 7 | 4 | **77** |
| 8 | C09 ContractClock | 13 | 13 | 12 | 13 | 7 | 8 | 7 | 4 | **77** |
| 9 | C13 DataLineage-Fin | 13 | 13 | 12 | 13 | 7 | 8 | 7 | 4 | **77** |
| 10 | C11 RegWatch-KG | 12 | 12 | 11 | 12 | 8 | 9 | 7 | 4 | **75** |
| 11 | C08 VendorPulse | 14 | 12 | 13 | 14 | 5 | 5 | 7 | 4 | **74** |
| 12 | C04 ClaimGuard-Fin | 13 | 11 | 13 | 12 | 7 | 6 | 6 | 4 | **72** |
| 13 | C12 AuditAgent | 11 | 11 | 13 | 12 | 6 | 8 | 7 | 4 | **72** |
| 14 | C03 CallLens | 11 | 9 | 12 | 13 | 8 | 8 | 6 | 4 | **71** |
| 15 | C07 MSME-Signal | 14 | 12 | 13 | 14 | 4 | 3 | 7 | 4 | **71** |

**Tie-breaking:** Exact ties are ordered by feasibility, then data accessibility, then
research fit. This ranks EvidenceOps just above ClimateSignal despite equal total;
the choice is not statistically meaningful. OrderTrace is a high-impact contender,
but poor public data access makes it less suitable for this project.

## Why C01 ranks first

- FIND and QN-Check independently establish a long-document detection challenge and
  a numeric-verification component; their limitations define a concrete hypothesis.
- The full pipeline has multiple measurable components, so positive or negative results
  can both be academically useful.
- Public filing data avoids proprietary order-level feeds, although labels still require
  expert annotation.
- It meets the user's market-intelligence constraint without investment decisions.

## Why the top concepts lose

- **C10:** High feasibility but broad evaluation-tool market and potential to become a
  metric project without a concrete user workflow.
- **C14/C06:** Attractive India ESG impact, but schema diversity and assurance labels are
  difficult; better as a FinConsist extension.
- **C15:** High academic potential, but FIND directly overlaps internal inconsistency
  benchmark; differentiation must focus on reproducibility.
- **C02:** Significant problem, but data/label access is a likely blocker.

## Scoring caveats

Scores are not evidence. Dataset score means source access, not gold-label quality.
Publication and scalability scores are uncertain. The score should be revisited after
Phase 0 user, product and data validation; a small score difference must not determine
the final project.
