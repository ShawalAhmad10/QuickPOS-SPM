# QuickPOS evidence report — current draft

**Evidence cutoff:** 4 December 2026
**Document status:** PRE-FINAL — Sprint 2 remains active until 6 December 2026, 18:00 PKT
**Repository:** https://github.com/ShawalAhmad10/QuickPOS-SPM
**Jira:** https://shawalahmad97.atlassian.net/jira/software/projects/QPOS
**Student:** Shawal Ahmad — 22F-3303 — BCS-9C
**Project format:** Individual project (student-reported; documentary exception proof not included)
**Submitted to:** Miss Maham Saleem

## Contributor and review disclosure

`ShawalAhmad10` is the primary account. `ShawalAhmad97` is controlled by the same person and is not a second student or independent reviewer. Reviews are accurately labeled Owner Self-Review and do not claim independent approval.

# Part A — Website development

## Task 1 — Product design and responsive UI — PASS locally

The accepted custom QuickPOS PHP landing page was verified at 375px, 768px and 1280px, with additional 320px and 1440px checks. Evidence is under `docs/evidence/website/`.

## Task 2 — Six required sections — PASS locally

Header/navigation, Hero, Features, Pricing, Contact and Footer are present. Internal links and CTA destinations were checked without changing the accepted appearance.

## Task 3 — PHP validation — PASS locally

The contact form validates required Name/Email/Message fields and email format on the server. Real error and success flows, normalization and output encoding were checked. The automated suite passes 13/13.

# Part B — Jira Scrum

## Task 4 — Jira backlog — VERIFIED setup

QPOS is a real Scrum project with 33 issues (QPOS-1–QPOS-33): 7 Epics, 15 Stories, 5 Tasks, 5 Subtasks and 1 Bug. Six genuine UI captures were made on 3 December in a new visible Microsoft Edge profile outside the repository: backlog, QPOS-1, QPOS-8, QPOS-16, the active Sprint 2 board and QPOS-23's GitHub Development panel. No personal Chrome session, desktop control, password, OTP, cookie export or simulated Jira UI was used.

QPOS-19, QPOS-23 and QPOS-24 were accepted and moved to Done on 4 December after their PRs merged and main CI passed. The remaining work is the final documentation/report/package set; Sprint 2 remains active.

## Task 5 — Two sprints — IN PROGRESS

Sprint 1 closed on 29 November 2026 at 18:33 PKT with 6 Done and 3 carried items. Sprint 2 is active for 30 November–6 December 2026 with 8 Done and 6 In Progress. Its closure report and retrospective are clearly labeled drafts.

## Task 6 — Bugs, reports and retrospectives — PARTIAL

Only genuine issue activity is recorded. Sprint 1's result and retrospective are recorded from the closed sprint. Sprint 2's outcome and retrospective remain drafts until its real closure.

# Part C — GitHub collaboration and Jira integration

## Task 7 — Repository and integration — VERIFIED

The public repository is live. Jira QPOS-23’s Development field exposes one open GitHub pull request, establishing actual integration.

## Task 8 — Jira-keyed branches and commits — VERIFIED

PR #2 uses QPOS-23, PR #3 uses QPOS-19 and PR #4 uses QPOS-24. The original completed source was retained as one truthful baseline instead of fabricated historical commits.

## Task 9 — PRs and reviews — BLOCKED

PRs #1–#4 are genuine. PRs #2, #3 and #4 were merged in the required order after Owner Self-Reviews by `ShawalAhmad10`; those reviews are same-owner technical records, not independent approvals. PR #1 is the final documentation reconciliation.

## Task 10 — Participation — PARTIAL

Solo-project approval is reported by the student. Documentary approval and the qualifying PR-review arrangement are not included.

# Part D — Tests and CI

## Task 11 — Workflow — PASS

GitHub Actions runs on main, feature/bugfix pushes and pull requests to main using Ubuntu and PHP 8.3. Ordered integration through PR #4 passed on main: https://github.com/ShawalAhmad10/QuickPOS-SPM/actions/runs/47328959331. PR #1's live checks are linked for the final reconciliation.

## Task 12 — PHP lint — PASS

PR #4 discovers every tracked `*.php` path and passes 17/17 files.

## Task 13 — PHP validation tests — PASS

The dependency-free runner passes 13/13, treats warnings/notices as failures and proves exact maximum-length fixtures.

## Task 14 — Failed→fixed CI — VERIFIED

The explicitly labeled controlled exercise failed truthfully at https://github.com/ShawalAhmad10/QuickPOS-SPM/actions/runs/45110283311 (13/14, nonzero). Corrective commit removed only the sentinel and https://github.com/ShawalAhmad10/QuickPOS-SPM/actions/runs/45110435088 passed. Genuine Actions captures for the failure, correction and current PR #1 passing run 45160271783 are under `docs/evidence/github/`. Main stayed green.

# Part E — Submission and viva

## Task 15 — ZIP and report — PARTIAL

The local integration-candidate ZIP, this Task 1–16 report and the rendered PDF use the confirmed academic identity. Final merge/sprint proof and the LMS receipt are still absent.

## Task 16 — Live viva — PARTIAL

Demonstration notes exist; the live evaluation has not occurred.

# Remaining blockers

1. Merge PR #1 and verify its final main CI.
2. Keep Sprint 2 active until 6 December at 18:00 PKT, then record its actual closure and retrospective.
3. Retain documentary individual-project approval if required by the evaluator.
4. Submit the verified PDF and ZIP and retain the LMS receipt; complete the live viva.
