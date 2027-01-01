# Renderer: Design

> Living design doc. The decisions that are hard to reverse are in
> [[ADR-028 - Render device seam and frame packets]] (Accepted 2026-11-06) and
> [[ADR-029 - Materials, surfaces and lobes]] (Accepted 2026-11-10). This note holds the *how*,
> and it is R1's hub: plan and ground renderer work from here.

**Module:** `client` (the device, the passes, the render thread) · `apps/clientapp` and `app`
(the extraction hook) · `core` (mesh and material types)
**Kind:** system
**Status:** designed on 2026-11-06 (S10-D4) against engine `a67c4d4`; materials designed on
2026-11-10 (S10-D7) against `ac594e4`. The device is built (S11-T3, #207), and so are the frame
packets (S11-T4, #210), the ordered uploads (S11-T6, #213), the geometry buffers (S11-T7,
#217), the material buffer with bindless textures (S11-T8, #219), the forward pass that draws
the first frame (S11-T9, #220, `engine/client/src/render/FrameRenderer.cpp`) and the editor's
views (S11-T10, #221).
**ADRs:** [[ADR-028 - Render device seam and frame packets]] ·
[[ADR-029 - Materials, surfaces and lobes]] ·
[[ADR-015 - Threading (sim on main, render thread owns GL)]] §2 ·
[[ADR-018 - Main and simulation threads, render-owned GL]] §2 ·
[[ADR-019 - Fixed simulation ticks, render interpolation and shared clock]] §3 ·
[[ADR-024 - Resources (64-bit ids, value handles, async loads)]] §6 ·
[[ADR-027 - Editor threads, edit commands and play sessions]] §1
**Lighting:** [[Lighting - Design]] holds the lit model, the light units, the HDR image and the
sky (S12-D6, Dec 8).
**Product:** [[Renderer - Brief]] · **Research:** [[Renderer - Research Brief]],
[[Renderer - Seam Paper Report]], [[Renderer - Materials Paper Report]] ·
**Backlog:** [[Backlog]]

## Purpose

The renderer draws the `Scene` through a camera, the same way in the editor's scene view and
in the runtime. The `Scene` belongs to the simulation thread and GL to the render thread, so
the renderer is two halves: a hook that reads the `Scene` into a frame packet, and a frame on
the render thread that draws packets through a small device.

## Decided

| What | Call | Ref |
|---|---|---|
| A small device, shaped for GL | Typed handles, pipeline objects bound whole, explicit render passes. Passes never call GL. It executes immediately; there is no recorded command stream. | ADR-028 §1 |
| The scene view is a render target | The editor draws the same frame into a texture that ImGui shows. | ADR-028 §1; ADR-027 §1 |
| OpenGL 4.6 | The floor rises from 4.5. | ADR-028 §2 |
| Bindless textures are required | `ARB_bindless_texture`, with no fallback. Texture handles live in a material buffer that each drawn instance indexes through its draw record (row *How a draw finds its data*). | ADR-028 §2, amended 2026-11-20 |
| The frame packet | Read from the `Scene` after ticks and after applied edits; pooled and moved by ownership, never copied. ADR-019 §3's delivery and interpolation stand. | ADR-028 §3 |
| The extraction hook | `App::publishFrame(scene, simulation)` runs after a tick batch, after each applied batch of edits, and once after the startup load. `ClientApp` fills the packet through `FrameExtraction::extractFramePacket` in `client`. | Miguel, 2026-11-16 (S11-T4); § *The frame packet* |
| A packet at the same tick | Each packet carries a rising sequence. On the current timeline and tick, a newer sequence replaces the current packet and keeps the previous one; an older or equal one is dropped. | Miguel, 2026-11-16 (S11-T4); § *Packet delivery* |
| Matching instances across two packets | By `Entity`, generation included. An instance that appears draws at its current world, and one that vanishes is not drawn. From E2 render interpolates instance worlds and the camera on the CPU every frame; E2b moves the instances to the GPU (row *Interpolating instances*). | Miguel, 2026-11-16 (S11-T4); § *Packet delivery* |
| The packet pool | Four packets, moved by `unique_ptr` and never destroyed. The render thread owns the pool. An empty pool is misuse and fires a check. | Miguel, 2026-11-16 (S11-T4); § *Packet delivery* |
| Handing a packet to the history | The mailbox runs the history's acquire while it holds its own lock, so render never holds a third packet. | Miguel, 2026-11-16 (S11-T4); § *Packet delivery* |
| Views | A frame draws one packet into one or more views, each with a target and a camera. The runtime has the window; the editor has its scene view and game view. A hidden view is not drawn. The light masks and the visible instances depend on the camera, so each view builds its own. | ADR-028 §3 |
| The scene view's camera | It comes from main on ADR-019 §4's latest-value path, not from the packet, so it moves with no packet and no tick. The game view uses the scene's main active camera from the packet. | ADR-028 §3; [[Editor - Design]] § *The layout* |
| The camera component | `Camera` in `core`, registered in both apps like `MeshRenderer`. Perspective only in E2: a vertical field of view, near and far planes, ADR-029 §6's fixed exposure and a `main` flag. Its view comes from the entity's world transform. Projection and drawing read `getClipPlanes()`, which keeps the near plane at 1 cm or more and the far plane at least 1% beyond it, whatever the fields hold. Orthographic is added when something needs it. | Miguel, 2026-11-14 (S10-D6); the clip planes, 2026-12-23 (S14-T8), [[Serialization - Design]] § *Field ranges* |
| The main active camera | A scene has at most one `Camera` with `main` set, and the game view and the runtime draw through it. With none, the view clears to a colour and the app warns once. | Miguel, 2026-11-14 (S10-D6); one at a time, Miguel, 2026-11-16 |
| How one main camera is kept | A `core` function sets a camera as main and clears `main` on every other `Camera`. Every caller goes through it: the editor's commands now, scripts from E11, so the runtime holds the rule too. A `Camera` added to a scene that already has a main camera is added with `main` off; the first camera in a scene is still main by default. Ticking `main` on several selected cameras at once is refused with a warning. Each camera it clears is part of the same edit, so one undo restores them all. | Miguel, 2026-11-16 |
| A scene with two main cameras | An old file, a hand edit or a merge can still bring two. Loading warns once, and the first in hierarchy order wins. The file stays as it is until the user fixes it and saves. | Miguel, 2026-11-16 |
| How the scene view's camera is driven | The scene view panel reads ImGui's mouse and keys on main. A right drag rotates the camera in place, a middle drag pans it, the wheel zooms, and F flies it to the selected entity from any panel. Pan and zoom follow the distance to the selection; Shift speeds every movement up and Ctrl slows it down. There is no WASD. The `InputBuffer` stays detached while Stopped. Orbit stays T3's. | Miguel, 2026-11-14 (S10-D6); the controls, Miguel, 2026-11-20 and 21 (S11-T11); [[Editor - Design]] § *Decided* |
| How main declares the views | A latest-value slot on `Client`. Each ImGui frame, main writes one record per view: its id, its size, whether it is visible, and its camera, either the packet's main camera or a pose main sends. Render reads the slot each frame and creates, resizes or skips each view's target. A client with no record draws one view, the window, through the main camera, so the runtime writes nothing. | Miguel, 2026-11-20 (S11-T10); ADR-028 §3 |
| How ImGui names a view's texture | Main passes a fixed token per view to `ImGui::Image`. On the render thread, the ImGui hook swaps each token for the view's current GL texture name in the draw-data snapshot, just before it draws. GL names never leave render, and a draw replayed after a resize still finds the live texture. | Miguel, 2026-11-20 (S11-T10) |
| The scene view's own pose | Main sends the fly camera's pose through the view slot, so the scene view draws in a scene with no camera. The camera starts at the old fixed pose. | Miguel, 2026-11-20 (S11-T10); built by S11-T11 |
| The device's surface | One handle type per kind, each an index and a generation. The vertex layout lives inside the pipeline. An empty target is the window. A bad description returns an error code; misuse fires a check. | Miguel, 2026-11-15 (S11-T3); § *The device* |
| The renderer is not a scheduled System | It is the extraction hook plus the render-thread frame. | ADR-028 §3, against ADR-006 §5 |
| Uploads cross in order | Mesh, texture and material uploads are never dropped. One GPU copy per resource handle. | ADR-028 §4 |
| Render's fence | Simulation defers a free until render reports the upload done. A reload keeps its handle and sends a new upload. | ADR-028 §4; ADR-024 §6 |
| The GPU copy's lifetime | Render drops a copy on a release request, once no packet in its history names the handle and the GPU has finished the frames that drew it. | ADR-028 §4 |
| How uploads leave the cache | The cache records an upload when an entry of a marked type turns Ready and a release when one is freed, in one ordered list. `ClientApp` sends that list at each publish point, before the packet. | Miguel, 2026-11-17 (S11-T6); § *Uploads and the fence* |
| Render finds resources by handle only | An upload's dependencies travel as the slots its loader named. The upload also carries the entry's `ResourceId`, as a label for render's log lines only; render never looks anything up by an id. | Miguel, 2026-11-17 (S11-T6); § *Uploads: order, reads and shutdown* |
| A replaced payload waits for its upload | A reload's old payload is destroyed only once render reports that payload's upload done. | ADR-024 §6; Miguel, 2026-11-17 (S11-T6) |
| Deferred frees retry at each publish point | Render's finished uploads, each a slot and a token, unpin their payloads, and the cache drains frees, before the outbox is sent. | Miguel, 2026-11-17 (S11-T6); § *Uploads and the fence* |
| Dropping a copy is its own card | S11-T6 builds the queue, the pins and the done reports, and leaves each type's handler empty for S11-T7 and S11-T8. Render keeps every copy until shutdown, and S11-T16 adds the drop. | Miguel, 2026-11-17 |
| How render drops a copy | A released copy is retired once neither packet in render's history names it and no reachable copy names it as a dependency; a reload's old copy is retired at once. A retired copy is stamped with the last frame that could have drawn it, and dropped once the device's frame fence shows the GPU finished that frame. | Miguel, 2026-11-24 (S11-T16); § *Uploads: dropping a copy* |
| E2's frame | The sky, one forward lit pass with CPU-written multi-draws, then the final image. Every lit pixel loops over every local light. The depth pre-pass and v1's light clusters were planned here and never built. The pre-pass moved to E2b on Dec 29, and tiles and depth bins replaced the clusters. | ADR-028 §5, amended 2026-12-29 |
| E2b's light structure | Tiles and depth bins, not v1's 3D clusters. Each 32 × 32 pixel tile holds one bit per local light, and so does each of 256 logarithmic depth bins. A pixel shades the lights set in both its tile and its bin. There is no light cap, so no light is dropped. | Miguel, Dec 29 (S15-D1); § *Many lights: tiles and depth bins* |
| Raster techniques only | Lighting and culling use rasterization and compute. Techniques that need ray tracing, or that need temporal accumulation to hide noise, are turned down. A move to Vulkan would reopen this. | Miguel, Dec 29 (S15-D1) |
| Which tiles and bins are filled | All of them. No depth is read, so cut-outs, blended surfaces and MSAA need no special case. | S15-D1, Dec 29 |
| A spot light's test | The tightest sphere around its cone, against both the tiles and the bins. | S15-D1, Dec 29; § *Many lights: tiles and depth bins* |
| The light views | Three scene view modes that colour each pixel by a light count: its tile's, its depth bin's, and the lights it really shades, which are the ones in both. | Miguel's ask, Dec 29 (S15-D1); § *Many lights: the light views* |
| The depth pre-pass | In E2b. Before the forward pass, the opaque draws write depth alone, so an opaque pixel is lit only for its nearest surface. Cut-outs and blended draws skip it (ADR-029 §4). | Miguel, Dec 29 (S15-D1), over S15-D1's proposal to leave it to E3; ADR-028 §5, amended 2026-12-29; § *The depth pre-pass* |
| Instance culling | On the GPU, per view, by the frustum. Draws are grouped once per packet instead of once per frame, and a compute pass writes each view's visible instances. The scene view can cull with the game camera instead of its own, to show from outside what the game view drops. | Miguel, Dec 29 (S15-D1); ADR-028 §5, amended 2026-12-29; § *Many objects: grouping and culling*, § *Many objects: seeing the culling* |
| Interpolating instances | On the GPU, in compute, once per frame. The rotation is slerped, and the position and what is left of the matrix are lerped. It fixes today's column lerp, which shrinks whatever turns. | Miguel, Dec 29 (S15-D1), with no separate CPU fix before it; § *Many objects: interpolation* |
| The stress scenes | Two: a field of small cubes and spheres, lit only by the sun, for the object count, and Bistro or Sponza with hundreds of lights for the lights and the engine as a whole. Each is measured before and after its own change: Bistro around the light tiles, then the field around the grouping and culling. | Miguel, Dec 29 (S15-D1), Dec 30 for the field without lights and the "before", and Dec 31 for the lights first; § *The stress scenes*, § *The stress scenes: measuring* |
| Compute from E2 | The device dispatches compute and binds storage buffers. A pass that writes in compute issues GL's coarse memory barrier through the device; per-resource barriers stay out. | ADR-028 §5 §6 |
| Shared geometry buffers | Static meshes share one set: a position buffer, an attribute buffer and a 32-bit index buffer. A new vertex layout gets its own set. A mesh never moves once placed. | ADR-028 §5; § *Geometry buffers* |
| Geometry blocks and their fit | A block holds 1M vertices and 4M indices. A mesh that cannot fit an empty block gets a block sized exactly to it. Free ranges are taken best-fit, the lowest offset on a tie, and a freed range merges with each free range it touches. | Miguel, 2026-11-19 (S11-T7); § *Geometry buffers: placing a mesh* |
| Who owns the mesh | This note owns the GPU streams and attributes; `Content Pipeline - Design` (S10-D9) owns the file. | ADR-028 §5 |
| The vertex attributes | A normal (`float3`), a tangent (`float4`, `w` the bitangent's sign) and UV0 (`float2`), unpacked until measured. A stream a mesh lacks is filled with defaults at upload. Indices are 32-bit only. | S10-D10, 2026-11-09; ADR-028 §5; [[Content Pipeline - Design]] § *The mesh file* |
| A slot with no material entry | It draws with the mesh's default material. | S10-D10, 2026-11-09; [[Content Pipeline - Design]] § *Materials per slot* |
| One GPU backend | GL is the only one. Vulkan or D3D12 later replaces the GL device, not the passes. | ADR-028 §6, amended 2026-12-07 |
| A null device | The device is an interface with two implementations: the GL device and a null device that needs no GL context and draws nothing. It lets a client start where no GPU or display is reachable, such as Windows CI, TSan and the lane. Unreal's NullRHI sits at the same seam. | Miguel, 2026-12-07 (S12-D4); ADR-028 §6, amended 2026-12-07; § *The null device* |
| The device owns the context | Making the context current, loading GL, checking the floor, setting vsync, presenting and releasing the context move from the render thread into the GL device. The render thread then never touches GL or the window's context, as a Vulkan device owns its swapchain. | Miguel, 2026-12-07 (S12-D4) |
| Who chooses the null device | The app, through its constructor, down to `Client::start`, the way `EditorApp` takes its engine root. Tests pass null and both exes pass GL. There is no command-line switch until something needs one. The choice is `RenderBackend` (`Gl` or `Null`), and `RenderThread::start` creates that device for each session. A null client opens its window on GLFW 3.4's null platform with no client API. It runs neither of ImGui's backends: the editor's ImGui bridge answers ImGui's texture requests without GL and still swaps view tokens, and the editor feeds ImGui the display size and frame time that the GLFW backend would. | Miguel, 2026-12-07 (S12-D4); the ImGui backends, S13-T6 (#286), Dec 18; § *The null device* |
| What the null device does | It keeps its own slot tables, so handles, generations and the live-object count behave as in GL, and it fires the same misuse checks, from the one `RenderObjects` that the GL device also owns. Every program builds, because it cannot read GLSL. Its frames run at a fixed 60 a second, whatever vsync says. | Miguel, 2026-12-07 (S12-D4); § *The null device* |
| A material is a surface and values | A surface is shader code that only fills inputs. A material is an asset in `core` that names one surface and stores its values. The standard material is the engine's own surface, and the only one in E2. | ADR-029 §1 |
| Surface, lobe, light loop | The engine owns the light loop and calls lobes. Its diffuse and specular are lobes from E2. Developers cannot add a lobe until a `/triage` opens the seam. | ADR-029 §2 |
| One lit model | Layers are always in the program and switched by values. A shading model value selects lit or unlit. | ADR-029 §3 |
| Postponed out of E2 | Clear coat, sheen and transmission. | Miguel, 2026-11-09; ADR-029 §3 |
| Draw buckets | Alpha mode (opaque, cut-out, blended) and double-sided are material state, and each combination has its own multi-draw. Cut-outs skip the depth pre-pass. | ADR-029 §4 |
| Shaders are GLSL source | The engine assembles one program per surface and lobe set from its own sources and the surface. No offline compiler, no SPIR-V. | ADR-029 §5 |
| Where the engine's shaders live | Engine assets in the repository's `engine/assets/client/`, read in place by the editor. A shader is a pair of stage sources, `<Name>.vert.glsl` and `<Name>.frag.glsl`, or one `<Name>.comp.glsl` (S15-T20), beside one runtime-form `<Name>.teshader`. A `.glsl` with no stage in its name is only ever an include. After the index is built, the editor creates the asset of each engine pair that has none, with no click, as Unreal and Unity prepare their own shaders at launch; a lone vertex or fragment stage is logged and skipped. It also re-imports each engine shader whose sources changed (#267), as *Reload shaders* does in a running editor. The forward pass is `engine/assets/client/shaders/forward/Forward`. The shaders sit in subfolders by what they draw: `forward`, `surface`, `lighting`, `sky`, `image`, `editor` and `common`. An include in the same folder names the file alone, and any other names its path from `assets/client/`, as `shaders/lighting/Lobes.glsl`. Each `.terenderer` field names its shader by its path under `shaders/`, as `sky/SkyCube`. | Miguel, 2026-11-30 (S12-D2); the pairs and the startup import, Miguel, 2026-12-01 (S12-T1); the subfolders, Miguel, Dec 17 (S13-T17); [[Project - Design]] § *Engine assets*, [[Resources - Design]] § *Engine assets in the index* |
| The shader asset | A `.teshader` is `SHADER_KIND` version 2: the id, the import block (its source is the vertex stage's), then one record per stage in stage order, each with the stage, its source path, the include paths it read and its flattened text. Read refuses no stage, an unknown or repeated stage, and stages out of order; a compute shader is the same asset with one stage (S15-D2, § *Compute shaders as assets*); version 1, which held one source and no stage, is refused. It has no dependencies. Only client sources are imported. A create takes the first free name; a re-import reads each stage from its own source, rewrites the asset in place and keeps its id, which is the one exception to [[Content Pipeline - Design]]'s "No re-import". | Miguel, 2026-12-01 (S12-T14); one asset for both stages, Miguel, 2026-12-01 (S12-T1), replacing "it stores no stage" |
| Shader includes | GLSL stays, over HLSL and Slang, because Vulkan also takes GLSL through glslang. The importer resolves `#include "x"` itself: beside the including file first, then from the client folder of the same root (`assets/client/`), as C's quoted includes search, so a shader reaches a helper in any folder without `..`. It stores the flattened text with LF line endings, as Unity and Unreal resolve includes at compile time. Each file is pasted once, at its first `#include`, so a later one, or one that closes a cycle, is dropped. An included file has no runtime identity. | Miguel, 2026-12-01 (S12-T14); ADR-029 §5 |
| How a stage's source becomes a program | The source files hold no `#version`. Render puts a fixed preamble in front of each stage: the version, the bindless extension, and the variant's define (`TE_ALPHA_CUTOUT` or `TE_ALPHA_BLENDED`), so one fragment stage gives the three forward programs. Shared declarations reach both stages through an include (`ForwardCommon.glsl`). Assembling a surface, lobes and a light loop (ADR-029 §5) waits for the lit pass, the first card with a light loop. | Miguel, 2026-12-01 (S12-T1 `/card-start`) |
| When render builds the forward programs | On upload, not at startup. Every shader upload, and every settings upload that names other shaders than the copy it replaces (S14-T12), raises a shader generation in `GpuCopies`, and `FrameRenderer::prepare` rebuilds the programs and pipelines once the settings and their shader copy have both arrived, in either order. Until then, and after a first build that fails, the pass only clears, so an editor with no settings draws nothing. A rebuild that fails keeps the previous programs (S12-T2). | Miguel, 2026-12-01 (S12-T1 `/card-start`) |
| The renderer's settings asset | An asset that names the engine shaders by id, named in `project.toml`'s `[settings]` under `renderer`. The engine ships its own, `engine/assets/client/Renderer.terenderer`, which a project names unless it commits one of its own. At startup, after it creates the missing engine shaders, the editor rewrites the engine's settings asset so each shader field names the engine shader of the same name, keeping the file's id across a format version, so a new engine shader needs no hand-edited id. Unity's Graphics settings fill in its built-in shaders the same way. Render receives it through the upload path, as it receives a material: the settings and the shaders are uploaded types, and the settings' dependency slots name the shaders. `ClientApp` loads it in both apps' startup loads and holds its handle. | Miguel, 2026-11-30 (S12-D2); how render receives it, Miguel, 2026-12-01 (S12-T15); the engine's own and the startup rewrite, Miguel, 2026-12-03 (S12-T6 `/card-start`); [[Project - Design]] § *Settings in the manifest*; § *The renderer's settings asset as built* |
| A settings edit rebuilds no shader | An upload of the settings raises the shader generation only when one of its shader slots changed, and `FrameRenderer` reads the tonemap and the anti-aliasing outside that check. | Miguel, 2026-12-24 (S14-T12 `/card-start`), built by #308 |
| The dev project owns its settings file | `projects/dev/assets/client/Renderer.terenderer`, which `project.toml` names, because the engine's own file belongs to every project. The startup refresh also runs on a project's own `.terenderer` files, so a new engine shader reaches them. It leaves a broken file and a file of a newer version as they are. A format version bump resets the tonemap and the anti-aliasing to the defaults, in a project's file too. From version 9 a new engine shader does not bump the version, so only a new kind of setting does. | The file, Miguel, 2026-12-24; the refresh, accepted with #308; the reset, Miguel, Dec 29 (S15-D2), § *Compute shaders as assets* |
| Units | Photometric light values, and a fixed exposure on the camera until R2. Each light's conversion and falloff are [[Lighting - Design]] § *Decided: lights, the image and the sky*. | ADR-029 §6 |
| What the standard material samples | Base color, a packed occlusion, roughness and metallic map, a normal and emissive. Wrap and filter live on the texture asset. | ADR-029 §7 |
| Editing a material | Each edit is an undo step, and the file is written on Save. Built by S14-T12 (#308) on the asset edit path that S14-D1 designed. | Miguel, 2026-11-09; [[Editor - Design]] § *Asset editing as built* |
| The material file | A `.tematerial` is `MATERIAL_KIND` version 2: the id, the import block, the surface, the shading model, the alpha state, then each factor beside its texture, in glTF's terms, then `specular`. | S10-T23 (#203), 2026-11-13; version 2, #268, 2026-12-12; § *The material file* |
| The material buffer | One 96-byte `std430` record per material: the factors, the cutoff, the shading model and four bindless handles. Alpha mode and sidedness pick the bucket, so they stay out of the record. | S10-T23 (#203), 2026-11-13; § *The material buffer* |
| A slot with a null material | It draws the engine's default material, record 0: opaque, lit, single-sided, white, roughness 1, metallic 0 and no textures. A material whose load failed draws it too. | S10-T23 (#203), 2026-11-13; § *The material buffer* |
| The material buffer's size | It starts at 1024 records and doubles when full. A freed record is handed out again first, and a material reload keeps its record. | Miguel, 2026-11-20 (S11-T8, #219); § *The material buffer as built* |
| A texture that arrives after its material | The outbox is not sorted. Render rewrites the record of every material that names the texture when it arrives, which also covers a texture reload. | Miguel, 2026-11-20 (S11-T8, #219); § *The material buffer as built* |
| Which way V runs | Texture rows stay top first, and the geometry upload stores `1 - v` and keeps the tangent's `w`, so the shader samples UV0 as it is. | Miguel, 2026-11-20 (S11-T8, #219); the `w` corrected 2026-12-29 (S15-T1, #315); [[Content Pipeline - Design]] § *Texture rows and V* |
| How a draw finds its data | Each drawn instance has an 8-byte record: the index of its world and its material record. A command's `baseInstance` points at its first record, so the shader reads `gl_BaseInstance + gl_InstanceID`. Worlds upload once per instance, and no buffer is rebound between multi-draws. v1 did the same (`engine/client/src/renderer/Renderer.cpp:278` at `v1-reference`). | Miguel, 2026-11-20 (S11-T9); ADR-028 §2, amended 2026-11-20 |
| What one draw command holds | One mesh slot in one geometry block and one bucket, with one material, and its instances. The material stays in the key because a bindless handle must be the same for every instance of a command, or GL leaves the sample undefined. v1 grouped by mesh only and relied on NVIDIA tolerating it. | Miguel, 2026-11-20 (S11-T9); § *Materials* |
| A mirrored instance | A world with a negative determinant draws in its bucket's twin, a pipeline whose front face is clockwise. A double-sided bucket has a twin too: it culls nothing, but its front face decides `gl_FrontFacing`, which the surface reads to flip a back face's normal ([[Lighting - Design]] § *The surface as built*). E2 therefore has twelve pipelines: each of the three alpha modes as single-sided, mirrored, double-sided and both. | Miguel, 2026-11-20 (S11-T9); the double-sided twin, S13-T3 (#269), Dec 12 |
| Where linear becomes sRGB | In a final pass after an `Rgba16F` view image, with the exposure and a simple tonemap, so the forward, grid and shape stages write linear values and blending happens on them ([[Lighting - Design]] § *The image as built*). Until S13-T1 the forward stage encoded its own output. The window's framebuffer stays linear, so `platform` does not change. | Miguel, 2026-11-20 (S11-T9); the final pass, S12-D6, 2026-12-08; built by S13-T1, #267 |
| How blended materials draw | Last, after opaque and cut-outs, with the depth test on, depth writes off and no sorting. Batches run bucket first across every geometry block, so no block's opaque draws follow another block's blended ones. Overlapping blended surfaces blend in the wrong order until a sort lands ([[Backlog]] § *client*). | Miguel, 2026-11-20 (S11-T9) |
| The camera's axes and depth | As in v1: a camera looks down its local −Z, its view is the inverse of its world matrix, and its projection is `glm::perspective`, with GL's −1 to 1 depth range and `Less`. Reversed-Z waits for a float depth target. | Miguel, 2026-11-20 (S11-T9); v1's `Camera::updateViewMatrix` at `v1-reference` |
| Visualizers | A visualizer is a shape that represents a component in the scene view: a camera's frustum, the sphere a point light reaches, a spot light's cone and the sun's direction. They are not debug lines. Every camera and light shows its visualizer, and the selected ones are drawn brighter, as in v1. The game view and the runtime never draw them. A settings panel may make them customizable later. | Miguel, 2026-11-24 (S11-D4) |
| How visualizers reach render | The packet carries every light and every `Camera`, not only the main one. A view's record asks for visualizers, and only the scene view's record does. Render builds the shapes from the packet and draws them in one shape pass in `client`, from a buffer the CPU writes each frame (§ *Geometry buffers*). | Miguel, 2026-11-24 (S11-D4), as proposed |
| The editor grid | Its own grid pass in `client`, from the engine shader `Grid`, which the renderer settings name like the others. The vertex shader places a square on y = 0 under the camera, as wide as the far plane, from `gl_VertexID` with no vertex buffer. The fragment shader draws a grey line every metre and a brighter one every 10 metres, anti-aliased per pixel, and fades them to nothing toward the horizon. It is depth-tested without writing depth, moved toward the camera by one pixel's depth slope so a floor on y = 0 does not make it flicker, blended, and drawn after the forward pass. A view's record asks for it, and only the scene view's does. Unity's, Unreal's and Blender's scene grids are drawn the same way, in a shader rather than as lines. It needs no `/triage`, Miguel's call as a small editor feature. | Miguel, 2026-12-03 (S12-T6) |
| The light components | One component per type: a directional light for the sun, a point light and a spot light, in `core`, with values in ADR-029 §6's units. All three exist as data and visualizers before any of them lights the scene. | Miguel, 2026-11-24 (S11-D4), as proposed |
| View modes | Debug modes for developing the renderer. They are a renderer feature in `client`, set per view, not an editor feature. The light-count heat map is one of them, and became three modes at S15-D1 (row *The light views*). v1's heat map coloured each pixel by its tile's light count on a log scale up to 512 lights, mixed half over the lit colour (`templates/project/resources/client/assets/shaders/geometryFragment.glsl:326-478` at `v1-reference`). They are not product, so no runtime or shipped game offers them ([[Capability Map]] § *Renderer*). | Miguel, 2026-11-24 (S11-D4); the runtime half 2026-11-27 (S12-D1) |
| Reloading shaders | A manual *Reload shaders* command rebuilds the programs from their files. File watching stays deferred (ADR-024). It re-imports each shader whose sources changed, then `ResourceCache::reload` swaps them behind their handles, only while the editor is Stopped. | Miguel, 2026-11-24 (S11-D4), as proposed; the mechanism 2026-11-30 (S12-D2); built by S12-T2 (#254), § *Shader reload as built* |
| Every feature shows itself | Each renderer feature card's `done:` says how its work and its cost can be seen: a stats row, a GPU zone, a view mode, or "none, because" with the reason. A view mode or a new panel gets its own card; a row or a zone stays inside the feature's card. Unreal's Nanite and Lumen views and Godot's per-element cluster views are the precedent. | Miguel, 2026-11-27 (S12-D1) |
| The shared debug tooling | Built once, so each feature only adds to it: a renderer stats record that render fills each frame, shown in an editor panel; GPU zones per pass, which land with the lit pass ([[Lighting - Design]], ADR-013 §8 amended 2026-12-08); GL debug groups and object labels on passes and buffers, which Nsight shows in a capture; and the view mode switch (S12-T8). The stats panel and the debug groups are S13-T10 ([[2026-12 Sprint 13 - Lit Frame]]). | Miguel, 2026-11-27 (S12-D1) |
| How a view mode reaches the shader | A view's record names a `ViewMode`, which render writes into the frame uniforms as a number, and the forward fragment stage branches on it. The three forward programs stay three, and a new mode is one value and one branch, as v1's heat map was one `uniform bool` (`geometryFragment.glsl` at `v1-reference`). Wireframe is also pipeline state: a second set of the forward pipelines, twelve since S13-T3, with a Line fill mode, which the device applies on every bind. It draws only the edges, depth-tested, over the clear colour, as Unity's *Wireframe* does. The grid and the visualizers draw in every mode. Only the scene view picks a mode, in the *Debug* section of the editor's *Renderer* panel, which is also the home of the stats panel in the row above; the scene view's toolbar has none, and the renderer's settings asset holds none, because it ships to the runtime and applies to every view. A define per mode was turned down because it multiplies the programs by the modes and *Reload shaders* rebuilds them all. | Miguel, 2026-12-07 (S12-T8 `/card-start`) |
| Anti-aliasing is a setting | One value with five choices: Off, MSAA 2×, 4× and 8×, and TAA, designed in Sprint 15 (`S15-D3`) and built after it. MSAA and TAA never run together; Unity does not allow combining them either. The value lives in `.terenderer`, so an export ships it. The default is MSAA 4× until TAA exists, then TAA, because the engine's showcase scenes are photorealistic and all three baseline engines recommend a temporal method for them (§ *Anti-aliasing: the baseline*). FXAA and SMAA are not offered: they work on single frames of pixels, so thin geometry still crawls in a camera fly-through and specular shimmer stays. A menu where players change the value in a shipped game is not designed, and `/triage` is owed for it ([[Backlog]] § *Ideas*). | Miguel, Dec 19 (S14-D2); § *Anti-aliasing* |
| E2 closes with MSAA | MSAA meets E2's smooth edges, so E2's internal demo does not wait for TAA. | Miguel, Dec 29 (S14-D3) |
| How MSAA is drawn | Each view's `Rgba16F` image and its `Depth32F` depth are multisampled at the setting's count, or the nearest count the GPU supports. The sky, forward, grid and shape passes draw into them unchanged. The final pass resolves: it reads every sample, applies the curve to each one in a Lit view, averages them, then encodes sRGB. A hardware resolve was turned down, because it averages before the curve, so one bright sky sample keeps an edge against dark stone jagged. This is Pettineo's "Tone Map Subsamples" ([[Paper#Experimenting with Reconstruction Filters for MSAA Resolve]]); he found a box filter the weakest choice, so a 2 to 3 pixel B-spline is the upgrade if edges still look harsh. | Miguel, Dec 19 (S14-D2) |
| Cut-outs under MSAA | The cut-out pipelines turn on alpha-to-coverage, as Unreal's forward renderer and Godot's alpha antialiasing do. In a multisampled view the cut-out stage writes a sharpened alpha, `(a - cutoff) / fwidth(a) + 0.5`, instead of discarding at the cutoff; in a single-sample view it discards as today. GL applies alpha-to-coverage only to a framebuffer with sample buffers, so one set of pipelines serves both. The sharpened alpha is Golus's ([[Paper#Anti-aliased Alpha Test: The Esoteric Alpha To Coverage]]), not yet read in full. | Miguel, Dec 19 (S14-D2) |
| A multisampled texture | `TextureDescription` gains a sample count, 1 by default. A count other than 1, 2, 4 or 8, or one the device does not support for that format, is refused as `InvalidRenderDescription`, and so are more than one sample on a cube, with mips or in an asset format, and a target whose colour and depth counts differ. Uploading to one, reading it back or building its mips is misuse. The checks live in `RenderObjects`, so both devices enforce them. | Miguel, Dec 19 (S14-D2) |
| Screen-space effects under MSAA | Every later pass that reads depth or colour after the forward pass must work in both modes, and under MSAA it reads a resolved single-sample copy. E3's ambient occlusion therefore pays for a depth resolve. Unreal's forward renderer turns SSAO off under MSAA instead. | Miguel, Dec 19 (S14-D2) |
| Where TAA's motion comes from | Unity URP's split. A full-screen pass computes the camera's motion for every pixel from the view's depth, and only the objects that moved are drawn again to write their own motion. Two others were turned down for now: a second colour output in the forward pass, because a render target holds one colour texture, and a pre-pass that writes motion for everything, because the depth pre-pass was not built then. TAA is not the default until the moving objects' pass exists, because camera motion alone leaves moving objects ghosting. | Miguel, Dec 22; § *TAA: where motion comes from* |

## Design

```mermaid
flowchart LR
    subgraph Sim["Simulation thread"]
        X["Extraction hook<br/>reads the Scene"]
        U["Upload requests"]
    end
    subgraph Render["Render thread"]
        H["Packet history<br/>two entries"]
        F["Frame: passes"]
        D["Device"]
        G["GPU copies<br/>by handle"]
    end
    X -->|"packet, latest wins"| H
    H -->|"released packets"| X
    U -->|"ordered, never dropped"| G
    G -->|"upload done, copy dropped"| U
    H --> F --> D
    G --> D
```

### The device

Built by S11-T3 (#207) in `engine/client/src/render/device/`. Only the render thread calls it.
Since S12-T17 (#262, Dec 10) the device is the interface `IRenderDevice`, which `GlRenderDevice`
implements. `RenderThread` holds it as a `std::unique_ptr<IRenderDevice>`, and since S13-T6 (#286,
Dec 18) `RenderThread::start` creates the device the app chose, GL or null.
Its surface was settled at the card's `/card-start` (Miguel, 2026-11-15).

| Part | As built |
|---|---|
| Handles | One type per kind: buffer, texture, program, pipeline and render target. Each is an index and a generation, kept in a table per kind (`render/device/RenderSlots.hpp`). Destroying a slot raises its generation, so an old handle stops resolving; a slot at the generation limit is retired. |
| Data | One folder per kind holds its description, its enums and the record the device keeps. Every GL call is in `GlRenderDevice.cpp`. |
| Context | `start` makes the window's context current, loads glad and checks the GL floor, then turns on seamless cube filtering, which is context state. Below the floor it releases the context and returns `RendererStartFailed`. `setVSync` and `present` go through the window, and each fires a check before `start`. `shutdown` destroys every object, then releases the context only if `start` claimed it, so a device that never started leaves its caller's context alone. `RenderThread` includes no glad. |
| Buffers | Immutable storage. A Static buffer takes all its data at creation; only a Dynamic one accepts `updateBuffer`. |
| Textures | `Rgba8`, `Rgba16F` and `Depth32F` for targets. The asset formats `Bc7Srgb`, `Bc7Unorm`, `Bc5Unorm` and `Rgb9E5` take their pixels level by level through `updateTexture` and cannot be a target's colour. Wrap and filter come from the description's `sampler`, through a shared sampler object: trilinear, or nearest-mipmap-nearest when the filter is `Nearest`. `makeTextureResident` makes the first bindless handle, and only once; `setTextureSampler` then switches the sampler, with one handle per sampler used (S14-T13, #309; [[Editor - Design]] § *Sampler editing as built*). A texture is a `Texture2D` or a `Cube` (`GpuTextureType` on the description, S13-T13, #278). A cube must be square and takes any format; an asset-format cube takes all six faces of a level in one `updateTexture`, in GL's order +X, -X, +Y, -Y, +Z, -Z (Miguel, Dec 16, at the card's `/card-start`). `readTexture` reads one level and one face of a target format, and `Rgba16F` comes back as 32-bit floats. A `Texture2D` in a target format may hold 2, 4 or 8 samples (`samples` on the description, S14-T14, #297). It takes no wrap or filter, because GL refuses both on a multisampled texture. |
| Pipelines | The program, the vertex layout with its strides, topology, cull, front face, depth, blend, fill, alpha-to-coverage (S14-T14) and whether it writes colour (`writesColor`, S15-T17). `bindPipeline` applies all of it every time, and forgets the bound index buffer, because that lives in the pipeline's vertex array. |
| Render targets | One colour texture and an optional depth texture, which the target does not own. The target names one colour level and, on a cube, one face (`colorLevel`, `colorFace`, S13-T13), and its extent is that level's. The depth texture must be a `Texture2D` of that extent, with the colour's sample count. |
| Passes | An empty target is the window. The extent sets the viewport and the scissor, so a clear covers the extent only, and the scissor test is off again when the pass ends. Each pass starts with nothing bound and ends with the window's framebuffer bound, because ImGui's backend draws into whatever is bound (S11-T10). |
| Compute | Built by `S15-T6` (#317, Dec 29). A compute pass, `beginComputePass` to `endComputePass`, takes a debug name and a GPU zone and holds any number of dispatches. `dispatch` names its program and three group counts, each 1 to 65,535, the least that GL guarantees. The pass calls `memoryBarrier` itself, between two dispatches when the second reads what the first wrote, and before it ends when anything later reads its results. `endComputePass` issues none. The barrier uses every GL bit, so it also covers indirect commands and `readBuffer`; v1 issued only the storage bit before it mapped a buffer, which GL does not allow. A compute pass and a render pass never overlap, and `dispatch` and `memoryBarrier` are misuse outside a compute pass. A program is a vertex and a fragment stage, or compute alone, and a pipeline refuses a compute program. `readBuffer` reads a range and blocks, so a caller that must not stall waits for `getCompletedFrame` first. The null device fills zeros. One `dispatch` call that carried its own zone was turned down, because `S15-T14` resets its counts and then culls under one zone (Miguel, Dec 29, at the card's `/card-start`). |
| Failures | A description the device cannot build returns a `ClientError` and creates nothing. When the driver refuses a buffer's or a texture's storage, the GL device logs the GL error with the object's debug name, deletes the object and returns `GpuAllocationFailed`. It first logs and drops any error an earlier call left, so a creation is not blamed for it, and reads at most 10, because a lost context can report one forever. A driver may delay the real allocation, so some out-of-memory cases still go unreported. A view target that keeps being refused is retried, and logged by the device, every frame (S14-T25, #313). Misuse, such as a stale handle, a draw outside a pass or a pass larger than its target, fires one `TE_CHECK` and returns before any GL call. |
| Multi-draws | `drawIndexedIndirect` reads its `IndexedIndirectCommand` records from a buffer, at a byte offset, and binds that buffer to `GL_DRAW_INDIRECT_BUFFER` itself, because with none bound GL reads the offset as a client pointer. `bindUniformBuffer` binds a range, as `bindStorageBuffer` does (S11-T9, #220). |

- **Not built yet:** store actions are accepted and ignored, so `DontCare` does not invalidate anything yet.
- **A target needs a colour texture.** A depth-only target, which E3's shadow maps need, is
  refused today as `InvalidRenderDescription`.
- **The window's depth clear** runs whether or not the window has a depth buffer; without one,
  GL ignores it.

### The null device

Designed by S12-D4 on Dec 7, by the rows from *A null device* to *What the null device does*.
The interface and the GL device's hold on the context landed as S12-T17 (#262, Dec 10), recorded
in *The device* above. The window's null platform landed as S12-T16 (#263, Dec 10), recorded in
[[Window - Design]] § *Decided*. The null device itself landed as S13-T6 (#286, Dec 18), in
`render/device/NullRenderDevice.cpp`.

```mermaid
flowchart LR
    A["App constructor<br/>GL or null"] --> C["Client::start"]
    C --> W["Window<br/>the OS platform with a GL context,<br/>or GLFW's null platform with none"]
    C --> R["RenderThread"]
    R --> D["IRenderDevice, an interface"]
    D --> G["GL device<br/>context, GL calls, present"]
    D --> N["Null device<br/>slot tables, misuse checks, 60 Hz present"]
```

| Part | On a null client |
|---|---|
| Window | `glfwInitHint(GLFW_PLATFORM, GLFW_PLATFORM_NULL)` before `glfwInit`, and `GLFW_NO_API`, so no context exists. Size, input, title and close behave as on a real platform, with no display. |
| Startup | The null device refuses a window that is not open, as the GL device fails to claim its context, and otherwise starts at once. No GL is loaded and no floor is checked. |
| Handles | Its own `RenderSlots` tables, so generations, stale handles and `getLiveObjectCount` behave as in GL. Every description the GL device would accept is accepted. |
| Misuse | The GL device's checks: a stale handle, a draw outside a pass, a pass larger than its target, a draw with no pipeline bound. |
| Shared checks, as built | Both devices own a `RenderObjects` (`render/device/RenderObjects.cpp`), which holds the slot tables and the pass state and runs every description and misuse check. Each device method asks it for the checked record; the GL device then makes its GL call and the null device does nothing more. A check added there reaches both devices. `RenderObjects` cannot ask the driver, so each device passes its own answer from `supportsSampleCount` into `checkTexture` (S14-T14, #297). That also lets a headless test cover a count the device does not support, which the null device never refuses. |
| Forced failure | `failNextBuffer` makes the next valid `createBuffer` return an error, once, so a headless test can reach the failed-upload paths (S14-T10, #306). `failNextTexture` does the same for `createTexture` (S14-T25, #313). |
| Programs | Every program builds. The null device never reads GLSL. |
| Native names | Texture names are nonzero and unique per texture, and bindless handles per texture and sampler, so view tokens and material records still tell textures apart. `readTexture` fills zeros. |
| Frames | Every signalled frame is complete at once. Present waits out the rest of a 1/60 s frame whatever vsync says, so a null render thread does not spin a core. |
| ImGui, as built | Neither of ImGui's backends runs. `ImGuiBridge` stands in for the OpenGL one: it sets `RendererHasTextures`, without which main's first `NewFrame` asserts, answers each texture request with a nonzero id and no GL, and still swaps view tokens. `EditorApp` stands in for the GLFW one, setting the display size from the window and the frame time from GLFW's clock. The GLFW backend was dropped because on Windows it subclasses the Win32 window, which a null-platform window does not have (S13-T6's first CI run). |

- **On GLFW's null platform `waitEvents` returns at once and `postEmptyEvent` does nothing**
  (`null_window.c` at GLFW 3.4), so a null client's main loop never sleeps. Tests drive
  `update` themselves, so nothing waits on it today.
- **What stays GL-only:** a program that fails to compile, pixels, texture residency and the
  context being current. The cases that check them stay `[gpu]`
  ([[B3 - Build & Testing Notes]] § *The interim, and how `[gpu]` shrinks*).
- **Not in it:** a device that fails on request. The [[Backlog]]'s *No test can make the render
  thread fail* keeps its own trigger.

### The null device: the baseline

Read on Dec 7: Epic's API reference for `FNullDynamicRHI`, Godot's `tests/display_server_mock.cpp`
(through a mirror) and unit testing page, Unity's 2021.1 command-line page, and GLFW 3.4's
`null_window.c` and `platform.c`.

| Engine | How it runs with no GPU | Where the swap sits |
|---|---|---|
| Unreal | `-nullrhi` selects `FNullDynamicRHI`, the NullDrv module's null implementation of the dynamic RHI. | The RHI, its device. Everything above it runs. |
| Godot | Unit tests use `DisplayServerMock`, built on `DisplayServerHeadless`, whose only rendering driver is the dummy rasterizer. | The display server and the rasterizer. Its real `RenderingServer` runs above them. |
| Unity | `-nographics` in batch mode does not initialize the graphics device, so automation runs without a GPU, and GI cannot bake. | The graphics device. |

TechEngine takes Unreal's seam for the device and Godot's for the window.

### The frame packet

Built by S11-T4 (#210, `4d0b8e0`, Nov 16); every camera and light added by S12-T4 (#251, `34195d20`, Dec 3). A packet is everything render needs from the `Scene` for one frame, with
handles and values only, never a pointer into the `Scene`
(`engine/client/include/TechEngine/client/render/FramePacket.hpp`).

| Field | Holds |
|---|---|
| Timing | The tick, its time, the fixed step and the timeline, as the snapshot carried them. |
| Sequence | A number that rises on every publish, so render can order packets that share a tick. |
| Input | The held input at the publish. |
| Instances | One per `MeshRenderer`: its `Entity`, its world matrix, its mesh handle, and a range of slots in the packet's material list. |
| Materials | One handle per slot, in slot order. A null handle is a slot with no material. |
| Cameras | Every `Camera`, each with its `Entity`, its settings and its world matrix. Whether the scene has a main active camera, and if so its index in the list, found by `Camera::findMainCamera` as before. |
| Lights | One list per kind (directional, point, spot), each record holding its `Entity`, its world matrix and the component's values. |
| Camera paths | Each path's keys and the points of its line, only when the app asks for them (S14-T3, #288; [[Cinematics - Design]] § *Scene-view path visualization*). |

- **Why it moves instead of being copied.** The snapshot was copied about four times per frame.
  A packet holds 64 bytes of matrix per instance, which is about 64 MB in E2b's stress scene.
- **Why it is published after edits and after the startup load.** A Stopped editor never ticks,
  so a packet sent only after ticks would never show an edit or the loaded scene.
- **Its vectors keep their capacity.** Extraction clears them without shrinking, and packets are
  never destroyed, so a warm frame allocates nothing.

### Packet delivery

Where each packet lives, and which thread moves it:

```mermaid
flowchart TB
    subgraph Sim["Simulation thread"]
        P["Publish point<br/>after ticks, after edits,<br/>after the startup load"]
        F["Filling<br/>extractFramePacket<br/>reads the Scene"]
    end
    subgraph Shared["Shared, each behind its own lock"]
        Pool[("Pool<br/>four packets")]
        Slot["Mailbox slot<br/>latest wins"]
    end
    subgraph Render["Render thread"]
        H["History<br/>previous and current"]
        V["FrameView<br/>interpolated worlds"]
        R["FrameRenderer<br/>draws"]
    end
    P --> F
    Pool -->|"acquire"| F
    F -->|"publish, moved"| Slot
    Slot -->|"unread packet replaced"| Pool
    Slot -->|"deliverTo, under the slot's lock"| H
    H -->|"dropped or rejected"| Pool
    H -->|"prepareFrame"| V
    V --> R
```

- **Four packets are enough:** one being filled, one in the slot and two in the history.
- **Render must never hold a third.** If render took the packet out of the slot and only then gave
  it to the history, it would hold three for a moment. Simulation could then publish into the
  empty slot and acquire from an empty pool. So the mailbox runs the history's acquire under its
  own lock, and simulation's publish waits on that lock for a few pointer moves at most.
- **The history's rules.** A new timeline replaces both entries. On the current timeline, a newer
  tick moves the current packet to previous, and a newer sequence at the same tick replaces the
  current packet in place. Anything older is dropped. Every packet it lets go returns to the pool.

### Packet delivery: the call order

```mermaid
sequenceDiagram
    participant S as Simulation thread
    participant Pool as Pool
    participant M as Mailbox slot
    participant R as Render thread
    S->>Pool: acquire()
    Pool-->>S: a free packet
    S->>S: fill timing, sequence and input, then extract the Scene
    S->>M: publish(packet)
    M-->>Pool: release the unread packet, if there was one
    loop every render frame
        R->>M: deliverTo(history)
        Note over M,R: the slot's lock is held while the history acquires
        M->>R: the packet moves into the history
        R-->>Pool: release the oldest or a rejected packet
        R->>R: prepareFrame matches by Entity and interpolates
        R->>R: draw the FrameView
    end
```

- **The frame view is render's own.** `prepareFrame` fills a reused `FrameView` with one world
  per instance of the current packet, in the same order, and points it at that packet. The next
  acquire can free the packet, so the view is good for one frame only.

### Uploads and the fence

Designed at S11-T6's `/card-start` (Miguel, 2026-11-17). How render drops a copy is
§ *Uploads: dropping a copy*.

```mermaid
flowchart LR
    subgraph Sim["Simulation thread"]
        C["ResourceCache<br/>outbox, pins, retired payloads"]
        P["Publish point<br/>ClientApp"]
    end
    subgraph Shared["Shared, each behind its own lock"]
        Q["Upload queue<br/>never drops"]
        D["Done reports"]
    end
    subgraph Render["Render thread"]
        H["Handler per type"]
        T["Copies by handle"]
    end
    C -->|"take the outbox"| P
    P -->|"uploads and releases, in order"| Q
    Q --> H --> T
    H -->|"slot and token"| D
    D -->|"finished uploads"| P
    P -->|"unpin, then drain frees"| C
```

| Part | How it works |
|---|---|
| Marked types | The client apps mark `Mesh`, `Texture` and `Material` for upload beside their loaders, before registration closes. A server marks none, so its cache records nothing and no free ever waits. |
| An upload | Recorded when an entry of a marked type turns Ready, on a first load or a reload. It carries the handle, the type tag, a pointer to the payload, the slots of the dependencies its loader named (in the loader's order), a rising token, and the entry's `ResourceId` as a log label. A failed or absent entry sends none. |
| A release | Recorded when a Ready entry of a marked type is freed, in the same list as the uploads, so a handle's release never passes its upload. An entry that never turned Ready sends none, even one that holds a payload because its dependencies failed. |
| The pin | An upload pins the payload it points at until render reports that upload's slot and token. The cache finds the entry by the slot, so it never searches for a token. `drainFrees` defers an entry whose payload is pinned, as it already defers one that is still loading. |
| A reload | The new payload goes in at once and sends its own upload. A pinned old payload moves to a retired list under its token and is destroyed when that token comes back; an unpinned one is destroyed at once, as before. ADR-024 §6 counts the replacement as a free. |
| The publish point | `ClientApp` hands render's finished uploads to the cache, drains frees, then sends the outbox, all before it acquires a packet. A publish point follows a loading phase or a tick batch, so this keeps ADR-024 §3's rule on when memory is freed. |
| Render | After `deliverTo`, it takes every queued record in order. An upload runs its type's handler, then reports its slot and token; a release is recorded. The handlers are S11-T7's (meshes) and S11-T8's (textures and materials). § *Uploads: dropping a copy* says when a copy goes. |

### Uploads: order, reads and shutdown

- **Done means the CPU finished reading the payload**, not that the GPU finished with the copy.
  GL's buffer and texture upload calls copy client memory before they return, so a handler
  reports as soon as it returns. A mapped or asynchronous upload would have to report later.
- **Render drains the queue after `deliverTo`, never before.** Simulation queues an upload before
  it publishes the packet that names the handle, so any packet render holds has its uploads
  queued already. Draining first leaves a gap in which a packet arrives naming a handle that
  render has not seen.
- **No upload waits on a packet.** The publish point sends the outbox before it acquires a
  packet, so an empty pool (`apps/clientapp/src/ClientApp.cpp:85-87`) never holds an upload back.
- **An id is a label, never a key.** A payload names its dependencies by `ResourceId`
  (`MeshSlot::defaultMaterial`, and a `Material`'s `AssetRef<Texture>` fields, whose handles
  nothing fills in a cached payload). Render keys its copies by handle and finds a dependency
  only through the upload's slots, matched by position in the loader's order. It keeps the
  upload's id beside each copy so that a release, which arrives after the payload may be gone,
  can still name the asset in a log line.
- **Shutdown.** The simulation shuts the cache down while render still runs
  (`engine/app/src/SimulationThread.cpp:249`, `:256`); render stops later, in `App::shutdown`.
  Pinned payloads stay valid only because `ClientApp::m_client` is destroyed before
  `App::m_resources`. Records still queued when render stops are discarded.
- **Finished uploads are collected before the scene is released.** An app that publishes only
  after an edit, as the editor does, has not taken what render finished since its last publish.
  `ClientApp::simulationShutdown` takes it before `App::simulationShutdown` releases the scene
  and drains (`apps/clientapp/src/ClientApp.cpp:110`), or the drain keeps every entry still
  pinned and leaves everything it holds acquired. Fixed in S11-T16 (#236).
- **Only `shutdown()` reports leaks.** `~ResourceCache` waits for loads still in flight, because
  a load task points into the cache, but it does not report, so each leak is logged once
  (`engine/core/src/resources/ResourceCache.cpp:23`).
- **A render thread that failed never reports**, so its pinned entries are never freed. The app
  is stopping by then, so nothing is lost.

### Uploads: dropping a copy

Designed at S11-T16's `/card-start` (Miguel, 2026-11-24), for a release and for a reload's old
copy, and built as designed by S11-T16 (#236, Nov 24). It settles ADR-028 §4's "no packet in render's history names the handle and the GPU has
finished the frames that drew it".

```mermaid
flowchart LR
    R["Release: copy marked released"] --> U{"Named by either packet,<br/>or by a reachable copy?"}
    U -->|"yes"| K["Kept, checked again next frame"]
    U -->|"no"| S["Retired, stamped with the<br/>frame before this one"]
    L["Reload: the new copy replaces it"] --> S
    S --> F{"The GPU finished<br/>the stamped frame?"}
    F -->|"yes"| D["Dropped"]
```

| Part | How it works |
|---|---|
| Frames | Render numbers its frames from 1. The device inserts one `glFenceSync` after a frame's last draw and before the swap, which flushes it. It reports the last frame whose fence has signalled, polling the oldest fence first with a zero timeout and stopping at the first that has not. 0 means no frame has finished. A frame that is not above the newest fence fires a check and inserts no fence (`engine/client/src/render/device/GlRenderDevice.cpp:616`); so does a retire at frame 0, which stamps 0. |
| Reachable | Each frame, after `prepareFrame`, a copy is reachable when either packet in the history names its slot (an instance's mesh or a slot material), when it is not released, or when it is a dependency slot of a reachable copy. A released copy that is not reachable is retired. |
| A reload, or an editor's replacement | `apply` swaps the new copy in after its handler succeeded, and retires the old one at once. If the handler failed, the old copy stays and the upload is still reported as finished (S14-T10, #306). A material reload keeps its record, so the old copy is retired without it. |
| The stamp | The frame before the one being drawn: the last frame that could have drawn the copy. |
| Dropping | A mesh frees its range, a material frees its record, and a texture is destroyed, which makes all its handles non-resident. `GpuCopies::shutdown` also destroys the textures of retired copies. |

- **Both packets, though only the current one is drawn.** ADR-028 §4 names the history, and the
  rule stays true if a later change draws the previous packet. The cost: while ticks stop, as in
  a paused play session, a copy named only by the previous packet waits for the next tick.
- **A frame number, not a fence handle.** Callers compare one integer, and it is the shape of a
  Vulkan timeline semaphore.
- **Why dependencies are followed.** A packet names meshes and slot materials only; a mesh's
  default material and a material's textures are reached through copies. The cache records a
  holder's release before its dependencies' releases, in the same drain.
- **`GpuCopies` takes frame numbers and never touches the fence**, so the rules are tested
  headless; only the fence itself needs a `[gpu]` case.
- **A release is reached today only at shutdown.** No app releases an asset before it (the scene's
  entry holds every asset it named). A reload's old copy is retired each time *Reload shaders*
  reloads a shader (S12-T2). Streaming (E6) is the first heavy user.

### Geometry buffers

| Buffer | Holds |
|---|---|
| Positions | Every static mesh's positions, 12 bytes each. |
| Attributes | Every static mesh's other attributes, interleaved: normal, tangent and UV0, 36 bytes. |
| Indices | Every static mesh's indices, 32-bit. |

One vertex array binds the two vertex buffers to two bindings.

- **Why positions are apart.** The depth pre-pass reads only positions, and from E3 so does
  every shadow pass. Interleaved, each vertex fetch would pull the whole vertex into the cache
  to use 12 bytes of it. All five engines in [[Renderer - Research Brief]] § *Q2 mapped* split
  them for the same reason. The gain is not measured on Sponza or Bistro.
- **One vertex index, two buffers.** A mesh's vertices sit at the same index range in both
  vertex buffers, so one `baseVertex` serves both streams.
- **Fixed size, immutable storage.** The set is created once with `glNamedBufferStorage`,
  sized at startup, and never resized. When it fills, a second block is added, and each block
  draws with its own multi-draw.
- **A free-list allocator, and meshes never move.** A freed range goes back to the list when
  render drops the mesh's GPU copy (ADR-028 §4), so no frame the GPU is still drawing reads it.
- **What v1 did, and why not again.** v1 grew its buffers by reallocating and copying them
  (`engine/client/src/renderer/mesh/VertexBuffer.cpp:100-108` at `v1-reference`). Removing a
  mesh copied the buffer's tail down over it and shifted every later mesh's offsets
  (`engine/client/src/renderer/resources/GpuResourceManager.cpp:99-112`). That costs a copy of
  the buffer per removal, and it moves offsets that frames still in flight use, which ADR-028
  §3's packets cannot allow.
- **Not in this set:** geometry the CPU rewrites each frame (debug lines, UI) gets its own
  streaming buffer, so it never fragments the static set.

### Geometry buffers as built

Built by S11-T7 (#217, `5ed5875`) in `engine/client/src/render/GeometryBuffers.cpp`. The block size, the
oversize rule and the fit are Miguel's (2026-11-19).

```mermaid
flowchart TB
    RT["RenderThread::threadMain"] --> GC["GpuCopies<br/>one copy per slot"]
    GC --> GB["GeometryBuffers"]
    GC --> CP["A mesh's GpuCopy<br/>holds its GeometryRange"]
    GB --> B0["Block 0, created at startup"]
    GB --> B1["Block 1, added when no block fits"]
    B0 --> P["Position buffer<br/>12 bytes per vertex"]
    B0 --> A["Attribute buffer<br/>36 bytes per vertex"]
    B0 --> I["Index buffer<br/>4 bytes per index"]
    B0 --> FL["Two free lists<br/>vertices and indices"]
    CP -.->|"block, baseVertex, firstIndex"| B0
```

| Part | As built |
|---|---|
| Ownership | `GpuCopies` owns `GeometryBuffers`. `RenderThread::threadMain` initializes it after the GL check, and shuts it down before the device. |
| A block | Three `Dynamic` buffers, which are immutable storage with `GL_DYNAMIC_STORAGE_BIT`, because a `Static` buffer refuses `updateBuffer`. Beside them, two free lists: one counted in vertices and one in indices. |
| Its size | `GEOMETRY_BLOCK_CAPACITY` is 1M vertices and 4M indices, so 12, 36 and 16 MB. Block 0's buffers are created by `initialize`; a later block's are created when its first mesh lands. |
| A range | `GeometryRange` holds the block, `baseVertex`, `firstIndex` and the two counts. The mesh's `GpuCopy` keeps it, because the payload is gone once the upload reports done. |
| The attribute record | `GeometryAttributes` puts the normal at byte 0, the tangent at 12 and UV0 at 28. A stream the mesh lacks takes import's defaults: normal (0, 1, 0), tangent (1, 0, 0, 1), UV0 (0, 0). |
| An empty mesh | A mesh with no positions or no indices gets an empty range, with no error and no GL call. Import never writes one, but `Mesh::read` accepts both, and it is a valid file with nothing to draw. |

- **A range is freed when its copy is dropped** (§ *Uploads: dropping a copy*, S11-T16). The
  payload is gone once the upload reports done, so `uploadMesh` copies each slot's index range
  and default material into the copy's `meshSlots` (S11-T9).
- **The allocator is tested headless** (`engine/client/tests/render/GeometryBuffersTests.cpp`).
  No test reads the GL writes back; S11-T9's frame (#220) drew Sponza from them.

### Geometry buffers: one block's layout

An example block with two meshes and one freed hole between them:

```mermaid
flowchart LR
    subgraph V["Position and attribute buffers, counted in vertices"]
        direction LR
        VA["Mesh A<br/>0 to 99"] --- VH["Free<br/>100 to 149"] --- VB["Mesh B<br/>150 to 399"] --- VT["Free<br/>400 to the end"]
    end
    subgraph X["Index buffer, counted in indices"]
        direction LR
        XA["Mesh A<br/>0 to 299"] --- XH["Free<br/>300 to 449"] --- XB["Mesh B<br/>450 to 1199"] --- XT["Free<br/>1200 to the end"]
    end
```

- **One vertex number, two buffers.** Vertex 150 is mesh B's first vertex in both vertex
  buffers, so B draws with `baseVertex` 150 and `firstIndex` 450.
- **Indices are not rewritten.** A mesh's indices stay relative to its own first vertex, and
  `baseVertex` adds the offset at draw time.
- **Each free list is sorted by offset.** The list above holds `{100, 50}` and `{400, rest}`
  for vertices. A freed range merges with the free range before it, the one after it, both or
  neither, and only where the two touch exactly.
- **Misuse fires a check and changes nothing:** a freed range that overlaps a free one (a
  double free), a block that does not exist, or a take from a range too small. Freeing an
  empty range does nothing.

### Geometry buffers: placing a mesh

```mermaid
flowchart TD
    U["GpuCopies::uploadMesh"] --> E{"Any positions<br/>and any indices?"}
    E -->|"no"| Z["Empty range, no GL call"]
    E -->|"yes"| S["Search the blocks in order"]
    S --> F{"A best fit for the vertices<br/>and the indices, in one block?"}
    F -->|"yes"| T["Take from both free lists"]
    F -->|"no block has both"| O{"Would it fit an<br/>empty default block?"}
    O -->|"yes"| N["Add a default block"]
    O -->|"no"| X["Add a block sized<br/>exactly to the mesh"]
    N --> T
    X --> T
    T --> C{"Does the block<br/>have its buffers?"}
    C -->|"no"| CB["Create them; on failure,<br/>free the range and fail"]
    C -->|"yes"| W["Write positions, interleaved<br/>attributes and indices"]
    CB --> W
```

- **Best-fit.** The smallest free range that holds the count, with the lowest offset on a tie.
  Both lists are searched before anything is taken, so a block where only the vertices fit
  changes nothing.
- **One block per mesh.** A mesh's vertices and indices sit in the same block, because each
  block draws with its own multi-draw.
- **An oversize block is exact.** A mesh too big for an empty default block gets a block of
  exactly its vertices and indices. Taking the larger of the default and the mesh in each
  dimension would fill one dimension and strand the other's space, up to 16 MB of indices.
- **Why best-fit and not first-fit.** Sponza's meshes differ in size by 100x or more, and
  best-fit keeps large holes whole for a large re-import. It costs a full scan instead of
  first-fit's early exit, which is nothing at tens of holes per block. Johnstone and Wilson
  (ISMM 1998) found address-ordered first-fit and best-fit about equally low in fragmentation.
  From memory and unchecked, Unreal's GPU Scene uses a first-fit span allocator that merges.
  The merge matters more than the fit, and neither is measured here.

### Materials

How a program is put together, from ADR-029 §1, §2 and §5:

```mermaid
flowchart LR
    S["Surface<br/>fills the inputs"] --> P["One program"]
    L["Lobes<br/>diffuse, specular"] --> P
    E["Engine source<br/>declarations, light loop"] --> P
    P --> B["One multi-draw<br/>per draw bucket"]
    M["Material buffer<br/>one record per material"] -->|"draw record"| B
```

- **A draw command** is one mesh slot with one material, and its instances. Commands are
  grouped by program, then by bucket.
- **The material buffer** holds one record per material, with the same layout for every
  material of one surface: the values, then a bindless handle per texture. An edit rewrites one
  record through ADR-028 §4's ordered channel. The standard surface's record is in § *The
  material buffer*.
- **An empty texture input** uses its factor alone.
- **Adding a layer later** (clear coat, sheen): new inputs that default to zero, new record
  fields, one lobe, and a version step of the material file.
- **A variant per layer set** stays possible behind the same files. If the layer tests measure
  too slow, the engine can compile a program for materials that leave a layer at zero. Unity,
  Unreal and Godot work this way from the start.

### The material file

Built by S10-T23 (#203) in `engine/core/src/material/Material.cpp`. A `.tematerial` is `MATERIAL_KIND`
at version 2 since #268 (Dec 12), a binary blob like the texture. In order:

- **Its id, straight after the header**, for the asset index's 16-byte read.
- **The import block**, with the default settings.
- **The surface**, a `u8` that is always `Standard` in E2. A developer's surface is a new value.
- **The shading model** (`u8`: lit or unlit), **the alpha mode** (`u8`: opaque, cut-out or
  blended), **the cutoff** (`f32`, 0.5 by default) and **the double-sided flag** (`u8`).
- **Base color:** a `float4` factor, then its texture id.
- **Occlusion, roughness and metallic:** three `f32` factors (occlusion strength, roughness,
  metallic), then the packed texture's id, with occlusion in red, roughness in green and metallic
  in blue.
- **Normal:** an `f32` scale, then its texture id.
- **Emissive:** a `float3` factor, then its texture id.
- **Specular:** an `f32`, added by version 2 ([[Lighting - Design]]).

A texture id of 0 is an empty input. The factors and their defaults are glTF's, so S10-T24 copies
a source material field by field: white base color, roughness and metallic 1, occlusion strength
and normal scale 1, emissive 0.

- **Read refuses** an unknown surface, shading model or alpha mode, a double-sided byte other
  than 0 or 1, and bytes after `specular`, each as `Malformed`. The factors are not
  range-checked.
- **The loader lists each non-null texture** in input order, once per input that names it, as the
  mesh's loader does with its default materials.
- **A layer later** (clear coat, sheen) appends its factors and textures and steps the version.

### The material buffer

The standard surface's record, one per material, in a `std430` storage buffer that each drawn
instance indexes through its draw record. It holds only what the shader reads:

| Offset | Field | Type |
|---|---|---|
| 0 | Base color factor | `vec4` |
| 16 | Emissive factor | `vec3` |
| 28 | Alpha cutoff | `float` |
| 32 | Occlusion strength, roughness, metallic, normal scale | 4 × `float` |
| 48 | Base color, packed ORM, normal and emissive handles | 4 × `uvec2` |
| 80 | Shading model, 0 lit or 1 unlit | `uint` |
| 84 | Padding to the record's 16-byte alignment | 3 × `uint` |

- **Handles are `uvec2`**, turned into a `sampler2D` in the shader, so the shader needs no 64-bit
  integer extension. A zero handle is an empty input, and the shader uses the factor alone.
- **Not in the record:** the alpha mode and the double-sided flag pick the draw bucket (ADR-029
  §4), and the surface picks the program.
- **The shading model is a value**, so an unlit material shares its bucket's multi-draw and the
  branch is uniform across each draw.
- **Record 0 is the engine's default material**, written by render at startup and never freed.
  A slot whose material is null or failed to load draws with it. It is visible and neutral, so a
  mesh imported before S10-T24 still shows; a missing material does not hide a mesh, and nothing
  flags it as an error.

### The material buffer as built

Built by S11-T8 (#219) in `engine/client/src/render/MaterialBuffer.cpp`, owned by `GpuCopies`.
The record is `GpuMaterial` in `render/device/material/Material.hpp`, where its base color
factor is named `albedo`.

- **A copy of every record stays on the CPU.** `allocate` grows only that copy. The first
  `write` past the GPU buffer's end replaces it with a `Dynamic` buffer holding every record. A
  write to a record that already fits never grows it, so it cannot fail (S14-T10, #306). A
  frame binds the buffer it gets after its uploads, never one kept from before.
- **Misuse fires a check and changes nothing:** freeing record 0, a record never handed out, or
  a record already free.
- **A material finds its textures through its dependency slots**, in input order, skipping the
  inputs that name no texture. An input whose texture has not arrived stays zero until it does.
- **A texture upload creates the texture, fills every level, makes it resident**, then rewrites
  each material copy that names its slot. It scans every copy to find them; a map from texture
  slot to material copies replaces the scan if a profile shows it. A sampler edit keeps the texture
  and only does the rewrite ([[Editor - Design]] § *Sampler editing as built*).
- **A new material whose write failed draws record 0**, and the texture rewrite skips it, so record
  0 is never overwritten.

### The forward pass as built

Built by S11-T9 (#220) in `engine/client/src/render/FrameRenderer.cpp` and `DrawList.cpp`. Its
calls are the *Decided* rows from *How a draw finds its data* to *The camera's axes and depth*.
Since S12-T1 (#247, `43b51a3c`) its GLSL is the engine asset `Forward` and its programs are built
on upload (§ *Decided*, *How a stage's source becomes a program* and *When render builds the
forward programs*).

```mermaid
flowchart LR
    V["FrameView<br/>packet and worlds"] --> C["collectDraws<br/>one DrawItem per mesh slot"]
    G["GpuCopies<br/>mesh slots, material records"] --> C
    C --> L["DrawList::build<br/>sort, group, batch"]
    L --> S["Per-frame buffers<br/>uniforms, worlds, draw instances, commands"]
    S --> D["Per batch: pipeline, block buffers,<br/>drawIndexedIndirect"]
```

- **A slot's material.** Inside the instance's material range it is the packet's. A null one, one
  not uploaded yet, or one whose write failed draws record 0, opaque and single-sided. A slot past
  the range takes the mesh slot's default.
- **Commands.** `DrawList` sorts its items by bucket, block, index range and material. Equal
  neighbours share a command, and each command's `baseInstance` is its first `DrawInstance` (a
  world index and a material record). Batches run bucket first, so no block's opaque draws follow
  another block's blended ones.
- **Three programs from one fragment stage.** Forward, cut-out (`TE_ALPHA_CUTOUT`, which discards
  under the cutoff) and blended (`TE_ALPHA_BLENDED`). Only the blended one writes the material's alpha;
  the others write 1, as glTF's opaque and mask modes require. The twelve pipelines pick from them.
  A fourth program writes depth alone (§ *The depth pre-pass*).
- **Per-frame buffers** are `Dynamic`, and grow to the larger of the data and twice their size. A
  frame with no batch only clears, and a failed write skips that frame's draws with one error.
- **The material buffer is bound with `getBufferSize()`**, the GPU buffer's size, because
  `getCapacity()` counts CPU records, which can outgrow it.
- **Tests.** `DrawListTests` run headless. `FrameRendererTests` draw a cube seen from inside, so
  they pass whichever axis the camera looks along. They upload the committed `Forward.teshader`
  (`TE_ENGINE_ASSETS_ROOT`), so they compile the shader the apps compile.
- **Binding numbers live twice:** as constants in `FrameRenderer.cpp` and in
  `ForwardCommon.glsl`, and nothing checks that they match.

### The editor's views as built

Built by S11-T10 (#221), by the *Decided* rows from *How main declares the views* to *The scene
view's own pose*.

```mermaid
flowchart LR
    P["View panels on main<br/>size, visibility, camera"] -->|"ViewRequest per view, every ImGui frame"| S["ViewSlot<br/>latest value"]
    S --> R["RenderThread::drawViews"]
    R --> T["ViewTargets<br/>one target per sized view"]
    R --> F["FrameRenderer<br/>prepare once, draw per view"]
    T -->|"token and GL name"| B["ImGui hook<br/>swaps tokens in the draw data"]
```

- **One prepare, one draw per view.** `FrameRenderer::prepare` collects, builds and writes the
  worlds, instances and commands once per frame; `draw(ViewDraw)` writes only the view's
  uniforms. A null camera only clears.
- **The window.** A client that never declared views draws the window through the main camera,
  so the runtime is unchanged. With views, the window is only cleared, and ImGui covers it.
  Since S13-T1 both go through the window's own HDR target and the final pass
  ([[Lighting - Design]] § *The image as built*).
- **Targets** are an `Rgba16F` image with `Depth32F` and an `Rgba8` display texture (S13-T1),
  keyed by the view's token. A changed size replaces
  them, a size of 0 has none, and a hidden view keeps its target. A view that fails is left out,
  the others are still built, and the next frame retries it.
- **Tokens** carry `VIEW_TEXTURE_TOKEN_BIT` (`RenderView.hpp`), so the editor's
  `ViewTextureSwap` can tell a token from a texture name even before its target exists; such a
  token draws texture 0. It restores the tokens after drawing, because the bridge draws the same
  snapshot again when main publishes nothing new.
- **The image's V runs 1 to 0** (`ViewPanel::onDraw`), because a GL target's first row is its
  bottom. The panels push zero window padding through `Panel::addStyleVar`, as v1 did.

### The scene view's fly camera as built

Built by S11-T11 (#222, `a4c65ce`, Nov 21), by the row *How the scene view's camera is driven*.
`FlyCamera` (`apps/editor/src/edit/camera/FlyCamera.hpp`) takes a plain input record and never touches
ImGui. `SceneViewPanel::updateCamera` fills that record on main, and `describeView` sends the
pose through the view slot. The numbers are the lane's calls; the controls are Miguel's.

- **Drags.** A right or middle press on the view starts a drag that lasts until the button is
  released, even off the panel. While either lasts, `EditorApp::setCursorLocked` locks the cursor
  with `GLFW_CURSOR_DISABLED`, which hides it, keeps reporting motion past the screen's edge, and
  puts it back where the drag began. It also turns on raw mouse motion where GLFW supports it, and
  sets ImGui's `NoMouse`, because ImGui's mouse position follows the unbounded virtual cursor and
  would hover every panel it crosses (#226). Raw motion is never turned off again. `ImGui::TeleportMousePos` was tried first and cannot work: ImGui
  drops every mouse position event in the frame after a teleport, so the drag read no motion.
- **Distance.** Zoom and pan scale with the distance to the selected entity, clamped to 1 to
  2000 m, or 5 m with no selection. A wheel step zooms a fifth of it, measured from where a zoom
  still under way ends, so quick steps toward the selection shrink instead of passing it. A pan
  keeps a point at that distance under the cursor. Shift multiplies rotation, pan and zoom by 3,
  and Ctrl by 0.25.
- **Easing.** Rotation, pan and zoom each ease exponentially toward their target, at 30/s, 20/s
  and 15/s, so the result does not depend on the frame rate; one update is clamped to 0.1 s.
  `FlyCamera::isMoving` stays true until each arrives, and main asks for frames until then
  ([[Editor - Design]] § *Decided*).
- **Focus.** F works from any panel unless a text field takes input. The camera turns to face
  the target from where it is and eases there over 0.4 s, the short way round in yaw, dropping any
  pan or zoom under way. It frames the world bounds of every loaded mesh in the
  active entity's subtree, which the editor's snapshot carries (`EditorSnapshot::subtreeBounds`): it looks
  at their center and stops at 2.5 times the radius of the sphere around them, never closer than 1.5 m.
  An entity with no mesh under it is framed at its position, from that minimum. Zoom and pan measure
  their distance to the same point. Rotating, panning or zooming cancels it. The bounds were built by
  S15-T2 (#318, `709ce1d1`, Dec 30).
- **Tests.** `FlyCameraTests` cover the camera headless. `SceneViewPanelTests` drive the real
  panel through an ImGui context with no backend, fed events the way the GLFW backend feeds them,
  which is what would have caught the teleport.

### The light components as built

Built by S12-T3 (#240, merged Nov 30 at `7bcd307b`), by the row *The light components*. The fields
are the lane's calls, listed in #240, and Miguel merged them all as written. The components are plain data in
`engine/core/include/TechEngine/core/components/light/`, and extraction copies them into the packet (§ *The frame packet*).

| Component | Fields (units) |
|---|---|
| `DirectionalLight` | `color` (linear RGB), `illuminance` (lux, default 10) |
| `PointLight` | `color`, `luminousPower` (lumens, default 800), `range` (metres, default 10) |
| `SpotLight` | the point light's fields, then `innerConeAngle` and `outerConeAngle` (degrees from the axis, defaults 0 and 45) |

- **Direction comes from the transform.** A directional or spot light shines along its entity's
  local -Z, the axis a `Camera` looks down, so no light has a direction field.
- **A colour is one `Vec3` field**, `color`, drawn as one ImGui colour picker by its colour label
  since S12-T5. It writes the three floats that `color.r`, `color.g` and `color.b` wrote before,
  so older scenes still load ([[Serialization - Design]] § *Field labels*). An edit holds each
  channel to 0-1 since S14-T8 ([[Lighting - Design]] § *Decided: lights, the image and the sky*).
- **The range bounds a local light** for its visualizer and the light masks. The window that
  fades it to zero there, and a spot light's lumens spread over its cone, are
  [[Lighting - Design]] § *Light units and falloff* (S12-D6, Dec 8).

### The renderer's settings asset as built

Built by S12-T15 (#246, merged Dec 1 at `5d2fe8d7`), by the row *The renderer's settings asset*;
the shape and grid shaders and the engine-owned default by S12-T6 (#252, `56511d33`, Dec 3).
Miguel took the upload path over handing render the source text at the card's `/card-start`, so
*Reload shaders* (S12-T2) reuses the reload's new upload. The other calls were taken with it.

- **The file** is `.terenderer`, `RendererSettings` in `engine/core/include/TechEngine/core/renderer/`:
  the header (`TERS`, version 9 since S15-T20), the id, the number of shaders, then the nine as `AssetRef<Shader>`s
  (forward, shape, grid, final, DFG, sky, sky cube, sky prefilter and sky SH), in that order, then
  the `tonemap` and the anti-aliasing as one byte each; a value past the last one is `Malformed`.
  Older versions are refused. The startup refresh keeps a current file's two values and writes an
  older one at the defaults. It has no import block,
  because nothing imports it, and a null id is `Malformed`. A new engine shader adds a
  field and no longer bumps the version (§ *Compute shaders as assets*).
- **A shader may be unset.** The loader lists each set shader in field order, and
  `GpuCopies::uploadRendererSettings` reads the upload's dependency slots back in that order,
  skipping the unset ones.
- **The engine owns the default**, `engine/assets/client/Renderer.terenderer`. At startup,
  `EditorApp::importEngineAssets` creates the missing engine shaders, then
  `ShaderImporter::refreshRendererSettings` reads the file's id from its header whatever the
  version, sets each field from the shader its row in `RENDERER_SHADER_FIELDS` names, and writes
  only when the bytes change. A new shader is its `.glsl` source or pair, a field, a row there, a row at
  the end of `SHADER_FIELDS` in `RendererSettings.cpp`, and its slot in `GpuCopies`; the editor's run
  regenerates the files, and they are committed. Since S14-T12 the same refresh runs on each
  `.terenderer` the project's listing holds. The listing, because a file of an older version has no
  record until its refresh; the index is then rebuilt, so the file gets one.
- **A shader that fails to load fails only itself.** The cache marks the settings Ready before
  their shaders load, so the loading phase returns the shader's error while the settings entry
  stays Ready. `ClientApp::loadRendererSettings` releases the settings on any phase error.
- **Render keeps a copy of each stage's text**, because an upload's payload is gone once its token
  is reported. A stage the shader lacks is kept as an empty text, which fails its build.
- **The registration name** is `RENDERER_SETTINGS_SYSTEM` (`"renderer"`), beside the type. The
  renderer registers nothing, so an export target lists the systems it selects
  ([[Project - Design]] § *Settings in the manifest*).

### The shape and grid passes as built

Built by S12-T6 (#252, `56511d33`, Dec 3), by the rows *How visualizers reach render* and *The
editor grid*.

- **Both draw after the forward pass, in its render pass:** the grid, then the shape lines. Each
  has one program and one pipeline from `FrameRenderer::buildPassProgram`, and a failure logs and
  touches only that pass, which keeps its previous program or, on a first build, draws nothing.
  Since S14-T3 (#288) the shape pass has a second pipeline, for see-through triangles, which the
  camera path keys use ([[Cinematics - Design]] § *Scene-view path visualization*).
- **Its lines are the visualizers** (§ *The visualizers as built*). S12-T7's `[gpu]` case in
  `FrameRendererTests` is the first test that sees it draw.
- **A view asks per pass:** `ViewRequest::drawShapes` and `drawGrid`, carried into `ViewDraw`. Only
  `SceneViewPanel::describeView` sets them.
- **The frame uniforms carry the camera's position and far plane** (`ForwardCommon.glsl`), which
  the grid reads. The grid and the shapes write linear colour; since S13-T1 only the final pass
  includes `ColorSpace.glsl`, which holds `linearToSrgb` and the tonemap curves.
- **The grid's depth nudge is `gl_FragDepth`** in `Grid.frag.glsl`, because the device has no depth
  bias ([[Backlog]] § *client*). Nobody has seen it against a floor on y = 0 yet.

### The visualizers as built

Built by S12-T7 (#253, merged Dec 4 at `4209d0af`), by the rows *Visualizers* and *How visualizers
reach render*. The calls below are the lane's, listed in #253, and Miguel merged them all as
written.

- **The selection reaches render in the scene view's request** (`ViewRequest::selection`), not in
  the packet. `SceneViewPanel::describeView` copies the snapshot's selection every ImGui frame, so a
  click shows at once, even while Stopped, and the packet holds no editor state.
- **The lines are built per view, in `FrameRenderer::draw`**, by `Visualizers`
  (`engine/client/src/render/Visualizers.cpp`), because the selection belongs to the request.
- **The shapes:** a camera's frustum runs to its far plane at a fixed 16:9 aspect, because a camera
  has no aspect of its own. A point light is three world-axis circles of its range. A spot light's
  cone edges are as long as its range, and its angles come from `SpotLight::getCone()` since
  S14-T8, so the shape shown is the cone that lights the scene. Its inner cone gets a circle when
  its angle is above 0. A sun is a 0.5 m circle and a 2 m arrow along local -Z.
- **The colours** are constants in `Visualizers.hpp`: grey and white for cameras, dim and bright
  amber for lights.
- **Cameras and lights are drawn as extracted.** This answers the open question for the visualizers
  only (§ *Open questions*).

### Shader reload as built

Built by S12-T2 (#254, merged Dec 4 at `db62a8a3`), by the rows *Reloading shaders* and *When render
builds the forward programs*.

- **The command** is *Tools → Reload shaders*, `ReloadShadersCommand` in `apps/editor/src/edit/assets/`.
  Outside Stopped it logs a warning and changes nothing. It re-imports every shader in the index, the
  engine's and the project's, and reloads the rewritten ones in one `ResourceCache::reload`. The
  publish that follows the command sends their uploads.
- **A shader counts as changed** when `ShaderImporter::reimport` re-flattens its stages and they
  differ from the stored ones, so an edit to an include counts. An unchanged shader is not written.
- **A re-import that fails**, such as one with a missing include, is logged, and that shader keeps
  its file and its loaded version. The other shaders still reload.
- **A rebuild that fails keeps the previous programs.** `FrameRenderer::buildPrograms` builds a whole
  `ForwardPrograms` set beside the live one and swaps it in only once every program and pipeline
  exists, and `buildPassProgram` does the same for the shape and grid passes. One shader's upload
  raises the shader generation, so it rebuilds every pass, not only its own.
- **Startup re-imports the engine's shaders too** (S13-T1, #267). `EditorApp::importEngineAssets` runs
  the same re-import on each one, so a `.glsl` edited while the editor was closed reaches its
  `.teshader` at the next start. A project's shaders wait for *Reload shaders*.

### The view modes as built

Built by S12-T8 (#258, merged Dec 7 at `eda496d0`), by the rows *View modes* and *How a view mode
reaches the shader*. S13-T3 (#269, Dec 12) added the data modes, S15-T17 (#320, Dec 30) the
*Depth* mode, and S15-T12 (#326, Jan 1) the three light views (§ *Many lights: the light views*).

- **The record.** `ViewMode` (`Lit`, `Unlit`, `Wireframe`, `Normals`, then `Roughness`, `Metallic`,
  `Occlusion`, `Depth`, `TileLights`, `DepthBinLights` and `ShadedLights`) is in `RenderView.hpp`,
  on `ViewRequest` and `ViewDraw`. Its values are repeated as constants in `ForwardCommon.glsl`, and
  nothing checks that the two match.
- **The uniforms.** `viewMode` follows `farPlane` in `FrameUniforms`, and the C++ struct pads it to
  96 bytes, the std140 block's size.
- **Wireframe** is `FillMode::Line` on a second set of the twelve forward pipelines
  (`ForwardPrograms::wireframePipelines`), built and destroyed with the first. `bindPipeline` calls
  `glPolygonMode` on every bind, so the grid and shape passes still fill.
- **The data modes** (Normals, Roughness, Metallic, Occlusion) write the surface's value after
  the cut-out discard, decoded from sRGB so that it leaves the final pass as its own byte
  ([[Lighting - Design]] § *Decided*, *A data view's byte*). Normals shows the mapped normal as
  `n * 0.5 + 0.5`. A blended material draws opaque in them. The vertex stage takes the inverse
  transpose of the world's 3x3 for every vertex in every mode, a cost the lit pass needs anyway.
- **Depth** is a data mode too. It shows the distance along the view as
  `log2(1 + distance) / log2(1 + farPlane)`: black at the camera, white at the far plane. It shows the
  forward pass's surfaces, cut-outs included, and not the depth pre-pass's own depth, which only a GPU
  capture shows. It joined S15-T17 at its review instead of getting its own card (Miguel, Dec 30).
- **Lit and Unlit** both draw the base colour until the lit pass.
- **The editor.** `PanelsManager` owns the scene view's mode, as it owns `TransformSpace`.
  `RendererPanel` edits it in its *Debug* section, and `SceneViewPanel::describeView` copies it into
  the request.

### The stats record and debug names

Built by S13-T10 (#266, `d8887e32`, Dec 11), by the row *The shared debug tooling*. The lane
took the calls below, and Miguel's review accepted them.

- **The record.** `RenderStats` is a member of `core`'s `RenderTiming`, so it reaches main through
  `Client::renderTiming` in the same copy, under the same lock, as the frame time.
  `FrameRenderer` fills it: `prepare` counts the packet's lights and, once the frame is prepared,
  the draw list's commands, draw instances (one per mesh slot drawn) and triangles; each `draw`
  that draws the scene adds one to `views`.
- **Per view, with a view count.** Every view draws the same prepared list, so the counts are
  one view's, and the frame's total is the counts times `views`.
- **Lights** are the lights that light the frame: the sun, when the scene has one, plus the
  local light buffer (S13-T5, Dec 14). Other directional lights, and lights left out of the
  buffer, are not counted.
- **The panel.** `RendererPanel` shows FPS, frame time and the record under *Stats* in its
  *Debug* section. It holds a sample and takes a new one every 0.25 s of ImGui time, however
  often input redraws it, and while it shows the stats the editor calls
  `ClientApp::requestMainFrame` with the time left until the next sample. Otherwise main
  waits for events as before. The
  window title no longer carries FPS and TPS (Miguel, Dec 11 review), because it refreshed only
  when main woke.
- **Debug names** are fields of `BufferDescription`, `TextureDescription` (S14-T6, #301, Dec 22) and
  `RenderPassDescription`, not device calls. The GL device labels a named buffer or texture at
  creation and opens a debug group for each pass
  in `beginRenderPass`, closed by `endRenderPass`; an unnamed pass is "Render pass". The null
  device ignores all three fields. Named today: the `Window`, `View` and `Final` passes (S13-T1), the
  frame streams, the geometry block buffers, the material buffer and every texture the renderer
  creates. An asset texture is named `Texture 0x<resource id>`, the id the log lines print, because
  an upload record carries no file name. The same three passes carry GPU zones, and so do the *Depth pre-pass* (S15-T17) and the *Light tiles* compute pass (S15-T11) ([[Lighting - Design]] § *The image as built*).

### Compute shaders as assets

Designed by S15-D2 and built by S15-T20 (#316, `d1bc1d93`), both on Dec 29. The first engine
shader that uses compute is `lighting/LightTiles` (S15-T11, #324 `174e7748`).

| Part | What holds |
|---|---|
| The asset | A `.teshader` whose only stage is `Compute`, the third `ShaderStage`. A shader holds a vertex and a fragment stage, or compute alone, because GL links no program that mixes them. Read refuses compute beside another stage. |
| The source | `<Name>.comp.glsl`, with the same includes, folders and startup import as a pair. The importer asks for the stages of the source's own set. |
| One name, one shader | A compute source that shares its folder and name with a vertex or fragment source is refused and logged, because both would write `<Name>.teshader` (`ProjectError::ShaderNameTaken`). The pair still imports: the startup import marks a name as handled only for a pair's sources, because a refused compute source would otherwise hide the pair. |
| Format version | `SHADER_KIND` stays at 2, because no file already written changes. A bump would make the index skip the nine committed shaders, and the startup import would then create a `Forward_1.teshader` with a new id. |
| Reload | No new code. The re-import, at startup and by *Reload shaders*, already walks the stages the file holds. |
| The settings | Each compute shader is a named field of `RendererSettings` and a row in `RENDERER_SHADER_FIELDS`, like every other. `SHADER_FIELDS` in `RendererSettings.cpp` holds the file's order. |
| Render | `GpuCopy` keeps the compute text beside the other two. `PassProgram::buildCompute` builds the program, with the same preamble: a rebuild that fails keeps the previous program, and until a first one exists, the pass that needs it does not run. |
| The Inspector | A selected `.teshader` lists its stages, *Vertex*, *Fragment* or *Compute*, each with its source path, read-only. No shader can be selected yet, because the browser does not list engine assets ([[Resources - Design]] § *Engine assets in the index, as built*) and nothing creates a shader in a project; Miguel kept the list for later (Dec 29). `AssetEditor` holds the selected shader, so selecting one that nothing has loaded uploads it, and render rebuilds its programs once. |

- **`.terenderer` version 9 writes the number of shaders before them.** A file with fewer shaders than
  the engine knows still reads, and the rest stay unset until the startup refresh fills them. A file with
  more is `Malformed`, and the refresh leaves it alone. So a new shader goes at the end of the list and
  no longer bumps the version, and a project keeps its tonemap and anti-aliasing.
- **It is a format, not a migration,** so [[ADR-016 - Serialization (binary primitives & describe-once seam)]]
  §4 stands. A new kind of setting still bumps the version and resets the values, and the card that bumps
  it rewrites the dev project's file.
- **Turned down:** keeping the bump for each shader. E2b adds up to three (light tiles, interpolation
  and culling), and each would reset every project's values.
- **Baseline (Dec 29, from their docs):** Unity has a separate `.compute` asset, which may hold several
  kernels. Godot's compute shader is a `.glsl` file marked with `#[compute]`. TechEngine keeps one asset
  type, because the import, the reload and the settings then need no second path (Miguel, Dec 29).

### Many lights: tiles and depth bins

Designed by S15-D1 on Dec 29, and built by S15-T11 (#324 `174e7748`, Jan 1).

```mermaid
flowchart LR
    L["Light list<br/>one sphere per light"] -->|"CPU, per view"| B["256 depth bins<br/>one bit per light"]
    L -->|"compute, per view"| T["Screen tiles<br/>one bit per light"]
    B --> P["Forward pixel<br/>tile bits AND bin bits"]
    T --> P
    P --> S["Shades the lights left"]
```

| Part | What holds |
|---|---|
| A mask | One bit per light in the light buffer, in 32-bit words: `ceil(lights / 32)` words. Bit `i` is light `i`. |
| Tiles | 32 × 32 pixels, so their number follows the view's size: 60 × 34 at 1080p. One compute invocation per tile tests every light's sphere against the tile's four side planes and writes only its own words, so nothing needs an atomic. |
| Depth bins | 256, split by the logarithm of the view depth between `getClipPlanes()`'s two planes. The CPU fills them, because each light only sets its bit from its nearest bin to its farthest. That half is tested headless. |
| The pixel's lookup | Its tile from `gl_FragCoord.xy`, and its bin from its view depth, `1 / gl_FragCoord.w`, clamped to the first and last bin. It walks the words and takes each set bit with `findLSB`. |
| Spot lights | For a range r and an outer half angle θ below 45°, the sphere's radius is r / (2 cos θ), centred that far along the axis. From 45° up, the radius is r sin θ, centred at r cos θ. |
| The sun | Outside the masks, as it is outside the light buffer ([[Lighting - Design]] § *The light loop*). |

- **Memory at 1080p with 512 lights:** 131 KB of tiles and 16 KB of bins. The buffers grow with the
  light count, as the other per-frame buffers do.
- **Culling must not change a pixel.** A light reaches exactly 0 at its range, so testing one that
  does not reach a pixel costs time and adds nothing. A `[gpu]` case compares the image with one
  drawn with every bit set.
- **The weakness:** a light can touch a pixel's tile at one depth and its bin somewhere else, and is
  then tested for nothing. Large, overlapping ranges make this worse. The *Shaded lights* view shows it.
- **Compute runs before the view's first pass,** because a dispatch is not allowed inside one. Its
  shader is an engine asset (§ *Compute shaders as assets*).
- **No subgroup operations,** which are not in core GL 4.6. Drobot's scalarized loop needs them.

### Many lights: tiles and depth bins as built

The calls that S15-T11 took past the design. The bins are in `LightBins`, and the tiles in
`FrameRenderer::fillLightTiles` and `LightTiles.comp.glsl`.

| Part | As built |
|---|---|
| No program yet | While the light tiles program does not exist, a view draws without its local lights. The same happens, with an error logged, when the bins or the tiles get no buffer. There is no fallback loop. |
| A light's sphere | It is part of `GpuLight`, which grew from 48 to 64 bytes, so the bins and the tiles test the same sphere. |
| The bins' edges | Each light's depth range is widened by 0.001% at both ends, because the CPU and the GPU can round a depth at a bin's edge differently. |
| View modes | The tiles are filled in every view mode, although only Lit and the light views read them. |
| The order in a view | `FrameRenderer::prepareView` writes the bins and the view's uniforms and fills the tiles, before the sky. |
| Barriers | One before the dispatch, because the view drawn before may still be reading the tiles, and one after it. All views share one set of masks. |

### Many lights: the light views

Designed by S15-D1 on Dec 29, and built by S15-T12 (#326 `eb58ebbb`, Jan 1). Three modes added to
`ViewMode`, picked in the *Renderer* panel's *Debug* section like the others.
Picking *Lit* turns them off.

| Mode | Counts | Also draws |
|---|---|---|
| *Tile lights* | The lights in the pixel's tile | The tiles' edges |
| *Depth bin lights* | The lights in the pixel's bin | Every second bin darker, so each bin's depth range shows |
| *Shaded lights* | The lights in both, which are the ones the pixel shades | Nothing more |

- **Reading them together** shows what each half does. Where *Tile lights* is hot and *Shaded lights*
  is cool, the bins are doing the work, and the reverse for the tiles.
- **The ramp** is v1's: a log scale up to 512 lights, so one colour means the same count in every
  scene. The panel draws the ramp with its numbers beside the mode.
- **The colour is mixed half over the base colour,** not over the lit image as in v1. Only Lit takes the
  exposure and the curve ([[Lighting - Design]] § *Decided*, *Debug view modes and the image*), and
  either would change the ramp's colours.
- **An unlit material shows 0 in *Shaded lights*,** because it never runs the light loop.

### Many lights: the light views as built

The calls that S15-T12 took past the design. The counting and the colours are in `Forward.frag.glsl`
(`countShownLights` and `getLightView`).

| Part | As built |
|---|---|
| The half mix | Both halves are sRGB values, as a data view's byte is ([[Lighting - Design]] § *Decided*, *A data view's byte*). |
| The tiles' edges | The first row and column of pixels in each tile, mixed 30% towards white. They are lighter and not darker, because a night scene would hide dark lines. |
| The bins' bands | Every odd bin is drawn at 70% of its brightness. They show in a scene with no local lights too (Miguel, Jan 1), so `FrameRenderer::writeLightMasks` builds the bins before it checks for lights. |
| The ramp's colours | They are written twice: in `LightCountRamp.glsl`, and in the public header `LightCountRamp.hpp`, which the editor's panel draws. A `[gpu]` case compares the two. |
| The ramp's numbers | The panel shows 0, 1, 4, 9, 22, 48, 107, 234 and 512, one under each colour. A narrow panel leaves out the ones that do not fit, but never the 512. |

### Many lights: the baseline

Checked on Dec 29. Unity's and Godot's rows were read in their source, and Unreal's in Epic's docs.

| Engine | Structure | Built on |
|---|---|---|
| Unity URP, Forward+ | A mask per screen tile and a mask per logarithmic depth bin, combined per pixel (`Clustering.hlsl`). The tiles grow until the masks fit a fixed buffer. | CPU jobs |
| Godot 4, Forward+ | A mask per 32-pixel tile, and 32 depth slices per tile that each hold a lowest and highest light index (`cluster_store.glsl`). 512 elements by default. | GPU: it rasterizes each light's shape |
| Unreal, forward renderer | A 3D grid that follows the camera's frustum, and each pixel loops over its cell's lights. | GPU *(memory)* |
| TechEngine | Unity's two masks, with fixed 32-pixel tiles. | Bins on the CPU, tiles on the GPU |

| Turned down | Why |
|---|---|
| A 3D grid with a light list per cluster: v1, Ortiz, Unreal | Exact as well, and it tests fewer lights for nothing. But each list has a cap that drops lights, and its few slices need tuning near the camera. It is the fallback if the masks measure badly: only the lookup and the pass that fills it change. |
| Stochastic tile lighting (HypeHype, 2025) | It shades a few random lights per pixel and needs temporal accumulation to hide the noise (Miguel, Dec 29). |
| MegaLights (Unreal, 2025) | It requires hardware ray tracing. |
| ReSTIR | It normally traces rays, and reuses samples over time. |
| A visibility buffer (idTech 8) | It replaces forward shading. |

**No source compares the masks with a 3D grid at hundreds of lights.** Drobot's 9 to 15% gain on PS4 is
against tiles with no depth bins ([[Renderer - Clustered Shading Report]] § *What Dec 29's reading added*).

### The depth pre-pass

Designed by S15-D1 on Dec 29, and built by S15-T17 (#320 `78613815`, Dec 30) in
`FrameRenderer::drawDepthPrePass`.

```mermaid
flowchart LR
    S["Sky<br/>colour only"] --> D["Depth pre-pass<br/>opaque draws, no colour"]
    D --> O["Forward: opaque<br/>only the nearest surface"]
    O --> C["Forward: cut-outs,<br/>then blended"]
```

| Part | As built |
|---|---|
| Why it pays | The draws are sorted by bucket, mesh and material, never front to back, so a hidden surface is often lit first. E2b makes each lit pixel dearer, with many lights. |
| The program | `Forward.vert.glsl` built with `TE_DEPTH_ONLY`, as the cut-out and blended programs are defines of the fragment stage. So it needs no new engine shader and no `.terenderer` version. Its fragment stage is an empty `main`, because the device refuses a program without one. Miguel weighed a shader pair of its own, as v1's first geometry pass had, and kept the define (Dec 30). It reads the position buffer alone, which is why positions have their own stream. |
| The same depth | Both programs compute `gl_Position` with one expression and declare it `invariant`. Without that, two programs may round differently, and surfaces would flicker or vanish. |
| The pass | Its own render pass on the view's target, with its own GPU zone. It clears depth and keeps the colour, and the forward pass then loads that depth. |
| The device | A pipeline says whether it writes colour (`writesColor`), and `beginRenderPass` turns colour writes back on before it clears, as it does for depth writes. |
| The forward pipelines | The filled set (`ForwardPrograms::pipelines`) always draws after a pre-pass: its four opaque buckets test *less or equal* and write no depth, its cut-outs test *less* and write depth, and its blended draws test *less* and write none. S15-T17 also kept a set for a forward pass without a pre-pass, and S15-T12 removed it with the switch (#326, Jan 1). |
| The draw loop | Both passes draw through `FrameRenderer::drawBatches`. The pre-pass gives it four pipelines, so every bucket past the opaque ones is skipped. |
| Wireframe | It skips the pre-pass and keeps its own pipelines, because filled depth would hide the lines behind each surface. |

### The depth pre-pass: cost and limits

- **It draws the opaque triangles twice.** That may cost more than it saves in the field of small meshes,
  where vertices are the load. That field is `S15-T16`'s scene, and it is not measured yet.
- **There is no switch,** in the editor or in the runtime. S15-T17 built one for the scene view, and Miguel
  removed it on Jan 1 as a development aid (S15-T12). The stress scenes are measured with the
  pre-pass on (Miguel, Dec 31). They give its cost, from its GPU zone, but not what the frame costs
  without it. That takes a local edit: skip the pre-pass, and let the opaque pipelines write depth.
- **On Sponza it does not pay yet.** Read from single Tracy frames on Dec 30, so rough: *View* took
  about 193 µs without it, and with it the pre-pass took 83 µs and *View* about 159 µs. The scene has
  few lights. No card compares the two again with hundreds of lights.
- **At exactly equal depth the surface drawn last wins** after a pre-pass, and the one drawn first
  without it. It can only show where two opaque surfaces coincide.
- **Cut-outs gain only from the opaque depth in front of them.** Under MSAA their coverage comes from
  alpha, so a pre-pass would have to repeat it exactly.
- **MSAA:** the pre-pass writes depth for every sample, at 4× by default, so it is measured at 4×.
- **It uses the forward pass's draw list,** so once `S15-T14` lands both passes draw only visible instances.
- **What else will read it:** occlusion culling, and E3's ambient occlusion. Neither may take it as
  the whole depth, because cut-outs are missing from it.

### Many objects: grouping and culling

Designed by S15-D1 on Dec 29. Nothing is built.

```mermaid
flowchart LR
    P["New packet<br/>or changed copies"] --> G["CPU: group the slots<br/>into draw commands"]
    G --> C["Candidates<br/>one per mesh slot drawn"]
    W["Interpolated worlds<br/>once per frame"] --> K["Compute, per view:<br/>test each candidate's box"]
    C --> K
    K --> V["Visible instances and<br/>each command's count"]
    V --> D["drawIndexedIndirect"]
```

| Part | As designed |
|---|---|
| When draws are grouped | When a new packet arrives, or a mesh or material copy changes. Today `FrameRenderer::prepare` collects and sorts them on every frame. `GpuCopies` needs a generation for this, as it has one for shaders. |
| A command | Unchanged: one mesh slot, one block, one bucket, one material. It keeps a range of the instance buffer large enough for all its instances. |
| A candidate | 16 bytes: its instance, its material record, its command and its slot's box. |
| The box | One per mesh slot, from `.temesh` version 3 (`S15-T2`). `GpuMeshSlot` has no box today, so the culling card carries it there. |
| The cull pass | Per view: reset every command's count, move each box by its instance's world, and test it against the view's six planes. A visible one adds 1 to its command's count and writes its `DrawInstance` into the command's range. |
| The draw | Unchanged. The vertex stage still reads `gl_BaseInstance + gl_InstanceID`, and a command with nothing visible draws nothing. |

- **Blended draws are not culled.** The order the cull pass writes in changes from frame to frame, and
  overlapping blended surfaces would flicker. They keep the CPU's order and full count.
- **The barrier after the pass** covers storage reads and the indirect commands.
- **One set of buffers serves every view,** because GL runs a view's cull and draws before the next
  view's, as with today's uniforms.
- **It shows itself:** a GPU zone, and the stats show the submitted and the visible instances. The
  visible count is read back only once its frame has finished, so it never stalls.
- **Not in it:** occlusion culling. The field of small objects and Bistro's streets would both gain
  from it, and it needs a depth pyramid. `S15-T11`'s
  measurement did not call for it, so it waits for `S15-T14`'s.

### Many objects: why not on the CPU

The CPU's share today, timed on Dec 29 with a **stand-alone copy** of `PacketHistory`'s blend and
`DrawList`'s sort, not in the engine: one slot per instance, 100 meshes, MSVC 14.44 at `/O2`, on a
Ryzen 7 3800X. It leaves out the copy lookups and the upload, so the real cost is higher.

| Instances | Interpolate | Collect | Sort | Total | Frustum test alone |
|---|---|---|---|---|---|
| 100k | 1.3 ms | 0.8 ms | 3.0 ms | 5 ms | 0.7 ms |
| 300k | 4 ms | 3 ms | 9 ms | 16 ms | 2.3 ms |
| 1M | 14 ms | 9 ms | 30 ms | 53 ms | 7.6 ms |

- **Culling on the CPU** before the sort might hold 300k in one view. It cannot hold the million cubes,
  because the interpolation and the test alone take longer than a frame.
- **What stays on the CPU** is per packet: the extraction, the grouping and the upload of the instance
  records, about 24 MB for 300k instances and 80 MB for a million. If that misses the budget, ADR-028's
  answer is a resident buffer for static instances.

### Many objects: seeing the culling

Object culling has nothing to colour per pixel, because what it drops is not on screen. So its debug
is separate from § *Many lights: the light views*. It is a choice in the *Renderer* panel's *Debug*
section, *Scene view culling*, for the scene view only (Miguel, Dec 29).

| Choice | What the scene view draws |
|---|---|
| *Scene camera* (default) | What its own camera sees, as every view does. The image is the same as with no culling. |
| *Game camera* | Only what the main camera's frustum keeps, seen from the scene view's camera. Flying out shows the culling from outside. |
| *Off* | Every instance. An object that shows here and not in *Scene camera* is a culling bug. |

- **It changes one input.** Each view already runs its own cull pass, so *Game camera* only gives the
  scene view's pass another camera's planes.
- **The frustum it culls with is drawn** by the shape pass. It takes the game view's width and height,
  or 16:9 when that view has no size. The camera's own visualizer is always 16:9, so it can differ.
- **With no main camera,** *Game camera* culls with the scene camera, and the panel says so.
- **The light masks always follow the scene view's own camera,** or the lighting would be wrong
  outside the game camera's view.
- **The counts** of submitted and visible instances are in the stats for every choice.

### Many objects: interpolation

| Part | As designed |
|---|---|
| What the packet carries | The world matrix, as today, and the entity's world rotation (`Transform::getWorld()`), so 80 bytes an instance. |
| The blend | With R the rotation and M the matrix's 3 × 3 part, S = R⁻¹ × M is what is left: scale, and shear under a scaled parent. The result is slerp(R) × lerp(S), with the position lerped. |
| Why not decompose the matrix | Position, rotation and scale cannot hold shear, so a sheared mesh would change shape at each packet. This form gives back both packets' matrices exactly. |
| Where | One compute pass per frame, shared by every view, into the world buffer the vertex stage already reads. |
| Matching | On the CPU, once per packet: each instance gets its index in the previous packet, or none. The same position is tried first, then a lookup by `Entity` built once, which replaces the quadratic scan of [[2026-12-16 TechEngine Code and Architecture Review#R19 Quadratic packet matching fallback|Review R19]]. |

- **What is wrong today:** halfway through a turn of θ in one tick, the column lerp scales the turning
  axes by cos(θ/2). At 60 ticks a second, one turn a second loses 0.1%, five turns lose 3.4%, and a half
  turn in one tick goes flat, and the vertex stage then inverts that matrix
  ([[2026-12-16 TechEngine Code and Architecture Review#R17 A half-turn collapses an interpolated transform|Review R17]]).
- **Lights keep the column lerp on the CPU,** because the light list needs their worlds there. A light has
  no size to lose, and its axis is normalized, so only a half turn in one tick still goes wrong: the
  spot light drops out for that moment.
- **A packet that replaces the current one at the same tick** rewrites the current records and keeps
  the previous ones, as `PacketHistory::acquire` does.
- **Whether a mesh is mirrored** is read from the packet's world, so it can be wrong only during a tick
  in which a scale changes sign.

### The stress scenes

| Scene | What it proves | What is in it |
|---|---|---|
| The object field | Hundreds of thousands of objects | A grid of small cubes and spheres, lit only by the sun, with no walls and no local lights (Miguel, Dec 30) |
| Bistro or Sponza | The engine as a whole, on real content | The full model at night, with hundreds of point and spot lights, the sun low and the sky |

- **Why the field has no lights.** Hundreds of lights cost GPU time of their own, which
  would hide what the object culling saves. No scene then tests both counts at once. It replaces
  Dec 29's closed room with coloured lights, as v1's showcase had.
- **Why small meshes.** Sponza's median mesh has 556 triangles, so 300,000 visible copies are 167 million
  triangles a frame, and the lightest mesh of MetalRoughSpheres has 61,440. Mesh LOD is R7's. A cube
  has 12 triangles, and the sphere should stay under about 100.
- **The copies are real entities,** so the scene also measures the ECS, the extraction and the packet.
- **One card each:** `S15-T16` builds the field, and `S15-T19` Bistro or Sponza.
- **How they are made:** throwaway code in the runtime. For Bistro, a System spawns the lights on its first
  tick, and adds or removes them when the count changes (`S15-T19`). An editor command that copies a
  selection over a grid was dropped, because it is too much work for two scenes (Miguel, Dec 30).
- **The spawn is not merged, but it is kept until its scene's last run.** Each scene has its own throwaway
  branch: Bistro's is `S15-T19/Build-measure-bistro-at-night`, whose last run is done, and `S15-T16`
  cuts the field's from `master`. The positions are fixed, because the later run repeats the first
  (§ *The stress scenes: measuring*).
- **The field's scene holds one cube and one sphere,** and the spawn copies their `MeshRenderer`. The export
  then packs both meshes, and the copies share their handles.
- **The cube and the sphere are imported files** until the built-in primitive meshes exist ([[Capability Map]]
  § *Editor*, *E2b, alongside*).
- **Bistro** was imported from a repaired glTF copy (`S15-T3`, Dec 30). It lives in the private scenes project
  ([[Content Pipeline - Design]] § *Decided*, *Bistro stays out of the engine repository*).
- **Bistro's branch also holds the 1080p window and the line that logs the first frame's time** (`S15-T3`).
  `S15-T16` copies both to the field's branch, because both scenes are measured with them.

### The stress scenes: measuring

Decided on Dec 30 (Miguel). Both of Bistro's runs are measured (§ *The stress scenes: Bistro at night, before*
and *after*), and the field's are not.

| Scene | What changes between its two runs | Before | After |
|---|---|---|---|
| Bistro, first | Light tiles and depth bins | Measured on Dec 31 by `S15-T19`: 11 fps with 512 lights | Measured on Dec 31 by `S15-T11`: 177 fps with 512 lights |
| The object field, second | Grouping and instance culling | `S15-T16` | `S15-T14` |

- **Why the lights come first** (Miguel, Dec 31). The two changes do not depend on each other. With the culling
  first, Bistro would need a third run in between, or the culling's gain would count as the light tiles'.
  What the culling gains on Bistro is not measured.
- **What is recorded:** the frame rate, the GPU zones and the render thread's time, at 1080p with MSAA 4×,
  with the depth pre-pass on. A second run without it was dropped (Miguel, Dec 31).
- **Every later run repeats the first:** the same scene, instance and light counts, cameras and build. If
  the "before" is too slow to use, the count goes down for both.
- **The field has two fixed cameras.** From outside, looking at all of it, frustum culling should save
  almost nothing. From the middle it should save a lot.
- **The build is an exported runtime from the `windows-profile` preset,** in an optimized configuration,
  because the GPU zones need Tracy. The editor's snapshot copies a hierarchy row for every entity, so its
  cost at 300,000 would hide the renderer's.
- **Bistro's lights are still while it is measured,** so every run draws the same frame. Moving them would
  add little cost, because the light list, the tiles and the bins are filled again every frame anyway.
- **A local System moves the lights up and down,** each with its own phase, to look at the frame. It also
  tests `S15-T11`: a light missing from a tile or a bin pops or flickers as it crosses an edge. It is not
  merged, because it would move the lights of every exported game. Scripts do this job from E11.
- **The target PC has a 6 to 8 GB GPU,** and Miguel's is an RTX 3080, so 60 fps there does not prove the
  budget. That is why the GPU times are recorded too.

### The stress scenes: Bistro at night, before

Measured by `S15-T19` on Dec 31, in one `windows-profile` export at 1920 × 1080 with MSAA 4×, no vsync and the
depth pre-pass on, on an RTX 3080 at full power (320 W) and a Ryzen 7 3800X with XMP off. Times are means in ms.
**512 lights is the "before"**; the other counts show how the cost grows.

| Lights | Frame rate | *Window* | *Depth pre-pass* | *Sky* | *Final* | Render thread, before present | Frames |
|---|---|---|---|---|---|---|---|
| 64 | 77.8 fps | 12.3 | 0.34 | 0.04 | 0.06 | 0.69 | 739 |
| 128 | 41.9 fps | 23.3 | 0.35 | 0.04 | 0.06 | 0.70 | 50 |
| 256 | 21.2 fps | 46.7 | 0.34 | 0.04 | 0.06 | 0.74 | 72 |
| **512** | **11.0 fps** | **90.1** | **0.35** | **0.04** | **0.06** | **0.75** | 358 |
| 1024 | 5.3 fps | 186.8 | 0.35 | 0.03 | 0.06 | 0.78 | 53 |
| 2048 | 2.6 fps | 384.9 | 0.37 | 0.03 | 0.06 | 0.96 | 22 |
| 4096 | 1.3 fps | 785.9 | 0.35 | 0.04 | 0.07 | 0.90 | 13 |

- **The lights are the whole cost.** *Window* grows in step with the count, by about 0.18 ms a light, and
  every other zone stays flat. The 60 fps budget runs out between 64 and 128 lights on this GPU.
- **The lights:** three point lights to one spot light facing down, white, 200 lumens, with a 4 m range. Their
  places come from their index alone, inside x -32 to 12, y 1.5 to 4 and z -24 to 28, so doubling the count
  moves none of them.
- **The night:** the sun at 0.5 lux and 8° above the horizon, and a `SkyLight` at intensity 0.1.
- **The camera** is the scene's *Main Camera*, unmoved.
- **The lights were moving,** against the plan for a still scene (§ *The stress scenes: measuring*). It should
  change little here, because every pixel loops over every light wherever it is. Once tiles pick the lights,
  their places do matter.
- **The scene's `SkyLight`** is saved in the scenes project, with its sun at 0.5 lux. The local build
  sets both brightness values again when it starts, and lowers the sun.
- **In the local build,** M doubles the lights, N halves them, L moves them, and the title shows the count.
- **Do not compare it with `S15-T3`'s day numbers** ([[Renderer - Brief]] § *Numbers*), which had no sky.

### The stress scenes: Bistro at night, after

Measured by `S15-T11` on Dec 31 with the light tiles and depth bins, from the same scene, spawn and `windows-profile`
preset as the "before". Times are means in ms, read from two Tracy traces.

| Lights | Frame rate | *Window* | *Light tiles* | *Depth pre-pass* | Frames | *Window* before | Frame rate before |
|---|---|---|---|---|---|---|---|
| **512** | **177.0 fps** | **4.9** | **0.17** | **0.36** | 2116 | 90.1 | 11.0 fps |
| 1024 | 106.5 fps | 8.5 | 0.30 | 0.33 | 44 | 186.8 | 5.3 fps |
| 2048 | 58 fps | 15.9 | 0.57 | 0.41 | 8 | 384.9 | 2.6 fps |
| 4096 | 30.6 fps | 30.8 | 1.28 | 0.35 | 503 | 785.9 | 1.3 fps |

- **At 512 lights *Window* is 18 times faster,** and the tiles cost 0.17 ms. The render thread's time before
  present did not change (0.73 ms against 0.75), so filling the bins on the CPU costs almost nothing.
- **60 fps now ends at about 2048 lights** on this GPU, where it ended between 64 and 128. The 2048 row is 8
  frames, caught while the count was going up, so it is rough. 64, 128 and 256 lights were not measured.
- **The result is over 60 fps,** so it does not bring occlusion culling forward.
- ***Window* still grows with the count,** because more lights in the same area means more of them really reach each
  pixel.

### Anti-aliasing

Designed by S14-D2 on Dec 19, by the rows from *Anti-aliasing is a setting* to *Screen-space
effects under MSAA*. MSAA is built (S14-T14 #297, S14-T15 #298, S14-T16 #299). TAA's
motion vectors are decided (§ *TAA: where motion comes from*); the rest of its mechanism is open
(§ *Open questions*).

```mermaid
flowchart LR
    S["Sky, forward, grid, shapes"] --> I["View image and depth<br/>multisampled at the setting's count"]
    I --> F["Final pass<br/>per sample: curve, then average"]
    F --> D["Display texture or window<br/>sRGB, one sample"]
```

| Part | As designed |
|---|---|
| The setting | `AntiAliasing` (`Off`, `Msaa2x`, `Msaa4x`, `Msaa8x`) beside `Tonemap` in `core/renderer`. `.terenderer` version 8 writes it after the tonemap; a value past the last is `Malformed`, and the startup refresh keeps it, as it keeps the tonemap. TAA appends a value. |
| The count | A GPU supports a set of counts per format, not every count up to a maximum: lavapipe offers 1 and 4 only. The device answers whether it supports a count for a format, from `glGetInternalformativ(GL_TEXTURE_2D_MULTISAMPLE, format, GL_SAMPLES)` on GL; the null device supports 1, 2, 4 and 8. A count of 1 is always supported, without asking GL, because GL's list need not name it (S14-T14). `ViewTargets` takes the smallest count at or above the setting that both `Rgba16F` and `Depth32F` support, or the largest they support when none is, and warns once per setting value when it differs from the setting. It asks the device once, at `initialize`, because each GL answer queries the driver (S14-T15). |
| Targets | `ViewTargets` builds every view's image and depth, and the window's, at that count, and rebuilds a target when its count changes. A view whose request previews another value gets that value's count, and the others keep the setting's (S14-T16). The `Rgba8` display texture keeps one sample. |
| The resolve | `Final.frag.glsl` gives two programs, as `Forward` gives three: the plain one, and one with `TE_MULTISAMPLE` that reads the image through a bindless `sampler2DMS`. The curve is applied per sample only in a Lit view; every other mode averages the raw values. The sample count comes in `FinalUniforms`, because `textureSamples` on a bindless sampler crashes Mesa's shader compiler under zink (S14-T15). |
| Cut-outs | `FrameUniforms` tells the forward stage whether the view is multisampled, so the cut-out stage picks between the sharpened alpha and the discard. The data view modes write the same coverage, or a cut-out would show there as its whole quad, and `fwidth(a)` has a floor of 0.0001, because it is 0 where the alpha is constant (S14-T15). |
| The editor | The *Renderer* panel's *Settings* section shows the project's value read-only; the value is edited in the Inspector, on the `.terenderer` file (S14-T12, [[Editor - Design]] § *Asset editing as built*). Its *Debug* section previews another value for the scene view only and never saves it, as the tonemap preview does; picking the project's value ends the preview. With no settings loaded, the panel takes MSAA 4× as the project's value, because render falls back to it, while `AntiAliasing{}` is Off (S14-T16). |
| What shows the cost | The *View* and *Final* GPU zones at Off and at 4×, and before and after captures of Sponza. |

- **Memory.** At 1080p and 4×, a view's image is about 66 MB and its depth about 33 MB. The
  editor's scene view and game view together hold about 200 MB. The editor's window holds about
  100 MB more at that size, although it is only cleared and then covered by ImGui ([[Backlog]] §
  *client*).
- **How the setting reaches the targets** (S14-T15): `FrameRenderer::prepare` reads it from the
  renderer settings beside the tonemap, and `RenderThread` passes `getAntiAliasing()` to
  `ViewTargets` in the same frame. Until the settings arrive, the targets use the default, 4×.
- **The grid writes `gl_FragDepth`,** so its depth is one value per pixel, and the line where
  it crosses a floor is not smoothed. Its own lines are already smoothed in its shader.
- **Overlapping cut-outs may look see-through.** Hardware alpha-to-coverage dithers every layer
  with the same pattern, so two leaves at the same alpha cover the same samples
  ([[Paper#Hashed Alpha Testing]] § 6). Their per-sample hashed thresholds fix it, if Sponza's
  plants show it in the captures that S14-T15 still owes (`S15-T5`).
- **Most `[gpu]` cases in `FrameRendererTests` read `displayColor`, but four read `hdrColor`,**
  and `readTexture` refuses a multisampled texture. So the harness draws with anti-aliasing Off
  unless a case asks for a count, and the MSAA cases read the resolved `displayColor`.
- **A bindless `sampler2DMS` works on both drivers we test.** S14-T14's `[gpu]` case writes a
  different value to each sample of a 4× texture and reads all four back through one. It passed
  on Miguel's GPU and on CI's zink over lavapipe (#297, Dec 21), so the resolve needs no plain
  texture bind.
- **CI's lavapipe offers 1× and 4× only** (`sample_counts` in `lvp_device.c`'s
  `lvp_get_properties`, read Dec 19 on Android's Mesa mirror). So the `[gpu]` cases use 4×. For
  2× and 8× they check only that a texture is created exactly when the device says it supports
  the count; the null device covers both counts headless.

### Anti-aliasing: the baseline

Read on Dec 19 in each engine's current docs: Unreal 5's [anti-aliasing and upscaling](https://dev.epicgames.com/documentation/unreal-engine/anti-aliasing-and-upscaling-in-unreal-engine)
and [forward shading renderer](https://dev.epicgames.com/documentation/unreal-engine/forward-shading-renderer-in-unreal-engine)
pages, Unity 6 URP's [anti-aliasing](https://docs.unity3d.com/6000.1/Documentation/Manual/urp/anti-aliasing.html)
page, and Godot's [3D antialiasing](https://docs.godotengine.org/en/latest/tutorials/3d/3d_antialiasing.html) page.

| Engine | Methods | What its docs recommend |
|---|---|---|
| Unreal | TSR, TAAU, FXAA, and MSAA with the forward renderer only. | TAA in most cases, because it removes geometric and specular aliasing; MSAA for VR. MSAA cost about 25% more GPU time than TAA in Epic's tests, and turns off SSR, SSAO and contact shadows. Masked materials get alpha-to-coverage. |
| Unity URP | MSAA on the pipeline asset; FXAA, SMAA and TAA per camera. | MSAA is best on triangle edges but misses specular and texture aliasing. TAA cannot be combined with MSAA. FXAA is the cheapest, for mobile. |
| Godot 4 | MSAA, TAA, FSR2, FXAA, SMAA 1x, supersampling, and a roughness limiter. | TAA for photorealistic art; MSAA for stylized art and competitive games. Alpha antialiasing needs MSAA, because it is alpha-to-coverage. |

TechEngine takes Unity's split (MSAA or TAA, never both) and Unreal's and Godot's
alpha-to-coverage. It keeps screen-space effects under MSAA, which Unreal gives up.

### TAA: where motion comes from

Decided on Dec 22, ahead of the TAA Design card (`S15-D3`), which settles the rest. Nothing is built.

```mermaid
flowchart LR
    F["Forward pass<br/>jittered"] --> D["Depth"]
    D --> C["Camera motion<br/>full screen, from depth"]
    C --> O["Moving objects<br/>drawn again"]
    O --> R["TAA resolve"]
    H["History<br/>one per view"] --> R
```

- **The resolve reads only a motion texture,** so where the motion comes from can change later
  without touching it.
- **An object's motion needs the worlds of the last drawn frame,** matched by `Entity`.
  `PacketHistory` holds the last two simulation packets, which is not the same thing. An entity
  with no world in the last frame uses its current one, so it starts with no motion of its own.
- **Each view keeps its own history and previous view-projection,** because the editor draws two
  views with different cameras.
- **The moving objects' pass must produce the forward pass's exact depth,** or their edges
  flicker.
- **From E2b the interpolated worlds live on the GPU** (§ *Many objects: interpolation*), so last
  frame's worlds are last frame's buffer, and `S15-D3` matches instances to it there.
- **The history must be rescaled when the exposure changes,** because the sky and forward passes
  apply it before the final pass and a camera path can animate it.
- **The camera's motion must read depth after the forward pass,** and not after the depth pre-pass
  (S15-T17), because cut-outs skip the pre-pass (ADR-029 §4).

| Source | Where motion comes from |
|---|---|
| [Unity URP](https://docs.unity3d.com/6000.3/Documentation/Manual/urp/features/motion-vectors.html) | The camera's from depth in a full-screen pass, then a draw per moving or animated object. Opaque and cut-out materials only. |
| [[Paper#A Survey of Temporal Antialiasing Techniques]] | Positions rebuilt from depth; some engines store motion only for moving objects. |
| [Unreal](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/Engine/EVelocityOutputPass__Type) | A setting: during the depth pass, during the base pass, or after it. AMD's plugin guide says the base pass is the default from 5.1. |
| [Bevy](https://docs.rs/bevy_anti_alias/latest/bevy_anti_alias/taa/struct.TemporalAntiAliasing.html) | TAA requires a depth and a motion vector pre-pass. |

**These were read as search excerpts, not in full,** because the session could not open the pages.
The Design card reads them before it relies on them. Godot's method was not confirmed.

### Build notes

Mechanism sections land as the build cards are cut. Known build work:

- **The GL floor is enforced at startup** (S11-T2, #206). glad2 loads 4.6 core with
  `GL_ARB_bindless_texture` (`external/glad/include/glad/gl.h` records the command), and the
  window requests a 4.6 core context (`engine/platform/src/window/Window.cpp:63-64`). The render
  thread starts only if `meetsGlRequirements` passes
  (`engine/client/src/render/device/GlRenderDevice.cpp:681-687`). It takes what glad loaded as a
  `GlSupport` value and logs one error per missing requirement, so it is tested headless
  (`engine/client/tests/render/GlRequirementsTests.cpp`).
- **CI's software GL cannot meet the floor**, and only zink over lavapipe on Linux does,
  through an EGL context (ADR-028 § *Consequences*, S11-D1). On Linux the window uses EGL
  always, not only on CI, and the cases that draw or load GL are a `[gpu]` tier that CI runs on
  Linux only ([[ADR-008 - v2 build & testing baseline]]'s Nov 14 amendment, S11-D5).
- **The camera component** (S11-T5, #208, `4e05985`, merged Nov 16). `Camera` lives in
  `engine/core/include/TechEngine/core/components/Camera.hpp`. The field of view is in degrees, the
  exposure is EV100 (the frame is scaled by `1 / (1.2 * 2^EV100)`, default 0), `main` defaults
  to true, and near and far default to 0.1 and 1000. `findMainCamera` takes the caller's
  warn-once flag and clears it when it finds a camera, so each view keeps its own flag. These
  were the lane's calls, listed in #208; Miguel merged it with none reversed.
- **One main camera per scene** (S11-T4, #210; generalized by S13-T14, #282). `Camera::findMainCamera`
  (`engine/core/src/components/Camera.cpp`) calls `ComponentFlag::findFirst`, which finds, counts
  and sets any flagged component (`engine/core/include/TechEngine/core/scene/ComponentFlag.hpp`).
  The lookup counts set flags with a const query and walks the tree in order, through
  `Scene::getNextInTreeOrder` (S14-T9, #294), only when two or more tie, so a normal scene never
  walks. The inspector's `main` tick and the
  add-component command go through the registry record's flag functions
  (`apps/editor/src/edit/scene/InspectorCommands.cpp`), and `SceneAsset::read` warns on two
  ([[Editor - Design]] § *Decided*, *One flagged component per scene*).
- **GPU captures** go through Nsight, since RenderDoc cannot capture bindless GL (Miguel, v1).

## Open questions

- **The lighting's open questions** live in [[Lighting - Design]] § *Open questions*. S12-D6
  answered four that were here on Dec 8: the lit model's terms, how the sky image becomes
  lighting, whether lights are interpolated (yes, by `Entity`; the other cameras stay as
  extracted), and when GPU zones land (with the lit pass, ADR-013 §8 amended).
- **Orbit around the selection** for the scene view's camera. The fly camera and its focus are
  decided (§ *Decided*). Owner: T3's viewport tools.
- **TAA's mechanism.** Where motion comes from is decided (§ *TAA: where motion comes from*). Left:
  the jitter sequence; how the history is clamped; whether the grid and the shapes are drawn after
  the resolve, because they would smear in it; and when the history resets: on a resize, a change
  of the setting, or a camera cut, which is a `Camera::cutCount` or a main camera entity that
  differs from the last drawn frame's.
  Blended materials write no depth and no motion vector, so they will ghost. Owner: `S15-D3`.
- **How a developer's surface declares its values,** and how a Script sets one on a single
  entity. Owner: the surface shader card, alongside E11.
- **Whether developers may write lobes.** The seam is internal. Owner: a `/triage`.
- **An ordered pass list or a render graph.** E2 needs only the list; ADR-013 §8's GPU zones
  attach to each pass either way (amended 2026-12-08).

## References

- The packet path that replaced M4's snapshot (S11-T4, #210): `engine/client/src/render/`,
  `PacketMailbox.cpp`, `PacketHistory.cpp` and `FramePacketPool.cpp`.
- At `6836c87`, the copies ADR-028 removed were `SnapshotMailbox.cpp:6`, `:14` and
  `SnapshotHistory.cpp:17-29`, `:42`.
- The publish points: `engine/app/src/SimulationThread.cpp:189-192`, `:215-224`, `:236-239`.
