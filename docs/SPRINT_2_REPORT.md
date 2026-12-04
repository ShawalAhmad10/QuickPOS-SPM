# Sprint 2 report — QuickPOS

**Dates:** 30 November–6 December 2026
**Status at evidence cutoff (4 Dec 2026): ACTIVE — do not close before 6 Dec 2026, 18:00 PKT**
**Goal:** complete required sections/validation and prove quality through automated tests, CI and evidence-backed review.

Sprint 2 started on 30 November 2026 at 09:40 PKT and is scheduled through 6 December 2026 at 18:00 PKT. QPOS-19, QPOS-23 and QPOS-24 were accepted and moved to Done on 4 December after ordered merges and passing main CI. Sprint 2 remains active.

## Verification-ready stories

| Issue | Current state | Existing evidence | Sprint 2 verification action |
|---|---|---|---|
| QPOS-14 Plans can be compared | Done | `03-pricing-1280.png`, `03b-pricing-375.png`; CTA audit | Acceptance reverified 3 Dec |
| QPOS-15 Contact form is accessible | Done | `04-contact-1280.png`; labels, keyboard and focus QA | Acceptance reverified 3 Dec |
| QPOS-16 Invalid contact input is rejected | Done | `05-validation-errors-1280.png`; HTTP 422 checks; automated cases | Acceptance reverified 3 Dec |
| QPOS-17 Valid input receives honest confirmation | Done | `06-thank-you-1280.png`; HTTP 303/200 flow | Acceptance reverified 3 Dec |
| QPOS-18 Footer navigation is meaningful | Done | full-page captures; link audit with no `href="#"` | Acceptance reverified 3 Dec |
| QPOS-19 Validation has executable tests | Done | Merged PR #3; 13-case runner; failed-to-fixed CI | Accepted 4 Dec; 13/13 verified on main CI |
| QPOS-20 GitHub Actions runs quality checks | Done | workflow and passing remote runs | Reconfirm final main CI after authorized merges |
| QPOS-21 Page is responsive and reliable | Done | 320/375/768/1280/1440 QA and screenshots | Reconfirm required 375/768/1280 views |
| QPOS-22 Evaluator documentation is accurate | In Progress | requirements matrix, audits and report sources | Complete with PR #1 and final artifacts |

## Verification-ready supporting tasks

| Issue | Current state | Remaining factual action |
|---|---|---|
| QPOS-25 Capture responsive evidence | Done | Preserve existing genuine captures |
| QPOS-26 Prepare final evidence report | In Progress | Generate and visually verify after PR #1 merge |
| QPOS-27 Prepare source submission package | In Progress | Build and verify from final main |

## DRAFT — Sprint 2 closure report

Current draft baseline: 14 committed items, 8 Done and 6 In Progress. At or after 6 December 18:00 PKT, re-read Jira, record the actual completed and incomplete counts, identify every carried item, close sprint 70, and record the genuine sprint report URL. Do not treat this draft as closure evidence.

## December 6 finalization procedure

1. At or after 18:00 PKT, read and record the actual Sprint 2 item counts and incomplete keys.
2. Close Sprint 2 in Jira, then capture the genuine closed-sprint/report view if Jira exposes it.
3. Replace this draft's baseline and retrospective prompts with the actual closure metrics and outcomes.
4. Regenerate the evidence report as FINAL, verify every page, and verify the source ZIP still matches the approved repository state.
5. Confirm `output/submission/` contains only the required PDF and ZIP, upload both to LMS, and retain the receipt.

## DRAFT — Sprint 2 retrospective

- What went well so far: QPOS-14 through QPOS-18 and the related QPOS-4 through QPOS-6 Epics were completed from existing acceptance evidence without redesigning the site.
- Current challenge: Owner Self-Reviews are not independent approvals; Sprint 2 cannot be closed before its scheduled end.
- Proposed improvement for future work: secure the permitted review arrangement before integration-dependent stories enter a sprint.
- Final retrospective status: DRAFT until sprint 70 is actually closed.
