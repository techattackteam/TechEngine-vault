# Renderer: Brief

**Map:** [[Capability Map]] § *Renderer*
**Goals:** E2 and E2b (R1), with T4 import on E2's critical path and T3 viewport tools alongside; then E3, E4, E7 and E8.
Surface shaders in code come alongside E11, with scripting.
**Status:** agreed (2026-10-30), amended 2026-12-18 (`/product-review`)
**Feeds:** R1's two renderer ADRs, the frame and device seam (with lights and culling) and
materials and shading models, and the renderer's design note.

## Who uses it

- **Players:** see the world: materials, the sky and sun, local lights, and later shadows, ambient
  occlusion, fog, water and bounced light.
- **Developers:** before the demo, only Miguel. They import models, edit materials and place
  lights in the editor, and later write surface shaders in code. Viewers watch the videos;
  nobody else gets a build before T5 packaging.

## Scenarios

1. Miguel imports Sponza and Bistro as glTF in the editor, and the scene view draws them exactly
   as the runtime will.
2. He selects a material, changes its roughness and base color in the inspector, and the scene
   view shows the change at once.
3. He places hundreds of local lights across Bistro at night, beside the sun and the sky image,
   and it holds 60 fps at 1080p on the target PC. A stress scene shows a field of
   hundreds of thousands of small cubes and spheres under the sun, and it holds 60 fps too.
4. He exports and starts the runtime: the same image, with correct brightness and smooth edges.
5. Alongside E11, he writes a surface shader in code for a scrolling conveyor belt, and a Script
   sets the belt's speed. The engine lights it like everything else, and it still works after E3
   added shadows, ambient occlusion and E8 bounced light.

## Requirements

| | Requirement | Why |
|---|---|---|
| **Must, E2** | Imported glTF reference models (Sponza, Bistro), seen through a camera in the runtime and in the editor's scene view, and the two look identical. | Scenarios 1 and 4 |
| **Must, E2** | Each mesh slot has a material on the engine's standard material: textures and values, no shader code. Edits in the inspector show in the scene view at once, with no recompile or reload. | Scenario 2; `/triage` |
| **Must, E2** | Shading models: lit and unlit. | Reference models need both |
| **Must, goal not set** | glTF's common extras: clear coat, sheen and transmission. Postponed out of E2 on 2026-11-09 (§ *Decided*). | Whether Sponza and Bistro use them is not checked |
| **Must, E2** | Lighting: a sun and a sky image that lights and reflects. No shadows. Shiny surfaces reflect only the sky. | Scenario 3 |
| **Must, E2b** | Hundreds of local lights. | Scenario 3; E2 split on 2026-10-31 |
| **Must, E2** | A finished image: correct brightness for a bright sky and dark corners, and smooth edges. | Scenario 4; internal demo and later E3 showcase |
| **Must, E2** | Cut-out surfaces (leaves, fences, curtains) draw correctly. | Sponza |
| **Must, E2b** | Hundreds of thousands of objects on screen, many of them copies of one model. The demo shows a stress scene of small cubes and spheres. | Scenario 3 |
| **Must, E3** | Dynamic sun shadows, physically based sky, moving sun with day and night, and ambient occlusion. | E3 is the first public showcase (2026-12-18, `/product-review`) |
| **Must, alongside E11** | Developers write surface shaders in code, and the engine still lights them. A Script can set a material's values. A shader keeps working when the engine adds lighting features or the frame is replaced. | Scenario 5; `/triage` |
| **Should, E2** | Glass draws correctly. | Cut first if E2 runs long |
| **Should, E2b** | v1's test of a million cubes moving up and down on a grid runs at 60 fps; v1 reached 20 fps. It is also an end-to-end test of the ECS, the task graph and the renderer. | Miguel |
| **Later** | A node-graph material editor, after the demo. Developers add their own passes, or replace the whole frame through the engine's device seam. | `/triage` |
| **Won't, for now** | Shadows and ambient occlusion in E2 (both are E3's). Reflections of nearby objects in E2. | Keeps E2 to its goal |
| **Won't, for now** | Ray tracing · VR · HDR displays · low-end PCs and mobile, all until after the demo. Lighting written by developers. Replacing the device layer. | This brief; `/triage` |

## Numbers

| Budget | Value |
|---|---|
| Frame rate | Sponza and Bistro each hold 60 fps at 1080p on the target PC (a 6 to 8 GB GPU, a few years old). |
| Local lights | Hundreds on screen at once, inside that frame rate. |
| Objects | Hundreds of thousands on screen at once, inside that frame rate. A million moving cubes at 60 fps is the Should. |
| Material edits | Shown in the scene view at once, with no recompile or reload. |

Measured by `S15-T3`, at 1080p with MSAA 4×, in one `windows-profile` export with no vsync, on an RTX 3080 and a
Ryzen 7 3800X. The scene is Bistro: 2,908 meshes, 4.2 million triangles, one sun and no sky, from one camera on the
street. Each time is the mean over the whole run, 47 s and 34 s long:

| Hardware state | Frame rate | *Depth pre-pass* | *Window* | *Final* | Render thread, before present |
|---|---|---|---|---|---|
| Dec 30: GPU at 70% power (224 W), memory profile (XMP) on | 596 fps | 0.42 ms | 1.11 ms | 0.06 ms | 0.52 ms |
| Dec 31: GPU at full power (320 W), XMP off (2133 MT/s) | 613 fps | 0.39 ms | 1.06 ms | 0.07 ms | 0.61 ms |

Two settings changed between the runs, so compare a later run only with one in the same state.

In the runtime the forward pass's zone is *Window*; *View* is the editor's views. The RTX 3080 is faster than
the target PC, so this does not prove the budget there. Sponza was
not measured (Miguel, Dec 31).

## What developers will expect

Checked on 2026-10-30 against Epic's, Unity's and Godot's current docs, unless a line says
otherwise:

- **The editor draws with the game's renderer**, with editor-only view modes on top (Unreal's
  Lit, Unlit and Wireframe; Unity's draw modes). TechEngine meets it: identical. Its view modes
  are tools for developing the renderer, not a requirement (§ *Decided*, 2026-11-27).
- **Material instances**: one shader, many materials with their own values, changed without a
  recompile (Unreal, Unity, Godot). E2 meets it.
- **A node-graph material editor** is the main path in Unreal and Unity, and Godot has one too.
  TechEngine leaves it until after the demo and starts with shaders in code. Unity's current
  pipelines no longer offer a code version of surface shaders, so code first is a difference.
- **Mesh LOD and particles**: all three have them, and the [[Roadmap]] listed both under
  *Deliberately absent*; mesh LOD left it for R7 on 2026-10-31, and particles stay out until
  Phase 2 is mapped. From memory.
- **Ray tracing** in Unreal and Unity's HDRP: out on purpose until after the demo. From memory.

## Depends on and constrains

- **Leans on:** OpenGL 4.6 with bindless textures behind a thin device seam ([[ADR-005 - v2 tech stack & toolchain]], raised by [[ADR-028 - Render device seam and frame packets]] §2);
  only the render thread issues GL ([[ADR-018 - Main and simulation threads, render-owned GL]]);
  glTF import through assimp ([[Capability Map]] § *Content pipeline*).
- **Leans on:** T4's import, which is on E2's critical path ([[Roadmap]], 2026-10-31).
- **Constrains the ADR:** for hundreds of lights, Miguel's starting point is the technique v1
  used, clustered forward rendering ([[Paper#Clustered Deferred and Forward Shading]]). For
  hundreds of thousands of objects, it is v1's multi-draw indirect instanced rendering, which
  keeps draw calls to a minimum. The moving cubes also test how a million changing transforms
  reach the render thread each frame, not only how they are drawn. The
  surface contract must hold for every renderer, so the frame can be replaced later without
  breaking developers' shaders.
- **Constrains the [[Editor - Brief]]:** E2 replaces E1's placeholder scene view.

## Open questions

None. The three owed to `/product-review` were settled on 2026-10-31, and the E3 showcase and
ambient occlusion questions were settled on 2026-12-18 (§ *Decided*).

## Decided

| Question | Answer | Date |
|---|---|---|
| What a mesh slot gets | A material on the engine's standard material, with no shader code. | 2026-10-30, `/triage` |
| How deep developers go | Shading models from the engine's set; custom passes and replacing the frame Later; lighting written by developers and replacing the device layer Won't. | 2026-10-30, `/triage` |
| What lights E2 | A sun, a sky image and local lights. | 2026-10-30 |
| Editor scene view and runtime | Identical. Miguel asked how Unreal and Unity do it: both draw the editor view with the game's renderer. | 2026-10-30 |
| E2's models | Reference models only. | 2026-10-30 |
| Editing materials in E2 | Yes, live: inspector edits show in the scene view at once. | 2026-10-30 |
| Local lights on screen | Hundreds, "using the same technique v1 used, forward rendering plus (clustered forward)". The technique goes to the ADR as Miguel's starting point. | 2026-10-30 |
| Shadows | None in E2; shadows stay in E3. | 2026-10-30 |
| Debug view modes | Tools for developing the renderer, mainly clustered forward shading, and not a requirement. The light-count heat map is one of them. No runtime or shipped game offers them. Miguel: "The renderer debug tools are just for the renderer." This replaces the 2026-10-30 answer, a Should in E2, and its scenario. | 2026-11-27, S12-D1 `/triage` |
| A finished image | Correct brightness and smooth edges are both a Must in E2. | 2026-10-30 |
| Scene size | Sponza and Bistro at 60 fps, 1080p, on the target PC. | 2026-10-30 |
| See-through surfaces | Cut-outs Must, glass Should. | 2026-10-30 |
| Surface shaders | In code, alongside E11, with scripting, and not inside E11's showcase; a Script can set a material's values. Changed the same day from "before Phase 2". E2 ships the standard material only; a node-graph editor comes after the demo. | 2026-10-30 |
| E2's shading models | Lit, unlit, plus glTF's common extras: clear coat, sheen and transmission. | 2026-10-30 |
| Out until after the demo | Ray tracing, VR, HDR displays, low-end and mobile. | 2026-10-30 |
| Reflections in E2 | The sky only. | 2026-10-30 |
| Developers before the demo | Only Miguel. | 2026-10-30 |
| Objects on screen | Hundreds of thousands. Instanced rendering with multi-draw indirect, as v1 did, is a must from the beginning; the technique goes to the ADR as Miguel's starting point. | 2026-10-30 |
| The million cubes | "In the v1 I did a million cubes going up and down on a grid that did 20 fps. It would be nice to try and have this test at 60 fps." Recorded as a Should. Miguel added: "this would be a good end to end test of the new task graph with the ECS implementation and renderer" ([[Backlog]] → cross-cutting). | 2026-10-30 |
| How E2b's demo shows the count | Two stress scenes. A field of small cubes and spheres, lit only by the sun, shows the object count. Bistro or Sponza with hundreds of lights tests the lights and the engine as a whole. The field had been a room with hundreds of lights, like v1's showcase; they went on 2026-12-30, because they would hide what the object culling saves. This replaces the 2026-10-30 answer, copies of the reference models, because their meshes are too heavy to copy that often before mesh LOD ([[Renderer - Design]] § *The stress scenes*). | 2026-12-29, S15-D1; the field on 2026-12-30 |
| The renderer's bar | P1's one exception: stand out among indie engines (Godot 4, Flax, Bevy, Stride), without competing with Unreal or Unity. Mesh LOD joins R7; particles stay out until Phase 2 is mapped. | 2026-10-31, `/product-review` |
| E2's scene | Reference scenes are allowed until E5; from E5 on, every showcase is shaped like TechAttack ([[Reference Game]]). | 2026-10-31, `/product-review` |
| The three extras leave E2 | Clear coat, sheen and transmission are postponed: "I feel for now we can post pone that part." E2 ships lit and unlit. This replaces the 2026-10-30 row *E2's shading models*. Transmission also needs the scene behind the surface, which E2's frame does not draw. No goal is set for them yet; [[ADR-029 - Materials, surfaces and lobes]] §3 says how a layer is added later. | 2026-11-09, S10-D7 |
| E2's size | Split in two. E2 shows the models, materials, sun, sky and finished image; E2b shows hundreds of local lights and the stress scene. T4 is on E2's critical path. | 2026-10-31, `/product-review` |
| First public showcase and ambient occlusion | The first public YouTube showcase moves from E2 to E3 (E2 and E2b end in internal demos), and ambient occlusion joins E3 alongside shadows, atmospheric sky and the moving sun. | 2026-12-18, `/product-review` |
