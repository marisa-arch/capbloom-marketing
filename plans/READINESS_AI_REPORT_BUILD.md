# Build plan: Readiness Score quiz -> personal AI report
Decided by Marisa Dec 9, 2026: keep the quiz, return a personal AI-written report. Status: PLAN, awaiting her go. Nothing built.

## What's there now (read Dec 9)
- The quiz lives outside GHL and posts to GHL by inbound webhook. Workflow: "(LEAD MAGNET) Capital Raise Readiness Score" (published).
- It already saves: score, grade, grade label, answers summary, weakest category, weakest verdict.
- It sends one results email, then waits 5 days, then **nothing**. Dead end. No call invite.

## The change (all native GHL, one workflow)
Copy the workflow first, build on the copy, test, then swap. The live one is not touched until you approve.

1. **After "Create Contact", add action: GPT Powered by OpenAI** (Workflows > + > AI actions). Prompt below. Model: the default.
2. **Add action: Update Contact Field** to save the AI response into a new contact field `AI Readiness Report` (multi-line text). Create the field first in Settings > Custom Fields.
3. **Replace the results email body** with: greeting, score + grade, then `{{contact.ai_readiness_report}}`, then one call to action: "Want to talk through your weakest area? Book 20 minutes: [demo link]".
4. **After the 5-day wait, add a second email**: short, from Marisa, one question about their weakest category. Stop on reply ON.
5. **Internal notification** to Marisa when grade is in the top band (hot lead).

## The AI prompt (paste into the GPT action)
```
You are writing a short, private readiness report for an experienced real estate capital raiser. They are not a beginner. Write peer to peer, plain English, no hype.

Their quiz results:
Score: {{contact.score}}  Grade: {{contact.grade}} ({{contact.grade_label}})
Answers: {{contact.answers_summary}}
Weakest area: {{contact.weakest_category}}. Verdict: {{contact.weakest_verdict}}

Write 3 short sections, under 220 words total:
1. "What your answers say" - 2 or 3 sentences on where their raise process is strong and where it leaks, based only on their answers.
2. "Your biggest gap" - explain the weakest area in terms of business consequence (missed investors, follow-up that depends on memory, warm people going cold).
3. "What we'd fix first" - 2 or 3 concrete, practical steps they could take this month. Focus on who already in their database deserves attention and what should happen next.

Rules: Do not promise returns, fundraising amounts, or results. Do not invent statistics, clients or testimonials. Do not mention CapBloom pricing. No bullet lists longer than 3 items. No exclamation points.
```

## Test before swap
Send 3 test submissions (strong, middle, weak answers) using an internal test contact. Marisa reads the 3 reports. Swap only on her OK.

## Open items
- Confirm where the quiz form itself lives (website / app) so the link in posts is right.
- Field keys above are guesses at the merge tags: confirm in Settings > Custom Fields before pasting.
- GPT action uses GHL AI credits (small cost per run). Needs Marisa's OK as a spend.
