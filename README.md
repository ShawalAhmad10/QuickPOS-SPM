# QuickPOS — POS SaaS Landing Page

**CS4002 Fundamentals of Software Project Management | FAST-NUCES Faisalabad Campus | BCS-9C | Fall 2026**

> **Verified 4 December 2026:** the accepted PHP website is published; PRs #2, #3 and #4 are merged; main CI run `47328959331` passed; and QPOS-19, QPOS-23 and QPOS-24 are Done after acceptance. Sprint 1 is closed and Sprint 2 remains active through 6 December at 18:00 PKT. PR #1 contains the final documentation reconciliation.

The final documentation reconciliation is on `feature/project-documentation`; see `INTEGRATION_CANDIDATE.md`.

QuickPOS is a responsive PHP marketing site for a fictional point-of-sale SaaS product. It is not a working POS backend. The project demonstrates the six required page sections, server-side contact validation, automated tests, GitHub Actions, Jira Scrum activity and evidence-backed engineering workflow.

## Team and governance

- Student/project owner: **Shawal Ahmad (22F-3303)**.
- Project format: **Individual project** (student-reported; documentary exception proof is not included in this repository).
- Submitted to: **Miss Maham Saleem**.
- Primary GitHub account: `ShawalAhmad10`.
- `ShawalAhmad97` is controlled by the same person and is not a second student or independent reviewer.
- Repository: https://github.com/ShawalAhmad10/QuickPOS-SPM
- Jira project: https://shawalahmad97.atlassian.net/jira/software/projects/QPOS
- Reviews are labeled **Owner Self-Review** and were submitted by `ShawalAhmad10`; they are not presented as independent approvals.

## Scope

Navigation/Header, Hero, Features, Pricing, Contact and Footer; PHP POST validation for Name/Email/Message; responsive layouts at 375px, 768px and 1280px. No database, payments, registration, authentication, real email or paid features.

## Run and verify locally

```powershell
php -S localhost:8000 -t public
php tests/run.php
$files = git ls-files '*.php'
foreach ($file in $files) { php -l $file }
```

The hardened test runner treats PHP warnings/notices as failures and includes exact maximum-length boundaries. The application uses output encoding, input normalization, baseline security headers and short-lived hardened session cookies for the one-time confirmation page.

## Continuous integration and pull requests

`.github/workflows/ci.yml` runs on `main`, `feature/**`, `bugfix/**` and pull requests to `main`. It uses Ubuntu and PHP 8.3, discovers every tracked PHP file, fails on lint errors and runs the 13-case validation suite.

- Current main run: https://github.com/ShawalAhmad10/QuickPOS-SPM/actions/runs/47328959331
- Controlled failed run: https://github.com/ShawalAhmad10/QuickPOS-SPM/actions/runs/45110283311
- Corrected passing run: https://github.com/ShawalAhmad10/QuickPOS-SPM/actions/runs/45110435088
- Latest PR #1 push/PR runs: https://github.com/ShawalAhmad10/QuickPOS-SPM/actions/runs/46239056507 and https://github.com/ShawalAhmad10/QuickPOS-SPM/actions/runs/46239062349
- PR #1: https://github.com/ShawalAhmad10/QuickPOS-SPM/pull/1
- PR #2 (QPOS-23): https://github.com/ShawalAhmad10/QuickPOS-SPM/pull/2
- PR #3 (QPOS-19): https://github.com/ShawalAhmad10/QuickPOS-SPM/pull/3
- PR #4 (QPOS-24): https://github.com/ShawalAhmad10/QuickPOS-SPM/pull/4

Owner Self-Reviews record the actual technical findings under `ShawalAhmad10` and explicitly are not independent approvals. PRs #2, #3 and #4 were merged in the required order; PR #1 is the final documentation PR.

## Project documents

- `docs/AGENT_HANDOFF.md` — chronological verified execution record.
- `docs/REQUIREMENTS_MATRIX.md` — official Task 1–16 traceability.
- `docs/FINAL_TECHNICAL_AUDIT.md` — current engineering audit and gap list.
- `docs/TEST_PLAN.md` and `docs/EVIDENCE_CHECKLIST.md` — QA and evidence controls.
- `docs/SPRINT_PLAN.md`, `docs/SPRINT_1_REPORT.md`, `docs/SPRINT_2_REPORT.md` — truthful Scrum plan/status.
- `docs/EVIDENCE_REPORT_DRAFT.md` and `output/submission/QuickPOS_Evidence_Report.pdf` — evidence-report source/output.

## Academic integrity

Both GitHub accounts belong to Shawal Ahmad (22F-3303); neither is presented as a second student or independent reviewer. Sprint 1 closure and the recorded merges are verified; Sprint 2 closure and the LMS receipt remain future evidence.

**Deadline:** 10 December 2026, 11:59 PM PKT. **Authoritative brief:** `docs/reference/CS4002_QuickPOS_Semester_Project_BCS9C_Fall2026.pdf`.
