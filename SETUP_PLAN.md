# CapBloom Marketing Dept: setup plan (DRAFT v2)

Dec 9, 2026. Nothing below has been created, connected or activated.

## 1. What I checked (tool search and tool descriptions, Dec 9, no live calls to your data)

| Need | Available? | Notes |
|---|---|---|
| GHL task/backlog | Yes | GHL Projects = command center. Full design in ops/COMMAND_CENTER.md. No task dependencies; one assignee; status-change triggers unverified. |
| Read workflows, logs, stats | Yes | search, get definition, logs, log statistics |
| Create/update/activate workflows | Yes | Exists, so it must be fenced (Tier B/D) |
| Claude triggers a GHL workflow | Yes, indirectly | "Add contact to workflow" or add a tag that a workflow listens for. |
| Run a GHL Agent Studio agent directly | No | List only. Run agents through a workflow step instead. To test. |
| Email campaign stats | Yes | get campaign stats |
| Built-in duplicate guard and approval | Yes | GHL write calls require an idempotency key and an approval prompt |
| Claude scheduled work | Yes | Scheduled cloud runs (cron) for the rhythm |
| GHL events pushing into Claude | No | No native path without outside tools. Claude reads on a schedule instead (daily check). |
| Location isolation | **Not enforced** | The connection lists 20+ locations incl. client accounts. The location is chosen per call, not locked. |
| Skills + connectors in cloud threads | Yes in this thread | QC gate, brand voice, Notion, Drive, GHL all visible here. Confirm in first worker thread. |

## 2. Location isolation (blocker for unattended writes)
- Today: agency-wide connection; any thread could pick a client location. The brief's location check is a rule, not a lock.
- Fix to investigate (your clicks in GHL): a **sub-account-level** Private Integration / connection created inside CapBloom's own location, with only needed scopes (contacts, tags, projects/tasks, workflows read + enroll, emails read, social read). Then turn off the agency-wide connector for this project.
- Until done: read-only calls after a location check, and every write approved by you one at a time.

## 3. Round trip: Claude → GHL → result → analysis
1. CMO creates or moves a task in the Command Center (status map in ops/COMMAND_CENTER.md), with Execution ID and Approval Reference.
2. Claude adds tag `cmo-run-<campaign>` or enrolls an internal test contact in a named workflow (role 14).
3. Workflow executes natively (send, assign, agent step).
4. Workflow writes the result to a contact note / task comment and sets the task status.
5. Analytics reads logs and stats next run and reports to the CMO.
- Duplicates: idempotency key per write; workflow "allow re-entry" off.
- Retries: max 2, then log and stop.
- Errors: workflow logs read in the daily check; failures become exceptions in the Friday report.
- Emergency pause: "PAUSE" → CMO sets its workflows to draft and stops Tier B/C actions. A GHL tag `cmo-paused` that every CMO workflow checks first.
- Test only on internal test contacts in CapBloom's location, with your approval.

## 4. Review gate replacement
The starter's GitHub review gate and Opus reviewer are dropped (code-focused, costly). Replacement: QC gate + voice skills, Sonnet reviewer per REVIEW.md, review log in `reviews/`, your approval tiers, and pull requests into main that only you merge. Keep the brief-length check.

## 5. Repo (proposed, not created)
`capbloom-marketing`, private, under marisa-arch. Folders: `agents/`, `plans/`, `campaigns/`, `drafts/`, `evidence/`, `reviews/`, `baseline/`; files `AGENTS.md`, `REVIEW.md`, `metrics.md`, `decisions.md`.

## 6. 30-day rollout (dates slip before reliability or privacy does)
- **Week 1:** confirm CapBloom location id; read-only check of GHL Projects and workflow trigger types (see ops/COMMAND_CENTER.md); asset audit (Notion pages, Drive, existing GHL workflows, agents, skills); read-only 90-day baseline; draft qualified lead/demo definitions; location isolation fix started.
- **Week 2:** approve rhythm, roles and definitions; create repo; CMO setup; build the GHL Command Center Space and test 3 tasks through every status (your OK per ops/COMMAND_CENTER.md); pick and approve first campaign.
- **Week 3:** test round trip on internal contacts; build campaign assets in draft; Analytics sets tracking.
- **Week 4:** launch first campaign (Tier C after approval); start daily/weekly/Friday rhythm; first exec report.

## 7. First campaign (pick after baseline)
| | Investor Intelligence | The AI-Powered Capital Raiser |
|---|---|---|
| Fits Brain | Strong (emerging territory) | Strong (AI pillar, build-in-public) |
| Revenue tie | Emerging offer; no proven results yet | Feeds core CRM/services demos and tests AI demand |
| Risk | Over-claiming an unproven tool | Generic AI content if not specific |
| Assets | Product spec in Notion, demo account | Needs a lead magnet |
**Leaning:** The AI-Powered Capital Raiser first, with an Investor Intelligence module inside it. It supports today's revenue offers, uses the mandatory pillar and tests AI demand without claims risk. Final call after the baseline.

## 8. Measurement from day one
`metrics.md` holds definitions, attribution rule (proposed: first touch for source, last touch before demo for campaign credit), baseline limits and data quality issues. Each campaign has a one-page scorecard, filled manually at first.

## 9. Cost control (proposal)
- Sonnet default; stronger model logged with reason.
- Max 2 worker threads; daily check is one short Sonnet run, silent unless needed.
- Weekly budget: about 10 worker runs plus the scheduled rhythm. The CMO asks before going over.
- I can't see your plan's usage or billing from here, so Friday reports list run counts for you to compare.
