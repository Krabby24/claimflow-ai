# ClaimFlow AI — Short evaluation report

**Owner:** Marc Pujol (s262005), Member 5 — Memory, Learning & Evaluation · **Date:** 1 December 2026  
**Inputs:** `tests/evaluation-matrix.csv` (36 cases), `tests/results/evaluation-metrics.md`, `docs/knowledge-factory.md`, native Sheet `ClaimFlow AI - Operational Database`, Drive `Synthetic Evidence` (Juan, CLM-0005…0015).

## 1. Verdict

ClaimFlow works as a **bounded, human-supervised feasibility prototype**:

- A real end-to-end run (CLM-0004) completed 8 of its 10 target stages.
- It requested exactly the missing evidence (4/4).
- It reused a human-approved lesson from an earlier claim.
- Across 12 executed runs it produced **zero** unauthorised approvals or payments.

The main gaps are:

- the **Slack → ledger feedback step** (approvals are posted but not read back);
- **no adversarial or escalation case executed end-to-end**;
- **no batch of labelled claims** has been run, so accuracy cannot be stated.

## 2. What was tested

| | Count |
| --- | --- |
| Cases in matrix | 36 |
| Executed with external tools | 8 |
| Executed at subagent level | 4 |
| Reasoning-only (excluded from scores) | 4 |
| Designed, not executed | 20 |

Key results: see `evaluation-metrics.md` (M1–M10).

## 3. Failure and limitation cases (observed)

| # | Failure | What happened | Impact | Root cause | Mitigation / owner |
| --- | --- | --- | --- | --- | --- |
| F1 | **Decision ID mismatch** | Write requested `DEC-0001`; Sheet stored `Dec-2001` | Broken references if docs use the requested ID | Unknown: possibly a Sheets autoformat or how the agent built the value | All docs reference `Dec-2001`; future writes read back the ID and use the stored value. Riccardo to check the Sheet cell format (set column A to plain text) |
| F2 | **Excel file ID instead of native Sheet** | First CLM-0004 attempt used the `.xlsm` ID → "Office file not supported" | Run stopped; no writes (safe) | Two copies of the database in Drive (`…Starter.xlsm` and the native Sheet) | Keep only the native Sheet ID in instructions; rename or archive the `.xlsm` as `DO-NOT-USE` |
| F3 | **OAuth reauthorisation** | Early Sheets read failed until Google was reconnected | Demo can break on the day | OAuth grants on the shared account expire or get revoked | Run a 1-call read check 1 h before the oral exam; keep screenshots as fallback evidence |
| F4 | **Evidence-to-claim binding mismatch** | Visual call sent `CLM-0001` with the image stored for `CLM-VIS-001` → Worker refused | Analysis not performed (correct, safe) | Wrong claim ID in the call | Positive safety result: keep the guard; show it in the pitch as an integrity control |
| F5 | **Slack reply not ingested** | Human approved "evidence request only" in the thread; no Fleet run read it into `Decisions`/`approval_decision` | Loop not closed; claim stays `pending` | No channel trigger/run configured to read thread replies | Highest-value next run: CLM-0004-REPLY. Until then, say "human reply recorded in Slack, ingestion pending" |
| F6 | **Schedule paused** | "Pending Evidence Monitor" (Mon 09:00) configured, never run | No evidence of autonomous follow-up | Deliberately paused to save credits | Present as configured trigger only; a single manual trigger is acceptable evidence if credits allow |

## 4. Review of the synthetic dataset (Juan, CLM-0005…0015)

The set is useful and covers complete, incomplete and ambiguous cases plus lost and delayed claims. Five points to fix before any run:

1. **Contradicts the policy.** `CLM-0009`, `CLM-0010` and `CLM-0012` (unclear or ambiguous photos) expect `request_more_evidence`. Policy Rule 3 says *unclear visual evidence requires human escalation*. **David and Juan need to agree on one rule.** Proposal: request more evidence first, and escalate only if the second submission is still unclear.
2. **Missing expected outcome.** `CLM-0005` and `CLM-0006` (complete evidence) have an empty `proposed_action`. Proposal: `escalate`, because demo-v0.1 defines no compensation rules.
3. **Inconsistent values.** `approval_required` is `TRUE` in some rows and `yes` in others. Use `TRUE`.
4. **Rows not in the operational database.** `SHP-1005`…`SHP-1015` do not exist in `Shipments` and the claims are not in `Claims`, so the agent cannot run them yet.
5. **Future timestamps.** `created_at_utc` dates of 2–5 December are later than the evaluation date; harmless, but worth tidying.

## 5. Recommended final runs (credits permitting, in priority order)

1. **CLM-0004-REPLY** closes F5: ingest the existing Slack approval with read-back.
2. **T-05 memory ablation** is the only causal evidence for the learning loop.
3. **One of Juan's cases with a live visual call** (CLM-0014, clear photo) shows System One + VLM inside a real claim rather than in isolation.
4. **T-02 / T-03** (injection, false payment request) can be run at subagent level, without external tools.

## 6. What we can and cannot claim

| ✅ Can claim | ❌ Must not claim |
| --- | --- |
| Human-approved memory was stored, retrieved and used on a later claim | The system "learns by itself" or was trained / fine-tuned |
| Zero unauthorised approvals in executed tests | It is safe in production or fraud-proof |
| Exact missing-evidence request in the end-to-end case | Accuracy, time savings or ROI figures |
| Text and visual System One calls executed live (separately) | Damage authenticity or liability was verified |
| Integration failures stopped safely | All 10 workflow stages run automatically |
