# ClaimFlow AI — Fleet export verification (4 December 2026)

**Artifact received:** `agent (11).zip`, downloaded from the ClaimFlow Orchestrator Fleet UI and directly inspected by the project reviewer.

**Result:** Archive passes structure, JSON parsing and integrity checks. Its **12 file contents are byte-identical** to the earlier independently provided `agent (10).zip`; no instruction, agent or tool-file drift was observed after the CLM-0014 and T-05 tests.

**SHA-256 of exact received ZIP:** `61d8c791e900e60e5e1ebdf39340c3c89b834f706f0ef2c82d5be5314d869ef3`. Note: different ZIP packaging metadata may change an archive hash even when all entry contents are identical.

## Actual archive inventory

```
AGENTS.md
config.json
tools.json
skills/logistics-claims-coordinator/SKILL.md
subagents/claim-assessment/AGENTS.md
subagents/claim-assessment/tools.json
subagents/claim-resolution/AGENTS.md
subagents/claim-resolution/tools.json
subagents/evidence-collector/AGENTS.md
subagents/evidence-collector/tools.json
subagents/knowledge-curator/AGENTS.md
subagents/knowledge-curator/tools.json
```

All four specialist definitions have their own `AGENTS.md` and `tools.json`. All 6 JSON files parse successfully (orchestrator and four subagent tool files plus config). Main tool registry lists **40 tools**, including **2** custom ClaimFlow System One MCP tools; 15 declared main interrupt gates match actual tool identities. The assessment specialist is configured with the 2 custom MCP assessment tools; other specialists have no separately declared tools.

The Orchestrator and Skill preserve:
- Required human authorisation before claim settlement/closure or consequential external decisions.
- Slack reviewer identity and approval-scope verification; a Slack message is not itself an approval.
- The rule to apply Case_Memory only when `approval_status=approved`, within scope and below any authoritative company/carrier rule.
- Model uncertainty, image authenticity and policy-draft limitations; no promotion of unapproved policy to official policy.
- Instructions not to silently modify agent config/policy or invent external tool execution.
- Explicit limited scope of `MEM-0001`.

## External test evidence

- `tests/results/2026-12-04-clm0014-integrated-visual.md`: controlled integrated synthetic image assessment (Liquid d1.2), Slack human-review request, Sheets persisted recommendation and audit, pending human approval.
- `tests/results/2026-12-04-t05-ab-memory-evaluation.md`: one paired read-only evaluation of approved-memory gating; approved status restored after Run A, corroborated by the database.

These are team-reported Fleet runs corroborated where possible by direct native Sheet read-back; this ZIP **does not contain Fleet runtime traces, screenshots, tokens, the private KV image or live service credentials**.

## Credential and portability review

Automated pattern scan of all 12 extracted text/JSON files found **no apparent** hard-coded API keys, bearer tokens, private keys or password assignments. This is a pattern-based scan, not a proof that no identifier could be sensitive. **Workspace/tenant/user identifiers, connection provider IDs, live tool endpoints and external resource IDs exist in the exact export**, so the original archive should be delivered through the assignment's appropriate access-controlled submission mechanism, **not committed to this public GitHub repository**.

A new deployment still requires connecting Google Sheets, Google Docs, Slack and the separately hosted Cloudflare Worker / KV / Liquid provider. ZIP export is not a standalone executable snapshot of external infrastructure.

## Schedule caveat

The exported `config.json` contains `cron_schedules=["0 8 * * 1"]` and `config.configurable.triggers_paused=false`. A prior UI review marked the weekly `ClaimFlow - Pending Evidence Monitor` schedule as **paused**. The aggregate trigger field and cron declaration **do not prove this individual schedule's live enabled/paused state**. Before any real use, the schedule's **Active/Paused** badge in the Fleet Schedules panel is the authoritative control; it must remain **Paused** for the course demonstration unless explicitly approved. No execution of the recurring schedule was demonstrated.

## Release verdict

**PASS — source configuration / archive integrity, not a full live deployment audit.** Keep `agent (11).zip` unchanged as the actual submission artifact. There is no need to rerun Fleet solely to re-export the same files.

**Open handoff items outside Fleet:** reconcile Marc's final metric ledger; receive/approve David's policy status accurately, Juan's labelled fixtures, Jorge's pitch deck and six individual PDF one-pagers; verify the course upload before Sunday, 6 December 2026.
