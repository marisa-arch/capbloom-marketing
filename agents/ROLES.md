# The agents (one-page roster, Dec 10, 2026)
Each agent = one of Marisa's existing Claude skills. Every agent reads the Notion Marketing Brain first (current rules incl. Dec 10: LP / investor psychology focus, Marisa is not positioned as a deal expert). Detailed v2 role specs: `ROLES_v2_detail.md`.

Status: **mapped, not wired.** Nothing runs on a schedule. Each agent gets one hand test, then Marisa approves a weekly schedule.

## Idea agents (find what to talk about)
| Agent | Skill(s) | When (proposed) | Output lands |
|---|---|---|---|
| Content Scout | cb-engine-content-scout | Mon | Idea list → GHL "Mktg Opportunities" + Notion |
| AI Opportunity Scout | cb-engine-ai-opportunity-scout | Mon | AI education ideas → same |
| Founder Interview | cb-engine-weekly-content-session | Fri (with Marisa, 30 min) | Raw stories and opinions → next week's content |

## Writing agents (turn ideas into drafts)
| Agent | Skill(s) | When (proposed) | Output lands |
|---|---|---|---|
| Atomizer | cb-engine-content-atomizer | Tue | 1 idea → channel pieces |
| LinkedIn Writer | cb-brand-linkedin-post | Tue | 2 posts/week → Notion Approve board |
| Facebook Writer | cb-engine-social-batch | Tue | FB batch → Notion Approve board |
| Instagram Writer | cb-engine-instagram-copy + cb-insta-batch | Tue | IG captions → Notion Approve board |
| Blog Writer | cb-brand-blog (+ cb-engine-blog-scheduler) | Wed | Blog draft → Notion Approve board |
| Newsletter Writer | cb-brand-newsletter (+ cb-voice for Marisa emails) | Wed, every other week | GHL email campaign **draft** |

## Check agents (nothing reaches Marisa unchecked)
| Agent | Skill(s) | When | Output |
|---|---|---|---|
| Voice Check | cb-brand-voice-capbloom | after every draft | Fixes to voice |
| QC Gate | cb-qc-gate (+ REVIEW.md) | after Voice Check | Pass / fix list. Pass → "Awaiting Approval" |

## Running the department
| Agent | Does | When |
|---|---|---|
| AI CMO | Plans the week, assigns, updates GHL board, Friday report | Mon + Fri |
| Analytics | Results vs targets (demos, opt-ins) | Fri |
| Lead Research | "Who's already in your CRM you should talk to" | Weekly, read-only |

Approval board: Notion Approve view https://www.notion.so/257e6bd9210d4bf0802f3da07282c43a?v=432f3f5fb62c81f89a2b000cb5971353 (content) and GHL Space "Awaiting Approval" (campaign/ops tasks).

## Must lock before wiring (can send or publish on their own)
Not yet verified line by line. Each one is checked during its hand test, and any send/publish step is switched to draft-only first.
- cb-engine-blog-scheduler (schedules blog posts)
- cb-engine-ghl-publisher (publishes into GHL)
- Old Notion Marketing Command Center routine (Slack #marketing, auto-publish) — check if still active
- Any skill that posts to Slack #marketing

## Hand test results
- 2026-12-10 Content Scout: PASS (read-only). 40+ rows at Status=New; 3 strong (all from the client podcast, LP/investor angles). AI Opportunity rows mostly not for capital raisers.
  Found and locked: (a) posts a nag to Slack #marketing, (b) flips Notion rows New->Reviewed/Archived/Used. For the dept: results go to the thread/Approve board, not Slack; status changes only after Marisa picks.
- 2026-12-10 LinkedIn Writer (cb-brand-linkedin-post): grade FIX (Marisa: "still sounds like AI"). Skill has no send/publish step (it stops at the draft). Test draft "Every capital source has a buy box" rewritten by Marisa, in Review queue. Her edits saved as new rules in the skill ("Learned from Marisa's edits", Dec 10). Content Scout grade: FIX (send to Approve board, not Slack).

- 2026-12-16 QC Gate (cb-qc-gate): grade KEEP. Caught a made-up timeframe, 2 fragments, filler words. Its Slack summary step is locked (results go in the Notion row instead).

## Wiring plan
1. Hand-test each agent once, in order: Scout → Atomizer → LinkedIn → Voice Check → QC Gate → Approve board. One per session. Marisa sees the output each time.
2. Lock any send/publish step found.
3. Propose the weekly schedule (above) for Marisa's approval. Only then create scheduled runs.
