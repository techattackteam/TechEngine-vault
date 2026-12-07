---
type: weekly-review
date: 2026-12-07
---

# Weekly Review: 2026-12-07

Sprint 12, day 10 of 14. Covers Sat Nov 28 to Mon Dec 7. The Dec 5-6 weekend did not hold the
review, so it runs on the Monday evening, by the weekday fallback ([[Dashboard]] § *Rhythm*).
[[Sprint Board]] holds every card's record.

## Completed this week

- **Four of the sprint goal's five parts are met.** The engine's shaders are files and reload on
  command, the light components exist, and the scene view draws every visualizer and moves the
  selection with a gizmo. Only S12-T8's view modes are left.
- Story A closed early: S12-D1 triaged the debug tools on Nov 27, and S12-D2 designed the engine
  assets on Nov 30, a day ahead of plan.
- Story B closed: the engine's asset folder (S12-T13, #243), the shader asset (S12-T14, #244),
  the renderer's settings asset (S12-T15, #246), the forward shader as a file (S12-T1, #247) and
  *Reload shaders* (S12-T2, #254), with Miguel's windowed check on Dec 4.
- Story C closed: the light components (S12-T3, #240), every light and camera in the packet
  (S12-T4, #251), and the inspector's field labels with one colour picker (S12-T5, #256).
- Story D's shape pass and the editor grid (S12-T6, #252) and the visualizers (S12-T7, #253)
  landed, with Miguel's visual check on Dec 4. The gizmo (S12-T9, #255) passed a windowed check
  of hovering and a move drag on Dec 6.
- The lane merged S12-P2 (#241) and S12-T12 (#245), wrote S12-P1's clustered shading report,
  and swept `core` (#249) and `client` (#250). Both 🤖 Claude PRs kept every *Decision I took*,
  with zero reversals. No PR is open.

## In progress

- Open cards: S12-T8 (view modes), S12-D3 (Sprint 13's prep, Tue Dec 8), S12-P3 (after S12-D3),
  S12-D4, S12-D5, S12-T10 and S12-T11.

## Blockers

- None block the sprint goal. S12-T8 is the only goal card left, and nothing waits in front of
  it.
- The lane's routine still owes a paste that has grown since Nov 1 ([[Autonomous Lane - Routine
  Prompt]] § *Routine configuration*). S12-P3 relies on its own text to wait for S12-D3 until then.

## Artifact drift

Checked against fetched `origin/master` at `b932722`, the 16 engine commits since the stamp
`f89e866` (#240 to #256). No build or test was run, and the *as built* sections were not read
line by line.

- **Hub drift:** none found. The *Decided* rows of [[Renderer - Design]], [[Editor - Design]],
  [[Serialization - Design]], [[Project - Design]] and [[Content Pipeline - Design]] agree with
  ADR-016, ADR-025 §7, ADR-027 and ADR-029 and with the code they name.
- **Prose drift, reconciled at Miguel's go:** [[Renderer - Design]] § *The scene view's fly
  camera as built* now names `describeView`, which #252 renamed from `describeCamera`. [[Scene -
  Design]] § *Editor Local / World editing* now says the scene view's toolbar sets the mode (#255).
- **Moved citations, reconciled:** about 25 in [[Renderer - Design]], [[Editor - Design]],
  [[Content Pipeline - Design]], [[Events - Design]], [[Project - Design]], [[Profiler - Design]],
  [[Window - Design]] and [[Known Issues]], each opened at `b932722`. The v1 and commit-anchored
  citations in [[Project - Design]] and [[Resources - Design]] were not drift and stay.
  `tools/check-vault-citations.py` reports 96 of 546 breaks both before and after.
- **Backlog, fired:** *Move every core component into `core/components/`* (S12-T5 merged, #256),
  the two `Startup.tescene` entries (S12-T15 changed the startup load, #246), and the citation
  entry, now narrowed to the checker's gap, because its lists are fixed.
- **Backlog, deleted:** *The committed `Shape.teshader` is older than its source*, because #254
  re-imported it and the file no longer holds `TE_ALPHA_BLENDED`. *A new project's default
  renderer settings*, because [[Project - Design]] § *Settings in the manifest* decided it on
  Dec 3: the engine ships its own settings, no code names a default id, and the launcher writes
  the key.
- **Backlog, re-resolved and unchanged:** `Window.cpp:59-60`, the three `const` `FileAccess`
  calls, `ComponentRegistry.hpp:51`, `SceneAssetRowWriter.cpp:14`, the `ci.yml` gate patterns and
  the six comma test names.
- **The stamp moves to `b932722`.**

## Objective for next week

Run S12-D3's prep on Tue Dec 8 and ship S12-T8's view modes by Fri Dec 11, so the sprint goal is
met at the boundary; S12-D4 comes next if there is room.

## Sustainability

- **The cadence did not hold, and nobody planned it that way.** Engine work happened every day
  except Wed Dec 2, including the Nov 30 karting day. The Dec 5-6 weekend had no rest day, and
  neither did Nov 21-22, the last weekend at home.
- **The nights ran late:** commits at 00:11 on Dec 5, 01:26 on Dec 6 and 00:11 on Dec 7. Late
  sessions are when review slips; #255 and #256 had no PR body, and `Startup.tescene` rode along
  for the third card running.
- **The extra capacity is real, and it was spent.** Fifteen cards closed in ten days. The
  sprint needs only S12-T8 now, so the rest of the week has slack.
- **Ownership drifted on three cards.** S12-T2, S12-T9 and S12-T5 record that Claude wrote most
  of the logic at Miguel's request, on his 🟢 and 🟠 cards. Asking is allowed, but three in a row
  is a pattern worth a look at the retro.
- **Scope grew at Miguel's call:** four extra calls in S12-T5, Snap without a `/triage` in
  S12-T9, and a new triage on Dec 7.
- **Cut:** let S12-T11 and S12-T10 move to Sprint 13 now, as the drop order already says, and
  take Wed Dec 9 and one of Dec 12-13 fully off.
