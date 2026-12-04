# ClaimFlow AI — DTU Applied AI for Entrepreneurs

**Project status (4 December 2026): Final Fleet export inspected and integrity-verified. CLM-0014 controlled integrated visual triage and T-05 paired approved-memory test executed. Human-review and policy-draft constraints remain in place.**

ClaimFlow AI is a **human-supervised, multi-agent assistant for synthetic logistics claims** (damage, delay and loss). The project combines LangSmith Fleet agents, the Liquid AI d1.2 System One decision model (including a controlled visual assessment), versioned draft policy checks, Slack human review, Google Sheets operational records, and a supervised Knowledge Factory.

> **Academic demonstration only:** No real customer claims, verified physical damage, production carrier rules or compensation decisions. Source-backed observations and model suggestions are not settlement authority.

## Demonstrated components

- **Fleet Orchestrator + four subagents:** `evidence-collector`, `claim-assessment`, `claim-resolution` (called **Claims Resolution** in the project narrative), and `knowledge-curator`.
- **Google Sheets:** operational case, shipment, evidence, decision, approved memory, improvement flag and audit records; verified reads/writes. The native Google Sheet, **not an imported Excel file**, is required for the Sheets API.
- **Google Docs:** retrieved the `demo-v0.1` draft claims-policy document.
- **Slack:** Fleet posted a `CLM-0004` recommendation to `#claimflow-demo`; the human replied in the thread approving **evidence collection only**. Fleet read the reply, but the Slack author ID was not exposed to the agent; a human verified the reviewer and manually recorded the scoped decision for CLM-0004. Automatic reviewer-verification and persistence remain **not demonstrated**.
- **Cloudflare Worker custom MCP + Liquid AI d1.2:** real text-only System One and separate visual inference (`CLM-VIS-001`, `EV-VIS-001`) tested. Visual sample was an **unverified internet photograph** and is deliberately excluded from this repository.
- **Knowledge Factory:** verified `KFL-0001` -> human-approved `MEM-0001` rev `0.2`, stored in Google Sheets; later `claims-resolution` used the retrieved memory while processing a **new** synthetic case, `CLM-0004`.
- **Schedule:** `ClaimFlow - Pending Evidence Monitor`, Mondays at 09:00 browser-local time, **configured but PAUSED and not execution-tested** to conserve Fleet credits.
- **Controlled integrated visual workflow (4 Dec):** `CLM-0014` processed one synthetic JPEG with Liquid d1.2 visual System One (`image_processed=true`, `probability_yes=0.994457`, **not** an accuracy measurement), posted one TEST human-review request, persisted `request_more_evidence` and `AUD-0008`; approval remains `pending`. See [`CLM-0014 results`](tests/results/2026-12-04-clm0014-integrated-visual.md).
- **Memory ablation (4 Dec):** in one paired read-only T-05 run, the unapproved (`pending`) procedural memory was excluded while the approved revision was applied; the recommendation was unchanged, but the proposed evidence checklist differed. See [`T-05 results`](tests/results/2026-12-04-t05-ab-memory-evaluation.md). No statistical accuracy benefit established.

Read the detailed status and evidence inventory in [`docs/implementation-status.md`](docs/implementation-status.md). The **actual Fleet ZIP (`agent (11).zip`) has been downloaded and reviewed**: 12 files, 40 main tools, four subagents, valid JSON, no drift from previous export. See [`final export verification`](fleet/EXPORT_VERIFICATION_2026-12-04.md). The original ZIP is **not published** in this public repository because it contains workspace and connection identifiers; keep the original for the controlled course submission. Repository skill files remain distinct from the native Fleet export.

## Process flow

```mermaid
flowchart LR
    A[New synthetic claim / Fleet or Slack input] --> O[Fleet Orchestrator]
    O --> E[Evidence Collector]
    E --> C[Claim Assessment]
    C --> R[Claims Resolution]
    D[(Google Sheets: claims / evidence / memory)] <--> O
    P[(Google Docs: draft policy)] --> R
    M[Cloudflare MCP -> Liquid AI d1.2<br/>text & visual, on-demand] -.-> C
    K[(Approved Case_Memory)] --> R
    R --> H[Slack human review]
    H --> W[(Decisions / Claims / Audit_Log)]
    W --> Q[Knowledge Curator: propose improvement]
    Q --> G{Human approves?}
    G -->|Yes, after limited tests| K
    G -->|No| Q
```

**Important:** this diagram illustrates the *intended whole lifecycle*. The Slack operator reply was observed and its narrowly scoped decision was recorded manually; fully automated reviewer identity verification and customer follow-up remain untested. The weekly schedule was reported paused in the Fleet UI, though the exported config alone does not establish its live per-schedule status. No compensation automation exists.

## Repository guide

| Path | Purpose |
| --- | --- |
| [`docs/architecture.md`](docs/architecture.md) | As-built architecture and remaining boundaries |
| [`docs/data-contract.md`](docs/data-contract.md) | Shared conceptual contract and observed Sheets schemas |
| [`docs/integrations-and-deployment.md`](docs/integrations-and-deployment.md) | Connections, Worker, KV, permissions and safe deployment |
| [`docs/implementation-status.md`](docs/implementation-status.md) | Evidence-based implementation status |
| [`docs/demo-script.md`](docs/demo-script.md) | Low-credit, accurate demo narration and pending checks |
| [`tests/results/2026-11-26-fleet-verified.md`](tests/results/2026-11-26-fleet-verified.md) | Early integration-test results and limits |
| [`tests/results/2026-12-04-clm0014-integrated-visual.md`](tests/results/2026-12-04-clm0014-integrated-visual.md) | Integrated visual tool call, human-review gate, persistence and audit |
| [`tests/results/2026-12-04-t05-ab-memory-evaluation.md`](tests/results/2026-12-04-t05-ab-memory-evaluation.md) | Paired memory-gating evaluation and limits |
| [`fleet/EXPORT_VERIFICATION_2026-12-04.md`](fleet/EXPORT_VERIFICATION_2026-12-04.md) | Direct inspection and checksum of actual Fleet export |
| [`worker/`](worker/) | Reviewed copy of deployed-style Cloudflare MCP Worker source, **no credentials or third-party image** |
| [`skills/`](skills/) | Team-maintained skill drafts, **not automatically deployed to Fleet** |
| [`fleet/`](fleet/) | Final export manifest and evidence. Original Fleet ZIP retained outside public GitHub for submission |
| [`docs/reference/`](docs/reference/) | Project context and original team role/deadline plan |
| [`pitch/`](pitch/) and [`one-pagers/`](one-pagers/) | Group deliverables |

## Collaboration and deadlines

Read `docs/reference/ClaimFlow_AI_Team_Work_Plan.pdf`, keep work on feature branches and submit pull requests. The six team roles and task ownership in that document are unchanged. GitHub and Slack invitations are separate from Fleet/Google account permissions; **never share account passwords**.

- **Official submission deadline: Sunday 6 December 2026** (confirm the platform's exact cutoff time).
- Required Fleet items per lecturer: `AGENTS.md`, `config.json`, `SKILL.md`, `tools.json` **from the real Fleet export**, plus the PDF pitch deck and six article-connected individual one-pagers. Do not confuse this repository's `AGENTS.md` or `skills/*/SKILL.md` with exported Fleet artefacts.

## Privacy and reproducibility

This repository is currently **public**: consider changing it to **private** before publishing operational metadata or allowing collaborators to add screenshots. Never commit API keys, OAuth tokens, MCP bearer tokens, `.dev.vars`, credential-bearing exports, real customer data, or the third-party visual demo image. The external worker, KV image, live Sheets/Docs and Slack resources are **not recreated automatically by downloading the Fleet ZIP**.
