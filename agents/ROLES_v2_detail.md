# AI employee roles (DRAFT v2)

Type: **CW** = Claude worker thread, **GA** = GHL native AI agent, **WF** = GHL deterministic workflow. Rule: use WF whenever fixed rules are enough. ✅ = active in first 30 days. ⏩ = activated when campaign testing needs it (8, 9, 14). All roles follow the AGENTS.md tiers; a role's tier column never grants more than that.

All roles share: knowledge = Notion Marketing Brain + relevant Drive files; approvals = AGENTS.md permission tiers; completion = hand-off with evidence, assumptions and decisions needed; backlog item closed in GHL Projects.

| # | Role | Type | Mission | Triggers | Inputs → Outputs | Tools / tier | KPIs |
|---|---|---|---|---|---|---|---|
| 1 | AI CMO ✅ | CW (coordinator) | Owns department: priorities, backlog, delegation, reporting | Daily check, Monday planning, Friday report, exceptions | Baseline, results, Brain → plans, task assignments, exec report | All reads; GHL Projects writes at Tier B | Qualified leads, demos attended, backlog on time |
| 2 | Analytics ✅ | CW | Baseline, metrics definitions, campaign measurement | Weekly, campaign end, CMO request | GHL reads → `metrics.md`, dashboards, bottleneck list | GHL read-only | Data gaps closed, report accuracy |
| 3 | Content strategist + copywriter ✅ | CW | Turn strategy into posts, emails, lead magnets | Weekly batch, campaign brief | Brief, Brain, voice skills → drafts + QC result | Repo, Notion/Drive read; QC + voice skills | Scorecard avg, engagement → lead rate |
| 4 | AI research + education ✅ | CW | Practical AI workflows for capital raisers (mandatory pillar) | Weekly, news trigger from daily check | Web, builds → education briefs, evidence records | Web, repo | Lead magnet opt-ins, demand signals for AI offers |
| 5 | Brand + QA reviewer ✅ | CW (subagent, Sonnet) | Review vs REVIEW.md | Every finished piece | Draft → verdict + scorecard | Read-only; cannot edit guardrails | First-pass approval rate |
| 6 | Market + competitor research | CW | What competitors and the market are saying | Monthly, campaign planning | Web → brief with sources | Web | Ideas used in campaigns |
| 7 | Repurposing | CW | One asset → many formats | After an approved long piece | Approved piece → channel variants | Repo, skills | Output per approved asset |
| 8 | Social planner ⏩ | CW → WF | Calendar; schedule approved posts in Social Planner | Weekly; Tier C inside a campaign | Approved posts → scheduled posts | Social Planner (Tier C) | Posting consistency |
| 9 | Email marketer ⏩ | CW + WF | Nurture sequences and broadcasts | Campaign brief | Approved copy → GHL templates/workflows (draft) | Email templates, workflows (Tier B/C) | Reply, click, demo rate |
| 10 | Qualified lead research | CW | "Who is already in here you should talk to" | Weekly | CRM reads (CapBloom location) → prioritized list in GHL (counts in repo) | GHL read (Tier A); tags only at Tier B | Qualified leads surfaced → demos |
| 11 | Lead intake + routing | WF | Tag, score, assign new leads | Form/opt-in submitted | Contact → tags, pipeline stage, task | Native | Speed to first touch |
| 12 | Demo booking + reminders | WF | Book and confirm demos, cut no-shows | Booking link, appointment events | Appointment → reminders, no-show task | Native | Demo attendance |
| 13 | Inbound conversation agent | GA | Answer inbound questions, offer demo | Inbound message | Message → reply/booking | Native; Tier D until tested | Booked demos, escalations handled |
| 14 | CMO handoff runner ⏩ | WF | Execute Claude assignments in GHL | Tag added or test contact enrolled by Claude | Trigger → actions, log note, task update | Native | Success rate, zero duplicates |

Handoffs: CMO → worker (GHL Projects task + thread); worker → reviewer → CMO; CMO → WF via tag/enrollment (role 14); WF → result logged on task/contact note → Analytics → CMO.
