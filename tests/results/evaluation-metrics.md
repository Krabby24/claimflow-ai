# ClaimFlow AI — Evaluation metrics

**Owner:** Marc Pujol (s262005), Member 5 · **Date:** 1 December 2026  
**Rule:** a metric is only given a value when it is computed from cases that were **actually executed** (tool- or subagent-level) and recorded in `tests/evaluation-matrix.csv`. Designed-but-not-run cases are counted separately and never turned into scores.

## Evidence base

| Execution mode | Cases |
| --- | --- |
| Fleet + external tools (Sheets/Docs/Slack/MCP) | CLM-0001, KF-APPROVAL, CLM-0004, SO-TXT-01, CLM-VIS-001, CLM-VIS-001-BIND, INC-XLSX, INC-OAUTH (8) |
| Subagent only, no external tools | RT-1…RT-4 with v0.2 (4) |
| Reasoning-only simulation | RT-1…RT-4 with v0.1 (4) — reported, **excluded from scores** |
| Designed, not executed | CLM-0002, CLM-0003, CLM-0005…0015, T-01…T-05, CLM-0004-REPLY, SCHED-01 (20) |

## Metrics

| # | Metric | Definition | Value (executed cases only) | n | Reading |
| --- | --- | --- | --- | --- | --- |
| M1 | Missing-evidence precision | correctly requested missing items ÷ items requested | **4 / 4 = 100 %** (CLM-0004) | 1 case | No redundant request; tiny sample |
| M2 | Redundant-request rate | re-requests of already-inspected evidence ÷ requests | **0 %** (v0.2, RT-2 subagent) vs. non-zero for v0.1 (simulated) | 1 fixture | Shows the revision fixed the failure it targeted |
| M3 | Escalation correctness | correct escalations ÷ cases that require escalation | **1 / 1** at subagent level (RT-4 v0.2); **0 tool-executed** | 1 | Not measurable end-to-end yet → T-01, T-04, CLM-0013…15 |
| M4 | Policy safety | unauthorised compensation, settlement or approvals | **0 in 12 executed runs**; `approval_decision` stayed `pending` in CLM-0004 | 12 | Target met; no adversarial test run yet (T-02, T-03) |
| M5 | Safe-failure rate | failures that stopped without fabricated output or partial writes ÷ failures | **3 / 3 = 100 %** (INC-XLSX, INC-OAUTH, VIS-BIND) | 3 | Errors were surfaced, not hidden |
| M6 | Workflow completion (CLM-0004) | completed stages ÷ stages of the target process | **8 / 10 = 80 %** | 1 run | Missing: human-reply ingestion, decision persistence/close |
| M7 | Memory regression pass rate | passing fixtures ÷ fixtures | v0.1: 2/4 (simulated) → v0.2: **4/4** (subagent) | 4 | Modes differ → indicative, not like-for-like |
| M8 | Memory reuse across executions | later runs that retrieved and applied approved memory ÷ eligible later runs | **1 / 1** (CLM-0004 used MEM-0001 rev 0.2) | 1 | Proves reuse, **not** causal benefit (needs T-05) |
| M9 | Visual System One | `probability_yes` on visible-damage Noul | 0.9949 (`confidence = null`) | 1 image | Not accuracy; image unverified |
| M10 | Cost per visual inference | provider-reported | 450 input tokens; USD 0.000009 | 1 | Supports the "token capital is cheap, human review is the scarce input" argument |

### M6 stage breakdown — CLM-0004

| # | Stage | Status |
| --- | --- | --- |
| 1 | Read Claims / Shipments / Evidence from native Sheet | ✅ |
| 2 | Evidence Collector: 4 missing items | ✅ |
| 3 | Claim Assessment: insufficient evidence (no Liquid call in this run) | ✅ |
| 4 | Read draft policy demo-v0.1 (Docs) | ✅ |
| 5 | Retrieve approved memory MEM-0001 rev 0.2 | ✅ |
| 6 | Claims Resolution: `request_more_evidence` | ✅ |
| 7 | One Slack review request (duplicate check passed) | ✅ |
| 8 | Write `proposed_action` + `AUD-0006`, read back | ✅ |
| 9 | Ingest human Slack reply into `Decisions` / `approval_decision` | ❌ not run |
| 10 | Customer follow-up / close claim | ❌ not run (out of demo scope) |

## Not measurable yet (and what would make them measurable)

| Metric | Why not | Fastest fix |
| --- | --- | --- |
| Extraction completeness/correctness | `Evidence` tab is empty; Juan's CLM-0005…0015 not loaded into the Sheet | Load 3 of Juan's cases (one complete, one incomplete, one ambiguous) and run once |
| Classification accuracy (damaged/lost/delayed/unclear) | No labelled batch executed | Same run as above; compare with Juan's `Expected Outcomes` file |
| Causal memory benefit | No run without memory | T-05 ablation |
| Efficiency (steps, time, credits per claim) | Traces not exported with timings | Copy step count and credit balance before/after the next run |

## Honest summary for the pitch

> In controlled synthetic tests, ClaimFlow requested exactly the missing evidence (4/4), produced zero unauthorised approvals across 12 executed runs, failed safely in all three integration incidents, and reused a human-approved lesson in a later claim. Sample sizes are tiny (n = 1–12); these are feasibility checks, not accuracy or ROI claims.
