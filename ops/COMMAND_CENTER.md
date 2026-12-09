# GHL Command Center: proposed configuration (DRAFT, nothing created)

CapBloom's internal location only (id: [to confirm]). Every call checks the location first.

## 1. What the GHL tools support (checked Dec 9 from tool descriptions, no live calls)
- Create a private Space, folders, lists, tasks, subtasks, comments and recurring tasks. Yes.
- Custom statuses. Yes, but there are exactly 4 fixed groups: Not started, Active, Done, Closed. That matches your design. Updating statuses replaces the whole set. Built-in statuses can't be removed, only relabeled, so I read the current set first.
- A private Space needs at least one user id, which is yours. AI employees aren't GHL users, so they go in a custom field.
- Task custom fields. Yes, through the Custom Fields API (object "task").
- Native fields: title, description, one assignee, start and due date, priority 1-4, status, parent task and subtasks, linked contact, comments.
- **Not found:** task dependencies (workaround: subtasks + Blocked + a "blocked by" comment). Only one assignee per task.
- **Unverified:** whether a GHL workflow can trigger when a *Projects* task changes status. Week 1 check: read the location's trigger list. Until confirmed, status changes are picked up by the CMO's scheduled check, not by instant triggers.
- Note: a task counts as "complete" in GHL once it reaches any Done status. So "Published / Executed" marks it complete before performance is measured.

## 2. Structure
Space: **CapBloom AI Marketing Department** (private, you plus any team you add)

| Folder (area) | Lists |
|---|---|
| Strategy & Intelligence | Opportunities & Research · Plans & Exec Reports · Experiments |
| Content & Distribution | Content Production · AI Education · Social & Distribution |
| Growth & Lead Generation | Campaigns · Lead Research · Email & Nurture |
| Marketing Operations | Workflows & Automation · Tracking & Data · System Health & Exceptions |

## 3. Statuses
- **Not started:** Marketing Opportunities · Prioritized Backlog · Assigned
- **Active:** In Progress · Quality Control · Needs Revision · Awaiting Approval · Approved · Scheduled · Blocked
- **Done:** Published / Executed · Performance Measured
- **Closed:** native default

## 4. Custom fields (task)
| Field | Type | Use |
|---|---|---|
| AI Employee | Dropdown (roles from ROLES.md) | Who does the work |
| Campaign | Dropdown, plus "None" | Groups work |
| Content Pillar | Dropdown (5 pillars) | Mix tracking |
| Marketing Channel | Multi-select (LinkedIn, Email, Social, Blog, Lead magnet, Internal) | |
| Deliverable URL | URL | Repo draft, doc or GHL asset |
| Approval Requirement | Dropdown (Tier A / B / C / D) | From AGENTS.md matrix |
| Performance Review Date | Date | When Analytics measures |
| Success Metric | Text | e.g. "demos booked from post" |
| Execution ID | Text | Duplicate guard (see 6) |
| *Added by me:* Approval Reference | Text | Link or date of your OK |
| *Added by me:* Task Type | Dropdown (Research, Internal, Content, Campaign, Ops) | Decides which statuses are skipped |
| *Added by me:* Retry Count | Number | Failure handling |

## 5. Status map
Paths: **Research / Internal:** Opportunities → Backlog → Assigned → In Progress → QC → Performance Measured (or Closed). **Content / Campaign:** the full path. **Ops:** In Progress → QC → Awaiting Approval → Approved → Published / Executed.

| Status | Responsible | Entry criteria | Completion / exit | Next action | Trigger |
|---|---|---|---|---|---|
| Marketing Opportunities | CMO, Analytics, Research | Idea with source and why it matters | CMO scores impact, effort and fit | Backlog or Closed | CMO check |
| Prioritized Backlog | CMO | Scored; Task Type, Pillar, Success Metric set | Capacity free (max 2 workers) | Assigned | CMO Monday |
| Assigned | CMO | AI Employee, due date, Approval Requirement set | Worker starts | In Progress | CMO starts thread |
| In Progress | Assigned AI employee | Brief and inputs present | Draft and evidence records exist, Deliverable URL set | QC | Worker |
| Quality Control | QA reviewer (Sonnet) | Deliverable + QC gate result | Verdict ready → next; changes → Needs Revision | Awaiting Approval, or Performance Measured for internal | Worker calls reviewer |
| Needs Revision | Original employee | Findings in a comment | Fixed (max 3 rounds, then escalate to you) | QC | Worker |
| Awaiting Approval | **You** | Tier D, or Tier C outside a brief | You approve or reject in a comment | Approved or Needs Revision | Exec report + GHL notification |
| Approved | CMO | Approval Reference filled from your comment | Scheduling done | Scheduled | CMO check |
| Scheduled | Social / Email role, workflow | Approved, date set, Execution ID set | Ran (log entry) | Published / Executed | GHL native schedule |
| Blocked | Whoever hit it | Reason + exact need in comment | Unblocked | Return to prior status | Daily exceptions |
| Published / Executed | Workflow + CMO | Execution logged, URL set | Review date reached | Performance Measured | Review date |
| Performance Measured | Analytics | Results vs Success Metric in comment | CMO reads lesson | Closed + new Opportunities | Weekly analysis |

## 6. Controls
- **Duplicate prevention:** Execution ID = `campaign-task-action-date`. Before any create, search for an open task with the same title and campaign. Before executing, check the Execution ID wasn't already logged. GHL write calls require an idempotency key. Workflows don't allow re-entry.
- **Approval enforcement:** only you move a task to Approved, or you leave an approval comment the CMO copies into Approval Reference. Nothing goes to Scheduled without it. The daily check flags any Approved task with no reference and moves it back. This is a rule plus an audit, because GHL likely can't lock a status to one user (to verify).
- **Execution logging:** every status change adds a task comment: from → to, who, evidence link, Execution ID. Every GHL write gets a line in the repo's weekly log.
- **Failure handling:** at most 2 retries (Retry Count). Then Blocked with the error, and it shows up in the next daily exceptions. 3 failures of one workflow in a week pauses it, and you're told.
- **Emergency pause:** "PAUSE" stops all Tier B/C actions, and CMO workflows check a `cmo-paused` tag first.

## 7. Build order (after your approval)
1. Confirm the location id. 2. Read the existing spaces, statuses, users and workflow trigger types (read-only). 3. Show you the exact create calls. 4. With your OK, create the space, folders, lists, statuses and fields. 5. Create 3 test tasks and walk one through every status.
