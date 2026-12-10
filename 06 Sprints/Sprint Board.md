---

kanban-plugin: board

---

## 📥 Backlog

- [ ] Full backlog → [[Backlog]]


## Story A: Day 1



## Story B: The engine's shaders are files



## Story C: Lights as data



## Story D: Seeing what the renderer does



## Story E: The gizmo



## Story F: Editor refinement



## Story G: Two designs from the Backlog



## Story H: The lane's cards



## Story I: Prepare Sprint 13



## Story J: The null device's first half



## 🔨 In Progress



## 👀 Review / Demo



## ✅ Done: Sprint 12

- [x] **S12-T16** · The window opens with no GL context · P2 · 🟠 Moderate · 2-3h: #263 (`6d9ef6d2`), **Dec 10**, a day before its plan. `Window::initialize` takes a `WindowPlatform`, and on `Null` it opens GLFW's null platform with no client API ([[Window - Design]] § *Decided*). Its cases carry no `[gpu]`, so Windows CI opens a window again, on the null platform. Story J ends here, and the null device, card 3 of S12-D4's cut, now waits on nothing.
	- **GLFW keeps an init hint after `glfwTerminate`,** so `initialize` sets the platform on every call, `GLFW_ANY_PLATFORM` for `Native`. Found in GLFW's source at `/card-start`; the case *Window initialize selects its platform on every call* guards it.
	- **`initialize` defaults to `Native`,** so `Client.cpp` and the client tests did not change. Card 3 makes `Client::start` pass the choice.
	- *Retro:* the first fill passed the enum's own value, 0 or 1, as GLFW's platform ID. `glfwInit` rejects both, so every init would have failed, `Native` included; `/card-review` caught it before the PR. The PR has no body or review conversation.
- [x] **S12-T17** · The device becomes an interface and owns the context · P2 · 🟠 Moderate · 2-3h: #262 (`c9feb8d6`), **Dec 10**. The interface is `IRenderDevice` and the GL device is `GlRenderDevice`, whose `start` claims the context, loads GL and checks the floor, and whose `shutdown` releases the context after the last GL object ([[Renderer - Design]] § *The device*). Story J goes on with S12-T16, and the null device waits on both.
	- **The interface took an `I` prefix at Miguel's call,** after the scaffold had kept the card's name `RenderDevice`. `CONVENTIONS.md` has no naming row for it and eight older interfaces have no prefix, so the convention and those renames are a [[Backlog]] entry.
	- **The card was all moved code,** so the `/card-start` scaffold was almost the whole card. Two behaviours are new: a failed `start` releases the context itself and returns `RendererStartFailed`, and `setVSync` or `present` before `start` fires a check.
	- *Retro:* UBSan's first run failed 117 cases, `platform`'s untouched window tests among them, with `EGL: Failed to get EGL display`. The apt cache, archived by master on a newer runner image, had restored Mesa 26.2.4 onto an older one; after Miguel deleted every Actions cache, the rerun passed on that same older image. An unrelated local change to `Startup.tescene` shipped in the squash. The PR has no body or review conversation.
- [x] **S12-P3** · Check Sprint 13's cut · P2 · 🤖 Auto · report-only: [[2026-12-09 09-07 Auto Run]], **Dec 9**, report only. The cut's biggest gap is a format one: L2's "a version 1 file reads 0.5" has no reader behind it (`Reader.cpp:25` refuses any other version), and L4's new `DirectionalLight` field is ADR-016 §4's re-armed migration trigger, so `/sprint-plan` owes a call on per-type versions before L2 goes to the lane. It also found three cards that use the null device before card 3 builds it, no rule for which `DirectionalLight` is the sun, emissive's unit and anti-aliasing with no clause, and four Backlog triggers the lighting cards fire. Story I ends here.
- [x] **S12-D6** · Design the lighting · P1 · 🟢 Deep · 4-6h: vault `f54a25b` and `a81c859`, **Dec 8**. [[Lighting - Design]] decides the lit model, the light units, the HDR image and the `SkyLight`, with every formula checked against its source, and ADR-013 §8 is amended so GPU zones land with the lit pass. The card cut Sprint 13's lighting story, L1 to L8, into S12-D3's cut. Story I goes on with S12-P3, which can now fire.
	- **The diffuse is Chan 2018, not the note's Lambert lean,** at Miguel's call after EON, Unity's source and Unreal's Substrate default were read. No source lights Chan from a sky, so its DFG channel is the design's own, and L8's furnace test is its only check.
	- **Two leans were reversed by Miguel:** spot lumens spread over the cone, as Unreal does, not Frostbite's Φ / π; and local lights land in E2 through a plain loop that the clusters change later, the bolt-on he had turned down at S12-D3.
	- **The first cut had no card that reads the material's inputs:** `Forward.frag.glsl` samples only the base colour. Miguel's doubt about lighting without materials found it, and L3, the surface, now runs before the lit model, tested on Khronos's MetalRoughSpheres.
	- **Whether the first showcase moves from E2 to E3** is parked in [[Channel]]'s open questions for the next `/product-review`.
	- *Retro:* Claude argued against Burley because it does not fit SH lighting, which HDRP's and Frostbite's DFG channel answers. Six checked formulas and glTF's surface formulas reached the note only when Miguel asked whether everything was written. Karis's and Frostbite's notes are over the fetch tool's 10 MB and were downloaded with his permission; Chan 2024 is unpublished, and Unreal's source is private.
- [x] **S12-D3** · Prepare Sprint 13 · P1 · 🟠 Moderate · 2-3h: vault `72bc4f3`, **Dec 8**. Sprint 13's goal is E2's lit frame, and its cut holds fourteen drafts beside the lighting story that S12-D6 cuts (the Sprint 12 note, § *Sprint 13's cut*). Story I goes on with S12-D6, then S12-P3.
	- **The lighting left the prep, at Miguel's call:** he wanted it planned properly in its own design note, so S12-D6 now owns the lit model, the light units, HDR, the sky image and this card's GPU zones clause.
	- **"A Design card for T9" had no brief to stand on:** Cinematics has none, so the cut orders `/brief cinematics` before the camera paths design. The inputs check also found live material editing undesigned, so the asset edit path is designed in Sprint 13; anti-aliasing still has no owner.
	- **Sprint 12 grew by two cards:** S12-D4's cards 1 and 2 became S12-T16 and S12-T17 (Story J). Grooming dropped five [[Backlog]] entries, lowered one and kept nine.
	- *Retro:* Claude first proposed lighting the local lights through a plain loop that the clusters would later replace, a bolt-on Miguel turned down. It also warned about pace on a holiday by counting closed cards, and argued E2's sprint count as over-scope; Miguel corrected both, as he has before on the count.
- [x] **S12-T11** · The editor scales with the display · P3 · 🟠 Moderate · 2-3h: #260 (`78931f43`), **Dec 8**. The editor draws ImGui's vector font and scales its style and font by the window's content scale, read once after `startClient()` ([[Editor - Design]] § *Decided*). Story F ends here, and with it the sprint's last build card.
	- **At 100% the card changes nothing you can see:** both of Miguel's monitors run at 100% (96 DPI), which is why the editor already looked right. Before the card, nothing read the scale, and ImGui picked its 13 px bitmap font because the expected size was under 15.
	- **The typeface left the card at `/card-start`,** at Miguel's call, although S12-D2 had already unblocked it. It now waits for the game UI's font work ([[Backlog]]). The game UI may use SDF fonts, but ImGui's on-demand glyphs do not need them.
	- *Retro:* the first pass read the scale and discarded the value; it was caught in chat before the push. The PR has no body or review conversation, and the editor is not recorded as checked at 150%.
- [x] **S12-T10** · A shortcut system · P2 · 🟠 Moderate · 2-3h: #259 (`fca00a30`), **Dec 8**. Each panel declares its shortcuts as a chord, a scope and an action, `Panel::draw` runs them through `ImGui::Shortcut`, and W, E, R, F, Delete, F2 and Ctrl+S moved onto it ([[Editor - Design]] § *Decided*). Story E ends here, and no card waits on it.
	- **The lean's three scopes became two at `/card-start`:** ImGui 1.93 has no hover route, and none of the seven keys needed one. Ctrl+S belongs to no panel, so `PanelsManager` holds its own list. v1 had nothing to port: its panels polled every key each frame and compared them by hand.
	- **Tooltips that name each key went past the card, at Miguel's request:** the gizmo buttons and the Local/World toggle gained tooltips, and every visible chord label now reads one named constant, replacing the hand-written "F2", "Del" and "Ctrl+S". ImGui's `SetNextItemShortcut` was turned down, because it would split shortcuts between widgets and lists, and its tooltip flag is still beta on ImGui's master.
	- **Two behaviours changed:** Shift with W, E or R no longer switches the gizmo, because ImGui matches modifiers exactly, and the hierarchy's menu shows "Delete" where it showed "Del". The Escape reads inside modal popups stay plain key reads, as a dialog's cancel key rather than a panel shortcut.
	- *Retro:* `/card-review` caught two unrelated `Panel.hpp` comments deleted, and both were restored before the merge. Claude wrote the scaffold, the tests and the tooltips; Miguel filled `ShortcutList::run()`. `Startup.tescene` rode along for the fourth card running, the PR has no body or review conversation, and Delete, F2 and Ctrl+S are not recorded as checked in a window.
- [x] **S12-D5** · How a create shows its progress · P3 · 🟠 Moderate · 2-3h: vault `9a4587f`, **Dec 8**. Every background task reports its steps to a board that main copies each frame, and the three oldest show as toasts in the bottom-right corner, with the rest in a *Background Tasks* window ([[Editor - Design]] § *Background tasks*, [[Content Pipeline - Design]] § *A create's progress*). The card cut three cards for Sprint 13 into the Sprint 12 note, which S12-D3 carries into the cut. Story G ends here.
	- **"One window for several creates" became toasts and a window,** at Miguel's call, and the board serves any background task, not only creates.
	- **"The channel" had no referent:** no job could reach main except through the log. The snapshot was turned down, because every step would republish the whole index. The board replaces `m_importBatches`, which never shrank during a session.
	- **assimp's `ProgressHandler` covers only the read:** baking, encoding and writing are the engine's own code, so they report themselves. The four steps take equal shares of the bar until the first Bistro import is measured.
	- **Cancel joins the build as card 3,** with [[Known Issues]] D9's fix; card 1 already fires D9's trigger.
	- *Retro:* Claude took four small UI calls on its own (a bar that never animates, a *Done* toast that counts among the three, a new *Window* menu, equal step weights), listed in chat for Miguel to reverse. The first push was rejected by the lane's morning commit and rebased, so `32571af` became `9a4587f`.
- [x] **S12-T8** · View modes · P2 · 🟠 Moderate · 2-3h: #258 (`eda496d0`), **Dec 7**. Each view's record names a `ViewMode`, render writes it into the frame uniforms, the forward fragment stage branches on it, and Wireframe draws through a second set of the nine pipelines with a Line fill mode ([[Renderer - Design]] § *The view modes as built*). Story D ends here, and with it the sprint goal's last card.
	- **The pick moved off the toolbar after the first windowed check,** at Miguel's call, into the *Debug* section of a new editor *Renderer* panel, and the card's clause was rewritten the same day. The renderer's settings asset was turned down as its home, because it ships to the runtime and applies to every view. The renderer's stats will show in the same panel ([[Backlog]]), so the Profiler panel no longer shows a live FPS ([[Editor - Design]] § *The Profiler panel*).
	- **No artifact said how a mode reaches the shader:** `/card-start` chose one uniform over a define per mode, and the device gained a fill mode that every bind applies ([[Renderer - Design]] § *Decided*).
	- **Two shader faults were caught in a window before the merge:** every mode first drew Lit, because the trailing `#ifdef TE_ALPHA_BLENDED` block overwrote the branch's colour, and Normals then drew in hard bands, because its branch skipped `normalize` and Sponza's scale inflates an inverse-transposed normal. `/card-review` then removed the dead Lit, Unlit and Wireframe branches; the Lit one wrote the normal.
	- *Retro:* the first `.glsl` edit showed no compile error, because only *Reload shaders* updates a committed `.teshader` ([[Backlog]] § *editor & tooling*). `Startup.tescene` rode along for the third card running, and the dev project's empty `assets/client/shaders/.gitkeep` was deleted; `/card-review` flagged both and they merged anyway. The PR has no body or review conversation and was opened during a GitHub Actions outage. Unlit is covered only by its `[gpu]` test, and the Renderer panel is not recorded as checked in a window.
- [x] **S12-D4** · The null render device · P2 · 🟠 Moderate · 2-3h: vault `8b4366b`, **Dec 7**. The device becomes an interface with a GL and a null implementation, the GL device takes over the context from the render thread, and a null client opens its window on GLFW 3.4's null platform ([[Renderer - Design]] § *The null device*). ADR-028 §6 is amended in place. The card cut three cards for Sprint 13 into the Sprint 12 note, which S12-D3 carries into the cut; Story G goes on with S12-D5.
	- **The clause's 47 cases had moved on:** `[gpu]` held 111 cases at `b932722e`, not 62. Reading the bodies, the null device takes 52 out (42 app, 6 render thread, 4 client), and 31 cases that build their own GL device stay ([[B3 - Build & Testing Notes]] § *The interim*).
	- **"A device that needs no GL context" was not enough:** the window creates the context, the render thread loads GL and swaps, and the editor's ImGui bridge draws through ImGui's OpenGL backend. So the design also covers the window and ImGui.
	- **The Godot baseline was misnamed:** its tests mock the display server over a dummy rasterizer, not the rendering server. B3's Godot row was corrected.
	- *Retro:* Claude first estimated up to 71 cases leaving `[gpu]`, from test names. Reading the bodies before writing cut it to 52.
- [x] **S12-T5** · Inspector field hints · P2 · 🟠 Moderate · 2-3h: #256 (`b932722e`), **Dec 6**. A field's `visit` passes optional labels (display name, tooltip, range, speed, colour flag), the inspector labels and clamps by them, a drawer table replaces the `if` chain, and a light's colour is one `Vec3` drawn as one colour picker ([[Serialization - Design]] § *Field labels*, [[Editor - Design]] § *The inspector panel*). Story C ends here, and no card waits on it.
	- **The hints were renamed labels before the merge,** at Miguel's call: `FieldLabels`, `FieldRow::labels` and the design note's section. The card's title keeps "hints", because the board links it by that title.
	- **Four calls went past the card, at Miguel's request:** Add Component submenus (*Light*, *Mesh*), a right click below the button that opens the same menu, a tooltip on each field's label, and ranges and tooltips on `Camera`. Mesh primitives and a Play / Pause / Stop toolbar were asked for too, and were sent to `/triage` instead, which has not run yet.
	- **A colour became one field without a format change:** a `Vec3` writes the three floats that `color.r`, `color.g` and `color.b` wrote, so saved scenes still load. A rule across two fields, such as a far plane beyond the near one, is not a label, so it went to the [[Backlog]] (*Rules across two fields of a component*).
	- **Two faults were caught before the merge:** the first drawer table was keyed by `componentTypeId`, which is still empty when the panel is built, so `Transform` drew as ten raw rows until the table moved to tags. CI then failed on every leg on four signature `STATIC_REQUIRE`s that the local build never compiled.
	- *Retro:* Claude wrote most of the code at Miguel's request, including rewrites of his `drawField` and `drawVec3Field`. Miguel's screenshot shows the `Transform` drawer and the Camera's labels; the colour picker, clamping, tooltips and the right click are not recorded as checked in a window. The PR has no body or review conversation.
- [x] **S12-T9** · ImGuizmo moves the selection · P1 · 🟢 Deep · 4-6h: #255 (`45930db8`), **Dec 6**. The scene view draws ImGuizmo on the active entity to move, rotate and scale the selection, in local or world space, with snapping ([[Editor - Design]] § *The gizmo as built*). Unblocks S12-T10, which ends Story E.
	- **The undo clause was settled at `/card-start`:** a drag is one gesture, and the session keeps one record per entity per gesture, holding its value from before the drag. Every topmost selected entity follows the active one's change ([[Editor - Design]] § *Decided*).
	- **Two calls went past the card, at Miguel's request:** the inspector lost its own Local/World row, so one transform space set by the scene view's toolbar now drives both the inspector and the gizmo, replacing S10-T6's per-panel mode; and the toolbar gained Snap, built without a `/triage` by Miguel's call. W, E and R landed as plain key reads, which S12-T10 moves onto its shortcut system.
	- **The pinned ImGuizmo is not v1's:** its sources moved to `src/`, which broke the first configure, and it resets its hover flag only in `BeginFrame()`, which v1 never called, so the first windowed check found a gizmo that never reacted. Both were fixed before the merge.
	- **The handle sits on the pivot, not on the geometry,** which shows on Sponza, whose meshes keep their pivots near the model's origin. A *Pivot / Center* toggle is logged in the [[Backlog]] and waits for mesh bounds.
	- *Retro:* Claude wrote the port, the toolbar, snapping, the shared space and, at `/card-review`, the session's gesture filter, all at Miguel's request; Miguel filled the follow-the-active math and the drag tracking. Only hovering and a move drag are recorded as checked in a window. `Startup.tescene` rode along for the third card running, and the PR has no body or review conversation.
- [x] **S12-T2** · Reload shaders · P2 · 🟠 Moderate · 2-3h: #254 (`db62a8a3`), **Dec 4**. *Tools → Reload shaders* re-imports each shader whose sources changed and reloads it behind its handle, and a rebuild that fails keeps the previous programs ([[Renderer - Design]] § *Shader reload as built*). Miguel's windowed check passed the same day. Story B ends here, and no card waits on it.
	- **Two clauses had no referent:** "the path re-import already takes" did not exist, because S11-T17 removed the editor's re-import and nothing called `ResourceCache::reload`, so this card is its first caller. "Whose source changed" had none either: `reimport` rewrote every time, and now it writes only when the re-flattened stages differ, so an edit to an include counts.
	- **Two calls were not in the card:** a shader whose re-import fails is logged and keeps its previous version while the others still reload, and the command sits in a new *Tools* menu, moved from *File* at Miguel's call.
	- **The first run fixed a stale engine asset:** the committed `Shape.teshader` still held a `TE_ALPHA_BLENDED` branch that `Shape.frag.glsl` lost in #252. The startup import only creates missing shaders, so nothing had noticed ([[Backlog]] § *editor & tooling*).
	- *Retro:* the branch was first cut from S12-T7's branch, which `/card-start` caught, and a merge of `origin/master` fixed it. Claude filled in the card's logic at Miguel's request. Diff coverage first came in at 80%, and tests were added for five of its sixteen missing lines; `FrameRenderer`'s cut-out, blended and pipeline failure branches stay untested. `Startup.tescene` rode along again, as in S12-T6, and the PR has no body or review conversation.
- [x] **S12-T7** · Camera and light visualizers · P1 · 🤖 Claude · 2-3h: #253 (`4209d0af`), **Dec 4**, the day the lane opened it. Every camera and light draws its visualizer in the scene view, brighter when selected ([[Renderer - Design]] § *The visualizers as built*). It gave the shape pass its first lines. Story D goes on with S12-T8.
	- **All nine *Decisions I took* stand, with zero reversals for the retro.** Miguel merged without a review conversation, so nothing records a decision he weighed and kept.
	- **"How render learns the selection" landed outside the packet:** the scene view's request carries it, so the packet stays free of editor state. The lines are now built per view in `draw`, and S12-T6's `collectShapes` stub is gone.
	- **The interpolation question was answered for the visualizers only:** they draw as extracted, and the lit pass still owns the answer for the lighting ([[Renderer - Design]] § *Open questions*).
	- **Miguel's visual check (Dec 4) found a fault outside the card:** a light's colour shows as three drags, not an ImGui colour picker. That is S12-T3's inspector, and S12-T5's clause now carries the fix.
- [x] **S12-T6** · The shape pass · P1 · 🟢 Deep · 4-6h: #252 (`56511d33`), **Dec 3**. The shape pass draws CPU-written lines in each view that asks for it, and the scene view also gets an infinite shader grid ([[Renderer - Design]] § *The shape and grid passes as built*). Unblocks S12-T7; Story D goes on with S12-T7 and S12-T8.
	- **The shape pass is met in code but unseen:** it has nothing to draw until S12-T7, and its build code changed after the only windowed check that drew through it. S12-T7's first visualizer is its first test.
	- **The renderer's settings moved to the engine mid-card:** each new engine shader meant hand-writing its random id into a binary file, so the editor now fills the engine-owned settings at startup ([[Renderer - Design]] § *Decided*, *The renderer's settings asset*).
	- **The grid was added at Miguel's call and rewritten once:** first as 202 CPU lines through the shape pass, deleted because they shimmered and ended at 50 m, then as its own shader pass (row *The editor grid*). Its depth nudge against a floor on y = 0 is not yet seen in a window.
	- **Review and CI caught two things:** a copied `buildShapeProgram` leaked two forward programs per forward upload, replaced by one `buildPassProgram`, and diff coverage first failed at 81%, fixed with error-path tests.
	- *Retro:* a scaffold stub that returned success crashed the editor on a null index id, and an unrelated `Startup.tescene` save rode along in the merge. The PR has no body or review conversation, so this entry and the design note are the only record of the calls.
- [x] **S12-T4** · Every light and camera in the packet · P1 · 🟠 Moderate · 2-3h: #251 (`34195d20`), **Dec 3**. Extraction writes every camera and each kind of light, each record with its `Entity` and world matrix ([[Renderer - Design]] § *The frame packet*). Unblocks S12-T6; Story C goes on with S12-T5.
	- **"Render receives them" needed no render code:** the frame view already points at the current packet. Only the main camera is interpolated, so the other cameras and the lights reach render as extracted, and S12-T7 has to settle that ([[Renderer - Design]] § *Open questions*).
	- **The main camera moved into the camera list** as an index, so the packet keeps no second copy of it. Only the packet's flag was renamed, to `hasMainCamera`.
	- **The PR also fixed a test that S12-T1 broke:** the dev project's settings name the engine's `Forward` shader, and *the dev project exports into a folder the runtime opens beside itself* never indexed the engine's assets. It stayed red from #247 to #251 unseen, because CI runs `[lfs]` tests on no leg, and it still does not run the fix ([[Backlog]] § *etc*).
	- *Retro:* S12-T6 was started before S12-T4 had merged, and `/card-start`'s order gate caught it. The PR has no body or review conversation, so this entry and the design note are the only record of the calls.
- [x] **S12-T1** · The forward shader leaves the code · P1 · 🟢 Deep · 4-6h: #247 (`43b51a3c`), **Dec 1**. The forward pass's GLSL is the engine asset `engine/assets/client/shaders/Forward`, `projects/dev`'s settings name it, and render builds its programs on upload ([[Renderer - Design]] § *Decided*, from *Where the engine's shaders live* to *When render builds the forward programs*). Unblocks S12-T2 and S12-T8; Story B ends with S12-T2. Nobody has confirmed a drawn frame in a window yet.
	- **"Imported as shader assets" had no path:** S12-T14's importer had no caller, and the browser does not list the engine root. A *Tools* menu command was written and then deleted at Miguel's call, because nobody should click to get the engine's own shaders: the editor now creates them at startup.
	- **The card reversed S12-T14's row "it stores no stage":** Miguel asked for one asset per shader, so `.teshader` and `.terenderer` both moved to version 2, a stage record per stage and one `forwardShader`, with the stages paired by their `.vert` and `.frag` suffix.
	- **`/card-review` caught the editor tests writing into the repository:** they mounted the real `engine/`, so the startup import could create files there, and parallel ctest could create two assets for one pair. `EditorApp` now takes its engine root, and only the exe knows the real one.
	- *Retro:* The first test run failed on `.teshader` files that did not exist yet, and nine editor tests broke when the real engine folder gained assets. The PR has no body or review conversation, so this entry and the design note are the only record of the calls.
- [x] **S12-T12** · `logs/` is git-ignored · P3 · 🤖 Auto: #245 (`6b62a88b`), **Dec 1**. Done as its clause says; the PR has no review conversation.
	- *Retro:* the PR description still carried the harness's "Generated by Claude Code" footer when it merged. The squash commit's message is clean, so only the PR page keeps it.
- [x] **S12-T15** · The renderer's settings asset · P1 · 🟢 Deep · 4-6h: #246 (`5d2fe8d7`), **Dec 1**. Render receives its settings through the upload path, and `ClientApp` loads and holds them ([[Renderer - Design]] § *The renderer's settings asset as built*). Unblocks S12-T1, which now only fills in the dev asset's two shader ids; Story B goes on with S12-T1 and S12-T2.
	- **"How render declares its settings asset" had no referent:** the renderer is not a scheduled System and registers nothing, so each export target lists the systems it selects instead.
	- **The card took two jobs from elsewhere:** `projects/dev`'s settings asset and `[settings]` key, which were S12-T1's but had to land with the export rule, and a delete refusal for the named settings asset, added when Miguel asked what the editor would show.
	- **`/card-review` caught a save that lost `[settings]`:** a dotted key became one quoted root key. The test that covers it was never in the "rerun failed tests" runs. Review also added the refusal of settings on a side the target does not ship.
	- *Retro:* Claude's scaffold tests guessed two cache behaviours wrong (a failed shader does not fail its settings, and an uploaded entry is freed only after render's done report). The PR's title is the branch name and its body is empty, so the PR page records none of the calls.
- [x] **S12-T14** · The shader asset · P1 · 🟢 Deep · 4-6h: #244 (`1f1fd32f`), **Dec 1**. The format and the include rules are [[Renderer - Design]] § *Decided*, *The shader asset* and *Shader includes*. Unblocks S12-T15; Story B goes on with S12-T15, S12-T1 and S12-T2.
	- **"The bake packs it as it is" had no referent yet:** no bake root reaches a shader until S12-T15's settings asset names one, so that clause is unverified and S12-T15's bake test carries it.
	- **Two calls were not in the card:** GLSL gained an importer-resolved `#include`, after Miguel weighed HLSL for its includes, and a shader re-import rewrites in place, the one exception to [[Content Pipeline - Design]]'s "No re-import".
	- **Review changed the include lookup:** includes first resolved only beside the including file, so a helper in another folder needed `..`, which virtual paths refuse. Miguel asked for any folder, and the lookup became "beside the file, then `assets/client/`".
	- **The card gathered the editor's path helpers** into `AssetPaths` (renamed from `AssetNaming`), closed two [[Backlog]] entries, and added the rule to `CONVENTIONS.md`. *Retro:* the first importer run failed 22 tests; one cause was `Writer::write` taking a `size_t` count as 8 bytes ([[Backlog]], *core*).
- [x] **S12-P1** · Research clustered forward shading · P2 · 🤖 Auto · report-only: vault `41fca02`, **Dec 1**. [[Renderer - Clustered Shading Report]] maps the paper, current practice and v1 onto six questions for E2b's light cluster card; it decides nothing.
	- **The paper itself could not be opened** (its hosts are outside the sandbox's allowlist, as on Nov 3), so its rows rest on abstracts and search extracts. Check any number before a card relies on it.
	- **v1 never culled a light:** a `continue;` before the sphere test put every light in every cluster, with an unchecked 100-light cap. So [[Renderer - Design]]'s "as in v1" can carry v1's grid and bounds pass, not its assignment.
- [x] **S12-T13** · The engine's asset folder · P1 · 🤖 Claude · 2-3h: #243 (`c1dce18b`), **Dec 1**. Built by Claude in an attended session, not by the lane, and built and pushed by Miguel. The editor reads `engine://assets/` in place, and engine records are indexed, owned, unlisted and undeletable ([[Resources - Design]] § *Engine assets in the index, as built*). Unblocks S12-T1 on this side and gives S12-T11 its `engine/editor` folder.
	- **Ownership is the record's path, not a field:** a path at or under `engine://assets` is engine-owned. The engine root has no `server` side, which the note's "same side rules" did not say.
	- **The six *Decisions I took* never reached the PR**, whose body is empty. They are listed only in the design note, so the DoD line on accepting them has nothing to tick for this card.
	- **Miguel deleted the header comments**, both the ones Claude wrote and the older ones in `AssetIndex.hpp` and `AssetNaming.hpp`. *Retro:* Claude's contract comments failed the comment bar again.
	- *Retro:* the squash also carries about 200 `projects/dev` files: the AnotherTest import, `Startup.tescene` and a deleted `TestMaterial.tematerial`. None of them is the card's work, and nothing in the PR says they were meant to ride along.
- [x] **S12-P2** · The prep check runs after the prep · P2 · 🤖 Auto: #241 (`5428f153`), **Nov 30**, well before S12-D3 (Tue Dec 8). `/sprint-prep` starts without the brief, and `/sprint-plan` reads the prep check and plants it behind the prep card. The PR has no review conversation.
	- **It went past its `done:` clause:** `weekly-review.md`'s step 6 still named the brief card, so the lane fixed it in a separate commit and offered it for revert. It merged as written.
	- The lane's routine still owes step 4's card-wait line ([[Autonomous Lane - Routine Prompt]] § *Routine configuration*), so S12-P3 relies on its own text to wait until the paste.
	- #242, a second PR from the same branch, was opened and closed unmerged on Nov 30.
- [x] **S12-T3** · The light components · P1 · 🤖 Claude · 2-3h: #240 (`7bcd307b`), **Nov 30**, three days before the Dec 3 date S12-T4 needed. The fields are in [[Renderer - Design]] § *The light components as built*. Unblocks S12-T4 and S12-T5.
	- **All seven *Decisions I took* stand, with zero reversals for the retro.** Miguel merged the PR without a review conversation, so nothing records a decision he weighed and kept.
	- **No direction field:** a directional or spot light shines along its entity's local -Z, as a `Camera` looks, so the gizmo (S12-T9) turns lights too.
	- **Left open for the lit pass:** whether a spot light's lumens spread over its cone or the full sphere. Nobody has opened the inspector on a light in a running editor yet.
	- The apps' duplicated `configureSimulation` registrations grew by three lines each, as the PR said they would ([[Backlog]], *Code sweep leftovers: apps*).
- [x] **S12-D2** · Engine assets and the renderer's settings asset · P1 · 🟢 Deep · 4-6h: vault `d4b38d5`, **Nov 30**, a day ahead of plan. Engine assets are read in place from the repository's `engine/assets/`, enter the index as a second root, stay out of the browser and show in pickers, and a project names each settings asset in `[settings]` ([[Project - Design]] § *Engine assets* and § *Settings in the manifest*, [[Resources - Design]] § *Engine assets in the index*). The cut made Story B five cards and unblocks S12-T13 (the lane's) and S12-T14. The sprint is now about one slot over, so S12-T11 and then S12-T10 move to Sprint 13 if it gets tight.
	- **Two clauses had no referent:** a development editor's `<exe dir>/engine` is not filled at all, because the editor mounts the repository's `engine/` in place and only a shipped editor gets a copy. The bake needed no ADR-025 §6 amendment, because its roots already include settings assets.
	- **Miguel asked whether mounting all of `engine/` shows the shaders.** The mount can reach the module sources, but only the index lists files, and the browser leaves engine records out. Pickers keep listing engine assets, at his call.
	- **Nothing can edit the settings asset yet:** that waits on *Design the asset edit path* ([[Backlog]]), so `projects/dev` commits its asset by hand in S12-T1.
	- *Retro:* Claude wrote card names into the rows before the cut existed, so the shader asset's format was first given to S12-T1 instead of S12-T14. It was caught and fixed before the commit.
- [x] **S12-D1** · Triage the renderer's debug tools · P1 · 🟡 Light · 1-2h: vault `c8d4379`, **Nov 27**. The visualizers are product, an E2 row in the [[Capability Map]]'s Editor section beside T3. The view modes and the heat map are tools for building the renderer, not product, so [[Renderer - Brief]] lost its view-modes Should and scenario 5. S12-T7 and S12-T8 are unblocked on this side; Story A still waits on S12-D2.
	- **The clause "whether a shipped game keeps the view modes" had no referent:** no shipping build exists (ADR-011 has one *Release / Shipping* row), and the runtime has no view record. "Not product" answered it, and S12-T8's runtime clause became "none".
	- **The card grew a rule:** after a search of Unreal, Unity, Godot and Bevy, Miguel decided that every renderer feature card says how its work and cost can be seen, on shared tooling built once ([[Renderer - Design]] § *Decided*, *Every feature shows itself*). The stats panel and GL debug groups went to the [[Backlog]]. When GPU zones land is now an open question that amends ADR-013 §8, Miguel's call before Sprint 13's lit pass.
	- **The million cubes trigger had fired unnoticed** with S11-T9. Miguel moved it to scripting (E11), because v1 drove the cubes from scripts.
	- *Retro:* Claude wrote the brief's scenario 5 removal before Miguel had answered that question, taking it from "just for the renderer". A 🟡 triage also absorbed research and a process rule, so it ran well past 1-2h.




%% kanban:settings
```
{"kanban-plugin":"board"}
```
%%