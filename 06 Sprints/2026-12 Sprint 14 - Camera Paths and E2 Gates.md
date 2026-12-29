# 2026-12 · Sprint 14: Camera Paths and E2 Gates

- **Quarter:** [[2027-Q1]] *(crosses in from [[2026-Q4]])*
- **Dates:** Saturday Dec 19, 2026 - Friday Jan 1, 2027. **Closed early on Tue Dec 29**, with the goal
  met on Dec 24 ([[2026-12-29 Sprint 14 Retrospective]]).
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
  answered inside `S14-D1` and closed by `S14-T10` (#306). **D9** closed with S13-T9 (verify at Sprint 13 close). **D12** is
  untouched. **D16** is in play for `S14-T1`, which adds `CameraPath` and `CameraPathKey`: a
  `Startup.tescene` saved with a path on its branch and opened on a branch without those
  components loses their blocks at the next save (D16's third trigger). Do not carry an
  uncommitted `Startup.tescene` holding a path to a branch without `S14-T1` (Dec 18).
- **[[Backlog]] entries pulled (5):** *Design the asset edit path* (`S14-D1`, carried from
  Sprint 13), *Textures have no debug names* (`S14-T6`), *The scene view's exposure is invisible*
  (`S14-T7`), *Rules across two fields of a component* paired with [[Lighting - Design]]'s R18
  open question (`S14-T8`, fired by S13-T5), and *`Scene` has no tree-order walk* (`S14-T9`,
  fired).
- **Mid-sprint addition (Dec 20):** Story F. `/triage` moved *more than one scene* from T8
  (alongside E3) to a new rung, **T10**, alongside E2 ([[Capability Map]] § *Editor*,
  [[Editor - Brief]] § *Decided*). Miguel added it to this sprint the same day. Only its Design
  card `S14-D4` is sized; its build cards stay unsized until it closes. It pulls the Backlog's
  *Create a scene from the browser*.
- **Prep check (Dec 19):** run by hand in an attended session in place of the dropped S13-P1,
  against engine `e81081ba` (#284 merged) and the vault after `S14-D1`. It decides nothing, and
  no build was run. Every *Decided* row in [[Cinematics - Design]] and every row `S14-D1` added
  to [[Editor - Design]] has a card. No open question blocks a card. What it found:
  - **`S14-T5` is partly done.** #284 already stores `CameraPathKey::easing` and shows it in the
    Inspector as a number from 0 to 3. What remains is the remapping, the Timeline tooltips and
    maybe a dropdown, once Miguel accepts #284's `easing` decision.
  - **`S14-T2` drops a design condition.** [[Cinematics - Design]] blends the camera only when
    both packets name the same main camera entity; the card's `done:` does not say so, so a
    camera switch would still blend. T2 also answers the camera half of [[Renderer - Design]]
    § *Open questions*, *How a mesh's world matrix is interpolated* (R17), and does not narrow it.
  - **Fired [[Backlog]] entries neither taken nor declined:** *Component registration still
    takes its tag* (fired Dec 17), *No test reads back what `GeometryBuffers::place` writes*
    (declined twice), *Blended draws are not sorted* (fired Dec 12), *Export refuses a reference
    that no file holds* (declined twice), and five older entries fired in October and November
    and never re-armed (the clang-format include order, import's untested paths, entity names in
    log lines, the citation checker, commas in test names). Their evidence was not re-checked.
  - **[[Known Issues]] D12** has been untouched since Nov 14, past the three-sprint rule, so it
    is owed a card or a deletion. Nothing in this sprint reaches it.
  - **Lane candidates:** the `GeometryBuffers` read-back test (move `runOnContext` into
    `tests/support`, add `readBuffer`) and the registration tag alignment.
  - The Backlog entries and D12 are for `S14-D3`'s grooming; the `S14-T2` points are for its
    `/card-start`.

## Stories & tasks

### Story A: Asset edit path and transactions (Miguel)

Carried from Sprint 13's fit (Dec 11) and expanded on Dec 16 to cover edit transactions, history
and GPU replacement commit/rollback ([[2026-12-16 TechEngine Code and Architecture Review]] R10,
R15, R16) and [[Known Issues]] D13.

- [x] **S14-D1** · Design the asset edit path and edit transactions · P1 · 🟢 Deep · 4-6h ·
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

### Story A2: Live asset editing in the inspector (cut by S14-D1)

Cut from `S14-D1` ([[Editor - Design]] § *Asset edit path*, § *Edit transactions and unsaved
assets*, § *GPU replacement and D13*). Pull the first cards into Sprint 14 as holiday capacity
allows, or carry the rest into Sprint 15.

- [x] **S14-T10** · Cache copy-and-swap, D13 guard and R10 GPU commit · P1 · 🟠 Moderate · 2-3h ·
  **done 2026-12-23**, #306 (`78e2fb22`) ·
  done: `ResourceCache` gains an in-memory payload replacement helper matching `publishReload`
  (clone/accept new payload, cycle-checked dependency swap in slot order, `retirePayload`,
  `recordUpload`); `addEntryDependency` refuses uploaded types (closing [[Known Issues]] D13);
  `GpuCopies` upload handlers return `std::error_code` and `GpuCopies::apply` swaps/retires only
  on success, and `uploadMaterial` does not free the previous copy's live `materialRecord` on a
  failed write (R10). Tests (headless): replace payload with in-flight upload token keeps old
  payload alive until `finishUploads`, cyclic dependency rejected leaving old payload intact,
  `addEntryDependency` refuses uploaded type, `NullRenderDevice` / `GpuCopies` failed texture and
  material replacements preserve the previous GPU copy and bindings while acknowledging the upload
  token.
- [x] **S14-T11** · `EditTransaction`, shared command helper and dirty asset tracking · P1 ·
  🟠 Moderate · 2-3h · **done 2026-12-24**, #307 (`dfb2ad20`) ·
  done: `EditSession` gains `EditTransaction` (`begin`, `record`, `commit`, `rollback`) plus a
  `ResourceId`-keyed dirty-asset set separate from `editRevision` / `savedRevision`, and asset
  undo records keyed by `ResourceId`; common live-entity checks and record-on-change move into a
  shared helper in `apps/editor/src/edit/scene/` (R15); every command that records does it inside
  one transaction, including `ComponentFlag` switches and `MeshRenderer::rebuildSlots` (capturing
  dropped slot overrides) (R16). Tests (headless): transaction commit groups multiple records,
  rollback discards partial records, `rebuildSlots` preserves dropped override info in the record,
  dirty-asset set tracks save/unsaved independently of the scene revision. *Recording entity create
  and destroy moved to `S14-T24` on Dec 24 (Miguel, at `/card-start`).*
- [x] **S14-T24** · Record entity create, destroy and reparent · P3 · 🟢 Deep · 4-6h ·
  split from `S14-T11` on Dec 24 · **done 2026-12-24**, #310 (`7ddeb618`), which completes Story A2 ·
  done: every command that changes the scene with no record today leaves one, inside its
  transaction: `CreateEntityCommand`, `DestroyEntityCommand`, `ReparentEntityCommand`,
  `PlaceModelCommand`, `AddCameraPathKeyCommand` and `UpdateCameraPathKeyCommand`;
  `SceneEdit::markChanged`, `S14-T11`'s stand-in for a change with no record, is gone; a model that
  is refused half-way leaves no record. Tests (headless): each command's record holds what it
  replaced, a destroyed subtree's record holds every entity in it, and a refused place model
  records nothing. **Settled Dec 24 (Miguel, at `/card-start`)**, both in [[Editor - Design]]
  § *Decided*: a destroy leaves one record per entity, children first, with the full references its
  components held, and `DeleteAssetsCommand` leaves no record. After `S14-T11`, and before T8 builds undo ([[Roadmap]]): nothing reads these records until then, so it
  can carry past this sprint.
- [x] **S14-T12** · Live `Material` and `.terenderer` editing in the Inspector · P1 · 🟢 Deep ·
  4-6h · **done 2026-12-24**, #308 (`c4dcfeb9`) ·
  done: selecting a `Material` or `RendererSettings` asset in the asset browser displays its
  fields in the Inspector (reusing `FieldVisitor` / drawers); edits send `ResourceId`-keyed
  commands through `EditorCommands` that replace the payload via `S14-T10`, update the live scene
  view with no recompile/reload, record undo via `S14-T11`, and mark the asset dirty; Save (and
  the close prompt) writes dirty assets back to their indexed paths and clears them only on
  success. Tests (headless): `Material` scalar and texture-slot edits swap payload and
  dependencies in slot order, `.terenderer` tonemap edit updates payload and marks asset dirty,
  save writes asset and clears dirty flag only on success, failed edit rolls back cleanly.
  **Settled Dec 24 (Miguel)**, both found by `S14-T11`'s review and recorded in
  [[Editor - Design]] § *Decided*: an Inspector drag is one undo step, for component and asset
  fields, and deleting an asset removes it from the unsaved set. Tests (headless): the frames of an
  asset drag leave one record with the value from before the drag, a deleted unsaved asset leaves the
  unsaved set, and one whose delete failed stays in it.
  **Also in this card (Miguel, Dec 24, `/card-start`)**: a project-owned settings file for the dev
  project, because its `project.toml` names the engine's own; and the renderer fix that "no
  recompile" needs, because today every settings upload rebuilds all the shaders
  ([[Renderer - Design]] § *Decided*). Test (headless): a settings upload with the same shaders does not raise the
  shader generation. The 4-6h estimate predates both. After `S14-T10` and `S14-T11`.
- [x] **S14-T13** · GL sampler-object pool and live `TextureSampler` editing · P2 · 🟠 Moderate ·
  2-3h ·
  done: `GlRenderDevice` keeps a small sampler-object pool covering `TextureSampler` (`wrapU`,
  `wrapV`, `filter`, 18 combinations) and creates bindless handles via
  `glGetTextureSamplerHandleARB` instead of `glGetTextureHandleARB` (updating `IRenderDevice` and
  `NullRenderDevice`); changing a texture's `TextureSampler` in the Inspector swaps the texture
  payload via `S14-T10`, acquires/switches the bindless handle for the new sampler without
  re-uploading mip data, and refreshes referencing materials (retiring the old handle behind the
  fence). Shows itself: changing wrap/filter in the Inspector updates Sponza surfaces immediately.
  Tests (headless): `NullRenderDevice` tracks distinct sampler handles per `(texture, sampler)`
  pair without pixel re-upload; `GpuCopies` refreshes referencing materials on sampler change;
  `GlRenderDevice` test verifies sampler pool creation and clean shutdown (`[gpu]`). After
  `S14-T10` and `S14-T12`.

### Story B: Anti-aliasing (Miguel)

Closes E2's *smooth edges* requirement ([[Renderer - Brief]], [[Renderer - Design]] § *Open
questions*).

- [x] **S14-D2** · Research and design anti-aliasing · P1 · 🟠 Moderate · 2-3h · **done 2026-12-19**,
  vault `e784d5f` ·
  done: evaluates MSAA (including 4× MSAA on the forward HDR pass, alpha-to-coverage for
  cut-outs, and MSAA resolve into the final pass), post-process AA (FXAA, SMAA) and TAA
  (motion-vector and history implications for E3/E4) against Unity, Unreal and Godot baselines
  and TechEngine's forward-HDR bindless GL 4.6 architecture. Decides which method or selectable
  set of methods TechEngine implements in E2 (and whether `.terenderer` exposes the choice),
  records the decision in [[Renderer - Design]] § *Decided*, deletes *The anti-aliasing method*
  from § *Open questions*, and cuts Story B2's build cards (each with how its work and cost are
  shown: GPU zone, view mode or before/after captures).

### Story B2: Smooth edges with MSAA (cut by S14-D2)

Cut from `S14-D2` on Dec 19 ([[Renderer - Design]] § *Anti-aliasing*). Anti-aliasing is one
setting: Off, MSAA 2×, 4× or 8×, and TAA. MSAA lands this sprint; TAA follows in Sprint 15
behind its own Design card ([[Backlog]] § *client*).

- [x] **S14-T14** · Multisampled textures and alpha-to-coverage in the device · P1 · 🟠 Moderate ·
  2-3h · **done 2026-12-21**, #297 (`8a840fbb`) ·
  done: `TextureDescription` gains `samples` (default 1); `GlRenderDevice` creates a multisampled
  `Texture2D` with `glTextureStorage2DMultisample`, and `NullRenderDevice` records the count;
  `IRenderDevice` answers whether it supports a sample count for a format, from
  `glGetInternalformativ(GL_TEXTURE_2D_MULTISAMPLE, format, GL_SAMPLES)` on GL and 1, 2, 4 and 8
  on the null device; `RenderObjects` refuses as `InvalidRenderDescription` a count other than
  1, 2, 4 or 8 or one the device does not support for the format, more than one sample on a
  cube, with mips or in an asset format, and a render target whose colour and depth counts
  differ; `updateTexture`, `readTexture` and `generateMipmaps` on a multisampled texture fire a
  check; `PipelineDescription::alphaToCoverage` is applied on every `bindPipeline`. Shows
  itself: none, because it draws nothing by itself. Tests (headless, null device): each
  refusal, the count mismatch, the three misuse checks and the supported counts. `[gpu]`, at 4×
  because CI's lavapipe offers only 1× and 4×: a 4× `Rgba16F` and `Depth32F` target is created
  and cleared with no GL error, and a fragment pass reads a 4× texture through a bindless
  `sampler2DMS` and writes each sample's value to a single-sample target, which proves the
  resolve's path on Miguel's GPU and on zink.
- [x] **S14-T15** · MSAA in the frame: the setting, the targets and the resolve · P1 · 🟢 Deep ·
  4-6h · **done 2026-12-21**, #298 (`ba7ddfe8`), without the captures and GPU times
  ([[Backlog]] § *client*) ·
  done: `AntiAliasing` (`Off`, `Msaa2x`, `Msaa4x`, `Msaa8x`) beside `Tonemap` in `core/renderer`;
  `.terenderer` version 8 writes it after the tonemap, default `Msaa4x`, a value past the last is
  `Malformed`, and the startup refresh keeps it; `ViewTargets` builds each view's and the
  window's image and depth at the smallest count at or above the setting that both formats
  support (or the largest they support when none is), warning once when it differs from the
  setting, and rebuilds them when the count changes; `Final.frag.glsl` gains a
  `TE_MULTISAMPLE` program that reads every sample through a bindless `sampler2DMS`, applies the
  curve to each in a Lit view, then averages and encodes; the cut-out pipelines set
  `alphaToCoverage`, and the cut-out stage writes the sharpened alpha when `FrameUniforms` says
  the view is multisampled. Shows itself: before and after captures of Sponza at Off and 4× (the
  columns against the sky, the chains, the plants), and the *View* and *Final* GPU zones at both.
  Tests (headless): `.terenderer` round-trips every value, refuses a value past the last, and the
  refresh keeps it; `ViewTargets` on the null device builds targets at the setting's count
  and rebuilds on a change; the count choice against lavapipe's set (1 and 4) turns 2× and 8×
  into 4×. `[gpu]`: a 4× view of a triangle edge resolves
  to an in-between value in `displayColor` where Off gives only the two colours; the existing
  `FrameRendererTests` still pass (the cut-out case is the one to re-check). After `S14-T14`.
  Also on its branch, by Miguel's call on Dec 21: the horizon fade in `lightSky`
  (`HORIZON_FADE = 3`), which dims a sky reflection that a normal map tilts into the surface
  (Russell 2015; Filament's § *Horizon specular occlusion*). It has no test yet
  ([[Backlog]] § *client*); its row is in [[Lighting - Design]] § *Decided*.
- [x] **S14-T16** · Anti-aliasing in the *Renderer* panel · P2 · 🟡 Light · 1-2h ·
  **done 2026-12-21**, #299 (`e40dd79c`) ·
  done: the *Settings* section shows the project's anti-aliasing read-only beside the tonemap;
  the *Debug* section previews another value for the scene view only and never saves it, as the
  tonemap preview does (`ViewRequest` gains `overridesAntiAliasing` and `antiAliasing`, and
  `ViewTargets` builds that view at the previewed count); picking the project's value ends the
  preview. Shows itself: the panel row, and the scene view switching between Off and 4×. Tests
  (headless): a scene view request with a preview builds its target at the previewed count while
  the game view keeps the project's, and picking the project's value ends the preview. After
  `S14-T15`.

### Story C: Camera paths (T9)

From [[Cinematics - Design]] (S13-D2, Dec 17). `S14-T1` runs in the 🤖 Claude lane so it unblocks
Miguel's `S14-T2` through `S14-T4` while he works `S14-D1` and `S14-D2`.

- [x] **S14-T1** · `CameraPath` components and `CameraPathEvaluator` · P1 · 🤖 Claude · 2-3h ·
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
- [x] **S14-T2** · Runtime playback and cut-aware camera interpolation · P1 · 🟠 Moderate ·
  2-3h ·
  done: `CameraPathSystem` in `core` wired into `RuntimeApp`; starts paused on key 0 of the
  active path (`ComponentFlag`), `Space` toggles Play/Pause (restarting from key 0 if stopped at
  the end of a non-looping path), `R` resets to key 0 paused; `FramePacket::mainCameraCut` snaps
  `PacketHistory` on hard cuts and resets; `PacketHistory` interpolates camera rotation with
  shortest-arc slerp and `verticalFieldOfView`/`exposure` with `std::lerp` when not cut.
  Tests (headless): `CameraPathSystem` tick progression, `Space` play/pause/restart-at-end, `R`
  reset, `mainCameraCut` suppressing `PacketHistory` blend, and FOV/exposure interpolation.
  After `S14-T1`. *(T9-2.)*
- [x] **S14-T3** · Scene-view path visualizers and editor preview override · P1 · 🟠 Moderate ·
  2-3h · **done 2026-12-19**, #288 (`f9c8551f`) ·
  done: `FrameExtraction` extracts `PacketCameraPath` and applies the editor's non-dirtying
  preview override to the game-view `PacketCamera` plus a preview frustum marker; `Visualizers`
  draws curve segments, dashed `Step` cuts, key markers, selection highlight and the preview
  frustum in the scene view only; `EditorApp` accepts `SetCameraPathPreviewCommand` without
  raising `editRevision`. Shows itself: path lines, key markers and preview frustum in the scene
  view. Tests (headless): visualizer vertex counts for smooth/linear/step paths and selection
  colours; preview override changes game-view `PacketCamera` while leaving `Scene` camera
  `Transform` and `editRevision` unchanged. After `S14-T1` and `S14-T2`. *(T9-3.)*
- [x] **S14-T4** · Timeline panel and inspector entity picker · P1 · 🟢 Deep · 4-6h ·
  **done 2026-12-20**, #289 (`f4d5c841`) ·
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
- [x] **S14-T5** · Per-segment speed easing (Should) · P3 · 🤖 Auto · 1-2h ·
  **done 2026-12-22**, #302 (`f72604ea`) ·
  done: `EaseIn`, `EaseOut` and `EaseInOut` remapping in `CameraPathEvaluator`, and each key's
  easing named in its Timeline marker tooltip, read from `CAMERA_PATH_EASING_NAMES` in
  `CameraPathKey.hpp`. The Inspector already shows Easing as a named dropdown (S14-T17), so this
  card adds no Inspector code. Tests (headless):
  monotonic boundary values (`u = 0, 0.5, 1`) and midpoint slopes for all four easing modes.
  **Not before `S14-T1` and `S14-T4` are in Done**: a fire before that leaves it in To Do.
  *(T9-5; cut first if Sprint 14 runs long.)* **Changed Dec 22, by Miguel:** #302 replaces the four
  fixed curves with two adjustable ramps per key, shown and dragged in the Timeline, so the
  `CAMERA_PATH_EASING_NAMES` and Inspector dropdown clauses no longer have a referent
  ([[Cinematics - Design]] § *Decided*, *Segment speed*).
- [x] **S14-T17** · Camera path keys named and ordered by time · P3 · 🟠 Moderate · 2-3h ·
  **done 2026-12-20**, #290 (`915b8078`) ·
  done: a camera path's keys always sit in time order among its children, and each is named
  `Key #n` by its place, whatever name it had. `CameraPath::orderKeys` in `core` does both, taking
  the order from `CameraPathEvaluator`; a child that is not a key keeps its slot. Add Key, Capture
  and Distribute call it directly. `SetFieldCommand` (marker drag, an Inspector edit), Add
  Component, Remove Component and Delete reach it through a new registry record pointer,
  `orderUnderParent`, which `CameraPathKey` registers in both apps, so no generic command names
  camera paths. The Hierarchy may delete a key but not rename or move it: Rename skips a key,
  Reparent refuses a move that holds one, and the Hierarchy and Inspector offer neither, read from
  a new `HierarchyRow::orderedByParent`. An automatic rename or reorder leaves no edit record,
  because both follow from the keys' times. Playback is unchanged: keys already play by `time`.
  Tests (headless): a time edit that passes another key swaps their sibling order and their
  numbers; Distribute and Add Key leave the children in time order; a typed name gives way to the
  key's place; Delete, Add Component and Remove Component number the keys again; Rename and
  Reparent refuse a key; a drop that drags a key row is refused. **Not before `S14-T4` is in Done.**
  *(Miguel, at S14-T4's windowed check, Dec 20. Grown from 🟡 Light at its `/card-start`, Dec 20,
  where Miguel chose derived names and the Hierarchy lock and folded the lock into this card.)*

### Story D: Lighting, renderer and scene polish (from Backlog)

- [x] **S14-T6** · Texture debug names for GPU captures · P3 · 🤖 Auto ·
  **done 2026-12-22**, #301 (`2ed23aa2`) ·
  done: `TextureDescription` gains a `debugName` field (`std::string_view`, default empty);
  `GlRenderDevice::createTexture` passes non-empty names to `glObjectLabel` (matching buffers),
  and `NullRenderDevice` ignores it; `ViewTargets`, `SkyLighting` (source cube, prefiltered cube,
  SH texture), `FrameRenderer` (DFG table) and `GpuCopies` supply clear names so Nsight lists
  them by name instead of GL id. Shows itself: texture labels in Nsight. Tests (headless):
  `NullRenderDevice` accepts named and unnamed textures cleanly; `GlRenderDevice` test verifies
  no GL error when creating a named texture (`[gpu]`). *From the Backlog (§ client).*
- [x] **S14-T7** · Scene view EV100 readout in the Renderer panel · P2 · 🤖 Auto ·
  **done 2026-12-21**, #295 (`777582f8`) ·
  done: the *Renderer* panel displays the active scene view's exposure (EV100) and whether it
  comes from the scene's main `Camera` or the no-camera default (0), read from the same snapshot
  data `SceneViewPanel` uses, so daylight vs indoor exposure is visible without manual math.
  Shows itself: the readout in the *Renderer* panel. Tests (headless): panel helper returns the
  main camera's EV100 when present and the default 0 when absent. *From the Backlog (§ editor &
  tooling).*
- [x] **S14-T8** · Spot cone boundaries and two-field component bounds · P2 · 🟠 Moderate · 2-3h ·
  **done 2026-12-23**, #305 (`0f150b25`), without the field of view of 0 that a scene file can hold
  ([[Backlog]] § *core*), which completes Story D ·
  done: `/card-start` settles [[Lighting - Design]] § *Open questions* (*Which cone boundaries a
  spot light accepts*, R18: zero-width, narrow < 2.56° and hard-edge cones) and where two-field
  validation lives (`Camera` far > near, `SpotLight` inner < outer) so neither the inspector,
  scene load nor light extraction can produce a flipped projection, division by zero or dimmed
  on-axis narrow spot light; implements the validated cone in `LightList` and the two-field
  rules, records both decisions in [[Lighting - Design]] and [[Serialization - Design]], and
  deletes R18 from [[Lighting - Design]] § *Open questions*. Tests (headless): spot intensity
  and on-axis attenuation for zero, narrow (0.5°, 1°), equal and ordinary angles; camera far/near
  and spot inner/outer bounds enforced. *From the Backlog (§ core, fired by S13-T5).*
- [x] **S14-T9** · `Scene` tree-order walk replacing hand-written walks · P2 · 🤖 Claude · 2-3h ·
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
- [x] **S14-T23** · Stop the white sparkles on bumpy, shiny surfaces · P2 · 🟢 Deep · 4-6h ·
  **done 2026-12-22**, #300 (`a4f3d651`), without the captures, the *Roughness* view and the GPU
  times ([[Backlog]] § *client*) ·
  done: Sponza's ivy and stone no longer sparkle white under local lights and the sky, which MSAA
  cannot fix, because it shades each surface once per pixel. Three steps, in this order, each
  judged on what the one before it leaves.
  **(1) Widen the highlight:** the forward stage widens the GGX roughness by Equation 13 of
  [[Paper#Stable Geometric Specular Antialiasing with Projected-Space NDF Filtering]],
  α̃² = α² + min(2σ²(‖Δn_u‖² + ‖Δn_v‖²), κ), with σ² = 1/(2π), κ = 0.18 and the screen
  derivatives of the mapped normal; the sun, the local lights, the sky and the DFG lookup all read
  it, and the *Roughness* view still shows the material's value.
  **(2) Roughness from lost detail:** a normal map's smaller mips are renormalized, so the bumps
  they average away vanish; the import adds that lost variation to the roughness of the matching
  mip, as Unreal's *Normal to Roughness* does, mip 0 keeps the source's roughness, and Sponza is
  reimported.
  **(3) No highlight from behind:** the specular of the sun and the local lights is cut where the
  light is behind the real surface and only the normal map faces it; the diffuse does not change.
  `/card-start` settles where (2) stores its roughness (in the packed ORM's mips, which needs one
  ORM per normal map, while Sponza's fabrics share one between three, or beside the normal), what
  a material with a normal map and no ORM gets, which normal decides (3) (the vertex normal
  removed few sparkles in the test below, and the triangle's own normal can show facets), and
  whether E3's shadows make (3) unnecessary. Records the calls in [[Lighting - Design]] §
  *Decided* and [[Content Pipeline - Design]] § *Texture import*.
  Evidence: an offline script drew the ivy under the scene's point light from four angles and
  counted lone white sparkles: 143 today, 112 after (1), 51 after (2), 27 after (3), and 19 at 16
  shaded samples a pixel. The engine itself has not been measured.
  Shows itself: before and after captures of the ivy and the stone pedestal under a local light
  and under the sky, the *Roughness* view on a distant bumpy surface, and the *View* GPU zone
  before and after. Tests (headless): a flat normal map leaves every roughness mip unchanged, a
  bumpy one only raises the smaller mips, and two materials that share an ORM but not a normal map
  each get their own result. `[gpu]`: a flat surface keeps its lit value, a normal map that changes
  from pixel to pixel gives a dimmer peak highlight, and a light behind the surface gives none.
  After `S14-T15`, which edits the same shader. *From the Backlog (§ client), fired by S14-T15.*

- [x] **S14-T25** · The GL device reports a failed creation · P2 · 🟠 Moderate · 2-3h ·
  done: a buffer or a texture that the driver refuses to create returns an error, so a failed
  replacement keeps the old GPU copy on the GL device too, as S14-T10 already makes it do on the
  null device. The fix is decided in [[Known Issues]] D18:
  `GlRenderDevice::createBuffer` and `createTexture` clear older GL errors, check `glGetError` after
  the storage call, and on an error delete the object and return a code; and after a failed texture
  upload, `GpuCopies` uploads everything at the next sampler edit instead of keeping the old pixels.
  `/card-start` settles which error they return, because no `ClientError` value names a refused
  creation, and where `GpuCopies` keeps the failure, because `apply` drops the new copy when a handler
  fails. Closing it deletes D18 and the *On the GL device a failed creation is not reported yet*
  bullet in [[Editor - Design]] § *GPU replacement and D13*.
  Shows itself: nothing in a normal run; a refused creation is logged as an error. Tests (headless):
  the null device can fail its next texture, as `failNextBuffer` does for a buffer; a failed texture
  replacement keeps the old texture; and a sampler edit after it uploads the new pixels. `[gpu]`: a
  texture larger than the GPU's maximum size returns the error, leaves no live object and no GL error
  behind. Waits on nothing. *From the Backlog (§ client), fired by S14-T13; added by Miguel on
  Dec 28.*

### Story E: Prepare Sprint 15 (standing)

- [x] **S14-D3** · Prepare Sprint 15 · P1 · 🟠 Moderate · 2-3h ·
  done: `/sprint-prep` wrote Sprint 15's goal and draft cut into this sprint note. Runs in week
  2, Tuesday to Thursday: planned for **Tue Dec 29**, because Dec 31 is New Year's Eve. Closed Dec 29 (vault `07e3203`).
- [x] **S14-P1** · Check Sprint 15's cut · P2 · 🤖 Auto · report-only ·
  **done 2026-12-29**, [[2026-12-29 14-09 Auto Run]] ·
  done: a run report reads Sprint 15's cut in this note against the design notes, the code, the
  [[Backlog]] and [[Known Issues]], and lists what the cut missed: *Decided* rows the goal
  consumes with no card, open questions that block a card, fired Backlog entries the cut neither
  took nor declined, Known Issues that touch a card, `done:` clauses with no referent, and
  candidate 🤖 Claude features. It decides nothing. **Not before `S14-D3` is in Done**: a fire
  before that leaves it in To Do.

#### Sprint 15's cut

> **Fitted on Dec 29:** the plan is [[2027-01 Sprint 15 - Close E2, Open E2b]]. What follows is the draft
> as the prep left it, kept as the record that `S14-P1` checked.

Drafts for `/sprint-plan`, which gives them `S15-` IDs and fits them. S14-D3 cut them on Dec 29 with
Miguel, against engine `8c45677e`.

- **Proposed goal:** close **E2** on its internal demo, and decide **E2b**'s design so that its build
  starts in the same sprint. It is the end of one [[Roadmap]] goal and the start of the next.
- **First Design card:** draft 1 (TAA), then draft 6 (E2b). Each one cuts its own build cards when it
  closes, so Stories B2 and C2 stay unsized until then. Miguel asked whether draft 6 is only a design:
  this draft starts its build in Sprint 15, and `/sprint-plan` confirms how much of it fits.
- **Decisions made here:** *E2 closes with MSAA* ([[Renderer - Design]] § *Decided*), *E2's finished
  image* ([[Lighting - Design]] § *Decided: lights, the image and the sky*), *Mesh bounds* and *Bistro
  stays out of the repository* ([[Content Pipeline - Design]] § *Decided*), and the export's refusal
  of a missing reference ([[Resources - Design]] § *Decided: packs and the runtime layout*).
- **Briefs:** none owed. **Showcase:** none, because E2 ends on an internal demo ([[Channel]]).
- **[[Known Issues]]:** D17 may fire in draft 3, if Bistro has a normal map smaller than its ORM. D16
  is not touched. D12 was deleted by the three-sprint rule: only two editors started from one folder
  reach it.
- **[[Backlog]] entries taken (4):** *Investigate: generated tangents* (draft 2, fired), *Sprint 13's
  lighting has no before-and-after captures* (draft 5, fired by it), *Design TAA* (draft 1, fired) and
  *Component registration still takes its tag* (draft 9, fired). Draft 6 also settles *The depth
  pre-pass is decided but has no card*, and draft 8 fixes *The scene view's focus frames by scale*.

#### Sprint 15's cut: what E2's demo still needs

The inputs check against E2's row in the [[Roadmap]].

| Input | State |
|---|---|
| Import, materials and their live edits, the sun, the sky, cut-outs, camera paths, more than one scene | Built |
| Smooth edges | Built with MSAA. TAA is undecided, and the demo does not need it |
| The finished image | Decided; draft 4 chooses the default curve |
| Bistro, drawn and at 60 fps | Imported once on Dec 15, never measured; draft 3 |
| Correct bumps on a model without tangents | Unchecked; draft 2 |
| The captures and the recorded demo | Draft 5 |

#### Sprint 15's cut: size, order and lane

- **Rough count:** Miguel has 2 🟢, 2 🟠 and 3 🟡, plus the standing prep (🟠). The lane has one
  🤖 Claude card, one 🤖 Auto card and the standing check. The unsized builds come on top: about 3-4
  cards for TAA, and E2b's are not estimated before draft 6.
- **Order:** 2 → 3 → 4 → 5 closes E2. 1 and 6 wait on nothing. 7 waits on nothing and comes before
  E2b's build.
- **If it does not fit,** the unsized builds carry to Sprint 16 first. Whether TAA's build or E2b's
  goes first is `/sprint-plan`'s call.
- **Lane:** enabled, with no paste owed. It cannot run `[gpu]` cases, so drafts 2 and 7 are not lane
  cards. Drafts 8 and 9 stay off the files of Miguel's cards, except that draft 2 may change
  `MeshImporter.cpp`, so **draft 8 waits until draft 2 is in Done**.

#### Sprint 15's cut: Story A, close E2

2. **T** · Check generated tangents · P1 · 🟠 Moderate · 2-3h · done: Khronos's `NormalTangentTest`
   (no tangents) and `NormalTangentMirrorTest` (its own) are imported and light the same way, bumps as
   bumps. If they do not, the wrong sign is fixed, a test holds the case that today's quad misses, and
   [[Content Pipeline - Design]] § *The import's streams* says what is true. Shows itself: the
   *Normals* view mode. *From a fired Backlog entry.*
3. **T** · Measure Bistro · P1 · 🟡 Light · 1-2h · done: Bistro is imported into a local project that is
   not committed, and [[Content Pipeline - Brief]] § *Numbers* holds its import time and its runtime
   load time, from an optimized build. The frame rate at 1080p on the target PC, with MSAA 4×, is
   recorded beside the *View* and *Final* GPU zones, for Bistro and for Sponza. A result under 60 fps
   is recorded and goes to draft 6; this card does not optimize. It notes whether D17 is reached and
   whether glass draws in the wrong order. After 2.
4. **T** · Choose the default curve · P1 · 🟡 Light · 1h · done: the built curves are compared on Sponza
   and Bistro in the *Renderer* panel, one is the default in code and in both `.terenderer` files, and
   [[Lighting - Design]] § *Decided*, *The simple curves*, names it with the reason. After 3.
5. **T** · Record E2's internal demo · P1 · 🟡 Light · 1-2h · done: an exported runtime plays a camera
   path through Sponza and one through Bistro, both recorded, and the scene view matches the runtime.
   The captures that Sprint 13 and Sprint 14 owe are taken as their [[Backlog]] entry lists them, or
   dropped by name there. The [[Roadmap]] marks E2 done. After 2, 3 and 4. *From a fired Backlog entry.*

#### Sprint 15's cut: Story B, TAA

1. **D** · Design TAA · P1 · 🟢 Deep · 4-6h · done: every point of [[Renderer - Design]] § *Open
   questions*, *TAA's mechanism*, is decided in that note: the jitter, the history's clamp and its
   resets, and what is drawn after the resolve. The motion sources that § *TAA: where motion comes
   from* read as excerpts are read in full first. Its build cards are cut as **Story B2**.
   *From a fired Backlog entry.*

#### Sprint 15's cut: Story C, open E2b

6. **D** · Design E2b's clusters, depth pre-pass and culling · P1 · 🟢 Deep · 4-6h · done:
   [[Renderer - Design]] decides the six points that [[Renderer - Clustered Shading Report]] leaves,
   whether the depth pre-pass comes with E2b and so moves in the [[Roadmap]], and how instances are
   culled per view, because today every view draws one shared draw list. It also decides how a compute
   shader becomes an asset: a `.teshader` holds a vertex and a fragment stage only
   (`engine/core/include/TechEngine/core/shader/Shader.hpp:20`). Its build cards are cut as
   **Story C2**, and the first of them start in this sprint.
   Read first: [[Renderer - Clustered Shading Report]] § *Reading list for the E2b design card*.
7. **T** · Compute and buffer read-back in the device · P2 · 🟠 Moderate · 2-3h · done: by ADR-028 §5 and
   §6, `IRenderDevice` builds a compute program from GLSL source, dispatches it, issues the coarse
   memory barrier, and reads a buffer back. Both devices enforce the same misuse checks. A `[gpu]` case
   writes a storage buffer in compute and reads it back; the null device covers the checks headless.
   Shows itself: a GPU zone around a dispatch. The shader asset is draft 6's.
8. **T** · Mesh bounds, and `F` frames the real size · P2 · 🤖 Claude · 2-3h · done: `.temesh` version 3
   stores bounds that import writes, version 2 is refused, and the 109 committed meshes are rewritten
   with their ids kept. The scene view's focus frames the world bounds of the selected entity's subtree
   instead of its scale. Tests: the bounds round-trip, and the focus distance for an off-centre mesh.
   Proposed, for review: one box per slot, with the mesh's box as their union, because a draw is one
   slot. Shows itself: none, because the focus is the visible result. **Not before draft 2 is in Done.**
9. **T** · Component registration reads its own tag · P3 · 🤖 Auto · 1-2h · done: `registerComponent`'s
   three overloads read `T::tag` and take no tag argument, as `registerEvent` does, a component with no
   tag does not compile, and every caller and test component follows. No component's tag changes, so
   scene files read as before. *From a fired Backlog entry.*

**Standing cards:** *Prepare Sprint 16* (D · P1 · 🟠) and *Check Sprint 16's cut* (P · P2 · 🤖 Auto,
report-only, not before the prep is in Done).

### Story F: More than one scene in the editor (T10, Miguel)

Added on Dec 20, after `/triage` moved T10 alongside E2. Sponza, Bistro and E2b's stress scene
each want their own scene, and today switching means editing `project.toml` by hand
([[Editor - Brief]] § *Requirements*). Undo and reopening the last scene stay in T8 with E3.

- [x] **S14-D4** · Design opening and creating scenes in the editor · P1 · 🟠 Moderate · 2-3h ·
  done: reads [[Editor - Design]], [[Scene - Design]] § *Ownership and lifetime*,
  [[Resources - Design]]'s scene change row and
  [[ADR-024 - Resources (64-bit ids, value handles, async loads)]] §4 (a scene change acquires
  the new scene's references before it releases the old scene's), and decides whether this lands
  as a section in [[Editor - Design]] or needs an ADR amendment. Settles: how an open-scene
  command loads another scene into the one live `Scene` (the loading phase, the scene handle
  swap, the slot lists rebuilt) while the startup load is today the only scene load
  (`EditorApp::simulationStartupLoad`); what happens to unsaved edits on a switch (the close
  prompt's choices or its own); what a switch resets (the selection, the Timeline preview, the
  edit and saved revisions, the scene view's camera); what a new scene holds, where the browser
  writes it and what it is named (a creator, [[Content Pipeline - Design]] § *Creators*); how the
  browser sets the startup scene that `project.toml` names and the export reads, and how it shows
  which scene is open and which is the startup one; and whether the Backlog's *A scene load does
  not notice a reference that was already Failed*, which fires on the first second load, is fixed
  first, inside this story, or guarded. Compares against Unity and Unreal as the baseline
  ([[Technical Lead Charter]]). Cuts Story F's build cards into this sprint note or Sprint 15's
  cut. *From the Backlog: Create a scene from the browser.* Closed Dec 20 (vault `bc7592f`):
  [[Editor - Design]] § *Opening and creating scenes*, and `S14-T18` to `S14-T22` cut below.

Cut by `S14-D4` on Dec 20 ([[Editor - Design]] § *Opening and creating scenes* and the sections
after it). Miguel moved reopening the last scene into T10 and set the startup scene in a
*Project Settings* window, without `/triage` ([[Editor - Brief]] § *Decided*). The cards compete
with Story A2's pull-ins for the holiday slots, so whatever does not fit carries to Sprint 15.

- [x] **S14-T18** · A scene load reports a reference that already Failed · P1 · 🟠 Moderate ·
  2-3h · #291 (`67d99a73`), Dec 20 ·
  done: `SceneAsset::acquireReferences` checks every slot it added after its loading phase, and
  a slot whose entry is Failed fails the load with that entry's own error
  (`ResourceCache::getError`), so `load` clears the `Scene` and releases its handle as for any
  other failure. The [[Backlog]] entry's scene-load half is deleted; its placement and asset
  assignment half (R09) stays. Shows itself: none. Tests (headless): a scene that shares a mesh
  whose file is broken with a scene still held fails to load, leaves the `Scene` empty and
  returns the mesh's error; the same scene loaded with an empty cache fails the same way, as
  today; a scene whose references are all Ready still loads.
- [x] **S14-T19** · Open a scene from the browser · P1 · 🟢 Deep · 4-6h ·
  **done 2026-12-20**, #292 (`7d48d03e`) ·
  done: a double-click on a `.tescene` tile sends `OpenSceneCommand`; the open (one function,
  [[Editor - Design]] § *Opening a scene*) does nothing for the open scene, otherwise clears the
  live `Scene`, loads the new scene with a second handle, runs `rebuildMaterialSlots`, releases
  the old handle and drains frees, sets the scene file and resets the session (§ *What a switch
  resets*); a failed open leaves an empty scene with no scene file; with unsaved edits the close
  prompt's three choices name the scene to open, and `AfterSave` gains an open target that opens
  only after a successful write; the snapshot carries the open scene's id and `sceneRevision`,
  main resets its panels' state when it changes, and the title names the open scene. Shows
  itself: opening Sponza and another scene from the browser, both ways, with and without unsaved
  edits. Tests (headless): an open replaces the scene and a mesh both scenes use is not loaded
  again; opening the open scene changes nothing; a failed open leaves an empty scene and a save
  is refused; a select or field edit queued with an old entity after the open changes nothing;
  a save with an open target whose write fails keeps the old scene; the session's selection,
  records and preview are cleared and the saved revision equals the edit revision; each open
  raises `sceneRevision`, a failed one too. After `S14-T18`.
- [x] **S14-T20** · Create a scene from the browser · P1 · 🟠 Moderate · 2-3h ·
  **done 2026-12-20**, #293 (`ec45796f`) ·
  done: `SceneCreator` adds *Create scene...* to the grid's empty-space menu under client and
  common; the shared dialog takes the name, "New Scene" at first; `CreateSceneCommand` writes a
  scene holding *Main Camera* (a `Camera` with `main` ticked) and *Sun* (a `DirectionalLight`
  with `sun` ticked) on the simulation thread, lists the assets again and does not open it; the
  first-launch fallback writes the same scene through the same function, and
  `writeStartupScene` and `findOrCreateTriangleMesh` are deleted (§ *Creating a scene*). Shows
  itself: a new scene opened from the browser draws its camera's view in the game view. Tests
  (headless): the command writes an indexed scene at the first free name with those two
  entities and flags; it refuses an invalid name and a server folder; a first launch on an empty
  project writes and opens the same scene as `Startup.tescene`; the existing startup-scene cases
  in `EditorAppTests` adapted to the new contents. After `S14-T19`, because both edit
  `EditorApp.cpp`.
- [x] **S14-T21** · The *Project Settings* window and the startup scene · P1 · 🟠 Moderate · 2-3h ·
  **done 2026-12-23**, #303 (`3e8417d4`) ·
  done: *File → Project Settings...* opens a closable panel with one row, a picker over the
  indexed client and common scenes; `SetStartupSceneCommand` sets the client startup scene and
  saves `project.toml`, and a failed save puts the old id back; the snapshot carries the startup
  scene's id; delete refuses the startup scene and a folder that holds it
  (§ *The startup scene*). Shows itself: changing the startup scene, then File → Run plays it.
  Tests (headless): the command writes `project.toml` and an export reads the new id; a failed
  save keeps the old id; delete refuses the startup scene and its folder and still deletes a
  scene that is neither open nor startup. After `S14-T19`.
- [x] **S14-T22** · Reopen the last scene, with each scene's camera · P2 · 🟠 Moderate · 2-3h ·
  **done 2026-12-23**, #304 (`804d4402`), which completes Story F ·
  done: main reads `editorSettings/scenes.toml` in `init()`, writes it when the open scene
  changes and at shutdown; the startup load opens the last opened scene when the index holds it,
  else the project's startup scene, else the first-launch fallback; on a new `sceneRevision` the
  fly camera's pose is stored under the scene it leaves and the new scene's pose is restored
  (§ *Which scene the editor opens*). Shows itself: relaunching the editor on the scene and view
  that were open. Tests (headless): the file round-trips the last id and several poses; the
  startup load prefers the last opened scene, falls back to the startup scene for an id the index
  does not hold, and to the fallback with neither; a write drops the pose of a scene the index no
  longer holds; a missing file is an empty one. After `S14-T19`.

**Sprint 14's order:** `S14-D1` → `S14-T10` & `S14-T11` → `S14-T12` → `S14-T13` (Story A2, pull
in as holiday capacity allows or carry to Sprint 15). `S14-T11` → `S14-T24`, which nothing in Story
A2 waits for. `S14-D2` → `S14-T14` → `S14-T15` → `S14-T16` (Story B2). `S14-T1` → `S14-T2` → `S14-T3` → `S14-T4` → `S14-T5` & `S14-T17`. `S14-T2` → `S14-T9`.
`S14-D3` → `S14-P1`. `S14-D4` → `S14-T18` → `S14-T19` → `S14-T20`, `S14-T21` & `S14-T22` (Story F). `S14-T6`, `S14-T7`, `S14-T8`, `S14-T25` and `S14-D4`
wait on nothing.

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
- **Lane status:** enabled. No prompt paste is owed since Dec 21
  ([[Autonomous Lane - Routine Prompt]] § *Routine configuration*). It was owed at planning, so `S14-T5`, `S14-T9` and
  `S14-P1` carry explicit *Not before* lines in their text.

## Definition of Done

- [x] A Sponza camera path with smooth curves, a look-at orbit, keyed FOV/exposure and a hard
      cut is authored in the Timeline panel, scrubs live in the game view without dirtying the
      scene, draws its path line in the scene view, and plays in the exported `runtime.exe` with
      `Space` and `R` (`S14-T1` to `S14-T4`). 2026-12-20, #289 (`f4d5c841`): Miguel's windowed
      check and his `runtime.exe` recording.
- [x] The asset edit path, edit transactions (R15/R16), GPU replacement rollback (R10) and D13
      have a written design, and Story A2's build cards are cut (`S14-D1`, 2026-12-19, vault
      `f2a64e0`).
- [x] Anti-aliasing has a settled design decision in [[Renderer - Design]], and Story B2's build
      cards are cut (`S14-D2`, plus implementation cards pulled in after `S14-D2` closes).
      2026-12-19, vault `e784d5f`: § *Anti-aliasing*, and `S14-T14` to `S14-T16` cut into this
      sprint.
- [x] The four backlog cards (`S14-T6` to `S14-T9`) land cleanly with headless tests, and every
      🤖 Claude PR's *Decisions I took* list is accepted or reversed. 2026-12-23, the last one #305
      (`0f150b25`), after #301, #295 and #294. The two 🤖 Claude PRs, #284 and #294, kept every
      decision.
- [x] Sprint 15's draft cut is in this note (`S14-D3`), and `S14-P1`'s check has run on it.
      2026-12-29: vault `07e3203`, and [[2026-12-29 14-09 Auto Run]].

## Capacity note

Miguel's committed cards before mid-sprint cuts: **2 🟢** (`S14-D1`, `S14-T4`) and **5 🟠**
(`S14-D2`, `S14-T2`, `S14-T3`, `S14-T8`, `S14-D3`), about **5.5 attended slots**, plus ~2h of
lane PR review.

- **Holiday schedule (Dec 19 – Jan 1):** Miguel has extra time off the day job over the
  holidays, while keeping Dec 24–25 and Dec 31–Jan 1 protected for family and rest. The extra
  deep slots are deliberately left open for the **unsized build stories unlocked by `S14-D1` and
  `S14-D2`** (Story B2 anti-aliasing implementation first, then the opening cards of Story A2
  live material editing). *(Changed on Dec 28: Miguel worked on Dec 24 by choice, and Dec 31 is a
  normal day, so only Jan 1 is protected.)*
- **Drop order (if capacity tightens):** `S14-T5` (Should), then Story A2 mid-sprint pull-ins
  (defer to Sprint 15), then `S14-T8`.
- **Story F (added Dec 20):** `S14-D4` adds one 🟠 slot. Its cut adds 1 🟢 and 4 🟠
  (`S14-T18` to `S14-T22`), about 3 slots, which compete with Story A2's pull-ins for the open
  holiday slots; which goes first is Miguel's call.
- **Highlight sparkles (added Dec 21):** `S14-T23` adds 1 🟢 to Story D, which competes with
  Story A2 and Story F for the open holiday slots.
- **D18's fix (added Dec 28):** `S14-T25` adds 1 🟠 to Story D, for the evening of Mon Dec 28, after
  every other build card had closed.
- **Suggested order:** Sat/Sun Dec 19–20: `S14-D1` and `S14-D2` (vault-only while `S14-T1` runs
  in the lane on Mon Dec 21). Mon Dec 21: review/merge `S14-T1`, start `S14-T2` or first AA
  build card from `S14-D2`. Tue–Wed Dec 22–23: `S14-T2`, `S14-T3`, review `S14-T7` / `S14-T6`.
  Dec 26–28: `S14-T4` + Story B2 (AA) / first Story A2 cards. Tue Dec 29: `S14-D3` (`/sprint-prep`).

## Sprint review (end)

Closed early on Tue Dec 29: the goal was met on Dec 24, and all 30 cards closed. The full Done
entries, with their decisions and retro notes, were folded into the lines below on Dec 29; the
design notes they link hold the decisions, and the vault's history holds the full text.

**Story A and A2, live asset editing**

- **S14-D1** · vault `f2a64e0`, Dec 19: the asset edit path and edit transactions, with ADR-024 §9 amended.
- **S14-T10** · #306 (`78e2fb22`), Dec 23: a replaced asset keeps its old GPU copy until the new one
  exists; [[Known Issues]] D13 fixed.
- **S14-T11** · #307 (`dfb2ad20`), Dec 24: edit transactions, and unsaved assets tracked apart from the scene.
- **S14-T12** · #308 (`c4dcfeb9`), Dec 24: materials and renderer settings edited live in the Inspector.
- **S14-T13** · #309 (`2cb061c1`), Dec 24: a sampler edit swaps the handle without uploading pixels again.
- **S14-T24** · #310 (`7ddeb618`), Dec 24: create, destroy and reparent leave records, children first.

**Story B and B2, smooth edges**

- **S14-D2** · vault `e784d5f`, Dec 19: one setting for Off, MSAA and TAA ([[Renderer - Design]] § *Anti-aliasing*).
- **S14-T14** · #297 (`8a840fbb`), Dec 21: multisampled textures and alpha-to-coverage in the device.
- **S14-T15** · #298 (`ba7ddfe8`), Dec 21: MSAA in the frame, and the sky reflection's horizon fade.
  Its captures and GPU times are owed (`S15-T5`).
- **S14-T16** · #299 (`e40dd79c`), Dec 21: the *Renderer* panel previews another anti-aliasing value.

**Story C, camera paths (T9)**

- **S14-T1** · #284 (`e81081ba`), Dec 18: the components and the evaluator (🤖 Claude), ten decisions kept.
- **S14-T2** · #287 (`8416bca2`), Dec 19: runtime playback. A cut travels as `Camera::cutCount`, not a flag.
- **S14-T3** · #288 (`f9c8551f`), Dec 19: path lines in the scene view and the preview in the game view.
- **S14-T4** · #289 (`f4d5c841`), Dec 20: the Timeline panel and the Inspector's entity picker.
- **S14-T17** · #290 (`915b8078`), Dec 20: keys named and ordered by their time, and locked in the Hierarchy.
- **S14-T5** · #302 (`f72604ea`), Dec 22: two speed ramps per key, by Miguel's change (🤖 Auto).
  The scene format is version 2.

**Story D, lighting, renderer and scene polish**

- **S14-T9** · #294 (`f3cad895`), Dec 21: one tree-order walk in `Scene` (🤖 Claude), five decisions kept.
- **S14-T7** · #295 (`777582f8`), Dec 21: the scene view's EV100 in the *Renderer* panel (🤖 Auto).
- **S14-T23** · #300 (`a4f3d651`), Dec 22: the white sparkles are gone from bumpy, shiny surfaces.
  Its captures, the *Roughness* view and GPU times are owed (`S15-T5`).
- **S14-T6** · #301 (`2ed23aa2`), Dec 22: textures have debug names for GPU captures (🤖 Auto).
- **S14-T8** · #305 (`0f150b25`), Dec 23: a field's range now holds every edit, and the spot cone is
  settled. A field of view of 0 in a scene file is still open ([[Backlog]] § *core*).
- **S14-T25** · #313 (`8c45677e`), Dec 28: the GL device reports a refused creation; D18 fixed.

**Story F, more than one scene (T10)**

- **S14-D4** · vault `bc7592f`, Dec 20: opening and creating scenes ([[Editor - Design]]).
- **S14-T18** · #291 (`67d99a73`), Dec 20: a scene load reports a reference that already failed.
- **S14-T19** · #292 (`7d48d03e`), Dec 20: a double-click opens a scene, with the unsaved-edits prompt.
- **S14-T20** · #293 (`ec45796f`), Dec 20: *Create scene...* in the browser.
- **S14-T21** · #303 (`3e8417d4`), Dec 23: the *Project Settings* window sets the startup scene.
- **S14-T22** · #304 (`804d4402`), Dec 23: the editor reopens the last scene, with each scene's camera.

**Story E, the next sprint**

- **S14-D3** · vault `07e3203`, Dec 29: Sprint 15's cut. **S14-P1** · Dec 29: [[2026-12-29 14-09 Auto Run]].

**The demo:** Miguel's windowed check and his `runtime.exe` recording of a Sponza camera path (S14-T4, Dec 20).

Retrospective: [[2026-12-29 Sprint 14 Retrospective]]
