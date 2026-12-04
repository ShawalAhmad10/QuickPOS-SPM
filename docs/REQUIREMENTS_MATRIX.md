# Complete grading traceability matrix

**Authoritative source:** `docs/reference/CS4002_QuickPOS_Semester_Project_BCS9C_Fall2026.pdf`
**Evidence cutoff:** 4 December 2026. A passing engineering check does not imply a grade or completion of future Scrum events.

| Task | Marks | Verified evidence | Current status / gap |
|---|---:|---|---|
| 1. UI and responsive design | 23 | Desktop/mobile screenshots; QA at 375/768/1280 and additional widths | **PASS locally**; evaluator judgment remains |
| 2. Six required sections | 7 | Header, Hero, Features, Pricing, Contact, Footer; internal links checked | **PASS locally**; live demonstration remains |
| 3. PHP contact validation | 10 | Real POST flows, 303/422 behavior, `tests/run.php` | **PASS locally**; live demonstration remains |
| 4. Jira setup and backlog | 7 | QPOS Scrum project; 33 issues QPOS-1–QPOS-33; genuine backlog/Epic/Story captures | **VERIFIED** |
| 5. Exactly two sprints | 7 | Sprint 1 closed 29 Nov with 6 Done and 3 carried; Sprint 2 active 30 Nov–6 Dec with 8 Done and 6 In Progress | **IN PROGRESS**; Sprint 2 must remain active until 6 Dec 18:00 PKT |
| 6. Bugs, reports, retrospectives | 6 | Genuine Bug QPOS-33 Done; Sprint 1 outcome recorded; Sprint 2 closure report/retro drafted | **PARTIAL**; finalize Sprint 2 report and retrospective only after actual closure |
| 7. Repository and Jira integration | 5 | Public repo; QPOS-23 development activity and merged PR #2 | **VERIFIED** |
| 8. Jira-keyed branches and commits | 5 | QPOS-23, QPOS-19 and QPOS-24 branches/commits/PRs | **VERIFIED development evidence** |
| 9. Four PRs and reviews | 7 | Four genuine PRs; Owner Self-Reviews; #2/#3/#4 merged in order | **PARTIAL**; PR #1 remains and reviews are not independent approvals |
| 10. Balanced participation | 3 | Honest single-person disclosure; individual project reported by Shawal Ahmad (22F-3303) | **PARTIAL**; documentary exception approval and qualifying review arrangement are not included |
| 11. CI workflow and triggers | 4 | `.github/workflows/ci.yml`; main run 47328959331 | **PASS** |
| 12. PHP syntax checks | 3 | Repository-wide discovery; 17/17 tracked PHP files pass on main | **PASS** |
| 13. Automated PHP tests | 5 | 13/13 tests on main; warnings/notices fail; exact 254-character email boundary | **PASS** |
| 14. Failed→fixed CI | 3 | Failed run 45110283311; corrective run 45110435088; genuine UI captures; main stayed green | **VERIFIED controlled exercise** |
| 15. ZIP and evidence report | 2 | Shawal Ahmad, 22F-3303, BCS-9C; PRE-FINAL PDF and clean tested source ZIP | **PARTIAL**; final merges, Sprint 2 closure and LMS submission remain |
| 16. Live viva | 3 | Preparation notes and demonstration sequence | **PARTIAL**; actual live evaluation remains |

## Mandatory authorization

The student reports that solo-project approval has been received; this repository does not contain documentary proof. `ShawalAhmad97` is the same human as `ShawalAhmad10`. Owner Self-Reviews are recorded accurately and must not be presented as independent review evidence.

## Evidence discipline

- Mark code stories Done only after acceptance criteria are met and the work is integrated.
- Preserve real failed and corrected runs; never manufacture contributors, reviews, dates or screenshots.
- Refresh this matrix after each authorized merge and after each sprint closes.
