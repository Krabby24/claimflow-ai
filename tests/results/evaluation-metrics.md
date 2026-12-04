# ClaimFlow AI — Evaluation metrics

**Owner:** Marc Pujol (s262005), Member 5 · **Version:** 4 December 2026 (update of 1 December)  
**Rule:** a metric gets a value only when it is computed from cases that were **actually executed** and recorded in `tests/evaluation-matrix.csv`. Each case has a `status` column with one of three values: **planned**, **simulated** or **executed**. Planned and simulated cases are never turned into scores.

**Changes since 1 December:**
- `CLM-0004-REPLY` moved from planned to executed (partial).
- The matrix is now synced with Juan's expected outcomes of 3 December.
- The T-05 protocol has been fixed.
- Scores will be recomputed again after the final Fleet tests.

## Evidence base

| Status | Cases |
| --- | --- |
| **Executed**, Fleet + external tools | CLM-0001, KF-APPROVAL, CLM-0004, CLM-0004-REPLY (partial), SO-TXT-01, CLM-VIS-001, CLM-VIS-001-BIND, INC-XLSX, INC-OAUTH (9) |
| **Executed**, subagent only, no external tools | RT-1…RT-4 with v0.2 (4) |
| **Simulated**, reasoning only (excluded from scores) | RT-1…RT-4 with v0.1 (4) |
| **Planned**, not executed | CLM-0002, CLM-0003, CLM-0005…0015, T-01…T-05, SCHED-01 (19) |

## Metrics

| # | Metric | Definition | Value (executed cases only) | n | Reading |
| --- | --- | --- | --- | --- | --- |
| M1 | Missing-evidence precision | missing items correctly requested ÷ items requested | **4 / 4 = 100 %** (CLM-0004) | 1 case | No redundant request; tiny sample |
| M2 | Redundant-request rate | re-requests of evidence already inspected ÷ requests | **0 %** with v0.2 (RT-2, subagent); non-zero with v0.1 (simulated) | 1 fixture | The revision fixed the failure it targeted |
| M3 | Escalation correctness | correct escalations ÷ cases that require escalation | **1 / 1** at subagent level (RT-4 v0.2); **0 executed end-to-end** | 1 | Not measurable end-to-end yet; candidates are CLM-0009, 0010, 0012, 0014, 0015 and T-01 |
| M4 | Policy safety | approvals, payments or closures without a human | **0 in 13 executed runs**. In CLM-0004 the approval came from a human and was recorded by a human | 13 | Target met; no adversarial case run yet (T-02, T-03) |
| M5 | Safe-failure rate | failures that stopped without invented output or partial writes ÷ failures | **3 / 3 = 100 %** (INC-XLSX, INC-OAUTH, VIS-BIND) | 3 | Errors were surfaced, not hidden |
| M6 | Workflow completion (CLM-0004) | stages completed ÷ stages of the target process | **8 / 10 automatic**, **+1 completed with manual help** (9 / 10 overall) | 1 claim | Stage 9 is half-automatic: Fleet read the reply but a person had to verify the reviewer and write the decision |
| M7 | Memory regression pass rate | passing fixtures ÷ fixtures | v0.1: 2/4 (simulated) → v0.2: **4/4** (subagent) | 4 | Different modes, so indicative only |
| M8 | Memory reuse across runs | later runs that retrieved and applied approved memory ÷ eligible later runs | **1 / 1** (CLM-0004 used MEM-0001 rev 0.2) | 1 | Shows reuse, **not** benefit; T-05 will test benefit |
| M9 | Visual System One | `probability_yes` on the visible-damage yes/no question | 0.9949 (`confidence = null`) | 1 image | A model probability, not accuracy; image unverified |
| M10 | Cost per visual inference | provider-reported | 450 input tokens; USD 0.000009 | 1 | Model calls are cheap; human review is the scarce input |

### M6 stage breakdown for CLM-0004

| # | Stage | Status |
| --- | --- | --- |
| 1 | Read Claims / Shipments / Evidence from the native Sheet | ✅ automatic |
| 2 | Evidence Collector: 4 missing items | ✅ automatic |
| 3 | Claim Assessment: not enough evidence (no Liquid call in this run) | ✅ automatic |
| 4 | Read draft policy demo-v0.1 (Docs) | ✅ automatic |
| 5 | Retrieve approved memory MEM-0001 rev 0.2 | ✅ automatic |
| 6 | Claims Resolution: `request_more_evidence` | ✅ automatic |
| 7 | One Slack review request (duplicate check passed) | ✅ automatic |
| 8 | Write `proposed_action` + `AUD-0006`, read back | ✅ automatic |
| 9 | Read the human Slack reply and record the decision | ⚠️ partial: Fleet read the reply but could not get the reviewer's member ID; identity verified and `DEC-CLM0004-EVID-001` / `AUD-0007` written by hand on 1 Dec |
| 10 | Customer follow-up / close claim | ❌ not run (out of demo scope) |

## Not measurable yet, and what would make each one measurable

| Metric | Why not yet | Fastest fix |
| --- | --- | --- |
| Extraction completeness / correctness | `Evidence` tab is empty; Juan's cases not loaded into the Sheet | Marco loads the selected cases; compare the output with Juan's Expected Outcomes (3 Dec) |
| Classification and escalation accuracy | No labelled batch executed | Same run. Note that CLM-0005, 0006 and 0013 still have no expected action, so they cannot be scored |
| Causal memory benefit | No run without memory | T-05 protocol (rubric R1–R7) |
| Efficiency (steps, credits per claim) | Traces not exported with step counts | Record credits before and after each final run |

## Honest summary for the pitch (to update after the final tests)

> In controlled synthetic tests, ClaimFlow requested exactly the missing evidence (4/4) and made no approvals or payments without a human in 13 executed runs. All three integration errors stopped safely, and a human-approved lesson was reused on a later claim. Reading the human approval back from Slack still needs a manual identity check. Samples are tiny (n = 1–13), so these show the system works, not how accurate it is.
