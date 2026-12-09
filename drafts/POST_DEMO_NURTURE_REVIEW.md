# Post-Demo Nurture Sequence: review and proposed fix
Task cb-task-02. Reviewed Dec 9, 2026 (read-only). GHL workflow ad9b362a (status: Draft). Nothing changed in GHL.

## Verdict: do not publish as is
It reads like a generic software "product update" for existing customers. It is not a post-demo follow-up, and it contains claims we can't prove.

## Problems found
| # | Problem | Why it matters | Severity |
|---|---|---|---|
| 1 | Email 2 says a client saw "a 20% boost". Email 3 says productivity "jumped by over 30%" | No source. Breaks the "never fabricate results" rule and the Brain's TRUST belief | Critical |
| 2 | Talks about "analytics dashboard", "market trends", "advanced filters" | Not how CapBloom is positioned. Sounds like a SaaS tool, not the infrastructure behind AI-powered growth | Critical |
| 3 | Written to existing customers ("CapBloom family", "your experience") | People who just had a demo are not customers yet | Important |
| 4 | No next step in any email | Brain: "Communication should create movement." Nothing asks them to book, reply or decide | Important |
| 5 | Stop on response is OFF, no exit if they book or buy | A prospect who replies or signs still gets "updates" | Important |
| 6 | Trigger is "opportunity status changed" with no clear filter shown | Could fire on the wrong status changes | Important |
| 7 | Subjects "CapBloom Update 2/3", mixed sign-offs, blank sender, stray hidden characters in Email 1 | Looks unfinished and generic | Minor |

## Proposed fix (structure)
- **Trigger:** demo appointment marked showed, or opportunity moved to "07.Not Ready". Confirm which with Marisa.
- **Settings:** stop on response ON. Exit if a new demo/call is booked or opportunity is Won.
- **From:** Marisa. Plain-text style.
- **Length:** 4 emails over about 14 days. Each has one clear next step.
- **Content rule:** no stats, results or testimonials unless Marisa supplies a real, approved one.

## Draft emails (DRAFT, needs Marisa's approval before anything goes into GHL)

**Email 1 (day 0, a few hours after the demo)**
Subject: What happens next
Hi {{contact.first_name}},
Thanks for walking through your raise with me today.
The short version of what we talked about: [[one-line recap Marisa fills in, or pulled from demo notes]].
If it would help, reply with the one thing that's slowing your follow-up down most right now. I'll tell you honestly whether we're the right fit for it.
Marisa

**Email 2 (day 3)**
Subject: The investors already in your CRM
Hi {{contact.first_name}},
Most raisers we talk to don't need more leads first. They need to know who already in their database deserves a call this week.
That's the question our systems are built around: who needs attention, what to say, and what should happen next, without it depending on someone's memory.
Want me to show you what that looks like on a sample of your own list? Grab 20 minutes here: [[demo link]]
Marisa

**Email 3 (day 7)**
Subject: Not ready yet is fine
Hi {{contact.first_name}},
A lot of people leave a demo thinking "good idea, wrong month." That's fair.
If timing is the issue, reply "later" and tell me roughly when. I'll check back then and won't fill your inbox before that.
Marisa

**Email 4 (day 14)**
Subject: Should I close your file?
Hi {{contact.first_name}},
I haven't heard back, so I'll assume now isn't the time. No problem.
If anything changes with your next raise, just reply to this email and it comes straight to me.
Marisa

## Open questions for Marisa (flagged, not guessed)
1. Which trigger: "showed" on the demo calendar, or moved to "07.Not Ready"? (Recommend: Not Ready, since that's where 4 of 6 demos stall.)
2. Do we have a real, approved client result to use? If not, emails stay proof-free.
3. Should Investor Intelligence be mentioned by name? The Brain says the tool is live in the demo account but client results are not proven. Draft mentions the idea, not results.
4. Does this replace A.07 Not Ready, or run alongside it? Running both would double-email people. (Recommend: replace, after review in task 03.)
