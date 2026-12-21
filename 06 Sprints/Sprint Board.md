---

kanban-plugin: board

---

## 📥 Backlog

- [ ] Full backlog → [[Backlog]]


## Story A: Asset edit path and transactions

- [ ] **S14-T10** · Cache copy-and-swap, D13 guard and R10 GPU commit · P1 · 🟠 Moderate · 2-3h
- [ ] **S14-T11** · `EditTransaction`, shared command helper and dirty asset tracking · P1 · 🟠 Moderate · 2-3h
- [ ] **S14-T12** · Live `Material` and `.terenderer` editing in the Inspector · P1 · 🟢 Deep · 4-6h · after S14-T10 and S14-T11
- [ ] **S14-T13** · GL sampler-object pool and live `TextureSampler` editing · P2 · 🟠 Moderate · 2-3h · after S14-T10 and S14-T12


## Story B: Anti-aliasing

- [ ] **S14-T14** · Multisampled textures and alpha-to-coverage in the device · P1 · 🟠 Moderate · 2-3h
- [ ] **S14-T15** · MSAA in the frame: the setting, the targets and the resolve · P1 · 🟢 Deep · 4-6h · after S14-T14
- [ ] **S14-T16** · Anti-aliasing in the *Renderer* panel · P2 · 🟡 Light · 1-2h · after S14-T15


## Story C: Camera paths

- [ ] **S14-T5** · Per-segment speed easing (Should) · P3 · 🤖 Auto · 1-2h · not before S14-T1 and S14-T4 are in Done


## Story D: Lighting, renderer and scene polish

- [ ] **S14-T6** · Texture debug names for GPU captures · P3 · 🤖 Auto
- [ ] **S14-T8** · Spot cone boundaries and two-field component bounds · P2 · 🟠 Moderate · 2-3h


## Story E: Prepare Sprint 15

- [ ] **S14-D3** · Prepare Sprint 15 · P1 · 🟠 Moderate · 2-3h · Tue Dec 29
- [ ] **S14-P1** · Check Sprint 15's cut · P2 · 🤖 Auto · report-only · not before S14-D3 is in Done


## Story F: More than one scene in the editor

- [ ] **S14-T21** · The *Project Settings* window and the startup scene · P1 · 🟠 Moderate · 2-3h · after S14-T19
- [ ] **S14-T22** · Reopen the last scene, with each scene's camera · P2 · 🟠 Moderate · 2-3h · after S14-T19


## 🔨 In Progress



## 👀 Review / Demo

- [ ] **S14-T7** · Scene view EV100 readout in the Renderer panel · P2 · 🤖 Auto · #295 (`S14-T7/scene-view-ev100-readout`) · green on Linux, 2046 passed · Miguel: review and merge, and delete the PR body's footer by hand


## ✅ Done: Sprint 14

- [x] **S14-T9** · `Scene` tree-order walk replacing hand-written walks · 🤖 Claude · #294 (`f3cad895`) · 2026-12-21 · Merged with all 5 *Decisions I took* kept and none reversed; the PR has no review conversation, so nothing records what was weighed. The card's open choice landed as depth-first: `SceneAsset::write` now lists rows in tree order, so the first re-save of each existing `.tescene` reorders its rows once ([[Scene - Design]] § *Built-in hierarchy*). Not in the card: `Scene::getChildCount`, a new public getter, which turns the [[Backlog]]'s *append a child as the last one* entry into a mechanical fix. Left for the next `engine/core` sweep: `Scene::destroyEntity` still collects its subtree with its own loop. Story D still holds `S14-T6` to `S14-T8`.
- [x] **S14-T20** · Create a scene from the browser · #293 (`ec45796f`) · 2026-12-20 · The one writer is `CreateSceneCommand::writeNewScene`, which builds only the bytes: the command writes them at the first free name through `claimFirstFree`, and the first-launch fallback writes them as `Startup.tescene` through `EditorApp::createAsset` ([[Editor - Design]] § *Creating a scene*). The request carries no side, so the command reads it from the output path, because `AssetPaths::sideOf` refuses a bare `assets/server` (settled at `/card-start`). With the triangle gone, an unindexed `Triangle.temesh` no longer stops a first launch, which closed that [[Backlog]] entry. Retro: the first push was red on every leg, with two tests failing: the server check compared `project://assets/server` against `assets/server`, the trap `/card-start` had named, and the Sun had no rotation, so it shone level; Claude fixed both in the PR's second commit. Also in the PR, not in the card: `EditorApp::logSelectedTransform`, the debug log of the selected entity's transform, is deleted. The PR has no description or review conversation, and nothing records a `/card-review` or a windowed check of a new scene's camera view. Story F completes with `S14-T21` and `S14-T22`.
- [x] **S14-T19** · Open a scene from the browser · #292 (`7d48d03e`) · 2026-12-20 · Against the note, the open is one `OpenSceneCommand::open` that the startup load calls as well as the command and the save, so the first snapshot already names the scene; the snapshot carries the open scene's `SceneFile` (its id and path), not only its id, so the title needs no lookup; and `AfterSave::Open` holds the open command itself ([[Editor - Design]] § *Opening a scene*). Two gaps the note left were settled at `/card-start`: a double-click on the open scene never asks, and a server scene does not open. `/card-review` caught three bugs before merge: the Inspector's reset requested focus for the name field instead of dropping its edit, so the first selection after every launch took the keyboard; a failed open from the browser logged nothing; and the title resolved the scene's path through `FileAccess` on every frame instead of `AssetPaths::nameOf`. Retro: the first fill of the open-scene check tested `m_sceneHandle->valid()`, which would have refused every switch, and was caught in session; the first push failed diff coverage at 73%, fixed by moving the prompt's choices into `EditorApp::handleCloseChoice` and testing them in a window; Claude's build attempt from its own PowerShell wiped `build/windows/CMakeCache.txt`, as at S14-T17. Also in the PR: `CONVENTIONS.md` § *Members*. The PR has no review conversation, and no windowed check of opening scenes is recorded. Unblocks `S14-T20` to `S14-T22`.
- [x] **S14-T18** · A scene load reports a reference that already Failed · #291 (`67d99a73`) · 2026-12-20 · The `done:` clause's `ResourceCache::getError` had no referent for this caller: it took only a typed handle, and `acquireReferences` holds raw slots, so a `getError(ResourceSlotId)` overload now sits beside `getState`'s ([[Resources - Design]] § *Reference fields*). In the editor, a Failed entry under a held scene comes only from a refused placement or assignment, so the test builds it with `addDependency`. Only the slots the scene added are checked: a shared mesh that is Ready while its material Failed still passes a second load, though a first load fails, which joined the Backlog's R09 entry. Retro: the first fill checked the scene's own entry, which is always Ready, and the new test caught it; the in-session review then moved the loop off the `unordered_map` into walk order and turned three unreachable `Malformed` returns into `TE_CHECK`s, lines that no test could cover under the 85% diff coverage gate. The PR has no description or review conversation, and no `/card-review` ran. Unblocks `S14-T19`.
- [x] **S14-D4** · Design opening and creating scenes in the editor · vault `bc7592f` · 2026-12-20 · Against the card and the brief: Miguel took Unreal's split at `/card-start`, without `/triage`, so the editor reopens each user's last scene and its camera (pulled from T8) and the startup scene is set in a *Project Settings* window, not the browser; the card's "how the browser sets the startup scene" and "a switch resets the scene view's camera" lost their referents ([[Editor - Brief]] § *Decided*). The tree shaped the open: `SceneAsset::load` refuses a held scene, so opening the open scene does nothing, and `Scene::clear` raises every generation, so stale handles need no scene id in commands; a staging `Scene` was rejected ([[Editor - Design]] § *Opening a scene*). No ADR: ADR-024 §4 and [[Scene - Design]] already decide it. The Backlog's *Failed reference* entry fires on the first switch, so its scene-load half became `S14-T18`. Retro: the Unity and Unreal baseline was checked against their docs before writing, unlike S14-D1 and S14-D2; Unity's unsaved prompt is still from memory. Unblocks Story F (`S14-T18` to `S14-T22`).
- [x] **S14-T17** · Camera path keys named and ordered by time · #290 (`915b8078`) · 2026-12-20 · The rename rule the card proposed had no referent: Add Key names a key `Entity`, the `Name` default, so it would never have been numbered. At `/card-start` Miguel made every key's name derived from its time order, locked keys in the Hierarchy (Delete only), and folded the lock in, so the card grew from 🟡 Light to 🟠 Moderate ([[Cinematics - Design]] § *Decided*, *Key order and names*; the generic hook is [[Editor - Design]] § *Decided*, *An entity its parent orders*). `/card-review` caught three bugs before merge: the registry lookup was still a stub, so the lock never switched on; the read-only Inspector name passed `ImGuiInputTextFlags_ReadOnly` as `InputText`'s buffer size, an editable field writing past the string; and `orderKeys` pushed a path's other children behind the keys. Claude's first fix for that last one, moving only the keys front to back, was wrong too, so every child is now placed. Also not in the card, kept on it at review: the Timeline's horizontal scroll bar and named Interpolation and Easing dropdowns (`FieldLabels::options`, [[Editor - Design]] § *Fields*), which took the Inspector half of `S14-T5`'s card, since trimmed. Retro: the first push was red on every leg, because S14-T1's labels test still expected the old ranges, and a test Claude wrote read a registry record after a second registration had reallocated it (MSVC's debug heap and TSan saw it, the release legs passed); Claude's local check from Git Bash then overwrote `build/windows/CMakeCache.txt`. The PR has no review conversation, and nothing records a windowed check of the lock, the scroll bar or the dropdowns. Story C closes with `S14-T5`.
- [x] **S14-T4** · Timeline panel and inspector entity picker · #289 (`f4d5c841`) · 2026-12-20 · Two `done:` clauses had no referent: the editor snapshot carried no camera paths, so it now holds one built evaluator per path ([[Cinematics - Design]] § *Decided*, *Timeline data*), and the Inspector could not write an `Entity` field, because `core`'s `FieldVisitor` passed it by value and a static test kept it that way, so `visitEntity` now takes `Entity&` ([[Editor - Design]] § *Fields*). Against the note: the Inspector stays the one editor of a key's fields, and selecting a key parks the preview on it (Miguel at `/card-start`). The track is drawn by hand after ImGuizmo's ImSequencer and im-neo-sequencer were rejected. `/card-review` caught four bugs before merge: Add Key and Capture on a parked key made an accidental hard cut, Distribute collapsed turns in place and spread authored cuts (the Step rule was taken in that fix), closing the Timeline left the preview on, and the new commands refused silently. Retro: on this 🟢 card Claude wrote the scaffold, the ImGui drawing and the review fixes at Miguel's request, and diff coverage failed at 84% because the new senders and refusal branches had no test (`0ffb39a5`). The PR has no review conversation. Unblocks `S14-T5` and `S14-T17`, which finish Story C.
- [x] **S14-T3** · Scene-view path visualizers and editor preview override · #288 (`f9c8551f`) · 2026-12-19 · The `done:` clause's "game-view `PacketCamera`" had no referent: the game view reads the main camera's packet entry, so the preview overwrites the target camera's entry in place and flags it `previewed`, and that camera's frustum becomes the preview marker (Miguel's pick at `/card-start`; [[Cinematics - Design]] § *Decided*, *Editor preview while Stopped*). Against the note, extraction samples the path's line rather than `Visualizers`, and a cut between two keys at one time needed `CameraPathEvaluator::breaksAfter` made public, because `crossesCut` sees no time to cross. Not in the card: a see-through cube on each key's position, which added a second, alpha-blended triangle pipeline to the shape pass after a wireframe square and a wire cube were tried. `/card-review` caught three bugs before merge: the path record was written inside the segment loop (no record for a `Linear` or `Step` path, one duplicate per `Smooth` segment), the preview dropped the camera's scale, and look-at key markers pointed along the key's own rotation. Retro: the Claude-written cube broke the MSVC build with two arrays named `corners` in one function. The PR has no review conversation, and nothing records the preview seen in a window: no UI starts it until `S14-T4`. Unblocks `S14-T4`.
- [x] **S14-T2** · Runtime playback and cut-aware camera interpolation · #287 (`8416bca2`) · 2026-12-19 · The `done:` clause's `FramePacket::mainCameraCut` was never built. A one-tick flag is lost when the simulation runs several ticks per publish, or when the mailbox replaces a packet render never took, so the cut travels as `Camera::cutCount`, an unsaved counter, and `PacketHistory` snaps whenever two packets disagree on the count or on the main camera entity ([[Cinematics - Design]] § *Decided*, *Hard cut handling*). The entity check is the design condition the prep check found missing from the card. Against the note's step 1, the first frame shows the camera's saved pose for one tick, then cuts to key 0. The card answers the camera half of R17 ([[Renderer - Design]] § *Open questions*); meshes still lerp. The PR also groups Camera, Camera Path and Camera Path Key in one Add Component submenu, which was not in the card. Seen working in `runtime.exe` with `Space` and `R` (Miguel's recording, Dec 19). Unblocks `S14-T3` and `S14-T9`.
- [x] **S14-T1** · `CameraPath` components and `CameraPathEvaluator` · 🤖 Claude · #284 (`e81081ba`) · 2026-12-18 · Merged with all 10 *Decisions I took* kept and none reversed. The PR has no review conversation, so nothing records what was weighed. The `done:` clause's "`Step` (with cut flag)" landed as a query, `crossesCut(from, to)`, not as a flag on the sample ([[Cinematics - Design]] § *Decided*, *Evaluator shape*). Storing `easing` now leaves `S14-T5` with only the remapping and the Timeline's tooltips. The `Camera` ranges are now written twice, parked in [[Backlog]] § *core*. Unblocked `S14-T2` to `S14-T4`.
- [x] **S14-D2** · Research and design anti-aliasing · vault `e784d5f` · 2026-12-19 · One switchable setting (Off, MSAA 2×/4×/8×, TAA): MSAA cut as Story B2 (`S14-T14` to `S14-T16`), TAA designed by Sprint 15's first Design card ([[Renderer - Design]] § *Anti-aliasing*). No ADR: ADR-028 says nothing on anti-aliasing. The first pick was MSAA alone; the checked docs showed all three engines recommend TAA for photoreal scenes, and Miguel chose both, as games' video settings offer. Checking the open points changed the design: lavapipe offers only 1× and 4×, so "clamp to the GPU's maximum" became a per-format supported-count query, and a bindless `sampler2DMS` is allowed by the spec but unproven on drivers, so S14-T14's `[gpu]` case tests it. Retro, second card in a row: the baseline was first written from memory and framed wrongly ("MSAA suits forward"). Five papers validated after a full read; Golus's alpha-to-coverage post and the TAA survey were not readable. Unblocks Story B2.
- [x] **S14-D1** · Design the asset edit path and edit transactions · vault `f2a64e0` · 2026-12-19 · [[ADR-024]] §9 amended (`decision`) for in-memory copy-and-swap; [[ADR-027]] unchanged. Chose a GL sampler-object pool (`glGetTextureSamplerHandleARB`) over recreating GPU textures because `ARB_bindless_texture` locks sampler parameters once a handle exists. Kept E2 Inspector-first and left the node-graph Material Editor in *Later* ([[Capability Map]]). Retro: first drafted the Unity/Unreal baseline from memory (wrong on Unity Play Mode material persistence) before verifying against official docs. Unblocks Story A2 (`S14-T10`–`S14-T13`) and settles [[Known Issues]] D13's fix.




%% kanban:settings
```
{"kanban-plugin":"board"}
```
%%