# 🧩 Capability Map

What each engine system must support, at product level: for whom, by which showcase, by the
TechAttack demo, and what is left out. It is derived from the [[Reference Game]] and feeds the
[[Roadmap]]. It never says *how*: that belongs to each system's ADR and design note. A deeper
brief for one system is written only when its goal comes next, from
[[Capability Brief Template]], into `01 Product/Capabilities/`, and linked from its section here. Decided 2026-10-23 with Miguel as
product owner, unless a row says otherwise.

## Targets every system shares

| Target | Value |
|---|---|
| Platform | Windows, for the client and the dedicated server ([[ADR-005 - v2 tech stack & toolchain]]) |
| Hardware | A mid-range gaming PC a few years old, with a 6 to 8 GB GPU |
| Performance | 60 fps at 1080p on that hardware |
| Look | Realistic and physically based |
| Camera | First person |
| Players | 16 to 32 per server in the demo |

## Editor

**For:** developers building a game. **Goals:** E1; import and more than one scene alongside E2, primitive meshes alongside E2b, terrain tools alongside E6, play in the editor alongside E11. **Brief:** [[Editor - Brief]].

| | |
|---|---|
| **E1, internal demo** | No public video (2026-10-25; P4 amended 2026-10-31). A hierarchy that shows each entity's name, an inspector that edits fields and renames entities, and a placeholder scene view; build a scene, save it, export it, and start the runtime by hand. Entity names were added on 2026-10-26 by `/triage`. A Should, added on 2026-10-31 by `/triage`: multi-select in the hierarchy (Ctrl+click and Shift+click, no box selection), with an inspector that shows the components the selected entities share and edits all of them. |
| **E2, alongside (T3)** | Every camera and light shows a visualizer in the scene view: a camera's frustum, a point light's reach, a spot light's cone and the sun's direction, with the selected ones brighter. The game view and the runtime never show them (2026-11-27, `/triage`, S12-D1). |
| **E2, alongside (T10)** | More than one scene in a project. The content browser creates a new scene and opens any scene, one open at a time, a *Project Settings* window sets which scene is the startup scene that the export and the runtime play, and the editor reopens each user's last scene (2026-12-20, S14-D4). Sponza, Bistro and E2b's stress scene each get their own scene. Scenes loaded side by side, and scripts that change the scene at runtime, are not part of it (2026-12-20, `/triage`). |
| **E2b, alongside** | Built-in primitive meshes: a cube, a sphere and a plane, added from the inspector's Add Component menu with no file to import, in every project and in its export. Until then, shapes are imported as files through the asset browser (2026-12-07, `/triage`). |
| **Demo** | Edit scenes · play in the editor and return to the edited state · terrain tools (sculpt, paint, generation settings) · an asset browser with import · a visual game UI designer (§ *Game UI*). |
| **Later** | After R1, as T8 alongside E3: undo (more than one scene moved to E2 as T10 on 2026-12-20, `/triage`, and reopening the last scene joined it at S14-D4) · a project launcher, with T5 packaging. |

## Renderer

**For:** players see the world; developers author materials and lights. **Goals:** E2, E3, E4, E7, E8; surface shaders alongside E11. **Brief:** [[Renderer - Brief]].

| | |
|---|---|
| **Internal demo (E2)** | No public video (first showcase moved to E3 on 2026-12-18). Imported glTF reference models (Sponza, Bistro) with physically based materials, seen through a camera, identical in the runtime and the editor's scene view. Each mesh slot has a material on the engine's standard material, with no shader code (2026-10-30, `/triage`), edited live in the inspector. Lit by a sun and a sky image, with no shadows; correct brightness, smooth edges and cut-out surfaces (2026-10-30, `/brief`). |
| **Internal demo (E2b)** | No public video (first showcase moved to E3 on 2026-12-18). Hundreds of local lights in Bistro or Sponza, and a stress scene of hundreds of thousands of small cubes and spheres (2026-12-29, S15-D1). Split from E2 on 2026-10-31. |
| **Showcase (E3, first public video)** | A physically based sky, a moving sun, day and night, dynamic sun shadows, and ambient occlusion (ambient occlusion and first-video launch decided 2026-12-18, `/product-review`). |
| **Showcase (E4)** | Volumetric fog and god rays. |
| **Showcase (E7)** | Static water with reflections, and trees and rocks drawn out to the view distance. |
| **Showcase (E8)** | Global illumination: bounced light that follows terrain edits and the day and night cycle. |
| **Demo** | A view of about 1 km over voxel terrain, with mesh LOD for objects out to that distance (2026-10-31) · hundreds of local lights at night · ambient occlusion · volumetric fog and god rays · global illumination (bounced light) · static water with reflections · each material picks a shading model from a set the engine provides: lit and unlit from E2; glTF's clear coat, sheen and transmission after E2, with no goal set yet (postponed 2026-11-09, [[Renderer - Brief]] § *Decided*); more later, such as subsurface and foliage (2026-10-30, `/triage` and `/brief`) · developers write surface shaders in code alongside E11, and a Script can set a material's values; the engine still lights them, and a shader keeps working when the engine adds lighting features or the frame is replaced (2026-10-30, `/brief`). |
| **Numbers** | 60 fps at 1080p on the target hardware, with all of the above on screen. In E2b, Sponza and Bistro each hold it with hundreds of local lights, and so do hundreds of thousands of objects (2026-10-30, `/brief`). |
| **Later** | After the demo: a node-graph material editor (2026-10-30, `/brief`) · developers add their own passes to the engine's frame · developers replace the whole frame and still draw through the engine's device seam (2026-10-30, `/triage`). |
| **Not in the demo** | Lighting written by developers: a stylized look uses an unlit material and custom passes instead · replacing the device layer, because the engine's render thread owns the graphics context ([[ADR-018 - Main and simulation threads, render-owned GL]]) (2026-10-30, `/triage`) · ray tracing · VR · HDR displays · low-end PCs and mobile (2026-10-30, `/brief`). |
| **Not product** | The view modes and the light-count heat map are tools for developing the renderer, mainly clustered forward shading. No runtime or shipped game offers them, and they are not a requirement in any goal (2026-11-27, `/triage`, S12-D1). |
| **Decided at `/product-review`** | The renderer is P1's one exception: its bar is to stand out among indie engines (Godot 4, Flax, Bevy, Stride), without competing with Unreal or Unity. Mesh LOD joins R7; particles stay out until Phase 2 is mapped (2026-10-31). The first public YouTube showcase moves from E2 to E3, and ambient occlusion joins E3 (2026-12-18). |

## World and terrain

**For:** players live in it; developers generate and shape it. **Goals:** E5, E6, E7.

| | |
|---|---|
| **Showcase (E5)** | Editable voxel terrain: **dig and place**, smooth or blocky per world, with the **voxel size set per world in the editor** (1 m by default, from 25 cm to 2 m). |
| **Showcase (E6)** | An unbounded, generated world with biomes and ores, streaming around the viewer about 1 km out, with terrain detail dropping off with distance. |
| **Showcase (E7)** | Static water (lakes and oceans), and **trees and rocks** placed across the biomes. |
| **Demo** | All of the above; players dig and place terrain, and gather ores, wood and stone. |
| **Later** | Static heightmap terrain with grid building, for general-purpose users (W3). |
| **Not in the demo** | Caves and overhangs · grass and bushes · generated structures · flowing water. |

## Physics

**For:** players move and things fall. **Goals:** E9.

| | |
|---|---|
| **Showcase (E9)** | A first-person character walking, jumping and falling on voxel terrain, among rigid bodies. |
| **Demo** | The character, plus rigid bodies: dropped items, crates and debris that tumble and stack. The server is authoritative. |
| **Not in the demo** | Structural collapse · vehicles. |

## Networking

**For:** players play together; developers write multiplayer games without extra work.
**Goals:** E10, then 16 to 32 players in G3.

| | |
|---|---|
| **Showcase (E10)** | 2 to 8 clients on a Windows dedicated server, moving with prediction. |
| **Demo** | 16 to 32 players · the demo ships the dedicated server program, which players run themselves · clients **connect by address** · server authority is the only anti-cheat. |
| **Not in the demo** | A server browser · LAN discovery · official servers · cheat detection beyond server authority. |

## Authoring and scripting

**For:** developers writing gameplay. **Goals:** E11.

| | |
|---|---|
| **Showcase (E11)** | A game rule written as a user script and hot-reloaded. |
| **Demo** | Gameplay in **C++ through the SDK, with hot reload**, in two tiers: data-oriented **Systems** for bulk work and per-entity **Scripts** for one-off behaviour. This is [[ADR-010 - User authoring model (Systems & Scripts)]]'s draft, still Proposed, so accepting it is owed before E11. |
| **Later** | A second, easier language (C# or Lua), **decided after the demo** from what the channel's viewers ask for. |

## Game UI

**For:** players see HUDs, menus and inventories; developers build them. **Goals:** E12.

| | |
|---|---|
| **Showcase (E12)** | A HUD, menus and an inventory, built in code and in the visual designer. |
| **Demo** | **Both** a code API through the SDK **and** a visual UI designer in the editor. Game UI is not ImGui ([[Roadmap]] § *Guardrails*). |

## Persistence

**For:** players keep their progress. **Goals:** E13.

| | |
|---|---|
| **Showcase (E13)** | The server autosaves and reloads everything. |
| **Demo** | **Everything survives a restart**: terrain edits, buildings, machines and player inventories, autosaved every few minutes and on shutdown. Saves live on the server only. |

## Audio

**For:** players hear the world. **Goals:** alongside E9.

| | |
|---|---|
| **Demo** | 3D sound effects positioned in the world · music · a really basic environment (simple reverb). |
| **Not in the demo** | Proximity voice chat · sound occlusion. |

## Content pipeline

**For:** developers bring art in and ship it out. **Goals:** E1 for export; E2 for import, on its critical path (2026-10-31). **Brief:** [[Content Pipeline - Brief]].

| | |
|---|---|
| **E2** | Import **glTF, FBX and OBJ** through assimp, as one merged mesh or as a model that keeps the file's hierarchy · textures · an asset browser that creates, places and deletes, with no re-import: a source is created again as a new copy (2026-10-31, `/brief`; browser and re-import 2026-11-21, S11-D3). |
| **Demo** | Import · textures · export to content packs (M6) · a packaged demo build. |
| **Not in the demo** | Other formats as supported inputs, even where assimp can read them (FBX and OBJ joined on 2026-10-31, `/brief`). |
| **Later** | Skeletons and animation, with C1 for G3 · morph targets · cameras and lights stored in the source file (2026-10-31, `/brief`). |

## Cinematics

**For:** whoever records the showcases; later, developers making cut-scenes. **Goals:** E2.
Decided 2026-11-27 by `/triage` (S11-D2), Miguel as product owner. **Brief:** [[Cinematics - Brief]].

| | |
|---|---|
| **E2** | A camera path with smooth curves, linear segments and hard cuts. Each key controls position, rotation, vertical FOV, exposure (EV100) and an optional look-at target. A scene can hold several paths, and one of them is marked active for the runtime. In the editor, a timeline panel scrubs the path live into the game view, captures a key from the scene camera, has a Loop toggle, and previews in the game view without dirtying the scene. The scene view's own camera does not move, and the scene view draws each path as a line through its keys. The runtime starts paused on key 0; `Space` plays and pauses, and `R` resets to key 0. |
| **Later** | Cut-scenes in games, built on the same camera path. A cut-scene is always a real-time render. |
| **Not in the demo** | The engine records no video and writes no frames, at a fixed frame rate or otherwise. Miguel records each showcase with OBS while the runtime plays in real time. |
| **Open** | How scripts start and stop a cut-scene camera path, and how playback hands over in the editor's Play mode (T6). Both stay open for E11. E2's runtime start (`Space` and `R` from a paused key 0) and the key storage (child entities under a separate `CameraPath` entity) were settled on 2026-12-17 in [[Cinematics - Brief]] and [[Cinematics - Design]]. |

## First release

**For:** developers making their own games. Decided 2026-10-31 at `/product-review`.

| | |
|---|---|
| **What it is** | A finished engine product that developers can make games with: the editor, the SDK, packaging and docs. It does not wait for TechAttack. |
| **When** | When its list of contents is met, not at a fixed place on the [[Roadmap]]. |
| **Scope** | P1 decides it: what TechAttack needs, plus the renderer's exception ([[Principles]]). |
| **Open** | The list itself. A `/product-review` or `/brief` writes it when T5 packaging is about to be planned, once each system's brief exists. |

## Phase 2 systems, mapped later

Automation simulation (thousands of machines, G2), creature AI and animation (G3) and combat
(G3) get their sections when Phase 2 nears.

## Decided at the open-questions round

| Question | Answer | Date |
|---|---|---|
| Where GI and volumetric fog go | Each gets its own showcase month | 2026-10-23 |
| How the first big goal splits | Editor and export first (E1), then the first renderer (E2) | 2026-10-23 |
| How the UI and saving goal splits | Game UI one month (E12), saving another (E13) | 2026-10-23 |
| Voxel size | 1 m by default; the editor allows 25 cm to 2 m | 2026-10-23 |
| Terrain edits | Players dig and place | 2026-10-23 |
| Vegetation | Trees and rocks are in the demo; grass and bushes are not | 2026-10-23 |
