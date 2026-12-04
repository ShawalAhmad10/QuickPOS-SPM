# QuickPOS final technical audit

**Audit date:** 4 December 2026
**Student:** Shawal Ahmad (22F-3303), BCS-9C
**Project format:** Individual project (student-reported; documentary exception proof not included)
**Repository:** https://github.com/ShawalAhmad10/QuickPOS-SPM
**Jira:** https://shawalahmad97.atlassian.net/jira/software/projects/QPOS
**Candidate branch:** `feature/project-documentation`
**Integrated main through PR #4:** `ee6adb54483d7d58dfc73b6b713c08a7589877e2`

## Executive result

- Accepted website behavior and appearance are preserved.
- Candidate verification: 17/17 tracked PHP files lint and 13/13 validation tests pass.
- Jira QPOS contains 33 issues: 7 Epics, 15 Stories, 5 Tasks, 5 Subtasks and 1 genuine Bug.
- QPOS-19, QPOS-23 and QPOS-24 are Done after acceptance. Sprint 1 is closed and Sprint 2 remains active through 6 December at 18:00 PKT.
- PRs #2, #3 and #4 are merged in order. PR #1 is the final documentation reconciliation.
- Owner Self-Reviews are recorded under `ShawalAhmad10`; they are not independent approvals.
- Controlled CI evidence is authentic: failed run 45110283311 followed by passing run 45110435088.

## Official Tasks 1-16

| Task | Classification | Verified evidence | Exact outstanding action |
|---|---|---|---|
| 1. UI and responsive design | PASS | Desktop/mobile assets and multi-width QA | Final evaluator judgment |
| 2. Six required sections | PASS | Header, Hero, Features, Pricing, Contact, Footer; links checked | Live demonstration |
| 3. PHP validation | PASS | HTTP 422/303 flows and 13 automated cases | Live demonstration |
| 4. Jira setup/backlog | PASS | QPOS has 33 correctly typed issues; genuine backlog, Epic, Story and active-board captures retained | Closed-sprint/report views remain unavailable in the current Jira UI |
| 5. Two sprints | PARTIAL | Sprint 1 closed; Sprint 2 active with correct dates/goals | Close Sprint 2 only after 6 Dec 18:00 PKT and retain its summary |
| 6. Bugs/progress/retrospectives | PARTIAL | 26 Done, 7 In Progress, 0 To Do; genuine Bug QPOS-33 Done; Sprint 2 closure/retro drafted | Finalize the Sprint 2 report and retrospective after actual closure |
| 7. Repository/README/integration | PASS | Public repo, README and QPOS-23 development linkage | Preserve after final integration |
| 8. Jira-keyed branches/commits | PASS | QPOS-19, QPOS-23 and QPOS-24 merged evidence | Preserve links in final report |
| 9. PRs/reviews | PARTIAL | Four genuine PRs and Owner Self-Reviews; #2/#3/#4 merged | Merge #1; academic independence risk remains |
| 10. Participation | PARTIAL | Same-student dual-account disclosure; solo approval reported | Retain documentary approval/review arrangement if available |
| 11. CI workflow | PASS | Required triggers, Ubuntu/PHP setup; main run 47328959331 | Verify final main after PR #1 |
| 12. PHP lint | PASS | 17/17 tracked PHP files on main | Preserve |
| 13. Automated tests | PASS | 13/13 cases on main; failures propagate | Preserve |
| 14. Failed-to-fixed CI | PASS | Runs 45110283311/45110435088 and genuine Actions captures | Preserve in final report |
| 15. Submission package/report | PARTIAL | PRE-FINAL PDF and clean tested source ZIP generated under `output/submission/` | Rebuild after authorized merges/Sprint 2 closure and submit through LMS |
| 16. Live viva | NOT VERIFIED | Preparation notes exist | Attend and complete live evaluation |

## Integration readiness

PRs #2, #3 and #4 merged cleanly in order. Handoff records remain chronological and both TEST_PLAN improvements are preserved. PR #1 contains the final evidence reconciliation.

Executed merge order: **#2 -> #3 -> #4**; PR #1 remains last.

## Remaining blockers and evidence gaps

1. Merge PR #1 and verify final main CI.
2. Owner Self-Reviews do not satisfy an independent-review requirement unless the instructor accepts the solo-project alternative.
3. Sprint 1 closed-sprint/report and Sprint 2 burndown captures only if Jira exposes them after closure.
4. Real Sprint 2 closure report and retrospective after 6 December 18:00 PKT.
5. Documentary solo-project approval if available.
6. LMS submission receipt and live viva.

This audit is an evidence snapshot, not a grade and not a claim that future events have occurred.
