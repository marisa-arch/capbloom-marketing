# Emergency stop (works without Claude)

Status: DESIGN. Each step needs a Tier B test on internal test contacts before it counts as verified.

## How Marisa stops everything inside GHL
1. **Tag stop (seconds):** in Contacts, open the smart list "CMO – Enrolled", select all, add tag `marketing-paused`.
   - A native workflow "CMO – Emergency Stop" (trigger: tag `marketing-paused` added) uses "Remove from all workflows" except itself, and adds a note.
   - Every CMO workflow starts with an If/Else: has `marketing-paused` → end.
2. **Scheduled content:** Social Planner → filter by the CMO label → pause or delete scheduled posts. Email Marketing → scheduled campaigns → pause or cancel. (Tags don't stop these, so it's a separate step.)
3. **Workflows (belt and braces):** set every workflow in folder "CMO" to Draft.
4. Optional: write "PAUSE" in the Claude project, which stops new Tier B/C actions from the Claude side.

## Effects
| Item | Effect |
|---|---|
| New executions | Blocked by the If/Else check and the Draft status |
| Contacts already in workflows | Removed by the stop workflow. Mid-wait steps don't fire |
| Scheduled social posts and email broadcasts | Only stopped by step 2 |
| Agent Studio / Conversation AI replies | Turn off the agent in its settings (to verify) |
| Restart | Remove the tag, set workflows back to Published. Contacts do **not** re-enter on their own. The CMO proposes a re-enrollment list for Marisa's approval |

## To verify (week 1, read-only first)
- "Remove from all workflows" action and tag-added trigger exist in this location (step types list).
- Test on 2 internal test contacts after Tier B approval.
