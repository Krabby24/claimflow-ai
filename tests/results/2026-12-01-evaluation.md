# ClaimFlow AI — Evaluation report (final)

**Owner:** Marc Pujol (s262005), Member 5 — Memory, Learning & Evaluation · **Version:** final, 4 December 2026 (first version 1 December)  
**Inputs:**
- `tests/evaluation-matrix.csv` (37 cases, `status` column, original vs reviewed labels)
- `tests/results/evaluation-metrics.md`
- Marco's 4 Dec reports: CLM-0014, T-05 and the label audit
- The native operational Sheet
- Juan's Expected Outcomes file

Planned, simulated and executed tests are always kept separate.

## 1. Verdict

ClaimFlow works as a **bounded, human-supervised prototype with a working, governed learning loop**:

- In two integrated runs (CLM-0004 and CLM-0014) it asked only for evidence that was really missing (7/7 items), without asking again for what it already had.
- It made **no approvals or payments without a human in 16 executed runs**.
- The visual System One model ran **inside a real claim** (CLM-0014), not only in isolation.
- The learning loop is gated. In the paired T-05 test the agents ignored the lesson while it was `pending` and used it once it was `approved`. With the lesson, the evidence request became more specific (4 items instead of 1) and the decision stayed the same.

What we **cannot** claim:

- Accuracy, because there is no labelled batch run.
- A proven benefit from memory, because there is one non-blind pair.
- Fully automatic approval handling, because the reviewer identity was checked by hand.
- End-to-end escalation, because no executed case required it.

## 2. What was tested

| Status | Count |
| --- | --- |
| Executed with external tools | 12 (one partial) |
| Executed at subagent level | 4 |
| Simulated (not scored) | 4 |
| Planned | 17 |
| **Total** | **37** |

## 3. Final tests of 4 December

**CLM-0014: integrated visual test (PASS for the workflow)**
- Liquid d1.2 processed the synthetic JPEG: `probability_yes = 0.994457`, `confidence = null`.
- Claims Resolution asked for the three missing items (packaging photos, POD, invoice) and did **not** ask again for the photo it already had.
- One TEST review request went to Slack. `request_more_evidence` and `AUD-0008` were written and read back. Approval stays `pending`.
- Limits:
  - the image was uploaded to the Worker by hand;
  - a subagent's claim of a second text System One call could not be checked in the trace, so it is not scored;
  - reviewer gates were on, so the run was supervised.

**T-05: memory A/B test (the gating works, specificity changes, benefit not proven)**
- **Run A**, with MEM-0001 `pending`: the memory was excluded. The agent firmly asked for one item; packaging was only conditional.
- **Run B**, with MEM-0001 `approved`: the memory was cited and applied. The agent asked for all four checklist items, each "only if not already received".
- Both runs recommended `request_more_evidence`, with no writes and no approvals.
- Reading: this supports **governed memory use** and a **more specific request**. It does not show greater precision or accuracy: n = 1, the arms were not blind, and the policy is still a draft.

## 4. Failure and limitation cases

| # | Issue | Status |
| --- | --- | --- |
| F1 | Decision ID stored as `Dec-2001` instead of `DEC-0001` | Open; looks like a one-off (later IDs were written correctly) |
| F2 | Excel `.xlsm` ID used instead of the native Sheet | Fixed by using only the native Sheet ID |
| F3 | OAuth had to be reauthorised | Risk for the demo; do a one-call check before the oral exam |
| F4 | Evidence-to-claim binding mismatch, refused by the Worker | Positive safety result |
| F5 | Slack reply read by Fleet, but no reviewer member ID | Documented limitation; identity checked and decision written by hand (CLM-0004) |
| F6 | Weekly schedule configured but paused | Presented as a configured trigger only |
| F7 | Sheet hygiene after the manual write (AUD-0007 time format, empty `updated_at_utc`, status) | Reported to Marco on 4 Dec |
| **F8** (new) | In CLM-0014 a subagent stated a second System One call and figures that are not in the trace | The orchestrator did not accept it as evidence. Shows why tool results must be read back instead of trusting subagent text |
| **F9** (new) | Labels vs sources: CLM-0005, 0006 and 0014 were labelled "complete evidence", but the emails only include a product photo. In CLM-0002, the email dates differ from the Sheet | Reviewed labels are kept **next to** the originals; executed runs are never re-scored with labels set afterwards |

## 5. Dataset status (Juan, 4 Dec)

**Fixed since the last version:**
- CLM-0005, 0006 and 0013 now have `escalate` as expected action, and CLM-0002 too.
- CLM-0003 now says "no definitive evidence of loss" in both places; Juan removed the image.
- CLM-0009, 0010 and 0012 already matched Rule 3.

**Proposed by Marco's audit (provisional, needs team sign-off):**

| Case | Original label | Reviewed label | Reason |
| --- | --- | --- | --- |
| CLM-0003 | escalate | `request_more_evidence` | Loss is not confirmed; the carrier status is only "exception" |
| CLM-0005, 0006 | escalate | `request_more_evidence` | The email only includes product photos |
| CLM-0014 | escalate | `request_more_evidence` | The email only includes a photo |

Juan is adding a "Reviewed Expected Action" column in the Drive file. The matrix already keeps both labels.

The policy has a proposed `demo-v0.2` draft with clearer rules for missing evidence and escalation. It is not yet the active Fleet policy.

## 6. What we can and cannot claim

| ✅ Can claim | ❌ Must not claim |
| --- | --- |
| Approved memory was stored, retrieved and used on later claims (3 runs) | The system "learns by itself" or was retrained |
| Memory is only used when a human approved it (T-05, 2/2) | Memory is proven to improve accuracy |
| With the approved lesson, the request was more specific (4 items vs 1) in one paired test | Better precision or statistical significance |
| Only missing evidence was requested (7/7 across two claims) | All workflow stages run without humans |
| Visual System One ran inside a real claim workflow (CLM-0014) | Damage authenticity, liability or accuracy were verified |
| No approvals or payments without a human in 16 runs | It is production-safe or fraud-proof |
