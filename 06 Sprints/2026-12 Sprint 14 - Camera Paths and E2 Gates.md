# 2026-12 · Sprint 14: Camera Paths and E2 Gates

- **Quarter:** [[2027-Q1]] *(crosses in from [[2026-Q4]])*
- **Dates:** Saturday Dec 19, 2026 - Friday Jan 1, 2027.
- **Epic:** E2 · First renderer, its fourth sprint ([[Roadmap]]). E2 closes on an internal demo
  after the `/product-review` of Dec 18 moved the first public showcase to E3 ([[Channel]]).
  Hubs: [[Cinematics - Design]], [[Renderer - Design]], [[Editor - Design]] and
  [[Lighting - Design]].

## Sprint goal

Build E2's camera paths (**T9**) end to end so the editor authors keyed fly-throughs and the
runtime plays them cleanly, settle E2's two remaining design gates (**the asset edit path** and
**anti-aliasing**), and land their first unlocked build cards alongside targeted renderer and
core backlog work.

Drafted on Dec 18 (planning Sprint 14 early as Sprint 13 closes a week ahead of schedule). The
Q1 2027 `/product-review` ran alongside it, moving the first public showcase to E3 and adding
ambient occlusion to E3.

## Artifact gate

- **Decisions:** [[Cinematics - Design]] (S13-D2, Dec 17) fully sizes Story C (T9-1 to T9-5).
  Its open question (*one flagged `CameraPath` per scene in the editor*) is already backed by
  S13-T14's shared `ComponentFlag` registry rule ([[Editor - Design]] § *Decided*, *One flagged
  component per scene*).
- **Day-1 Heavy Design cards:** two — `S14-D1` (*Design the asset edit path and edit
  transactions*) and `S14-D2` (*Research and design anti-aliasing*). Both stories under them
  (**Story A2** and **Story B2**) stay **unsized** until their Design card closes
  ([[Planning Workflow - Artifact Gate]] § *Don't size past an open decision*).
- **Briefs:** [[Renderer - Brief]] and [[Cinematics - Brief]] are agreed; no new brief is owed.
- **Showcase:** none for E2. The Dec 18 `/product-review` moved the first public showcase to E3
  ([[Channel]] § *Decided*, [[Principles]] P4 amended).
- **[[Known Issues]]:** **D13** (*dependency added after an upload never reaches render*) is
  answered inside `S14-D1`. **D9** stays open: S13-T9 did not finish in Sprint 13, so it carries
  as `S14-T11`, which fixes and deletes it. `S14-T10` may be the first run to report D9's race
  under TSan. **D12** and **D16** are untouched.
- **[[Backlog]] entries pulled (5):** *Design the asset edit path* (`S14-D1`, carried from
  Sprint 13), *Textures have no debug names* (`S14-T6`), *The scene view's exposure is invisible*
  (`S14-T7`), *Rules across two fields of a component* paired with [[Lighting - Design]]'s R18
  open question (`S14-T8`, fired by S13-T5), and *`Scene` has no tree-order walk* (`S14-T9`,
  fired).

## Stories & tasks

### Story A: Asset edit path and transactions (Miguel)

Carried from Sprint 13's fit (Dec 11) and expanded on Dec 16 to cover edit transactions, history
and GPU replacement commit/rollback ([[2026-12-16 TechEngine Code and Architecture Review]] R10,
R15, R16) and [[Known Issues]] D13.

- [ ] **S14-D1** · Design the asset edit path and edit transactions · P1 · 🟢 Deep · 4-6h ·
  done: reads [[ADR-024 - Resources (64-bit ids, value handles, async loads)]] and
  [[ADR-027 - Editor threads, edit commands and play sessions]] to decide whether this lands as
  a section in [[Editor - Design]] or needs an ADR amendment; settles how the inspector edits an
  asset live (materials first, plus textures and `.terenderer` settings), how an undo record
  names an asset, how complete user actions commit or roll back as one transaction (covering
  `MeshRenderer::rebuildSlots`, camera switches, entity create/destroy, and shared command
  checks: R15/R16), how unsaved assets are tracked and saved, what Play does with an edited
  asset, how GPU replacement keeps the old GPU copy on a failed create (R10) behind render's
  fence, and what `addDependency` does on a marked type ([[Known Issues]] D13). Compares against
  Unity and Unreal as the baseline ([[Technical Lead Charter]]). Cuts Story A2's build cards
  into this sprint note or Sprint 15's cut. *From the Backlog.*

### Story A2: Live material editing in the inspector · ~3-4 tasks · size after S14-D1

Unsized until `S14-D1` closes. With holiday time off, the first unlocked build cards may be
pulled directly into Sprint 14 once `S14-D1` cuts them.

### Story B: Anti-aliasing (Miguel)

Closes E2's *smooth edges* requirement ([[Renderer - Brief]], [[Renderer - Design]] § *Open
questions*).

- [ ] **S14-D2** · Research and design anti-aliasing · P1 · 🟠 Moderate · 2-3h ·
  done: evaluates MSAA (including 4× MSAA on the forward HDR pass, alpha-to-coverage for
  cut-outs, and MSAA resolve into the final pass), post-process AA (FXAA, SMAA) and TAA
  (motion-vector and history implications for E3/E4) against Unity, Unreal and Godot baselines
  and TechEngine's forward-HDR bindless GL 4.6 architecture. Decides which method or selectable
  set of methods TechEngine implements in E2 (and whether `.terenderer` exposes the choice),
  records the decision in [[Renderer - Design]] § *Decided*, deletes *The anti-aliasing method*
  from § *Open questions*, and cuts Story B2's build cards (each with how its work and cost are
  shown: GPU zone, view mode or before/after captures).

### Story B2: Smooth edges (anti-aliasing) · ~1-2 tasks · size after S14-D2

Unsized until `S14-D2` closes. Intended to be pulled into Sprint 14 once `S14-D2` cuts its
cards.

### Story C: Camera paths (T9)

From [[Cinematics - Design]] (S13-D2, Dec 17). `S14-T1` runs in the 🤖 Claude lane so it unblocks
Miguel's `S14-T2` through `S14-T4` while he works `S14-D1` and `S14-D2`.

- [ ] **S14-T1** · `CameraPath` components and `CameraPathEvaluator` · P1 · 🤖 Claude · 2-3h ·
  done: `CameraPath` (with `active`, `loop`, `keepHorizonLevel`, `camera`) and `CameraPathKey`
  in `engine/core/include/TechEngine/core/components/`, registered in both `EditorApp` and
  `RuntimeApp` with `CameraPath::active` wired into S13-T14's shared `ComponentFlag` rule;
  `CameraPathEvaluator` in `core` supporting `Smooth` (centripetal Catmull-Rom with 16-sample
  per-segment arc-length LUT), `Linear`, `Step` (with cut flag and spline break), `loop`,
  FOV/exposure clamping, `keepHorizonLevel` roll stabilization, and `lookAtTarget` (including
  shared-target orbit); `SceneAsset` round-trips a path with child keys and `Entity` references.
  Tests (headless): single-key, multi-key smooth/linear/step evaluation, arc-length speed
  uniformity on curved segments, `keepHorizonLevel` eliminating mid-segment roll tilt (and
  preserving intentional roll when false), spline continuity broken across `Step`, uneven key
  spacing with no overshoot or NaN, look-at orbit orientation, loop wrap, one-active flag rule,
  and `SceneAsset` save/load round-trip. *(T9-1.)*
- [ ] **S14-T2** · Runtime playback and cut-aware camera interpolation · P1 · 🟠 Moderate ·
  2-3h ·
  done: `CameraPathSystem` in `core` wired into `RuntimeApp`; starts paused on key 0 of the
  active path (`ComponentFlag`), `Space` toggles Play/Pause (restarting from key 0 if stopped at
  the end of a non-looping path), `R` resets to key 0 paused; `FramePacket::mainCameraCut` snaps
  `PacketHistory` on hard cuts and resets; `PacketHistory` interpolates camera rotation with
  shortest-arc slerp and `verticalFieldOfView`/`exposure` with `std::lerp` when not cut.
  Tests (headless): `CameraPathSystem` tick progression, `Space` play/pause/restart-at-end, `R`
  reset, `mainCameraCut` suppressing `PacketHistory` blend, and FOV/exposure interpolation.
  After `S14-T1`. *(T9-2.)*
- [ ] **S14-T3** · Scene-view path visualizers and editor preview override · P1 · 🟠 Moderate ·
  2-3h ·
  done: `FrameExtraction` extracts `PacketCameraPath` and applies the editor's non-dirtying
  preview override to the game-view `PacketCamera` plus a preview frustum marker; `Visualizers`
  draws curve segments, dashed `Step` cuts, key markers, selection highlight and the preview
  frustum in the scene view only; `EditorApp` accepts `SetCameraPathPreviewCommand` without
  raising `editRevision`. Shows itself: path lines, key markers and preview frustum in the scene
  view. Tests (headless): visualizer vertex counts for smooth/linear/step paths and selection
  colours; preview override changes game-view `PacketCamera` while leaving `Scene` camera
  `Transform` and `editRevision` unchanged. After `S14-T1` and `S14-T2`. *(T9-3.)*
- [ ] **S14-T4** · Timeline panel and inspector entity picker · P1 · 🟢 Deep · 4-6h ·
  done: dockable `TimelinePanel` under the *Window* menu with path selector, Play/Pause, Stop,
  Loop, time ruler, live playhead scrubbing, distinct key marker shapes (`Smooth` circle,
  `Linear` diamond, `Step` square) synced with Hierarchy/Inspector selection, horizontal time
  drag, Add Key, Capture/Update from Scene Camera (copying `FlyCamera`'s position, rotation,
  `verticalFieldOfView` and `exposure`), Jump Scene Camera to Key (`FlyCamera::setPose`, also on
  marker double-click), and Distribute Times by Distance; Inspector supports editing
  `FieldKind::Entity` fields (`CameraPath::camera`, `CameraPathKey::lookAtTarget`) via entity
  picker/drag-drop; `EditorApp` drives smooth preview playback via `requestMainFrame`.
  Tests: command tests for Add Key, Capture/Update from Scene Camera, Distribute Times by
  Distance and time drag; unit test for `FlyCamera::setPose`; Miguel's windowed check authoring
  a Sponza fly-through with FOV/exposure, look-at orbit and a hard cut, then exporting and
  playing it in `runtime.exe` with `Space`/`R`. After `S14-T3`. *(T9-4.)*
- [ ] **S14-T5** · Per-segment speed easing (Should) · P3 · 🤖 Auto · 1-2h ·
  done: `EaseIn`, `EaseOut` and `EaseInOut` remapping in `CameraPathEvaluator`, exposed on
  `CameraPathKey` in the Inspector and reflected in Timeline key tooltips. Tests (headless):
  monotonic boundary values (`u = 0, 0.5, 1`) and midpoint slopes for all four easing modes.
  **Not before `S14-T1` and `S14-T4` are in Done**: a fire before that leaves it in To Do.
  *(T9-5; cut first if Sprint 14 runs long.)*

### Story D: Lighting, renderer and scene polish (from Backlog)

- [ ] **S14-T6** · Texture debug names for GPU captures · P3 · 🤖 Auto ·
  done: `TextureDescription` gains a `debugName` field (`std::string_view`, default empty);
  `GlRenderDevice::createTexture` passes non-empty names to `glObjectLabel` (matching buffers),
  and `NullRenderDevice` ignores it; `ViewTargets`, `SkyLighting` (source cube, prefiltered cube,
  SH texture), `FrameRenderer` (DFG table) and `GpuCopies` supply clear names so Nsight lists
  them by name instead of GL id. Shows itself: texture labels in Nsight. Tests (headless):
  `NullRenderDevice` accepts named and unnamed textures cleanly; `GlRenderDevice` test verifies
  no GL error when creating a named texture (`[gpu]`). *From the Backlog (§ client).*
- [ ] **S14-T7** · Scene view EV100 readout in the Renderer panel · P2 · 🤖 Auto ·
  done: the *Renderer* panel displays the active scene view's exposure (EV100) and whether it
  comes from the scene's main `Camera` or the no-camera default (0), read from the same snapshot
  data `SceneViewPanel` uses, so daylight vs indoor exposure is visible without manual math.
  Shows itself: the readout in the *Renderer* panel. Tests (headless): panel helper returns the
  main camera's EV100 when present and the default 0 when absent. *From the Backlog (§ editor &
  tooling).*
- [ ] **S14-T8** · Spot cone boundaries and two-field component bounds · P2 · 🟠 Moderate · 2-3h ·
  done: `/card-start` settles [[Lighting - Design]] § *Open questions* (*Which cone boundaries a
  spot light accepts*, R18: zero-width, narrow < 2.56° and hard-edge cones) and where two-field
  validation lives (`Camera` far > near, `SpotLight` inner < outer) so neither the inspector,
  scene load nor light extraction can produce a flipped projection, division by zero or dimmed
  on-axis narrow spot light; implements the validated cone in `LightList` and the two-field
  rules, records both decisions in [[Lighting - Design]] and [[Serialization - Design]], and
  deletes R18 from [[Lighting - Design]] § *Open questions*. Tests (headless): spot intensity
  and on-axis attenuation for zero, narrow (0.5°, 1°), equal and ordinary angles; camera far/near
  and spot inner/outer bounds enforced. *From the Backlog (§ core, fired by S13-T5).*
- [ ] **S14-T9** · `Scene` tree-order walk replacing hand-written walks · P2 · 🤖 Claude · 2-3h ·
  done: `Scene` provides a non-allocating tree-order traversal walking `Hierarchy` sibling links
  from the first root, and replaces the five hand-written `getChildren` walks in
  `EditSession::buildSnapshot`, `RuntimeApp::logSceneTree`, `SceneAsset::write`,
  `SceneAsset::visitReferences` and `ComponentFlag::findFirst`. Decides whether
  `SceneAsset::write` moves to depth-first so all five share one order (the reader requires only
  parent-before-child) or keeps a breadth-first helper, recording the choice under *Decisions I
  took* in the PR and in [[Scene - Design]]. Tests (headless): empty scene, multi-root trees,
  deep hierarchies, early-stop walk (`ComponentFlag::findFirst`), and `SceneAsset` round-trip.
  **Not before `S14-T2` is in Done** (both touch `RuntimeApp.cpp`). *From the Backlog (§ core,
  fired).*

### Story E: Prepare Sprint 15 (standing)

- [ ] **S14-D3** · Prepare Sprint 15 · P1 · 🟠 Moderate · 2-3h ·
  done: `/sprint-prep` wrote Sprint 15's goal and draft cut into this sprint note. Runs in week
  2, Tuesday to Thursday: planned for **Tue Dec 29**, because Dec 31 is New Year's Eve.
- [ ] **S14-P1** · Check Sprint 15's cut · P2 · 🤖 Auto · report-only ·
  done: a run report reads Sprint 15's cut in this note against the design notes, the code, the
  [[Backlog]] and [[Known Issues]], and lists what the cut missed: *Decided* rows the goal
  consumes with no card, open questions that block a card, fired Backlog entries the cut neither
  took nor declined, Known Issues that touch a card, `done:` clauses with no referent, and
  candidate 🤖 Claude features. It decides nothing. **Not before `S14-D3` is in Done**: a fire
  before that leaves it in To Do.

### Story F: Carried from Sprint 13 (Miguel)

Neither card merged before Sprint 13 closed early on Dec 18, and no PR was open for either. Both
carry with their Sprint 13 text; only the IDs and the dependencies changed.

- [ ] **S14-T10** · The null device · P2 · 🟢 Deep · 4-6h · *(was S13-T6)* ·
  done: the null device, by [[Renderer - Design]] § *The null device*. `ClientApp`, `EditorApp`
  and `RuntimeApp` take GL or null in their constructors and pass it to `Client::start`, and both
  exes pass GL. A null client opens its window on the null platform and loads no GL.
  `ImGuiBridge` skips ImGui's OpenGL backend on a null client. `RecordingImGuiHook` stops
  querying GL, and its context check moves into the contract case `RenderThreadTests.cpp:37`. The
  cases in [[B3 - Build & Testing Notes]] § *The interim* (52 at Dec 7; Sprint 13 added more, so
  its `/card-start` recounts the table) run on the null device and lose `[gpu]`, and that table
  records it. The window cases that use no GL run on the null platform and lose `[gpu]` too,
  which closes the window's GL-version entry. It also adds the null device's half of S13-T1's
  GPU zones and S13-T10's debug names (ignored), S13-T13's cubes (slot tables, the headless
  handle and misuse cases) and S13-T17's `generateMipmaps` (moved from the [[Backlog]] at the Dec 18 rollover). Tests: the
  null device's handles, misuse checks and 60 Hz frames, and a headless `ClientApp` case showing
  that an empty packet pool holds no upload back (`exchangeUploads()` runs before
  `acquirePacket()` in `ClientApp::publishFrame`). The cases will run on Windows and under TSan
  for the first time, so expect failures nobody has seen, [[Known Issues]] D9's race among them;
  each one is fixed or logged, never tagged `[gpu]` again to hide it. It changes `EditorApp.cpp`
  and `RuntimeApp.cpp`, as `S14-T2`, `S14-T4` and `S14-T9` do; whichever lands second rebases.
- [ ] **S14-T11** · Cancel a background task · P3 · 🟠 Moderate · 2-3h · *(was S13-T9)* ·
  done: each toast and window row has a cancel button. A report returns whether the task goes on,
  `ProgressHandler::Update` stops assimp's read, and a cancelled create removes its claimed folder
  and ends as cancelled. Closing the editor cancels every task before it waits, so a large source
  no longer holds the close until assimp returns. [[Known Issues]] D9 is fixed and deleted.
  `TaskState` (`apps/editor/src/edit/tasks/BackgroundTasks.hpp:14`) becomes `Submitting`,
  `Running`, `Cancelling`, `Succeeded`, `Failed` and `Cancelled`, owned by `BackgroundTasks`,
  whose transition functions refuse an illegal transition. An entry stays `Submitting` until its
  batch is stored, so neither a removal nor the shutdown wait can see it without its batch
  ([[2026-12-16 TechEngine Code and Architecture Review#R06 Job lifetime versus notification lifetime|Review R06]]).
  A toast's visibility stays the task list's own, apart from the task's state. Tests: a cancel
  during the read and one during the encode both leave no folder, and the close cancels a running
  create, run under TSan; a job that finishes before `start()` stores its batch is still waited
  on, and an illegal transition is refused. Its `/card-start` re-weighs it, because the states
  make it larger. After `S14-T10`.

**Sprint 14's order:** `S14-D1` → Story A2 (cut mid-sprint or Sprint 15). `S14-D2` → Story B2
(cut mid-sprint). `S14-T1` → `S14-T2` → `S14-T3` → `S14-T4` → `S14-T5`. `S14-T2` → `S14-T9`.
`S14-D3` → `S14-P1`. `S14-T10` → `S14-T11`. `S14-T6`, `S14-T7` and `S14-T8` wait on nothing.

## 🤖 Lanes

- 🤖 Claude features: `S14-T1` (`CameraPath` components and `CameraPathEvaluator`, P1 — runs
  first in week 1 while Miguel runs `S14-D1` and `S14-D2`) and `S14-T9` (`Scene` tree-order
  walk, P2 — waits until `S14-T2` is in Done to stay off `RuntimeApp.cpp`).
- 🤖 Auto cards: `S14-T7` (scene view EV100 readout, P2), `S14-T6` (texture debug names, P3),
  `S14-T5` (camera path easing, P3 — waits on `S14-T1` and `S14-T4`), and `S14-P1` (prep check,
  report-only — waits on `S14-D3`).
- Standing prep: `S14-D3` (Tue Dec 29), then `S14-P1` on the next weekday fire.
- PR load: 3 PRs in week 1 (`S14-T1`, `S14-T7`, `S14-T6`) and 2 PRs in week 2 (`S14-T9`,
  `S14-T5`), well under the ~5/week limit. Review cost is ~2h total across the two weeks.
- **Lane status:** enabled. Still owes its prompt paste
  ([[Autonomous Lane - Routine Prompt]] § *Routine configuration*), so `S14-T5`, `S14-T9` and
  `S14-P1` carry explicit *Not before* lines in their text.

## Definition of Done

- [ ] A Sponza camera path with smooth curves, a look-at orbit, keyed FOV/exposure and a hard
      cut is authored in the Timeline panel, scrubs live in the game view without dirtying the
      scene, draws its path line in the scene view, and plays in the exported `runtime.exe` with
      `Space` and `R` (`S14-T1` to `S14-T4`).
- [ ] The asset edit path, edit transactions (R15/R16), GPU replacement rollback (R10) and D13
      have a written design, and Story A2's build cards are cut (`S14-D1`).
- [ ] Anti-aliasing has a settled design decision in [[Renderer - Design]], and Story B2's build
      cards are cut (`S14-D2`, plus implementation cards pulled in after `S14-D2` closes).
- [ ] The four backlog cards (`S14-T6` to `S14-T9`) land cleanly with headless tests, and every
      🤖 Claude PR's *Decisions I took* list is accepted or reversed.
- [ ] The carried cards land: the interim's cases run on the null device without `[gpu]`
      (`S14-T10`), and a background task can be cancelled, with D9 deleted (`S14-T11`).
- [ ] Sprint 15's draft cut is in this note (`S14-D3`), and `S14-P1`'s check has run on it.

## Capacity note

Miguel's committed cards before mid-sprint cuts: **2 🟢** (`S14-D1`, `S14-T4`) and **5 🟠**
(`S14-D2`, `S14-T2`, `S14-T3`, `S14-T8`, `S14-D3`), about **5.5 attended slots**, plus ~2h of
lane PR review. **The Sprint 13 carry-over adds 1 🟢 and 1 🟠** (`S14-T10`, `S14-T11`, Dec 18
rollover), so about **7 attended slots** in all, before any Story A2 or B2 pull-in.

- **Holiday schedule (Dec 19 – Jan 1):** Miguel has extra time off the day job over the
  holidays, while keeping Dec 24–25 and Dec 31–Jan 1 protected for family and rest. The extra
  deep slots are deliberately left open for the **unsized build stories unlocked by `S14-D1` and
  `S14-D2`** (Story B2 anti-aliasing implementation first, then the opening cards of Story A2
  live material editing).
- **Drop order (if capacity tightens):** `S14-T5` (Should), then `S14-T11` (P3, carried), then
  Story A2 mid-sprint pull-ins (defer to Sprint 15), then `S14-T10` (P2, carried), then `S14-T8`.
  The two carried cards' places were proposed at the Dec 18 rollover; Miguel reorders.
- **Suggested order:** Sat/Sun Dec 19–20: `S14-D1` and `S14-D2` (vault-only while `S14-T1` runs
  in the lane on Mon Dec 21). Mon Dec 21: review/merge `S14-T1`, start `S14-T2` or first AA
  build card from `S14-D2`. Tue–Wed Dec 22–23: `S14-T2`, `S14-T3`, review `S14-T7` / `S14-T6`.
  Dec 26–28: `S14-T4` + Story B2 (AA) / first Story A2 cards. Tue Dec 29: `S14-D3` (`/sprint-prep`).

## Sprint review (end)

<!-- Keep this section while the sprint is active. Fill it at the end. -->

- Link what shipped and the demo or artifact that proves it.

Retrospective: [[07 Journal]]
