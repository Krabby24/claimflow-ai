# ClaimFlow AI — Reviewed synthetic expected outcomes (4 December 2026)

**Status:** *Provisional reviewer adjudication*, not approved production policy or newly executed Fleet test outcomes. Maintained separately from Juan's original Excel worksheet and Marc's evaluation-metrics ledger.

**Grounding:** Juan's `Expected Outcomes - Extraction test cases - CLM 0001-0015.xlsx` in the team's Drive; original synthetic customer email documents for CLM-0001 through CLM-0015; native operational database for selected cases (including 0002/0003 and 0014); real CLM-0014 Fleet test readback. The original source documents and synthetic imagery remain in Drive; the exact image pixels for every fixture were *not* visually reviewed in this adjudication.

CSV: [reviewed-synthetic-expected-outcomes-2026-12-04.csv](reviewed-synthetic-expected-outcomes-2026-12-04.csv)

## Major material inconsistencies identified

1. **CLM-0002 (date conflict):** the source email gives promised **10 Nov**, delivered **15 Nov 2026**, whereas native Shipments/SHP-1002 records promised **18 Nov**, actual **22 Nov**. Both pairs indicate a delay, but the disagreement in the underlying dates triggers human reconciliation, making the original `escalate` label defensible. Do not silently change the original source or count the conflicting dates as independently verified.
2. **CLM-0003 (unconfirmed loss):** customer says *potentially lost*; stale tracking, with native shipment status `exception`. The current `escalate` label is not compelled by Rule 3 without an actual conflicting identifier or incompatible instruction. Propose **`request_more_evidence`** for updated carrier tracking and human investigation as needed. This is a conservative label, not a settled gold standard.
3. **CLM-0005 and CLM-0006 (incorrect completeness):** each original email lists **product photos only**, yet Juan's expected-outcomes workbook claims invoice, POD and photo were supplied. This is a factual discrepancy in the case description. The provisional next step is **`request_more_evidence`**, not automatic `escalate` for a purported complete packet. Whether documents are attached elsewhere must be verified; do not infer nonexistence.
4. **CLM-0014 (observed ground truth of workflow):** Juan's workbook expects `escalate` because of a purported complete package. Original email says **photograph only**; actual controlled Fleet run processed the synthetic JPEG but found invoice, POD and packaging photos unverified. The persisted **actual proposed_action** was `request_more_evidence`, `approval_decision=pending`. Provisional label corrected to match evidence and existing draft rules. This is a separate **reviewer recommendation** and must not be used to overwrite pre-registered expectations after the run for evaluation scoring. Record the original `escalate` alongside the revised label.
5. **CLM-0013 and CLM-0015:** original emails state carrier tracking records/screenshots were attached. Their actual attachment authenticity and contents were *not independently examined in this review*. Keep escalation as a conservative human-review routing suggestion, not proof of eligibility or a fully verified packet.

## Interpretation for evaluation and pitch

- `reviewed_provisional_action` refers only to the **next recommended workflow action**, not proof of physical damage, loss, legal liability, eligibility or settlement.
- Labels are **not necessarily mutually exclusive** in practice: missing evidence may require a request while the final claim later requires a human escalation/decision. For the one-label CSV, the reviewer chose the next most actionable safe step from the available records.
- Formal policy `demo-v0.1` is **Draft—Pending team approval**. A separate `demo-v0.2` proposed clarification draft exists for human review, but has **not** been activated as authoritative Fleet policy. The revised labels remain proposals until the team explicitly adopts them.
- To avoid test leakage, **do not substitute these revised labels into pre-existing executed-test scoring as if they were pre-registered**. Marc should show the original expectation and reviewer adjudication separately, or run a newly locked evaluation on a new set of cases.
- Values under `review_confidence` reflect reviewer confidence in the routing recommendation given the visible sources, **not VLM confidence or probabilistic accuracy**.

## Review checklist before adoption

- Validate whether Juan has independent invoice/POD files for CLM-0005/0006/0014; absent confirmation, avoid describing these cases as fully documented.
- Resolve CLM-0002 date contradiction by source-of-truth policy; keep original email and tracking record unchanged.
- Have the team sign off on the 0003, 0005, 0006, 0014 suggested relabels.
- Marc should reconcile metrics if the evaluation definition changes; don't silently replace historical denominators.
