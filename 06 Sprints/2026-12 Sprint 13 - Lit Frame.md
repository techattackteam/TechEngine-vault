# 2026-12 · Sprint 13: Lit Frame

- **Quarter:** [[2026-Q4]]
- **Dates:** Saturday Dec 12 - Friday Dec 25, 2026. **Closed early on Fri Dec 18**, a week ahead,
  with the goal met on Dec 17 ([[2026-12-18 Sprint 13 Retrospective]]).
- **Epic:** E2 · First renderer, its third sprint ([[Roadmap]]). E2 goes on after this sprint, for
  as long as its showcase needs (Miguel, Dec 8). Hubs: [[Lighting - Design]],
  [[Renderer - Design]] and [[Editor - Design]].

## Sprint goal

E2's lit frame. The scene is lit by the sun and by point and spot lights through ADR-029's
standard material, in an HDR image with exposure and a simple tonemap, and the sky image draws
behind it. The renderer shows what it costs, through a GPU zone per pass and a stats panel.
Camera paths have their brief and their design.

Drafted by S12-D3's `/sprint-prep` and S12-D6 on Dec 8 ([[2026-11 Sprint 12 - Renderer
Groundwork]] § *Sprint 13's cut*), checked by S12-P3 on Dec 9 ([[2026-12-09 09-07 Auto Run]]),
and fitted on Dec 11 ([[2026-12-11 Sprint 12 Retrospective]]). The prep's goal also held the asset
edit path design; Miguel moved it to Sprint 14 at the fit, with the sky's three cards, then brought
L6 and L7 back the same day. L8, the sky as image-based light, stayed for Sprint 14 until Miguel
pulled it forward on Dec 17 as S13-T17.

## Artifact gate

- **Decisions:** [[Lighting - Design]] (S12-D6) for Story A, [[Renderer - Design]] § *The null
  device* for Story B, [[Editor - Design]] § *Background tasks* and [[Content Pipeline - Design]]
  § *A create's progress* for Story C, and [[Renderer - Design]] § *Decided*, *The shared debug
  tooling*, for Story D. Camera paths have no artifact yet, so Story E's cards are Design cards.
- **Day-1 Design card:** none. S12-D6 closed in Sprint 12, so the lighting story is sized.
- **Saved formats (Dec 11):** migration happens only between engine releases (ADR-016 §4, amended
  Dec 11). S13-T2 and S13-T4 rewrite the dev project's files and ship no migration code.
- **Briefs:** Cinematics has none, so S13-D1 runs `/brief cinematics` before S13-D2 designs it.
- **Showcase:** none, because E2 does not end here. `/showcase E2` is owed before the sprint that
  ends it.
- **[[Known Issues]]:** S13-T7 fires D9's trigger, S13-T9 fixes it, and S13-T6 may be the first
  run to report D9's race under TSan. S13-T14 fixes D11. D12 and D13 are not touched; D13 goes
  with the asset edit path.
- **Fired [[Backlog]] entries taken:** the stats panel (S13-T10), the component move (S13-T11),
  both `Startup.tescene` entries (S13-T12), the stale engine shader, `ViewDraw` and
  `beginRenderPass` entries (S13-T1), the window's GL version and the empty packet pool (S13-T6),
  and *Cancel an import* (S13-T9). **Not taken**, at Miguel's call (Dec 11): *No test reads back
  what `GeometryBuffers::place` writes*, and *Export refuses a reference that no file holds*,
  declined for the second sprint. S12-D6 declined *Blended draws are not sorted*.

## Stories & tasks

### Story A: Lighting (Miguel)

From [[Lighting - Design]], cut by S12-D6 as L1 to L8. L1 to L5 are S13-T1 to S13-T5, L6 and L7
are S13-T13 and S13-T14. L8 moved to Sprint 14 at the fit and came back as S13-T17 on Dec 17
(Miguel), when the sprint had a slot left.

- [x] **S13-T1** · The HDR image and GPU zones · P1 · 🟢 Deep · 4-6h ·
  done: each view's colour target is `Rgba16F`, single-sampled, and the forward pass scales by
  the view camera's exposure, 1 / (1.2 × 2^EV100). A final pass applies a simple tonemap and the
  sRGB encode, which leaves `Forward.frag.glsl`, and writes the window or the view's `Rgba8`
  display texture. The card creates `client`'s `TE_PROFILER_GPU_*` macros (ADR-013 §8, amended
  Dec 8), and every pass gets a GPU zone. Whichever of this card and S13-T6 lands second makes
  the null device skip the zones. Its `/card-start` settles the simple curve and the scene view's
  exposure ([[Lighting - Design]] § *Open questions*). Anti-aliasing is E2's final image card's,
  not this one's. *From the Backlog:* `FrameRendererTests` builds `ViewDraw` with designated
  initializers, so a missing field no longer warns; the startup import re-imports each engine
  shader the way *Reload shaders* does, writing only what changed, so a stale `.teshader` is
  caught at startup; and `GlRenderDevice::beginRenderPass` refuses a pass, through a `TE_CHECK`,
  when its target's colour or depth handle no longer resolves. Shows itself: a GPU zone per
  pass. Tests: the exposure factor at EV100 0 and 15, the final pass's output for known HDR
  inputs (`[gpu]`), and a pass refused on a destroyed texture. After S13-T10.
- [x] **S13-T2** · The material's specular value · P2 · 🟠 Moderate · 2-3h ·
  done: `.tematerial` version 2 stores `specular` (`f32`, default 0.5), and the material record
  carries it in the padding at offset 84, so the record stays 96 bytes. Import writes 0.5, and
  the card records whether assimp passes glTF's `KHR_materials_ior` and `KHR_materials_specular`
  through. No migration ships (ADR-016 §4, amended Dec 11): the card rewrites every `.tematerial`
  in `projects/dev` at version 2, those made with *Create Material* included, by a means it
  chooses. The inspector edits the value once the asset edit path exists (Sprint 14). Tests: a
  version 2 file round-trips, and the record's offsets hold. Before S13-T3.
- [x] **S13-T3** · The surface reads the whole standard material · P1 · 🟠 Moderate · 2-3h ·
  done: the forward fragment stage reads every input ADR-029 §7 lists, each beside its factor:
  base colour, the packed occlusion, roughness and metallic map in glTF's channel order, the
  tangent-space normal with the tangent and its sign passed on from the vertex stage, and
  emissive, plus S13-T2's `specular`. One surface function fills one struct of inputs, which the
  light loop reads (ADR-029 §1). It converts glTF's terms there, so the struct holds diffuse
  albedo, F0 and F90, and the lobes never see metallic ([[Lighting - Design]] § *Decided: the
  lit model*). Its `/card-start` settles emissive's unit ([[Lighting - Design]] § *Open
  questions*). New view modes show Base Colour, Roughness, Metallic and Occlusion, and Normals
  shows the mapped normal. Khronos's MetalRoughSpheres, MetalRoughSpheresNoTextures,
  NormalTangentTest and NormalTangentMirrorTest join the dev project as test scenes, each with
  its licence beside it. Shows itself: the view modes. Tests: the view modes seen in a window on
  the Khronos scenes, with captures. After S13-T1 and S13-T2.
- [x] **S13-T4** · The lit model and the sun · P1 · 🟢 Deep · 4-6h ·
  done: the forward fragment stage lights each pixel with the sun through ADR-029's lobes as
  [[Lighting - Design]] writes them: GGX, the height-correlated Smith term, Schlick with
  F0 = 0.08 × specular, Turquin's energy compensation, and Chan's diffuse with its gloss mapping.
  The sun's specular uses its disk, and `DirectionalLight` gains an angular diameter (default
  0.53°); the card rewrites any dev project scene that no longer loads, with no migration
  (ADR-016 §4, amended Dec 11). The DFG table (128², `Rgba16F`, three channels) is rendered at
  startup. A visibility factor of 1 marks where shadows enter, and unlit materials skip the loop.
  Its `/card-start` settles the roughness floor, and which `DirectionalLight` is the sun when a
  scene has none or several. Shows itself: the table's pass has a GPU zone, and the Lit view mode
  shows the result. Tests: the table read back at a few points against a CPU integral (`[gpu]`),
  and a before and after capture of Sponza and of MetalRoughSpheres. After S13-T3.
- [x] **S13-T5** · Local lights · P1 · 🟠 Moderate · 2-3h ·
  done: the packet's point and spot lights go into one light buffer in [[Lighting - Design]]'s
  units (I = Φ / 4π, and a spot's lumens over its cone's solid angle), with Frostbite's windowed
  falloff and squared cone. Every pixel loops over every light, the stand-in that E2b's clusters
  replace. Lights are interpolated by `Entity`, as instances are, and the card's `/card-start`
  settles how a world matrix is interpolated, because a column-wise lerp shrinks a rotating spot
  light's direction ([[Renderer - Design]] § *Open questions*). The renderer stats record counts
  the lights. Tests: the unit conversions and the cone's scale and offset as headless helpers,
  and light interpolation beside the instance cases. After S13-T4 and S13-T10.
- [x] **S13-T13** · Cubemaps in the device · P2 · 🟠 Moderate · 2-3h ·
  done: the device creates `Rgba16F` cubemaps with mips and samples them seamlessly, and a render
  target can name one face and one mip level. Whichever of this card and S13-T6 lands second
  makes the null device keep cubemaps in its slot tables. Tests: a face and a mip rendered and
  read back (`[gpu]`), and the null device's handles and misuse checks headless. Nothing in this
  sprint draws through a cubemap yet; L8 is the first user, in Sprint 14.
- [x] **S13-T14** · `SkyLight` and the sky background · P1 · 🟠 Moderate · 2-3h ·
  done: `SkyLight` in `core/components/`, registered in both apps, names the sky texture and holds
  an intensity scale and *Draw as background* (on). A scene has at most one active `SkyLight`,
  kept the way the main camera is, and extraction puts it in the packet. With the flag on, the
  view draws the image behind the opaque pass, scaled by the intensity and the exposure. The
  background samples the 2D equirect image, because the cube is built by S13-T17, which
  decides whether the background moves to it. It answers *A sun inside the sky image*
  ([[Lighting - Design]] § *Open questions*). [[Known Issues]] D11 is fixed and deleted. Shows
  itself: a GPU zone on the background pass. Tests: the one-active rule, extraction, and D11's
  cut-short file refused. After S13-T1, S13-T11 and S13-B1.
- [x] **S13-T17** · The sky lights the scene · P1 · 🟢 Deep · 4-6h ·
  done: at load and whenever the `SkyLight`'s image changes, the image becomes an `Rgba16F`
  cubemap of at least 256² per face, through `Equirect.glsl`'s `equirectUv`, the one place the
  image's axes are mapped, so the cube and the background agree. Each mip is prefiltered for one
  roughness by filtered importance sampling (32 samples, mip = perceptual roughness × the last
  mip), and the chain stops above 8 × 8. The same work yields 9 cosine-convolved SH coefficients,
  with the paper's z-up mapped to the engine's y-up in one place. In the Lit view mode the
  forward pass adds the sky's ambient term, scaled by the `SkyLight`'s intensity: the specular
  through Fdez-Agüera's split from the DFG table, and the diffuse as albedo × the table's blue ×
  the SH irradiance / π ([[Lighting - Design]] § *The sky*, § *The sky's formulas*). A scene with
  no active `SkyLight` adds no ambient term. An image that holds the sun lights the scene a
  second time beside the sun light; S13-T14 left that to the user, so this card adds no clamp.
  Its `/card-start` settles how the SH coefficients are summed without compute, whether the
  prefilter's shaders join `.terenderer` as the sky background's did, where the surface's
  occlusion applies, whether the background moves to the cube, and whether the paper's Grace
  Cathedral coefficients become a test. Shows itself: a GPU zone on each prefilter pass. Tests:
  the SH of a uniform sky, the SH of a sky lit only from +Y (the axis mapping), and a white
  furnace capture of spheres from smooth to rough under a uniform grey sky, against a numerical
  integral of the lobes. After S13-T4, S13-T13 and S13-T14.

### Story B: The null device (Miguel)

From [[Renderer - Design]] § *The null device*, card 3 of S12-D4's cut. Cards 1 and 2 landed in
Sprint 12 as S12-T16 and S12-T17.

- [x] **S13-T6** · The null device · P2 · 🟢 Deep · 4-6h · **finishing Fri Dec 18**, after the
  rollover and before Sprint 14 opens ·
  done: the null device, by [[Renderer - Design]] § *The null device*. `ClientApp`, `EditorApp`
  and `RuntimeApp` take GL or null in their constructors and pass it to `Client::start`, and both
  exes pass GL. A null client opens its window on the null platform and loads no GL.
  `ImGuiBridge` skips ImGui's OpenGL backend on a null client. `RecordingImGuiHook` stops
  querying GL, and its context check moves into the contract case `RenderThreadTests.cpp:37`. The
  52 cases in [[B3 - Build & Testing Notes]] § *The interim* run on the null device and lose
  `[gpu]`, and that table records it. The window cases that use no GL run on the null platform
  and lose `[gpu]` too, which closes the window's GL-version entry. Whichever of this card and
  S13-T1 or S13-T10 lands second adds the null device's half of their clauses. Tests: the null
  device's handles, misuse checks and 60 Hz frames, and a headless `ClientApp` case showing that
  an empty packet pool holds no upload back (`exchangeUploads()` runs before `acquirePacket()` in
  `ClientApp::publishFrame`). The 52 cases will run on Windows and under TSan for the first time,
  so expect failures nobody has seen, [[Known Issues]] D9's race among them; each one is fixed or
  logged, never tagged `[gpu]` again to hide it. After S13-T11, because both touch `EditorApp.cpp`
  and `RuntimeApp.cpp`.

### Story C: Background tasks

From [[Editor - Design]] § *Background tasks* and [[Content Pipeline - Design]] § *A create's
progress*, S12-D5's cut.

- [x] **S13-T7** · Background tasks report their progress · P3 · 🤖 Claude · 4-6h ·
  done: `BackgroundTasks` in `apps/editor/src/edit/tasks/` holds one entry per running job,
  written from any thread and copied by main each frame, and it replaces
  `EditorApp::m_importBatches`: `shutdown()` waits on its batches, and `DeleteAssetsCommand` asks
  it whether a task runs. Model, mesh and sky creates register a task and report the steps of
  [[Content Pipeline - Design]] § *A create's progress*, assimp's read through a
  `ProgressHandler`. A report from another thread wakes main once until main copies the board.
  Nothing draws it yet. Tests: an entry goes from running to done, or to failed with its error;
  two reports before a copy wake main once; a delete is refused while a task runs and accepted
  after it ends; and a model create of a fixture reports each step in order and ends at a full
  bar. It fires [[Known Issues]] D9's trigger; S13-T9 fixes it. **Not before S13-T11 is in
  Done**: a fire before that leaves it in To Do.
- [x] **S13-T8** · The task toasts and the Background Tasks window · P3 · 🟠 Moderate · 2-3h ·
  done: the toasts, the "+N more" line, the *Window* menu and the *Background Tasks* window, by
  [[Editor - Design]] § *The task toasts and window*. Tests, in `edit/`: the three oldest tasks
  get toasts and the rest are counted, the next oldest moves up when a toast closes, a done entry
  is removed 3 seconds after main first drew it, and a failed one stays until it is dismissed.
  Miguel's windowed check, on a Sponza create and on four creates at once. After S13-T7.
- [x] **S13-T9** · Cancel a background task · P3 · 🟠 Moderate · 5-7h · **finishing Fri Dec 18**,
  after S13-T6 and before Sprint 14 opens ·
  done: **the states (added Dec 16, Miguel):** `TaskState`
  (`apps/editor/src/edit/tasks/BackgroundTasks.hpp:14`) becomes `Submitting`, `Running`,
  `Cancelling`, `Succeeded`, `Failed` and `Cancelled`, owned by `BackgroundTasks`, whose one move
  function refuses a move that [[Editor - Design]] § *The task states* does not list. An entry
  stays `Submitting` until `start()` stores its batch. A `finish()` that arrives first is held and
  applied then, so neither `remove()` nor the shutdown wait can see an entry without its batch
  ([[2026-12-16 TechEngine Code and Architecture Review#R06 Job lifetime versus notification lifetime|Review R06]]).
  `isRunning()` counts every task that has not ended, and `TaskList` and the task widget ask the
  task whether it has ended. A toast's visibility stays the task list's own, apart from the
  task's state. **The cancel:** each toast and window row of a running task has a cancel button. A report
  returns whether the task goes on, and a cancelled create removes its claimed folder and ends as
  cancelled through `ProjectError::ImportCancelled`. A cancel during *Reading* takes effect when
  assimp's `ReadFile` returns, before the folder is claimed, because assimp 6.0.5 discards
  `ProgressHandler::Update`'s return (Miguel, Dec 18, at `/card-start`).
  A cancelling toast reads *Cancelling* with no button, and a cancelled one reads *Cancelled* and
  closes after 3 seconds, as *Done* does. Closing the editor cancels every task before it waits,
  so the close waits at most for the read in progress, not for the whole create. [[Known Issues]] D9 is fixed
  by its decided fix and deleted. Tests: an entry is submitting while `start()` registers it and
  running once `start()` returns; a job that finishes before `start()` stores its batch is still
  waited on; an ended task refuses a second end; a cancel during the read and one during the
  encode both leave no folder; a cancel after the last report ends as succeeded; the close
  cancels a running create, run under TSan once S13-T6 has merged. *Re-weighed at `/card-start`
  (Dec 18): 5-7h, from the states, 10 report sites, the D9 fix and the toast states.* After
  S13-T8 and S13-T6.

### Story D: The renderer shows its cost (🤖 Claude)

- [x] **S13-T10** · The renderer's stats panel and GL debug groups · P1 · 🤖 Claude · 2-3h ·
  done: render fills a stats record each frame (draw commands, instances, triangles and lights),
  and the editor's *Renderer* panel shows it in its *Debug* section. FPS and frame time already
  reach main through `Client::renderTiming`, so only the counts are new. Each pass and buffer gets
  a GL debug group or an object label through the device, so an Nsight capture names them;
  whichever of this card and S13-T6 lands second makes the null device ignore them. By
  [[Renderer - Design]] § *Decided*, *The shared debug tooling*. Whether the counts are per frame
  or per view, and whether they ride on `core`'s `RenderTiming`, are the card's decisions, listed
  in the PR. Tests: the record counts a known packet's commands, instances and triangles. *From
  the Backlog.* **Merges before S13-T1 starts**, because both change `FrameRenderer`, so its PR
  needs a fast review. **The lane takes it on an extra fire on Fri Dec 11** (Miguel, Dec 11), so
  its PR is ready for review before S13-T1.

### Story E: Camera paths (Miguel)

- [x] **S13-D1** · Cinematics brief · P1 · 🟡 Light · 1-2h ·
  done: `/brief cinematics` writes the brief in `01 Product/Capabilities/` from the
  [[Capability Map]] § *Cinematics*, with Miguel as product owner. Before S13-D2.
- [x] **S13-D2** · Design camera paths · P1 · 🟠 Moderate · 2-3h ·
  done: a new cinematics design note decides how playback starts in the runtime and whether a
  path's keys are child entities ([[Capability Map]] § *Cinematics*, *Open*), then the path's
  component, its interpolation, the timeline panel and the line the scene view draws. Unity's
  Timeline and Unreal's Sequencer are the baseline. It cuts T9's build cards for a later sprint.
  After S13-D1.

### Story F: The lane's cards (🤖 Auto)

- [x] **S13-T11** · Move every core component into `core/components/` · P2 · 🤖 Auto ·
  done: `Transform`, `Name` and `Hierarchy` (`scene/components/`), `Camera` (`camera/`), the
  three lights (`light/`) and `MeshRenderer` (`mesh/`) move to
  `include/TechEngine/core/components/`, and their `.cpp` files to `src/components/`. The emptied
  `scene/components/`, `camera/` and `light/` folders go, and [[Editor - Design]]'s path for
  `Name` follows. It is a mechanical move: about 157 include lines in 69 files, plus the CMake
  source lists. **The first scheduled fire, Mon Dec 14 at 09:07**, before any of Miguel's
  branches exist; S13-T10 takes an extra fire on Fri Dec 11 before it (Miguel, Dec 11). *From the Backlog (Miguel, Dec 6).*
- [x] **S13-T12** · The startup load opens an existing `Startup.tescene` · P2 · 🤖 Auto ·
  done: when the startup load adopts an indexed `Startup.tescene`, it loads the file and makes it
  the open scene file, as it does for a created one, and [[Editor - Design]]'s row *A created
  startup scene is loaded back* drops its "adopted" clause. When a `Startup.tescene` exists that
  the index skipped, `requireNewAssetPath` no longer stops the editor through `TE_CHECK`: it logs
  an error, and the editor opens an empty scene with no scene file, as a created scene that does
  not load back does. Tests: an adopted file opens with its entities and saves, and an unindexed
  file logs and opens empty. *From the Backlog: both `Startup.tescene` entries.* **Not before
  S13-T11 is in Done**: a fire before that leaves it in To Do.

### Story G: Prepare Sprint 14 (standing)

- [x] **S13-D3** · Prepare Sprint 14 · P1 · 🟠 Moderate · 2-3h · **ran Fri Dec 18** with the Q1
  `/product-review`, and wrote [[2026-12 Sprint 14 - Camera Paths and E2 Gates]] directly ·
  done: `/sprint-prep` wrote Sprint 14's goal and draft cut into this sprint note. The cut carries
  what this fit moved: the asset edit path design, which is the [[Backlog]]'s *Design the asset
  edit path* (Miguel, Dec 11). L8 left the carry when it came back as S13-T17 (Dec 17); the cut
  carries S13-T17 only if it has not finished. It runs in week 2, Tuesday to Thursday, so a
  weekday fire follows it: planned for **Tue Dec 22**, because Dec 24 is Christmas Eve.
- [ ] **S13-P1** · Check Sprint 14's cut · P2 · 🤖 Auto · report-only · **dropped Dec 18**: the
  prep and the fit ran in one session, so no fire came between them ·
  done: a run report reads Sprint 14's cut in this note against the design notes, the code, the
  [[Backlog]] and [[Known Issues]], and lists what the cut missed: *Decided* rows the goal
  consumes with no card, open questions that block a card, fired Backlog entries the cut neither
  took nor declined, Known Issues that touch a card, `done:` clauses with no referent, and
  candidate 🤖 Claude features. It decides nothing. **Not before S13-D3 is in Done**: a fire
  before that leaves it in To Do.

### Story H: Defects (🤖 Auto)

Added mid-sprint on Dec 16 from
[[2026-12-16 TechEngine Code and Architecture Review#R03 Selection order changes world transforms|Review R03]],
at Miguel's call. It displaces one free afternoon sweep fire, not one of Miguel's cards.

- [x] **S13-B1** · A world edit of a parent and its child depends on the click order · P2 ·
  🤖 Auto ·
  done: a World-mode `Transform` edit over a selection that holds an entity and its descendant
  leaves every selected entity at the typed world value on the edited axis, with the world values
  it had before the edit on its other axes, whatever order the entities were clicked in. Today a
  parent at world X 0 and an unrotated, unit-scale child at X 2, selected child first and set to
  X 10, end with the child at 20: `SetWorldAxisCommand::apply` walks the selection in click order,
  and each `setWorld` moves the subtree at once
  (`apps/editor/src/edit/scene/InspectorCommands.cpp:354-391`,
  `engine/core/src/components/Transform.cpp:41-53`), while the selection keeps click order
  (`apps/editor/src/ui/panels/HierarchyPanel.cpp:148`). Found by reading the code, not reproduced
  in a window. The gizmo's relative move of the topmost selection is not part of it. Tests, in
  `apps/editor/tests/edit/scene/InspectorCommandsTests.cpp`: both click orders of a parent and
  its child, a three-level chain selected bottom-up, the axes left untouched, and one
  `LocalTransformRecord` per changed entity holding its local values from before the edit. It
  changes `InspectorCommands.cpp`, which the Backlog's *The editor keeps one flagged component
  per scene* also changes if S13-T14 takes it, so **it runs before S13-T14 starts**.

### Story I: A refused command (🤖 Claude)

Pulled mid-sprint on Dec 16 at Miguel's call, from the [[Backlog]]'s *A command the simulation
refuses leaves its panel waiting*, which this card replaces
([[2026-12-16 TechEngine Code and Architecture Review#R08 Rejected commands leave unanswered requests|Review R08]]).
Miguel's triage counts it a direct fix: submission errors reach their callers. It uses lane
time, so none of Miguel's cards moves.

- [x] **S13-T15** · A refused command reaches the panel that sent it · P3 · 🤖 Claude · 2-3h ·
  done: `EditorCommands` returns the command queue's `std::error_code` to its caller instead of
  only logging it, and a panel waits for an answer only after its command was accepted. Today the
  queue refuses a command when it is full (256) or closed (`engine/app/src/CommandQueue.cpp:13-24`),
  and `EditorCommands::submit` only logs it (`apps/editor/src/edit/EditorCommands.cpp:122-127`).
  The hierarchy has already raised its selection sequence, so it ignores every later snapshot's
  selection until the next click (`apps/editor/src/ui/panels/HierarchyPanel.cpp:113-119`,
  `:171-174`). The delete dialog shows *Finding the files that use it...* with Delete disabled
  until it is cancelled (`AssetBrowserPanel.cpp:538-543`, `:562-566`). After this card, a refused
  selection leaves the hierarchy on the selection the session last confirmed, and a refused
  preview does not leave the dialog waiting. What each panel shows on a refusal is the card's
  decision, listed in the PR and recorded in [[Editor - Design]] § *Commands and the idle
  simulation*. **Not in it:** a create whose refresh is refused (R07), which belongs to the
  Backlog's *Design the editor operation lifecycle*. Tests: a refused selection and a refused
  preview, through a closed or a full queue; the hierarchy then adopts the next snapshot without a
  second click, and the dialog leaves its waiting line. **It stays out of `EditorApp.cpp`
  (S13-T6) and the import commands and task board (S13-T9).**

### Story J: A request of the wrong type (🤖 Auto)

Added mid-sprint on Dec 16 at Miguel's call, from the [[Backlog]]'s *An id that names an asset
of another type stops the process*
([[2026-12-16 TechEngine Code and Architecture Review#R05 Cache history changes type validation|Review R05]]).
Miguel's triage counts it a direct fix. It uses lane time, so none of Miguel's cards moves.

- [x] **S13-T16** · A typed request for an asset of another type fails the same way, loaded or
  not · P3 · 🤖 Auto ·
  done: a `ResourceCache::request<T>` for an id whose file holds another type returns
  `ReadError::BadMagic`, the code a reload already returns when an asset's kind changed, whether
  or not the asset is already loaded, and nothing stops on `TE_CHECK`. Not loaded yet: the load
  ends `Failed` with `BadMagic`, and the loading phase returns it, where today the load job stops
  on `TE_CHECK` (`engine/core/src/resources/ResourceCache.cpp:346`). Already loaded as another
  type: the request returns `BadMagic` and acquires nothing, where today a cache hit takes it
  without a check (`:76-82`) and the first `resolve` stops (`:133`). `resolve<T>` keeps its
  `TE_CHECK`, because a handle resolved as the wrong type is still a programming error
  ([[Resources - Design]] § *The cache as built*). So a renderer settings id that names a mesh
  ends in the error `EditorApp` already logs (`apps/editor/src/EditorApp.cpp:214-221`). **Not in
  it:** a hit on an entry whose type is not known yet, because only a dependency requested it,
  and export's check of a settings asset's type; both moved to the Backlog's *Design the
  resource lifecycle and its dependency contracts*. Tests, headless, in
  `engine/core/tests/resources/ResourceCacheTests.cpp`: a typed request for an asset of another
  type, cold and warm, returns `BadMagic` and leaves the acquire counts as they were; a request of
  the right type still acquires. [[Resources - Design]] § *The cache as built* gains the rule. It
  changes only `engine/core/src/resources/` and its tests, which no attended card in this sprint
  touches.

**Sprint 13's order:** S13-T11 → S13-T12, S13-T7 and S13-T6. S13-T10 → S13-T1. S13-T1 and S13-T2
→ S13-T3 → S13-T4 → S13-T5, and S13-T10 → S13-T5. S13-T7 → S13-T8 → S13-T9, and S13-T6 → S13-T9.
S13-T1 and S13-T11 → S13-T14. S13-D1 → S13-D2. S13-D3 → S13-P1. S13-B1 → S13-T14. S13-T4, S13-T13
and S13-T14 → S13-T17.

## 🤖 Lanes

- 🤖 Claude features: S13-T10 (the stats panel, which gates the lighting story) and S13-T7
  (background tasks). Both were Miguel's picks on Dec 8. S13-T13 stays Miguel's, because the lane cannot run its
  `[gpu]` readback test. S13-T2 was a candidate; it stays
  Miguel's, because the week's lane PRs are already at four. S13-T15 (a refused command) was
  pulled on Dec 16 (Miguel), for week 2.
- 🤖 Auto cards: S13-T11 and S13-T12, and S13-P1 (report-only). S13-B1 was added on Dec 16
  (Miguel), for a free fire before S13-T14 starts; Miguel then had it built in the attended
  session the same day (#277), so the lane does not take it. It adds one PR in week 2, about 15
  minutes of review. S13-T16 (a request of the
  wrong type) was added the same day (Miguel), on a free fire, and takes another sweep's place.
- Standing prep: S13-D3 (Tue Dec 22), then S13-P1 on the next fire.
- PR load: four PR-producing lane cards, all ready in week 1, under the limit of about five a
  week. Sweeps fill the free fires. Review costs about 2h, mostly S13-T10's and S13-T7's. Week
  2 adds S13-B1, S13-T15 and S13-T16 (Dec 16): three PRs, about 1h15 of review together, still
  under the weekly limit.
- **Lane status:** enabled. It still owes its paste ([[Autonomous Lane - Routine Prompt]]
  § *Routine configuration*), so S13-T7, S13-T12 and S13-P1 rely on their own text to wait.

## Definition of Done

- [ ] A dev project scene is lit by the sun and by point and spot lights through the standard
  material, with before and after captures of Sponza and MetalRoughSpheres (S13-T4, S13-T5).
  **Half met:** the lighting landed (#270, #273, #283), but only "after" views were seen in the
  editor, and no capture was taken or committed.
- [x] Every pass has a GPU zone, and the *Renderer* panel shows the stats record (S13-T1,
  S13-T10). The panel: Dec 11, `d8887e32`, #266. The zones: Dec 11, `ea44f329`, #267, in the
  code; no Tracy capture of them has been seen yet.
- [x] The scene view draws the sky image behind the scene from a `SkyLight` (S13-T14), and the
  device creates and renders into cubemaps (S13-T13). The cubemaps: Dec 16, `f1315f3b`, #278.
  The background: Dec 17, `0bbd3f1e`, #282, seen in the editor at EV 0.
- [x] The 52 cases run on the null device without `[gpu]` (S13-T6). Dec 18, `19efd551`, #286: 61
  cases moved and 4 window cases folded into their null twins, so `[gpu]` holds 86, down from 151.
- [x] The cinematics brief and the camera paths design exist (S13-D1, S13-D2). Dec 17:
  [[Cinematics - Brief]] and [[Cinematics - Design]], with T9 cut into five cards (T9-1 to T9-5).
- [x] Every 🤖 Claude PR's *Decisions I took* list is accepted or reversed, and the reversals are
  counted for the retro. S13-T10: Dec 11, `d8887e32`, #266, one reversed. S13-T7: Dec 15,
  `4992a1c5`, #274, all eleven accepted as merged. S13-T15: Dec 17, `ca14a26`, #279, all five accepted as merged.
- [ ] Sprint 14's draft cut is in this note (S13-D3), and S13-P1's check has run on it. **Half
  met:** the prep ran on Dec 18 into Sprint 14's own note, and S13-P1 was dropped.

## Capacity note

Miguel's cards: 3 🟢, 9 🟠 and 1 🟡, about 8 slots, plus about 2h of lane review. S13-T13
and S13-T14 came back from Sprint 14 at Miguel's call (Dec 11), adding about one slot. S13-T1
was retagged from 🟠 to 🟢 at its `/card-start` (Dec 11): it folds in three Backlog entries, two
decisions its `/card-start` settled and a tonemap choice, and it rewrites the frame renderer's
test harness. That adds about half a slot, which the drop order below absorbs.

- **The first weekend is lost:** Sat Dec 12 is kart maintenance and Sun Dec 13 is karting. The
  first work day is **Mon Dec 14**.
- **Planned as a normal sprint, at Miguel's call (Dec 11):** week 2 most likely has one weekend
  deep day, and Christmas Eve and Day (Dec 24-25) are probably off. Whatever does not finish
  moves to Sprint 14.
- **Fri Dec 11, before the sprint:** S13-D1 and S13-D2 touch only the vault, so they can run
  today and leave Monday's tree free for S13-T11.
- **Drop order:** S13-T17, back to Sprint 14, then S13-T9, then S13-T8, then S13-T13, then S13-D2. S13-T13 has no user until
  L8, so it can wait for Sprint 14 with it. *Proposed at the fit; Miguel reorders.*
- **Suggested order:** Dec 11, S13-D1 and S13-D2. Mon Dec 14, merge S13-T11, then S13-T2.
  Tue Dec 15, review S13-T10 and S13-T12. Thu Dec 17, S13-T6. Fri Dec 18, S13-T1. Dec 19 or 20,
  S13-T3 and S13-T4. Mon Dec 21, S13-T5. Tue Dec 22, S13-D3. Then S13-T14, S13-T13, S13-T8 and
  S13-T9 as time allows.
- **A slot opened on Dec 17:** L8 (the sky lights the scene) came forward as S13-T17 (Miguel),
  after S13-T4, S13-T13 and S13-T14. It adds one 🟢 slot, and it is the first card to drop.

## Sprint review (end)

Closed early on Fri Dec 18: the goal was met on Dec 17 (S13-T14 and S13-T17), and 19 of 22 cards
had closed at the rollover. The full Done entries, with their decisions and retro notes, were folded into the lines
below on Dec 18; the design notes they link hold the decisions.

- **S13-T10** · #266 (`d8887e32`), Dec 11: the renderer's stats panel and GL debug groups
  (🤖 Claude), one decision reversed.
- **S13-T1** · #267 (`ea44f329`), Dec 11: the HDR image, a final pass with a simple tonemap, and
  GPU zones per pass ([[Lighting - Design]] § *The image*).
- **S13-T2** · #268 (`2ee67649`), Dec 12: `.tematerial` version 2 stores `specular`.
- **S13-T3** · #269 (`98ce54e6`), Dec 12: the surface reads the whole standard material, with
  data view modes; twelve pipelines after a mirrored double-sided fix.
- **S13-T4** · #270 (`180dc00a`), Dec 12: the lit model and the sun, with the DFG table.
- **S13-T11** · #271 (`e8a7ad1b`), Dec 14: every core component in `core/components/` (🤖 Auto).
- **S13-T12** · #272 (`38420b81`), Dec 14: an adopted `Startup.tescene` opens (🤖 Auto).
- **S13-T5** · #273 (`ef5c069e`), Dec 14: point and spot lights through one light buffer.
- **S13-T7** · #274 (`4992a1c5`), Dec 15: background tasks report their progress (🤖 Claude),
  eleven decisions accepted.
- **S13-T8** · #275 (`b6f70cba`), Dec 15: task toasts and the *Background Tasks* window, checked
  in a window on a Bistro create and five creates at once.
- **S13-B1** · #277 (`952ae7b9`), Dec 16: a world edit of a parent and child no longer depends on
  the click order, built attended.
- **S13-T13** · #278 (`f1315f3b`), Dec 16: cubemaps in the device; review caught six defects.
- **S13-D1** · vault `3498912`, Dec 17: [[Cinematics - Brief]].
- **S13-D2** · vault `3498912`, Dec 17: [[Cinematics - Design]], with T9 cut into five cards.
- **S13-T15** · #279 (`ca14a26`), Dec 17: a refused command reaches its panel (🤖 Claude), five
  decisions accepted.
- **S13-T16** · #280 (`980c34f`), Dec 17: a typed request for another type returns `BadMagic`,
  cold or warm (🤖 Auto).
- **S13-T14** · #282 (`0bbd3f1e`), Dec 17: `SkyLight`, the sky background and the shared
  one-per-scene flag; [[Known Issues]] D11 deleted. Seen in the editor at EV 0.
- **S13-T17** · #283 (`7a282c67`), Dec 17: the sky lights the scene through a prefiltered cube
  and SH.
- **S13-D3** · Dec 18: Sprint 14's note, written with the Q1 2027 `/product-review`.
- **S13-T9** · #285 (`b1f412d5`), Dec 18: cancel a background task, on a board that owns six task
  states; [[Known Issues]] D9 fixed and deleted. Story C is done.
  - **One clause had no referent:** "`ProgressHandler::Update` stops assimp's read". assimp 6.0.5
    discards that return, so a cancel during *Reading* takes effect when `ReadFile` returns
    ([[Content Pipeline - Design]] § *A create's progress*). `/card-start` also settled the move
    table ([[Editor - Design]] § *The task states*) and D9's fix, and re-weighed the card from
    2-3h to 5-7h.
  - **Review caught before merge:** a `start()` that deadlocked on its own lock; `report()`
    refusing a submitting task, which would have cancelled creates at random; every cancelling
    task ending as cancelled whatever its job returned; a cancelled create running on into the
    success path, where the sky read an empty `records`; a merged mesh leaving its folder; and
    the missing cancel button. `~EditorApp`'s own `cancelAll()` was added after the last review.
  - **Unverified:** the close-cancels case at `EditorApp` level waits for S13-T6 to run under
    TSan, and no windowed cancel of a large create is recorded.
  - *Retro:* it merged before S13-T6, against the order. The states were split into an S13-T18
    and folded back the same day, because the split rode inside an "accept all four". The squashed
    commit reads "Cancel background task", with no card ID, and the PR has no review conversation
    and no *Verification* section, so this entry comes from the session, the PR and the diff.
- **S13-T6** · #286 (`19efd551`), Dec 18: the null device; 65 cases leave `[gpu]` and run on
  Windows and under TSan. Story B is done. Built by Claude in session at Miguel's call, so the
  entry comes from the session, the PR and the diff; the PR has no review conversation.
  - **Three calls landed against [[Renderer - Design]] § *The null device*, recorded there:** the
    checks moved out of `GlRenderDevice` into one `RenderObjects` that both devices own, rather
    than a second copy; `ImGuiBridge` stands in for ImGui's OpenGL texture protocol instead of
    skipping it, because without `RendererHasTextures` main's first `NewFrame` asserts; and a
    null client runs no ImGui GLFW backend, because on Windows it subclasses a Win32 window that
    GLFW's null platform does not have.
  - **First CI run red on both Windows legs** (Linux green): every null editor case hit the GLFW
    backend's `PrevWndProc` assert. In Debug the assert's dialog hung 25 cases, and the stuck
    processes then failed 708 later cases at launch with `0xc0000142`. Fixed in the PR's second
    commit, and that head ran green on every leg.
  - **Clauses that changed shape:** four of the eight window cases already had null twins from
    S12-T16, so they were folded into them; `WindowTests.cpp` "event waiting returns" stays
    native and `[gpu]`, because on the null platform `waitEvents` returns at once. The empty
    packet pool case had no test exe to live in, so `TechEngineClientappTests` was added, with
    `ClientAppTestAccess`.
  - *Retro:* the squashed commit reads "Adde null device", with no card ID, as S13-T9's did.
- **Dropped:** S13-P1.
- **The demo:** Sponza and MetalRoughSpheres seen lit in the editor at S13-T5, and the sky seen
  behind the scene at S13-T14. No before-and-after capture exists.

Retrospective: [[2026-12-18 Sprint 13 Retrospective]]
