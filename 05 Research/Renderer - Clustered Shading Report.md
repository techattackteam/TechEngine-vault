---
tags: [research]
status: report
---

# Renderer: Clustered Shading Report

The research report for E2b's light clusters ([[Renderer - Brief]], *Must, E2b: hundreds of local
lights*). Card S12-P1, written unattended on Dec 1, 2026. It traces clustered forward shading from
[[Paper#Clustered Deferred and Forward Shading]] to current practice, and reads it against v1's
implementation at `v1-reference`. **It maps; it decides nothing.** The open question it feeds is
[[Renderer - Design]] § *Open questions*, *Whether lights go only to occupied clusters*, owned by
E2b.

**How to read the sources, and this report's limit.** The paper could not be opened again, as on
Nov 3 ([[Renderer - Seam Paper Report]]): `highperformancegraphics.org` and `cse.chalmers.se`
are outside the session's network allowlist. GitHub was reachable. Each claim is tagged with a
source from *Sources*, with **(memory)** for what I knew before this run and did not check today,
or with **(v1)** for code I read at `v1-reference`. **Check any number against the paper before a
card relies on it.**

## The paper (Olsson, Billeter and Assarsson, HPG 2012)

| Topic | Finding | Source |
|---|---|---|
| Idea | Group view samples into clusters by 3D position, and optionally by normal, where tiled shading groups them by 2D screen tile only. Each cluster gets a list of the lights that reach it. | [S1], [S2] |
| Grid | Screen tiles times depth slices: tiled shading with a depth partition added. The slicing usually taken is exponential in view-space depth. | [S3], (memory for the exponential choice) |
| Occupied clusters | Only clusters that hold samples get lights. A pre-pass over the geometry flags them, so the unique ones are found quickly; the forward variant needs that depth pre-pass. | [S3] |
| Normal cones | With normals in the key, a cluster can drop lights that face away from all its samples. | [S1] |
| Light assignment | Hierarchical, over a tree of lights, real time up to about one million lights. | [S1], [S4] |
| Where it wins | Over tiled shading on scenes with large depth jumps inside a tile, where a 2D tile spans a long depth range and collects lights it never uses. | (memory) |
| Follow-up | *Tiled and Clustered Forward Shading* (same authors, SIGGRAPH 2012 talk): the forward variant supports transparency and MSAA. | [S3] |

## Current practice

| Practice | What it does | Source |
|---|---|---|
| Fixed view-space grid, exponential slices | DOOM 2016 used 16 x 9 x 24. Slice depth is `near * (far / near)^(slice / slices)`, and a fragment finds its slice with a `log2` of its view depth times a scale plus a bias. | [S5], [S6] |
| Cluster bounds in compute | One invocation per cluster casts rays through the tile's corners to the slice's near and far planes and keeps the AABB of the eight points. The bounds change only with the projection and the viewport. | [S5] |
| Brute-force assignment | One thread per cluster tests every light's sphere against the cluster's AABB and writes up to a fixed number of indices. Cost grows with the light count: 0.95 ms at 512 lights to 5.15 ms at 4096 on an integrated GPU at 1080p. Frustum-culling lights before upload is the cheap fix. | [S5] |
| Compact lists | A per-cluster count, a prefix sum or one atomic counter, and one shared index list, so a crowded cluster does not reserve memory for every cluster. | (memory) |
| Z-binning | Call of Duty: Infinite Warfare sorts lights by depth on the CPU, keeps a min and max light index per depth bin, and crosses that with a 2D tile bitmask. It saves memory and reads fewer lights, but Unreal's forum notes it does not suit every case. | [S7], [S8] |
| Engines today | Unreal builds a light grid in compute, Godot 4 groups lights into a frustum-aligned 3D grid in compute, and Bevy assigns point and spot lights to clusters. | [S9], (memory for Unreal and Bevy) |

## The four topics the card names

| Topic | Paper | Current practice | Lean it suggests |
|---|---|---|---|
| The grid | Tiles times depth slices, plus optional normal cones | A fixed 16 x 9 x 24-style grid in view space | The fixed grid. Normal cones add a key and a sort for a gain the brief does not need. |
| Depth slicing | Exponential | Exponential, a `log2` lookup per fragment | Exponential. A near plane of 0.1 m makes the first slices thin; some engines clamp a "near cluster" distance. (memory) |
| Light assignment in compute | Hierarchical over a light tree | Brute force per cluster for hundreds or a few thousand lights, a tree or z-binning beyond | Brute force fits "hundreds". Light culling against the view frustum on the CPU first is cheap. |
| The heat map | Not in the paper | A count per cluster drawn over the image, with a colour ramp and a warning colour near the cap | Draw the count from the cluster list, and warn when a cluster hits the cap ([S5]'s fix for silent drops). |

**The occupied-cluster question.** The paper's own answer is a pre-pass that flags occupied
clusters ([S3]). E2's frame already has a depth pre-pass ([[Renderer - Design]] § *Decided*,
*E2's frame*), so the flags would cost one more compute dispatch over the depth image and one
compaction. Against that, at hundreds of lights brute force over every cluster stays in the low
milliseconds even on an integrated GPU ([S5]). The design note's lean, "every cluster may be
enough", matches the measured numbers; a stress scene in E2b would settle it.

## v1 at `v1-reference`

v1 has the shape the design note describes: two dispatches, one for the bounds and one for the
assignment (`engine/client/src/renderer/passes/LightCullingPass.cpp:18-49`). Its grid is
16 x 9 x 24 (`engine/client/src/renderer/Renderer.hpp:55`), its slices are exponential
(`createClustersCompute.glsl:36-40`), and the lit pass finds its slice with the same scale and bias
as [S5] (`engine/client/src/renderer/passes/GeometryPass.cpp:39-40`,
`geometryFragment.glsl:394`). The shader paths are under
`templates/project/resources/client/assets/shaders/` and `lightCulling/`.

**v1 never culled a light.** These are (v1) findings, read in the shaders:

- **Every light goes into every cluster.** The assignment loop appends the light and then runs
  `continue;` (`lightCullingCompute.glsl:143`), so the sphere and cone tests after it never run.
  `testPointLightAABB` exists and works, and nothing reaches it.
- **The 100-light cap is unchecked.** Each thread keeps `uint visibleLightIndices[100]`
  (`:125`). Its overflow check sits after the `continue;` (`:144`), so a scene with more than 100
  lights writes past the array in every cluster.
- **The counter reset races.** Thread 0 of workgroup 0 zeroes `globalIndexCount`, but the
  dispatch is `(1, 1, 6)` (`LightCullingPass.cpp:48`), and the other five workgroups may already
  have added to it (`lightCullingCompute.glsl:160`).
- **The count and the buffer disagree.** `u_lightCount` counts `PointLight` components only
  (`LightCullingPass.cpp:39`), while the loop bounds a read with `lights.length()` (`:131`), the
  buffer's size of 1024 (`RenderResources.cpp:27`).
- **The heat map measured all lights,** since every cluster held all of them. Its log scale up to
  512 ([[Renderer - Design]] § *Decided*, *View modes*) never showed a culled count.

So "light clusters as in v1" can carry v1's grid, slicing and bounds pass, but not its
assignment, which E2b writes fresh.

## What the paper and practice leave for E2b's card

1. Brute force over every cluster, or only occupied ones from the depth pre-pass.
2. The grid's size, and whether it scales with the viewport or stays fixed, as v1's did.
3. The per-cluster cap and the list layout: fixed slots per cluster as in v1 and [S5], or one
   compact list behind a counter or prefix sum.
4. Whether spot lights test as a cone or as their bounding sphere. v1 wrote a cone test and never
   called it.
5. Whether the directional sun skips the clusters, as v1's dead branch intended.
6. The heat map's cap colour, so a dropped light can be seen ([[Renderer - Design]] § *Decided*,
   *Every feature shows itself*).

## Sources

- **[S1]** Chalmers research record for the paper, abstract: research.chalmers.se/publication/161725
- **[S2]** Eurographics digital library entry, abstract: diglib.eg.org, DOI 10.2312/EGGH/HPG12/087-096
- **[S3]** Chalmers record for *Tiled and Clustered Forward Shading*: research.chalmers.se/publication/161726
- **[S4]** Search extract of the paper's preprint, `cse.chalmers.se/~uffe/clustered_shading_preprint.pdf` (not opened)
- **[S5]** DaveH355, *clustered-shading* (GitHub README, read in full on Dec 1): grid, AABB pass, brute-force assignment, timings, pitfalls
- **[S6]** Tiago Sousa and Jean Geffroy, *The Devil Is in the Details: idTech 666*, SIGGRAPH 2016 (search result only)
- **[S7]** Michal Drobot, *Improved Culling for Tiled and Clustered Rendering in Call of Duty: Infinite Warfare*, SIGGRAPH 2017 (search extract)
- **[S8]** Unreal Engine forum, *Why LightGrid does not use Z-binning* (search extract)
- **[S9]** Godot docs, *Internal rendering architecture* (search extract)
