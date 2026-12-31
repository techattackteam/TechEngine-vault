# Content Pipeline: Design

> Living design doc. It turns a source file (glTF, FBX, OBJ) into runtime-form assets that the
> export packs unchanged. It is the hub for import work: plan and ground Story H from here.

**Module:** `core` (the model and mesh formats, the import block) · `apps/editor` (assimp, the
import, placement)
**Kind:** system
**Status:** the model is designed (2026-11-06, S10-D9) against engine `a67c4d4`. TEMesh v2,
materials per slot, the merged mesh and re-import are designed (2026-11-09, S10-D10) against
`ac594e4`, from [[Content Pipeline - Mesh Import Report]]. Textures are designed (2026-11-10,
S10-D11) against `ccece28`. assimp is in
the editor's build with only its glTF, FBX and OBJ importers (S10-T13, `cmake/deps.cmake`). The
model file and the import block are built, with write and read (S10-T14,
`engine/core/include/TechEngine/core/model/Model.hpp` and
`engine/core/include/TechEngine/core/assets/ImportBlock.hpp`). The import is built (S10-T15,
`apps/editor/src/assets/import/ModelImporter.hpp`). The placement is built (S10-T16,
`apps/editor/src/edit/scene/PlaceModelCommand.hpp`). TEMesh v2's file is built, with write and read
(S10-T17, `engine/core/include/TechEngine/core/mesh/Mesh.hpp`). Import writes the vertex streams
(S10-T19, `apps/editor/src/assets/import/MeshImporter.hpp`).

Six more cards are built, merged together in #203 (`25c93a4`, 2026-11-14). S11-T1 (#220,
2026-11-20) gave them their first windowed run: Sponza imported with its 69 images, re-imported
with its ids kept, placed as a model and as a merged mesh, and a real `.hdr` through *Import
image...*:

- **S10-T20, the merged mesh:** `apps/editor/src/assets/import/ModelImporter.hpp`, `MeshImporter.hpp`
  and `apps/editor/src/edit/scene/PlaceModelCommand.hpp`.
- **S10-T21, reload and re-import:** `ResourceCache::reload`
  (`engine/core/include/TechEngine/core/resources/ResourceCache.hpp`). Its re-import half was
  removed by S11-T17 (#224).
- **S10-T22, the texture file:** `engine/core/include/TechEngine/core/texture/Texture.hpp`.
- **S10-T23, the material file:** `engine/core/include/TechEngine/core/material/Material.hpp`,
  written up in [[Renderer - Design]] § *The material file*.
- **S10-T24, materials and textures at import:** `apps/editor/src/assets/import/MaterialImporter.hpp`,
  `TextureImporter.hpp` (encoding and the mip chain) and `ImageDecoder.hpp` (DDS decoding).
- **S10-T25, the sky image:** `apps/editor/src/assets/import/TextureImporter.hpp` (`importSky` and
  the `RGB9E5` packing), `ImageDecoder.hpp` and
  `apps/editor/src/edit/assets/ImportSkyCommand.hpp`.

The calls these cards took that no artifact had made are recorded in the *as built* subsections
below. The implementation took them, and #203 merged them with no review conversation. Miguel
accepted them as merged on 2026-11-14, with no reversal.

The asset browser is designed (2026-11-21, S11-D3) against `a4c65ce`, and nothing of it is built.
The same card removed re-import from the design: a create always writes a new copy
(§ *The asset browser*). S11-T17 (#224, 2026-11-21) removed the re-import code.

A create's progress is designed (S12-D5, 2026-12-08) against `eda496d0`, and built by S13-T7
(#274 `4992a1c5`; § *A create's progress as built*).

**ADRs:** [[ADR-025 - Content packs (.tepack and the runtime load path)]] §6 ·
[[ADR-024 - Resources (64-bit ids, value handles, async loads)]] §9 (amended 2026-11-09) ·
[[ADR-026 - Reference fields and scene-held acquires]] §2 §3 ·
[[ADR-027 - Editor threads, edit commands and play sessions]] §3 ·
[[ADR-028 - Render device seam and frame packets]] §5
**Product:** [[Content Pipeline - Brief]] · **Backlog:** [[Backlog]]

## Purpose

Import reads a source file once, in the editor, and writes the engine's own files: a model,
its meshes, its materials and its textures. Those files are already in runtime form, so
the export packs them as they are (ADR-025 §6) and the runtime never links assimp. A model
placed in a scene is a copy of the model's entities, with no link back to the model file.

## Decided

| What | Call | Ref |
|---|---|---|
| No links and no prefabs | A placed model is a copy. Changes in the scene reach neither the other copies nor the model file. | Miguel, 2026-11-06; [[Content Pipeline - Brief]] § *Decided* |
| TEModel is its own node table | Not a scene fragment. Placement builds the entities from the nodes. | Miguel, 2026-11-06; § *The model file* |
| An entity per mesh | A node with one mesh carries it. A node with several gets one child entity per mesh, because each source mesh has one material. This stays after TEMesh v2: a model never joins a node's meshes into slots. | Miguel, 2026-11-06; the children's names S11-T13 (#228), 2026-11-23; § *The model file* |
| A folder per import | Importing `Sponza.gltf` writes a `Sponza/` folder beside it: `Sponza.temodel`, then `Meshes/`, `Materials/` and `Textures/`. | Miguel, 2026-11-06 |
| Scale and up axis are baked at import | They are applied to the mesh vertices and the node transforms, so the settings never land on the placed root. A source root's own transform is kept. The create dialog sets them, and the root asset's import block records them. | Miguel, 2026-11-06; S10-T15 (#194), 2026-11-09; the dialog 2026-11-21 (S11-D3) |
| The import block | Every imported file (model, mesh, material, texture) carries one: the source path, the source key and the settings. Its type is in `core`; only the editor writes it; it ships in the packs inside every packed file and the runtime skips it. A `.temodel` itself is never packed, because the export packs only what a scene reaches and a placed copy does not reference its model. | S10-D9, 2026-11-06; § *The import block* |
| The import block's layout | A byte count first, so a reader can step over the block. The source key is an index and a name. Every block writes its settings, and the up axis is Y or Z. | Miguel, 2026-11-06 (S10-T14); § *The import block* |
| Import is editor-only, on the job system | assimp links into `apps/editor` alone. An import runs as a job and never blocks the editor's frame. | S10-D9, 2026-11-06 |
| The import's own calls | Ids, refusals, file names, FBX pivots and closing the editor during an import. | S10-T15 (#194), 2026-11-09; § *The import* |
| Placement is one edit command | Main sends it; the simulation thread builds the entities. | ADR-027 §3 |
| Placement reads the model by path | The command finds the record in the asset index and reads the `.temodel` through `FileAccess` on the simulation thread. The cache has no model loader, because a placed copy keeps nothing from the file. | S10-T16 (#196), 2026-11-10 |
| One bad mesh refuses the whole model | A mesh that is not a mesh, is a server asset or fails to load leaves the scene with no new entity. A mesh that loaded before the refusal stays a dependency of the scene until the scene is released. A mesh the asset index does not know is no longer a refusal: that node gets an empty mesh field and a warning, so a model still places after one of its meshes is deleted. | Miguel, 2026-11-10 (S10-T16); the unknown mesh 2026-11-21 (S11-D3), § *Deleting an asset* |
| The root is copied as stored | Placement adds no offset: the root keeps the transform the model stores for it. | Miguel, 2026-11-10 (S10-T16) |
| Placement waits for its meshes | It runs the cache's loading phase on the simulation thread, as an asset field set does. Loading over several frames waits for a measured stall ([[Backlog]] § *editor & tooling*). | S10-T16 (#196), 2026-11-10 |
| Each create writes its own materials | A create never shares or overwrites another copy's materials or textures, so an edit to one copy's material reaches no other copy. This replaces "materials are created once", which only re-import needed. | Miguel, 2026-11-21 (S11-D3); § *Creating from a source* |
| UV0 is stored as assimp gives it | V grows the same way for every format, and a tangent's `w` follows the stored UV0. A glTF bitangent runs against glTF's V, and assimp flips that V, so a glTF file's own `w` is kept as it is (S15-T1, #315; until then it was negated by mistake). Texture rows are stored top row first with no flip, and the renderer's geometry upload stores `1 - v`: see § *Texture rows and V*. | Miguel, 2026-11-11 (S10-T19); § *The import's streams*; S10-T24 (#203) |
| The import's stream calls | Flat normals when a file has none, no tangents without UV0, the `extensionsUsed` scanner, the scale refusal and the two importer classes. | Miguel, 2026-11-11 (S10-T19, #201); § *The import's streams* |
| TEMesh v2's own calls | Stream counts, unknown stream bits, empty slots and the loader's duplicates. | S10-T17 (#198), 2026-11-10; § *The mesh file* |
| TEMesh v2 is one mesh with slots | One vertex set, one index list, and one slot per source material: a name, a range of whole triangles and a default material. A model's mesh has one slot; a merged mesh has one per source material. | S10-D10, 2026-11-09; § *The mesh file* |
| The vertex streams | Positions, then a normal, a `vec4` tangent and UV0, each optional stream behind a presence flag. No second UV set: R7's baked LOD makes its own mesh, which carries its own. | S10-D10, 2026-11-09; § *The mesh file*; [[Content Pipeline - Mesh Import Report]] §7 |
| Tangents | The file's own tangents when it has them; otherwise MikkTSpace after the scale and up axis are baked, then re-indexed with meshoptimizer. assimp's `aiProcess_CalcTangentSpace` is not used, because it is not MikkTSpace. | S10-D10, 2026-11-09; [[Content Pipeline - Mesh Import Report]] §4 |
| A model node carries no materials | The mesh names its default material, so `MODEL_KIND` stays at version 1. | S10-D10, 2026-11-09 |
| Materials per slot | A `MeshRenderer` holds one material per mesh slot, no more and no fewer, each stored with its slot's name. Placement, and picking a mesh in the inspector, copy the mesh's defaults through the same rebuild that runs when a scene opens, over the entities they touch. After that the list is the entity's own. | Miguel, 2026-11-09; the rebuild 2026-11-10 (S10-T18); § *Materials per slot* |
| Slots match by name | When a mesh's slots change, a renderer's list is rebuilt in the mesh's order by slot name: a kept name keeps its material, a new slot takes the default, and a slot that is gone is dropped and logged. | Miguel, 2026-11-09; § *Materials per slot* |
| A slot list is walked, not bulk-copied | `Writer`, `Reader`, `ReferenceVisitor` and `FieldVisitor` visit a vector of references element by element. This refines [[Resources - Design]]'s Oct 24 row, whose point was that no live handle is bulk-copied. | Miguel, 2026-11-09 |
| The material type | S10-T23 (#203) defines `Material`, and `MeshRenderer.hpp` still only forward-declares it, so a slot holds an `AssetRef<Material>` without including the type. Both apps register the material loader, and the slot card's tests now load a real material. | Miguel, 2026-11-10 (S10-T18); S10-T23 (#203) |
| Slots under multi-select | The inspector shows slot rows only when every selected renderer has the same slot names in the same order. Otherwise it shows one read-only line saying that the materials differ. A row count that differs is flagged on the component's row, because each row's own mixed flag compares only the rows that both entities have. | Miguel, 2026-11-10 (S10-T18); § *Materials per slot* |
| The engine merges, not assimp | A merged mesh comes from the model walk: each node's world transform is baked into its meshes, triangles are flipped where the determinant is negative, and meshes are joined by material. `aiProcess_PreTransformVertices` is not used. | S10-D10, 2026-11-09; § *The merged mesh* |
| Refused at import | Quantized and meshopt-compressed glTF, as Draco already is, because assimp imports them as garbage positions. A scale that is not a finite number above zero, since S10-T19. The sky adds its own refusals (§ *The sky image as built*). | S10-D10, 2026-11-09; [[Content Pipeline - Mesh Import Report]] §5; S10-T19 (#201), 2026-11-11 |
| No re-import | A create always writes a new copy beside the earlier ones, so `Sponza.gltf` gives `Sponza/`, then `Sponza_1/`. A changed source is created again and placed again. The editor's re-import code is removed; `ResourceCache::reload` stays in `core` for the asset edit path. A shader asset is the one exception, re-imported in place since S12-T14 ([[Renderer - Design]] § *Decided*, *The shader asset*). This replaces S10-D10's "re-import keeps every id" and "re-import reloads at once". | Miguel, 2026-11-21 (S11-D3); ADR-024 (amended 2026-11-21); § *Creating from a source* |
| The asset browser lists the assets folders | Every file and folder under the three sides, listed by the simulation thread in the asset index's own walk and published in the snapshot. No file watcher: *Refresh* re-lists. Only an engine file warns when it cannot be read. | S11-D3, 2026-11-21; Miguel, 2026-11-21 (S11-T19, #225); § *What the browser lists* |
| Two panes, breadcrumbs, a grid with a box | A folder tree and the open folder's tiles, each with a drawn badge for its kind. Ctrl, Shift and box selection on the grid. The open folder is remembered in the layout, and a folder that is gone opens its closest listed ancestor. | Miguel, 2026-11-21 (S11-D3); the badge and the open folder 2026-11-21 (S11-T20); § *The browser panel* |
| Each create kind is a creator | One `AssetCreator` class per kind, listed by the panel, behind one shared dialog with a typed name. Model, mesh and sky names are typed too. | Miguel, 2026-11-23 (S11-T21); § *Creators* |
| A create reports its steps | Every model, mesh and sky create is a background task: its toast says what it reads or writes, and its bar moves as the work is done. The importers report; the board, the toasts and the window are the editor's ([[Editor - Design]] § *Background tasks*). | Miguel, 2026-12-08 (S12-D5); § *A create's progress* |
| The browser drags to three targets | The scene view and the hierarchy place a model or mesh; an inspector asset field takes an asset of its type. | Miguel, 2026-11-21 (S11-D3); § *Dragging from the browser* |
| Delete is permanent, after a warning | The warning lists every file that names the asset. A reference to an asset no file holds loads as absent, with a warning. | Miguel, 2026-11-21 (S11-D3); built by S11-T24 (#239), § *Deleting an asset as built*; [[Resources - Design]] § *Decided* |
| The texture file | A `.tetexture` holds one 2D image in its GPU format, with every mip, its wrap and its filter. No ADR: a wrong format costs a version bump and a re-import. | S10-D11, 2026-11-10; § *The texture file* |
| A file per image, purpose and sampler | An image shared by many materials for one purpose is written once. Used for two purposes or with two samplers, it is written twice. | S10-D11, 2026-11-10; § *Texture import* |
| A format per purpose | Base color and emissive are BC7 sRGB, the packed ORM is BC7 linear, a normal map is BC5, and the sky is uncompressed `RGB9E5`. | S10-D11, 2026-11-10; § *Texture import* |
| One packed ORM | When occlusion and metallic-roughness are separate images, import packs them into one texture, so the material keeps ADR-029 §7's four. | S10-D11, 2026-11-10 |
| Roughness from the normal map | An ORM drawn with a normal map holds, in its mips, the bumps that the normal map's mips average away, so there is one ORM per normal map, roughness factor and normal scale. The factor is baked in, and the material is written with a factor of 1. | Miguel, Dec 21 (S14-T23 `/card-start`); § *Roughness from the normal map* |
| One path for every image | Every source is decoded and encoded again, a DDS included, and every mip is built at import. | S10-D11, 2026-11-10 |
| Embedded images | PNG and JPEG stored inside a `.glb` or an FBX are imported like files beside it. Raw-pixel ones are refused. | Miguel, 2026-11-10; [[Content Pipeline - Brief]] |
| The sky is imported on its own | A Radiance `.hdr`, through its own menu entry, not through a model. | `/triage`, 2026-11-10; § *The sky image* |
| Mesh bounds | One box per material slot, stored in the mesh file and written at import, so no load walks the vertices; the mesh's box is their union. A draw is one slot, so either per-draw or per-instance culling can use them. TEMesh goes to version 3; the committed meshes are rewritten in place with their ids kept, as at version 2 (§ *The mesh file as built*). Built in #318 (`709ce1d1`): § *Mesh bounds as built*. | Miguel, 2026-12-29 (S14-D3; one box per slot at Sprint 15's planning). Card `S15-T2` |
| Bistro stays out of the engine repository | The large scenes, Bistro and Intel's new Sponza, live in a project of their own, the private `TechEngine-scenes` repository, as the editor imported them. It is cloned beside the engine and opened by passing its folder to the editor. The dev project stays in the engine repository, because every commit that changed it so far also changed code. A new asset format version has to be applied to the scenes project separately. | Miguel, 2026-12-29 (S14-D3); its own project 2026-12-31 |
| New dependencies | MikkTSpace and meshoptimizer (2026-11-09); stb_image, bcdec and bc7enc_rdo, its `rgbcx` and scalar `bc7enc` with no ispc (2026-11-10). Each is pinned in `cmake/deps.cmake` and linked by the editor alone, as assimp is. No ADR. | Miguel, 2026-11-09 and 2026-11-10 |

## The model file

A `.temodel` is a binary blob with its own `BlobKind`, like the mesh and the scene. It holds:

- **Its id, straight after the header**, as in the mesh and the scene, because the editor's
  asset index reads only the first 16 bytes (`ASSET_PREFIX_SIZE` in
  `apps/editor/src/assets/index/AssetIndex.cpp`).
- **The import block** (§ below), whose settings are the scale and up axis.
- **A node list in parent-first order**, so a node's parent is always earlier. Each node has a
  name, its parent's index (none for the root), a local translation, rotation and scale, and
  an optional mesh reference. Materials come from the mesh (§ *Materials per slot*).
- **A split node's children are named after their material.** Each child takes its mesh's slot
  name, so an unnamed material gives `Slot <index>`, and a repeat among that node's children gets
  `_1`, `_2` by the same rule as a merged mesh's slots (`ModelImporter::uniqueName`). Every other
  node keeps its source name. S11-T13 (#228), 2026-11-23.
- **Exactly one root, always named after the file.** A source with several top-level nodes gets
  a new root. A lone top-level node is the root: it keeps its transform and loses its name,
  because assimp gives no way to tell a root it added (`ROOT`, `RootNode`) from a real one.

Placing a model walks the list once and creates an entity per node, with `Name`, `Transform`,
`Hierarchy` and, where the node has a mesh, `MeshRenderer`. The new root goes at the scene's
root, with the transform the model stores for it. Entity ids are fresh; the model file is not
referenced by the result.

The meshes are shared, not copied: every placed copy points at the same mesh ids.

The editor's asset index learns the model's kind (`apps/editor/src/assets/index/AssetIndex.cpp:55`).

## The import block

The block records what each file was made from. It answers [[Resources - Design]]'s former open
question, sidecar or registry: neither, the data lives inside each file.

- **Byte count:** a `u32` count of the bytes that follow, so a reader that does not need the
  block steps over it without parsing it. A count that does not match the fields is refused.
- **Source path:** the source file, relative to the project.
- **Source key:** what the file was made from inside the source: a `u32` index into assimp's
  array and the name there. The root asset's key is empty, index 0 with no name.
- **Settings:** scale and up axis, where the up axis is Y or Z. Every block writes them, so
  the layout never branches; files other than the root asset carry the defaults, scale 1 and
  Y up.

The type is in `core` because the runtime must step over it when it reads a packed file. Only
the editor fills it in.

## The import

Built by S10-T15 (#194): `ModelImporter::importFile` in `apps/editor/src/assets/import/ModelImporter.cpp`
since S10-T19 (#201), run as a job by `ImportModelCommand` in `apps/editor/src/edit/assets/`. These
calls came from the card, not the design above.

- **Ids are drawn on the worker** by `randomResourceId()`, because the job needs them before it
  writes a file and the asset index belongs to the simulation thread. The job then submits
  `RefreshAssetsCommand`, which rebuilds the index from disk and drops an id that is already
  taken as a duplicate (§ *What the browser lists as built*).
- **Refusals** are `ProjectError` codes: `SourceUnreadable`, `SourceHasNoMeshes` (a model with no
  triangle mesh places nothing visible), and since S10-T19 `SourceCompressed` and
  `InvalidImportScale`. A failed import leaves no folder behind, the one it claimed included. A
  taken folder name is not a refusal since S11-T18 (§ *Creating from a source*). The codes added
  since by S10-T24 and S10-T25 (#203) are named where they are used: § *Texture inputs as built*
  and § *The sky image as built*.
- **Every triangle mesh is written**, even one that no node uses. Points and lines are skipped.
- **Mesh file names** keep ASCII letters, digits, space, `.`, `_` and `-`. A clash, compared
  without case because Windows treats `Part_A` and `part_a` as one file, gets `_1`, `_2`.
- **FBX pivots are off** (`AI_CONFIG_IMPORT_FBX_PRESERVE_PIVOTS`). With them on, every FBX node
  arrives as a chain of pivot helper nodes.
- **The request carries the `Side`**, instead of deriving it from the path, which would hardcode
  the assets root a second time.
- **Each mesh carries its key and one slot** since S10-T17 (#198): the source path, assimp's
  mesh index and name, and the default settings, then one slot over all its indices, named after
  its material or `Slot <material index>`. The import writes through `Mesh::write`, so it could
  not keep writing meshes without a slot once the reader refused them.
- **Closing cancels every create, then waits for it**, in `EditorApp::shutdown()` and in the
  destructor (S13-T9, #285). A create stops at its next report, so a large import holds the close
  for at most the assimp read in progress (§ *A create's progress*).

### The import's streams

Built by S10-T19 (#201). Miguel took these calls at the card's start, on Nov 11:

- **Two importers.** `ModelImporter` walks the scene, names the files and writes them;
  `MeshImporter` turns one `aiMesh` into a baked `Mesh`, so a later mesh-only import reuses it.
  Such an import must pass the same assimp steps (`IMPORT_STEPS` in `ModelImporter.cpp`), or a mesh
  without normals comes back with none, and must set the slot itself, since its name comes from the
  scene's materials.
- **Normals.** A file's own are kept. A mesh with none gets flat normals from
  `aiProcess_GenNormals`, as glTF requires. They are turned by the up axis, never scaled, and
  normalized.
- **UV0 and `w`.** UV0 is stored as assimp gives it, and `cross(n, t.xyz) * w` points the way V
  grows in it, toward the top of the picture, where a normal map's green points. A file tangent's
  `w` is the sign of `dot(cross(n, t), b)` with assimp's bitangent, for every format. In glTF that
  bitangent runs against glTF's V, and assimp flips the V (`glTF2Importer.cpp:644`), so nothing is
  negated. S15-T1 measured it on `Sponza.gltf`: 261,850 triangles against glTF's V and 84 along it.
  The test that a generated and a file tangent agree, on a quad and on one with mirrored UVs, holds
  this.
- **No UV0, no tangents.** MikkTSpace needs UVs, and a normal map cannot be sampled without them,
  so the stream is left out and the upload fills its default.
- **MikkTSpace runs after the bake**, then `meshopt_generateVertexRemapMulti` welds the corners
  again, merging two only when all four streams match bit for bit.
- **The scale is refused** unless it is a finite number above zero, so the model's bake is always a
  rotation and a positive uniform scale: no winding or `w` flips there. The merged bake applies the
  determinant rule below (§ *The merged mesh as built*).
- **The extension check** is a small scanner, not a JSON parser, because the editor links none. It
  reads the `extensionsUsed` key, in a `.glb`'s JSON chunk too, and refuses `KHR_mesh_quantization`,
  `EXT_meshopt_compression` (what gltfpack writes) and `KHR_meshopt_compression`. It reads the whole
  file, so a large `.glb` is read twice ([[Backlog]] § *editor & tooling*).

## The mesh file

TEMesh is `MESH_KIND` at version 3 since S15-T2 (#318), and the reader refuses every older version.
Version 3 added only the box at the end of each slot's record (§ *Mesh bounds as built*). In order:

- **Its id, straight after the header**, as in the model, for the asset index's 16-byte read.
- **The import block.** A model's mesh keys on its index in assimp's mesh array and its name,
  with the default settings. A merged mesh is the root asset: an empty key and the real settings.
- **Stream flags:** a `u32` with one bit per optional stream: normal, tangent, UV0. Positions and
  indices are always present. An absent stream costs no bytes, and the upload fills defaults. A
  later stream (UV1, colours, skin weights) is a new bit, not a new version.
- **The streams**, each one value per vertex: positions `float3`, normals `float3`, tangents
  `float4` whose `w` is the bitangent's sign (±1, against UV0 as stored; § *The import's
  streams*), and UV0 `float2`. They stay
  unpacked until a measurement asks otherwise ([[Renderer - Design]] § *Geometry buffers*).
- **The indices**, `u32`, whole triangles.
- **The slots**, at least one: a name, a first index, an index count and a default material id.
  The ranges cover the indices in order, with no gap and no overlap, and each holds whole
  triangles. A slot with no source name is named `Slot <material index>`.

The loader lists each non-null default material as a dependency, so a slot that no renderer
entry covers still draws (§ *Materials per slot*). Since S10-T24 (#203) import writes each
slot's default as the id of the material it wrote for that source material. The id is null only
where the mesh's material index names no source material.

**Tangents and a baked transform.** For a baked matrix `M`, normals take the inverse transpose,
tangents take `M`, and `w` is multiplied by the sign of `det(M)`, because a mirror flips the
bitangent. A Z-up swap written as an axis swap has a negative determinant; written as a rotation
it has none. MikkTSpace returns one tangent per face corner, so the mesh is re-indexed after it.

### The mesh file as built

Built by S10-T17 (#198), in `engine/core/src/mesh/Mesh.cpp`. These calls came from the card:

- **Each optional stream keeps its `u32` count**, and read refuses one that is not the vertex
  count. It tests the flag, not the stream, so a set flag with no values is refused.
- **An unknown stream bit is refused** as `Malformed`, because a reader cannot know its size.
- **A slot with no indices is accepted.** The rule is only that the slots tile the indices in
  order, in whole triangles.
- **A default material is a `ResourceId`**, and it stays one now that the material type exists
  (S10-T23, #203). `MeshSlot` keeps the bare id, and the loader lists it as a dependency
  (`engine/core/src/mesh/Mesh.cpp:175`).
- **The loader lists a material once per slot** that names it, without removing duplicates. The
  cache counts references, so a duplicate costs one more count.
- **The committed version 1 meshes were rewritten in place**, with their ids kept, because
  `Startup.tescene` names all 103 Sponza meshes. Their keys come from the raw mesh names that
  `Sponza.temodel` stores. S10-T19 (#201) then imported Sponza again from scratch, with new ids
  and a new `Startup.tescene`.
- **S15-T1 (#315) rewrote the tangents' `w` in the 102 Sponza meshes that have file tangents**, in
  place, with their ids kept. The version stayed at 2, so a mesh with file tangents that another
  project imported before #315 still loads and draws its bumps upside down until it is created
  again. Version 3 refuses it.

### Mesh bounds as built

Built by S15-T2 (#318, `709ce1d1`, Dec 30). The calls below are the lane's, listed in the PR and
merged unchanged:

- **The box is `Bounds`**, a minimum and a maximum corner, in `engine/core/include/TechEngine/core/mesh/Bounds.hpp`.
  Each slot's record ends with its box, after the default material. `Mesh::getBounds` gives their union.
- **Import calls `Mesh::updateSlotBounds`** once the slots are final. It reads only the vertices that the
  slot's own indices name, so a vertex no triangle uses is in no box.
- **A slot with no indices has an empty box**, stored inside out (+infinity to -infinity), so a union needs
  no special case.
- **Read refuses a box its slot cannot have:** one that is empty, inside out, infinite or NaN on a slot with
  indices, or any other than the empty one on a slot without. A mesh built without the update fails to
  load, instead of being culled by mistake later.
- **The 111 committed meshes** changed only in their version number and their new box.

## Materials per slot

`MeshRenderer` keeps its mesh and gains a list of slots, each a name and an
`AssetRef<Material>`. After a rebuild, the list has one entry per mesh slot, in the mesh's order.

- **Filled from the mesh.** Placement copies each mesh's default materials, so placement loads
  the meshes first. Picking another mesh in the inspector does the same.
- **Rebuilt by name** when the editor opens a scene, once its meshes are ready. The rebuild is not
  an undo step.
- **A slot with no entry draws with the mesh's default.** That covers a scene exported without
  being opened since its mesh's slots changed, which still holds its old list.
- **Editing a slot** in the inspector is an ordinary `AssetRef` edit (ADR-026 §4).

As built (S10-T18, #199): `Writer`, `Reader`, `ReferenceVisitor` and `FieldVisitor` walk a vector
of a visited type element by element, and a bare vector of `Entity` or `AssetRef` still fails to
compile (`engine/core/include/TechEngine/core/serialization/Writer.hpp:99`, `Reader.hpp:113`,
`ReferenceVisitor.hpp:39`, `FieldVisitor.hpp:128`). The rebuild is `MeshRenderer::rebuildSlots`
(`engine/core/src/components/MeshRenderer.cpp`), and the editor acquires each new default in
`apps/editor/src/edit/scene/MaterialSlotRebuild.cpp`.

From memory: Unity's renderer holds a full material array indexed by submesh, and Unreal's
component holds overrides by slot index, with the names on the mesh. This shape is Unity's full
list, matched by Unreal's slot names, so a reorder in the source never misplaces a material.

## The merged mesh

It reuses the model walk (S10-T15) instead of `aiProcess_PreTransformVertices`, whose flattening
path never fixes winding under a negative scale ([[Content Pipeline - Mesh Import Report]] §3).

- **Bake:** each mesh's vertices take its node's world matrix, with the tangent rule above.
  Where the determinant is negative, each triangle's winding is reversed.
- **Join by material**, one slot per source material, in material-index order. Instancing is
  lost: a mesh used by three nodes is copied three times.
- **Missing streams** take defaults: normals come from `aiProcess_GenSmoothNormals` before the
  walk, UV0 is zero, and a part with no UV0 gets the tangent `(1, 0, 0, 1)`.
- **`aiProcess_RemoveRedundantMaterials` stays off**, so editing one of two identical materials
  leaves the other alone.
- **Output:** `Sponza/Sponza.temesh` as the root asset, beside `Materials/`, with no `.temodel`.
  It is placed as one entity: `Name`, `Transform` and `MeshRenderer`.

### The merged mesh as built

Built by S10-T20 (#203). The implementation took these calls:

- **The walk is its own function.** `ModelImporter::readMergedParts` visits the nodes in the same
  order as `buildNodes`, so both modes see the meshes in one order. A mesh that no node uses is
  left out, because it has no world matrix. A model import still writes it.
- **The bake lives in `MeshImporter::read(source, world, out)`.** A negative determinant swaps
  each triangle's second and third corner. Normals take the cofactor matrix
  (`MeshImporter::normalMatrix`), which is also right for a matrix that flattens an axis, and
  tangents take the matrix itself, with `w` multiplied by the determinant's sign.
- **MikkTSpace runs once per part, before the join.** Two parts never share a vertex, so the
  merge needs no second welding pass.
- **A stream exists when any part has it** (`ModelImporter::joinParts`). A part without it takes
  the default: normal `(0, 1, 0)`, UV0 `(0, 0)`, tangent `(1, 0, 0, 1)`.
- **Parts are stable-sorted by material index** (`joinParts`), so the parts of one material
  keep their walk order. A material that no part uses gets no slot and no material file.
- **Two slots with one name get `_1`, `_2`** (`ModelImporter::uniqueName`), because a renderer's list is
  rebuilt by slot name and a clash would hand both slots one material.
- **Placing a mesh reuses placement.** `PlaceModelCommand::wrapMesh` turns a `.temesh` path into
  a model of one root node named after the file, with the default transform, so *Place model*
  takes either kind of path.

## The texture file

A `.tetexture` is `TEXTURE_KIND`, a binary blob like the mesh. In order:

- **Its id, straight after the header**, for the asset index's 16-byte read.
- **The import block**, with the default settings, because a texture has no settings of its own
  in E2.
- **The shape**, a `u8` that is always 2D in E2. A cube map later is a new value, not a new
  version.
- **The format:** `BC7_SRGB`, `BC7_UNORM`, `BC5_UNORM` or `RGB9E5`. Whether the data is sRGB is
  part of the format, so there is no colour space field. BC1 and BC6H can join later as values.
- **Width and height**, `u32` each, and **the mip count**, always the full chain down to 1×1.
- **The sampler:** wrap U and wrap V (repeat, clamp or mirror, as glTF has), and the filter
  (linear with trilinear mips, or nearest). It lives on the texture (ADR-029 §7), so a material
  holds one handle per input. Anisotropy is one renderer setting, not a texture field.
- **The mips, largest first**, each a `u32` byte count and its data. BC data comes in 4×4 blocks,
  so a level smaller than 4 pixels still takes one block.

The purpose (base color, normal and so on) is stored only in the source key, because the format
already says everything the renderer needs.

### The texture file as built

Built by S10-T22 (#203), in `engine/core/src/texture/Texture.cpp`. The implementation took these calls:

- **The mip count is written as a field**, after the size and before the sampler, and read
  refuses a count that is not `Texture::mipCount` for the size. So a file can never hold a
  partial chain.
- **Each mip's byte count must equal `Texture::mipByteSize`**, or read refuses the file as
  `Malformed`. A count larger than the bytes left is `Truncated`. Bytes after the last mip are
  `Malformed`.
- **Read refuses** an unknown shape, format, wrap or filter value, and a width or height of 0,
  each as `Malformed`.
- **`mipByteSize` returns `UINT64_MAX` when the size overflows 64 bits**, which no stored count
  can equal, so a huge size is refused without a special case.
- **A texture has no dependencies.** Its loader clears the list, and both apps register it
  (`apps/editor/src/EditorApp.cpp`, `apps/runtime/src/RuntimeApp.cpp`). The editor's asset index
  learns the kind in `apps/editor/src/assets/index/AssetIndex.cpp`.

## Texture rows and V

The renderer depends on this, so it is written down once, here.

- **Texture rows are stored top row first, with no vertical flip.** No decoder is asked to flip:
  stb_image keeps the file's order, `ImageDecoder::decodeDds` keeps the DDS order, and the mip
  builder and the encoders keep the row order they are given. A sky image is stored the same way.
- **UV0 is stored as assimp gives it** (§ *The import's streams*), and assimp flips glTF's V.
  So V is 0 at the bottom of the picture for every format, while row 0 of the texture is the top.
- **Import flips neither; the renderer's geometry upload stores `1 - v`** (S11-T8, #219), so a
  shader samples UV0 as it is. The upload keeps the tangent's `w`, because green points to the top
  of the picture whichever way V runs. It negated `w` until S15-T1 (#315), which turned the bumps of every
  generated tangent upside down. A texture that draws upside
  down means a path skipped that upload.
- **The sky has the same rule.** Its first row is the top of the picture.

[[Renderer - Design]] § *Decided* records the call as the row *Which way V runs*.

## Texture import

Import writes a model's textures into `Textures/` while it walks the materials, because a
texture's format follows the input that samples it. Rows are stored top row first, so read
§ *Texture rows and V* before sampling one.

| Input | Format | Mips |
|---|---|---|
| Base color, alpha included | `BC7_SRGB` | Built in linear float, then encoded back to sRGB |
| Occlusion, roughness, metallic | `BC7_UNORM` | Linear; the roughness also takes the normal map's lost bumps (§ *Roughness from the normal map*) |
| Normal | `BC5_UNORM`, its z rebuilt in the shader | Renormalized at every level |
| Emissive | `BC7_SRGB` | As base color |

- **Packing the ORM.** When the occlusion and metallic-roughness inputs name the same image, the
  texture is made from it. When they differ, import builds one image: red from occlusion, green
  and blue from metallic-roughness, after scaling the smaller image up to the larger one's size.
  With a normal map, the result also grows to that map's size when it is larger.
  A missing image's channels are 1, so the material's factor applies alone.
- **Decoding.** stb_image reads PNG, JPEG, TGA and HDR, from memory only. A DDS is read
  by import's own small reader, and its blocks are decoded with bcdec. Every image is then encoded
  again, so a DDS is compressed twice and loses a little quality.
- **Embedded images.** assimp keeps them in `aiScene::mTextures`, and `GetEmbeddedTexture` finds
  one from a material's texture path. One with `mHeight == 0` holds PNG or JPEG bytes and is
  decoded from memory. A raw-pixel one is refused with a log line, and the input stays empty.
- **Mips** are a 2×2 box filter of the level above.
- **Encoding.** bc7enc_rdo's `rgbcx` writes BC5 and its scalar `bc7enc` writes BC7, in plain C++.
  `RGB9E5` needs no encoder.
- **The source key's name** holds the image's path relative to the source, the purpose and the
  sampler, for example `Textures/wall.png#normal#repeat-linear`, so a key never depends on which
  material the walk reached first. An embedded image uses its own name when assimp has one,
  otherwise `*<index>`. A packed ORM names both images: `ao.png+mr.png#orm#repeat-linear`.
  With a normal map, its key goes on with that map, the roughness factor and the normal scale:
  `ao.png+mr.png#orm#repeat-linear#normal.png#0.5#1`.

**Known costs.** Cut-outs thin out in distant mips (Sponza's plants), because keeping the alpha
coverage needs the material's cutoff; that waits for a measured need. BC7 encoding at good
quality is slow, and no speed is measured ([[Content Pipeline - Mesh Import Report]] §6), so the
first Bistro import gives the brief's import time its number. S10-T24 (#203) encodes at
bc7enc's lowest search level, which trades quality for speed (§ *Encoding as built*).

### Roughness from the normal map

A normal map's smaller mips are renormalized, so the bumps they average away vanish and a rough
surface turns shiny with distance. Built by S14-T23 (#300, `TextureImporter::addLostNormalVariation`):

- **The formula.** With r the length of the averaged unit normals under a texel, 1/κ =
  (1 − r²) / (3r − r³), and the texel's roughness becomes (roughness⁴ + 2/κ)^(1/4), at most 1. It is
  Karis's fit of a von Mises-Fisher lobe
  ([part 3](https://graphicrants.blogspot.com/2018/05/normal-map-filtering-using-vmf-part-3.html)).
  A fit on four Sponza maps also gave a factor near 2. Mip 0 gets nothing.
- **Why the ORM's mips.** It costs nothing per frame, and Unreal, Godot and Filament's tool do the
  same. Unity HDRP stores the value beside the normal, which needs BC7 normals; on three Sponza maps
  those were 2 to 6 times less accurate than BC5. The price is one ORM per normal map: 24 for Sponza
  instead of 20.
- **The factor is baked in,** because a packed map can only lower a material's factor. In the
  Inspector, the factor of such a material can then only make it smoother.
- **No packed image in the source:** import makes an ORM only when the roughness factor is below 1,
  because a roughness of 1 cannot rise.
- **A normal map that cannot be read** adds nothing, but the factor is still baked in.
- **A normal map smaller than its ORM** gives approximate values ([[Known Issues]] D17).
- **Models imported before S14-T23** keep their old mips until they are imported again.

### Materials and textures as built

Built by S10-T24 (#203). The implementation took these calls:

- **The material file** itself is [[Renderer - Design]] § *The material file* (S10-T23, in
  review). The asset index and the runtime learned the kind in `AssetIndex.cpp` and
  `RuntimeApp.cpp`, and the editor registers the loader in `EditorApp.cpp`.
- **Planning is separate from writing.** `MaterialImporter::plan` turns the scene's materials
  into a `MaterialPlan` of material and texture outputs. `ModelImporter::assignOutputs` then
  gives each a path and an id, and `MaterialImporter::write` writes every texture and then every
  material.
- **Only a used material gets a file.** A material is planned when a written mesh, or a merged
  part, names it. A model import still writes every triangle mesh.
- **A texture that cannot be read is left out.** The import logs it, and the inputs that named
  it stay empty, so the material is still written. A `Textures/` folder that this call made and
  filled with nothing is removed again (`ModelImporter::writeMaterials`).
- **The root asset is written last**, after its materials and meshes, so a folder that holds a
  model or a merged mesh holds every file it names. A failed first import removes its folder.
- **A file name is the image's stem and the purpose**, such as `wall_normal`. A material with no
  name is `Material <index>` and an unnamed embedded image is `Texture <index>`, both made
  unique without regard to case. This is the fix v1's pointer-address names were owed (§ *Porting
  v1's import*): the key's name stays empty and its index is the material's index.
- **Material values come from `MaterialImporter::readValues`.** A value the source lacks keeps the
  file's default, except metallic, which is 0, because a source with no metallic factor is not
  glTF. Base color falls back to the diffuse color and its opacity. The emissive factor is
  multiplied by the emissive intensity. Cut-out and blended come from glTF's alpha mode only.
- **The records come back in a fixed order.** A model import lists the model, the meshes, the
  textures and the materials. A merged import lists the mesh first, then the textures and the
  materials.

### Texture inputs as built

Also S10-T24 (#203), in `MaterialImporter.cpp`, `ImageDecoder.cpp` and `TextureImporter.cpp`:

- **Base color falls back to the diffuse texture.** Occlusion is glTF's lightmap slot for a glTF
  source and assimp's ambient-occlusion slot for any other, because another format's lightmap is
  baked lighting.
- **The ORM is packed only from glTF's shared image.** Separate grey metalness and roughness
  images from another format are logged and not imported. When occlusion and metallic-roughness
  use two samplers, the packed texture takes the metallic-roughness one and the import logs it.
- **The sampler** takes its wraps from the source's mapping modes, with decal read as clamp. The
  filter is nearest only when glTF's magnify filter says nearest. The minify filter is ignored.
- **An image path** is resolved against the source's folder by `MaterialImporter::imagePath`,
  with `.` and `..` followed and glTF's `%XX` escapes decoded. An absolute path, or one that
  climbs above the project's mount, is refused, and the texture is left out.
- **A DDS file** is decoded by `ImageDecoder::decodeDds`: BC1, BC2, BC3, BC5 and BC7 from either
  header kind, and 32-bit RGBA or BGRA, the largest level of the first image only. A side above
  16384 pixels is `ImageUnreadable`.
  It converts no color, so an sRGB DDS format is read as stored, and a BC5 image has its blue
  rebuilt as a unit normal's z. Another format is `UnsupportedDdsFormat`, and a damaged file is
  `ImageUnreadable`.
- **An embedded image with raw pixels** is logged as `UnsupportedImageType`, and the texture is
  left out. A Radiance image used as a model texture is tone-mapped to 8 bits
  by stb_image, which is no use as a sky.
- **The mip builder** halves each side and averages 2×2 texels. An odd side loses its last row or
  column, and a normal map is normalized again at every level (a zero vector becomes `(0, 0, 1)`).

### Encoding as built

Also S10-T24 (#203), in `apps/editor/src/assets/import/TextureImporter.cpp`:

- **The top level is encoded from the source's own bytes.** Only the levels below it go through
  linear float and back, so the largest level never takes that round trip's rounding.
- **BC7 uses bc7enc's lowest search level** (`BC7_UBER_LEVEL`) with all 16 partitions, and the
  packed ORM uses linear weights. A level smaller than a block repeats its edge texels.
- **Both encoders fill global tables on first use**, so `TextureImporter::encode` guards them
  with `std::call_once`.
- **Packing scales both images bilinearly** to the larger width and the larger height, and a
  missing image's channels are 255 (`TextureImporter::packOcclusionRoughnessMetallic`).
- **The new libraries are pinned in `cmake/deps.cmake`.** stb is compiled with only its PNG, JPEG,
  TGA and HDR decoders and no file input. bcdec is header-only. Only `bc7enc.cpp` and `rgbcx.cpp`
  of bc7enc_rdo are built, as `TechEngineBc7Enc`, so no ispc is involved.

## The sky image

The sky has no model file, so an *Import image* menu entry with a typed path imports it, like
*Place model*, until the asset browser exists. It writes one `.tetexture` beside the source and
named after it: `Sky.hdr` gives `Sky.tetexture`, with no folder, because there is one output.
It is the root asset, so its key is empty.

Its format is `RGB9E5`, a core GL format that the renderer samples as it is. A 4096×2048 sky with
its mips takes about 43 MB, against about 11 MB in BC6H. BC6H joins as a format value if
memory asks for it, with no version bump.

How the image becomes the sky's lighting (filtered levels for rough reflections, and the diffuse
light) is the renderer's ([[Renderer - Design]] § *Open questions*).

### The sky image as built

Built by S10-T25 (#203), in `apps/editor/src/assets/import/TextureImporter.cpp`. The implementation took these calls:

- **Only a `.hdr` file is imported.** Any other extension is `UnsupportedImageType`. A source
  outside `assets/common`, `assets/client` or `assets/server` is `SourceNotInAssets`, because the
  record's side comes from that folder (`AssetPaths::sideOf`). A file stb_image cannot read
  is `ImageUnreadable`. The output takes the next free name since S11-T18
  (§ *Creating from a source*).
- **The sampler is repeat in U, clamp in V and linear** (`SKY_SAMPLER`), because a lat-long sky
  wraps around in longitude and ends at the poles.
- **The image is decoded as float and packed per channel.** Alpha is dropped. A negative or NaN
  channel becomes 0, and one above 65408 becomes 65408 (`TextureImporter::packRgb9E5`), the
  largest value `RGB9E5` holds.
- **The mips come from `TextureImporter::buildMipChain`** on the float image, so a sky whose side
  is odd loses a row or column at that level, as any texture does.
- **The key is empty.** The import block holds only the source path and the default settings.
- **The entry is the browser's *Create sky...*** (`SkyCreator`, § *Creators*), which submits
  `ImportSkyCommand`. The File menu's *Import image...* went with S11-T21.

## The asset browser

Designed by S11-D3 on 2026-11-21 against engine `a4c65ce`. It replaced the startup import and
the File menu's *Place model...* and *Import image...* entries, which S11-T21 (#230) removed, as
S11-T17 (#224) removed *Re-import...*. Baseline:
Unity's Project window and Unreal's Content Browser both have a folder tree beside a grid, a
path bar, box selection and drags into the scene and onto fields (from memory). Both also keep
re-import, which this design drops (§ *Creating from a source*).

### What the browser lists

- **Every file and folder under `assets/common`, `assets/client` and `assets/server`.** The three
  sides are the tree's top level, because an asset's side comes from its folder
  (`AssetPaths::sideOf`).
- **Each file has a kind.** An indexed asset takes its type tag and id from the asset index. A
  source takes its kind from its extension: `.gltf`, `.glb`, `.fbx` and `.obj` are model sources,
  and `.hdr` is a sky source. Any other file is listed with no entry of its own in the menu.
- **The simulation thread lists the folders inside the asset index**, in the same walk that
  indexes them, and publishes the listing in the editor snapshot with a revision, beside the
  index's copy. Main never lists folders, so a slow disk never stalls a frame. Miguel, Nov 21
  (S11-T19): one walk, not a second one beside the index.
- **It is listed again after every change the editor makes** (a create finishes, a delete
  applies) and on *Refresh*. There is no file watcher, so a file copied in from outside shows
  after *Refresh*. The asset index is rebuilt with it. A refresh replaces the whole index, so a
  delete ends with a refresh and the index has no `remove` (§ *Deleting an asset as built*).
- **Only an engine file warns.** A file that cannot be read as an asset is logged only when its
  extension is an engine one (`.tescene`, `.temesh`, `.temodel`, `.tetexture`, `.tematerial`).
  Every other file is skipped quietly, but is still read by its magic, so a renamed asset is still
  indexed. Miguel, Nov 21 (S11-T19): a list of quiet source and image extensions still left
  Sponza's `.bin`, the `.md` files, `.gitkeep` and the shaders warning on every rebuild.

### What the browser lists as built

Built by S11-T19 (#225), in `apps/editor/src/assets/index/AssetIndex.cpp:94`. The implementation took
these calls:

- **`ListedEntry` is the listing's row** (`AssetIndex.hpp:37`): a path, a side, a `ListedKind`
  (Folder, Asset, ModelSource, SkySource, Other), and an id and type tag only on an Asset entry.
  It is not an `AssetRecord`, because a record promises a valid, unique id. The listing is sorted
  by path. The three side folders are not entries.
- **A source is never read.** It takes its kind from its extension without case (`:319`), and a
  file the index drops (a duplicate or a null id) is listed as Other.
- **A failed build keeps the last good one.** Records, listing and revision are replaced together
  only when every side was listed, so a refresh after a side folder is deleted changes nothing
  and logs a warning (`RefreshAssetsCommand.cpp:12`).
- **A create ends with `RefreshAssetsCommand`**, which replaced `RegisterImportedAssetsCommand`.
  An imported id that is already taken is now dropped with the old file as a duplicate, instead
  of the old file being kept. The startup's `EditorApp::createAsset` rebuilds too
  (`EditorApp.cpp:716`), so `AssetIndex::add` has no caller outside tests.
- **`FileAccess::list` leaves out `.tewrite` temporaries** (`FileAccess.cpp:27`), so a refresh
  during another create never indexes a half-written file.
- **Every publish copies the whole listing**, as it copies the index. It is unmeasured
  ([[Backlog]] § *editor & tooling*).

### The browser panel

- **Two panes.** The left pane is the folder tree, folders only. The right pane is the open
  folder as a grid of tiles, each a badge for its kind and the file name. Folders come first, then
  files, each sorted by name without case.
- **The badge is drawn**, with ImGui's draw list: a folder shape, or a colored box with a short
  label such as MODEL, MESH or TEX. The editor has no icon font or images, so icons and thumbnails
  wait (§ *Future features*). Miguel, Nov 21 (S11-T20).
- **Breadcrumbs** above the grid name each folder from the side down to the open one. A click on
  one opens that folder.
- **A click on a tree node opens its folder, and so does a double-click on a folder tile.** A
  double-click on a `.temodel` or `.temesh` places one copy, as *Place in scene* does (Miguel,
  2026-11-23). A double-click on a `.tescene` opens it ([[Editor - Design]] § *Opening a
  scene*, S14-D4). A double-click on any other file does nothing yet.
- **The default layout** docks the browser at the bottom, as a tab beside the console.
- **The open folder and the selection belong to main.** The folder is never sent. Since S14-T12
  (#308) the panel also sends the selected assets through `SelectAssetsCommand`, so the Inspector can
  show one, and selecting an entity clears the browser's selection ([[Editor - Design]] § *Decided*,
  *One selection, entities or assets*).
- **The open folder is remembered between launches.** An ImGui settings handler saves it in
  `layout.ini`, so it is read and written with the layout. The first launch, and a remembered
  folder under no side, open `assets/client`. Miguel, Nov 21 (S11-T20).
- **A folder that is gone** after a refresh, or since the last launch, opens its closest ancestor
  that is still listed, down to its side folder. Selected paths that are gone are dropped. The
  check waits for the first listing, so a remembered folder is not lost to an empty snapshot.
  Miguel, Nov 21 (S11-T20).
- **The index publishes the side folders.** The listing leaves them out, so the snapshot carries
  their paths beside it, for the tree's top level and the breadcrumbs of an empty side. Miguel,
  Nov 21 (S11-T20).
- **Selection** is ImGui's `BeginMultiSelect` over the tiles with
  `ImGuiMultiSelectFlags_BoxSelect2d`: Ctrl and Shift clicks and a box drag. The hierarchy has no
  box ([[Editor - Design]] § *Decided*); the grid has one because its tiles sit in two
  dimensions. The selection holds paths and is cleared when the open folder changes. A
  right-click keeps ImGui's rule, as in the hierarchy: an unselected tile is selected alone, a
  selected one keeps the set.

### The browser panel as built

Built by S11-T20 (#227), in `apps/editor/src/ui/panels/AssetBrowserPanel.cpp`, with the folder
queries on the snapshot (`apps/editor/src/edit/snapshot/EditorSnapshot.cpp:292`, `:329`, `:353`). The
implementation took these calls:

- **The layout and the look are v1's `ContentBrowserPanel`** (tag `v1-reference`), at Miguel's
  call: a resizable two-column table with a 250 px tree, and 64 px tiles with up to three wrapped
  lines of name, cut with "..." and a tooltip. The highlight takes the editor theme's colors.
- **The tile's Selectable draws its highlight**, with the tile's rounding and without ImGui's
  half-spacing pad, so ImGui's nav outline sits on the highlight's edge. A fill the tile painted
  itself covered that outline, and a selected tile looked smaller than a hovered one (S11-T22,
  #235).
- **The grid is its own child window**, because multi-select scopes its box and its click on
  empty space to the current window. A double-click opens its folder only after
  `EndMultiSelect` (`AssetBrowserPanel.cpp:312`).
- **A click on empty space also clears ImGui's nav id** (`:261-267`). The click clears the
  selection, but ImGui keeps its nav outline on the last tile clicked and always draws it in a
  multi-select, so that tile still looked selected (S11-T22, #234).
- **A folder's children are found by their parent path.** The listing is sorted byte by byte, so
  `Sponza-old` sorts between `Sponza` and `Sponza/Meshes`, and a subtree is not one run.
- **The open folder is checked only on a new listing revision** (`:115`). Opening the folder that
  is already open keeps the selection, and a change marks the layout for saving.
- **Every frame measures each tile's name and scans the listing once per tree node.** Unmeasured
  ([[Backlog]] § *editor & tooling*).

### The context menu

| Selection | Entries |
|---|---|
| One model source | *Create model...*, *Create mesh...* |
| One `.hdr` | *Create sky...* |
| Any `.temodel` or `.temesh` tiles | *Place in scene*, one copy of each |
| Any files or folders | *Delete...* |
| Empty space in the grid | *Create folder...*, *Create material...* and *Create scene...* (both client and common only), *Refresh* |

*Create mesh* is today's `ImportMode::MergedMesh`, and *Create model* is `ImportMode::Model`.

### The context menu as built

Built by S11-T21 (#230), in `apps/editor/src/ui/panels/AssetBrowserPanel.cpp`. The implementation
took these calls:

- **The grid's menu is drawn before `EndMultiSelect`.** `EndMultiSelect` counts a popup as part
  of the grid, so a menu drawn after it saw a click on an entry as a click in empty space, which
  started a box select and swallowed the click.
- **The create dialog's "Writes" line is worked out every frame** from the text the name field
  shows (`TextEditField::getText`), so it follows each key and a refresh behind the dialog. The
  name that is sent is the one committed when the edit ends, which a click on *Create* does first.
- **A material and a folder are created on the simulation thread**, by `CreateMaterialCommand`
  and `CreateFolderCommand`, with no job; a model, mesh or sky stays a job.

### Creators

Miguel, 2026-11-23 (S11-T21): more kinds of asset will be created from the browser (physics, AI,
audio), so each kind is a class of its own. Baseline: Unreal gives each asset type a `UFactory`
that the Content Browser's *Add* menu lists, and Unity marks a type with `[CreateAssetMenu]`
(from memory).

- **One `AssetCreator` per kind** (`apps/editor/src/ui/creators/AssetCreator.hpp`): its menu
  label, which selections it accepts, its default name, its output path, its own settings
  widgets, and the command it submits. The panel lists the creators in menu order, and a new kind
  is one new class added to that list.
- **The dialog is shared.** It owns the name field and the "Writes" line, and draws the creator's
  settings below them. A creator holds only what its settings add, such as a model's scale.
- **This replaced a `std::variant` of request types**, which assumed every create had a source
  file and stopped fitting at the first create from nothing.

### Creating from a source

Miguel, 2026-11-21: "it does not matter if there is already another model or mesh from that
source it will create a new one."

- **The dialog** takes a typed name, which starts as the source's own name, and sets the scale
  and the up axis. It shows the first free output for that name, recomputed when the name
  changes. The job takes its name when it runs, so another create may take the shown one first
  (Miguel, 2026-11-23, replacing a name that was only shown).
- **The output sits beside the source.** A typed name replaces the source's name, so `Sponza.gltf`
  named `Atrium` writes `Atrium/Atrium.temodel` with the root node `Atrium`. An empty name in the
  request still takes the source's name.
- **The output takes the next free name**, built by S11-T18 (#229). `Sponza.gltf` writes
  `Sponza/`, then `Sponza_1/`, `Sponza_2/`, and the files inside follow the folder: the model is
  `Sponza_1/Sponza_1.temodel`, and its root node is `Sponza_1`. The sky writes `Sky.tetexture`,
  then `Sky_1.tetexture`. A gap is filled: with `Sponza/` and `Sponza_2/` taken, the next create
  writes `Sponza_1/`. `ImportFolderExists` and `ImportOutputExists` are gone.
- **A name is taken by creating it** (`AssetPaths::claimFirstFree`, which every create calls),
  and only `AlreadyExists` moves on to the next one. So two
  creates at once never share an output, even from two processes. A check before the create
  leaves a gap that another create can take, and a mutex covers one process only, so neither was
  used (Miguel, 2026-11-23).
- **The folder is claimed as soon as assimp has read the source**, because every output path is
  built from its name. It therefore exists, empty, while the meshes are processed, and a source
  with no triangle mesh removes the folder it claimed. Its `Textures`, `Materials` and `Meshes`
  folders refuse `AlreadyExists`, because the folder is new.
- **Each create writes its own materials and textures** (§ *Decided*).
- **The import block stays in every file**, unchanged, as a record of the source and its
  settings. Nothing in the editor reads it once re-import is gone, but removing it would change
  four file formats for no gain.
- **Placement is unchanged** (`PlaceModelCommand`).

### Creating a material

Miguel, 2026-11-23 (S11-T21): the browser creates a default material, ahead of the asset edit
path. Nothing in the editor edits it yet.

- **It is a default `Material`** with a new id and an empty import block, because it has no
  source.
- **The dialog takes a typed name**, "Material" at first, because there is no rename yet. It
  shows the first free file, `Material.tematerial` or `Material_1.tematerial`, in the open folder.
- **Every create refuses the same names** (`AssetPaths::isValidName`): empty, ending in a dot or
  a space, or holding a character Windows refuses in a file name. A folder (*Create folder...*,
  "New Folder" at first) follows the same rules, and its parent must still exist.
- **A name is taken by creating it**, as in § *Creating from a source*, and the command lists the
  assets again on the simulation thread. It is not a job, because the file is small.
- **The entry is hidden under `assets/server`**, because the inspector's picker refuses a server
  asset, so a server material could never be assigned.

### A create's progress

Designed by S12-D5 on 2026-12-08. On Nov 23 Miguel asked for a progress bar and a line saying
what is being read or written. The board, the toasts and the window are [[Editor - Design]]
§ *Background tasks*; this section says what a create reports.

- **The importers report, not the command.** The job passes a reporter to
  `ModelImporter::importFile` or `TextureImporter::importSky`, and `ModelImporter` hands it on to
  `MaterialImporter::write`. A report names the step and the file: *Encoding wall_normal (12 of 69)*.
- **A model or mesh create has four steps**, each an equal share of the bar:
  1. *Reading* the source, in assimp's `ReadFile`. assimp's `ProgressHandler` gives a fraction
     where the format's importer reports one; otherwise the bar waits at the step's start.
  2. *Baking* each mesh, in `readMeshes` or `readMergedParts`, counted over the source's meshes.
     MikkTSpace and the re-weld run here.
  3. *Encoding* each texture, in `MaterialImporter::write`'s texture loop, counted over the plan's
     textures. The BC7 encode runs here.
  4. *Writing* the materials, the meshes and the root asset, counted over those files.
- **A sky create has two:** *Decoding* the `.hdr`, then *Encoding* its mips and writing the file.
- **assimp's report covers only the read.** Steps 2 to 4 are the engine's own code, which assimp
  never sees, so they report themselves. How finely assimp v6.0.5 reports a glTF read is not
  checked; it may jump from start to end.
- **Equal shares are wrong for a large model.** On Bistro, *Encoding* took nearly all of the 9 min 26 s
  ([[Content Pipeline - Brief]] § *Numbers*), but it gets a quarter of the bar. Changing the shares is in the
  [[Backlog]] § *editor & tooling*.
- **The end.** A failed create ends its task with the error its log line already gives. A
  success ends it after the job submits `RefreshAssetsCommand`, so the browser lists the files
  about when the toast says *Done*.
- **Cancel** (built by S13-T9, #285 `b1f412d5`, Dec 18). Every report returns whether the task
  goes on, and each report point is where a cancel is seen. A cancelled create removes its
  claimed folder through `removeUnfinishedFolder`, as a failed one does, and ends with
  `ProjectError::ImportCancelled`. A cancel after the last report (the root asset's *Writing*)
  ends the create as succeeded. A sky writes nothing before `createSkyFile()`, so it has nothing
  to remove.
- **assimp's read cannot be stopped** (checked Dec 18 in assimp 6.0.5's source). Its
  `UpdateFileRead` and `UpdatePostProcess` discard `Update`'s return, and `Importer::ReadFile`
  calls them only around the importer and between post-processing steps. So a cancel during
  *Reading* is seen by a report right after `ReadFile` returns, before the folder is claimed, and
  the editor's close waits at most for one read (Miguel, Dec 18, S13-T9 `/card-start`).

### A create's progress as built

Built by S13-T7 (#274 `4992a1c5`, Dec 15). The importers report through `ImportProgress`
(`apps/editor/src/assets/import/ImportProgress.hpp`), a defaulted last argument of `importFile`,
`importSky` and `MaterialImporter::write`; a default one reports nothing. The lane's calls, which
Miguel accepted as merged on Dec 15, with no reversal:

- **A report names the item it starts**, with the bar where that item starts, so the last report
  of a model sits just under full and the task's end fills the bar.
- **Writing counts the materials, the meshes and the root asset**, in write order.
  `MaterialImporter::write` reports the materials as Writing items and the textures as Encoding
  items. Encoding names a texture's stem; Writing names a file with its extension.
- **A merged mesh bakes per node-mesh instance**, so `readMergedParts` walks the nodes first and
  reads the instances after.
- **A sky reports two step starts**, Decoding at 0 and Encoding at 0.5, with no item per mip.
- **assimp's "unknown" report (`Update(-1)`) is dropped.**

### Dragging from the browser

The browser is a drag source only. The payload is the selected tiles' paths, or the dragged tile
alone when it is not selected, the hierarchy's rule ([[Editor - Design]] § *Multi-select*).

- **The scene view** places each `.temodel` and `.temesh`, as *Place in scene* does, with the
  stored root transform. The drop point is ignored until picking exists (T3).
- **The hierarchy** places at the root on a drop over empty space. A drop on a row places the
  model as that entity's first child, with the stored root transform as its local transform,
  because a created child goes first ([[Editor - Design]] § *Decided*, "Hierarchy edits").
  `PlaceModelCommand` gains the parent.
- **An inspector asset field** (a `MeshRenderer`'s mesh, a material slot) takes one asset of its
  type through the picker's set command, which already refuses an unknown id, a server asset and
  another type ([[Editor - Design]] § *Decided*). The field highlights only for its own type.
- **Anything else is refused**, a source dropped on the scene view included: creating stays a
  menu entry.

### Dragging from the browser as built

Built by S11-T22 (#234, #235). The implementation took these calls:

- **The payload is the paths in grid order**, not in the order they were clicked, each followed
  by a NUL (`apps/editor/src/edit/assets/AssetDragPayload.hpp`). The panels read it through
  `ui/widgets/AssetDragDrop`, and the snapshot decides what a drop takes
  (`apps/editor/src/edit/snapshot/EditorSnapshot.cpp:262`, `:274`).
- **Several models dropped on a row are sent last first**, because each lands as the first child,
  so they end in the order they were dragged (`HierarchyPanel.cpp:448`). A drop at the root sends
  them in order.
- **A field refuses a drop of several paths**, even when each is of its type, and a drop of the
  asset every selected entity already has sends nothing, as the picker does.
- **A parent the scene no longer holds refuses the place**, with a warning, before any mesh is
  added to the scene, as a create with a dead parent does
  (`apps/editor/src/edit/scene/PlaceModelCommand.cpp:38`).
- **The scene view's drop target is its image**, through a `ViewPanel::acceptDrop` hook that runs
  only while the image is the last item.

### Deleting an asset

Miguel's behaviour from Oct 26, with his answers of Nov 21.

- **The warning** lists every indexed scene, model, mesh and material that names a selected file,
  scenes first, and says the delete cannot be undone. The simulation thread finds them when the
  dialog opens, by reading each indexed file's references. A folder is deleted with everything
  in it, and its warning gives a count of what it holds.
- **The delete is permanent**, through `FileAccess::remove`. The project is in git, so a mistake
  is restored from there. Undo is T8's.
- **It is one command on the simulation thread.** It removes the files, rebuilds the index with
  a refresh, makes every reference to a deleted id in the open scene absent, and raises the edit
  revision, so the scene shows as unsaved. The deleted entries stay held
  until the scene is released, as everything an editor edit swaps away from does (ADR-026 §4).
- **Refused:** the open scene's own file, a folder that holds it, and any delete while a create
  job runs. Since S12-T15 (#246, Dec 1), also a settings asset that `project.toml`'s `[settings]`
  names, or a folder that holds it (`DeletesSystemSettings`), because no export or runtime start
  survives losing it ([[Project - Design]] § *Settings in the manifest*). Since S14-T21 (#303), also the
  startup scene, or a folder that holds it (`DeletesStartupScene`).
- **Deleting a source** deletes that file only. The folders created from it stay.
- **Every later load** treats a reference to an id no file holds as absent, with a warning
  ([[Resources - Design]] § *Decided*), built by S11-T23 (#231) as a `Missing` entry
  ([[Resources - Design]] § *The cache as built*). That holds for a scene, a material's textures and a
  model's meshes (§ *Decided*). Render already draws the default material when a material has no
  copy, and skips a mesh with none (`engine/client/src/render/FrameRenderer.cpp:467-469`), so no
  default asset files are needed.

### Deleting an asset as built

Built by S11-T24 (#239). Miguel took the first four calls at its `/card-start` on Nov 27, and
Claude took the rest while building it.

- **The index has no `remove`.** `DeleteAssetsCommand` ends with `RefreshAssetsCommand`, which
  rebuilds the index and the listing from disk, as every other change does. A file watcher
  that reports moves and removes is Miguel's later plan ([[Backlog]], *File watching*).
- **A deleted reference in the open scene is emptied**: a null id and an empty handle, through
  `AssetReferenceClearer` over `SceneAsset::visitReferences`. `ReferenceVisitor::visitAsset` takes
  the id by reference for this. A cleared mesh keeps its material slots.
- **Any create job refuses the delete**, through `JobSystem::isDone` over the editor's import
  batches, because nothing records which folder a create is writing into.
- **The warning is a request, then an answer in the snapshot.** `PreviewDeleteCommand` builds
  it on the simulation thread and publishes it under the dialog's sequence number, as the
  selection does, and the *Delete* button waits for it.
- **Meshes are holders too**, because a slot's default material names one. So is a `.terenderer`, which
  names its shaders (S15-T9, #323).
- **The open scene is read live as well as from its file**, so a reference added since the last
  save is listed. `/card-review` caught that the first version read only the file. Since S15-T9 (#323)
  the live scene is checked first and on its own, so it is listed even when its file is broken or gone.
- **A path that is already gone counts as deleted.** A path that fails to delete is logged, and
  the other paths still go. The scene is marked unsaved only when a reference was emptied.

### Future features

Miguel's list from 2026-11-21, not scheduled. Each line says what it needs first.

- **Rename.** Safe since re-import is gone: references are ids, and an import block's source
  path is only a record now.
- **Copy.** It must write a new id into the copy, because two files with one id are both dropped
  from the index (`apps/editor/src/assets/index/AssetIndex.cpp:145-165`).
- **Dropping files from Explorer** into the open folder, which copies them in; creating stays a
  menu entry. GLFW's drop callback needs a new window event in `platform` that reaches main. It
  cannot travel with input, because the editor detaches the `InputBuffer` while Stopped.
- **Icons.** An icon font or icon images in place of the drawn badges. Either one is a new
  pinned dependency, linked by the editor alone, like the others in § *Decided*.
- **Texture thumbnails.** A job decodes a small mip of the `.tetexture` with bcdec, which the
  editor already links, and hands ImGui an `ImTextureData` through `RegisterUserTexture`
  (experimental in ImGui 1.93). The bridge already carries ImGui's own textures to render
  (`apps/editor/src/ui/ImGuiBridge.cpp:21`, `:52`). A material's tile can show its base color
  thumbnail tinted by its factor.
- **Mesh and model thumbnails.** Render must draw a scene other than the open one into a small
  target. `FrameRenderer` prepares one frame from the live scene's packet ([[Renderer - Design]]
  § *The editor's views as built*).
- **Dropping a texture on a material.** The asset edit path it needs exists since S14-T12
  (#308, [[Editor - Design]] § *Asset editing as built*).
- **Moving files** by dropping them on a folder or a tree node.

## The reload

`ResourceCache::reload` replaces each loaded payload behind its handle, acquires the new
dependencies before it releases the old ones, and sends render a new upload. Since S11-T17 (#224)
removed re-import, its one editor caller is *Reload shaders* (S12-T2, [[Renderer - Design]] §
*Shader reload as built*), and the asset edit path's `replace` shares its swap since S14-T10
([[Resources - Design]] § *The replacement as built*).

### The reload as built

Built by S10-T21 (#203), in `engine/core/src/resources/ResourceCache.cpp`:

- **Only a Ready or Failed entry that is not loading is reloaded.** Any other id is skipped
  without an error, so the caller can pass every id it wrote.
- **A failed reload keeps the old payload** and the old dependencies, logs a warning, and
  returns the first error. A file whose type changed is refused as `BadMagic`.
- **A reloaded entry keeps only its loader's dependencies.** One added with `addDependency` is
  released, as the header says.
- **Load results travel in the completion.** A task no longer writes its entry, and the owner
  installs the payload when it drains (`publishCompletion`). That also changes a first load, and
  is what lets a failed reload leave the entry alone.
- **The old payload was destroyed at once**, because nothing on render held one then. Since
  S11-T6 (#213) it waits for its upload's slot and token ([[Renderer - Design]] § *Uploads and
  the fence*).

## Open questions

- **The material file** is decided: [[Renderer - Design]] § *The material file*, built by S10-T23
  and written by S10-T24's walk (both #203, § *Materials and textures as built*).

## Porting v1's import

v1's model import worked, and this design follows its shape: a folder per import, a
`.temodel`, and a child node per mesh. S10-T15 ported its assimp walk from
`v1-reference:runtime/editor/src/resources/loaders/AssimpLoader.cpp` and `ModelLoader.cpp`
(#194), with v1's Euler rotations, name-matched meshes, surviving points and lines, and
frame-bound import fixed on the way ([[v1 Code Audit]] F14). S10-T19 took nothing from v1's
streams: its `aiProcess_CalcTangentSpace` and `aiProcess_GenSmoothNormals` are what the design
rejects, and it wrote zero UVs where TEMesh v2 writes no stream. The last fix owed is done:

- **An unnamed material was named after its pointer address**, which changes on every run, so a
  re-import could never find it. S10-T24 (#203) fixed it: the file is `Material <index>` and
  the key is the index alone (§ *Materials and textures as built*). Leave v1's `MeshLoader.cpp`
  alone: it is the atlas merge below.

## References

- v1's merge baked every material into one atlas and never worked; the per-slot merge avoids it.
- `engine/core/include/TechEngine/core/components/MeshRenderer.hpp:13-40`: the renderer holds its mesh
  and one `MaterialSlot` per mesh slot.
- `apps/editor/src/ui/panels/InspectorPanel.cpp:329-341`: the inspector draws the slot list's walked
  fields as one row per slot.
