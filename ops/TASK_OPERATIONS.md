# Task operations: native GHL marketing Kanban

Space: "CapBloom AI Marketing Department" (private) in location `jpJmYlB45copmQY7QBK1`. Structure, fields and controls: `ops/COMMAND_CENTER.md`.

Rules
- Workers move a task to the next right status. They never close tasks. **Only the CMO closes.**
- Skip what doesn't apply (by Task Type): Research/Internal stop at QC → Performance Measured or CMO close. Content/Campaign take the full path. Ops skip Scheduled when nothing is timed.
- Every status change adds a comment: `from → to | role | evidence link | Execution ID`.
- Always-required fields: title, AI Employee, Task Type, Campaign (or None), due date, Approval Requirement.

| Status | Responsible | Entry criteria | Required fields added | Completion criteria | Next action |
|---|---|---|---|---|---|
| Marketing Opportunities | CMO (any role may add) | Idea with source and why it matters to capital raisers | Content Pillar or area, source in description | CMO scored impact, effort, fit | Prioritized Backlog, or CMO closes |
| Prioritized Backlog | CMO | Scored and worth doing | Success Metric, priority 1-4 | Capacity free (max 2 active workers) | Assigned |
| Assigned | CMO | Owner role and inputs ready | AI Employee, start and due date | Worker acknowledged in comment | In Progress |
| In Progress | Assigned role | Brief and inputs linked | — | Deliverable exists, evidence records saved | Quality Control |
| Quality Control | QA reviewer (Sonnet) | Deliverable URL + QC gate result | Deliverable URL | Verdict written (scorecard for marketing, internal checklist otherwise) | Ready → Awaiting Approval (Tier D, or C outside a record) / Approved (inside an approved campaign record) / Performance Measured (internal). Changes → Needs Revision |
| Needs Revision | Original role | Findings in comment | — | Fixes done (max 3 rounds, then escalate) | Quality Control |
| Awaiting Approval | Marisa | Ready verdict; tier needs her | Approval Requirement | Her approve or reject comment | Approved / Needs Revision |
| Approved | CMO | Approval Reference = her comment, or approved campaign ID | Approval Reference | Execution plan set | Scheduled, or Published / Executed if immediate |
| Scheduled | Social Planner / Email Marketer / Handoff Runner | Approved; time inside campaign window | Execution ID, Performance Review Date | Execution logged | Published / Executed |
| Published / Executed | Executing role | Log shows success | Deliverable URL (live) | Review date reached | Performance Measured |
| Performance Measured | Analytics | Data for the review window | Result vs Success Metric in comment | Lesson written | CMO closes; new Opportunities if any |
| Blocked | Role that hit it | Reason + exact need in comment | Retry Count if failure | Unblocked | Back to prior status |
| Closed | **CMO only** | Measured, rejected, or no longer needed | Closing reason in comment | — | — |
