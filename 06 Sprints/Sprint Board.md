---

kanban-plugin: board

---

## 📥 Backlog

- [ ] Full backlog → [[Backlog]]


## Story A: Close E2

- [ ] **S15-T4** · Choose the default curve · P1 · 🟡 Light · 1h · after S15-T3
- [ ] **S15-T5** · Record E2's internal demo · P1 · 🟡 Light · 1-2h · after S15-T1 to S15-T4


## Story B: TAA

- [ ] **S15-D3** · Design TAA · P2 · 🟢 Deep · 4-6h


## Story C: Open E2b



## Story C2: Many lights

- [ ] **S15-T11** · Light tiles and depth bins · P1 · 🟢 Deep · 4-6h · after S15-T6, S15-T20, S15-T14 and S15-T19
- [ ] **S15-T12** · The light views · P1 · 🟡 Light · 1-2h · after S15-T11


## Story C3: Many objects

- [ ] **S15-T16** · Build and measure the object field · P1 · 🟠 Moderate · 1-2h · after S15-T3 and S15-T17
- [ ] **S15-T13** · Group draws once per packet, and interpolate on the GPU · P1 · 🟢 Deep · 4-6h · after S15-T6, S15-T20 and S15-T16
- [ ] **S15-T14** · Cull instances per view on the GPU · P1 · 🟢 Deep · 3-4h · after S15-T13, S15-T2, S15-T16 and S15-T19
- [ ] **S15-T18** · See the culling from outside · P2 · 🟡 Light · 1-2h · after S15-T14


## Story D: Lane cards from the Backlog



## Story E: Prepare Sprint 16

- [ ] **S15-D4** · Prepare Sprint 16 · P1 · 🟠 Moderate · 2-3h · Tue Jan 12
- [ ] **S15-P1** · Check Sprint 16's cut · P2 · 🤖 Auto · report-only · not before S15-D4 is in Done


## 🔨 In Progress



## 👀 Review / Demo



## ✅ Done: Sprint 15

- [x] **S15-T8** · Two missing editor tests · #325 (`a1dc144b`) · 2027-01-01 · Built by the lane. The tests found no bug in the code, but the design notes were wrong: only `shutdown()` cancels a running create, and `~EditorApp` just waits for it ([[Backlog]] § *editor & tooling*). The close case starts its create through the Asset Browser's menu and dialog, because the task board is private and the card allowed no engine change. It depends on a create of 3000 meshes outlasting one call. Seen: nothing to see, by the PR. This entry is built from the card, the PR and the diff only, because the PR has no review conversation. Unblocks nothing, and completes Story D.
- [x] **S15-T19** · Build and measure Bistro at night · vault `730263e`, no PR · 2026-12-31 · Bistro runs at 11 fps with 512 lights on the RTX 3080. Each light adds about 0.18 ms, so 60 fps is lost between 64 and 128 lights ([[Renderer - Design]] § *The stress scenes: Bistro at night, before*). Two clauses changed at `/card-start` (Miguel): the run without the pre-pass was dropped, so no card says whether it pays with hundreds of lights, and the wait for `S15-T16` was dropped with it. The lights were moving, though the card asked for them still; that should change little until tiles pick the lights, so later runs keep them still. Written and then dropped: a 16 × 16 grid of lights, because doubling the count would have moved every light. The scene edit also dimmed Bistro's own sun from 10 to 0.5 lux, and Miguel kept it, so `S15-T4` and `S15-T5` meet a dim Bistro. Retro: the first four traces recorded the editor, because it was open and held Tracy's port; close it before measuring the runtime. Seen: yes, two screenshots of the exported runtime at 512 lights. Its part of `S15-T14` and `S15-T11` is done, and both wait for other cards; Story C2 stays open.
- [x] **S15-T9** · The delete warning counts every user of a file · #323 (`e117e382`) · 2026-12-31 · Built by the lane. The card said "cannot be read", and the lane counted three cases as that: a scene file with broken contents, one gone from disk, and one already gone from the index. So the live scene is now checked before the files and on its own, instead of being added to what its file gave ([[Content Pipeline - Design]] § *Deleting an asset as built*). Seen: nothing new to see, by the PR; the dialog is the same, and its list can hold more files. This entry is built from the card, the PR and the diff only, because the PR has no review conversation. Unblocks nothing; Story D stays open with `S15-T8`.
- [x] **S15-T7** · Component registration reads its own tag · #322 (`994b9c21`) · 2026-12-31 · Built by the lane. The card did not name the check that refuses a component with no tag, so the lane added a public concept, `ComponentType`, after `EventType`; it merged unchanged. Only registration asks for it: storage and queries still take any `ComponentValue`, tag or not ([[Scene - Design]] § *Registration and serialization seam*). Seen: nothing to see. This entry is built from the card, the PR, the run report and the diff only, because the PR has no review conversation. Unblocks `S15-T8`; Story D stays open with it.
- [x] **S15-T3** · Measure Bistro · vault, no PR · 2026-12-31 · Bistro holds 596 fps at 1080p with MSAA 4× on an RTX 3080 held to 70% power, so nothing goes to `S15-T19` ([[Renderer - Brief]] § *Numbers*; import, load and texture memory are in [[Content Pipeline - Brief]] § *Numbers*). Miguel closed it on Bistro alone: Sponza was not measured, and nobody checked whether glass draws in the wrong order. The card's *View* zone had no referent, because the runtime names its forward pass *Window*. The scene has a sun but no sky, so the sky's cost is not in the numbers. The first glTF copy came in white and fully metal, because it names its textures and materials through two extensions that import does not read, so a repaired copy was measured; what import misses is in the [[Backlog]] § *editor & tooling*. The 1080p window and the first-frame log line are local edits that are never merged, and `S15-T16` and `S15-T19` need them too. Seen: Bistro in the editor, with distant surfaces that flicker and white lines on thin edges (both in the [[Backlog]]). Retro: the PC restarted three times on Dec 30 with a GPU driver error (0x116), cause not known. Unblocks `S15-T4` and, with `S15-T17`, `S15-T16`; Story A stays open.
- [x] **S15-T17** · The depth pre-pass · #320 (`78613815`) · 2026-12-30 · The design note said that the opaque forward pipelines stop writing depth, but with the *Depth pre-pass* switch off they still have to, so there is a third pipeline set for the forward pass after a pre-pass ([[Renderer - Design]] § *The depth pre-pass*). The card's headless case, a clear after a pipeline that writes no colour, could not catch the bug it was for, because the null device has no colour mask; a `[gpu]` case covers it. Claude's scaffold advice gave the pre-pass its own draw loop, and Miguel turned it down for one loop that both passes share, `drawBatches`. The *Depth* view mode joined the card at review, at his request. On Sponza, with few lights, the pre-pass costs more than it saves, about 50 µs by a rough reading; `S15-T19` measures its cost with hundreds of lights, but no card measures the frame without it (Miguel, Dec 31). Seen: Sponza looks the same with the switch on and off, the GPU zone shows in Tracy, and Nsight shows the scene in the depth buffer. For the *Depth* view: not recorded. The PR has no review conversation, because the review ran in the session. Its part of `S15-T16` and `S15-T19` is done, and both wait for other cards; Story C2 stays open.
- [x] **S15-T10** · Reorder root entities in the hierarchy · #319 (`6df1d936`) · 2026-12-30 · Built by the lane, and merged with both *Decisions I took* unchanged; the PR has no comment on them. One of them reaches past the roots: an entity that a move leaves in place gets no undo record under a parent either, where it used to leave one and mark the scene as edited. The other refuses a drag of the last root onto the empty space, because it changes nothing. The card went against a *Decided* row, which let several entities drop at the root only while one of them was a child; they now all move together, and the row is corrected ([[Editor - Design]] § *The hierarchy panel*). Seen: not seen when the PR opened, and nothing recorded since. A test drags rows in the real panel, but it checks the order and not the drop line. This entry is built from the card, the PR and the diff only, because the PR has no review conversation. Unblocks nothing; Story D stays open.
- [x] **S15-T2** · Mesh bounds, and `F` frames the real size · #318 (`709ce1d1`) · 2026-12-30 · Built by the lane, and merged with all six *Decisions I took* unchanged; the PR has no comment on them. Three calls went past the card. A mesh whose box does not fit its slot is refused at load, so a forgotten `updateSlotBounds` fails there instead of culling the mesh later ([[Content Pipeline - Design]] § *Mesh bounds as built*). Zoom and pan also measure their distance to the center of the bounds, because the pivot can be far from what `F` just framed. An entity with no mesh under it is framed from 1.5 m, not 2.5 m. Not tested: a source mesh with an infinite or NaN vertex, which can now import and then fail to load. Seen: not recorded; the PR says that nobody had looked at the focus in a window. This entry is built from the card, the PR and the diff only, because the PR has no review conversation. Unblocks `S15-T3`, `S15-T10` and, with `S15-T13`, `S15-T14`; Story A stays open.
- [x] **S15-T6** · Compute and buffer read-back in the device · #317 (`51b09351`) · 2026-12-29 · The card asked for "new device surface" that no artifact described, so its shape was settled at `/card-start`: a compute pass that holds any number of dispatches ([[Renderer - Design]] § *The device*, row *Compute*). Claude first recommended one `dispatch` call with its own zone, and Miguel turned it down, because `S15-T14` needs two dispatches under one zone. He also chose an explicit barrier over one that the pass's end issues. Review found that `dispatch` never checked for an open compute pass, so one inside a render pass would have replaced the bound pipeline's program with no check fired; fixed before the merge. "Shows itself" is built but not seen: no engine pass dispatches until `S15-T13`, so the GPU zone has not been checked in Tracy. Seen: nothing to see. Retro: the card's own tests had caught the missing check, but CLion's rerun of the failed tests ran one unrelated test and showed green. `ctest --rerun-failed` picks the right ones. The PR has no review conversation, because the review ran in the session. Unblocks `S15-T11` and `S15-T13`, and completes Story C.
- [x] **S15-T20** · Compute shaders as assets · #316 (`d1bc1d93`) · 2026-12-29 · The "Shows itself" clause could not be met: the asset browser never lists engine assets (S12-D2) and nothing creates a shader in a project, so no shader can be selected. Miguel kept the Inspector's stage list for later ([[Backlog]]). The design note had missed a trap: the startup import marked a name as handled before it imported it, so a refused compute source would have hidden the pair of its name. Now only a pair's sources are marked ([[Renderer - Design]] § *Compute shaders as assets*). Written and then deleted in review: a second copy of the shared-name check. Review also found the compute rule inverted, so a compute shader was written and could not be read back. Seen: Miguel ran the editor during the review, before its three fixes, and it looked the same. The scene was not named, the stage list was not seen, and the PR has no *Verification* section. Retro: the editor ran with no errors over that inverted rule, because no engine shader uses compute yet, and the card's tests had not been built when the review ran. The PR has no review conversation, because the review ran in the session. Unblocks `S15-T11` and `S15-T13`, which now wait only for `S15-T6`; Story C2 stays open.
- [x] **S15-D2** · Design compute shaders as assets · vault `d8eee0c` · 2026-12-29 · The card asked whether a version bump may reset a project's tonemap and anti-aliasing, and the answer removed most of the bumps instead: `.terenderer` will count its shaders, so a new one no longer changes the version ([[Renderer - Design]] § *Compute shaders as assets*). The rest followed Miguel's steer that compute should differ little from the other shaders: the same `.teshader`, with one compute stage. `SHADER_KIND` stays at 2, because a bump would have made startup create a second copy of each engine shader with a new id. Two lines of the note were wrong since #267 and are corrected: startup re-imports a changed engine shader, not only *Reload shaders*. Miguel added the Inspector's list of a shader's stages, which gives `S15-T20` something to see. Not confirmed: whether Godot's shader file also holds vertex and fragment stages, because its docs do not say. Nothing to see: a design card. Unblocks `S15-T20`, which `S15-T11` and `S15-T13` wait for; Story C stays open with `S15-T6`.
- [x] **S15-T1** · Check generated tangents · #315 (`3766f6bc`) · 2026-12-29 · The sign was wrong, and the upload line that the card named was only half of it: import and upload both negated a glTF file's `w`, so file tangents came out right, while generated ones were negated once and drew their bumps upside down. Miguel chose to remove both negations instead of adding a third, against two *Decided* rows, now corrected ([[Content Pipeline - Design]] § *The import's streams*, [[Renderer - Design]] § *Decided*, *Which way V runs*). So the card's "imported again" clause changed: the six generated meshes were already right, and the 102 Sponza meshes with file tangents had `w` rewritten in place, because re-import no longer exists. The old test agreed with the bug, because its quad had a `w` that real glTF files do not have. The question of a normalized or a raw frame has a new owner, because neither Khronos model can show the difference ([[Lighting - Design]] § *Open questions*). Seen: `NormalTangents.tescene` in *Normals* and *Lit*, with and without a sky, and Sponza unchanged. The "before" image was dropped. Retro: it was lost because Claude started editing without asking whether it had been taken. File tangents from formats other than glTF stay untested ([[Backlog]]). The PR has no review conversation, because the review ran in the session. Unblocks `S15-T2`; Story A stays open.
- [x] **S15-D1** · Design E2b's clusters, depth pre-pass and culling · vault `1bbe324` · 2026-12-29 · The clusters in the title were not designed: Miguel took a bit mask per screen tile and per depth bin, which drops no lights and is what Unity URP and Godot ship. That left two of the report's six questions, occupied clusters and the cap, with no referent. He kept to raster techniques with no temporal cleanup, and reversed one proposal: the depth pre-pass comes in E2b, not E3 ([[Renderer - Design]] § *Many lights: tiles and depth bins*, § *The depth pre-pass*). The card's "copies of the reference models" could not hold 60 fps before mesh LOD, so the brief now asks for a room of small meshes, and Bistro or Sponza as the second scene. Written and then dropped: a bug card for turning meshes that shrink, because `S15-T13` fixes it, and a freeze switch, replaced by Miguel's idea of culling the scene view with the game camera. ADR-028 §5 was amended before the measurement it asked for: the only timing is a stand-alone copy of the CPU steps, so `S15-T16` gives the first real one. Retro: two research agents disagreed on what Unity and Godot ship, and our own report had Godot wrong; reading the engines' source settled it. Persson, Doom Eternal and idTech 6 stay unread. Nothing to see: a design card. Unblocks `S15-D3`, and Stories C2 and C3 with `S15-T6` and `S15-D2`; Story C stays open with those two.




%% kanban:settings
```
{"kanban-plugin":"board"}
```
%%