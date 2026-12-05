# ClaimFlow AI - Slack interaction flows

Owner: David, Member 4. Status: **Proposed for team review; not deployed or executed**.
Policy basis: [demo-v0.2, David proposal 1](../policies/synthetic-claims-policy.md).

## 1. Purpose and channels

This document defines message content, human responses and recording requirements. It does not create Slack buttons, automation or new permissions.

- `#claimflow-development`: discuss the policy proposal, share the pull request and resolve review comments.
- `#claimflow-demo`: controlled synthetic claim-review tests coordinated with Marco/Riccardo.
- Use one review thread per claim/action proposal. Include the same claim ID in all replies.
- Templates below are documentation. Fill placeholders before a planned test; do not post a sample approval as though it were a real reviewer decision.
- Publishing a template does not prove that the agent can execute it. Do not mention/invoke Fleet during ordinary document review. Marco/Riccardo should verify channel triggers before posting any demo template.

## 2. Flow and authority

1. The Orchestrator supplies verified case context, policy and applicable approved memory to Claims Resolution.
2. Claims Resolution returns a recommended action, proposed status, evidence references and uncertainty.
3. An authorised internal status write may occur under the reviewed policy and existing tool permissions. Otherwise the status remains proposed.
4. The Orchestrator posts a scoped review request. A posted message is not approval.
5. The designated reviewer replies in the original thread: approve the specified action, reject that proposal, or request a revision.
6. The authorised workflow verifies reviewer identity, authority, claim and action scope. If it cannot, it records the limitation and refers to a human operator; it does not invent verification.
7. Record the scoped decision in `Decisions`, update the appropriate current-proposal approval fields and append an audit event. Read back the writes. Preserve earlier decisions.
8. Perform only the explicitly approved, permitted demo step. Record completion separately from approval. Customer contact and financial execution are not implied by an internal demo message.

Current repository evidence describes manual reviewer verification/persistence for CLM-0004. These flows are a proposed specification, not a claim that automated verification already works.

## 3. Message templates

### A. Claim alert and review request

```text
[TEST - SYNTHETIC CLAIM] Review requested: <claim_id>
Shipment: <verified shipment_id, or unknown>
Policy used: <actual version and draft/approved status>
Current stored status: <read value>
Proposed next status: <evidence_needed / escalated>
Proposed action: <request_more_evidence / escalate>

Reported issue: <customer allegation>
Inspected facts and sources: <observations and evidence references>
Missing information: <items, each with a reason; or none>
Uncertainty/conflict: <limitation; or none identified>
Policy basis: <rule/section>
Memory used: <approved memory ID/revision and scope, or none>

Approval requested ONLY for: <exact permitted internal/mock next step>
No compensation, liability acceptance or claim closure is requested.
Authorised reviewer: reply in this thread with APPROVE, REJECT PROPOSAL,
or REVISE, naming the claim and action and giving your reason.
```

For CLM-0011, the requested action should concern obtaining a shipment reference; it must not imply that a shipment has already been identified.

### B. Escalation

```text
[TEST - HUMAN TRIAGE REQUIRED] <claim_id>
Reason: <conflicting identifiers / unclear visual evidence / policy conflict /
         undefined eligibility after evidence completion>
Sources requiring reconciliation: <exact references and competing values>
Proposed action: escalate
Proposed next status: escalated; persistence: <proposed / verified written>
Decision needed from reviewer: <specific unresolved question>
No settlement, customer contact or closure has been performed.
```

### C. Reviewer response patterns

```text
APPROVE <claim_id>: <exact proposed internal/mock action> only.
Reason: <reason>. This does not approve compensation or claim closure.

REJECT PROPOSAL <claim_id>: <action>.
Reason: <reason>. Required next step: <instruction within policy>.

REVISE <claim_id>: <specific requested amendment>.
Do not treat this response as approval of the revised proposal.
```

These are examples for the actual reviewer to use. A self-declared reviewer name or the word APPROVE is insufficient without verified identity and authority.

### D. Approval pending or unverifiable

```text
[TEST - ACTION ON HOLD] <claim_id>
Pending item: <reviewer response / verified reviewer identity / clear scope /
              decision persistence>
Stored approval status: <verified value>
Next step: <authorised human check>
No new action will be treated as approved based on silence or an unverifiable reply.
```

Do not configure recurring reminders as part of this documentation task. Any cadence or trigger is a separate integrator decision.

### E. Decision recorded

```text
[TEST - DECISION RECORDED] <claim_id>
Decision: <approved / proposal rejected / revision requested>
Scope: <exact action>
Reviewer verification: <verified account and method; no credentials>
Slack reference: <original thread/reply reference>
Decision ID: <actual stored ID>
Recording method: <authorised automated / authorised manual>
Readback: <confirmed fields and audit reference>
Execution status: <not started / blocked / confirmed completed step>
```

Use this message only after confirming the record. If one write succeeds and another fails, report partial persistence and reconcile it; do not claim the entire decision was recorded or retry an append blindly.

### F. Step completion or claim closure

```text
[TEST - STEP COMPLETED] <claim_id>
Completed step: <specific permitted internal/mock step>
Execution evidence: <tool result or authorised manual evidence>
Stored claim status: <verified value>
Remaining work: <items>
Claim closed: no, unless separately authorised and verified.
```

A final claim-closed notice is used only when closure is separately authorised, all required conditions are met and the closed status is read back. Approval of evidence collection alone never justifies a closure notice.

## 4. Recording contract

Use the existing schema; this proposal adds no columns:

- `Claims`: `status`, `policy_version`, `proposed_action`, `approval_required`, `approval_decision`, `updated_at_utc`.
- `Decisions`: actual decision ID, claim ID, policy version, recommended action, verified reviewer, channel, human decision, decision reference/time and rationale.
- `Audit_Log`: actual actor, UTC event time, claim ID, event type, source reference, outcome and details.

Distinguish source account from a verified individual. Capture the reviewed action and scope in the existing rationale/details fields. Do not overwrite another proposal's approval or historical run record. Do not invent IDs or successful readbacks.

## 5. Review and test handoff

David reviews wording; Juan checks source/evidence statements; Marc checks the expected/observed distinction; Marco/Riccardo verify feasible triggers, reviewer checks and writes.

Use [the companion scenarios](../tests/cases/resolution-scenarios-member4.md) before any controlled demo. Until a run is observed, all message templates and flows remain **proposed**.
