---
type: retrospective
sprint: Sprint 12
date: 2026-12-11
---

# Retrospective: Sprint 12

Run on Fri Dec 11, a day early, because Miguel loses the Dec 12-13 weekend to kart maintenance
and karting. It absorbs the weekly review for Dec 7-11.

## Outcome

26 of 26 cards closed: **17 Dev, 6 Design, 0 Bug and 3 Process**. Process was 12% of the sprint,
and all three were lane cards. The goal was met on Dec 7 (S12-T8), day 10. 20 cards were planned
on Nov 27 and 6 were added: S12-D2's cut (S12-T13, S12-T14, S12-T15), S12-D6, and Story J's two
cards, which filled the tail after every build card had closed. Nothing carries over. The delivery
record is [[2026-11 Sprint 12 - Renderer Groundwork]] § *Sprint review*.

- **Bugs:** none were carded, and no [[Known Issues]] entry opened or closed.
- **Showcase:** none owed, because E2 does not end here.

## What went well

- **Decide first held across the whole sprint.** Four Design cards (S12-D2, S12-D4, S12-D5 and
  S12-D6) closed before any build card needed them, so Sprint 13's lit frame starts with no
  design open.
- **The prep check found an ADR-level gap before any card hit it:** L2's old material files had
  no reader, which led to the ADR-016 clarification at this fit ([[2026-12-09 09-07 Auto Run]]).
- **`/card-review` caught real faults before the merge:** S12-T16's platform IDs, which would
  have failed every init, S12-T15's save that lost `[settings]`, and S12-T1's tests writing into
  the repository.
- **Windowed checks caught what green suites missed:** S12-T8's two shader faults and S12-T9's
  gizmo that never reacted. Miguel checked every UI change of the sprint in a window, the colour
  picker, clamping, the gizmo's rotate and scale, the shortcuts, the editor at 150% and the
  Renderer panel included (Dec 11); the Done entries had recorded only some of them.

## What wasted time

- **Every attended PR still has no description**, for the third sprint running. Each Done entry
  was rebuilt from the session, and S12-T13's decision list exists only in the design note.
- **S12-T17's UBSan leg failed 117 cases** because the apt cache restored a newer Mesa onto an
  older runner image. It was fixed by deleting the caches and then in #261.

## Process improvements

- **`/card-review` ends with a PR description draft:** the card ID, what changed and the
  decisions taken, ready to paste (Miguel, Dec 11).
- **`Startup.tescene` may ride along in any PR** (Miguel, Dec 11). It is the dev project's
  scene, saved on every editor run, so a review does not flag it.

## How AI helped

Miguel was sick for a few days, and Claude wrote most of that work at his request: the v1 gizmo
port (S12-T9), most of S12-T5, S12-T10's scaffold, tests and tooltips, and the moved code in
S12-T17. That kept the pace. The misses were the familiar ones. S12-T11's first pass read the
scale and dropped it. In S12-D6, Claude argued against Burley's diffuse and showed the checked
formulas only when Miguel asked. In S12-D3, it argued E2's length as over-scope and warned about
pace by counting cards; Miguel corrected both, as he has before.

## 🤖 Claude features

S12-T3 (#240), S12-T7 (#253) and S12-T13 (#243) shipped, and all three merged. S12-T3 listed 7
decisions and S12-T7 listed 9, with **0 reversed**. S12-T13's 6 decisions never reached its PR
(the PR body is empty), so they are recorded only in [[Resources - Design]]. No PR had a
review conversation, so "0 reversed" means nothing was reversed, not that each decision was
weighed. S12-T13 was built in an attended session, not by the lane. The lane stopped on no card.

## 🤖 Auto lane

19 reports for 20 weekday fires (`autoruns/2026-11-30` to `2026-12-11`). **The Dec 3 morning
fire left no report and no commit**, as the Nov 25 and Nov 27 mornings did last sprint. The
cause is still unknown.

- **Cards closed:** S12-T3, S12-P2, S12-P1 (report-only), S12-T12, S12-T7 and S12-P3
  (report-only).
- **PRs:** #240, #241, #245, #253 and five sweeps (#249, #250, #257, #261, #264), all merged.
  #242, a second PR from S12-P2's branch, was closed unmerged.
- **Papers:** none screened. *TO VALIDATE* was empty all sprint.
- **Idle fires:** eight fires had no card to take, because S12-T7 and S12-P3 waited on their gates.
  They ran sweeps and vault freshness checks instead.

| Sweep (source / tests, lines) | Previous sweep | Before | After |
|---|---|---|---|
| `core` #249 (Dec 2) | 9199 / 15626 (Nov 19) | 9578 / 16509 | 9573 / 16502 |
| `client` #250 (Dec 3) | 2667 / 2893 (Nov 20) | 4385 / 5426 | 4374 / 5426 |
| `app`, no PR (Dec 4) | 1184 / 2153 (Nov 24) | unchanged | unchanged |
| `apps` #257 (Dec 7) | 12336 / 15656 (Nov 25) | 14359 / 18933 | 14362 / 18902 |
| `base`, no PR (Dec 8) | 1588 / 1551 (Nov 26) | unchanged | unchanged |
| `platform`, no PR (Dec 9) | 2168 / 2450 (Nov 27) | 2168 / 2450 | 2168 / 2449 |
| `core` #261 (Dec 10) | 9573 / 16502 (Dec 2) | 9653 / 16919 | no net change |
| `client` #264 (Dec 11) | 4374 / 5426 (Dec 3) | 5022 / 6676 | 5022 / 6662 |

The sweeps removed about 65 lines net and filed leftovers for every module they touched.
`client`'s source nearly doubled since Nov 20 (2667 to 5022 lines), which is the renderer
groundwork, and `apps` grew by about 16%.

## The prep

S12-D3 ran on Tue Dec 8, a holiday, inside its window, and S12-D6 cut the lighting story the
same day. S12-P3 checked the cut on Wed Dec 9. Of the cut's 20 drafts, **6 survived unchanged**.
12 were amended at this fit, almost all from S12-P3's findings, and 2 moved to Sprint 14 (L8 and
the asset edit path design), at Miguel's call. L6 and L7 first moved too, then came back the same
day.

## Artifact drift

Checked against fetched `origin/master` at `14708d58`, the 8 engine commits since the stamp
`b932722` (#257 to #264). The lane's fires had already checked #257 to #263 against the notes
([[2026-12-08 09-07 Auto Run]], [[2026-12-10 09-07 Auto Run]], [[2026-12-11 09-09 Auto Run]]),
and #264 changes tests only. `tools/check-vault-citations.py` reports the same 125 breaks at
`6d9ef6d2` and `14708d58`, so nothing new broke. No build or test was run.

- **Hub drift:** none. [[Renderer - Design]], [[Window - Design]] and [[Editor - Design]] match
  the code, and ADR-028 never names the device class, so `IRenderDevice` does not drift from it.
- **Fixed at the fit:** ADR-016 §4 is amended with Miguel's clarification (migration happens
  only between releases), and [[Serialization - Design]]'s hub row and open question now match it.
- **Not checked:** the *as built* sections from #257 to #264 were not read line by line.
- **[[Backlog]]:** the checker finds no broken Backlog citation. The fired entries that cite
  files changed since the stamp are either pinned to a commit (`ci.yml:96-107` at `e59d77c`),
  refreshed by the lane on Dec 10-11, or pulled into Sprint 13. No new trigger fired. Ten entries
  were pulled into Sprint 13 and cut, and *Design the asset edit path* now names D13. Nothing was
  deleted as finished.
- **Lane fix not landed:** 42 `TE_CHECK` messages in `GlRenderDevice.cpp` still say
  `RenderDevice::`. The Dec 11 fire fixed them only in a cloud working tree.

## Sustainability

Miguel: **a good sprint, considering that he was sick for a few days.** While he was sick, Claude
wrote most of the work, much of it ported from v1. Work ran on nearly every day, with no rest
day on Dec 5-6. Sprint 13's first weekend is off for karting, and the sprint is planned at normal
size, at Miguel's call: what does not finish moves to Sprint 14.

## Carry-over to next sprint

- None. Every card merged, and no card was dropped.
