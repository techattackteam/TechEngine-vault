---
type: weekly-review
date: 2026-12-28
---

# Weekly Review: 2026-12-28

Sprint 14, day 10 of 14. Covers Sat Dec 19 to Mon Dec 28. Miguel was away for Christmas on the
Dec 26-27 weekend, so the review runs on the Monday evening, by the weekday fallback
([[Dashboard]] § *Rhythm*). [[Sprint Board]] holds every card's record.

## Completed this week

- **The sprint goal is met, and every build card is closed.** Five of the six *Definition of Done*
  lines are ticked. The last one is Sprint 15's cut, which belongs to S14-D3 and S14-P1.
- Story C closed: camera paths are authored in the Timeline, drawn in the scene view and played in
  the exported runtime (#284, #287 to #290, #302).
- Story B and B2 closed: anti-aliasing is designed, and MSAA works in the views and the editor
  (S14-D2, #297 to #299).
- Story A and A2 closed: materials, texture samplers and renderer settings are edited live, and
  every scene edit leaves records that a later undo can use (S14-D1, #306 to #310).
- Story F, added mid-sprint, closed: the browser creates and opens scenes, *Project Settings* sets
  the startup scene, and the editor reopens the last one (S14-D4, #291 to #293, #303, #304).
- Story D closed: the tree-order walk (#294), the exposure readout (#295), the white sparkles (#300), texture names (#301), and
  the spot cone and field ranges (#305).
- The lane swept `base`, `platform`, `core` (#311) and `client` (#312). No PR is open.

## Blockers

- None block the goal. S14-T25 is the only open build card (§ *Objective for next week*).
- The lane's routine still owes its paste ([[Autonomous Lane - Routine Prompt]] § *Routine
  configuration*). S14-P1 relies on its own text to wait for S14-D3 until then.

## Artifact drift

Checked against fetched `origin/master` at `9cf35784`, the 29 engine commits since the stamp
`7a282c67` (#284 to #312). No build or test was run, and the *as built* sections were not read line
by line. The *Decided* rows that changed since Dec 18 were compared with ADR-024, ADR-027, ADR-028
and ADR-029, and some of them with the code.

- **Hub drift, reconciled:** three *Decided* rows were old. [[Renderer - Design]] said that the asset
  edit path is not designed and that `.tematerial` is version 1, and [[Editor - Design]] still gave
  the created startup scene a triangle. No ADR needs an amendment.
- **Prose drift, reconciled at Miguel's go:** the 13 items the lane filed, in seven design notes,
  and four it had not seen: two lines in [[Lighting - Design]] (the tonemap field waiting for the
  edit path, an exposure that nothing reads), the hierarchy's drag payload in [[Editor - Design]], and
  a texture dropped on a material in [[Content Pipeline - Design]].
- **Moved citations, reconciled:** about 60, in the design notes and [[Known Issues]]. Citations tied
  to v1 or to a named commit stay. Before the fixes the
  checker reported 179 breaks of 973, down from 197 on Dec 18. After them it reports 158 of 737 outside
  the journal, which were not read one by one.
- **[[Known Issues]]:** D16 was checked again and is still not reached.

### Backlog

- **Deleted, finished:** *Reopen the scene the editor had open last* (built by #304) and *Seven design
  notes describe code that has moved on* (reconciled above).
- **Fired:** *A placement or an asset assignment does not notice a dependency that Failed*, which is
  `#prio/high` (#307), *The hierarchy panel cannot reorder roots* (#290), *A box select from empty
  grid space keeps ImGui's nav outline* (#308), and *Loaders and render agree on dependency order
  only by repeating it* (#308). *Component registration still takes its tag as an argument* fired
  again (#290).
- **Trimmed:** *The checker passes a citation whose line moved* keeps only the gap in the tool.
- **Citations corrected** in 17 single entries. The *Code sweep leftovers* lists were not
  checked, because each sweep refreshes its own.

## Objective for next week

Open Sprint 15 on Tue Dec 29: S14-D3's prep, Sprint 14's retro and `/sprint-plan` run that day, and
Sprint 15's work starts right after (Miguel, Dec 28).

- **Miguel wants to keep working, and only Jan 1 is off** (Dec 28). This replaces the plan that
  protected Dec 31.
- **S14-T25 joins Sprint 14** (Miguel, Dec 28): the fix for [[Known Issues]] D18, for this evening.
- **Candidates for the prep, listed on Dec 28 and not decided.** Ready to build: the generated tangents
  check ([[Backlog]] § *editor & tooling*), Bistro's missing numbers, and compute in the render device
  (ADR-028 §5, nothing built). To design: TAA, E2's final image, the light clusters with the depth
  pre-pass, and mesh bounds with frustum culling.
- **Bistro was already imported**, on Dec 15 in S13-T8's windowed check. Its import time, its load time
  and its frame rate were not recorded ([[Content Pipeline - Brief]] § *Numbers*), and it is not in
  `projects/dev`.

## Sustainability

- **Miguel's read: great energy.** He took Dec 25 to 27 off for Christmas, a vacation and family,
  apart from merging #311 on Sunday evening.
- **The week before the break was dense.** Work landed on six days in a row, Dec 19 to 24, with
  24 PRs merged and two evenings that ran late, to about 23:00 and past midnight. That included the relaxed
  Wednesday and Dec 24, a protected day. Miguel worked on Dec 24 by choice, and enjoyed it.
- **The scope grew and still landed.** Story F and S14-T23 joined mid-sprint, and S14-T24 was split
  from S14-T11. The holiday days paid for that, so Sprint 15 must not be sized from this pace.
- **Watch:** from tonight to Dec 31 is four working days in a row, and the boundary weekend follows
  one day later. Keep one of Jan 2-3 light, now that the planning no longer needs it.
