---

kanban-plugin: board

---

## TO VALIDATE 📋🤔



## TO VALIDATE - MIGUEL REVIEW🔍

- [ ] https://gdcvault.com/play/1021761/Adaptive-Virtual-Texture-Rendering-in - **Adaptive Virtual Texture Rendering in Far Cry 4** | GDC 2015 (Rendering)
	Could not resolve: gdcvault.com is blocked by this session's network policy, and its slides and video need a Vault login anyway. A web search confirms the title, the speaker (Ka Chen, Ubisoft Montreal) and the abstract: terrain materials baked into an adaptive virtual texture at 10 texels/cm over a 10 km world. It fits the Capability Map's static heightmap terrain (W3, *Later*) and not E5 or E6, whose terrain is voxel.
	Queued Nov 6 for the static heightmap terrain (W3), as the terrain side of material baking. A talk, not a paper.
- [ ] http://www.terathon.com/lengyel/Lengyel-VoxelTerrain.pdf - **Voxel-Based Terrain for Real-Time Virtual Simulations** | UC Davis PhD thesis 2010 (Rendering)
	Could not resolve: www.terathon.com and transvoxel.org are blocked by this session's network policy, and a web search found no other copy of the thesis, only later work that cites Transvoxel. If it is the Transvoxel thesis, it fits E6's terrain detail that drops off with distance, because its transition cells join voxel chunks of different resolutions without cracks.
	Lengyel. Queued Nov 6 for E6's distance detail. The link comes from a 2010 mailing-list post and was not opened.
- [ ] https://graphics.stanford.edu/courses/cs468-03-winter/Papers/ibsrb.pdf - **Impulse-based Simulation of Rigid Bodies** | ACM I3D 1995 (Physics)
	Mirtich and Canny model every contact as collision impulses; background for the S1 lane, since Jolt will own the solver and TechEngine will not write one.
- [ ] https://www.cs.toronto.edu/~jacobson/seminar/mueller-et-al-2007.pdf - **Position Based Dynamics** | JVCIR 2007 (Physics)
	The original PBD paper, which projects constraints on positions directly; background for S1 and for Jolt's soft bodies, not something the engine will implement itself.
- [ ] http://mmacklin.com/smallsteps.pdf (Physics)
	**Small Steps in Physics Simulation**: fixed-step substeps and XPBD stability; useful for the planned physics lane.
- [ ] https://arxiv.org/abs/2011.05538 - **Sound Synthesis, Propagation, and Rendering: A Survey** | Survey preprint 2020 (Audio)
	Broad map of game and VR audio techniques before selecting specialized audio papers.
- [ ] https://research.nvidia.com/labs/prl/zesch2023ncf/neuralcollision2023.pdf - **Neural Collision Fields for Triangle Primitives** | SIGGRAPH Asia 2023 (Physics)
	A learned 6D field that integrates triangle-triangle contact instead of sampling contact points; background reading at most for S1, because Jolt owns collision and a neural primitive does not fit an authoritative fixed-step server.
- [ ] https://sites.google.com/view/diffsim/ (Physics) (Nao encontrei paper mas achei interessante)
	Could not resolve: the Google Sites page is blocked by this session's network policy, and web searches for the URL found no paper, title or authors behind it.
- [ ] https://graphics.stanford.edu/papers/rigid_bodies-sig03/rigid_bodies.pdf - **Nonconvex Rigid Bodies with Stacking** | ACM SIGGRAPH 2003 (Physics)
	Guendelman, Bridson and Fedkiw stack nonconvex bodies with signed distance fields and shock propagation; background for S1, since Jolt owns contact and stacking.
- [ ] https://gamma.cs.unc.edu/BVH/ (Rendering)
	Could not resolve: the host is blocked by this session's network policy, and a web search found no paper behind the URL, only the GAMMA group's newer site at gamma.web.unc.edu.
- [ ] https://www.di.ens.fr/~zappa/readings/ppopp13.pdf - **Correct and Efficient Work-Stealing for Weak Memory Models** | PPoPP 2013 (Multi-threading/task graph)
	Lê, Pop, Cohen and Zappa Nardelli prove an optimized Chase-Lev deque correct on ARM and POWER and give a C11 version; the reference for P2's work-stealing deque memory orders.
- [ ] https://dl.acm.org/doi/10.1145/1073970.1073974 - **Dynamic Circular Work-Stealing Deque** | SPAA 2005 (Multi-threading/task graph)
	Chase and Lev's growable circular work-stealing deque, the algorithm behind most job systems; the base design for P2's work-stealing, read together with the PPoPP 2013 paper on its memory orders.
- [ ] https://dl.acm.org/doi/10.1145/324133.324234 - **Scheduling Multithreaded Computations by Work Stealing** | JACM 1999 (Multi-threading/task graph)
	Blumofe and Leiserson prove the randomized work-stealing scheduler's T1/P + O(T∞) time and S1·P space bounds, the theory behind Cilk; background for P2's work-stealing, which the Chase-Lev deque cards above would implement.
- [ ] https://www.gdcvault.com/play/1022186/Parallelizing-the-Naughty-Dog-Engine - **Parallelizing the Naughty Dog Engine Using Fibers** | GDC 2015 (Multi-threading/task graph)
	Christian Gyrling's talk on the fiber job system, frame-centric pipelining and allocators behind The Last of Us Remastered at 60 fps; a talk, not a paper, and a useful contrast for P1 and P2, since TechEngine's `JobSystem` runs plain tasks on threads and has no fibers.
- [ ] https://ieeexplore.ieee.org/document/6166348 - **A Design Pattern for Parallel Programming of Games** | IEEE HPCC 2012 (Multi-threading/task graph)
	AlBahnassi, Mudur and Goswami propose Sayl, a task-parallel pattern with data-flow dependencies whose task graph changes from frame to frame and spans frames; close to P1's executor problem, but the card said IEEE TCIAIG, search found the paper only at HPCC 2012, and the IEEE page was unreachable, so the id 6166348 was not confirmed against it.
- [ ] https://dl.acm.org/doi/10.1145/301618.301633 - **Cache-Conscious Structure Layout** | PLDI 1999 (ECS)
	Chilimbi, Hill and Larus speed up pointer-heavy programs by clustering and coloring data into cache blocks (ccmorph, ccmalloc); background for the data-oriented layout ADR-006 already chose, since archetype columns sidestep the pointer structures it targets.
- [ ] https://arxiv.org/abs/2606.14919 - **The Essence of Entity Component System** | ACM SAC 2026 (ECS)
	Tasnim and Zhao give archetype ECS a formal model of entity creation, component composition, system execution and archetype migration, with invariants; directly relevant to TechEngine's archetype `Scene`, as a check on its structural-mutation and determinism rules.
- [ ] https://downloads.hci.informatik.uni-wuerzburg.de/2015-ieeevr-searis-semantic-traits.pdf - **Decoupling the Entity-Component-System Pattern using Semantic Traits for Reusable Realtime Interactive Systems** | IEEE SEARIS 2015 (ECS)
	Wiebusch and Latoschik add semantic traits to ECS so that entities can be classified after the fact, decoupling them from class definitions (Simulator X); background at most, because TechEngine's components are plain C++ types with no runtime semantic layer. The card's IEEE link (7854097) was not confirmed to be this paper, so the link now points at the authors' PDF.
- [ ] https://arxiv.org/abs/2504.14815 - **A Mapping Study of the Entity Component System Pattern** | IEEE/ACM GAS 2025 (ECS)
	Voisard, Serra, Politowski, Petrillo and Guéhéneuc map the ECS literature (25 relevant papers of 82) and find more reported benefits than downsides, possibly from novelty bias; a cheap index for choosing further ECS reading, not a source of design decisions for the archetype `Scene`.
- [ ] https://scholar.afit.edu/etd/5042/ - **Comparison of Archetypal Entity-Component Systems and Relational Databases** | AFIT 2021 (ECS)
	Could not resolve: scholar.afit.edu is unreachable from this session, and search found no AFIT thesis with this title; the closest is Compton's *An Investigation of Data Storage in Entity-Component Systems* (AFIT 2022, scholar.afit.edu/etd/5353), so 5042 may be a different thesis.
- [ ] https://dl.acm.org/doi/10.1145/3152778 - **A Survey on Software Architectures for Game Engines** | ACM CIE 2017 (ECS)
	Could not resolve: dl.acm.org is unreachable from this session, and searches for the DOI and the title in ACM Computers in Entertainment found no matching paper or authors.
- [ ] https://www.cs.ubc.ca/~pai/papers/KrySound01.pdf (Audio)
	Could not resolve: the PDF host is unreachable from this session, and no paper titled *Continuous Contact Simulation for Sound* exists in search; the closest are van den Doel, Kry and Pai's *FoleyAutomatic* (SIGGRAPH 2001) and Kry and Pai's *Continuous Contact Simulation for Smooth Surfaces* (TOG 2003).
- [ ] https://www.graphics.cornell.edu/pubs/2006/JBP06.pdf - **Precomputed Acoustic Transfer: Output-sensitive, Accurate Sound Generation for Geometrically Complex Vibration Sources** | ACM SIGGRAPH 2006 (Audio)
	Recommend reject: James, Barbič and Pai precompute each rigid object's vibration modes and fit their sound radiation with multipole sources, which synthesizes contact sounds instead of playing recorded clips; C2 is miniaudio playback with no synthesis in scope, and the card's CMU project link was replaced by Cornell's PDF.
- [ ] https://www.microsoft.com/en-us/research/wp-content/uploads/2018/10/paramd.pdf - **Parametric Directional Coding for Precomputed Sound Propagation** | ACM SIGGRAPH 2018 (Audio)
	Raghuvanshi and Snyder bake a wave simulation per scene into a ~100 MB parametric encoding that a cheap runtime filter plays back with directional effects (the work behind Project Triton); background for a future C2 propagation step, which would be a bake stage beside ADR-025's pack bake rather than anything the engine needs before then.
- [ ] https://www.microsoft.com/en-us/research/wp-content/uploads/2016/10/PrecomputedWaveSimSoundPropagation.pdf - **Precomputed Wave Simulation for Real-Time Sound Propagation of Dynamic Sources in Complex Scenes** | ACM SIGGRAPH 2010 (Audio)
	Recommend reject: Raghuvanshi et al.'s first precomputed wave method stores early reflections per source-listener pair and late reverb per room, and the 2018 directional-coding paper above supersedes it; the card's `PrecompWave` project link is now `PrecompWaveSim`, so it points at the Microsoft Research PDF instead.
- [ ] https://gamma.cs.unc.edu/GSOUND/gsound_aes41st.pdf - **GSound: Interactive Sound Propagation for Games** | AES 2011 (Audio)
	Schissler and Manocha find reflection and diffraction paths with cheap CPU ray tracing, with no precomputation, so dynamic scenes work; the most practical of these audio cards for C2, as background for occlusion that could reuse Jolt's ray casts.
- [ ] https://kunzhou.net/2016/sound-transport.pdf - **Interactive Sound Propagation with Bidirectional Path Tracing** | ACM SIGGRAPH Asia 2016 (Audio)
	Recommend reject: Cao, Ren, Schissler, Manocha and Zhou bring bidirectional path tracing with multiple importance sampling to acoustics, which is research-grade propagation well beyond C2's miniaudio playback; the card's title was the algorithm's name (Bidirectional Sound Transport), not the paper's.
- [ ] https://objf.ai/papers/Obrien-2002-SSF/Obrien-2002-SSF.pdf - **Synthesizing Sounds from Rigid-Body Simulations** | ACM SIGGRAPH / SCA 2002 (Audio)
	Could not resolve: objf.ai is blocked from the lane's cloud session (proxy 403), and so is the escholarship.org copy (uc/item/41k3f19n). A web search confirms O'Brien, Shen and Gatchalian, SCA 2002, pp. 175-182: real-time modal sounds driven by an off-the-shelf rigid-body simulator. That fits the Audio row's "3D sound effects" alongside E9, but the paper itself was not read.
- [ ] http://graphics.cs.cmu.edu/projects/shells/ - **Harmonic Shells: A Practical and High-Performance Method for Elastic Sound Synthesis** | ACM SIGGRAPH Asia 2012 (Audio)
	Could not resolve: graphics.cs.cmu.edu and the Cornell copy (research.cs.cornell.edu/HarmonicShells/HarmonicShells09.pdf) are blocked from the lane's cloud session. A web search says the card is wrong: the paper is **Harmonic Shells: A Practical Nonlinear Sound Model for Near-Rigid Thin Shells**, Chadwick, An and James, ACM TOG 28(5), SIGGRAPH Asia 2009, with its page at cs.cornell.edu/projects/HarmonicShells. The press coverage calls it offline (about an hour per demo), which would mean recommend reject for the Audio row's real-time effects. The paper itself was not read.
- [ ] https://gdcvault.com/play/1020791/Approaching-Zero-Driver-Overhead-in - **Approaching Zero Driver Overhead in OpenGL** | GDC 2014 (Rendering)
	Sellers (AMD), Foley (Intel), Everitt and McDonald (NVIDIA) show how OpenGL cuts per-draw cost: multi-draw indirect with the draw count read from a buffer, persistent-mapped buffers, texture arrays and bindless textures; the GL reference for R1's draw submission, which v1 built on `glMultiDrawElementsIndirect`. A talk, not a paper; the GDC Vault page is partly paywalled, and the slides are public on SlideShare.
- [ ] https://advances.realtimerendering.com/s2020/RenderingDoomEternal.pdf - **Rendering the Hellscape of Doom Eternal** | SIGGRAPH 2020 Advances in Real-Time Rendering in Games (Rendering)
	id Software's forward renderer at a high frame rate; background for R1's hundreds of lights and its draw submission. Search found only the PDF link, so the speakers and what the talk covers are not confirmed.
- [ ] https://userpages.cs.umbc.edu/olano/papers/aps/ - **Appearance-Preserving Simplification** | ACM SIGGRAPH 1998 (Rendering)
	Could not resolve: userpages.cs.umbc.edu is blocked from the lane's cloud session, and so are the mdsoar.org copy and the ACM page (DOI 10.1145/280814.280832). A web search confirms Cohen, Olano and Manocha, SIGGRAPH 1998, pp. 115-122: the simplifier filters only positions and keeps colour and normals in texture and normal maps over the mesh's parameterization, which is the baking side of R7's mesh LOD. The paper itself was not read.
	Queued Nov 6 for R7's mesh LOD, after S10-D9 kept atlas baking out of the merge.
- [ ] https://mgarland.org/files/papers/quadric2.pdf - **Simplifying Surfaces with Color and Texture using Quadric Error Metrics** | IEEE Visualization 1998 (Rendering)
	Could not resolve: mgarland.org and dblp are blocked from the lane's cloud session. A web search confirms Garland and Heckbert, IEEE Visualization 1998 (sources disagree on the pages, 263-269 or 279-286): edge collapse with quadrics extended over per-vertex colour and texture coordinates. That is the attribute-aware simplifier R7's LOD would get through meshoptimizer, which S10-D10 decided to add to the editor's build (S10-T19). The paper itself was not read.
	Queued Nov 6 for R7's mesh LOD.
- [ ] https://microsoft.com/en-us/research/wp-content/uploads/2017/01/isochart.pdf - **Iso-charts: Stretch-driven Mesh Parameterization using Spectral Analysis** | Eurographics SGP 2004 (Rendering)
	Zhou, Snyder, Guo and Shum build a texture atlas automatically, using an MDS (isomap) embedding with graph-cut chart boundaries to bound stretch; it is how R7's baked LOD mesh could get the UV set of its own that [[Content Pipeline - Design]] gives it, most likely through an existing library (UVAtlas implements it) rather than code of ours.
	Queued Nov 6 for R7's baked LOD atlases.
- [ ] https://www.cs.ubc.ca/labs/imager/tr/2018/BoxCutter/Limper2018_BoxCutter.pdf - **Box Cutter: Atlas Refinement for Efficient Packing via Void Elimination** | ACM SIGGRAPH 2018 (Rendering)
	Could not resolve: www.cs.ubc.ca, publica.fraunhofer.de and the ACM page are blocked from the lane's cloud session. A web search confirms Limper, Vining and Sheffer, ACM TOG 37(4), SIGGRAPH 2018: it cuts large empty boxes out of an atlas and repacks the charts, about 68% better packing at a 50% boundary-length cap. It would tighten R7's baked LOD atlases, a refinement after charting. The paper itself was not read.
	Queued Nov 6 for R7's baked LOD atlases.
- [ ] https://cragl.cs.gmu.edu/seamless/ - **Seamless: Seam Erasure and Seam-Aware Decoupling of Shape from Mesh Resolution** | ACM SIGGRAPH Asia 2017 (Rendering)
	Could not resolve: cragl.cs.gmu.edu and the alecjacobson.com copy of the PDF are blocked from the lane's cloud session. A web search confirms Liu, Ferguson, Jacobson and Gingold, ACM TOG 36(6), SIGGRAPH Asia 2017: seam erasure, and edge-collapse conditions that keep one seam-free texture valid at every LOD. For R7 it is the option of keeping the source's UVs and textures instead of baking a new atlas per LOD. The paper itself was not read.
	Queued Nov 6 for R7's baked LOD atlases.
- [ ] https://advances.realtimerendering.com/s2018/MaterialAdvancesInWWII-course_notes.pdf - **Material Advances in Call of Duty: WWII** | SIGGRAPH 2018 Advances in Real-Time Rendering in Games (Rendering)
	Chan fits a cheap diffuse BRDF to a simulation of light bouncing between Lambertian GGX microfacets, so rough surfaces flatten and smooth ones round; it is the diffuse lobe [[Lighting - Design]] chose on Dec 8. Read in full for S12-D6 (§5 and the appendix); the slides are a separate PDF at the same path without `-course_notes`.
- [ ] https://www.jcgt.org/published/0008/01/03/paper.pdf - **A Multiple-Scattering Microfacet Model for Real-Time Image-based Lighting** | JCGT 2019 (Rendering)
	Fdez-Agüera adds the energy a single-scattering GGX lobe loses under sky lighting, from the split sum's own table and no other; it is the sky's specular in [[Lighting - Design]]. Read in full for S12-D6.
- [ ] https://blog.selfshadow.com/publications/turquin/ms_comp_final.pdf - **Practical multiple scattering compensation for microfacet models** | ILM technical report, cited as 2018 and as 2019 (Rendering)
	Turquin scales the single-scattering lobe by (1 − Ess) / Ess to restore the lost energy, which is the line Filament uses; it is the lights' energy compensation in [[Lighting - Design]]. Read in full for S12-D6; it also restates Kulla and Conty 2017.
- [ ] https://graphics.stanford.edu/papers/envmap/envmap.pdf - **An Efficient Representation for Irradiance Environment Maps** | ACM SIGGRAPH 2001 (Rendering)
	Ramamoorthi and Hanrahan light diffuse surfaces from 9 spherical harmonic coefficients with an average error under 3% for any lighting; it is how the sky's diffuse is stored in [[Lighting - Design]]. Read for S12-D6 at its constants and error bound.
- [ ] https://developer.nvidia.com/gpugems/gpugems3/part-iii-rendering/chapter-20-gpu-based-importance-sampling - **GPU-Based Importance Sampling** | GPU Gems 3, 2007 (Rendering)
	Colbert and Křivánek pick each sample's source mip from its solid angle, so a few dozen samples filter an environment map; it is the sky's prefilter in [[Lighting - Design]]. A book chapter, not a paper; its equations are images, so only the prose was read for S12-D6.
- [ ] https://arxiv.org/abs/2410.18026 - **EON: A practical energy-preserving rough diffuse BRDF** | JCGT 2025 (Rendering)
	Portsmouth, Kutz and Hill make Oren-Nayar reciprocal and energy preserving, and OpenPBR 1.1 adopted it; [[Lighting - Design]] turned it down for Chan's on Dec 8, because it does not round smooth surfaces and gives no way to light it from a sky. Read for S12-D6 without its reference list.
- [ ] https://faculty.digipen.edu/~gherron/references/References/ShadowAlgorithms/ParallelSplitShadowMaps.pdf - **Parallel-Split Shadow Maps for Large-scale Virtual Environments** | ACM VRCAI 2006 (Rendering)
	Zhang, Sun, Xu and Lun split the view frustum into depth ranges with one shadow map each, the idea behind cascaded sun shadows. Queued Dec 8 for E3's shadow Design card; the link is a university copy and was not opened.
- [ ] https://www.intel.com/content/www/us/en/developer/articles/technical/sample-distribution-shadow-maps.html - **Sample Distribution Shadow Maps** | ACM I3D 2011 (Rendering)
	Lauritzen, Salvi and Lefohn place and size the cascades from the depth samples the frame actually has, against parallel-split's fixed ranges. Queued Dec 8 for E3's shadow Design card; Intel's article page, not opened.
- [ ] https://developer.download.nvidia.com/shaderlibrary/docs/shadow_PCSS.pdf - **Percentage-Closer Soft Shadows** | SIGGRAPH 2005 sketch (Rendering)
	Fernando widens the shadow filter with the distance between blocker and receiver, so shadows harden near contact. Queued Dec 8 for E3's shadow Design card; not opened.
- [ ] https://momentsingraphics.de/I3D2015.html - **Moment Shadow Mapping** | ACM I3D 2015 (Rendering)
	Peters and Klein store four depth moments per texel so a shadow map can be filtered like a texture, in 64 bits per texel. Queued Dec 8 for E3's shadow Design card; the author's page, not opened.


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


## Physics 🍎



## Multi-threading/task graph ➕

- [ ] [[Paper#Taskflow: A Lightweight Parallel and Heterogeneous Task Graph Computing System|Taskflow: A Lightweight Parallel and Heterogeneous Task Graph Computing System]]
- [ ] [[Paper#Exploring Scheduling Algorithms for Parallel Task Graphs: A Modern Game Engine Case Study|Exploring Scheduling Algorithms for Parallel Task Graphs: A Modern Game Engine Case Study]] | Euro-Par 2022 (Multi-threading/task graph)
	Scheduling measurements from game-engine task graphs; the reported gains come from a simulator.


## ECS 👻

- [ ] [[Paper#Exploring the Theory and Practice of Concurrency in the Entity-Component-System Pattern|Exploring the Theory and Practice of Concurrency in the Entity-Component-System Pattern]] | PACMPL / OOPSLA 2025 (ECS)
	Deterministic concurrent ECS systems; directly relevant to Scene and the parallel executor.


## Audio 🐄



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