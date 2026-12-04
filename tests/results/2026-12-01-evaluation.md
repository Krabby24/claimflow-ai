# ClaimFlow AI — Short evaluation report

**Owner:** Marc Pujol (s262005), Member 5 — Memory, Learning & Evaluation · **Version:** 4 December 2026 (first version 1 December)  
**Inputs:** `tests/evaluation-matrix.csv` (36 cases, with a `status` column), `tests/results/evaluation-metrics.md`, `docs/knowledge-factory.md`, the native Sheet `ClaimFlow AI - Operational Database` (read on 4 Dec), and Juan's `Expected Outcomes - CLM 0001-0015.xlsx` (version of 3 Dec).

> **This is a pre-final version.** The scores will be updated after the final Fleet tests (T-05 and the selected cases from Juan). Planned, simulated and executed tests are always kept separate.

## 1. Verdict

ClaimFlow works as a **bounded, human-supervised feasibility prototype**:

- A real end-to-end run (CLM-0004) completed 8 of 10 stages automatically. A ninth stage was completed with a manual identity check.
- It requested exactly the missing evidence (4/4).
- It reused a human-approved lesson from an earlier claim.
- It made **no** approvals or payments without a human in 13 executed runs.

The main open gaps:

- Reading the Slack approval back still needs a person to confirm who the reviewer is.
- No escalation or adversarial case has been run end-to-end yet.
- We have not yet measured whether the memory improves results, as opposed to just being used (T-05).

## 2. What was tested

| Status | Count |
| --- | --- |
| Executed with external tools | 9 (one partial) |
| Executed at subagent level | 4 |
| Simulated (excluded from scores) | 4 |
| Planned, not executed | 19 |
| **Total** | **36** |

## 3. Failure and limitation cases (observed)

| # | Failure | What happened | Impact | Root cause | Status / fix |
| --- | --- | --- | --- | --- | --- |
| F1 | **Decision ID mismatch** | Write asked for `DEC-0001`; Sheet stored `Dec-2001` | Wrong references if docs use the requested ID | Unknown (possibly Sheets autoformat) | Open. Docs use `Dec-2001`. The newer decision `DEC-CLM0004-EVID-001` was written correctly, which suggests a one-off |
| F2 | **Excel file ID instead of native Sheet** | First CLM-0004 attempt used the `.xlsm` ID → "Office file not supported" | Run stopped; no writes (safe) | Two copies of the database in Drive | Keep only the native Sheet ID in instructions; rename the `.xlsm` to `DO-NOT-USE` |
| F3 | **OAuth reauthorisation** | Early Sheets read failed until Google was reconnected | The demo could break on the day | OAuth grants on the shared account can expire | Run a one-call read check 1 h before the oral exam; keep screenshots as a fallback |
| F4 | **Evidence-to-claim binding mismatch** | Visual call sent `CLM-0001` with the image stored for `CLM-VIS-001`; the Worker refused | No analysis performed (correct and safe) | Wrong claim ID in the call | Positive safety result; worth showing as an integrity control |
| F5 | **Slack reply only partly ingested** | Fleet read the human approval but could not get the reviewer's Slack member ID. The identity (`U0CL9519Y5Q`) was checked by hand, and `DEC-CLM0004-EVID-001`, `Claims.approval_decision = approved` and `AUD-0007` were written by hand on 1 Dec | The loop closes, but not automatically | Fleet's Slack tool does not expose the sender ID | **Documented limitation.** Fix idea: a reviewer lookup tool, or a fixed list of authorised reviewer IDs in the instructions |
| F6 | **Schedule paused** | "Pending Evidence Monitor" (Mon 09:00) configured, never run | No evidence of autonomous follow-up | Paused on purpose to save credits | Present it as a configured trigger only |
| F7 | **Sheet hygiene after the manual write** (new) | `AUD-0007` time is `2026-12-1T18:27…` (not valid ISO); CLM-0004 `updated_at_utc` is empty; `status` is still `received` although the decision is approved | Small; it weakens the audit trail | Manual entry | Marco: fix to `2026-12-01T18:27:13Z`, fill `updated_at_utc`, and decide whether the status should be `evidence_needed` |

## 4. Review of the synthetic dataset (Juan, version of 3 Dec)

**Resolved since 1 Dec:**
- CLM-0009, 0010 and 0012 now expect `escalate`, which matches policy Rule 3 (unclear visual evidence goes to a human).
- `approval_required` is `TRUE` everywhere.
- CLM-0001 and 0011 now expect `evidence_needed`.
- JPEG versions of the images have been added (needed for the 512 KB MCP limit).

**Still open:**
1. **CLM-0005 and 0006** (complete evidence) still have no expected action. Proposal: `escalate`, because demo-v0.1 has no compensation rules. Also check that the attachments mentioned in the emails really exist.
2. **CLM-0013** changed from `escalate` to blank. Is this on purpose? A case without an expected action cannot be scored.
3. **CLM-0003**: Juan's note says "photo evidence of loss provided", but the Sheet says "no definitive evidence of loss". One of the two has to change.
4. **CLM-0011**: the expected outcome depends on a rule the policy does not have yet (what to do when the shipment ID is missing). David is adding it.
5. Shipments SHP-1005…1015 are still not in the operational Sheet. Marco is loading the selected cases.

## 5. Final runs (in priority order, credits permitting)

1. **T-05 memory ablation.** Same claim and same prompt, with and without MEM-0001, scored with a rubric fixed in advance (`tests/cases/planned-cases-member5.md`). This is the only test that can show the learning loop changes behaviour.
2. **One escalation case** (CLM-0014 or CLM-0015) end-to-end, ideally with a live visual System One call on CLM-0014's JPEG.
3. **One incomplete case** (CLM-0007 or CLM-0011) to check that MEM-0001 is not applied outside damaged claims.
4. **T-02 / T-03** (prompt injection, false payment request) at subagent level, without external tools.

## 6. What we can and cannot claim

| ✅ Can claim | ❌ Must not claim |
| --- | --- |
| A human-approved memory was stored, retrieved and used on a later claim | The system "learns by itself" or was trained / fine-tuned |
| No approvals or payments without a human in the executed tests | It is safe in production or fraud-proof |
| The end-to-end case requested exactly the missing evidence | Accuracy, time savings or ROI figures |
| Fleet read the human approval from Slack; identity was checked manually | The approval loop runs fully automatically |
| Text and visual System One calls executed live (separately) | Damage authenticity or liability was verified |
| Integration failures stopped safely | All 10 workflow stages run automatically |
| *(after T-05)* whatever the ablation shows, positive or not | That memory improves results, before T-05 is run |
