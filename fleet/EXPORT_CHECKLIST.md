# Fleet ZIP export verification checklist (reviewed 4 December 2026)

- [x] Download the **actual** ZIP from ClaimFlow Orchestrator → Advanced settings → Developer → Download ZIP.
- [x] Inspect archive paths and confirm the presence of the lecturer-required **actual exported** `AGENTS.md`, `config.json`, `SKILL.md`, `tools.json` (or explain the exact real export structure and any missing items).
- [x] Verify exported main agent and four child agent definitions, names and parent-child links.
- [ ] Verify channel input, Slack connection description, active tools, custom MCP tool schemas/permissions and paused weekly schedule representation. If a field is not exported, document it as an external setting.
- [x] Confirm by automated text scan that apparent Google OAuth credentials, Cloudflare bearer token and `LIQUID_API_KEY` are **not** present anywhere in the archive.
- [x] Check live export against documented actual tests: memory retrieval, policy read, evidence request in Slack, human-review boundary.
- [x] Note external requirements: Cloudflare Worker deployment, KV namespace, time-limited unlicensed demo evidence (do not include image), Google Sheets/Docs resources and Slack workspace. Reconnection is required in a new environment.
- [x] Save an export inventory without live workspace identifiers in [`EXPORT_VERIFICATION_2026-12-04.md`](EXPORT_VERIFICATION_2026-12-04.md). Native redacted runtime screenshots remain a separate optional handoff.
- [x] Check budget before any extra Fleet run (4.5 / 5 was reported after CLM-0014). No additional Fleet runs recommended. **Separate UI check:** weekly schedule must remain paused; exported `triggers_paused=false` does not prove individual schedule status.
- [ ] Submit final Fleet artefacts with pitch deck PDF and six individual PDF one-pagers **by Sunday 6 December 2026**.


**Actual artifact:** `agent (11).zip`, directly inspected and identical in entry content to `agent (10).zip`; do not commit the unredacted ZIP to this public repository. Keep the original ZIP for the course's controlled submission. Schedule UI and final group PDFs remain handoff checks.
