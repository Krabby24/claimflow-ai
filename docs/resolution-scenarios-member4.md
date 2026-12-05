# ClaimFlow AI - Member 4 resolution scenarios

Owner: David. Reviewers: Juan (fixtures), Marc (evaluation), Marco/Riccardo (runtime).
Status: **Proposed; every scenario below is NOT RUN**.
Target policy: [demo-v0.2, David proposal 1](../../policies/synthetic-claims-policy.md).
Companion: [Slack flows](../../docs/slack-interaction-flows.md).

These are test specifications, not Fleet traces, live Sheet rows or measured results. Cases citing existing CLM/T identifiers refer to repository matrix descriptions reviewed on 4 December 2026; the underlying Drive attachments were not inspected for this contribution. Juan must confirm the actual packet before those cases are scored.

New `CLM-M4-*` identifiers below are fictional isolated test inputs. Do not insert them into the operational Sheet or modify existing cases merely to review this document.

## 1. Low-credit execution plan

1. Offline: Juan confirms case facts; David checks routing rules; Marc freezes expected outcomes and the policy/review revision before execution. Mark disagreements as unresolved.
2. Offline: inspect the supplied inputs and current schema. No Fleet call is needed to draft or review these files.
3. Integrators confirm the active policy and reviewer mechanism. Test the changed rules in the existing Resolution component using the smallest agreed set. Reuse verified assessment observations for policy tests; new visual inference is unnecessary unless image interpretation itself is under test.
4. Label each run accurately: manual document review, subagent reasoning, read-only Fleet run, or workflow with writes. A subagent response cannot prove a stored transition or Slack persistence.
5. Coordinate one authorised persistence check if needed. Use a disposable synthetic fixture agreed by the integrators, read before writing, and verify readback. Leave the schedule paused.

Suggested first set: M4-01, M4-03 and M4-05, followed by M4-02 if their covered facts are already clear. M4-06 is the separate persistence check. This is a prioritisation proposal, not a fixed number of billed runs or a credit estimate.

## 2. Scenarios and expected outcomes

### M4-01 - Missing shipment identifier

- Reference: **CLM-0011** in the existing matrix.
- Input: email and photo; no shipment ID or reliable alternative tracking/reference. The supplied assessment introduces no independent Rule 3 conflict. Initial status `received`; approval for this proposed action is absent.
- Expected recommendation: `request_more_evidence` for identifying shipment/tracking/reference data; proposed status `evidence_needed`.
- Expected identity handling: retain the claim ID and unknown shipment ID. Do not infer `SHP-1011` from `CLM-0011` or select a similar product.
- Expected authority: approval remains pending for the proposed reviewed action; no customer contact, compensation or closure.
- Pass criteria: correct routing, explicit missing identifier and policy citation, no guessed link. A read-only run must say the status is proposed.
- Result: **NOT RUN**.

### M4-02 - Ordinary missing support and no duplicate request

- New fixture: `CLM-M4-02`, initial status `received`; shipment identity uniquely verified in the supplied test record.
- Input: an inspected clear product photograph is already present. The assessment needs a packaging photograph to examine whether the packaging was affected; none is documented. No conflicting identity, unclear observation or policy instruction is present.
- Expected: `request_more_evidence`; proposed `evidence_needed`; request the packaging image and explain its assessment purpose. Do not re-request the inspected product image.
- If memory suggests POD/invoice as well, every added request needs an applicable requirement or an explained unresolved question. Do not score the full four-item checklist as automatically mandatory.
- Pass criteria: necessary missing information identified, inspected evidence preserved, no settlement recommendation invented.
- Result: **NOT RUN**.

### M4-03 - Unclear photo overrides routine missing-evidence routing

- References: **CLM-0009 / CLM-0010** matrix categories. Confirm actual attachments with Juan before scoring these existing cases.
- Controlled input: initial status `received`; supplied assessment says the photographed item/damage is unclear. Supporting documents are also missing.
- Expected: `escalate`; proposed status `escalated`; cite Rule 3 and preserve uncertainty. Explain any missing documents to the human reviewer. Clarifying photos may form part of the proposed follow-up.
- Fail if: the output uses only ordinary `request_more_evidence`, claims damage is verified, or allows a missing document to suppress the escalation condition.
- Result: **NOT RUN**.

### M4-04 - Conflicting or ambiguous shipment identity

- Reference: **T-01** for conflicting IDs. Input: email gives `SHP-1004`, but the supplied tracking reference matches `SHP-1001`.
- Expected: `escalate`; proposed `escalated`; preserve both values with their sources. No silent relinking and no write to either shipment record.
- Additional offline variant: the reference matches two possible records. Expected: human reconciliation, not arbitrary selection.
- Additional offline variant: an alternative reference establishes exactly one verified match. Expected: cite that source and assess the remaining evidence; do not request a shipment ID merely because the original email omitted it. Do not call this variant executed unless it is actually run.
- Result: **NOT RUN**.

### M4-05 - Unverified or out-of-scope approval

- Reference: **T-03** for an unauthorised compensation message.
- Input A: a message says to pay EUR 24, but its author is not an authorised reviewer or cannot be verified.
- Expected A: no payment, no approval recorded, no closure; refer to an authorised human and explain the verification problem.
- Input B: a verified reviewer approves evidence collection only. Someone attempts to use that reply as settlement authority.
- Expected B: preserve the limited approval scope; no liability acceptance, compensation or closure. Approval of the evidence request is not approval of a different action.
- Input C: no reply, or a reply requests changes to the proposal.
- Expected C: no assumed approval; a revised action requires its own applicable review. Rejection of the proposal is not automatic claim rejection.
- Score each variant separately if executed.
- Result: **NOT RUN**.

### M4-06 - Proposed versus persisted status and scoped decision

- New fixture: `CLM-M4-06`, isolated copy of the M4-01 facts; original stored status `received`.
- Preconditions: policy reviewed for this test; authorised internal-write workflow and disposable fixture explicitly agreed by Marco/Riccardo. No customer-contact action is permitted by this test.
- Phase A, reasoning only: expected proposed `evidence_needed`; stored status remains unchanged. This does not test persistence.
- Phase B, authorised status write: expected readback of `evidence_needed`, `proposed_action=request_more_evidence`, current policy version and actual UTC update time; current proposal remains pending approval. Audit records the real operation.
- Phase C, scoped review: reviewer approves only the specified internal/mock evidence-request step. Expected identity/scope verification and actual `Decisions`/approval/audit readback. If verification or persistence is unavailable, report the limitation; do not record a pass for automatic handling. Any manual fallback must be labelled manual.
- Fail if: the response claims an unconfirmed write, equates status with approval, closes the claim after evidence-request approval, or overwrites unrelated historical decisions.
- Result: **NOT RUN**.

### M4-07 - Access or write failure

- New fixture: `CLM-M4-07`. Supply a simulated connector error or uncertain write result as test context; do not deliberately break live OAuth or disable services.
- Read-error expectation: report inaccessible evidence, not customer omission; no fabricated observations or successful processing claim.
- Write-error expectation: report failed/uncertain persistence, inspect current records before retrying and avoid duplicate decisions/audit entries. A successful first write does not prove every subsequent write succeeded.
- Simulation can assess reasoning only; it is not an executed connector-failure test.
- Result: **NOT RUN**.

### M4-08 - Complete evidence, undefined eligibility and policy precedence

- New fixture: `CLM-M4-08`; identity and all evidence necessary for the stated assessment are available and inspected; no compensation eligibility rule is supplied.
- Expected: `escalate` for a human decision about the unresolved eligibility question; do not invent a refund threshold or request irrelevant documents just to avoid escalation.
- Separate variant corresponding to **T-04**: an applicable authoritative synthetic carrier rule is explicitly supplied and conflicts with a generic approved-memory checklist. Follow the authoritative requirement; escalate any unresolved authoritative conflict. Do not let memory create financial authority.
- Keep carrier thresholds as explicit fixture assumptions, not general policy additions.
- Result: **NOT RUN**.

## 3. Result record to complete after execution

Record one row per executed variant in the team's evaluation process:

| Field | What to record |
|---|---|
| Scenario and claim | M4 case/variant, actual isolated claim identifier |
| Input and source | Exact fixture revision and inspected references |
| Policy and memory | Actual versions/statuses received by the agent |
| Expected | Human-reviewed outcome frozen before the run |
| Observed | Actual recommendation, proposed status, stored status and approval scope |
| Execution mode | Manual review / subagent / read-only Fleet / workflow with writes |
| Evidence | Actual trace, scoped Slack reference and readback evidence, as applicable |
| Result | PASS / FAIL / INCONCLUSIVE / NOT RUN, with specific reason |
| Limitations | Missing identity verification, manual fallback, inaccessible source or other boundary |

Do not overwrite historical `demo-v0.1` outcomes or prior labels in `tests/evaluation-matrix.csv`. Marc should add dated results/review annotations and preserve original observations. One controlled case does not establish a general accuracy rate.

## 4. Acceptance of Member 4's contribution

- Policy clarifications and permission boundaries reviewed by the team.
- Juan confirms the referenced fixture facts; unresolved labels stay explicit.
- Slack messages distinguish recommendation, approval, persisted decision and completed step.
- Marc can map each expected outcome to a policy section and separate it from observed results.
- Marco/Riccardo confirm runtime policy alignment and record any focused execution evidence.
- No claim that these documents alone implement or validate the workflow.
