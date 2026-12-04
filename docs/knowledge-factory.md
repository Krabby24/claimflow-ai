# ClaimFlow AI — Knowledge Factory and learning loop

**Owner:** Marc Pujol (s262005), Member 5 · **Version:** final, 4 December 2026 (first version 1 December)  
**Sources:** native Google Sheet `ClaimFlow AI - Operational Database` (tabs `Decisions`, `Knowledge_Flags`, `Case_Memory`, `Audit_Log`), `tests/results/2026-11-26-fleet-verified.md`, Master Context v2.0 §9.

## 1. Three layers that must not be mixed

| Layer | What it stores | Where | Who may change it |
| --- | --- | --- | --- |
| **Case memory / System of Record** | What happened: claims, evidence, decisions, audit events | Sheets `Claims`, `Evidence`, `Decisions`, `Audit_Log` | Agents append, with read-back; humans decide |
| **Domain knowledge** | What the company authorises | Google Doc `Claims Policy demo-v0.1` (Draft) | Humans only (policy owner) |
| **Approved procedural memory** | How to do a recurring step better | Sheets `Case_Memory` (versioned) | Curator **proposes**, a human **approves** |

The agent instructions (`AGENTS.md`, `SKILL.md` in the Fleet export) are a fourth, separate artefact. They were **not** changed by the learning loop.

This follows LangChain's split between *skills*, *domain knowledge* and *data-access guidance*, and Anthropic's distinction between raw transcripts and curated notes carried into later sessions.

## 2. The observed loop, step by step

```mermaid
flowchart LR
  A[CLM-0001<br/>damaged lamp, no evidence] --> B[Slack operator:<br/>ask photos, packaging, POD, invoice]
  B --> C[Decision Dec-2001<br/>+ flag KFL-0001]
  C --> D[Curator draft v0.1]
  D --> E{Simulated RT-1..4<br/>PASS / FAIL / PASS / INCONCL.}
  E -->|duplicates + no precedence| F[Revision 0.2]
  F --> G{Subagent RT-1..4<br/>4/4 PASS}
  G --> H[Human approval<br/>MEM-0001 rev 0.2]
  H --> I[CLM-0004 new claim:<br/>memory read and applied]
```

| Step | Date (UTC) | Record | What happened |
| --- | --- | --- | --- |
| 1. Observe | 24 Nov 22:22 | Slack thread `C0CL7CZ89N2/1795558574.312179` | Operator told ClaimFlow to request product photos, packaging photos, POD and invoice for `CLM-0001`. Explicitly **not** compensation. |
| 2. Persist feedback | 26 Nov 00:12 | `Dec-2001`, `KFL-0001`, `AUD-0001`, `AUD-0002` | Instruction stored as a decision; improvement flag opened for review. |
| 3. Curate v0.1 | 26 Nov | `KFL-0001` candidate | Knowledge Curator generalised the instruction into a four-item checklist. |
| 4. Test v0.1 | 26 Nov | simulated RT-1..4 | **RT-2 FAIL**: it re-requested evidence already received. **RT-4 INCONCLUSIVE**: no rule for when a carrier/company rule is stricter. |
| 5. Revise to 0.2 | 26 Nov | `KFL-0001.proposed_change` | Added: request **only missing** items; never re-request inspected evidence; authoritative rules first; escalate conflicts; not for loss/delay; never authorises compensation. |
| 6. Re-test | 26 Nov | `regression_status = pass_four_fixture_synthetic` | Real `claim-resolution` subagent call: 4/4 fixtures pass (no external tools). |
| 7. Human approval | 26 Nov 00:28 | `MEM-0001` rev 0.2, `AUD-0003`–`AUD-0005` | Human approved it **as procedural demo memory only**. `deployed_revision` left empty: policy and SKILL.md untouched. |
| 8. Reuse | 26 Nov 16:29 | `CLM-0004`, `AUD-0006` | A separate execution read `MEM-0001` from Sheets; Claims Resolution used it to request exactly the four missing items. |

### Update 4 December: reuse and gating

| Run | Memory status | Used? | Effect |
| --- | --- | --- | --- |
| CLM-0004 (26 Nov) | approved | yes | asked for exactly the 4 missing items |
| CLM-0014 (4 Dec) | approved | yes (cited in AUD-0008) | asked for the 3 missing items, did not re-request the photo already received |
| T-05A (4 Dec) | pending | **no** (correctly excluded) | 1 item firmly requested |
| T-05B (4 Dec) | approved | yes | 4-item checklist |

The rule "only use memory with `approval_status = approved`" is written in the coordinator's SKILL.md and held in both T-05 runs. This is the governance step that separates our loop from a curator that edits knowledge on its own.

## 3. Governance rules built into the loop

1. **The Curator cannot approve its own proposal.** `approval_status` is set only after a human decision, which is logged in `Audit_Log` (`AUD-0003`).
2. **Scope is written into the memory.** The `applies_to` field limits it to damaged-delivery claims without fully inspected evidence and without a more specific rule.
3. **Memory sits below policy and human approval** in the authority hierarchy: approved rule → human case approval → approved memory → model proposal.
4. **Memory never authorises money.** The lesson ends with "supports evidence collection only".
5. **Every change is traceable.** `source_reference` links the memory to the case, the decision, the Slack reply and the approval timestamp.
6. **No silent history rewrite.** The decision ID anomaly (`Dec-2001` stored instead of `DEC-0001`) is documented, not corrected after the fact.

## 4. Limits — what this is NOT

- **Not fine-tuning or training.** Model weights never change. "Learning" means a governed text lesson is retrieved at run time.
- **Not autonomous self-improvement.** The Curator proposes and a human approves. Nothing deploys itself.
- **Not a benchmark.** The evidence is 4 synthetic fixtures plus 1 reuse case. RT-1..4 v0.1 were simulated reasoning, and v0.2 was run at subagent level with the candidate supplied in the prompt.
- **Benefit shown only in one pair.** T-05 (4 Dec) ran two identical claims. With MEM-0001 `pending` the agents ignored it and firmly asked for one item; with it `approved` they cited it and asked for the full four-item checklist. The decision (`request_more_evidence`) was the same in both. This supports governed use and a more specific request, but n = 1 and the arms were not blind, so it is not a proven accuracy gain (`tests/results/2026-12-04-t05-ab-memory-evaluation.md`).
- **One lesson only.** Retrieval is a full read of a one-row table. With hundreds of lessons, retrieval needs filtering by `applies_to`/claim type and a check for conflicts between lessons.
- **Approver identity is weak.** Approvals come from the shared group account, not a verified individual reviewer.
- **The feedback channel is only half automatic.** For CLM-0004, Fleet read the human approval in Slack but could not get the reviewer's member ID. A person verified the identity (`U0CL9519Y5Q`) and wrote `DEC-CLM0004-EVID-001` and `AUD-0007` by hand on 1 December. So the loop does close, but a person still has to check who approved before anything is stored.

## 5. Why this matters for the business case (moat)

Each approved lesson encodes a company-specific procedure: which evidence, for which claim type, under which carrier rule. It comes with its provenance and version history. A competitor can copy the agents and prompts. It cannot copy a customer's accumulated, approved procedures and the claim outcomes linked to them. That is the System-of-Record + learning-loop argument for the pitch. It stays a **hypothesis** until it is shown on real customer volume.

## 6. Next improvements (proposed, not built)

1. Curator reads weekly flags via the paused schedule and proposes at most N lessons per week for human review.
2. Add `retrieval_count` and `last_used_claim_id` to `Case_Memory` to measure usage and retire unused lessons.
3. Run T-05 before every new lesson revision (regression gate).
4. Map each approved Slack reviewer to a named individual for accountability.
