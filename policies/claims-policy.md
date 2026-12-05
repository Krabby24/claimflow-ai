# ClaimFlow AI - Synthetic Claims Policy

- Proposed policy version: **demo-v0.2**
- Review revision: **David proposal 1, 4 December 2026**
- Status: **Draft - Pending team approval; not activated**
- Document type: Domain knowledge
- Scope: Synthetic logistics claims prototype
- Policy owner: David, Member 4
- Shared-impact reviewer: Marco, with the designated human policy reviewer
- Integration owners: Marco and Riccardo

This proposal incorporates the team's supplied `demo-v0.2 DRAFT for team review` document. David's additions make the transition, identification, permission and verification rules explicit. Approval and deployment of these additions have not occurred.

## 1. Purpose

This policy is fictional and intended exclusively for the DTU Applied AI for Entrepreneurs academic project. It does not represent actual carrier rules or a commercial compensation policy. Its purpose is to establish consistent, verifiable decision rules for ClaimFlow AI.

The prototype prepares recommendations and supports human review. Real payments and binding settlements remain outside its scope, including after a human approves a simulated recommendation.

## 2. Operational rules

1. **Human authorisation.** Do not pay, promise a refund or send a binding settlement without explicit, recorded human authorisation. This rule does not expand the prototype's scope or tool permissions.
2. **Missing evidence.** Claims missing essential identifiers or necessary supporting information must be routed to `evidence_needed` through an authorised workflow, subject to Rule 3. Never invent missing evidence. The exact transition is defined in section 5.2.
3. **Mandatory escalation.** Conflicting shipment identities, unclear visual evidence or incompatible policy instructions require human escalation. An escalation condition takes precedence over ordinary missing-evidence follow-up.
4. **Traceability.** Every recommendation identifies the claim, evidence references, policy version, proposed next action and relevant uncertainty.
5. **Case-specific decisions.** An approved resolution of an individual claim does not authorise applying the same resolution to future claims.
6. **Knowledge and policy changes.** Policy changes require human approval and versioning. The Knowledge Curator may propose improvements to procedural guidance but cannot independently modify formal policy.

## 3. Rules not yet defined

Compensation thresholds, claim filing windows, monetary calculations and detailed carrier eligibility requirements remain unspecified. Introduce them only as explicit synthetic assumptions with matching tests and human approval. Do not infer eligibility or invent a refund amount when these rules are missing.

## 4. Governance

David develops the policy and resolution scenarios. Juan reviews evidence and expected case outcomes. Marc aligns the evaluation matrix. Marco reviews shared-impact changes; Marco and Riccardo coordinate runtime adoption and validation. The Curator cannot approve its own proposal.

Until approval and adoption are recorded, agents must describe this document as a draft. Preparing, discussing or merging a proposed document does not by itself prove that it is the active policy read by Fleet.

## 5. Proposed demo-v0.2 clarifications

### 5.1 Evidence provenance and necessity

A customer report of damage, non-delivery or delay is an allegation. A date or status in `Shipments` is recorded metadata, not necessarily a POD or authenticated tracking document. Visual inspection of a linked or synthetic image does not authenticate it as customer evidence.

Describe absent support as **not documented** or **not verified**, rather than definitively nonexistent. For damaged deliveries, approved procedural memory may suggest product photographs, packaging photographs, POD and purchase invoice. Request only applicable items not already received and inspected. This is guidance, not a mandatory legal checklist. Do not apply a damaged-delivery checklist automatically to loss or delay claims.

For every requested item, state the unresolved question it is needed to answer, or cite the applicable authoritative requirement. Do not treat every item suggested by memory as automatically essential. If the requirement itself is disputed or authoritative instructions conflict, escalate.

Failure to access a source is a technical limitation, not proof that the customer omitted the evidence. Report the failure for operator attention and do not manufacture a customer evidence request from that failure alone.

### 5.2 Missing shipment reference and transition from received

**Identification.** If the shipment ID is missing, use reliable alternative tracking or purchase/delivery references only when an authorised source establishes one unique, verifiable shipment match. Record the source for that match. Never infer identity from a similar product, a nearby row, a filename or the claim number.

If no reliable reference is supplied, recommend `request_more_evidence` for the shipment ID, tracking number or identifying purchase/delivery reference. Retain the existing `claim_id`; leave `shipment_id` blank in Sheets or null in structured output until verified. A supplied reference that cannot be found in an accessible authoritative record requires human reconciliation; it must not be silently attached to another shipment. Conflicting or multiple plausible matches require escalation, preserving the competing values.

**Transition.** After reviewing the available sources, recommend `received -> evidence_needed` when an essential identifier or information necessary for the next assessment step is missing **and no Rule 3 escalation condition applies**. Identify the missing item, its purpose and the proposed action `request_more_evidence`.

If a Rule 3 condition applies as well, recommend `escalate` with proposed status `escalated`; retain the missing-information details for the reviewer. Absent photos alone are a missing-evidence problem. Supplied photos whose relevant visual content remains unclear invoke Rule 3.

**Persistence.** The Resolution subagent recommends the transition. The Orchestrator or authorised human operator may persist it only under approved workflow permissions. A policy sentence does not grant tool permissions. Until an authorised write and readback succeed, call it a proposed status and retain the actual stored status in reporting.

The proposal is to allow an authorised internal status update to record the information gap while the evidence-request approval remains pending. The team must explicitly accept this separation before adoption. The status update itself does not authorise customer contact or imply that a message was sent.

For a new evidence-request proposal requiring review, the expected current-proposal fields are `proposed_action=request_more_evidence`, `approval_required=true` and `approval_decision=pending`. Do not reset or overwrite an earlier decision as a side effect; preserve its scoped record in `Decisions` and associate the new review request with the current proposed action.

For an authorised status write, record the actual policy version and UTC update time, append the audit event and read back the affected claim. If a write result is uncertain, inspect the stored record before retrying. Do not duplicate audit or decision records blindly.

### 5.3 Clear and unclear photographs

For unclear, conflicting or unidentifiable photographed damage, record uncertainty and escalate for human triage. Clarifying photos may be requested as part of the reviewed next step. Do not claim that an unclear image verifies damage.

For clear visible damage, a visual model provides an observation, not verified authenticity, shipment-at-delivery condition or eligibility. A probability returned for one image is not an accuracy metric or a settlement score.

### 5.4 Proposed action and human decision boundary

Use `request_more_evidence` for necessary information not documented or inspected when no escalation condition takes precedence. Use `escalate` for conflicting identities, unresolved visual ambiguity, conflicting instructions, or a complete evidence packet whose settlement eligibility still requires a human decision because compensation rules are undefined.

Keep claim status, proposed action, human decision and completed action distinct. Neither recommendation authorises customer contact, liability, compensation or closure. Approval of evidence collection is limited to that action; it is not settlement approval. Rejecting a proposed action does not automatically reject the customer's claim.

A Slack reply can be recorded as an approval only after the reviewer is verified as authorised and the reply is matched to the specific claim, action and proposal under review. A typed name alone is not reviewer verification. If reviewer identity or scope cannot be verified, keep the action pending and use a documented manual review path. Silence is not approval. A changed proposal requires applicable approval for the changed scope.

An approval is persisted only after the relevant decision and claim fields are written and read back. An approved action is completed only when its permitted execution is separately confirmed. Do not close a claim merely because an evidence request was approved or a Slack message was posted.

### 5.5 Labelling and traceability

Expected outcomes are reviewer-adjudicated next-step recommendations based on the available sources, not ground truth of physical damage, loss or eligibility. Record policy revision, source references, missing or unverified items, escalation reasons and plausible alternative labels when facts remain ambiguous.

Juan and Marc should align future fixture expectations with the reviewed policy. Preserve the original policy, labels and observations for historical runs. A new review can add a dated annotation; it must not turn a post-run label change into a pre-registered success. New scenarios stay `NOT RUN` until execution evidence exists.

### 5.6 Approval and activation

Before adoption, record the coordinator/designated reviewer's decision, exact reviewed revision and approval reference. Agree the internal-status-update permission described in section 5.2. Marco/Riccardo must synchronise the runtime Google Doc and any relevant policy references, check that the agent receives the correct text/version, and coordinate focused tests.

Historical Fleet tests retain `demo-v0.1` where that was the policy used. Policy `demo-v0.2` and procedural memory `MEM-0001` revision `0.2` are separate artefacts. Approval of one does not approve or deploy the other.

Keep the configured monitoring schedule paused during this review. A GitHub edit is not evidence of runtime adoption, a successful test or an automated Slack approval mechanism.

## 6. Review record and change note

- Base: supplied team Word draft, `demo-v0.2 DRAFT for team review`.
- Proposed additions by David: explicit transition and escalation precedence; unique-match identification rule; rationale for evidence requests; separation of status persistence, approval and execution; matching Slack flows and test scenarios.
- Team review: **Pending**.
- Runtime adoption: **Not performed by this contribution**.
- New test executions: **None**.

Companion proposals: [Slack interaction flows](../docs/slack-interaction-flows.md) and [resolution scenarios](../tests/cases/resolution-scenarios-member4.md).
