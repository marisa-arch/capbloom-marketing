# Scheduled CMO: verified vs proposed

| Capability | Status | Evidence |
|---|---|---|
| Cloud run reads project memory and project files | Verified Dec 9 | This thread read memory and wrote /mnt/project-files |
| Cloud run reaches Notion, Drive, GHL connectors and CapBloom skills | Verified Dec 9 (this thread) | Notion page fetched; GHL location read; skills listed |
| Scheduled cloud runs can be created | Available, not tested | Scheduler tool exists in this environment |
| A scheduled run sees the same connectors, skills and memory | Proposed: needs a test | One approved test run |
| Inspect backlog in GHL Projects | Proposed: tools exist, not run | Space not created yet |
| Start and coordinate worker threads from a scheduled run | Proposed: to test | |
| Pick up finished deliverables and resume across runs | Proposed: via repo + task comments + memory | To test |
| Unattended GHL writes (Tier C) | **Likely blocked** | GHL write tools flag "requires approval", so an unattended run may stop at an approval prompt. Test one harmless write in a scheduled run |

Test plan (needs approval): one scheduled run, 15 minutes after approval, that reads memory, lists the backlog, writes a status note to the repo and posts a summary. No GHL writes.
