# 2027-01 · Sprint 15: Close E2, Open E2b

- **Quarter:** [[2027-Q1]]
- **Dates:** Tuesday Dec 29, 2026 - Friday Jan 15, 2027: the normal two weeks from Sat Jan 2, plus the
  four days that Sprint 14's early close freed (Miguel, Dec 29). Jan 1 is off.
- **Epic:** E2 · First renderer closes, and E2b · Many lights, many objects opens ([[Roadmap]]). Hubs:
  [[Renderer - Design]], [[Content Pipeline - Design]] and [[Lighting - Design]].

## Sprint goal

Close **E2** on its internal demo, with Sponza and Bistro drawn, measured and recorded, then decide
**E2b**'s design and start its build.

Drafted by `S14-D3` and checked by `S14-P1`, both on Dec 29 ([[2026-12 Sprint 14 - Camera Paths and E2 Gates]]
§ *Sprint 15's cut*, [[2026-12-29 14-09 Auto Run]]), and fitted the same day.

## Decided at the fit (Miguel, Dec 29)

- **E2b comes before TAA.** E2b's design runs first and its build takes the free slots. TAA is designed
  this sprint, and its build carries to Sprint 16 unless slots are left.
- **E2b's design is two cards.** Compute shaders as assets (`S15-D2`) leaves the clusters card (`S15-D1`).
- **Mesh bounds are one box per material slot, and they land before Bistro is imported,** so Bistro is
  imported once ([[Content Pipeline - Design]] § *Decided*, *Mesh bounds*).
- **The lane takes three more Backlog items:** two missing tests, the delete warning and root order.

## Artifact gate

- **Day-1 Design card:** `S15-D1`, then `S15-D2`. **Stories C2 and C3** stay unsized until they close, and
  **Story B2** until `S15-D3` does.
- **ADR:** `S15-D1` owes ADR-028 §5 an amendment, because it puts the depth pre-pass and the clusters in
  E2's frame.
- **Briefs:** none owed. **Showcase:** none, because E2 ends on an internal demo ([[Channel]]).
- **[[Known Issues]]:** D17 may fire in `S15-T1` or `S15-T3`, if a model's normal map is smaller than its
  ORM. D16 is not touched.
- **[[Backlog]] entries pulled (11):** generated tangents (`S15-T1`), focus by scale (`S15-T2`), the owed
  captures (`S15-T5`), the registration tag (`S15-T7`), two missing tests (`S15-T8`), the delete warning
  (`S15-T9`), root order (`S15-T10`), the depth pre-pass (`S15-D1`), the `.terenderer` reset (`S15-D2`) and
  TAA (`S15-D3`).
- **Fired entries not picked (8):** each one says so in the [[Backlog]]. The `GeometryBuffers::place`
  read-back waited for `S15-T6`, which merged on Dec 29.
- **Fired by this sprint's cards, not taken:** *The gizmo sits on the pivot* (by `S15-T2`) and *No view
  mode shows the sky's terms* (by `S15-T4`).

## Stories & tasks

### Story A: Close E2

- [x] **S15-T1** · Check generated tangents · P1 · 🟠 Moderate · 2-3h ·
  **done 2026-12-29**, #315 (`3766f6bc`) ·
  done: Khronos's `NormalTangentTest` (no tangents) and `NormalTangentMirrorTest` (its own) are imported
  and light the same way, bumps as bumps. If they do not, the wrong sign is fixed, a test holds the case
  that today's quad misses, and the meshes already imported with generated tangents are imported again
  (five of MetalRoughSpheres and one of Sponza). [[Content Pipeline - Design]] § *The import's streams*
  says what is true, and the card answers or re-homes [[Lighting - Design]] § *Open questions*, *A
  normalized or a raw tangent frame*. The two models join the dev project, each with
  its licence beside it, as S13-T3's card said. Shows
  itself: the *Normals* view mode. Where to look: `interleaveAttributes` negates `w`
  (`engine/client/src/render/GeometryBuffers.cpp`). *From the Backlog.*
- [x] **S15-T2** · Mesh bounds, and `F` frames the real size · P1 · 🤖 Claude · 3-4h ·
  **done 2026-12-30**, #318 (`709ce1d1`) ·
  done: `.temesh` version 3 stores one box per material slot, which import writes; the mesh's box is their
  union; version 2 is refused; and the 111 committed meshes (109 before #315) are rewritten with their ids kept. The scene
  view's focus frames the world bounds of the selected entity's subtree, carried by the editor's
  snapshot, instead of its scale. Tests (headless): the bounds round-trip, a slot with no indices, version
  2 refused, and the focus target and distance for an off-centre mesh and for a parent with no mesh.
  Shows itself: the focus on Sponza's root. **Not before `S15-T1` is in Done**, because both may change
  `MeshImporter.cpp`. *From the Backlog.*
- [x] **S15-T3** · Measure Bistro · P1 · 🟠 Moderate · 2-3h ·
  **done 2026-12-31**, vault, no PR; closed on Bistro alone, without Sponza or the glass check (Miguel) ·
  done: Bistro is imported into a local project that is not committed, and [[Content Pipeline - Brief]]
  § *Numbers* holds its import time and its runtime load time, from an optimized build. The frame rate at
  1080p on the target PC, with MSAA 4×, is recorded with the *View* and *Final* GPU zones, for Bistro and
  for Sponza. A result under 60 fps is recorded and goes to `S15-T19`; this card does not optimize. It also
  notes the GPU memory the textures take, whether D17 is reached and whether glass draws in the wrong
  order. `/card-start` settles two things the engine lacks: a window of exactly 1080p (it opens at
  1280 × 720, `apps/clientapp/src/ClientApp.cpp:23-24`) and a time from launch to first frame. After `S15-T2`.
- [ ] **S15-T4** · Choose the default curve · P1 · 🟡 Light · 1h ·
  done: the built curves are compared on Sponza and Bistro in the *Renderer* panel, one is the default in
  code and in both `.terenderer` files, and [[Lighting - Design]] § *Decided*, *The simple curves*, names
  it with the reason. Keeping PBR Neutral changes no code; another curve changes nine places in seven
  files, from `RendererSettings.hpp:38`, and then the card is 🟠. After `S15-T3`.
- [ ] **S15-T5** · Record E2's internal demo · P1 · 🟡 Light · 1-2h ·
  done: an exported runtime plays a camera path through Sponza and one through Bistro, both recorded, and
  the scene view matches the runtime. The owed captures are taken, or dropped by name in this note
  (§ *The captures `S15-T5` owes*). The [[Roadmap]] marks E2 done. After `S15-T1` to `S15-T4`. *From the
  Backlog.*

### The captures `S15-T5` owes

- **Lighting (S13-T3 to T5):** Sponza and MetalRoughSpheres, before and after.
- **MSAA (S14-T15):** Sponza at Off and 4×, with the *View* and *Final* GPU times: the columns against the
  sky, the chains and the plants. Look for overlapping leaves that turn see-through, and for bright dots
  on triangle edges, which could come from vertex outputs that are not `centroid`.
- **Sparkles (S14-T23):** the ivy and the stone pedestal from one camera, under a local light and under
  the sky, before and after; the *Roughness* view on a distant bumpy surface; and the *View* GPU time.
  "Before" needs a build and the Sponza import of `e40dd79c`, so it is the first one to drop.

### Story B: TAA

- [ ] **S15-D3** · Design TAA · P2 · 🟢 Deep · 4-6h ·
  done: [[Renderer - Design]] decides every point of § *Open questions*, *TAA's mechanism*: the jitter,
  the history's clamp and its resets, and what is drawn after the resolve. The motion sources that § *TAA:
  where motion comes from* read as excerpts are read in full first. References:
  [[Paper#High Quality Temporal Supersampling]] and [[Paper#A Survey of Temporal Antialiasing Techniques]].
  One test case is the thin bright line on Sponza's flower pot rims under a low light, which S14-T23 left.
  Its build cards are cut as **Story B2**. After `S15-D1`, by priority and not by dependency. *From the Backlog.*

### Story B2: TAA's build · ~3-4 cards · size after `S15-D3` · planned for Sprint 16

### Story C: Open E2b

- [x] **S15-D1** · Design E2b's clusters, depth pre-pass and culling · P1 · 🟢 Deep · 4-6h ·
  **done 2026-12-29**, vault `1bbe324` ·
  done: [[Renderer - Design]] decides:
  - the six points of [[Renderer - Clustered Shading Report]] § *What the paper and practice leave for
    E2b's card*;
  - whether the depth pre-pass comes with E2b, which moves its row in the [[Roadmap]] and amends ADR-028 §5;
  - how instances are culled per view, because today every view draws one shared draw list;
  - how a mesh's world matrix is interpolated (R17), and either whether instance interpolation moves to
    the GPU or the measurement that will decide it;
  - how the stress scene gets its hundreds of thousands of copies.

  Its build cards are cut as **Stories C2 and C3**. Read first: the report's § *Reading list for the E2b design
  card*. *From the Backlog (the depth pre-pass).*
- [x] **S15-D2** · Design compute shaders as assets · P1 · 🟠 Moderate · 2-3h ·
  **done 2026-12-29**, vault `d8eee0c` ·
  done: [[Renderer - Design]] decides how a compute shader is imported, stored, reloaded and named by the
  renderer's settings, because a `.teshader` holds a vertex and a fragment stage only
  (`engine/core/include/TechEngine/core/shader/Shader.hpp:20`). It also decides whether a `.terenderer`
  version bump may reset a project's own tonemap and anti-aliasing, which the next engine shader will
  probably trigger. Its build work joins **Story C2**. Waits on nothing. *From the Backlog (the reset).*
- [x] **S15-T6** · Compute and buffer read-back in the device · P1 · 🟠 Moderate · 2-3h ·
  **done 2026-12-29**, #317 (`51b09351`) ·
  done: by ADR-028 §5 and §6, `IRenderDevice` builds a compute program from GLSL source, dispatches it,
  issues the coarse memory barrier, and reads a buffer back. Both devices enforce the same misuse checks.
  A `[gpu]` case writes a storage buffer in compute and reads it back; the null device covers the checks
  headless. Shows itself: a GPU zone around a dispatch, which needs new device surface, because zones open
  only in `beginRenderPass` today. The shader asset is `S15-D2`'s. Waits on nothing.

### Story C2: Many lights

Cut by `S15-D1` on Dec 29, from [[Renderer - Design]]'s *Many lights*, *The depth pre-pass* and *The
stress scenes* sections, and split from the objects the same day (Miguel). `S15-D2` added
`S15-T20`, which builds the shader asset that `S15-T11` and `S15-T13` wait for.

- [x] **S15-T20** · Compute shaders as assets · P1 · 🟠 Moderate · 2-3h ·
  **done 2026-12-29**, #316 (`d1bc1d93`) ·
  done: by [[Renderer - Design]] § *Compute shaders as assets*, a `<Name>.comp.glsl` imports, at startup too,
  into a `.teshader` with one compute stage, and both re-imports keep its id. `.terenderer` version 9 counts its
  shaders, and the two committed files are rewritten with their values kept. Render's copy holds the
  compute text. Tests (headless): the round-trip, compute refused beside another stage, a compute source
  that shares a pair's name refused, and a settings file with fewer shaders that keeps its tonemap and
  anti-aliasing through the refresh. Shows itself: the Inspector lists a selected shader's stages with
  their source paths, read-only (Miguel, Dec 29); built, but no shader can be selected yet, because the browser
  does not list engine assets. No engine shader uses compute yet; `S15-T11` brings the
  first. Waits on nothing.
- [x] **S15-T17** · The depth pre-pass · P1 · 🟠 Moderate · 2-3h ·
  **done 2026-12-30**, #320 (`78613815`) ·
  done: by § *The depth pre-pass*, the opaque draws write depth first in their own pass, and the forward
  pass lights only the nearest opaque surface. The pipeline can turn colour writes off, on both devices.
  *Wireframe* skips the pre-pass. Tests: a headless case that a clear after such a pipeline is still
  allowed, and `[gpu]` cases that the image is the same with and without the pre-pass, at 1× and 4×, for
  opaque, mirrored, double-sided and cut-out draws. Shows itself: its GPU zone, and the *Depth pre-pass*
  switch in the *Renderer* panel's *Debug* section, for the scene view only. Waits on nothing. Added at
  review (Miguel, Dec 30): the *Depth* scene view mode.
- **`S15-T15`, *Copy the selection over a grid*, was dropped on Dec 30** (Miguel, at its `/card-start`): an
  editor command is too much work for two stress scenes. `S15-T16` and `S15-T19` each spawn their own
  objects with code that is not merged ([[Renderer - Design]] § *The stress scenes*).
- [x] **S15-T19** · Build and measure Bistro at night · P1 · 🟠 Moderate · 1-2h ·
  **done 2026-12-31**, vault `730263e`, no PR; measured with the lights moving ·
  done: by § *The stress scenes*, Bistro (or Sponza, if its import is late) with hundreds of local lights,
  spawned by code that is not merged, runs in an exported runtime, and [[Renderer - Design]] records the "before", by § *The stress scenes:
  measuring*: its frame rate, GPU zones and render thread time, with the depth pre-pass on. It is
  measured with the lights still. A local System that is not merged moves them up and down, to look at the
  frame and later to check `S15-T11`. `S15-T11` measures the "after". After `S15-T3` and
  `S15-T17`. It does not wait for `S15-T16` (Miguel, Dec 31).
- [x] **S15-T11** · Light tiles and depth bins · P1 · 🟢 Deep · 4-6h ·
  **done 2027-01-01**, #324 (`174e7748`); Bistro at night runs at 177 fps with 512 lights ·
  done: by § *Many lights: tiles and depth bins*, each view fills a mask per 32-pixel tile in compute and
  a mask per depth bin on the CPU, and the forward pass shades only the lights set in both. Tests
  (headless): a light's first and last bin, a light behind the camera or past the far plane, and the
  spot light's sphere on both sides of 45°. A `[gpu]` case proves that culling changes no pixel. Shows
  itself: a GPU zone, and the runtime's *Window* zone before and after in `S15-T19`'s scene, which
  is measured again and compared with `S15-T19`'s run; [[Renderer - Design]] records the "after". A result under
  60 fps is recorded with its largest cost, and decides whether occlusion culling comes forward. With
  `S15-T19`'s local System moving the lights, none pops or flickers. It adds the first compute
  shader to the settings and builds its program. After `S15-T6`, `S15-T20` and `S15-T19`.
- [x] **S15-T12** · The light views · P1 · 🟡 Light · 1-2h ·
  **done 2027-01-01**, #326 (`eb58ebbb`); it also removed the depth pre-pass switch (Miguel) ·
  done: by § *Many lights: the light views*, *Tile lights*, *Depth bin lights* and *Shaded lights* are
  scene view modes in the *Renderer* panel's *Debug* section, with the tiles' edges, the bins' bands and
  the ramp's numbers. A `[gpu]` case checks each mode's colour for a known light count. Shows itself: the
  modes. After `S15-T11`.

### Story C3: Many objects

From [[Renderer - Design]]'s *Many objects* and *The stress scenes* sections. What does not fit
carries to Sprint 16.

- [ ] **S15-T16** · Build and measure the object field · P1 · 🟠 Moderate · 1-2h ·
  done: by § *The stress scenes*, a grid of hundreds of thousands of cubes and spheres, lit only by the sun
  and spawned by code that is not merged, runs in an exported runtime, and [[Renderer - Design]] records the "before" for both of its cameras, by
  § *The stress scenes: measuring*: its frame rate, GPU zones and render thread time, with the
  depth pre-pass on. `S15-T14` measures the "after". After `S15-T3` (its 1080p window, a local edit),
  `S15-T17` and `S15-T11`.
- [ ] **S15-T13** · Group draws once per packet, and interpolate on the GPU · P1 · 🟢 Deep · 4-6h ·
  done: by § *Many objects: interpolation* and the grouping rows of § *Many objects: grouping and
  culling*, draws are grouped only when a packet arrives or a mesh or material copy changes, and one
  compute pass a frame writes the interpolated worlds, so a turning mesh no longer shrinks between two
  ticks. The packet's instances carry their world rotation.
  Tests (headless): the matching, for reordered, new, vanished and reused entities. A `[gpu]` case covers
  a half turn (R17), a sheared mesh and both ends of the blend. Shows itself: a GPU zone and the render
  thread's frame time. It adds its compute shader to the settings. After
  `S15-T6`, `S15-T20` and `S15-T16`.
- [ ] **S15-T14** · Cull instances per view on the GPU · P1 · 🟢 Deep · 3-4h ·
  done: by § *Many objects: grouping and culling*, `GpuMeshSlot` carries its box, each view's compute pass
  writes its visible instances and counts, and blended draws keep the CPU's. `[gpu]` cases: an instance
  outside the view is not drawn, one across its edge is, and two views in one frame each draw their own.
  Shows itself: a GPU zone, and the submitted and visible counts in the stats. The
  object field is measured again, by § *The stress scenes: measuring*, and [[Renderer - Design]] records its
  "after". A result under 60 fps is recorded with its largest cost. After `S15-T13`, `S15-T2` and `S15-T16`.
- [ ] **S15-T18** · See the culling from outside · P2 · 🟡 Light · 1-2h ·
  done: by § *Many objects: seeing the culling*, *Scene view culling* in the *Renderer* panel's *Debug*
  section picks *Scene camera* (the default), *Game camera* or *Off*, and *Game camera* also draws the
  frustum it culls with. `[gpu]` cases: with *Game camera*, an object in the scene view but outside the
  main camera is not drawn, and with *Off* it is; with no main camera, the scene camera culls. Shows itself:
  the choice. After `S15-T14`.

### Story D: Lane cards from the Backlog

- [x] **S15-T7** · Component registration reads its own tag · P3 · 🤖 Auto · 1-2h ·
  **done 2026-12-31**, #322 (`994b9c21`) ·
  done: `registerComponent`'s three overloads read `T::tag` and take no tag argument, as `registerEvent`
  does; a component with no tag does not compile; and every caller and test component follows. The case
  *a component type cannot be registered under conflicting tags* (`ComponentRegistryTests.cpp:220`) and the
  check behind it (`ComponentRegistry.cpp:74`) are deleted, because one type can no longer have two tags.
  The check that two types cannot share a tag stays. No component's tag changes, so scene files read as before.
- [x] **S15-T8** · Two missing editor tests · P3 · 🤖 Auto · 1h ·
  **done 2027-01-01**, #325 (`a1dc144b`) ·
  done: a case in `EditSessionTests.cpp` proves that a field's value names reach its `FieldRow::options`,
  and that `labels.options` is cleared. A case in `EditorAppTests.cpp`, on the null device, proves that
  closing the editor cancels a create that is still running. No engine code changes; if a case finds a
  bug, the lane reports it and stops. **Not before `S15-T7` is in Done**, because both edit the same test files.
- [x] **S15-T9** · The delete warning counts every user of a file · P3 · 🤖 Auto · 1h ·
  **done 2026-12-31**, #323 (`e117e382`) ·
  done: `PreviewDeleteCommand` also reads the references of a project's `.terenderer` files, and when the
  open scene's file cannot be read it still counts the live scene's references. Tests (headless): deleting
  a shader that a project's `.terenderer` names lists that file; and with an unreadable open scene file,
  an asset that the live scene uses still lists the scene.
- [x] **S15-T10** · Reorder root entities in the hierarchy · P3 · 🤖 Claude · 2-3h ·
  **done 2026-12-30**, #319 (`6df1d936`) ·
  done: a drop between two roots places the dragged entities there, for one entity or several, and for
  children that become roots; a drop on empty space still puts them last. `EditorSnapshot::resolveDrop`
  gives a root position and `ReparentEntityCommand` passes it to `Scene::reorderChild` and `unparent`,
  which already accept one. A drop that changes nothing is refused, each move leaves one undo record that
  holds the old position, and the two comments that say roots have no order are deleted. Tests (headless):
  the resolved positions, the resulting order for one and several entities, and the records. Shows itself:
  the drop line between two roots, which needs Miguel's visual check. **Not before `S15-T2` is in Done**,
  because both change `EditorSnapshot`.

### Story E: Prepare Sprint 16 (standing)

- [ ] **S15-D4** · Prepare Sprint 16 · P1 · 🟠 Moderate · 2-3h ·
  done: `/sprint-prep` wrote Sprint 16's goal and draft cut into this sprint note. Runs in week 2, Tuesday
  to Thursday: planned for **Tue Jan 12**, so a weekday fire follows it.
- [ ] **S15-P1** · Check Sprint 16's cut · P2 · 🤖 Auto · report-only ·
  done: a run report reads Sprint 16's cut in this note against the design notes, the code, the
  [[Backlog]] and [[Known Issues]], and lists what the cut missed: *Decided* rows the goal consumes with no
  card, open questions that block a card, fired Backlog entries the cut neither took nor declined, Known
  Issues that touch a card, `done:` clauses with no referent, and candidate 🤖 Claude features. It decides
  nothing. **Not before `S15-D4` is in Done**: a fire before that leaves it in To Do.

## Order

- **E2:** `S15-T1` → `S15-T2` → `S15-T3` → `S15-T4` → `S15-T5`.
- **E2b:** `S15-D1`, `S15-D2` and `S15-T6` → Stories C2 and C3. `S15-D1` → `S15-D3`.
- **Story C2 comes before Story C3** (Miguel, Dec 31). The light tiles and the object culling do not depend on
  each other, and this way each scene is finished before the next one starts, with one throwaway branch
  in use at a time.
- **Each scene's "before" is measured before its own change** (Miguel, Dec 30): `S15-T19`, then `S15-T11` for
  Bistro, and `S15-T16`, then `S15-T14` for the field.
- **`S15-T11` is the first compute card,** which was `S15-T13`. The fix for the shrinking meshes, in `S15-T13`,
  waits for it.
- **Story C2:** `S15-T19` → `S15-T11` → `S15-T12`.
- **Story C3:** `S15-T16` → `S15-T13` → `S15-T14` → `S15-T18`, after Story C2. What carries to Sprint 16 comes from the end of
  this story first.
- **`S15-T2` is a lane card on E2's path.** If its PR is not merged by **Mon Jan 4**, `S15-T3` starts
  without it, and Bistro is imported again later.
- **Suggested days:** `S15-T1` by Wed Dec 30, so a fire can take `S15-T2` before the weekend. `S15-T3` on the deep day of Jan 2-3, and the other day stays light. `S15-T4` and `S15-T5` close
  E2 in week 1.

## 🤖 Lanes

- 🤖 Claude features: `S15-T2` (P1, waits for `S15-T1`) and `S15-T10` (P3, waits for `S15-T2`).
- 🤖 Auto cards: `S15-T7` and `S15-T9` (done Dec 31), `S15-T8` (done Jan 1) and `S15-P1` (report-only).
- Standing prep: `S15-D4` (Tue Jan 12), then `S15-P1` on the next weekday fire.
- PR load: 5 PRs over two weeks, under the limit of about 5 a week. Review cost: about 2 hours.
- **Lane status:** enabled, with no paste owed ([[Autonomous Lane - Routine Prompt]] § *Routine configuration*).

## Definition of Done

- [ ] E2's demo is recorded: an exported runtime plays a camera path through Sponza and one through Bistro,
      and the [[Roadmap]] marks E2 done (`S15-T1` to `S15-T5`).
- [x] [[Content Pipeline - Brief]] § *Numbers* has Bistro's import and load times, and its frame rate at
      1080p is recorded (`S15-T3`). Measured on Dec 30: 596 fps, in [[Renderer - Brief]] § *Numbers*.
- [x] [[Renderer - Design]] decides E2b's light culling, instance culling, pre-pass and compute shader assets, and Story
      C2's and C3's cards are cut (`S15-D1`, `S15-D2`). Dec 29, vault `1bbe324` and
      `d8eee0c`.
- [x] A compute shader writes a buffer that the CPU reads back, on the GL device (`S15-T6`), and at least
      one Story C2 or C3 card is merged. Dec 29: #317 (`51b09351`), and `S15-T20` in #316 (`d1bc1d93`).
- [ ] TAA's mechanism is decided and Story B2's cards are cut (`S15-D3`).
- [ ] Sprint 16's draft cut is in this note, and `S15-P1` has checked it.

## Capacity note

- **Slots, from [[Dashboard]] § *Rhythm*:** 4 weekday 🟢, 4-6 weekend 🟢, 2 🟠 and 2 🟡 in the two normal
  weeks. The extra days, Dec 29 to Jan 1, add about one more 🟢. Nothing is sized from Sprint 14's holiday pace.
- **Committed:** 2 🟢 (`S15-D1`, `S15-D3`), 5 🟠 (`S15-T1`, `S15-T3`, `S15-T6`, `S15-D2`, `S15-D4`) and 2 🟡
  (`S15-T4`, `S15-T5`), plus about 2 hours of lane reviews. Two 🟠 fit the Fridays and three take a 🟢 slot, so
  about 5 of the 8-10 🟢 are used.
- **Left for Stories C2 and C3:** 3-5 🟢, plus the extra one. What does not fit carries to Sprint 16.
- **Card mix:** 10 Dev, 4 Design, 0 Bug and 1 Process at the fit. `S15-D1` added 9 Dev, and `S15-D2` one.
- **Drop order:** `S15-T10`, `S15-T9`, `S15-T8` and `S15-T7`, then `S15-D3` with Story B2, then Story C3's and C2's later
  cards. E2's demo is not cut.

## Sprint review (end)

<!-- Keep this section while the sprint is active. Fill it at the end. -->

- Link what shipped and the demo or artifact that proves it.

Retrospective: [[07 Journal]]
