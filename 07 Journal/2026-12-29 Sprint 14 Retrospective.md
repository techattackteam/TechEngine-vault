---
type: retrospective
sprint: Sprint 14
date: 2026-12-29
---

# Retrospective: Sprint 14

Run on Tue Dec 29, three days before the sprint's planned end (Dec 19 to Jan 1), because every card
had closed (Miguel, Dec 28). [[2026-12-28 Weekly Review]] ran the evening before and covers Dec 19 to
28, so this note adds only what the sprint as a whole shows. The delivery record is
[[2026-12 Sprint 14 - Camera Paths and E2 Gates]] § *Sprint review*.

## Outcome

- **The goal was met on Dec 24, day 6,** and all six *Definition of Done* lines are ticked.
- **30 cards closed: 25 Dev, 4 Design, 0 Bug and 1 Process.** 13 were planned on Dec 18 and 17 joined
  mid-sprint: seven cut by S14-D1 and S14-D2, which the plan expected, Story F's six, and S14-T17,
  T23, T24 and T25.
- **Nothing was carried or dropped.** [[Known Issues]] D13 and D18 were fixed, and D12 was deleted by
  the three-sprint rule.
- **Showcase:** none owed. E2 did not end here, and it ends on an internal demo ([[Channel]]).

## What went well

- **Design cards paid for themselves inside the sprint.** S14-D1, D2 and D4 cut 12 build cards, and
  all 12 merged by Dec 24.
- **Reviews and tests caught real defects before the merge:** seven in S14-T12, five in S14-T13,
  and the no-upload path in S14-T13 that never ran and looked correct on screen.
- **The split between the prep, its check and the fit worked on one day.** The prep closed at 12:46, the
  14:09 fire checked it, and this session used both.

## What wasted time

- **Captures are still owed.** S14-T15 and S14-T23 merged without theirs, although Sprint 13's retro had
  proposed the rule that would have stopped them. That rule was never accepted or refused.
- **"Shows itself" is mostly unrecorded.** At least eight cards (S14-T6, T7, T17, T19 to T22 and T24)
  closed with no record that the feature was seen in a window.
- **CI found what a local run or a review had missed** on S14-T12, T15, T17 and T20, and twice more
  through the diff coverage gate (S14-T4, T19).
- **Thin PR records.** 12 of the 25 card PRs have no card ID in their squash title, and the Done entries
  had to be rebuilt from the session and the diff.

## Process improvements

*Proposed; Miguel decides.*

- **Accept or refuse Sprint 13's capture rule:** a render card's capture is taken before its PR merges,
  or `/card-start` drops the clause out loud. S15-T5 pays the debt this time.
- **`/card-close` asks one question:** was the feature seen in a window? The answer goes in the Done entry.

## How AI helped

- Claude wrote much or all of the code on several of Miguel's own cards, at his request: S14-T4, T8,
  T21 and T22 say so. That kept the pace while he was away from his machine. **It is worth watching,**
  because 🟢 and 🟠 cards exist so that Miguel owns the engine's logic (`CLAUDE.md` § *Division of
  labor*). E2b's clusters are a good place to go back to writing them himself.
- The misses: S14-D1 and D2 first compared against Unity and Unreal from memory and were wrong; the
  S14-T12 tests were called green before CI failed two of them; and Claude's own builds overwrote
  Miguel's `CMakeCache.txt` twice (S14-T17, T19).

## 🤖 Claude features

S14-T1 (#284) and S14-T9 (#294) shipped. They listed **15 decisions** (10 and 5), and **none was
reversed**. Neither PR has a review conversation, so this means they merged as listed. No card stopped.

## 🤖 Auto lane

15 fires, from the afternoon of Dec 18, which opened S14-T1, to Dec 29 (`autoruns/2026-12-18` to
`2026-12-29`). None stopped.

- **Cards:** S14-T1, T5, T6, T7, T9 and P1. **PRs:** #284, #294, #295, #301, #302, #311 and #312, all
  merged. Miguel replaced S14-T5's three easing curves with adjustable ramps before its merge.
- **Papers:** none screened, because *TO VALIDATE* was empty.
- **The finding: 9 of the 15 fires had no card.** From Dec 23 the lane had nothing to build. Four of them
  swept code and five checked the vault's freshness. Sprint 15 gives the lane five PR cards.

| Sweep (source / tests, lines) | Previous sweep | Before | After |
|---|---|---|---|
| `base`, no PR (Dec 23) | 1588 / 1551 (Dec 8) | unchanged | unchanged |
| `platform`, no PR (Dec 24) | 2168 / 2449 (Dec 9) | 2176 / 2468 | unchanged |
| `core` #311 (Dec 25) | 9653 / 16919 (Dec 10) | 10941 / 20134 | 10918 / 20000 |
| `client` #312 (Dec 28) | 5022 / 6662 (Dec 11) | 7708 / 12374 | 7667 / 11855 |

The two PRs removed 64 source lines and 653 test lines. `client`'s source still grew by about half in
17 days, from the lit frame, the sky and MSAA. The sweeps updated one leftovers entry per module in [[Backlog]].

## The prep

S14-D3 ran on Tue Dec 29, its planned slot, and S14-P1 checked it the same afternoon. Of its nine drafts,
**two reached the plan unchanged** (TAA's design and E2's demo). The check's findings changed the rest:
one draft was split in two, one moved earlier in the order, and five got clearer done-conditions. No new
decision was missing for E2, so the boundary did not have to design.

## Artifact drift

The weekly review checked the 29 commits up to `9cf35784` on Dec 28. This session checked the one after it,
#313 (`8c45677e`), against fetched `origin/master`. No build or test was run.

- **#313:** [[Renderer - Design]] and [[Editor - Design]] describe it correctly. Six line citations had
  moved, one in [[Renderer - Design]] and five in the [[Backlog]], and are corrected.
- **Hub drift:** none in the rows added since Dec 28. One tension is known and has an owner: ADR-028 §5
  still puts the depth pre-pass and the light clusters in E2's frame, while E2 closes without them.
  S15-D1 amends it.
- **[[Backlog]]:** #313 fired no trigger and finished no entry. Eleven entries moved into Sprint 15.

## Sustainability

- **Miguel's read (Dec 28): great energy.** It was not asked again today.
- **The pace came from holiday days.** Work landed on six days in a row, including the relaxed Wednesday
  and Dec 24, a protected day. Then Dec 25 to 27 were off, apart from one merge.
- **Sprint 15 is sized from the normal weekly table,** not from this sprint's 30 cards. Jan 1 is off, and
  one of Jan 2-3 stays light.

## Carry-over to next sprint

- **None carried.** The captures that S13-T3 to T5, S14-T15 and S14-T23 owe are now part of S15-T5.
