# Editor: Design

> Living design doc. The decisions that are hard to reverse are in
> [[ADR-027 - Editor threads, edit commands and play sessions]]. This note holds the *how*, and
> it is the E1 hub: plan and ground T1 work from here.

**Module:** `apps/editor` (ImGui, panels, commands) · `app` (command admission, the idle
simulation) · `client` (the ImGui hook) · `core` (the field visitor, the `Name` component)
**Kind:** system
**Status:** designed on 2026-10-26 (S9-D3) against engine `c509ac3a`. The ImGui hook and the
frame on main are built (S9-T11, #162 `6df5fa6`), and so are the command admission (S9-T12, #163
`3165f73`), the idle simulation (S9-T13, #166 `db2adac`), entity names (S9-T15, #167
`9a33c49`), the editor snapshot, the dockspace and the hierarchy panel (S9-T16, #171
`acc897a`), the inspector (S9-T17, #173 `9203c26`), save with the unsaved marker and the
close prompt (S9-T18, #174 `0fdbcc1`), and the placeholder views with the remembered layout
(S9-T19, #175 `555a9e4`), and main asks for its own next frame without a posted event (S9-T21,
#177 `4ba9f60`). Multi-select is built, in the hierarchy (S10-T1, #178 `9afda8d`) and in the
inspector (S10-T2, #182 `a6c832f`), and so are the inspector's Local and World modes (S10-T6,
#188 `1ac607d`), and its asset picker (S10-T8, #190 `6764a8a`). File → Export is built (S10-T3, #179 `0dcbc1f`), and so is the console, its
sink (S10-T11, #187 `db72fe6`) and its panel (S10-T12, #189 `4a8af74`). The scene view's gizmo is
built (S12-T9, #255 `45930db8`), and its toolbar now sets Local or World for the inspector too.
Panels declare their shortcuts as data (S12-T10, #259 `fca00a30`).
Background tasks, their toasts and their window are designed (S12-D5, 2026-12-08) against engine
`eda496d0`. The board is built (S13-T7, #274 `4992a1c5`), and so are the toasts and the window
(S13-T8, #275 `b6f70cba`) (§ *Background tasks as built*, § *The task toasts and window as
built*). Opening and creating scenes is designed (S14-D4, 2026-12-20) against engine `915b8078`
(§ *Opening and creating scenes*), and its build cards are S14-T18 to S14-T22. The open is
built (S14-T19, #292 `7d48d03e`), and so are the create (S14-T20, #293 `ec45796f`), the
*Project Settings* window (S14-T21, #303 `3e8417d4`) and the per-user file (S14-T22, #304
`804d4402`). Materials and renderer settings are edited in the inspector (S14-T12, #308 `c4dcfeb9`,
§ *Asset editing as built*).
**ADRs:** [[ADR-027 - Editor threads, edit commands and play sessions]] ·
[[ADR-018 - Main and simulation threads, render-owned GL]] §1 §2 ·
[[ADR-015 - Threading (sim on main, render thread owns GL)]] §2 ·
[[ADR-019 - Fixed simulation ticks, render interpolation and shared clock]] §5 ·
[[ADR-016 - Serialization (binary primitives & describe-once seam)]] §2 ·
[[ADR-026 - Reference fields and scene-held acquires]] §4 ·
[[ADR-007 - v2 networking & ECS replication foundation]] §1
**Product:** [[Editor - Brief]] · **Research:** [[Editor - Research Brief]] ·
**Backlog:** [[Backlog]] → `editor & tooling`

## Purpose

E1's editor builds a scene: a hierarchy of named entities, an inspector that edits their
components, save with an unsaved marker, and a layout that is remembered. The hard part is
not the panels. The `Scene` belongs to the simulation thread, GL belongs to the render thread,
and ImGui's input and windows belong to main, so every panel reads a copy and every edit is a
message. This note says how those messages are shaped.

## Decided

| What | Call | Ref |
|---|---|---|
| One window | ImGui's docking branch draws into the client's window. Main builds the frame; render draws it after the scene. Multi-viewport is off in E1. | ADR-027 §1 |
| Draw data and textures | Draw data crosses newest-wins in its own channel. Texture requests cross in order and are never dropped. | ADR-027 §1 |
| Main stays event-driven | Main builds a frame on each wake, never on a timer. Another thread wakes main with a posted event. Main asks for its own next frame with a flag that makes the next update poll instead of wait, so it posts no event to itself. | ADR-027 §1, the flag amended 2026-10-31 (S9-T21); ADR-019 §5; § *The ImGui frame on main* |
| Panels read a published snapshot | The simulation publishes the hierarchy, the selected entity's components and the revisions after a change. Main never reads the live `Scene`. | ADR-027 §2 |
| Every edit is a command | Panels send commands through bounded admission; the simulation applies each batch as a loading phase and records old values. | ADR-027 §3 |
| Stopped, Playing, Paused | Only Playing ticks. E1 builds Stopped only, with the simulation thread alive and idle. | ADR-027 §4 |
| Play ticks a copy | E11 builds it. E1 keeps undo records and the selection in one place that Play can freeze. | ADR-027 §5 |
| The layout file | `<project>/editorSettings/layout.ini`, git-ignored, written through file access. | ADR-027 §6 |
| The ImGui hook is an interface | `client` calls an `ImGuiHook` on the render thread; the editor fills it with `imgui_impl_opengl3`. The name says it exists for ImGui only. | 2026-10-26, § *The ImGui hook* |
| The editor ends ImGui around the client | GLFW's backend shuts down while the window exists, then the client stops, then the context is destroyed. Both `shutdown()` and the destructor run it, and each step checks its own state. | 2026-10-26 (S9-T11), § *The ImGui frame on main* |
| ImGui's GL is the one GL outside `client` | Third-party code in the editor issues GL, on the render thread only. | 2026-10-26; [[Window - Design]] |
| Every `visit` field has a name | `archive.field("mesh", value.mesh)`. `Writer`, `Reader` and `ReferenceVisitor` ignore it. | 2026-10-26; [[Serialization - Design]] |
| The inspector reads field rows | A field visitor in `core` flattens a component into rows; main draws widgets from rows and never sees the C++ type. A row's value has the field's exact C++ type, and the read-only kinds reach the visitor by value. An asset field reaches it by reference with its type tag, so the set command can write its id and handle, and an entity field reaches it by reference, so the set command can write its target. | 2026-10-26; exact types 2026-10-30 (S9-T17); asset fields 2026-11-06 (S10-T8); entity fields 2026-12-20 (S14-T4, #289), § *Fields* |
| A field edit assigns through the type | The edit walk writes a copy and assigns it back with the component's own `operator=`, so `Transform` re-propagates its subtree. It is a second record entry, `editFields`, beside `visitFields`. | 2026-10-30 (S9-T17), § *Fields* |
| The editor reaches a component by its type id | `Scene` makes `componentRaw` public and gains `addComponentRaw` (a default value) and `removeComponentRaw`. Both refuse `Hierarchy`, `Transform` and `Name`, and return `bool` like the `Scene` mutators beside them. | 2026-10-30 (S9-T17), § *The inspector* |
| Old values are plain records in the session | `EditSession` keeps one list of records: a field edit, a rotation edit with the old quaternion, a rename, an added component, a removed component with its payload bytes, an old local transform, the materials a mesh change dropped, and an asset's field edit. | 2026-10-30 (S9-T17); the rotation edit 2026-11-03 (S10-T2); the last two 2026-12-24 (S14-T11, #307); ADR-027 §3 §5, § *The inspector* |
| An `AssetRef` is set through a picker, and loads before it is written | The picker offers the asset index's ids of the field's type. The set command refuses an unknown id, a server asset, an id of another type and a scene with no cache entry, and the picker leaves server assets out. It adds the id as a dependency of the scene entry, runs the loading phase itself, and writes the fields only when the new entry is Ready. A failed load therefore changes nothing and only warns, and the failed entry stays held until the scene is released. | 2026-11-06 (S10-T8 `/card-start`; server assets at its `/card-review`), § *Commands and the idle simulation* |
| A created startup scene is loaded back | After the editor writes `Startup.tescene`, or adopts an indexed one, it loads the file through the open (`OpenSceneCommand::open`, § *Opening a scene*) and opens it as the scene file, so the scene has a cache entry that later edits can add references to. A failed load has no entry, and an asset set on it is refused. A `Startup.tescene` the index skipped is never overwritten: the startup load logs an error and opens an empty scene with no scene file. Since S14-T20 (#293) it writes the new scene of § *Creating a scene*. | 2026-11-06 (S10-T8 `/card-start`); the adopted file and the skipped one 2026-12-14 (S13-T12, #272) |
| The name is the inspector's header | It is drawn above the components and sent through `EditorCommands::rename`. `Name` is never listed as a component, and a set-field command refuses it, so a rename always leaves a `RenameRecord`. | 2026-10-30 (S9-T17), § *The inspector* |
| The inspector draws by a drawer table | Each entry names a component type, its drawer and its Add Component menu path, such as `Light/Point Light`. A type with no entry draws one row per field, by kind and labels, and sits at the menu's top level under its tag's last segment. Field labels are [[Serialization - Design]]'s. | Miguel, 2026-12-06 (S12-T5 `/card-start`), § *The inspector panel* |
| Transform is drawn as v1 drew it | Translation, Rotation and Scale, each as X, Y and Z drags behind red, green and blue letters that reset the axis when clicked. Rotation is shown in Euler degrees. | 2026-10-30 (S9-T17), § *The inspector panel* |
| The theme | v1's colors, set right after the context is created, with four changes: readable disabled text, gray grabs, tabs lighter than their bar with an accent overline on the focused panel, and a selection stronger than hover. Hover is a neutral gray, so a panel that marks a selected item with `Header` pushes `HeaderHovered` as `Header` around it, as the hierarchy does. `Header` also colors the inspector's component headers. | 2026-10-31 (S9-T20) |
| The editor scales by the window's content scale, once | The editor loads ImGui's vector font (`AddFontDefaultVector`), because the default 13 px bitmap font blurs when scaled. After `startClient()`, it reads the window's content scale from ImGui's GLFW backend, so `platform` has no scale API, and applies it to both `ScaleAllSizes` and `FontScaleDpi`. The theme sets its sizes first, so the scale multiplies them. The scale is read only at start, so a window moved to a monitor with another scale keeps the first one. A real typeface from `engine/editor/` is in the [[Backlog]]. | Miguel, 2026-12-08 (S12-T11, #260) |
| Main asks for a frame for an active item only while a mouse button is down | A focused text field keeps an item active with no input, so without the button test main builds frames back to back. Each key is input, so typing still gets its frames. | 2026-10-30 (S9-T17), § *The ImGui frame on main* |
| Main asks for frames while the scene view's camera moves | While a drag lasts or a rotation, pan, zoom or focus is still easing, main asks for the next frame through the same flag; once the camera arrives, main sleeps again. Without it an ease stalls between input events and jumps on the next one. A hidden scene view asks for none. | Miguel's windowed check, 2026-11-21 (S11-T11); [[Renderer - Design]] § *The scene view's fly camera as built* |
| Every entity has a name | A `Name` component, created with every entity. Names need not be unique. `Scene` refuses to add or remove it, as it does `Transform`. | [[Editor - Brief]], 2026-10-26; 2026-10-27 (S9-T15), § *Entity names* |
| Persistent entity ids stay opt-in | An entity's disk id is its row in its scene file, reassigned at each save. A UUID is an opt-in component for cross-document entities. | ADR-007 §1 |
| Save is a command | The simulation writes the scene and publishes the saved revision. Save is T1's; T2 keeps only Export. | 2026-10-26, § *Save* |
| A save writes only the file the live scene came from | The edit session holds a scene file only after the startup load or an open read that file, or the startup load created it. A failed load, or a `Startup.tescene` the index skipped, leaves it unset, and a save is refused with a warning. | 2026-10-31 (S9-T18), § *Save* |
| A named startup scene that no file holds is replaced | When the asset index does not know the id `project.toml` names, the startup load logs it and adopts or creates `Startup.tescene`, as it does with no scene named. A named scene whose file exists but does not load opens empty and is never overwritten. A scene indexed on the server side counts as held. | 2026-11-14 (S10-B4, #204 `6836c87`) |
| Save on close is one command | Save in the close prompt sends a save command that requests the stop itself, on the simulation thread, after a successful write. A stop cancels the commands still queued, so main cannot submit a save and then stop. A failed save leaves the editor open. | 2026-10-31 (S9-T18), § *Save* |
| A command never waits for a tick | An accepted command wakes the simulation thread, which applies the batch at the top of each loop pass, never inside a tick. The queue is open only while that thread runs. | 2026-10-26 (S9-T12), § *Commands and the idle simulation* |
| No game input while Stopped | The editor detaches the `InputBuffer` while Stopped. ImGui reads input through its own callbacks. | 2026-10-26, § *Commands and the idle simulation* |
| An App says whether it ticks | A virtual `simulationTicks()`, read once after the startup load. The editor says no; every other App keeps the default yes. | 2026-10-27 (S9-T13), § *Commands and the idle simulation* |
| Edits publish through their own hook | `publishEdits(const Scene&)` runs after each applied batch, in both loops. `publishFrame` stays render's, and since S11-T4 (#210) it runs after `publishEdits` too: render takes a packet at the same tick with a newer sequence in place of the current one (`engine/client/src/render/PacketHistory.cpp:37`), so an edit reaches the views without a tick. The old reason, that render dropped a snapshot whose tick did not advance, went with `SnapshotHistory`. | 2026-10-27 (S9-T13); the `Scene` argument 2026-10-29 (S9-T16); the packet 2026-11-21 (weekly review), § *Commands and the idle simulation* |
| Every batch publishes | The editor publishes after every applied batch and once at the end of the startup load. Only a command that changes the scene raises the edit revision, so a select publishes without one. | 2026-10-29 (S9-T16), § *The editor snapshot* |
| Panels send through one sender | `EditorCommands` builds each command with the edit session and submits it. Panels never touch the session, which belongs to the simulation thread. A File menu item whose command needs more than `EditorCommands` holds is a callback that `EditorApp` gives `PanelsManager`: Export needs the `Project`, the `AssetIndex` and a mutable registry, and S10-T4's Run takes the same route. | 2026-10-29 (S9-T16); the menu callback 2026-11-02 (S10-T3, accepted at its merge), § *The hierarchy panel* |
| Hierarchy edits | A reparent keeps the world transform. A created or dropped child goes first. A reorder is a reparent to the same parent. A right-click selects the row, unless the row is already selected, which keeps the selection. | 2026-10-29 (S9-T16); the selected row 2026-10-31 (S9-D6), § *The hierarchy panel* |
| The default layout yields to a saved one | It is built only when the dockspace's node does not exist, and a loaded layout creates that node. | 2026-10-29 (S9-T16), § *The layout* |
| The layout is also saved at shutdown | Besides each `WantSaveIniSettings`, the editor saves once before the ImGui context is destroyed, because ImGui raises the flag only seconds after a change. | 2026-10-31 (S9-T19), § *The layout* |
| Two views | A scene view and a game view, tabbed in the dock's centre. Each draws its own render target since S11-T10 (#221). | [[Editor - Brief]], 2026-10-31; § *The layout* |
| The selection is a set with an active entity | `EditSession` holds the selected entities and the active one, the last one clicked. F2, Create Child and the values the inspector shows follow the active entity. | 2026-10-31 (S9-D6), § *Multi-select* |
| Ctrl and Shift, no box | ImGui's `BeginMultiSelect` over the visible rows, with box selection off. A Shift range and Ctrl+A take visible rows only, so they never select inside a collapsed subtree. | [[Editor - Brief]], 2026-10-31; § *Multi-select* |
| Main keeps its own selection while a select is in flight | A select command carries the whole set and a sequence number from main. Main draws its own set, and ignores the snapshot's until the snapshot carries that number. | 2026-10-31 (S9-D6), § *Multi-select* |
| Delete and a move act on the topmost selected entities | A selected entity with a selected ancestor is left out, because it dies or moves with that ancestor. Each is one command over a list in hierarchy order. A move into any moved subtree is refused. | 2026-10-31 (S9-D6), § *Multi-select* |
| The inspector edits every selected entity | It lists the components they all have and shows a dash where their values differ. A field edit writes the same value to each, with one record per entity. Add offers every type that one of them lacks and adds it only where it is missing; Remove removes from all. | [[Editor - Brief]], 2026-10-31; § *Multi-select* |
| A rotation axis edit keeps each entity's other axes | The inspector sends the edited Euler axis with the panel's cached rotation. The active entity takes that rotation as it is; the simulation thread decomposes every other entity's own rotation, replaces that axis and recomposes it. A single selection uses the same command. | 2026-10-31 (S9-D6); the active entity 2026-11-03 (S10-T2), § *Multi-select in the inspector, as built* |
| A rename of several gives them one name | The name field shows a dash when the names differ, and an edit renames every selected entity. | 2026-10-31 (S9-D6), § *Multi-select* |
| A move of several counts among the children not moved | The position of a move of several counts among the parent's children that are not moved, and the moved ones land together in hierarchy order. The root works the same way: roots and children dropped there land together among the roots (S15-T10, in review in #319; until it merges, a drop of several at the root is allowed only while one of them is a child). | 2026-11-01 (S10-T1), § *Multi-select as built*; the root since S15-T10's card, 2026-12-29 |
| A refused entity is skipped, not the whole command | A move or a delete of several skips each entity the `Scene` refuses, and raises the edit revision if anything changed. A move into any moved subtree is still refused whole. | 2026-11-01 (S10-T1), § *Multi-select as built* |
| One flagged component per scene | `Camera::main`, `DirectionalLight::sun` and `SkyLight::active` each allow one per scene. The flag is named at registration (`registerComponent<T, &T::flag>`) and kept on the component's registry record, whose field index is found from the member's address, so no edit names a field by position. Ticking it clears it on every other component of the type in the same edit, a component added while another has it starts cleared, and a load with several warns; the first in hierarchy order wins. `ComponentFlag` in `core` finds, counts and sets it. | S13-T14 (#282), Dec 17 |
| An entity its parent orders | A component can register an order function (`registerComponent<T>(tag, &orderFunction)`), kept on its registry record as `orderUnderParent`; `CameraPathKey` registers `CameraPath::orderKeys`. An entity carrying such a component is named and placed by its parent: Rename skips it, Reparent refuses a move that holds it, the Hierarchy greys Rename and refuses its drag, and the Inspector's name field is disabled while any selected entity is one. Delete is allowed. `SetFieldCommand`, Add Component, Remove Component and Delete call the function on the parent after a change, so no generic command names the component. `ComponentRegistry::findOrderedByParent` finds the record from an entity, and the snapshot carries it as `HierarchyRow::orderedByParent`. | S14-T17 (#290), Dec 20; [[Cinematics - Design]] § *Decided*, *Key order and names* |
| `ui/` draws, `edit/` decides | `apps/editor/src/ui/` holds ImGui drawing and the plumbing around it: the panels, the widgets, the theme, the close prompt and the bridge to the render thread. Everything a test can reach lives in `edit/`: the snapshot and its drop resolution, the commands, the session and the slot. Diff coverage skips `ui/`, because no test draws ImGui, so logic put there goes unscored. `edit/` has one folder per subject (`snapshot/`, `fields/`, `session/`, `scene/`, `assets/`, `project/`, `console/`, `camera/`), with `EditorCommands` at its root as the front every panel includes. The editor's `assets/` splits into `index/` and `import/`, and `tests/` mirrors both. | 2026-11-02 (S10-T5); `cmake/coverage_report.cmake`; the folders Miguel, 2026-11-24 (S11-T25, #233) |
| The console is the editor's own log sink | `ConsoleLog`, a member of `EditorApp`, registers a `LogSink` and copies each record into a bounded queue; main drains it at the start of each frame. | 2026-11-03 (S10-D2); ADR-011 §3 amended; § *The console* |
| A Warn or worse from another thread wakes main | Once, until main drains. Info and below, and anything main logs itself, wait for the next frame main builds. | 2026-11-03 (S10-D2), § *The console* |
| The console filters by level and text | A *Show* dropdown lists each level with its count, and a search field takes the message. The channel filter waits until modules register channels. | 2026-11-03 (S10-D2); dropdown 2026-11-06 (S10-T12), § *The console panel* |
| The console keeps 5,000 records | The oldest drop first. Clear empties it. | 2026-11-03 (S10-D2), § *The console* |
| The Profiler panel shows recorded Play sessions | Each Play session is recorded, from Play to Stop, and saved as one file in the project. While Stopped the panel graphs the run the user selects. It is built with Play (E11), not in E1. | 2026-11-03 (S10-D3); ADR-013 §3 amended; § *The Profiler panel* |
| The scene view's camera reads ImGui on main | The scene view panel moves its camera from ImGui's mouse and keys, so "No game input while Stopped" stands and nothing re-attaches the `InputBuffer`. A drag locks the window's cursor through GLFW (`EditorApp::setCursorLocked`, S11-T11). The game view draws through the scene's main active camera. Both cameras are decided in [[Renderer - Design]] § *Decided*. | Miguel, 2026-11-14 (S10-D6) |
| The gizmo is ImGuizmo | The scene view moves, rotates and scales the selection with ImGuizmo (`github.com/CedricGuillemet/ImGuizmo`), as v1 did. The scene view panel draws it on main, over the view's image, and its edits go through the edit commands. It is T3's; picking comes later, so the selection comes from the hierarchy. Camera and light visualizers are the renderer's ([[Renderer - Design]] § *Decided*). | Miguel, 2026-11-24 (S11-D4) |
| A gizmo drag is one undo step | Main numbers each drag, and every per-frame command of that drag carries the number. `EditSession::record` keeps only an entity's first record in a gesture, so a drag leaves one `LocalTransformRecord` per entity, holding its value from before the drag. Since S14-T11 the drag's frames also share one transaction. Gesture 0 keeps every record. | Miguel, 2026-12-05 (S12-T9 `/card-start`), § *The gizmo as built* |
| The gizmo moves the topmost selection | The gizmo sits on the active entity. Its change is applied in world space to every topmost selected entity, the rule that hierarchy moves and deletes follow. | Miguel, 2026-12-05 (S12-T9 `/card-start`), § *The gizmo as built* |
| One transform space for the editor | The scene view's toolbar sets Local or World, and the gizmo and the inspector's `Transform` both follow it. The inspector has no switch of its own, so S10-T6's *Mode* row is gone. | Miguel, 2026-12-06 (S12-T9), § *The gizmo as built* |
| Shortcuts are data on their panel | A panel declares each shortcut as a chord, a scope and an action (`Panel::addShortcut`), the way it declares style vars. `Panel::draw` runs them through `ImGui::Shortcut` after `Begin` and before `onDraw`, and only while the panel is visible, so a hidden tab's shortcuts never fire. There are two scopes: Focused (the panel or a window inside it has focus) and Global. A hover scope waits for a shortcut that needs one, because ImGui has no hover route. Shortcuts that belong to no panel, such as Ctrl+S, are in `PanelsManager`'s own list. ImGui drops a letter chord with no modifier while a text field is active and matches modifiers exactly, so an action checks only its own state. A shortcut with a visible label, such as a tooltip or a menu item, names its chord in one constant that both read. ImGui's per-item `SetNextItemShortcut` is not used: it would split shortcuts between widgets and lists, and its tooltip flag is still beta in 1.93. | Miguel, 2026-12-08 (S12-T10 `/card-start`) |
| Background tasks report to a board | A job that runs for the editor (a create, for now) registers an entry on one `BackgroundTasks` board, reports its steps there and finishes it. Main copies the board each frame, and a report wakes main once until main copies it, as the console does. The board replaces `m_importBatches` as the list of running jobs. Progress never goes through the snapshot, so a step costs no publish. | Miguel, 2026-12-08 (S12-D5), § *Background tasks* |
| Tasks show as toasts and in one window | The three oldest tasks each get a toast in the bottom-right corner, with a line saying what is being read or written, how long the task has run, and a progress bar. A "+N more" line under them opens the *Background Tasks* window, which lists every task, and so does a new *Window* menu. | Miguel, 2026-12-08 (S12-D5); the elapsed time Miguel, 2026-12-15 (S13-T8), § *The task toasts and window as built* |
| A finished toast closes itself | A task that succeeds shows *Done* for about 3 seconds, then its toast closes and main removes its entry. A cancelled task does the same with *Cancelled*. A failed task keeps its toast, with the error, until it is dismissed. | Miguel, 2026-12-08 (S12-D5); cancelled Miguel, 2026-12-18 (S13-T9 `/card-start`), § *The task toasts and window* |
| A task's states are the board's | `BackgroundTasks` owns six states and refuses any move its table does not list. An entry is `Submitting` until its batch is stored, so nothing waits on an entry without its batch. A cancel is a request: the job ends the task, and one that never reaches another report point ends as succeeded or failed. | Miguel, 2026-12-16 and 2026-12-18 (S13-T9 `/card-start`), § *The task states* |
| Asset edits are Inspector-first and copy-and-swap | Materials, textures (`TextureSampler`), and `.terenderer` settings are edited live in the Inspector through `ResourceId`-keyed commands. The simulation thread clones the loaded payload, replaces dependencies in slot order, retires the old payload if an upload is in flight, and records a fresh upload. No dedicated Material Editor window or node graph in E2. | Miguel, 2026-12-19 (S14-D1); ADR-024 §9 amended, § *Asset edit path* |
| Texture sampling uses a GL sampler pool | `GlRenderDevice` keeps a small pool of sampler objects covering `TextureSampler`'s combinations (`wrapU`, `wrapV`, `filter`) and creates bindless handles with `glGetTextureSamplerHandleARB`, so editing sampler state never re-uploads mip data. A handle stays resident until its texture is destroyed, so a texture holds at most 18. | Miguel, 2026-12-19 (S14-D1), the handle's lifetime 2026-12-24 (S14-T13 `/card-start`); built by #309, § *Sampler editing as built* |
| Play keeps unsaved asset edits live | Because one `ResourceCache` spans Stopped and Playing (ADR-024 §4), unsaved asset edits stay live during Play with no per-asset backup copy, matching Unity's asset persistence and Unreal's package/PIE split. | Miguel, 2026-12-19 (S14-D1), § *Asset edit path* |
| One `EditTransaction` per user action | `EditSession` groups multi-step edits (flag switches, `MeshRenderer::rebuildSlots` with dropped slot overrides, and entity create, destroy and reparent) into one transaction that commits or discards on failure. Undo records name assets by `ResourceId`, never by handle or slot. Unsaved asset `ResourceId`s are tracked separately from the scene's `editRevision`. | Miguel, 2026-12-19 (S14-D1), built by S14-T11 (#307) and S14-T24 (#310), § *Transactions as built* |
| A destroy leaves one record per entity | Each holds the old `Entity`, its parent, its sibling position, and every component but `Hierarchy` as payload bytes plus the full `Entity` references it held, because the bytes drop a reference's generation. A child's record comes before its parent's, because undo walks the records newest first and must recreate a parent first. A removed component's record holds the same references. | Miguel, 2026-12-24 (S14-T24 `/card-start`), built by #310, § *Transactions as built* |
| Deleting assets leaves no undo record | The files do not come back, so undo must not restore references to them. The command still marks the scene unsaved. An older record can still name a deleted asset, so T8 decides whether undo skips it or the delete clears the history. | Miguel, 2026-12-24 (S14-T24 `/card-start`), kept by #310 |
| An Inspector drag is one undo step | It works as the gizmo's drag does: main numbers the drag, and `EditSession` keeps the first record of each entity or asset, its value from before the drag. This covers component and asset fields, so a gesture must accept asset records. The gizmo and the Inspector must draw their numbers from one counter, because `EditSession` treats an equal number as the same drag. | Miguel, 2026-12-24, built by S14-T12 (#308), § *Asset editing as built* |
| Deleting an unsaved asset drops its unsaved edits | `DeleteAssetsCommand` removes each deleted asset's id from the unsaved set, because there is no file left to save. An asset whose delete failed stays in the set. | Miguel, 2026-12-24, built by S14-T12 (#308), § *Edit transactions and unsaved assets* |
| The editor holds the assets it edits | A cache handle on the selected asset and on every unsaved one, so `ResourceCache::replace` always finds the entry, and neither a deselect nor a scene switch frees an edit no file has. A save or a delete lets the handle go. | Miguel, 2026-12-24 (S14-T12 `/card-start`), built by #308, § *Asset editing as built* |
| One selection, entities or assets | Selecting an entity clears the asset selection, and the reverse, as in Unity. With several assets selected the Inspector shows only how many. The Inspector follows a browser click when the button is released and no drag started, so a material can be dragged onto the selected entity's slot. | Miguel, 2026-12-24 (S14-T12 `/card-start`), built by #308 |
| How a material's fields are edited | The base color factor shows as a color and an opacity, so `FieldVisitor` needs no `Vec4` kind. A texture can be set to *None*; a component's asset field still cannot ([[Backlog]]). | Miguel, 2026-12-24 (S14-T12 `/card-start`), built by #308 |
| The Inspector edits the tonemap and the anti-aliasing of a `.terenderer`, not its shaders | The startup refresh rewrites every shader field, so an edited one would not survive a restart. An engine asset shows its fields read-only, because a project cannot change it. | Proposed in S14-T12's scaffold, accepted with #308's *Decisions*, 2026-12-24 |
| GPU replacement commits only on success | Upload handlers return `std::error_code`; `GpuCopies::apply` swaps and retires the old copy only when the handler succeeds, and `uploadMaterial` never frees the live record on a failed write (R10). | Miguel, 2026-12-19 (S14-D1), built by S14-T10 (#306), § *GPU replacement and D13* |
| `addEntryDependency` refuses uploaded types | Uploaded/marked types must replace their full payload and slot-ordered dependency list through the copy-and-swap path, so D13 cannot produce a silent stale binding on render. | Miguel, 2026-12-19 (S14-D1), built by S14-T10 (#306); § *GPU replacement and D13* |
| An open replaces the live scene in place | One `Scene` stays live. An open clears it, loads the new scene into it with `SceneAsset::load` while the old scene's handle is still held, then releases that handle and drains frees, so content the two scenes share is never reloaded. Opening the scene that is already open does nothing. A staging `Scene` and a swap were rejected (§ *Opening a scene*). | Miguel, 2026-12-20 (S14-D4); ADR-024 §4; [[Scene - Design]] § *Ownership and lifetime* |
| A failed open opens an empty scene | The old scene's handle is released, the editor opens on an empty scene with no scene file, and a save is refused, as after a failed startup load. Nothing on disk is lost, because the unsaved prompt has already run. | Miguel, 2026-12-20 (S14-D4), § *Opening a scene* |
| A switch with unsaved edits asks first | The close prompt's Save, Discard and Cancel. Save then open is one command (`AfterSave` gains an open target, as it has `Close`), so a failed save leaves the current scene open. Unsaved asset edits are not scene state and survive a switch. | Miguel, 2026-12-20 (S14-D4), § *Opening a scene* |
| A switch resets the scene's session state | The selection, the records, the gesture, the Timeline preview and the delete preview are cleared. The snapshot carries the open scene's id and a counter that each open raises, and main resets its own state when the counter changes. | Miguel, 2026-12-20 (S14-D4), § *What a switch resets* |
| The editor reopens the last opened scene | Per user, in `editorSettings/scenes.toml`. With none, or with an id the asset index does not hold, it opens the startup scene that `project.toml` names, as Unreal's *Load Level at Startup: Last Opened* does. | Miguel, 2026-12-20 (S14-D4), § *Which scene the editor opens* |
| The scene view camera is remembered per scene, per user | The same file keeps each scene's fly camera pose by scene id, and an open restores it. Moving the camera never marks the scene unsaved. | Miguel, 2026-12-20 (S14-D4), § *Which scene the editor opens* |
| A new scene has a typed name, a camera and a sun | The shared create dialog, "New Scene" at first, under client and common only. It holds a main `Camera` and a sun `DirectionalLight`, and creating it does not open it. The first-launch fallback writes the same scene, so the triangle mesh goes. | Miguel, 2026-12-20 (S14-D4), § *Creating a scene* |
| The startup scene is set in Project Settings | A *Project Settings* window picks the client startup scene and saves `project.toml`, as Unreal's *Maps & Modes* sets its *Game Default Map*. Delete refuses the startup scene, as it refuses the open one. | Miguel, 2026-12-20 (S14-D4), § *The startup scene* |

## Threads and channels

```mermaid
flowchart LR
    subgraph Main["Main thread"]
        E["GLFW events<br/>imgui_impl_glfw"]
        P["Panels draw from<br/>the newest snapshot"]
        F["ImGui frame"]
        E --> P --> F
    end
    subgraph Sim["Simulation thread"]
        A["Apply a command batch<br/>as a loading phase"]
        V["Publish the editor snapshot"]
        A --> V
    end
    subgraph Render["Render thread"]
        S["Draw each view from the frame packet"]
        O["ImGui hook: imgui_impl_opengl3"]
        S --> O
    end
    subgraph Jobs["Job workers"]
        T["A background task<br/>reports its steps"]
    end
    P -->|"Commands, bounded, never dropped"| A
    V -->|"Editor snapshot, newest wins"| P
    V -.->|"Wake main"| E
    A -->|"Starts the job"| T
    T -->|"Task board, copied each frame"| P
    T -.->|"Wake main, once until copied"| E
    F -->|"Draw data, newest wins"| O
    F -->|"Texture requests, in order"| O
```

Each arrow is a copy under a short lock, never a shared reference. Beside these, the frame
packet feeds the scene draw: it moves rather than copies, and simulation publishes one after
each applied batch as well as after ticks ([[Renderer - Design]] § *Packet delivery*).

## The ImGui hook

`Client::start` takes an optional `ImGuiHook*`. The runtime passes none, so `client` and the
runtime never link ImGui. The render thread makes three calls on it:

| Call | When |
|---|---|
| start | Once, after `gladLoadGL` succeeds and before `signalReady`, so main is still blocked in `Client::start`. |
| draw | Every frame, after the scene draw and before `swapBuffers`. It takes no size: the backend reads it from the draw data, which main's frame filled. It takes each view's token and GL texture name, good for that call only ([[Renderer - Design]] § *The editor's views as built*). |
| stop | Once, before the render thread releases the context, also after a failed frame. |

The editor's hook, `ImGuiBridge`, owns `imgui_impl_opengl3` and the consuming side of both
channels. On each draw it applies every queued texture request in order, then draws the newest
draw data, or the last one again when none is new. It uses ImGui's threaded helpers,
`ImDrawDataSnapshot` and `ImTextureQueue` ([[Editor - Research Brief]] § *Dear ImGui over a
render thread*). They live in `imgui_club`, not in ImGui, so they are a second pinned dependency.

The draw data crosses in three snapshots: main writes one, one waits, and render draws one.
`publish` swaps main's slot with the waiting one, and `draw` swaps the waiting one into its own
slot when a frame is new. Both swaps take the bridge's lock, so main never writes the slot render
is drawing. Two slots are not enough, because render keeps drawing its slot while main may
publish twice. The texture queue's `UpdateTexFunc` is set to `ImGui_ImplOpenGL3_UpdateTexture`
when the bridge is built; without it, the first processed request asserts.

- `imgui_impl_opengl3` embeds its own GL loader. Leave it: glad is private to `client`, and both
  loaders read the same current context.
- `ImGui_ImplOpenGL3_Init` needs a current GL context, so it runs in the hook's start, on the
  render thread, never in the editor's `init()`. It also needs the ImGui context, so that
  context must exist before `startClient()` (§ *The ImGui frame on main*).
- Starting before `signalReady` keeps the backend's writes to `ImGuiIO` from racing main's
  `imgui_impl_glfw` init.
- Main must hand over a snapshot of the draw data, never ImGui's own `ImDrawData`, which the
  next `NewFrame` rewrites while render may still be reading it.

## The ImGui frame on main

In `init()`, the editor creates the ImGui context **before** `startClient()`, because the hook's
start runs inside that call and initializes `imgui_impl_opengl3` against the context. After
`startClient()` returns, it initializes `imgui_impl_glfw` on the window's native handle, which
`Window`, `Client` and `ClientApp` expose to main.

- **Callback order bites.** `ImGui_ImplGlfw_InitForOpenGL` with installed callbacks chains the
  callbacks that `Window` set before it. It must run after `Window::open` and
  `setInputBuffer`, or `Window`'s callbacks replace ImGui's and ImGui gets no input.
- On each wake, main takes the newest editor snapshot, runs `NewFrame`, draws every panel from
  that snapshot, renders, and publishes the draw data and the texture requests.
- ImGui settles some interactions over a few frames. Main asks for one more frame after a frame
  that had input, while input is still queued after `NewFrame` (ImGui trickles a press and a
  release that arrive together over two frames), or while ImGui reports an active item and a
  mouse button is down. A focused text field stays active with no input at all, so the button
  test is what lets main sleep beside it (S9-T17). With no input, main sleeps. Input is read
  from ImGui's internal `InputEventsQueue`.
- **Asking for a frame posts nothing.** `ClientApp::requestMainFrame()` sets a main-only flag,
  and the next `mainThreadUpdate()` clears it and polls events instead of waiting (S9-T21). The
  poll also drains the empty events that other threads posted through `wakeMainThread()`. No
  wake is lost, because the frame after the poll takes the newest snapshot. With a time, the next
  update waits at most that long; of two times asked in one frame, the sooner holds (S13-T8).
- **Shutdown order.** `imgui_impl_glfw` shuts down first, while the window still exists. Then
  `ClientApp::stopClient()` stops the render thread, which runs the hook's stop. Last, the context
  is destroyed. `stopClient()` never throws, unlike `ClientApp::shutdown()`, so `~EditorApp` can
  run the same order: the destructor's body runs while the client is still rendering the bridge.
- `ClientApp::mainThreadUpdate()` already waits on events, or polls them after a
  `requestMainFrame()`, and sets the title. The editor's override builds the ImGui frame after
  that, and adds the unsaved marker to the title.

## Commands and the idle simulation

`app` holds the bounded admission that [[Simulation Thread - Design]] § *Input and control
handoffs* specifies: FIFO, a full or closed queue rejects visibly and never evicts, and
commands accepted but not applied at shutdown are reported as cancelled.

- A command is a type with one virtual `apply` that receives the live `Scene`. The editor
  defines the concrete ones: create, delete, reparent, select, add and remove a component, set
  a field, and save. `app` knows none of them.
- Each `apply` records the old value it replaces into the editor's edit session, the one place
  that holds undo records and the selection on the simulation thread (ADR-027 §5). The record
  cannot stay in the command, which is destroyed at the end of its batch (§ *The inspector*).
- Applying a command never waits for a tick. An accepted command wakes the simulation thread,
  which applies the whole batch at the top of each pass of its loop, before that pass's ticks
  and never inside one. After a batch that held a command, the loop calls `publishEdits(scene)`
  and then `publishFrame`, in both loops (`engine/app/src/SimulationThread.cpp:213-224`).
- An App whose `simulationTicks()` returns false has no tick deadline. Its thread skips the
  advance and the tick's `publishFrame`, and sleeps in `waitForCommands()` until a command
  arrives or stop is requested. Its edits still reach render through the batch's `publishFrame`. `EditorApp` returns false. The runtime keeps the default and never submits
  a command, so its loop does not change.
- The queue is open only while the simulation thread runs, so a command submitted before the
  run or after stop is rejected. Commands still queued at shutdown are cancelled with one
  warning that gives their count.
- **A refused command reaches the panel that sent it** (S13-T15, #279, Dec 17). Every `EditorCommands` sender
  returns the queue's `std::error_code`, and still logs the warning. A panel that waits for an
  answer waits only once its command was accepted:
  - The hierarchy raises its selection sequence only when the select was accepted, so a refused
    click leaves it on the selection the session last confirmed, and it adopts the next snapshot
    without a second click (`HierarchyPanel::sendSelection`).
  - The delete dialog opens either way. A refused preview shows *Cannot find the files that use
    it:* with the queue's message in place of the waiting line, and Delete stays disabled until
    the dialog is cancelled and opened again.
  - Every other sender ignores the code: a refused edit, create or save leaves nothing waiting,
    and the console shows the warning. A create whose refresh is refused (R07) belongs to the
    [[Backlog]]'s *Design the editor operation lifecycle*.
- A batch is a loading phase (ADR-026 §4). `App::applyCommands` runs `runLoadingPhase()` after
  a non-empty batch; an error logs one warning and the app keeps running
  (`engine/app/src/App.cpp:219`). A command is destroyed before that phase runs, so the command
  that sets an `AssetRef` runs its own phase after adding the id as a dependency of the scene
  entry. It writes the fields only when the new entry is Ready, which also catches an entry that
  had already failed, a case the batch's phase reports with no error.
- **The idle loop consumes no input.** `beginTick` is the only consumer of the `InputBuffer`,
  so a Stopped editor would fill it into overflow recovery. The editor detaches it once, at the
  end of `init()`, through `ClientApp::detachInput()` and `Client::detachInput()`, which sets
  the window's buffer to null. Play, at E11, attaches it again.

## The editor snapshot

ADR-027 §2 calls this the published editor view. The type is `EditorSnapshot`, because "view"
is kept for the scene view and the game view, the two viewports.

After every applied batch, and once at the end of the startup load, `EditorApp::publishEdits`
builds one snapshot from the edit session and the `Scene` it is passed, publishes it into a
newest-wins slot (`EditorSnapshotSlot`) under a short mutex, then calls `wakeMainThread()`.
Main takes the newest snapshot at the start of each frame and keeps drawing its own copy until
a newer one arrives. The startup publish exists because the Stopped editor gets no batch before
the first edit, so without it the panels would start empty. The snapshot holds:

- the hierarchy, depth-first: each entity's handle, depth, name and child count;
- the selected entities, the active one and the sequence number of the last select applied
  (§ *Multi-select*), the components every selected entity has as the active entity's field
  rows, each with a mixed flag, one mixed flag per Euler axis of `Transform`'s rotation, and the
  types that any selected entity lacks (§ *The inspector*);
- one row per camera path, in hierarchy order, with its evaluator already built
  ([[Cinematics - Design]] § *Decided*, *Timeline data*);
- the selected assets, the inspected asset's field rows when exactly one is selected, and whether
  any asset has unsaved edits (S14-T12, #308; § *Asset editing as built*);
- the edit revision, raised by each command that changes the scene, and the saved revision.

Roots come in the order `Scene` keeps for them since S10-B2 (#197, Nov 10; [[Scene - Design]]
§ *Built-in hierarchy*): a new entity lands last, and so does a move to the root until #319 merges (§ *The hierarchy panel*). Collapsed branches and scroll positions are main's own UI state, not part
of the snapshot. The whole snapshot is rebuilt on each change. At 1,000 entities that is a few
kilobytes per edit; ADR-027 § *What would move this* names the measurement that would change it.

## The hierarchy panel

`PanelsManager` draws the dockspace first, because a dockspace hosts only the windows submitted
after it, then each `Panel`. A panel's window name is fixed, because ImGui keys the saved layout
by it. Panels send edits through `EditorCommands`, which builds each command with the edit
session and submits it; a refused submit logs a warning and returns the queue's code to the
panel (§ *Commands and the idle simulation*).

- **Drawing.** The rows are flat and depth-first, so the panel builds the list of visible rows
  (a collapsed row skips the deeper rows after it) and draws them through `ImGuiListClipper`.
  The rows touch, so a drag never hovers a gap that belongs to no drop target.
- **Drop zones, as in Unity.** The top quarter of a row inserts before it, the bottom quarter
  after it (or as the first child when it is open), and the middle makes the dragged entity the
  first child. The empty space below makes it the last root. `EditorSnapshot::resolveDrop` turns the
  hovered gap into a position: `Scene` counts a position among the other children, so a move
  down inside the same parent lands one gap earlier.
- **Roots reorder like children** (S15-T10, in review in #319; until it merges, `master` draws no
  highlight between two roots). With no parent, the gap and the position count the roots, and the
  empty space passes the number of roots as its gap. The lane decided that, and that an entity a move
  leaves in place gets no undo record, under a parent too.
- **Drops the panel refuses.** A drop into the dragged entity's own subtree and a drop that changes
  nothing draw no highlight. A command the `Scene` still rejects,
  such as one for an entity that died in the meantime, logs a warning and changes nothing. No
  caller needs to tell the reasons apart, so the [[Backlog]]'s `bool` mutator entry stays armed.
- **Commands.** Create, delete, reparent, rename and select. A reparent and a move to the root
  keep the world transform (`ReparentMode::PreserveWorld`). A reorder is a reparent to the same
  parent. Create Child and a drop expand the parent.
- **Selection and keys.** Clicks select through ImGui's multi-select (§ *Multi-select*). Delete
  removes the topmost selected entities and F2 renames the active one, both ignored while a
  name is being typed. Rename edits the row in place;
  Escape restores the old text, so a cancelled rename sends nothing.

## Fields: names, rows and edits

[[ADR-016 - Serialization (binary primitives & describe-once seam)]] §2 makes the inspector a
third visitor over `visit`. That needs a name per field, so `field` takes one first:
`archive.field("position.x", local.position.x)`. The name is a string literal. `Writer`,
`Reader` and `ReferenceVisitor` ignore it, so no byte on disk changes. Built by S9-T14 (#164),
which kept each archive's nameless `field(value)` as the root entry, so a `visit` that forgets a
name still compiles. The field visitor can refuse it by offering no nameless overload.

`core/serialization` gains a field visitor shaped like `ReferenceVisitor`: a templated
`field(name, value)` that dispatches to one virtual function per C++ type. It has no nameless
`field(value)`, so a `visit` that forgets a name does not compile against it. The read-only
kinds reach it by value, so no visitor can write them. An `AssetRef<T>` reaches it as its id and
handle slot by reference, with `resourceTypeTag<T>()`, which is empty until a cache registers a
loader for `T` (S10-T8). Each registered component gains two
walks in its registry record, beside `visitReferences`: `visitFields` walks the component in
place, and `editFields` walks a copy and assigns it back with the component's own `operator=`.
The copy is what keeps derived state right, because `Transform`'s assignment re-propagates its
subtree (`engine/core/src/components/Transform.cpp:8`). Neither walk refuses a zero scale, which
`setLocal` does.

| Kind | Inspector widget |
|---|---|
| `bool`, signed and unsigned integers, `float`, `double` | Checkbox or drag field, clamped to the field's range label and moving at its speed label. An integer whose labels name its values (`FieldLabels::options`, position 0 naming value 0) is a combo of those names instead; a value with no name shows as its number, and a mixed selection shows a dash. Built by S14-T17 (#290) for `CameraPathKey`'s interpolation, and for its easing until S14-T5 (#302) replaced that field. |
| `Vec3` | One colour picker with the colour label, otherwise X, Y and Z drags (since S12-T5). |
| `std::string` | Text field. The entity's name is the inspector's header instead (§ *The inspector*). |
| `StringId` | Read-only, shown as its hash. |
| `AssetRef<T>` | A picker over the client and common assets of the field's type, shown by path. It has no None entry, so a reference cannot be cleared yet. Set through `SetAssetFieldCommand` (§ *Commands and the idle simulation*); built by S10-T8 (#190 `6764a8a`). |
| `Entity` | A combo over the hierarchy, with None first, that is also a drop target for one entity dragged from the Hierarchy. A dead target shows as None. Set through `SetFieldCommand`; built by S14-T4 (#289). |
| A bulk vector | Read-only, shown as its element count. |

## The inspector

The inspector draws the selected entity from the snapshot: its name as a header, then each
listed component with its fields, then an Add Component menu, which a right click on the empty
space below its button also opens (S12-T5). Every edit goes through `EditorCommands`. Decided
at S9-T17's `/card-start` on 2026-10-30.

- **Rows.** The editor implements the field visitor twice, both on the simulation thread: a
  collector that turns a component into rows `{field index, name, label, tooltip, kind, value,
  labels}` under their component, and a setter that writes one value at one field index. A
  row's `FieldValue` is a variant of the exact C++ types. A read-only kind holds what is shown:
  a hash, an id or a count as `std::uint64_t`. An `Entity` field holds its target, or the empty
  entity when the target is dead, and its row carries the target's name beside it. The field index is
  the field's position in `visit`, counting every field, so it is stable within one build.
- **Set field.** The command carries the entity, the component type, the field index and the
  value, and edits through `editFields`. It refuses a value whose type differs from the field's,
  and any read-only field. An equal value changes nothing, so it keeps the edit revision.
- **What is listed.** A component is listed when its record has `visitFields`, so `Hierarchy`
  never is. `Name` is left out, because the header renames through `RenameEntityCommand`.
  `Transform` is listed but cannot be removed. Add offers every registered type with a field
  walk that the entity lacks, except the three built-ins.
- **Add and remove.** `Scene::addComponentRaw` adds a default value built through the record's
  storage, as the scene read does, and `removeComponentRaw` removes one. Both refuse
  `Hierarchy`, `Transform` and `Name` themselves, because `ArchetypeStorage::removeComponent`
  checks nothing (`engine/core/src/scene/ArchetypeStorage.cpp:66`). `componentRaw` becomes public.
- **Old values.** A command is destroyed at the end of its batch (`engine/app/src/App.cpp:210`),
  so each `apply` writes its record into `EditSession`, as a variant: a field edit, a rename, an
  added component, or a removed component with its payload bytes. Those bytes keep an `Entity`
  field's index without its generation, and an `AssetRef`'s id without its handle, so an undo
  of the removal must restore both. Since S14-T24 the record also holds the full `Entity`
  references. The other records are in § *Transactions as built*.

## The inspector panel

As built (S9-T17). The panel draws only from the snapshot and sends every edit through
`EditorCommands`. Each component body is a two-column property table that shares one label width
across the panel, so labels line up between components. Shared widgets live in `ui/widgets/`.

- **Per-component drawing.** A table in the panel maps a component type to its drawer and its
  Add Component menu path (S12-T5, replacing an `if` chain). `Transform` and `MeshRenderer` have
  their own drawers; every other component falls back to one row per field, by kind, labelled by
  its display name. The lights sit under *Light*, and `MeshRenderer` under *Mesh*.
- **Rotation.** The panel keeps its own Euler angles and ignores older snapshots until the
  rotation it sent comes back, because decomposing the quaternion each frame can flip the angles
  in the middle of a drag. An edit sends one set-rotation-axis command per changed axis, so it
  leaves one record per entity (§ *Multi-select in the inspector, as built*).
- **Drags.** While a drag is active, `dragScalar` hands ImGui the value the drag produced last.
  The snapshot still holds the value from before the edit until the simulation publishes, and
  ImGui would otherwise add the motion to that stale value.
- **Text.** `TextEditField` holds the edit and reports it once, when it ends; Escape restores
  the old text. The hierarchy's rename uses the same widget.
- **Assets** (S14-T12). With an asset selected, the panel draws that asset's fields instead of the
  entity's (§ *Asset editing as built*).
- **Local and World** (S10-T6), as [[Scene - Design]] § *Editor Local / World editing* agreed.
  Since S12-T9 the mode is the editor's one `TransformSpace`, set by the scene view's toolbar; it
  is not saved, and it applies to the whole selection. The snapshot carries the active entity's world values with per-axis mixed flags.
  A World edit sends `SetWorldAxisCommand`, which replaces one axis of each entity's current
  world TRS and calls `setWorld` on the simulation thread, and leaves one
  `LocalTransformRecord` per entity, because `setWorld` can change all three parts. Since S13-B1
  (#277) the command takes every entity's target from the world values before the edit, then
  writes them ancestors first, so a parent and its child selected together end at the typed
  value in either click order. A selected child therefore keeps its world position when its
  selected parent is rotated or scaled in World mode, instead of swinging with it. An edit that
  would need shear is approximated since S10-B3 ([[Scene - Design]] § *Transform propagation*);
  only an entity under a zero scale axis is still skipped and logged. In World
  mode the Euler cache accepts a returned rotation within 1e-4 per quaternion component.

## Multi-select

Designed by S9-D6 on 2026-10-31. Both halves are built (§ *Multi-select as built* and
§ *Multi-select in the inspector, as built*). [[Editor - Brief]] makes it an E1 Should: Ctrl+click
adds or removes one entity, Shift+click selects a range, and there is no box selection.

- **Baseline.** Unity's inspector lists the components every selected object has, shows a dash
  where values differ, and applies an edit to all of them ([Inspect items, Unity 6.2](https://docs.unity3d.com/6000.2/Documentation/Manual/InspectorItems.html);
  [Multi-Object Editing, Unity 3.5](https://docs.unity3d.com/352/Documentation/Manual/Multi-ObjectEditing.html)).
  Unreal's Details panel does the same, with "Multiple Values" in place of the dash (from memory).
  No official page says what Unity's Add Component does with several objects, so ours is our own
  rule, not a copy.
- **ImGui's part.** `BeginMultiSelect` turns Ctrl and Shift clicks into requests; each row's
  selection data is its index in the visible rows. Requests are applied to main's own set in the
  same frame, as ImGui expects. The clipper must include `RangeSrcItem`, beside the dragged and the
  renamed rows. `ImGuiItemFlags_MixedValue` (`imgui.h:1330`) draws the dash.
- **The round trip.** Main's set is what the rows draw. Each change sends one select command with
  the whole set, the active entity and main's next sequence number, so a late command can never
  undo a newer one. The session stores the number, and the snapshot carries it back.
- **Delete and move.** Both take the topmost selected entities in hierarchy order. A drag from a
  selected row carries that list; a drag from an unselected row carries only that row. The move
  is one command, because `Scene` counts a position among the other children, so separate
  commands would shift each other's targets. The payload is an array of `Entity`
  (`apps/editor/src/ui/widgets/EntityDragDrop.cpp:9-11`).
- **The snapshot.** Field rows hold the active entity's values, and each row gains a mixed flag
  set when any selected entity's value differs. A component is listed only if every selected
  entity has it. With 1,000 entities selected the walk is over every one of them, on each edit.
- **Edits.** Set field, add and remove each become one command over the selected entities, so a
  Ctrl+A edit is still one queue slot. Each entity leaves its own record. Since S14-T11 those
  records are one transaction, so they are one undo step (§ *Transactions as built*).
- **Rotation.** The panel's Euler cache holds one entity's angles, so with several selected it
  shows the active entity's angles and sends only the edited axis. A quaternion field's mixed
  flag says nothing about one Euler axis, so the simulation thread decomposes each selected
  rotation and the snapshot carries one mixed flag per Euler axis. S10-T2 moved the
  single-entity edit to the same command, which answers half of the [[Backlog]]'s "one rotation
  edit is four records".

## Multi-select as built

Built by S10-T1 (#178 `9afda8d`, 2026-11-01). The calls it made where the design was silent:

- **A move of several.** Its position counts among the parent's children that are not moved.
  `ReparentEntityCommand` puts the first child after the last unmoved child before that
  position, and each next child after the one before it, because `Scene` counts a position among
  the current other children (`apps/editor/src/edit/scene/HierarchyCommands.cpp`).
- **Refused entities.** A child the `Scene` refuses is skipped and the rest still move, and so
  is a dead entity in a delete. A drop of several at the root skips the dragged roots until #319 merges
  (§ *The hierarchy panel*).
- **A select with a dead entity** drops it and still stores the sequence number. Otherwise main
  would wait for that number forever and never take the snapshot's set again.
- **The active entity** is the clicked end of the last range request, which `RangeDirection`
  names. ImGui fills `NavIdItem` at `BeginMultiSelect` from the previous frame, so it lags one
  click. When the active entity is deselected, the last entity in the set takes over.
- **Right-click needs no code.** ImGui's multi-select selects an unselected row alone on a
  right-click and keeps the set on a selected one (`imgui_widgets.cpp:8588`, ImGui 1.93.0).
- **The drag payload** is an array of `Entity`. The panel remembers the row the drag started
  from, so the clipper never hides it, even when the payload holds only its selected ancestor.
- **Found beside it:** a reparent under a parent that is rotated and scaled differently per axis
  was refused, because ADR-021 refused a local transform that needs shear. S10-B3 (#204, Nov 14)
  made it keep the world position with an approximate rotation and scale.

## Multi-select in the inspector, as built

Built by S10-T2 (#182 `a6c832f`, 2026-11-03). The calls it made where the design was silent:

- **The active entity takes the panel's rotation.** `SetRotationAxisCommand` carries the edited
  axis, its value and the panel's cached quaternion. The active entity takes that quaternion as
  it is, so the panel's wait for the rotation it sent always ends; only the other entities are
  decomposed. Decided with Miguel at `/card-start`.
- **One record per entity.** A rotation edit leaves one `RotationEditRecord` with the old
  quaternion, not four field records.
- **Not `setLocal`.** The command writes the four quaternion fields through Transform's field
  walk, because `setLocal` refuses a zero scale that a field edit allows. The in-session review
  caught it: through `setLocal`, an entity with a zero scale axis could not rotate, and the
  panel's Euler display stopped following it.
- **A mixed Euler axis** differs from the active entity's angle by 0.005° or more, compared
  modulo 360, so angles that print the same under `%.2f` never show a dash. `EditSession` and the
  panel each keep that constant.
- **A mixed checkbox** sets every selected entity to true on a click, as Unity does; ImGui alone
  would flip the active entity's value and send that.
- **A mixed text field** applies on Enter even when the text did not change, and leaving it
  without typing applies nothing.
- **Skipped entities.** A dead entity, or one that lacks the component, is skipped and the rest
  are edited, as S10-T1 does for delete and move. Set field, rename and rotation raise the edit
  revision once per command; add and remove still raise it once per entity.

## The console

Designed by S10-D2 on 2026-11-03, on the sink objects of [[Logger - Design]] § *Sink
registration and delivery*. Built by S10-T11 (the sink) and S10-T12 (the panel). [[Editor -
Brief]] makes it a Should.

- **Baseline.** Unity's Console toggles each level with its count, searches the text and
  clears. Unreal's Output Log adds a filter by log category, which is our channel (both from
  memory). Ours takes Unity's shape, because no module registers a channel yet, so every
  record is `default/default` and a channel filter would offer one entry.
- **The sink.** `ConsoleLog` in `edit/console/` is a `LogSink`. Its `write` runs on whichever thread
  logged, so it copies the record, message included, into a queue under its own short mutex.
  The message points into the dispatch call's stack buffer (`Log.hpp:77-79`), so it must be
  copied. That is one allocation per record, in the editor only. The queue holds 1,024
  records; on overflow it drops the oldest and counts them, and the next drain adds one
  "N records dropped" line.
- **As built (S10-T11).** The queue keeps `StoredLogRecord`, the owning record that
  [[Logger - Design]] § *Sinks* describes, not a type of the editor's own. `drain` returns the
  dropped count and adds no line, so S10-T12's store turns the count into that line.
- **The first records.** `run()` starts logging before `init()` (`App.cpp:42-50`), so
  `ConsoleLog` first copies the always-on ring (`ringSnapshot`) into its queue, then registers
  the sink, with nothing logged between the two calls. The snapshot owns its messages, so a
  thread that logs during the copy cannot tear one.
- **Removal.** `shutdown()` removes the sink, and `ConsoleLog`'s destructor removes it if it is
  still registered, because `run()` skips `shutdown()` when `init()` throws (`App.cpp:72`).
  Removal waits for a `write` in flight, so `ConsoleLog` can be a plain member. `shutdown()`
  removes it **before** `stopImGui()`: `Client::stop` holds its wake lock while GLFW may log an
  error, and a console `write` on another thread takes that lock under the delivery lock to
  wake main (S10-T11).
- **Waking main.** A Warn, Error or Critical from a thread other than main calls the wake
  callback that `EditorApp` gives `ConsoleLog`, at most once until main drains (an atomic flag).
  Main is the thread that called `start()`, which is `init()`'s. The flag is set and cleared
  under the queue's mutex, so a Warn that lands right after a drain still wakes (S10-T11).
  A record from main never wakes, because main drains at its next frame, and Info and below
  never wake, so a thread that logs every frame cannot keep an idle editor building frames.
  The wake is safe after the client stops: `Client::wakeMain` posts only while the client is
  initialized (`engine/client/src/Client.cpp:78-83`).

## The console panel

Designed by S10-D2 with § *The console*. Built by S10-T12.

- **The store.** Main moves drained records into `ConsoleHistory` in `edit/console/`, which keeps 5,000
  and drops the oldest. It keeps a count per level and the list of rows that pass the filter:
  the levels shown, and a case-insensitive search on the message. A drain that reports dropped
  records adds one Info row, "N records dropped", before its batch. Clear empties the records
  and keeps the filters (S10-T12).
- **The panel.** `ui/panels/ConsolePanel` draws the toolbar (Clear, the *Show* dropdown, the
  search field) and the rows through `ImGuiListClipper`, on a darker background. The dropdown
  lists each level with its count and the two columns, time and `[t N]`, which start shown and
  are not saved. A row is the dimmed time and tick, then the level and the first line of the
  message, with Debug in blue and Warn, Error and Critical in their own colours (constants in
  the panel, since `EditorTheme` has none). Selecting a row keeps a copy of the record and
  shows its `file:line:function()` and its module and channel.
- **Following the bottom.** While the view is at the bottom, a change in the row count sets the
  child's content size and scroll before `BeginChild`, so a new row shows in the frame that
  adds it. `SetScrollHereY` would land a frame late, and an idle editor may not build that
  frame (S10-T12).
- **The layout.** The default layout docks the console below the two views. A `layout.ini`
  saved before the panel existed has no node for it, so it opens floating once.
- **Won't, for E1.** The exported runtime's log: `Process` hands the child this process's
  console and streams (`Process.hpp:30`), not the panel. Folding repeated lines, and clearing on
  Play, which E1 does not have.

## The Profiler panel

Designed by S10-D3 on 2026-11-03, against [[Profiler - Design]] and the copied timing metrics of
ADR-019 §3. **Built with Play (E11)**, because in E1 the editor never ticks
(`EditorApp::simulationTicks()` returns false), so the simulation's numbers read zero, and the
*Renderer* panel's *Stats* already shows the render's FPS and frame time (S13-T10, #266, which took
FPS and TPS out of the window title). Tracy stays the live, deep-dive tool; the panel works in
every build, with or without `TE_PROFILE`.

- **A run is one Play session**, from Play to Stop. Before the first run the panel says so and
  draws nothing, so main never builds frames only to redraw it (ADR-027 §1).
- **What a run records.** Every tick: its tick number and work duration. Every render frame: its
  interval and render work. Every frame main builds: its build time, which no metric measures
  today. Each sample carries its time in the run. Today's metrics keep only the latest sample
  (`TimingMetrics.hpp`), so each producer appends to a buffer of its own while recording;
  sampling the latest values from main would miss most ticks.
- **The hot paths.** A sample is an append into storage the producer owns, with no lock and no
  formatting. How the buffers reach main at Stop is decided with E11's Play.
- **What it keeps beside the samples.** The start time, the duration, the scene and the build
  config, because a Debug run and a Release run are not comparable.
- **Where runs live.** One file per run under `project://editorSettings/profiler/`, git-ignored
  like the layout, named by its start time and written with the serialization primitives
  ([[ADR-016 - Serialization (binary primitives & describe-once seam)]]) with a format version.
  Every run is kept until the user deletes it from the panel. A ten-minute run at 60 ticks and
  144 frames a second is about 4 MB.
- **During Play** the panel shows that it is recording, the elapsed time, and the current TPS.
  The graphs appear after Stop.
- **Live render numbers are the Renderer panel's.** The renderer's FPS, frame time and counts
  show at any time, not only during Play, in the editor's *Renderer* panel ([[Renderer - Design]]
  § *Decided*, row *The shared debug tooling*). The Profiler panel records runs and compares them
  after Stop, and shows no live render number. Miguel, 2026-12-07 (S12-T8).
- **After Stop** the panel lists the runs, newest first, and graphs the selected one: frame
  time, tick work and main's build time over the run, with the average and the worst 1% of
  each. Hovering a point shows its tick, which matches the `[t N]` of the console's records.
- **Won't, for now.** The exported runtime's runs, because they would need a second writer in
  another process. Two runs overlaid on one graph.

## Background tasks

Designed by S12-D5 on 2026-12-08 with Miguel. The first users are the asset browser's creates,
which today show nothing until their files appear; what a create reports is [[Content Pipeline -
Design]] § *A create's progress*. The board is built (§ *Background tasks as built*).

- **Baseline** (from memory). Unreal shows background work as toasts in the bottom-right corner,
  with progress and a cancel button, and keeps `FScopedSlowTask`'s modal dialog for work that
  blocks. Unity's `Progress` API shows a bar in the status bar and lists every task, each with
  its own cancel, in a *Background Tasks* window. JetBrains IDEs such as CLion show their
  notifications as toasts in the same corner. Ours takes Unreal's toasts and Unity's window.
- **The board.** `BackgroundTasks` in `edit/tasks/` is a member of `EditorApp`, behind one short
  mutex. An entry holds its title, its job's batch, the step line, the fraction done, and its
  state: running, done, or failed with its error.
- **Who writes what.** The command that starts a job registers the entry on the simulation
  thread, submits the job and records the batch. The job reports each step and ends the entry
  with its result. Main copies the board at the start of each frame, and removes an entry when
  its toast closes.
- **Waking main.** A report from another thread wakes main at most once until main copies the
  board, through an atomic flag set and cleared under the mutex, as `ConsoleLog` does
  (§ *The console*). A job that reports every texture cannot make main build more frames than
  it drains.
- **The bar moves only on a report.** It never animates on its own, and a long step shows a
  still bar. The elapsed time does tick, so a running task costs main one frame a second
  (S13-T8, § *The task toasts and window as built*).
- **It replaces `m_importBatches`.** `shutdown()` waits for every batch the board holds, and the
  delete refusal asks the board whether a task runs (`DeleteAssetsCommand.cpp:55`). The batch
  list never shrank during a session; an entry leaves the board once main has shown its end.
- **The wake reads no vptr.** The board's and the console's wake lambdas call
  `ClientApp::wakeMainThread()` by its qualified name, so a job that reports or logs while
  `~EditorApp` runs no longer races the destructor's vptr write (S13-T9, #285 `b1f412d5`, which
  fixed and deleted Known Issues D9).
- **Cancel** (S13-T9, #285 `b1f412d5`, Dec 18): each running task's toast and window row has a
  cancel button, a report returns whether the task goes on, and `shutdown()` cancels every task
  before it waits. `~EditorApp` cancels before its own wait too, so a test that destroys an editor
  waits for one assimp read at most, not a whole create. The states are § *The task states*.

## Background tasks as built

Built by S13-T7 (#274 `4992a1c5`, Dec 15). The lane took these calls, and Miguel accepted them as
merged on Dec 15, with no reversal:

- **The board submits the job.** `BackgroundTasks::start(title, job)` registers the entry, submits
  the job and records its batch, and the job receives its task id
  (`apps/editor/src/edit/tasks/BackgroundTasks.hpp`). A create's title is *Creating <name>*.
- **A task runs until its job calls `finish()`**, not until its batch is done. The delete refusal
  reads that state through `isRunning()`, so `JobSystem` left the delete commands.
- **Done fills the bar; failed keeps it** where it stopped, and holds the `std::error_code`
  rather than its message, which allocates.
- **Every change from a job wakes main**, a registration included. Main's own `remove()` wakes
  nobody (S13-T8).
- **Entries leave the board through `remove()`** (S13-T8), once a *Done* toast has shown for 3
  seconds or a failed task is dismissed. It refuses a running task, and it waits for the task's
  batch before erasing it: `finish()` is not the job's last instruction, and `waitForAll()` cannot
  see a batch whose entry is gone.

## The task states

Decided at S13-T9's `/card-start` on 2026-12-18 with Miguel, from the six states he added on
Dec 16 after Review R06. S13-T9 builds all six. Unity's `Progress` API has the same split between running, a cancel request, and
three ends.

| From | Moves to |
|---|---|
| `Submitting` | `Running`, once `start()` stores the batch. A `finish()` that arrives first is held, and `start()` applies it right after. A cancel is refused. |
| `Running` | `Cancelling`, `Succeeded` or `Failed` |
| `Cancelling` | `Cancelled`, when the job ends with `ProjectError::ImportCancelled`. `Succeeded` or `Failed`, when the job ended without reaching another report point: a create that wrote all its files is not a cancelled one. |
| `Succeeded`, `Failed`, `Cancelled` | Nothing. A report or a second end is refused. |

- **A refused move changes nothing and is quiet.** A job's tail may still report after its end
  (§ *Background tasks as built*), so a refusal is not a programmer error.
- **Ended means `Succeeded`, `Failed` or `Cancelled`.** `remove()` refuses every other state, so
  it cannot erase a `Submitting` entry and wait on a batch it never had. `isRunning()` is true
  for every other state, so a delete is refused while a create is submitting or cancelling.

## The task toasts and window

- **The toasts** sit in the main viewport's bottom-right corner, stacked upward, the oldest task
  nearest the corner. Each is a small window with no title bar that is never docked, never saved
  in the layout and never takes focus. It shows the task's title (*Creating Sponza*), its step
  line (*Encoding wall_normal (12 of 69)*) and the bar.
- **Three at most, the oldest.** A toast never jumps away while it is read. When one closes, the
  next oldest task moves up from the window. A *Done* toast counts until it closes.
- **"+N more"** under the stack counts the tasks without a toast, and a click opens the window.
- **The window** is an ordinary panel, *Background Tasks*, opened from that line or from a new
  *Window* menu beside *File* and *Tools*. It lists every entry, oldest first, each with its
  title, line and bar. It is not in the default layout, so it first opens floating.
- **Done and failed.** A task that succeeds shows *Done* for about 3 seconds, then main removes
  it. No timer wakes main, so main asks for its own frames (`requestMainFrame`) while a *Done*
  toast is up. A failed task keeps its toast and its row, with the error, until the user closes
  it. The console keeps the job's log line either way.
- **Cancel** (decided 2026-12-18, built by S13-T9, #285). A running task's toast and row have a cancel button. A
  cancelling task reads *Cancelling* with no button, and a cancelled one reads *Cancelled* and
  closes after about 3 seconds, as *Done* does.
- **Which task gets a toast is `edit/` logic**, testable without ImGui: the order, the three,
  the count and the 3 seconds, measured from the frame main first drew the end. `ui/` only draws.

## The task toasts and window as built

Built by S13-T8 (#275 `b6f70cba`, Dec 15), with these calls:

- **`TaskList` replaces `EditorApp::m_taskList`** (`apps/editor/src/edit/tasks/TaskList.hpp`). It
  is main's copy of the board plus what only main knows about each task: when main first listed
  it, when main first saw it end, and when its toast first showed that end. `copy()` replaces the
  whole list each frame, so that state could not live in a plain copy.
- **One update a frame, after `NewFrame`**, because `ImGui::GetTime()` before it is the last
  frame's time, which an idle editor may have slept far past. It removes the expired tasks from
  the board, copies the board, and merges by id in one pass: the board lists oldest first and
  only appends.
- **Only a toast starts the 3 seconds.** A done task beyond the first three waits for a toast,
  whether or not the window shows it.
- **The elapsed time** runs from the update that first lists a task to the one that first sees
  it end, in main's frame time, so it can be one frame late. It reads *42s*, *1m 42s* or
  *1h 02m*. Added mid-card at Miguel's request. `TaskList::getNextChange` returns the sooner of
  the first *Done* toast closing and a running clock's next whole second, and main passes it to
  `requestMainFrame`, which keeps the sooner of two requests (§ *The ImGui frame on main*).
- **The window is the first closable panel.** `Panel::makeClosable()` adds the close button;
  such a panel starts closed, and its open state is not saved with the layout.
- **The toasts** use one ImGui window per slot, not per task, because ImGui never forgets a
  window. Each frame they move to the front, except while a popup is open, or they would hide
  the popup and take its clicks. Their background is a step lighter than the panels (gray 0.20
  against the theme's 0.15), and the step line wraps, so a toast grows a line for a long name.
- **The bar** is the theme's accent (`PlotHistogram` in `EditorTheme.cpp`), with the percentage
  drawn by the widget in the middle, because ImGui's own overlay follows the fill.

## Entity names

A `Name` component in `core/components/` holds one `std::string`. `App` registers it
with `Hierarchy` and `Transform`, and every new entity carries it, named `Entity`. The type is
`Name` rather than v1's `Tag`, because `tag` already means a component's type tag
(`MeshRenderer::tag`), and v1's `Tag` also carried a uuid, which stays opt-in under ADR-007 §1.

- **As built (S9-T15):** `Name` is in the built-in set that `ArchetypeStorage::createEntity`
  gives every entity, beside `Hierarchy` and `Transform`, so every registry that creates an
  entity must register it. `Scene`'s add and remove refuse it, so the inspector cannot remove it.
- It is saved like any component. A scene saved before it has no `Name` block, so its
  entities load with the default name.
- The hierarchy shows the name and renames through `RenameEntityCommand`, which S9-T17's
  inspector reuses, and the runtime's scene log prints it ([[Editor - Brief]], 2026-10-26).
- An entity's disk id is its row, reassigned in tree order at each save, so a reparent
  renumbers the rows after it. Nothing in E1 refers to an entity from outside its scene.

## Save, the unsaved marker and close

Save is a command: the simulation writes the live scene with `SceneAsset::write` over the
startup scene's indexed file, then publishes the saved revision. `EditorApp::createAsset`
refuses an existing path, so save writes through `FileAccess` directly, not through it.

- Ctrl+S and File → Save send the save command. A failed write logs, and the marker stays.
  The write cannot destroy the old file, because `FileAccess::write` replaces a file only once
  the new bytes are complete ([[File Access - Design]] § *The write surface*).
- The title carries `*` at its end while the snapshot's edit revision differs from its saved
  revision, or while an asset is unsaved (S14-T12). `ClientApp::setTitle` applies the title at once, because the editor
  sets it after taking the snapshot, which is after the base class's own title update.
- **As built (S9-T18):** the session's scene file is set in the two startup branches that
  leave the live scene equal to the file, so a save never overwrites a file the editor could
  not read (§ *Decided*). `SaveSceneCommand` carries `AfterSave::Close` for the prompt's Save.
- **The close request.** `App`'s loop stops as soon as `shouldClose()` is true, so the editor
  checks it inside its own `mainThreadUpdate()`, after the wait and before the loop checks
  again. With unsaved edits, in the scene or in an asset, it clears GLFW's flag (`Window::cancelClose`, passed through
  `Client` and `ClientApp`) and opens the prompt. A close caused by a dead render thread cannot
  be cancelled, so it closes without asking.
- **The prompt** (`ui/ClosePrompt`) opens only from inside an ImGui frame, so the close check
  calls `open()` and the frame's `draw()` opens it. Discard requests the stop; Cancel and
  Escape close the prompt and keep the window open.
- E1 has one scene, the startup scene. From T10 a save writes the open scene's file, whichever
  scene that is (§ *Opening a scene*). Since S10-T3 (#179) File → Export, below Save, exports
  the saved files and warns about unsaved edits; the startup load no longer exports
  ([[Resources - Design]] § *The export command*). Since S10-T4 (#181) File → Run, below Export,
  exports the same way and then starts the exported runtime ([[Resources - Design]] § *The Run
  button*).

## The layout

ImGui writes no file of its own: `io.IniFilename` is null. In `init()`, right after it creates
the ImGui context, the editor reads `project://editorSettings/layout.ini` through `FileAccess`.
`NotFound` means the default layout, built with ImGui's dock builder: hierarchy left, inspector
right, and the placeholder scene view and game view as two tabs in the centre. Any other read
error logs a warning and also falls back to the default. The editor saves the layout when ImGui
sets `WantSaveIniSettings`, and once more at shutdown. `projects/dev/.gitignore` ignores
`editorSettings/`.

- **The default yields to a saved layout.** The dockspace is `DockSpaceOverViewport` with a
  passthrough centre. The default is built only when the dockspace's node does not exist, and
  `LoadIniSettingsFromMemory` creates that node, so the load must come before the first
  `NewFrame`.
- **Why it also saves at shutdown.** ImGui raises `WantSaveIniSettings` only `io.IniSavingRate`
  seconds (5 by default) after a change, and with no file of its own it saves nothing when the
  context is destroyed. So `stopImGui()` saves once before `DestroyContext`, or a panel moved just
  before closing would be lost. Each save clears the flag first, even if the write then fails.
- **The folder.** `FileAccess::write` returns `NotFound` while `editorSettings/` is missing, so
  a save creates the folder first and treats `AlreadyExists` as the normal answer.
- **The asset browser** docks at the bottom, as a tab beside the console. The panel is designed
  in [[Content Pipeline - Design]] § *The asset browser* (S11-D3, 2026-11-21).
- **The two views.** Each shows its own render target, sized to the panel (S11-T10, #221). The
  scene view looks through the fly camera (S11-T11, #222), and the game view through the
  scene's main active camera. Both share `ViewPanel`; the mechanism is
  [[Renderer - Design]] § *The editor's views as built*.

## The gizmo as built

Built by S12-T9 (#255 `45930db8`, Dec 6), ported from v1's `Guizmo`
(`runtime/editor/src/UIUtils/Guizmo.cpp` at `v1-reference`). ImGuizmo is pinned to a master commit
in `cmake/deps.cmake`, because its last tag (1.83) predates our ImGui.

- **Where it draws.** `ViewPanel::drawOverImage` runs after `updateCamera`, so the gizmo uses the
  camera that this frame's request carries. Its projection comes from `Camera::getProjection`,
  the one `FrameRenderer` uses, so the handle cannot drift from the image.
- **Main keeps its own matrix during a drag.** ImGuizmo adds each frame's rotation onto the matrix
  it is given, and the snapshot lags the commands main sent. So while a drag lasts, the panel edits
  its own copy of the snapshot's world matrix (`TransformRow::matrix`, which keeps shear).
- **The write.** `GizmoEditCommand` puts the active entity on the sent world matrix and moves each
  other listed entity by the same world-space change, read before any write so that an ancestor's
  move is not counted twice. `Transform::setWorld(const Mat4&)` converts on the simulation thread
  through `Scene::fromWorldToLocal`, so a child's drag writes its local transform.
- **The toolbar.** Move, Rotate, Scale, the Local/World toggle and Snap, over the image's top-left
  corner, each with a tooltip. W, E and R are the scene view's Global shortcuts (§ *Decided*), and
  they never switch the operation during a drag. ImGuizmo always scales in local space.
- **Snapping.** 1 m, 15 degrees and 0.1 for a scale, doubled with Shift and halved with Ctrl.
  ImGuizmo snaps the distance from where the drag started, not to a world grid.
- **Two ImGuizmo gotchas.** `ImGuizmo::BeginFrame()` runs right after `ImGui::NewFrame()`, because
  only it resets the hover flag, and without it the gizmo stops reacting after the first hover.
  `io.ConfigWindowsMoveFromTitleBarOnly` is on, or a drag on a floating scene view also moves the
  window.
- **The handle sits on the pivot.** Sponza's meshes keep their vertices in model space, so their
  pivots are near the model's origin. A *Pivot / Center* toggle waits for mesh bounds ([[Backlog]]
  § *editor & tooling*).

## Asset edit path

Decided on 2026-12-19 (`S14-D1`), starting with materials (`Material`), texture sampling
(`Texture::sampler`), and renderer settings (`RendererSettings`).

- **Inspector-first in E2.** Selecting an asset in the asset browser shows its fields in the
  existing Inspector through the same field-visitor and command pipeline used for components.
  Every edit goes through a `ResourceId`-keyed command on the simulation thread, never through a
  direct UI mutation.
- **Copy-and-swap inside `ResourceCache`.** Because `recordUpload` hands render the live
  `entry.payload.get()` pointer until `finishUploads` (`engine/core/src/resources/ResourceCache.cpp:522`),
  the simulation thread never mutates a loaded payload in place. It clones the payload, applies
  the edit, acquires the full new dependency list in compact slot order (cycle-checked) before
  releasing the old list, calls `retirePayload` (`ResourceCache.cpp:546`), swaps in the new
  payload, and calls `recordUpload`. `ResourceCache::replace` does this since S14-T10; what its
  caller owes it is in [[Resources - Design]] § *The replacement as built*.
- **Sampler-object pool for textures.** A plain `glGetTextureHandleARB` handle permanently locks a
  texture's internal sampler parameters under `ARB_bindless_texture`. Sampled textures therefore
  take their sampler from a small pool of sampler objects (3×3×2 = 18 combinations of `wrapU`,
  `wrapV`, `filter`) through `glGetTextureSamplerHandleARB`, so a sampler edit switches bindless
  handles and refreshes referencing materials with zero mip re-upload and no extra pixel VRAM.
- **Play mode.** One `ResourceCache` lives across Stopped and Playing (ADR-024 §4), so unsaved
  asset edits remain live during Play with no per-asset backup copy.
- **Seam for the future node-graph Material Editor.** A dedicated Material Editor window and node
  graph remain *Later* ([[Capability Map]] § *Renderer*). Three choices keep that addition clean:
  asset edits are `ResourceId`-keyed commands decoupled from Inspector widgets, dirty asset
  tracking lives in `EditSession` keyed by `ResourceId`, and surface code generation stays
  separate from material values ([[ADR-029 - Materials, surfaces and lobes]] §1).

### Baseline comparison (Unity & Unreal)

Checked against official documentation on 2026-12-19:

- **Unity:** `Undo.RecordObject` snapshots an asset before mutation, `EditorUtility.SetDirty`
  marks it unsaved, and `AssetDatabase.SaveAssets` / `SaveAssetIfDirty` writes it to disk.
  Edits to a `Material` asset (or `sharedMaterial`) **persist after exiting Play Mode**; only
  runtime instances (`renderer.material`) reset.
- **Unreal:** `FScopedTransaction` + `UObject::Modify()` groups undo state and dirties the outer
  `UPackage`; `FEditorFileUtils::GetDirtyPackages` / `SaveDirtyPackages` manage saving. PIE
  duplicates the world, not asset packages. Materials use a separate node-graph editor that
  compiles to HLSL on **Apply** or **Save**.

## Edit transactions and unsaved assets

Covers Review R15 and R16 ([[2026-12-16 TechEngine Code and Architecture Review]]).

- **`EditTransaction`.** `EditSession` exposes a lightweight transaction scope (`begin`,
  `record`, `commit`, `rollback`) that groups all records produced by one user action into a
  single undo step and discards partial records if the command fails before commit. It replaces
  ad-hoc multi-record emission for `ComponentFlag` switches, `MeshRenderer::rebuildSlots`
  (capturing dropped slot overrides alongside the mesh ID change), and entity create/destroy.
- **Shared command helper (R15).** Common live-entity checks, record-on-change, and dirty
  marking move into one small helper in `apps/editor/src/edit/scene/` while keeping the
  distinction between skipping a refused entity and rejecting the whole command.
- **Asset undo identity.** Undo records for asset edits store the asset's `ResourceId` and its
  previous value (or previous payload snapshot for structural changes), never a `ResourceHandle`
  or `ResourceSlotId`.
- **Unsaved asset tracking.** `EditSession` tracks a set of dirty asset `ResourceId`s beside
  (and separate from) the scene's `editRevision` / `savedRevision`. Saving writes each dirty
  asset back to its indexed path and removes it from the set only on success; the unsaved marker
  and close prompt check both the scene and the dirty-asset set.

## Transactions as built

Built by S14-T11 (#307, `dfb2ad20`) and S14-T24 (#310, `7ddeb618`), both on 2026-12-24. Undo itself
is not built, so nothing reads the transactions yet.

- **A transaction is a range over the flat record list** (`EditTransaction`: the first record, the
  count and the gesture), so the records stay in one list. A transaction with no records leaves
  nothing.
- **`SceneEdit` is the shared helper** (`apps/editor/src/edit/scene/SceneEdit.hpp`). A command opens
  one, asks it whether each entity is live, records through it and commits. The command still decides
  whether a refused entity is skipped or stops the whole edit. A commit raises the edit revision
  once, however many entities changed.
- **A rollback discards records only.** `SceneEdit` rolls back when it is destroyed without a
  commit, but the scene keeps what the command already wrote. A command that stops half-way must
  undo its own scene changes first.
- **Frames of one drag extend one transaction**: a commit with the same gesture as the last
  transaction adds to it, and gesture 0 never merges. A rolled back frame forgets its targets, so
  the next frame records their old values again.
- **Wrong use stops on a `TE_CHECK`**: a second `begin`, and a record, commit or rollback with none
  open.
- **A mesh change records the slots it dropped**, by name and material id, after the mesh's own
  record, so undo restores the slots before the mesh. Opening a scene and placing a model rebuild
  slots too, but do not record them.
- **What the hierarchy commands record** (`apps/editor/src/edit/session/EditRecord.hpp`). A create,
  a placed model and an added camera path key leave one created record per entity, a parent before
  its children. A destroy leaves one record per entity, a child before its parent (§ *Decided*). A
  reparent records the old parent, sibling position and local transform, because keeping the world
  transform recalculates the local one.
- **A camera path's key order and names are not recorded.** `CameraPath::orderKeys` works them out
  again, so undo has to call the component's order function after it restores or removes a key.
- **Undo has to map old handles to new ones.** A recreated entity gets a new `Entity`, while the
  records, and live components that referenced the old entity, still hold the old one.
- **Only deleting assets still changes the scene with no record** (§ *Decided*).

## Asset editing as built

Built by S14-T12 (#308, `c4dcfeb9`, 2026-12-24), for materials and `.terenderer` files.

- **`AssetEditor` owns the work** (`apps/editor/src/edit/assets/AssetEditor.hpp`): the cache handles
  it holds, the row the Inspector shows, the edit and the save. `EditorApp` updates the handles
  before each publish and releases them all at shutdown.
- **A failed edit has nothing to roll back.** The edit copies the payload, sets one field and loads
  a new texture first, and calls `ResourceCache::replace` last. Any refusal before that leaves the
  loaded payload as it was, and the command then records nothing.
- **A drag's number starts at the press**, and every edit from the held widget shares it. ImGui's
  `IsMouseDragging` starts too late: a drag field edits after 3 pixels, the color picker on the
  press itself, and `IsMouseDragging` is true only after 6. A text edit that the press ends keeps
  gesture 0, or its old value would be lost in the pressed field's gesture.
- **Only an engine asset opens a disabled block.** ImGui draws a color swatch and the color picker
  with an alpha of 0 inside `BeginDisabled(false)`, so the call is skipped, not passed `false`.
- **Save covers the scene and the assets separately.** With no scene file it still writes the assets,
  and a scene with no unsaved edit then counts as saved, so *Save and close* can finish. One asset
  that fails stays unsaved, keeps the editor open, and does not stop the others.
- **An export warns about unsaved assets too**, and exports the saved files, as it does for the scene.

## Sampler editing as built

Built by S14-T13 (#309, `2cb061c1`, 2026-12-24).

- **The editor says that the pixels did not change.** `ResourceCache::replace` takes a same-pixels
  flag, and the upload record carries it to render, because render does not compare pixels. A load
  and a reload never set it. `AssetEditor` sets it for every texture edit, because a texture's only
  editable fields are its sampler's.
- **Render keeps the texture and switches its sampler** (`GpuCopies::uploadTexture`), then rewrites
  the materials that name it. If the slot holds no valid texture, or its
  last upload failed, it uploads everything. The replaced copy gives up the shared texture before it
  retires, or dropping it would destroy the live one.
- **Every handle a texture was given stays resident until the texture is destroyed**, which already
  waits for the fence. GL returns the same handle for the same texture and sampler, so retiring one
  on an edit could free it just as the sampler came back.
- **The pool makes a sampler on first use and deletes them all at shutdown**, after the textures. Its
  min filter always uses mips: a texture with one level is expected to look the same, so 18 samplers
  are enough.
- **A multisampled texture keeps its plain handle** and refuses a sampler with a check.
- **The sky bakes again after a sampler edit** ([[Lighting - Design]] § *The sky as built*).
- **An Inspector row copies only the sampler**, never the mips.

## GPU replacement and D13

Built by S14-T10 (#306, `78e2fb22`, 2026-12-23).

- **R10 (commit on success).** `uploadMesh`, `uploadTexture`, `uploadMaterial`, `uploadShader`,
  and `uploadRendererSettings` return `std::error_code` (`engine/client/src/render/GpuCopies.cpp:213`).
  `GpuCopies::apply` replaces `existing->second` and retires the old copy **only** when the
  handler succeeds; on failure it logs the error, keeps the old GPU copy and bindings intact, and
  still acknowledges the upload token via `finished` so `ResourceCache` can release the retired
  CPU payload. `uploadMaterial` (`GpuCopies.cpp:264`) never frees the previous copy's live
  `materialRecord` when `m_materials.write` fails.
- **A live material's write cannot fail.** A material edit reuses its record, so there is no old
  record to go back to. `MaterialBuffer::write` therefore grows the GPU buffer only for a record
  past its end, which a live record never is ([[Renderer - Design]] § *The material buffer as built*).
- **A first upload that fails still stores an empty copy**, because there is no old one to keep.
- **The GL device reports a refused creation** (S14-T25, #313), so this rollback runs there too
  ([[Renderer - Design]] § *The device*, the *Failures* row).
- **A copy that outlives a failed upload is marked `isStale`.** The cache then holds newer pixels than
  render, so the next sampler edit uploads everything, although it says that the pixels did not
  change. The next upload that succeeds replaces the copy, so nothing has to clear the mark.
- **D13 (uploaded types).** `ResourceCache::addEntryDependency`
  (`engine/core/src/resources/ResourceCache.cpp:144`) refuses uploaded/marked types (checked
  via `isUploaded(entry->typeTag)`), because appending a slot without emitting a fresh upload and
  without preserving compact slot order leaves render with stale bindings. All dependency changes
  on uploaded types go through copy-and-swap replacement instead.

## Opening and creating scenes

Designed by S14-D4 on 2026-12-20 with Miguel, for T10 ([[Editor - Brief]] § *Requirements*).
One scene is open at a time; scenes loaded side by side stay a Won't. The cards are S14-T18 (a
scene load reports a Failed reference), S14-T19 (open), S14-T20 (create), S14-T21 (Project
Settings) and S14-T22 (the per-user file).

- **Baseline.** Unreal keeps two project settings in *Maps & Modes*: the *Game Default Map*
  that the packaged game loads, and an *Editor Startup Map*. A per-user editor preference,
  *Load Level at Startup*, picks the project's map or the last opened one
  ([Changing the default level](https://dev.epicgames.com/documentation/en-us/unreal-engine/changing-the-default-level-of-an-unreal-engine-project),
  checked 2026-12-20). Unity creates a scene from a template in its *New Scene* dialog, and its
  basic template holds a camera and a light
  ([Introduction to scenes](https://docs.unity3d.com/Manual/CreatingScenes), checked
  2026-12-20). Unity asks Save, Don't Save or Cancel before it leaves a modified scene (from
  memory).
- **Ours takes Unreal's split without the editor startup scene.** `project.toml` names only the
  scene that the export and the runtime play, and each user's editor reopens the scene that user
  had open. Our new scene holds what Unity's basic template holds.

## Opening a scene

A double-click on a client or common `.tescene` tile in the asset browser sends
`OpenSceneCommand` with the scene's id. A server scene does not open, as the asset picker leaves
server assets out, and a double-click on the open scene sends nothing and never asks (both
Miguel at S14-T19's `/card-start`). The open is one function on the simulation thread,
`OpenSceneCommand::open`, which that command, a save with an open target and the startup load
all call, so the first snapshot already names the scene (S14-T19). It:

1. does nothing when the id is the open scene's;
2. keeps `m_sceneHandle`, clears the live `Scene`, loads the new scene into it with
   `SceneAsset::load` and a second handle, and runs `rebuildMaterialSlots`;
3. releases the old handle and drains frees, so only what the new scene does not hold is freed;
4. sets the session's scene file from the index record, resets the session (§ *What a switch
   resets*) and publishes.

- **A failed open** still releases the old handle, and leaves an empty scene with no scene file,
  so a save is refused. The command logs the failure; the startup load logs its own.
- **A shared reference that already Failed** drains no error, because the old scene still holds
  it. Since S14-T18 (#291) the load checks each reference's state after its phase and fails with
  that entry's own error, as the first load of it would; a failure one dependency deeper still
  passes ([[Resources - Design]] § *Reference fields*).
- **Unsaved edits.** The double-click opens the close prompt's dialog, naming the scene to open.
  Save sends `SaveSceneCommand` with the open target (`AfterSave::Open`, holding the open
  command), which opens only after a successful write.
  Discard sends the open alone. Cancel sends nothing.

### Why the open clears first

- **The load needs an empty `Scene`.** `SceneAsset::load` reads into an empty `Scene` and clears it on any
  failure (`engine/core/src/scene/SceneAsset.cpp:210-262`). The old scene's references are
  dependencies of its cache entry, not of the `Scene`'s contents, so clearing the `Scene`
  releases nothing while that handle is held.
- **Why the open scene does nothing.** While its handle is held, `load` refuses it as
  `ReadError::AlreadyLoaded` (`SceneAsset.cpp:222-226`). A revert would have to release first
  and reload the shared content, and nothing asks for one.
- **Staging was rejected.** Loading into a second `Scene` and swapping would keep the old scene
  after a failure, but `Scene` cannot be moved (`Scene.hpp:51-57`), it breaks the one live
  `Scene` rule, and a fresh `Scene` starts its generations at 0, so main's old handles would
  name new entities.

## What a switch resets

- **On the simulation thread** `EditSession` clears the selection and the active entity, the
  records and their transactions, the gesture, the camera path preview and the delete preview. It
  raises the edit revision and sets the saved revision to it, so the unsaved marker clears and no
  revision goes backwards.
- **Stale handles are safe.** `Scene::clear` raises every occupied slot's generation
  (`engine/core/src/scene/EntitySlots.cpp:63-77`). An `Entity` that main or a queued command
  still holds is dead in the new scene, and every command already skips a dead entity, so no
  command carries a scene id.
- **Main's signal.** The snapshot carries the open scene's file, its id and path, empty with no
  scene file, so the title needs no lookup, and a `sceneRevision` that each open raises, a failed
  one included. When it changes, main drops its
  selection set and its wait on a select, the inspector's Euler cache, a gizmo drag in flight,
  the hierarchy's collapsed rows and a rename in progress, and the Timeline's state. The scene
  view restores that scene's camera (§ *Which scene the editor opens*).
- **What stays:** the layout, the console, the background tasks, the asset browser's folder and
  selection, the transform space, and unsaved asset edits (§ *Edit transactions and unsaved
  assets*).
- **The title** names the open scene's file (`AssetPaths::nameOf`), or *Untitled* with none,
  then the unsaved marker.

## Which scene the editor opens

- **`editorSettings/scenes.toml`**, git-ignored with its folder, holds the last opened scene's id
  and one fly camera pose per scene id: its position, yaw and pitch. The field of view is not
  stored (S14-T22). It is not `layout.ini`, because a layout is meant to be reused in other
  projects ([[Editor - Brief]] § *Decided*) and a scene id is not.
- **Main owns the file.** `init()` reads it before the simulation thread starts, so the startup
  load reads the last opened id with no lock. Main writes it when the snapshot's open scene
  changes and once at shutdown, through `FileAccess`, as it writes the layout. `NotFound` is an
  empty file; any other read error logs a warning and is treated the same way. One wrong value
  refuses the whole file, so the next write replaces it (S14-T22). `RememberedScenes`
  (`apps/editor/src/edit/session/RememberedScenes.hpp`) holds and reads the file, and
  `EditorApp::switchScene` updates it.
- **Nothing is written before a scene is shown.** Until the first snapshot arrives, main's asset
  list is empty, so a write at shutdown would drop every pose (S14-T22).
- **The startup load's order:** the last opened scene when the asset index holds it on the client
  or common side, because one moved to the server side since then does not open (S14-T22); else the
  client startup scene that `project.toml` names; else the first-launch fallback (§ *Decided*,
  *A named startup scene that no file holds is replaced*). A scene the index holds that does not
  load opens empty, as today.
- **The camera.** On a new `sceneRevision`, main stores the fly camera's pose under the scene it
  leaves, then restores the new scene's pose and ends any ease. A scene with no stored pose keeps
  the camera where it is. An empty scene from a failed open stores nothing, and the scene before
  it stays the last opened one (S14-T22).
- **A deleted scene's pose** is dropped at the next write, which keeps only ids the index holds.

## Creating a scene

- **A creator of its own:** `SceneCreator` in the browser's list ([[Content Pipeline - Design]]
  § *Creators*), as *Create scene...* in the grid's empty-space menu under `assets/client` and
  `assets/common`. A server scene waits for netcode, because only the client has a startup scene.
- **The shared dialog** takes the typed name, "New Scene" at first, shows the first free file
  (`New Scene.tescene`, then `New Scene_1.tescene`) and refuses the names every create refuses
  (`AssetPaths::isValidName`).
- **`CreateSceneCommand`** writes the file on the simulation thread with no job, as
  `CreateMaterialCommand` does, then lists the assets again. It does not open the scene.
- **A server folder is refused by the command too.** The request carries no side, so the
  command splits off the `project://` alias and asks `AssetPaths::sideOf` about the output path,
  because `sideOf` refuses a bare side folder such as `assets/server` (S14-T20). A folder under
  no side folder is not refused; the grid offers no creator there.
- **The new scene** holds two roots: *Main Camera*, with a `Camera` whose `main` is ticked, at
  (0, 0, 5) looking down -Z at the origin, and *Sun*, with a `DirectionalLight` whose `sun` is
  ticked, rotated by Euler (-50°, 30°, 0°) so it shines down (S14-T20).
- **One writer.** `CreateSceneCommand::writeNewScene` builds only the bytes, in a scratch `Scene`
  of its own, never the live one. The command writes them at the first free name through
  `AssetPaths::claimFirstFree`; the first-launch fallback writes them as `Startup.tescene`
  through `EditorApp::createAsset`, its one remaining caller. `writeStartupScene` and
  `findOrCreateTriangleMesh` are gone (S14-T20, #293), so the startup scene references no mesh.
  An existing `Triangle.temesh` stays on disk, and one the index skipped no longer stops a first
  launch.

## The startup scene

- **The *Project Settings* window** is a closable panel (`Panel::makeClosable`), opened from
  *File → Project Settings...*. T10 gives it one row: the startup scene, a picker over the indexed
  client and common scenes, shown by path, with no None entry. It shares the Inspector's picker
  (`apps/editor/src/ui/widgets/AssetPicker.hpp`), so a startup scene the index does not hold is
  shown by its id (S14-T21).
- **`SetStartupSceneCommand`** sets the client startup scene on the simulation thread and saves
  `project.toml`, as `EditorApp::createStartupScene` does. A failed save logs and
  puts the old id back, so the window and the file never disagree. The snapshot carries the
  startup scene's id. The export reads the same `Project` on the same thread. The command refuses
  an id that is not an indexed client or common scene, because the asset can be deleted between the
  pick and the command (S14-T21).
- **Delete refuses the startup scene** and a folder that holds it, as it refuses the open scene
  (`DeleteAssetsCommand::findRefusal`); a scene that is both gives the open scene as the reason.
  Without that, the next launch
  silently replaces the deleted scene by the rule in § *Decided*.
- **Only the client has a startup scene** (`apps/editor/src/project/Project.hpp:32`), so the
  window offers no role. The server's waits for netcode.

## Open questions

None.

## References

- Built by Sprint 09's Story D ([[2026-10 Sprint 09 - Close M6]]).
- Today's editor: `apps/editor/src/EditorApp.cpp`; its client base:
  `apps/clientapp/src/ClientApp.cpp`; the loop that idles: `engine/app/src/SimulationThread.cpp:201-240`.
- The command admission: `engine/app/src/CommandQueue.cpp`, and `App::submitCommand`,
  `applyCommands` and `cancelCommands` in `engine/app/src/App.cpp`.
- The render frame the ImGui hook joins: `RenderThread::threadMain`, `engine/client/src/render/RenderThread.cpp:114`.
- The bridge: `apps/editor/src/ui/ImGuiBridge.cpp`; the frame on main and the shutdown order:
  `EditorApp::mainThreadUpdate` and `EditorApp::shutdown`, `apps/editor/src/EditorApp.cpp:261`, `:346`.
- Save and close: `apps/editor/src/edit/project/SaveSceneCommand.cpp`, `apps/editor/src/ui/ClosePrompt.cpp`,
  and `EditorApp::handleCloseRequest` and `drawClosePrompt`.
- The snapshot, the session, the commands and the sender: `apps/editor/src/edit/`, one subfolder per subject; the
  dockspace and the panels: `apps/editor/src/ui/PanelsManager.cpp` and `apps/editor/src/ui/panels/`;
  the shared widgets: `apps/editor/src/ui/widgets/`.
- The sink the console builds on: `engine/base/src/diagnostics/Log.cpp`, `deliverRecord` and
  the sink table ([[Logger - Design]] § *Sink registration and delivery*).
- The named `field` of each archive: `engine/core/include/TechEngine/core/serialization/Writer.hpp:116`,
  `Reader.hpp:137`, `ReferenceVisitor.hpp:34`; the field visitor: `FieldVisitor.hpp`, and its two
  walks in `ComponentRegistry.hpp`.
