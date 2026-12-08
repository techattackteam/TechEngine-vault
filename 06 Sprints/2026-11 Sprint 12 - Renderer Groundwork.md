# 2026-11 · Sprint 12: Renderer Groundwork

- **Quarter:** [[2026-Q4]]
- **Dates:** Saturday Nov 28 - Friday Dec 11, 2026.
- **Epic:** E2 · First renderer, the second of about four sprints ([[Roadmap]]). Hubs:
  [[Renderer - Design]] and [[Editor - Design]].

## Sprint goal

Renderer groundwork. The engine's shaders load from engine asset files and reload on command, the
light components exist, the scene view draws a visualizer for every camera and light and moves the
selection with a gizmo, and each view can switch to a debug view mode. Nothing is lit yet.

Drafted by S11-D4's `/sprint-prep` on Nov 24 ([[2026-11 Sprint 11 - First Frame]] § *Sprint 12's
cut*, which also records why the lit pass moved to Sprint 13) and fitted on Nov 27
([[2026-11-27 Sprint 11 Retrospective]]). All 17 drafts survived unchanged. Miguel added S12-D4
and S12-D5 from fired [[Backlog]] entries, and the fit added S12-P2.

## Artifact gate

- The visualizers, the light components, the view modes and shader reload are rows in
  [[Renderer - Design]] § *Decided*, and the gizmo is a row in [[Editor - Design]] § *Decided*,
  all dated Nov 24.
- **First Design cards:** S12-D1, then S12-D2, on the first work day (Tue Dec 1). S12-D2 cut Story B
  on Nov 30, from new rows in [[Project - Design]] and [[Resources - Design]].
- **Briefs:** [[Renderer - Brief]] and [[Editor - Brief]] exist, so no `/brief` is owed.
- **Showcase:** none, because E2 does not end here. `/showcase E2` is owed before the sprint that
  ends it; S11-D2 fed it on Nov 27 with rung T9, camera paths.
- [[Known Issues]]: D9, D11, D12 and D13 neither block nor touch these cards.
- **Fired [[Backlog]] entries not taken**, at Miguel's call (Nov 27): *Export refuses a reference
  that no file holds* and *Cancel an import*.

## Stories & tasks

### Story A: Day 1 (Miguel)

- [x] **S12-D1** · Triage the renderer's debug tools · P1 · 🟡 Light · 1-2h ·
  done: `/triage` weighs the visualizers, the view modes with the light-count heat map, and whether
  a shipped game keeps the view modes. The [[Capability Map]] records the result with the date.
  Before S12-T7 and S12-T8.
- [x] **S12-D2** · Engine assets and the renderer's settings asset · P1 · 🟢 Deep · 4-6h ·
  done: [[Project - Design]] and [[Resources - Design]] decide how the editor's `<exe dir>/engine`
  folder is filled from the repository, how an engine asset gets its id and enters the asset index
  so the bake packs what a settings asset reaches, whether the browser shows engine assets, and
  where the project names the renderer's settings asset (Resources - Design § *Open questions*).
  Unreal, Unity and Godot are the baseline. The card confirms or replaces the Oct 10 home (Project
  - Design § *Why no template tree*, `apps/editor/src/EditorApp.cpp:78`). On Nov 24 Miguel floated
  the project's own `engine/` folder or a `resources/` folder at its root; either one brings back
  v1's F27 unless the comparison answers it. The card narrows Project - Design's row *Shaders live
  in `assets/client/`* to developers' own shaders. A change to the bake amends ADR-025 §6. It cuts
  Story B.

### Story B: The engine's shaders are files (Miguel, and S12-T13 by the lane)

Cut by S12-D2 on Nov 30, from [[Project - Design]] § *Engine assets* and § *Settings in the
manifest*, and [[Resources - Design]] § *Engine assets in the index*. The inspector cannot edit an
asset's own fields until the [[Backlog]]'s *Design the asset edit path* lands, so `projects/dev`
commits its renderer settings asset by hand, and its shader pickers wait for that design.

- [x] **S12-T13** · The engine's asset folder · P1 · 🤖 Claude · 2-3h ·
  done: the editor mounts `engine` at the repository's `engine/`, a path CMake supplies the way it
  supplies `TE_EDITOR_DEFAULT_PROJECT_ROOT`, and `engine/assets/common`, `engine/assets/client` and
  `engine/editor` exist. The asset index builds from `engine://assets/<side>/` as well as the
  project's sides, and a refresh rescans both. Engine records are engine-owned: delete refuses
  them, the browser does not list them, and a reference picker does, by [[Resources - Design]] §
  *Engine assets in the index*. How a record carries ownership is the card's decision, listed in
  the PR. Tests: the index finds an engine asset, an id held in both roots is a duplicate, delete
  refuses an engine record, and the browser's listing leaves it out. **Not before S12-D2 is in
  Done**: a fire before that leaves it in To Do.
- [x] **S12-T14** · The shader asset · P1 · 🟢 Deep · 4-6h ·
  done: a shader is a resource type in `core` with its own kind, type tag and loader. Importing a
  `.glsl` source writes a runtime-form shader asset that holds the id, the import block and the
  source text, and re-importing keeps the id. The asset index knows the kind, and the bake packs it
  as it is. The format is settled at `/card-start`. Tests: an import round-trips, a re-import keeps
  the id, and the loader reads what the importer wrote.
- [x] **S12-T15** · The renderer's settings asset · P1 · 🟢 Deep · 4-6h ·
  done: the renderer's settings asset is a project asset type whose loader names its shaders as
  dependencies. `Project` loads and saves `[settings]`. The export copies the selected systems'
  entries into the boot record and adds them to the bake's roots, and a selected system with no
  entry fails the export. Both apps' startup loads load the settings assets, and the runtime fails
  its startup without one (ADR-025 §7). How render declares its settings asset and receives it is
  settled at `/card-start`, because no artifact decides it. Tests: `[settings]` round-trips, a bad
  value is `SchemaInvalid`, the boot record carries each entry, the bake packs the settings asset
  and its shaders, and a missing entry fails the export. After S12-T14.
- [x] **S12-T1** · The forward shader leaves the code · P1 · 🟢 Deep · 4-6h ·
  done: the GLSL in `engine/client/src/render/FrameRenderer.cpp` moves into sources under
  `engine/assets/client/`, imported as shader assets. `projects/dev`'s renderer settings asset,
  committed by S12-T15 with no shaders, names them (narrowed Dec 1 at S12-T15's close). Render builds its programs from the shader
  resources, and no GLSL is left in `client`'s sources. How much of ADR-029 §5's assembly lands
  now is settled at `/card-start`. The unused `projects/dev/assets/client/shaders/GeometryShader.vert`
  and `.frag` are deleted. After S12-T13 and S12-T15.
- [x] **S12-T2** · Reload shaders · P2 · 🟠 Moderate · 2-3h ·
  done: the editor's *Reload shaders* command re-imports each shader whose source changed, and
  `ResourceCache::reload` swaps them behind their handles, while the editor is Stopped
  ([[Renderer - Design]] § *Decided*). Render rebuilds the programs that use them. A program that
  fails to compile keeps the old one and logs the error. After S12-T1.

### Story C: Lights as data

- [x] **S12-T3** · The light components · P1 · 🤖 Claude · 2-3h ·
  done: the three light components in [[Renderer - Design]] § *Decided*, in `core`, with values in
  ADR-029 §6's units, registered in both apps and shown in the inspector. Their fields are the
  card's decisions, listed in the PR. Tests: each component round-trips through the scene file.
- [x] **S12-T4** · Every light and camera in the packet · P1 · 🟠 Moderate · 2-3h ·
  done: extraction writes every light with its world transform, and every `Camera`, into the
  packet, by the row *How visualizers reach render*. The main camera is found as it is today.
  Render receives them and draws nothing new. Tests: a packet holds each light and camera of its
  scene. After S12-T3.
- [x] **S12-T5** · Inspector field hints · P2 · 🟠 Moderate · 2-3h ·
  done: [[Serialization - Design]] decides how a field carries a range, a speed and a display name,
  the inspector reads them, and a drawer registry replaces `drawComponent`'s `if` chain. The
  lights' fields get their ranges. After S12-T3. *From the Backlog: a generic field has no range,
  speed or display name, and hints are an optional argument to `visit`'s `field` that the other
  archives ignore.* A light's colour draws as one ImGui colour picker, not three drags (added Dec 4
  at S12-T7's close, from Miguel's visual check).

### Story D: Seeing what the renderer does (Miguel)

- [x] **S12-T6** · The shape pass · P1 · 🟢 Deep · 4-6h ·
  done: a pass in `client` draws lines that the CPU writes each frame into their own buffer, over
  the frame, in each view whose record asks for it. The scene view's record asks. Miguel's windowed
  check. After S12-T4.
- [x] **S12-T7** · Camera and light visualizers · P1 · 🤖 Claude · 2-3h ·
  done: every camera's frustum, every point light's reach, every spot light's cone and the sun's
  direction, drawn through S12-T6's pass, with the selection brighter. How render learns the
  selection is the card's decision. The PR ends with "needs Miguel's visual check". **Not before
  S12-D1 and S12-T6 are in Done**: a fire before that leaves it in To Do.
- [x] **S12-T8** · View modes · P2 · 🟠 Moderate · 2-3h ·
  done: each view's record names a view mode. Render draws at least lit (base color until the lit
  pass), unlit, wireframe and normals. The scene view picks one from the editor's *Renderer* panel (moved off its toolbar at
  Miguel's call, Dec 7), and the runtime gets none, by S12-D1 (Nov 27). After S12-D1 and S12-T1.

### Story E: The gizmo (Miguel, T3)

- [x] **S12-T9** · ImGuizmo moves the selection · P1 · 🟢 Deep · 4-6h ·
  done: ImGuizmo is pinned in `cmake/deps.cmake`, and the scene view draws it over the selected
  entity to move, rotate and scale it, in local or world space, by [[Editor - Design]] § *Decided*.
  A child's drag writes its local transform. How a drag becomes undo steps is settled at
  `/card-start`. Miguel's windowed check.
- [x] **S12-T10** · A shortcut system · P2 · 🟠 Moderate · 2-3h ·
  done: the lean below becomes a row in [[Editor - Design]], each panel declares its shortcuts as
  data, and W, E and R switch the gizmo's modes through it, with Ctrl+S, Delete, F2 and F moved onto
  it. After S12-T9. *From the Backlog (lean, Nov 21): each panel declares its shortcuts as data
  (chord, scope, action) the way it declares style vars, and `Panel::draw` runs them through
  `ImGui::Shortcut`, with three scopes: focused, hovered or focused, and global.* Closed Dec 8
  (#259, `fca00a30`) with two scopes, focused and global ([[Editor - Design]] § *Decided*). Story E
  ends here.

### Story F: Editor refinement

- [x] **S12-T11** · The editor scales with the display · P3 · 🟠 Moderate · 2-3h ·
  done: the editor draws ImGui's vector font (`AddFontDefaultVector()`) and scales its style and
  font by the window's content scale, after `startClient()`, so a 150% display shows panels at
  their intended size. A real typeface waits for S12-D2's engine assets. *From the Backlog.*
  Closed Dec 8 (#260, `78931f43`) without the typeface, which Miguel moved to the [[Backlog]] at
  `/card-start` to wait for the game UI's font work ([[Editor - Design]] § *Decided*). Story F
  ends here.

### Story G: Two designs from the Backlog (added at the fit, Miguel's call)

- [x] **S12-D4** · The null render device · P2 · 🟠 Moderate · 2-3h ·
  done: [[Renderer - Design]] decides the shape of a device that needs no GL context, with Godot's
  mock rendering server and Unreal's NullRHI as the baseline, and says whether ADR-028 needs an
  amendment. It lists which of the 47 `[gpu]` cases that open a window only because the client
  needs a context (39 app lifecycle cases, 8 render thread and client cases, [[B3 - Build & Testing
  Notes]] § *Test tiers*) leave `[gpu]`, and cuts the build cards for Sprint 13. Closed Dec 7
  (vault `8b4366b`): [[Renderer - Design]] § *The null device*, ADR-028 §6 amended, 52 of 111
  `[gpu]` cases leave, and three cards below.
- [x] **S12-D5** · How a create shows its progress · P3 · 🟠 Moderate · 2-3h ·
  done: [[Content Pipeline - Design]] decides how a model or mesh create reports what it reads and
  writes to main (the channel, the steps, one window for several creates), and cuts the build
  cards. The fired Backlog entry *Cancel an import* uses the same assimp `ProgressHandler`; the
  card says whether it joins the build. Closed Dec 8 (vault `9a4587f`): [[Editor - Design]]
  § *Background tasks* and [[Content Pipeline - Design]] § *A create's progress*. Cancel joins as
  card 3 of the cut below.

#### S12-D4's cut for Sprint 13

Drafts for S12-D3's `/sprint-prep`, which carries them into Sprint 13's cut, and for
`/sprint-plan`, which gives them IDs and fits them. S12-D4 cut them on Dec 7 with Miguel, from
[[Renderer - Design]] § *The null device*. They are test plumbing inside a decided design, so no
`/brief` or `/triage` is owed. Cards 1 and 2 can run in parallel, and card 3 follows both. Cards 1
and 2 are candidates for the lane, which `/sprint-plan` decides.

- **Card 1** · The window opens with no GL context · P2 · 🟠 Moderate · 2-3h ·
  done: `Window::initialize` takes a choice between the OS platform with a GL 4.6 context, as
  today, and GLFW's null platform (`GLFW_PLATFORM_NULL`) with `GLFW_NO_API`. Tests: on the null
  platform a window opens, reports its framebuffer size, feeds its input buffer, takes a title and
  closes, with no display, and those cases carry no `[gpu]`. The existing window cases do not
  change.
- **Card 2** · The device becomes an interface and owns the context · P2 · 🟠 Moderate · 2-3h ·
  done: `RenderDevice` is an interface, and today's device is its GL implementation, whose class
  name is the card's call. Making the context current, loading glad, `meetsGlRequirements`, vsync,
  the swap and releasing the context move from `RenderThread::threadMain` into the GL device, by
  the row *The device owns the context*. `RenderThread` holds the device through the interface
  and includes no glad. Behaviour does not change, so the existing tests prove it.
- **Card 3** · The null device · P2 · 🟢 Deep · 4-6h ·
  done: the null device, by [[Renderer - Design]] § *The null device*. `ClientApp`, `EditorApp`
  and `RuntimeApp` take GL or null in their constructors and pass it to `Client::start`, and both
  exes pass GL. A null client opens its window by card 1 and loads no GL. `ImGuiBridge` skips
  ImGui's OpenGL backend on a null client. `RecordingImGuiHook` stops querying GL, and its
  context check moves into the contract case `RenderThreadTests.cpp:37`. The 52 cases in
  [[B3 - Build & Testing Notes]] § *The interim* run on the null device and lose `[gpu]`, and
  that table records it. Tests: the null device's handles, misuse checks and 60 Hz frames, and
  the [[Backlog]]'s *No test shows that an empty packet pool holds no upload back*. The 52 cases
  will run on Windows and under TSan for the first time, so expect failures nobody has seen; each
  one is fixed or logged, never tagged `[gpu]` again to hide it. After cards 1 and 2.

#### S12-D5's cut for Sprint 13

Drafts for S12-D3's `/sprint-prep`, which carries them into Sprint 13's cut, and for
`/sprint-plan`, which gives them IDs and fits them. S12-D5 cut them on Dec 8 with Miguel, from
[[Editor - Design]] § *Background tasks* and § *The task toasts and window*, and
[[Content Pipeline - Design]] § *A create's progress*. They give the existing create a progress
display inside the content pipeline and editor briefs, so no `/brief` or `/triage` is owed. They
run in order: card 1, card 2, then card 3. Card 1 is a candidate for the lane, which
`/sprint-plan` decides.

- **Card 1** · Background tasks report their progress · P3 · 🟢 Deep · 4-6h ·
  done: `BackgroundTasks` in `apps/editor/src/edit/tasks/` holds one entry per running job,
  written from any thread and copied by main each frame, and it replaces
  `EditorApp::m_importBatches`: `shutdown()` waits on its batches, and `DeleteAssetsCommand`
  asks it whether a task runs. Model, mesh and sky creates register a task and report the steps
  of [[Content Pipeline - Design]] § *A create's progress*, assimp's read through a
  `ProgressHandler`. A report from another thread wakes main once until main copies the board.
  Nothing draws it yet. Tests: an entry goes from running to done, or to failed with its error;
  two reports before a copy wake main once; a delete is refused while a task runs and accepted
  after it ends; and a model create of a fixture reports each step in order and ends at a full
  bar. This changes how `EditorApp` waits for imports, so it fires [[Known Issues]] D9's
  trigger; the fix is card 3's.
- **Card 2** · The task toasts and the Background Tasks window · P3 · 🟠 Moderate · 2-3h ·
  done: the toasts, the "+N more" line, the *Window* menu and the *Background Tasks* window, by
  [[Editor - Design]] § *The task toasts and window*. Tests, in `edit/`: the three oldest tasks
  get toasts and the rest are counted, the next oldest moves up when a toast closes, a done
  entry is removed 3 seconds after main first drew it, and a failed one stays until it is
  dismissed. Miguel's windowed check, on a Sponza create and on four creates at once. After
  card 1.
- **Card 3** · Cancel a background task · P3 · 🟠 Moderate · 2-3h ·
  done: each toast and window row has a cancel button. A report returns whether the task goes
  on, `ProgressHandler::Update` stops assimp's read, and a cancelled create removes its claimed
  folder and ends as cancelled. Closing the editor cancels every task before it waits.
  [[Known Issues]] D9 is fixed and deleted, and so is the [[Backlog]]'s *Cancel an import*.
  Tests: a cancel during the read and one during the encode both leave no folder, and the close
  cancels a running create. The case that destroys an editor during a create without
  `shutdown()` runs under TSan only once S12-D4's card 3 has landed. After card 2.

### Story H: The lane's cards · 🤖 Auto

- [x] **S12-P1** · Research clustered forward shading · P2 · 🤖 Auto · report-only ·
  done: a report in `05 Research/` from Olsson et al. 2012 ([[Paper]]) to current practice: the
  grid, depth slicing, light assignment in compute and the light-count heat map, read against v1's
  `engine/client/src/renderer/passes/LightCullingPass.cpp` at `v1-reference`. It decides nothing;
  it feeds E2b's light clusters.
- [x] **S12-T12** · `logs/` is git-ignored · P3 · 🤖 Auto ·
  done: `.gitignore` lists `logs/`, and `logs/techengine.log` leaves the index. *From the Backlog:
  the logger writes it relative to the working directory (`engine/base/src/diagnostics/Log.cpp:28`),
  and #222 merged one line of it.*
- [x] **S12-P2** · The prep check runs after the prep · P2 · 🤖 Auto ·
  done: `.claude/commands/sprint-prep.md` loses gate 3 and step 1's start from the brief, and its
  grooming step says a sprint takes at least one [[Backlog]] entry, ideally two or three.
  `.claude/commands/sprint-plan.md` step 1 reads the prep check's report, and step 6 plants
  `Check Sprint <n+1>'s cut` to wait for the prep card. The vault half landed on Nov 27
  ([[Planning Workflow - Artifact Gate]] § *Decide first, then plan*, [[Dashboard]] § *Rhythm*,
  [[Autonomous Lane - Routine Prompt]] step 4). Must merge before S12-D3.

### Story I: Prepare Sprint 13 (standing)

- [ ] **S12-D3** · Prepare Sprint 13 · P1 · 🟠 Moderate · 2-3h ·
  done: `/sprint-prep` wrote Sprint 13's goal and draft cut into this sprint note, and the cut holds
  a Design card for T9, camera paths, which settles how playback starts and whether keys are child
  entities ([[Capability Map]] § *Cinematics*). It also settles when GPU zones land
  ([[Renderer - Design]] § *Open questions*), so the lit pass card can carry them: the lean is to
  amend ADR-013 §8 to one zone pair per pass in the frame's pass list, landing with the lit pass,
  in place of render-graph passes in R2. It runs in week 2, Tuesday to Thursday, so a weekday
  fire follows it: planned for **Tue Dec 8**, a holiday.
- [ ] **S12-P3** · Check Sprint 13's cut · P2 · 🤖 Auto · report-only ·
  done: a run report reads Sprint 13's cut in this note against the design notes, the code, the
  [[Backlog]] and [[Known Issues]], and lists what the cut missed: *Decided* rows the goal consumes
  with no card, open questions that block a card, fired Backlog entries the cut neither took nor
  declined, Known Issues that touch a card, `done:` clauses with no referent, and candidate
  🤖 Claude features. It decides nothing. **Not before S12-D3 is in Done**: a fire before that
  leaves it in To Do.

**Order:** S12-D1 before S12-T7 and S12-T8. S12-D2 before S12-T13 and S12-T14, which run in
parallel. S12-T14 → S12-T15 → S12-T1 → S12-T2, S12-T13 before S12-T1, and S12-T1 before S12-T8.
S12-T3 → S12-T4 → S12-T6 → S12-T7, and S12-T3 before S12-T5. S12-T9 → S12-T10. S12-P2 → S12-D3
→ S12-P3.

## 🤖 Lanes

- 🤖 Claude features: S12-T3 (the light components), S12-T7 (the visualizers, after S12-D1 and
  S12-T6) and S12-T13 (the engine's asset folder, after S12-D2, added by S12-D2's cut on Nov 30).
  S12-T3 and S12-T7 are built to Miguel's rows in [[Renderer - Design]] § *Decided*, and S12-T13
  to his rows in [[Resources - Design]] § *Engine assets in the index*.
- 🤖 Auto cards: S12-P1 (report-only), S12-T12 and S12-P2.
- Standing prep: S12-D3 (Tue Dec 8), then S12-P3 (after S12-D3).
- PR load: five PR-producing lane cards over two weeks (three 🤖 Claude, two 🤖 Auto), under the
  limit of about five a week. Sweeps fill the free fires. Review costs about 2h, plus S12-T13's.
- **Lane status:** enabled. It owes a paste: the bolt-on look-fors from Nov 17 and Nov 23, and
  step 4's card-wait line from Nov 27 ([[Autonomous Lane - Routine Prompt]] § *Routine
  configuration*). Until the paste, S12-T7, S12-T13 and S12-P3 rely on their own text to wait.

## Definition of Done

- [ ] The runtime and the editor draw with programs built from engine shader files, and no GLSL is
  left in `client`'s sources (S12-T1).
- [x] The scene view draws every camera's and light's visualizer and moves the selection with the
  gizmo, with Miguel's windowed check (S12-T7, S12-T9). The visualizers half is met: S12-T7, #253
  (`4209d0af`), Dec 4, with Miguel's visual check the same day. The gizmo half is met: S12-T9, #255
  (`45930db8`), Dec 6; Miguel's windowed check covered hovering and a move drag.
- [x] Each view switches to at least unlit, wireframe and normals (S12-T8). Met by S12-T8, #258
  (`eda496d0`), Dec 7: the scene view switches from the editor's *Renderer* panel, and the game view
  and the runtime stay Lit by S12-D1. Miguel's windowed check saw Wireframe and Normals.
- [ ] Every 🤖 Claude PR's *Decisions I took* list is accepted or reversed, and the reversals are
  counted for the retro.
- [ ] Sprint 13's draft cut is in this note (S12-D3), and S12-P3's check has run on it.

## Capacity note

Miguel's cards: 6 🟢, 9 🟠 and 1 🟡, about 11 slots, against about 10. S12-D2's cut added
S12-T14 and S12-T15 (Nov 30); before it, the count was 4 🟢 and about 9 slots.

- **The first four days are lost.** Sat Nov 28 and Sun Nov 29 are away, and Mon Nov 30 is a
  karting day. The first work day is **Tue Dec 1**, a holiday.
- **Two holiday Tuesdays are full days** (Dec 1 and Dec 8), and so is one of Dec 5-6, which also
  holds the weekly review. The evenings are Thu Dec 3, Mon Dec 7 and Thu Dec 10, and the Fridays
  Dec 4 and Dec 11 take a 🟠 each. Working from home four days a week still holds (Nov 27), so
  these slots are a floor.
- **Drop order:** S12-T10, then S12-D5, then S12-T11, then S12-T8. S12-T11 moved from first to
  third on Dec 7, at Miguel's call: the editor's scaling is important and should land soon.
- **Story B grew at S12-D2's cut**, by two 🟢 and one lane card, so the sprint is about one slot
  over. Miguel keeps S12-T11 and S12-T10 for now (Nov 30). If the sprint gets tight, S12-T10
  moves to Sprint 13 first (Dec 7). S12-T11's typeface needs S12-T13's `engine/editor` folder
  in any case.
- **The lane's S12-T3 should merge by Thu Dec 3**, because S12-T4 follows it. The Monday Nov 30
  fire takes it, so review it on Tue Dec 1.
- **Suggested order** (redone Nov 30 at S12-D2's cut, which ran ahead of plan): Dec 1, the review
  of S12-T3, then S12-T14 and S12-T15. Dec 3, S12-T4. Dec 4, S12-T5. Dec 5 or 6, S12-T1 (once the
  lane's S12-T13 has merged) and S12-T6. Dec 7, S12-T9. Dec 8, S12-D3, S12-D4 and S12-T2. Dec 10
  and 11, S12-T8, S12-D5, S12-T10, S12-T11 and whatever is left.

## Sprint review (end)

<!-- Keep this section while the sprint is active. Fill it at the end. -->

- Link what shipped and the demo or artifact that proves it.

Retrospective: [[07 Journal]]
