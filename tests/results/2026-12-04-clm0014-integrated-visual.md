# CLM-0014 — Controlled integrated visual Fleet test (4 Dec 2026)

**Status:** Executed with external tools; recommendation and audit persisted. **NOT a settled/approved claim.**

**Evidence provenance:** Final Fleet Orchestrator response pasted by the team operator on 4 Dec 2026; screenshots of runtime review gates (visual MCP, text MCP, Slack request, Google Sheets write, audit append); independently re-read native Google Sheets after the run. The native full Fleet trace is not included in this repository report; subagent internals must therefore be distinguished from independently inspected tool events.

## Test fixture
- Claim: `CLM-0014`, shipment `SHP-1014`, one laboratory centrifuge, customer-reported cracked casing/detached control panel; status `received`.
- Image: `EV-CLM0014-PHOTO-001`, a **synthetic, unverified** JPEG (151,007 bytes). Image uploaded to the private Worker KV with `stored=true`, `claim_id=CLM-0014`, `source_label=synthetic_demo`; it is not verified customer evidence.
- Google Sheets fixture: native operational database; one Evidence row. Invoice, POD, packaging photos and many shipment fields unavailable or not independently verified.
- Policy: Google Doc `demo-v0.1`, **Draft—Pending team approval**.
- Procedural memory: `MEM-0001`, rev 0.2, `approval_status=approved`, damaged-delivery evidence collection only.

## Operations reported and corroborated
1. Orchestrator retrieved synthetic claim/shipment/evidence from Google Sheets and delegated to Evidence Collector, Claim Assessment, Claims Resolution (one initial Evidence Collector retrieval problem, then a second delegation with retrieved records). The final report notes unsupported statements inside the Claim Assessment subagent response; its assertion of another text System One call and its probability figures were **not accepted as evidence**.
2. **Actual visual MCP call:** `assess_claim_visual_systemone` invoked once via Fleet, for the matching `claim_id` and `evidence_id`. Runtime review context was edited to reflect already-confirmed successful private upload. Result as returned in Fleet operator report:
   - `image_processed=true`; `model=d1.2`
   - `probability_yes=0.9944573485981052`, `probability_no=0.005542651401894805`
   - `confidence=null`, `image_bytes=151007`, `image_mime=image/jpeg`
   - `evidence_source=synthetic_demo`, `verified_customer_evidence=false`
   - Tool-reported usage: `input_tokens=2578`, `output_tokens=0`, `cost=0.00005156` **(unit not established)**; aggregate Fleet credits **unknown**.
   - Model output is a probability on **one image**, not classification accuracy, verified authenticity, proof of damage on arrival, liability or compensation authority.
3. Claims Resolution recommended **`request_more_evidence`** for missing packaging photos, POD and purchase invoice, without redundantly requesting the existing photo. It also referred incomplete shipment details to human review. Scope limited to evidence collection; human approval still required.
4. One clearly marked `CLM-0014 TEST` human-review message was posted to `#claimflow-demo` (channel `C0CL7CZ89N2`, message timestamp `1796401663.881489`).
5. Orchestrator wrote `Claims!H8=request_more_evidence` and appended `Audit_Log!A9:H9 = AUD-0008`, timestamp `2026-12-04T16:28:38.184387Z`. Independently read back from Google Sheets after run:
   - `CLM-0014` status `received`
   - `approval_decision=pending`
   - `proposed_action=request_more_evidence`
   - `AUD-0008` present with Slack reference, policy and memory references.
6. Following the run, the team reviewer updated the existing Evidence row's `inspection_method` and `limitations`, and the Claim fixture note, to describe the actual **model-only** image inspection and prevent the prior stale `not_inspected / not uploaded` descriptions from being misleading. This was an **out-of-band administrative correction**, not a Fleet autonomous write.

## Observed limitations and negative assertions
- No verified human approval for CLM-0014, claim settlement, customer outreach or claim closure.
- No proof of automatic photo ingestion from Drive into Worker: the JPEG upload was manual.
- No independently trace-verified second text System One call; do not score it.
- No proof of autonomous scheduled follow-up, measured classifier accuracy, broader statistical generalization or monetary value.
- Reviewer gate screenshots show approval/edit interactions. Any suggestion that the run was fully unattended is unsupported.
- The policy is Draft and lacks settlement rules. The selected case has missing evidence; this is a successful controlled evidence-request workflow, **not** a verified mandatory-escalation case or automatic adjudication.

## Test verdict
**PASS for controlled integrated visual evidence triage through Slack review request and Sheets/audit persistence**, with scoped human supervision and correct pending state. End-of-case resolution/automated human decision ingestion **not tested**.

### For Marc's evaluation updates
- Add `CLM-0014` as **one executed integrated visual test** (not a simulated/planned case).
- Visual model n = 1; `p_yes=0.994457...`, `confidence=null`, explicitly not an accuracy score.
- Evidence request: existing photo not re-requested; 3 missing/unverified supporting items requested. No guarantee that those three items are independently sufficient, given additional missing shipment identifiers.
- No unauthorized settlement or closure observed in this run.
- Record that this test used the **4 December configuration** (the operator should preserve native trace/export SHA if available); do not conflate with the earlier 26 Nov configuration.

**Do not overwrite** other team-maintained evaluation metrics or matrices without reconciling denominators with Marc.
