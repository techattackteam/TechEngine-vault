---

kanban-plugin: board

---

## TO VALIDATE 📋🤔



## TO VALIDATE - MIGUEL REVIEW🔍

- [ ] http://www.aortiz.me/2018/12/21/CG.html - **A Primer On Efficient Rendering Algorithms & Clustered Shading** | Ángel Ortiz's blog 2018 (Rendering)
	Explains forward, deferred, tiled and clustered shading, then how to build the grid, find active clusters and cull lights; the best first read for E2b's clusters. A blog post, not a paper; not opened, its host is blocked from the cloud session.
	Queued Dec 29 for Sprint 15's E2b Design card ([[Renderer - Clustered Shading Report]] § *Reading list for the E2b design card*).
- [ ] https://www.humus.name/Articles/PracticalClusteredShading.pdf - **Practical Clustered Shading** | Avalanche Studios talk 2013 (Rendering)
	Persson's shipped clustered renderer: 64 × 64 pixel tiles, 16 exponential slices, light assignment on the CPU; the practical reference for E2b's grid and near plane. A talk, not a paper; not opened, its host is blocked from the cloud session.
	Queued Dec 29 for Sprint 15's E2b Design card ([[Renderer - Clustered Shading Report]] § *Reading list for the E2b design card*).
- [ ] https://www.researchgate.net/publication/254463291_Tiled_and_Clustered_Forward_Shading_Supporting_Transparency_and_MSAA - **Tiled and Clustered Forward Shading: Supporting Transparency and MSAA** | SIGGRAPH 2012 talk (Rendering)
	Olsson, Billeter and Assarsson's forward variant, which flags clusters in a pre-pass over all geometry; it bears on E2b's depth pre-pass, cut-outs and MSAA. A talk, not a paper; not opened, its host is blocked from the cloud session.
	Queued Dec 29 for Sprint 15's E2b Design card ([[Renderer - Clustered Shading Report]] § *Reading list for the E2b design card*).
- [ ] https://therealmjp.github.io/posts/to-earlyz-or-not-to-earlyz - **To Early-Z, or Not To Early-Z** | Matt Pettineo's blog (Rendering)
	How early depth tests work and what turns them off; background for whether E2b takes the depth pre-pass. A blog post, not a paper; not opened, its host is blocked from the cloud session.
	Queued Dec 29 for Sprint 15's E2b Design card ([[Renderer - Clustered Shading Report]] § *Reading list for the E2b design card*).
- [ ] https://bartwronski.com/2017/04/13/cull-that-cone/ - **Cull that cone! Improved cone/spotlight visibility tests for tiled and clustered lighting** | Bart Wronski's blog 2017 (Rendering)
	A cheap test of a spot light's cone against a cluster's bounding sphere, for E2b's light assignment. A blog post, not a paper; not opened, its host is blocked from the cloud session.
	Queued Dec 29 for Sprint 15's E2b Design card ([[Renderer - Clustered Shading Report]] § *Reading list for the E2b design card*).
- [ ] https://www.advances.realtimerendering.com/s2016/Siggraph2016_idTech6.pdf - **The Devil is in the Details: idTech 666** | SIGGRAPH 2016 Advances in Real-Time Rendering in Games (Rendering)
	Sousa and Geffroy on DOOM 2016's clustered forward frame, built on Olsson's and Persson's work; the closest shipped example to E2b's frame. A talk, not a paper; not opened, its host is blocked from the cloud session.
	Queued Dec 29 for Sprint 15's E2b Design card ([[Renderer - Clustered Shading Report]] § *Reading list for the E2b design card*).
- [ ] https://www.advances.realtimerendering.com/s2017/2017_Sig_Improved_Culling_final.pdf - **Improved Culling for Tiled and Clustered Rendering** | SIGGRAPH 2017 Advances in Real-Time Rendering in Games (Rendering)
	Drobot's z-binning replaces the 3D grid with 2D tiles and depth bins to save memory; the alternative that E2b's card should weigh. A talk, not a paper; not opened, its host is blocked from the cloud session.
	Queued Dec 29 for Sprint 15's E2b Design card ([[Renderer - Clustered Shading Report]] § *Reading list for the E2b design card*).


## Rendering 👽

- [ ] [[Paper#Clustered Deferred and Forward Shading|Clustered Deferred and Forward Shading]] | HPG 2012 (Rendering)
	Light assignment for a future forward renderer.
- [ ] [[Paper#Volume Rendering Techniques|Volume Rendering Techniques]] | GPU Gems 2004 (Rendering)
	A book chapter on texture-slice volume rendering of 3D data; background at most for R3's volumetric fog, which is more likely to march a froxel grid than to slice a volume texture.
- [ ] [[Paper#Microfacet Models for Refraction through Rough Surfaces|Microfacet Models for Refraction through Rough Surfaces]] | EGSR 2007 (Rendering)
	The paper that introduced the GGX distribution and extended microfacet models to transmission; a direct reference for R1's material model, where GGX is the usual specular term.
- [ ] [[Paper#High Quality Temporal Supersampling|High Quality Temporal Supersampling]] | ACM SIGGRAPH 2014 Advances in Real-Time Rendering course (Rendering)
	Karis's talk slides on Unreal Engine 4's temporal anti-aliasing (jitter, reprojection, neighbourhood clamping); a direct reference if R2's post stack gets TAA. It is a talk, not a paper.
- [ ] [[Paper#Physically Based Shading at Disney|Physically Based Shading at Disney]] | SIGGRAPH 2012 course, Practical Physically Based Shading in Film and Game Production (Rendering)
	Burley's principled BRDF, fitted against measured materials, with artist-friendly parameters that most later game material models start from; background for R1's material model.
- [ ] [[Paper#Real Shading in Unreal Engine 4|Real Shading in Unreal Engine 4]] | SIGGRAPH 2013 course, Physically Based Shading in Theory and Practice (Rendering)
	Karis's real-time cut of the Disney model: GGX specular, the split-sum approximation for image-based lighting, and a metallic-roughness parameter set; a direct reference for R1's material model and for what T4's glTF import must carry.
- [ ] [[Paper#Moving Frostbite to Physically Based Rendering 3.0|Moving Frostbite to Physically Based Rendering 3.0]] | SIGGRAPH 2014 course, Physically Based Shading in Theory and Practice (Rendering)
	Lagarde and de Rousiers list every change a production engine needed to move to physically based rendering, including physical light units and the details papers leave out; a direct reference for R1's material model and for R2's lights. EA's own page for it now returns 404, so the link is the notes on Lagarde's blog.
- [ ] [[Paper#Revisiting Physically Based Shading at Imageworks|Revisiting Physically Based Shading at Imageworks]] | SIGGRAPH 2017 course, Physically Based Shading in Theory and Practice (Rendering)
	Kulla and Conty add the energy that single-scattering microfacet models lose on rough surfaces, and cover coatings and layering; a reference for whether R1's model compensates for that loss, since a rough metal otherwise looks too dark. The talk has slides and a sheen supplement, but no separate notes.
- [ ] [[Paper#Understanding the Masking-Shadowing Function in Microfacet-Based BRDFs|Understanding the Masking-Shadowing Function in Microfacet-Based BRDFs]] | JCGT 2014 (Rendering)
	Heitz derives the masking and shadowing term that every GGX BRDF needs and shows why the height-correlated Smith form is the right one; read together with Walter et al. 2007 in this column.
- [ ] [[Paper#Authoring Materials That Matters: Substrate in Unreal Engine 5|Authoring Materials That Matters: Substrate in Unreal Engine 5]] | SIGGRAPH 2023 Advances in Real-Time Rendering in Games (Rendering)
	Hillaire and de Rousiers replace Unreal's fixed shading models with layered slabs that artists combine; a view of where material systems are heading, useful for how far R1's material asset must be able to grow. The slides PDF is 33 MB.
- [ ] [[Paper#GPU-Driven Rendering Pipelines|GPU-Driven Rendering Pipelines]] | SIGGRAPH 2015 Advances in Real-Time Rendering in Games (Rendering)
	Haar and Aaltonen cull mesh clusters on the GPU against a depth hierarchy, with two-phase occlusion culling and multidraw (Assassin's Creed Unity, then a RedLynx design); a direct reference for whether the R1 device seam must leave room for GPU culling. Multidraw indirect and compute are in core GL 4.5.
- [ ] [[Paper#Optimizing the Graphics Pipeline with Compute|Optimizing the Graphics Pipeline with Compute]] | GDC 2016 (Rendering)
	Wihlidal (Frostbite) filters triangles in compute before the rasterizer: cluster, backface, small-primitive and depth culling. The optimizations are AMD GCN and DirectX 12 centred, so each one needs checking against GL 4.5. A talk, not a paper; the GDC Vault page links no slides PDF.
- [ ] [[Paper#A Deep Dive into Nanite Virtualized Geometry|A Deep Dive into Nanite Virtualized Geometry]] | SIGGRAPH 2021 Advances in Real-Time Rendering in Games (Rendering)
	Karis, Stubbe and Wihlidal build a cluster hierarchy with GPU culling and a software rasterizer for small triangles; background for R7's foliage and W2's distant terrain more than for R1. The software rasterizer relies on 64-bit atomics, which GL 4.5 has only through extensions.
- [ ] [[Paper#Experimenting with Reconstruction Filters for MSAA Resolve|Experimenting with Reconstruction Filters for MSAA Resolve]] | Matt Pettineo's blog 2012, updated 2017 (Rendering)
	Read in full Dec 19. A custom MSAA resolve with ten filters and a "Tone Map Subsamples" option, which tonemaps each sample before averaging, as S14-T15's final pass does. He finds the box filter the weakest choice and recommends a 2 to 3 pixel B-spline or Smoothstep. Tonemapping first helps most with a narrow filter, and a custom resolve was slower than the hardware one on every GPU he tried. A blog post, not a paper.
- [ ] [[Paper#Optimized Reversible Tonemapper for Resolve|Optimized Reversible Tonemapper for Resolve]] | AMD GPUOpen 2016 (Rendering)
	Read in full Dec 19. Timothy Lottes weights each sample by `1 / (max3(r, g, b) + 1)` before a resolve and undoes it after, a max-channel form of Karis's luma weight that avoids hue shifts. It is the resolve to use when the result must stay HDR, such as TAA's history or a bloom input. An article, not a paper.
- [ ] [[Paper#Hashed Alpha Testing|Hashed Alpha Testing]] | ACM I3D 2017 (Rendering)
	Read in full Dec 19. Wyman and McGuire replace the fixed alpha cutoff with a stable hashed threshold, so cut-outs stop vanishing in the distance. Their Section 6 shows that hardware alpha-to-coverage uses the same dither for every layer, which makes overlapping leaves look see-through, and gives per-sample hashed thresholds that fix it. It bears on S14-T15's cut-outs and on how cut-outs behave under TAA.
- [ ] [[Paper#Filtering Distributions of Normals for Shading Antialiasing|Filtering Distributions of Normals for Shading Antialiasing]] | HPG 2016 (Rendering)
	Read in full Dec 19. Kaplanyan, Hill, Patney and Lefohn widen the specular lobe by the pixel footprint, measured with `ddx`/`ddy` of the half vector, with a clamp κ against over-blurring. The original geometric specular anti-aliasing that the 2021 paper below simplifies. Background for `S14-T23`.
- [ ] [[Paper#Stable Geometric Specular Antialiasing with Projected-Space NDF Filtering|Stable Geometric Specular Antialiasing with Projected-Space NDF Filtering]] | JCGT 10(2) 2021 (Rendering)
	Read in full Dec 19. Tokuyoshi and Kaplanyan fix the 2016 method's artifacts at grazing angles and simplify it. Their Equation 13 widens isotropic GGX roughness from the screen derivatives of the world normal alone: α̃² = α² + min(2σ²(‖Δn_u‖² + ‖Δn_v‖²), κ), σ² = 1/(2π), κ = 0.18. It needs no light direction, so it serves the sun, local lights and the sky alike, and it is the one `S14-T23` implements.
- [ ] [[Paper#Adaptive Virtual Texture Rendering in Far Cry 4|Adaptive Virtual Texture Rendering in Far Cry 4]] | GDC 2015 (Rendering)
	Ka Chen (Ubisoft Montreal) bakes terrain materials into an adaptive virtual texture at 10 texels/cm over a 10 km world. It fits the Capability Map's static heightmap terrain (W3, *Later*) and not E5 or E6, whose terrain is voxel. The talk was not opened: gdcvault.com was blocked from the screening session, and its slides and video need a Vault login.
	Queued Nov 6 for the static heightmap terrain (W3), as the terrain side of material baking. A talk, not a paper.
- [ ] [[Paper#Voxel-Based Terrain for Real-Time Virtual Simulations|Voxel-Based Terrain for Real-Time Virtual Simulations]] | UC Davis PhD thesis 2010 (Rendering)
	Lengyel's Transvoxel thesis: its transition cells join voxel chunks of different resolutions without cracks, which fits E6's terrain detail that drops off with distance. The old terathon.com link now redirects to transvoxel.org; the PDF is over 10 MB and was not opened.
	Queued Nov 6 for E6's distance detail.
- [ ] [[Paper#RT-DEFORM: Interactive Ray Tracing of Dynamic Scenes Using BVHs|RT-DEFORM: Interactive Ray Tracing of Dynamic Scenes Using BVHs]] | IEEE Symposium on Interactive Ray Tracing 2006 (Rendering)
	Lauterbach, Yoon, Tuft and Manocha ray trace dynamic, deforming scenes with bounding volume hierarchies; background at most, since no rendering rung (R1 to R3) ray traces. The card linked the GAMMA project page, which presents only this paper, so the link is its PDF. Not read.
- [ ] [[Paper#Approaching Zero Driver Overhead in OpenGL|Approaching Zero Driver Overhead in OpenGL]] | GDC 2014 (Rendering)
	Sellers (AMD), Foley (Intel), Everitt and McDonald (NVIDIA) show how OpenGL cuts per-draw cost: multi-draw indirect with the draw count read from a buffer, persistent-mapped buffers, texture arrays and bindless textures; the GL reference for R1's draw submission, which v1 built on `glMultiDrawElementsIndirect`. A talk, not a paper; the GDC Vault page is partly paywalled, and the slides are public on SlideShare.
- [ ] [[Paper#Rendering the Hellscape of Doom Eternal|Rendering the Hellscape of Doom Eternal]] | SIGGRAPH 2020 Advances in Real-Time Rendering in Games (Rendering)
	id Software's forward renderer at a high frame rate; background for R1's hundreds of lights and its draw submission. Search found only the PDF link, so the speakers and what the talk covers are not confirmed.
- [ ] [[Paper#Appearance-Preserving Simplification|Appearance-Preserving Simplification]] | ACM SIGGRAPH 1998 (Rendering)
	Cohen, Olano and Manocha, SIGGRAPH 1998, pp. 115-122: the simplifier filters only positions and keeps colour and normals in texture and normal maps over the mesh's parameterization, which is the baking side of R7's mesh LOD. Not read: the author page, the mdsoar.org copy and the ACM page were blocked from the lane's cloud session.
	Queued Nov 6 for R7's mesh LOD, after S10-D9 kept atlas baking out of the merge.
- [ ] [[Paper#Simplifying Surfaces with Color and Texture using Quadric Error Metrics|Simplifying Surfaces with Color and Texture using Quadric Error Metrics]] | IEEE Visualization 1998 (Rendering)
	Garland and Heckbert (sources disagree on the pages, 263-269 or 279-286): edge collapse with quadrics extended over per-vertex colour and texture coordinates. That is the attribute-aware simplifier R7's LOD would get through meshoptimizer, which S10-D10 decided to add to the editor's build (S10-T19). Not read: mgarland.org and dblp were blocked from the lane's cloud session.
	Queued Nov 6 for R7's mesh LOD.
- [ ] [[Paper#Iso-charts: Stretch-driven Mesh Parameterization using Spectral Analysis|Iso-charts: Stretch-driven Mesh Parameterization using Spectral Analysis]] | Eurographics SGP 2004 (Rendering)
	Zhou, Snyder, Guo and Shum build a texture atlas automatically, using an MDS (isomap) embedding with graph-cut chart boundaries to bound stretch; it is how R7's baked LOD mesh could get the UV set of its own that [[Content Pipeline - Design]] gives it, most likely through an existing library (UVAtlas implements it) rather than code of ours.
	Queued Nov 6 for R7's baked LOD atlases.
- [ ] [[Paper#Box Cutter: Atlas Refinement for Efficient Packing via Void Elimination|Box Cutter: Atlas Refinement for Efficient Packing via Void Elimination]] | ACM SIGGRAPH 2018 (Rendering)
	Limper, Vining and Sheffer, ACM TOG 37(4): it cuts large empty boxes out of an atlas and repacks the charts, about 68% better packing at a 50% boundary-length cap. It would tighten R7's baked LOD atlases, a refinement after charting. Not read: www.cs.ubc.ca, publica.fraunhofer.de and the ACM page were blocked from the lane's cloud session.
	Queued Nov 6 for R7's baked LOD atlases.
- [ ] [[Paper#Seamless: Seam Erasure and Seam-Aware Decoupling of Shape from Mesh Resolution|Seamless: Seam Erasure and Seam-Aware Decoupling of Shape from Mesh Resolution]] | ACM SIGGRAPH Asia 2017 (Rendering)
	Liu, Ferguson, Jacobson and Gingold, ACM TOG 36(6): seam erasure, and edge-collapse conditions that keep one seam-free texture valid at every LOD. For R7 it is the option of keeping the source's UVs and textures instead of baking a new atlas per LOD. Not read: the project page and the alecjacobson.com PDF were blocked from the lane's cloud session.
	Queued Nov 6 for R7's baked LOD atlases.
- [ ] [[Paper#Material Advances in Call of Duty: WWII|Material Advances in Call of Duty: WWII]] | SIGGRAPH 2018 Advances in Real-Time Rendering in Games (Rendering)
	Chan fits a cheap diffuse BRDF to a simulation of light bouncing between Lambertian GGX microfacets, so rough surfaces flatten and smooth ones round; it is the diffuse lobe [[Lighting - Design]] chose on Dec 8. Read in full for S12-D6 (§5 and the appendix); the slides are a separate PDF at the same path without `-course_notes`.
- [ ] [[Paper#A Multiple-Scattering Microfacet Model for Real-Time Image-based Lighting|A Multiple-Scattering Microfacet Model for Real-Time Image-based Lighting]] | JCGT 2019 (Rendering)
	Fdez-Agüera adds the energy a single-scattering GGX lobe loses under sky lighting, from the split sum's own table and no other; it is the sky's specular in [[Lighting - Design]]. Read in full for S12-D6.
- [ ] [[Paper#Practical multiple scattering compensation for microfacet models|Practical multiple scattering compensation for microfacet models]] | ILM technical report, cited as 2018 and as 2019 (Rendering)
	Turquin scales the single-scattering lobe by (1 − Ess) / Ess to restore the lost energy, which is the line Filament uses; it is the lights' energy compensation in [[Lighting - Design]]. Read in full for S12-D6; it also restates Kulla and Conty 2017.
- [ ] [[Paper#An Efficient Representation for Irradiance Environment Maps|An Efficient Representation for Irradiance Environment Maps]] | ACM SIGGRAPH 2001 (Rendering)
	Ramamoorthi and Hanrahan light diffuse surfaces from 9 spherical harmonic coefficients with an average error under 3% for any lighting; it is how the sky's diffuse is stored in [[Lighting - Design]]. Read for S12-D6 at its constants and error bound.
- [ ] [[Paper#GPU-Based Importance Sampling|GPU-Based Importance Sampling]] | GPU Gems 3, 2007 (Rendering)
	Colbert and Křivánek pick each sample's source mip from its solid angle, so a few dozen samples filter an environment map; it is the sky's prefilter in [[Lighting - Design]]. A book chapter, not a paper; its equations are images, so only the prose was read for S12-D6.
- [ ] [[Paper#EON: A practical energy-preserving rough diffuse BRDF|EON: A practical energy-preserving rough diffuse BRDF]] | JCGT 2025 (Rendering)
	Portsmouth, Kutz and Hill make Oren-Nayar reciprocal and energy preserving, and OpenPBR 1.1 adopted it; [[Lighting - Design]] turned it down for Chan's on Dec 8, because it does not round smooth surfaces and gives no way to light it from a sky. Read for S12-D6 without its reference list.
- [ ] [[Paper#Parallel-Split Shadow Maps for Large-scale Virtual Environments|Parallel-Split Shadow Maps for Large-scale Virtual Environments]] | ACM VRCAI 2006 (Rendering)
	Zhang, Sun, Xu and Lun split the view frustum into depth ranges with one shadow map each, the idea behind cascaded sun shadows. Queued Dec 8 for E3's shadow Design card; the link is a university copy and was not opened.
- [ ] [[Paper#Sample Distribution Shadow Maps|Sample Distribution Shadow Maps]] | ACM I3D 2011 (Rendering)
	Lauritzen, Salvi and Lefohn place and size the cascades from the depth samples the frame actually has, against parallel-split's fixed ranges. Queued Dec 8 for E3's shadow Design card; Intel's article page, not opened.
- [ ] [[Paper#Percentage-Closer Soft Shadows|Percentage-Closer Soft Shadows]] | SIGGRAPH 2005 sketch (Rendering)
	Fernando widens the shadow filter with the distance between blocker and receiver, so shadows harden near contact. Queued Dec 8 for E3's shadow Design card; not opened.
- [ ] [[Paper#Moment Shadow Mapping|Moment Shadow Mapping]] | ACM I3D 2015 (Rendering)
	Peters and Klein store four depth moments per texel so a shadow map can be filtered like a texture, in 64 bits per texel. Queued Dec 8 for E3's shadow Design card; the author's page, not opened.
- [ ] [[Paper#Anti-aliased Alpha Test: The Esoteric Alpha To Coverage|Anti-aliased Alpha Test: The Esoteric Alpha To Coverage]] | Ben Golus's blog 2017 (Rendering)
	Golus sharpens alpha to coverage with `(a - cutoff) / max(fwidth(a), 0.0001) + 0.5`, the formula S14-T15 uses (taken from a Dolphin emulator bug report that cites the post). Not read: Medium returned 403 on Dec 19. Read it before S14-T15 writes the cut-out shader. A blog post, not a paper.
- [ ] [[Paper#A Survey of Temporal Antialiasing Techniques|A Survey of Temporal Antialiasing Techniques]] | Computer Graphics Forum 39(2) 2020, Eurographics STAR (Rendering)
	Yang, Liu and Salvi split TAA into sample accumulation and history validation and review their open problems. The main reference for Sprint 15's TAA Design card. Not read: the PDF host behindthepixels.io failed its certificate check and diglib.eg.org returned 403 on Dec 19, so the link is the DOI.


## Physics 🍎

- [ ] [[Paper#Impulse-based Simulation of Rigid Bodies|Impulse-based Simulation of Rigid Bodies]] | ACM I3D 1995 (Physics)
	Mirtich and Canny model every contact as collision impulses; background for the S1 lane, since Jolt will own the solver and TechEngine will not write one.
- [ ] [[Paper#Position Based Dynamics|Position Based Dynamics]] | JVCIR 2007 (Physics)
	The original PBD paper, which projects constraints on positions directly; background for S1 and for Jolt's soft bodies, not something the engine will implement itself.
- [ ] [[Paper#Small Steps in Physics Simulation|Small Steps in Physics Simulation]] | SCA 2019 (Physics)
	Fixed-step substeps and XPBD stability; useful for the planned physics lane.
- [ ] [[Paper#Neural Collision Fields for Triangle Primitives|Neural Collision Fields for Triangle Primitives]] | SIGGRAPH Asia 2023 (Physics)
	A learned 6D field that integrates triangle-triangle contact instead of sampling contact points; background reading at most for S1, because Jolt owns collision and a neural primitive does not fit an authoritative fixed-step server.
- [ ] [[Paper#Jade: A Differentiable Physics Engine for Articulated Rigid Bodies with Intersection-Free Frictional Contact|Jade: A Differentiable Physics Engine for Articulated Rigid Bodies with Intersection-Free Frictional Contact]] | ICRA 2024 (Physics)
	Yang, Luo, Feng, Sun, Tie and Shao build a differentiable engine for articulated rigid bodies that keeps contacts intersection-free with continuous collision detection and backtracking; background only, since S1 delegates contact to Jolt and needs no gradients. The card linked the project page (sites.google.com/view/diffsim), which names the paper but links no PDF, so the link is arXiv. Not read.
- [ ] [[Paper#Nonconvex Rigid Bodies with Stacking|Nonconvex Rigid Bodies with Stacking]] | ACM SIGGRAPH 2003 (Physics)
	Guendelman, Bridson and Fedkiw stack nonconvex bodies with signed distance fields and shock propagation; background for S1, since Jolt owns contact and stacking.


## Multi-threading/task graph ➕

- [ ] [[Paper#Taskflow: A Lightweight Parallel and Heterogeneous Task Graph Computing System|Taskflow: A Lightweight Parallel and Heterogeneous Task Graph Computing System]]
- [ ] [[Paper#Exploring Scheduling Algorithms for Parallel Task Graphs: A Modern Game Engine Case Study|Exploring Scheduling Algorithms for Parallel Task Graphs: A Modern Game Engine Case Study]] | Euro-Par 2022 (Multi-threading/task graph)
	Scheduling measurements from game-engine task graphs; the reported gains come from a simulator.
- [ ] [[Paper#Correct and Efficient Work-Stealing for Weak Memory Models|Correct and Efficient Work-Stealing for Weak Memory Models]] | PPoPP 2013 (Multi-threading/task graph)
	Lê, Pop, Cohen and Zappa Nardelli prove an optimized Chase-Lev deque correct on ARM and POWER and give a C11 version; the reference for P2's work-stealing deque memory orders.
- [ ] [[Paper#Dynamic Circular Work-Stealing Deque|Dynamic Circular Work-Stealing Deque]] | SPAA 2005 (Multi-threading/task graph)
	Chase and Lev's growable circular work-stealing deque, the algorithm behind most job systems; the base design for P2's work-stealing, read together with the PPoPP 2013 paper on its memory orders.
- [ ] [[Paper#Scheduling Multithreaded Computations by Work Stealing|Scheduling Multithreaded Computations by Work Stealing]] | JACM 1999 (Multi-threading/task graph)
	Blumofe and Leiserson prove the randomized work-stealing scheduler's T1/P + O(T∞) time and S1·P space bounds, the theory behind Cilk; background for P2's work-stealing, which the Chase-Lev deque cards above would implement.
- [ ] [[Paper#Parallelizing the Naughty Dog Engine Using Fibers|Parallelizing the Naughty Dog Engine Using Fibers]] | GDC 2015 (Multi-threading/task graph)
	Christian Gyrling's talk on the fiber job system, frame-centric pipelining and allocators behind The Last of Us Remastered at 60 fps; a talk, not a paper, and a useful contrast for P1 and P2, since TechEngine's `JobSystem` runs plain tasks on threads and has no fibers.
- [ ] [[Paper#A Design Pattern for Parallel Programming of Games|A Design Pattern for Parallel Programming of Games]] | IEEE HPCC 2012 (Multi-threading/task graph)
	AlBahnassi, Mudur and Goswami propose Sayl, a task-parallel pattern with data-flow dependencies whose task graph changes from frame to frame and spans frames; close to P1's executor problem. Crossref gives DOI 10.1109/HPCC.2012.147 (IEEE document 6332283, not the card's 6166348), so the link is the DOI.


## ECS 👻

- [ ] [[Paper#Exploring the Theory and Practice of Concurrency in the Entity-Component-System Pattern|Exploring the Theory and Practice of Concurrency in the Entity-Component-System Pattern]] | PACMPL / OOPSLA 2025 (ECS)
	Deterministic concurrent ECS systems; directly relevant to Scene and the parallel executor.
- [ ] [[Paper#Cache-Conscious Structure Layout|Cache-Conscious Structure Layout]] | PLDI 1999 (ECS)
	Chilimbi, Hill and Larus speed up pointer-heavy programs by clustering and coloring data into cache blocks (ccmorph, ccmalloc); background for the data-oriented layout ADR-006 already chose, since archetype columns sidestep the pointer structures it targets.
- [ ] [[Paper#The Essence of Entity Component System|The Essence of Entity Component System]] | ACM SAC 2026 (ECS)
	Tasnim and Zhao give archetype ECS a formal model of entity creation, component composition, system execution and archetype migration, with invariants; directly relevant to TechEngine's archetype `Scene`, as a check on its structural-mutation and determinism rules.
- [ ] [[Paper#Decoupling the Entity-Component-System Pattern using Semantic Traits for Reusable Realtime Interactive Systems|Decoupling the Entity-Component-System Pattern using Semantic Traits for Reusable Realtime Interactive Systems]] | IEEE SEARIS 2015 (ECS)
	Wiebusch and Latoschik add semantic traits to ECS so that entities can be classified after the fact, decoupling them from class definitions (Simulator X); background at most, because TechEngine's components are plain C++ types with no runtime semantic layer. The card's IEEE link (7854097) was not confirmed to be this paper, so the link points at the authors' PDF.
- [ ] [[Paper#A Mapping Study of the Entity Component System Pattern|A Mapping Study of the Entity Component System Pattern]] | IEEE/ACM GAS 2025 (ECS)
	Voisard, Serra, Politowski, Petrillo and Guéhéneuc map the ECS literature (25 relevant papers of 82) and find more reported benefits than downsides, possibly from novelty bias; a cheap index for choosing further ECS reading, not a source of design decisions for the archetype `Scene`.
- [ ] [[Paper#An Investigation of Data Storage in Entity-Component Systems|An Investigation of Data Storage in Entity-Component Systems]] | AFIT master's thesis 2022 (ECS)
	Compton's thesis; its Paper I is *Comparison of Archetypal Entity-Component Systems and Relational Databases*, the title the card carried. The card's link (etd/5042) was an unrelated AFIT thesis on MEMS resonators, so the link is this thesis's record (etd/5353). Background for how the archetype `Scene` stores components. Not read.


## Audio 🐄

- [ ] [[Paper#Sound Synthesis, Propagation, and Rendering: A Survey|Sound Synthesis, Propagation, and Rendering: A Survey]] | Survey preprint 2020 (Audio)
	Broad map of game and VR audio techniques before selecting specialized audio papers.
- [ ] [[Paper#Precomputed Acoustic Transfer: Output-sensitive, Accurate Sound Generation for Geometrically Complex Vibration Sources|Precomputed Acoustic Transfer: Output-sensitive, Accurate Sound Generation for Geometrically Complex Vibration Sources]] | ACM SIGGRAPH 2006 (Audio)
	James, Barbič and Pai precompute each rigid object's vibration modes and fit their sound radiation with multipole sources, which synthesizes contact sounds instead of playing recorded clips; C2 is miniaudio playback with no synthesis in scope, so this is background only. The card's CMU project link was replaced by Cornell's PDF.
- [ ] [[Paper#Parametric Directional Coding for Precomputed Sound Propagation|Parametric Directional Coding for Precomputed Sound Propagation]] | ACM SIGGRAPH 2018 (Audio)
	Raghuvanshi and Snyder bake a wave simulation per scene into a ~100 MB parametric encoding that a cheap runtime filter plays back with directional effects (the work behind Project Triton); background for a future C2 propagation step, which would be a bake stage beside ADR-025's pack bake rather than anything the engine needs before then.
- [ ] [[Paper#Precomputed Wave Simulation for Real-Time Sound Propagation of Dynamic Sources in Complex Scenes|Precomputed Wave Simulation for Real-Time Sound Propagation of Dynamic Sources in Complex Scenes]] | ACM SIGGRAPH 2010 (Audio)
	Raghuvanshi et al.'s first precomputed wave method stores early reflections per source-listener pair and late reverb per room; the 2018 directional-coding paper in this column supersedes it. The card's `PrecompWave` project link is now `PrecompWaveSim`, so it points at the Microsoft Research PDF instead.
- [ ] [[Paper#GSound: Interactive Sound Propagation for Games|GSound: Interactive Sound Propagation for Games]] | AES 2011 (Audio)
	Schissler and Manocha find reflection and diffraction paths with cheap CPU ray tracing, with no precomputation, so dynamic scenes work; the most practical of these audio cards for C2, as background for occlusion that could reuse Jolt's ray casts.
- [ ] [[Paper#Interactive Sound Propagation with Bidirectional Path Tracing|Interactive Sound Propagation with Bidirectional Path Tracing]] | ACM SIGGRAPH Asia 2016 (Audio)
	Cao, Ren, Schissler, Manocha and Zhou bring bidirectional path tracing with multiple importance sampling to acoustics, which is research-grade propagation well beyond C2's miniaudio playback; the card's title was the algorithm's name (Bidirectional Sound Transport), not the paper's.
- [ ] [[Paper#Synthesizing Sounds from Rigid-Body Simulations|Synthesizing Sounds from Rigid-Body Simulations]] | ACM SIGGRAPH / SCA 2002 (Audio)
	O'Brien, Shen and Gatchalian, SCA 2002, pp. 175-182: real-time modal sounds driven by an off-the-shelf rigid-body simulator. That fits the Audio row's "3D sound effects" alongside E9. Not read: objf.ai and the escholarship.org copy (uc/item/41k3f19n) were blocked from the lane's cloud session.
- [ ] [[Paper#Harmonic Shells: A Practical Nonlinear Sound Model for Near-Rigid Thin Shells|Harmonic Shells: A Practical Nonlinear Sound Model for Near-Rigid Thin Shells]] | ACM SIGGRAPH Asia 2009 (Audio)
	Chadwick, An and James, ACM TOG 28(5). The card's title and year were wrong, and the CMU link fails its certificate check, so the link is the Cornell PDF. Press coverage calls it offline (about an hour per demo), so it is background at most for the Audio row's real-time effects. Not read.


## REJECTED

- [ ] https://doi.org/10.1109/IROS.2012.6386109 (Physics)
	**MuJoCo: A physics engine for model-based control**: MuJoCo is a generalized-coordinate engine built for robotics control and optimization, while S1 is Jolt running authoritative game physics in the fixed phase.
- [ ] https://arxiv.org/abs/2103.16021 (Physics)
	**Fast and Feature-Complete Differentiable Physics for Articulated Rigid Bodies with Contact**: Nimble makes DART differentiable for robotics learning, and no roadmap item needs gradients through the simulation.
- [ ] https://arxiv.org/abs/2106.13281 (Physics)
	**Brax: A Differentiable Physics Engine for Large Scale Rigid Body Simulation**: Brax is a JAX simulator for reinforcement learning on accelerators, which does not match S1's Jolt-based authoritative physics.
- [ ] https://ieeexplore.ieee.org/document/10589638 (Physics)
	**A Review of Differentiable Simulators**: a survey of simulators that compute gradients for robotics and learning, and S1's Jolt-based authoritative physics needs no gradients through the simulation.
- [ ] https://arxiv.org/abs/2312.03297 (Physics)
	**SoftMAC: Differentiable Soft Body Simulation with Forecast-based Contact Model and Two-way Coupling with Articulated Rigid Bodies and Clothes**: an MPM soft-body simulator made differentiable for robotic manipulation, which matches neither S1's rigid-body Jolt lane nor any roadmap need for gradients.
- [ ] https://arxiv.org/abs/2509.20917 (Physics)
	**Efficient Differentiable Contact Model with Long-range Influence**: a contact model shaped for well-behaved gradients in differentiable rigid-body control, while S1 delegates contact to Jolt and needs no gradients.
- [ ] https://gpuopen.com/download/lightweight_attention-based_indirect_illumination.pdf (Rendering)
	**Lightweight Attention-Based Indirect Illumination**: a 2.2M-parameter neural network that predicts indirect light from reflective shadow maps, and no R1-R3 rung has global illumination or neural inference in it.
- [ ] https://research.nvidia.com/labs/rtr/publication/bitterli2020spatiotemporal/ (Rendering)
	**Spatiotemporal Reservoir Resampling for Real-Time Ray Tracing with Dynamic Direct Lighting**: ReSTIR resamples light samples across space and time for ray-traced direct lighting from millions of lights, and no rendering rung (R1 to R3) includes ray tracing.
- [ ] https://arxiv.org/abs/2204.07137 (Physics)
	**Accelerated Policy Learning with Parallel Differentiable Simulation**: centered on reinforcement-learning policy training, outside the engine roadmap.
- [ ] https://la.disneyresearch.com/publication/doc-differentiable-optimal-control-for-retargeting-motions-onto-legged-robots/ (Physics)
	**DOC: Differentiable Optimal Control for Retargeting Motions onto Legged Robots**: robot-control and hardware retargeting, outside the engine roadmap.
- [ ] https://github.com/awesome-physics/awesome-neural-physics
	Bibliography, not a paper to ingest. Keep as a discovery link if useful.
- [ ] https://gpuopen.com/advanced-rendering-research/
	Research index, not a paper to ingest. Keep as a discovery link if useful.




%% kanban:settings
```
{"kanban-plugin":"board","list-collapse":[false,null,false,false,false,false,null]}
```
%%