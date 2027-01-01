# Lighting: Design

> How the renderer lights a pixel: the lit model, the light units, the image and the sky. It
> hangs off [[Renderer - Design]], R1's hub, which keeps the frame, the device and the
> materials. Plan and ground lighting work from here.

**Module:** `client` (the light loop, the passes, the sky's prefilter) · `core` (the light
components and `SkyLight`)
**Kind:** system
**Status:** designed on 2026-12-08 (S12-D6) against engine `78931f43`. The image and the GPU
zones are built (S13-T1, #267, `ea44f329`, Dec 11; § *The image as built*), and so is the
surface (S13-T3, #269, `98ce54e6`, Dec 12; § *The surface as built*), and so is the lit model
with the sun (S13-T4, #270, `180dc00a`, Dec 12; § *The lit model as built*), and so are the local
lights (S13-T5, #273, `ef5c069e`, Dec 14; § *The local lights as built*), and so is the sky: its
background (S13-T14, #282, `0bbd3f1e`, Dec 17) and its light (S13-T17, #283, `7a282c67`, Dec 17;
§ *The sky as built*).
**ADRs:** [[ADR-029 - Materials, surfaces and lobes]] §2 §6 ·
[[ADR-028 - Render device seam and frame packets]] §5 ·
[[ADR-013 - Profiler (Tracy-backed instrumentation)]] §8, amended 2026-12-08
**Product:** [[Renderer - Brief]] · **Research:** § *Sources* below,
[[Renderer - Materials Paper Report]], [[Renderer - Clustered Shading Report]]

## Purpose

ADR-029 §2 splits lighting into a surface that fills inputs, lobes that reflect one light, and
a light loop that the engine owns. This note fills in the lobes' formulas, the units every
light is given in, the HDR image the loop writes into, and how the sky image lights the scene
and draws behind it. E2's showcase needs a sun, a few local lights and the sky; hundreds of
local lights wait for E2b's tiles and depth bins, and shadows for E3.

## Decided: the lit model

| What | Call | Ref |
|---|---|---|
| The specular lobe | GGX with α = perceptual roughness², the height-correlated Smith visibility term in its full form with two square roots, and Schlick's Fresnel with f90 = 1. The cheaper form without roots stays out: Filament keeps it for mobile, and Heitz shows the separable form always overestimates shadowing. | S12-D6, Dec 8; § *The lit model's formulas* |
| A dielectric's reflectance | A `specular` value from 0 to 1 on the material, default 0.5, with F0 = 0.08 × specular, as in Unreal's Default Lit. A metal's F0 is its base colour. The value fits in the material record's spare padding at offset 84, so the record stays 96 bytes. `.tematerial` version 2 stores it as the file's last field, and a version 1 file is refused, because migration happens only between engine releases (ADR-016 §4, amended Dec 11). | Miguel, Dec 8; as built, S13-T2 (#268) |
| glTF's specular and IOR at import | Import writes `specular` = 0.5 and reads neither `KHR_materials_specular` nor `KHR_materials_ior`, although assimp v6.0.5 passes both through, as `AI_MATKEY_SPECULAR_FACTOR` (with `AI_MATKEY_COLOR_SPECULAR`) and `AI_MATKEY_REFRACTI`. A later reader must check that the source is glTF, because OBJ and FBX fill the same keys with other meanings. It must also know that assimp adds no specular keys when the factor is 0 and the colour is white, so an explicit 0 looks like an absent extension. | S13-T2, Dec 12 |
| What the lobes see | The engine converts glTF's terms before lighting: diffuse albedo = base colour × (1 − metallic), F0 = lerp(0.08 × specular, base colour, metallic), and F90 = 1. The lobes read diffuse albedo, F0, F90, roughness, the normal, occlusion and emissive, and never metallic. Those are a Substrate slab's inputs, so a later layered material extends this struct instead of rewriting the lobes; the slab tree itself waits for the ADR that ADR-029's consequences name. Filament converts at the same point. | Miguel, Dec 8 |
| Two structs, not one | The surface fills `SurfaceInputs` in glTF's terms, ADR-029 §1's list plus `specular`. The engine's `toShadingInputs` converts it into `ShadingInputs`, which the lobes read. The card asked for one converted struct, but ADR-029 §1 gives a surface metallic, and the Metallic view mode reads it. A developer surface (E11) then never writes the conversion. | Miguel, Dec 12 (S13-T3 `/card-start`) |
| Emissive's unit | cd/m², the sky's unit, scaled by the camera's exposure like every light. A factor of 1.0 shows in a scene view at EV 0 and vanishes under a sun at EV 15. Import multiplies `KHR_materials_emissive_strength` into the factor, as it has since S10-T23 (#203). | Miguel, Dec 12 (S13-T3 `/card-start`) |
| The diffuse lobe | Chan's multiscattering diffuse from *Call of Duty: WWII* (2018), not Lambert. It flattens rough surfaces and rounds smooth ones, and it removes the energy the specular takes. | Miguel, Dec 8; § *Chan's diffuse* |
| Energy compensation for the lights | Turquin's scaled lobe: the specular is multiplied by 1 + F0 × (1/Ess − 1), with Ess from the DFG table. It is Filament's form. | S12-D6, Dec 8 |
| Energy compensation for the sky | Fdez-Agüera's split for the sky's specular, from the same table. The sky's diffuse skips its `Ed` correction, because Chan's fit already removes the specular's share. | S12-D6, Dec 8 |
| The DFG table | 128 × 128, `Rgba16F`, rendered at startup by one fragment pass, with no compute. Red and green hold the specular's scale and bias, blue holds Chan's diffuse integrated over the hemisphere, and alpha is free. The lit pass card builds it. | S12-D6, Dec 8; § *The DFG table* |
| The DFG table's shader | `.terenderer`'s fifth shader field, `dfgShader` (version 5), filled from a `Dfg` shader by the startup refresh, as `Final` arrived with S13-T1. The table is rendered whenever that shader arrives, so at startup and again on *Reload shaders*. | Miguel, Dec 12 (S13-T4 `/card-start`) |
| The roughness floor | Perceptual roughness 0.045, applied in `toShadingInputs`, so the data view modes still show the material's value. The shader math is in 32-bit floats, which is Frostbite's case for 0.045; Filament's document asks for 0.089 because its math is in half floats. The colour target is half float, though: a mirror metal facing a 100,000 lux sun at EV 15 peaks near 49,000, close to the format's 65,504. So the lit colour is clamped to 65,504 before it is written, and an Inf never reaches the tonemap. | Miguel, Dec 12 (S13-T4 `/card-start`) |
| Highlights smaller than a pixel | `toShadingInputs` widens the roughness by Equation 13 of [[Paper#Stable Geometric Specular Antialiasing with Projected-Space NDF Filtering]]: α̃² = α² + min(2σ²(‖Δn_u‖² + ‖Δn_v‖²), 0.18), with σ² = 1/(2π) and the screen derivatives of the mapped normal. The sun, the local lights, the sky and the DFG lookup all read the result, and the *Roughness* view still shows the material's value. The derivatives are taken in `evaluateSurface`, because they are undefined after a cut-out's `discard`. It cannot see across a triangle's edge, so a highlight on a thin silhouette stays. | S14-T23 (#300), Dec 21 |
| Bumps that a normal map's mips lose | Import adds them to the roughness in the packed ORM's mips ([[Content Pipeline - Design]] § *Roughness from the normal map*). Its limit is separate from Equation 13's. | Miguel, Dec 21 (S14-T23 `/card-start`) |
| A light behind the surface | The sun's and the local lights' specular is cut to 0 where n_v · l ≤ 0, with n_v the vertex normal, because only the normal map faces such a light. The diffuse does not change. The triangle's own normal removed more sparkles in the offline test, but it can show facets on smooth low-poly meshes. E3's shadows are not expected to replace the cut: E3 plans them for the sun only, and Sponza's ivy leaves are single sheets, whose far side a shadow map would probably still count as lit. That last part is reasoning, not a measurement. | Miguel, Dec 21 (S14-T23 `/card-start`) |
| Shadows | None in E2 ([[Renderer - Brief]] § *Decided*). The light loop multiplies each light by a visibility factor that is 1 in E2, which is where E3's shadows enter (ADR-029 §2). E3 gets its own Design card, which adds § *Shadows* to this note. | Miguel, Dec 8 |

## Decided: lights, the image and the sky

| What | Call | Ref |
|---|---|---|
| Point light units | Luminous intensity I = Φ / 4π, from the component's lumens. | ADR-029 §6; § *Light units and falloff* |
| Spot light units | I = Φ / (2π(1 − cos θ)), with θ the component's outer half angle, so a narrower cone is brighter, as in Unreal. Frostbite's Φ / π was turned down. | Miguel, Dec 8 |
| Which cone a spot light accepts | The outer angle is held to 0.5-90° and wins; the inner angle is held to at least 0.1° below it. So every cone is full on its axis, a zero-width cone is the thinnest beam (0.5°), and a hard edge is a 0.1° fade. `SpotLight::getCone()` holds the rule, and the light buffer and the visualizer both read it. | Miguel, Dec 23 (S14-T8 `/card-start`); § *Light units and falloff* |
| A light's colour | Each channel is held to 0-1 when it is edited, on all three light types. A negative channel would take light out of the scene, and a channel above 1 would be a second way to set the brightness. | Miguel, Dec 23 (S14-T8); [[Serialization - Design]] § *Field ranges* |
| Falloff | Inverse square with a 1 cm floor, windowed to reach zero at the light's range; the cone fades between its inner and outer angles and is squared. Both are Frostbite's. | S12-D6, Dec 8 |
| The sun | Its illuminance in lux, and a disk for the specular only: the light direction moves to the closest point on the sun's disk, as in Frostbite. `DirectionalLight` gains an angular diameter, default 0.53°. | S12-D6, Dec 8 |
| Which light is the sun | The `DirectionalLight` whose `sun` flag is set, as Unreal marks its atmosphere's sun. When several are set, the first in hierarchy order wins, the main camera's rule; a scene with none has no direct light. Other directional lights do not light the scene. Finding and counting a flagged component is one core helper that `Camera::main` uses too, and extraction puts the sun's index in the packet beside `mainCamera`. The editor's half (a tick that clears the others, a second light added unticked, the load warning) landed with S13-T14, shared with `Camera` and `SkyLight` ([[Editor - Design]] § *Decided*, *One flagged component per scene*). | Miguel, Dec 12 (S13-T4 `/card-start`) |
| Local lights | Point and spot lights go into one light buffer, and a pixel shades only the lights set in both its tile and its depth bin ([[Renderer - Design]] § *Many lights: tiles and depth bins*). Until S15-T11 (#324), every pixel looped over all of them, which Miguel had accepted as a known stand-in. The sun is not in the buffer, because it reaches every pixel. | Miguel, Dec 8; S15-D1, Dec 29 |
| Light interpolation | Lights are interpolated by `Entity`, as instances are, the sun included. The matrix is lerped column by column, as an instance's is, and a light's record normalizes its -Z axis, so a turning spot light keeps a unit direction. `S15-T13` slerps the instances' rotation and leaves the lights as they are ([[Renderer - Design]] § *Many objects: interpolation*). The packet's other cameras stay as extracted, because only their visualizers read them. | S12-D6, Dec 8; the matrix, Miguel, Dec 14 (S13-T5 `/card-start`) |
| The image | View targets become `Rgba16F`. The lit pass scales by the camera's exposure, 1 / (1.2 × 2^EV100). A final pass applies a simple tonemap and the sRGB encode, which leaves the forward fragment stage. The tonemap curve itself stays with E2's final image card. | S12-D6, Dec 8 |
| The simple curves | Three, until the final image card: Khronos PBR Neutral (the default), Reinhard on luminance, and Narkowicz's fit of ACES, plus *None*, which applies no curve, so values above 1 clip in the sRGB encode (Miguel, Dec 11 review). `.terenderer` names one in a `tonemap` field, which the startup refresh keeps, and the runtime uses it. The *Renderer* panel's *Settings* section shows the field read-only, since it is what an export ships, and its *Debug* section can override it for the scene view only, as a preview that is never saved. The preview lists only the curves and starts on the project's; picking the project's curve ends the override. The field itself is edited in the Inspector, on the `.terenderer` file, since S14-T12 (#308). | Miguel, Dec 11 (S13-T1 `/card-start`) |
| E2's finished image | It adds no effect: one of the built curves becomes the default, chosen by eye on Sponza and Bistro. Bloom and auto-exposure stay in R2, for E3 ([[Roadmap]]). | Miguel, Dec 29 (S14-D3) |
| Debug view modes and the image | Only the Lit view mode takes the exposure and the curve. Every other mode gets only the sRGB encode, so a mode that shows a material input shows its value, as Unity's debug views do. | Miguel, Dec 11 (S13-T1 `/card-start`) |
| A data view's byte | Roughness, Metallic, Occlusion and Normals show data, not colour, so the forward stage writes the value decoded from sRGB and the final pass's encode returns it as its own byte: 0.5 shows as 128, the byte the packed map holds. There is no Base Colour mode, because Unlit already shows the base colour. | Miguel, Dec 12 (S13-T3 `/card-start`) |
| The scene view's exposure | The scene view takes the main camera's exposure, or 0 when the scene has no main camera, so lighting judged in the scene view matches the game view. `EditorSnapshot::getSceneViewExposure` holds that rule, and the *Renderer* panel's *Debug* section shows its value and which of the two it came from (S14-T7, #295). | Miguel, Dec 11 (S13-T1 `/card-start`) |
| The sky | A `SkyLight` component, as Unreal names it. It holds the sky image, an intensity scale and *Draw as background*, on by default. A scene has at most one active `SkyLight`, kept the way the main camera is kept. | Miguel, Dec 8 |
| The sky's prefilter | At load, on the GPU, into an `Rgba16F` cubemap: one pass turns the equirect image into a cube, then each mip is filtered for a roughness by filtered importance sampling, and the same work yields 9 spherical harmonic coefficients for the diffuse. The device gains cubemaps and render targets of one face and one mip level. | S12-D6, Dec 8; § *The sky* |
| The prefilter's source | A source cube that lives as long as the renderer, about 4 MB, created with the output cube and reused by every bake. Freeing it after a bake was the first call, reversed by Miguel on Dec 17: destroying it makes its bindless handle non-resident while queued bake passes may still read it, which is undefined, and the sky code has no frame fence to wait on. One pass per face fills its mip 0 from the equirect image through `equirectUv`, then the device's `generateMipmaps` builds its box-filtered chain, so the prefilter reads it with § *The sky's formulas*' Ωp unchanged. The output cube's own mips cannot be the source, because they hold the prefiltered result. Reading the image's import mips instead was turned down: its Ωp would change with latitude, a formula no source gives. | Miguel, Dec 17 (S13-T17 `/card-start`) |
| The SH sum without compute | One fragment pass into a 9 × 1 `Rgba16F` texture. Fragment i sums Y_i × L × the texel's solid angle over the source cube's 16 × 16 mip, which holds box-filtered radiance, not a prefiltered one, and stores the sum pre-convolved with the cosine lobe (§ *The sky's formulas*). The forward pass reads the 9 texels. A CPU sum was turned down, because it stalls on the read-back and puts the basis in both C++ and GLSL. | Miguel, Dec 17 (S13-T17 `/card-start`) |
| The bake's shaders | `.terenderer` version 7 gains `skyCubeShader`, `skyPrefilterShader` and `skyShShader`, one per pass, as `dfgShader` and `skyShader` arrived. The bake reruns when any of them arrives, as the DFG table does, and when the active `SkyLight`'s image changes. | Miguel, Dec 17 (S13-T17 `/card-start`) |
| The cube's mips | 256² at mip 0, down to 16 × 16, so five mips with the last one at roughness 1. | Miguel, Dec 17 (S13-T17 `/card-start`) |
| Bright samples in the prefilter | Each prefilter sample is compressed before it is averaged, as Filament's runtime prefilter does: luminance up to 1024 passes unchanged, and above it is squeezed smoothly towards 16384 (Karis 2013, *Tone mapping*). The prefilter takes 1024 samples a texel, Filament's default. A sun painted into the image lit rough surfaces as a whorl of spots, because the few samples that hit it outweighed all the others; compression trades part of that sun's energy on rough surfaces for a smooth result. Mip 0 is one fetch and is not compressed, so a mirror shows the sun at full brightness. This reverses the card's "this card adds no clamp" for the prefilter only: the background, mip 0 and the SH are not compressed. | Miguel, Dec 17 (S13-T17, after the bake showed the pattern) |
| The sky and occlusion | The surface's occlusion multiplies both of the sky's terms, the diffuse and the specular, and never a direct light (§ *The surface's formulas*). Frostbite's specular occlusion is a later upgrade. | Miguel, Dec 17 (S13-T17 `/card-start`) |
| The sky's reflection and the horizon | A normal map can tilt the reflected ray into the surface, where the sky is hidden. `lightSky` therefore scales the sky cube's radiance by h², with h = clamp(1 + 3 (r·n_v), 0, 1), where r is the reflected ray and n_v the vertex normal, flipped for a back face as the mapped normal is. The method is Russell's (2015, *Horizon Occlusion for Normal Mapped Reflections*), as Filament's § *Horizon specular occlusion* also uses. The 3 (`HORIZON_FADE`) was tuned on Sponza and is from no paper; it ends the reflection about 19° below the horizon. The sky's diffuse and multiple-scattering terms, which read the SH, do not change, and neither do direct lights. | Miguel, Dec 21 (built with S14-T15, #298) |
| The background stays on the image | The background keeps sampling the 2D equirect image. A 256² mip 0 would give about 256 pixels across a 90° view. Both go through `equirectUv`, so they agree. | Miguel, Dec 17 (S13-T17 `/card-start`) |
| The background draws in Lit only | The *Sky* pass runs before the forward pass, only in the Lit view mode, scaled by the `SkyLight`'s intensity and the camera's exposure; every other mode keeps the clear colour. The sky ignores its entity's transform, and the image's centre column faces −Z. | S13-T14 (#282), Dec 17 |
| A sun inside the sky image | Left to the user: paint it out, or use a sky without one. The image field's tooltip says so. The background, mip 0 and the SH keep it at full strength; only S13-T17's prefilter compresses it on rough surfaces (*Bright samples in the prefilter*). | S13-T14 (#282), Dec 17 |
| GPU zones | They land with the lit pass's first card, one per render pass. The GL device opens a zone in `beginRenderPass` and closes it in `endRenderPass`, on a static source-location record that the pass's call site declares and its description carries, so every zone name is a literal (ADR-013 §6). The null device skips them by ignoring that field. The grid and the shapes draw inside the view's pass, so they share its zone. | Miguel, Dec 8; the device as the owner, Dec 11 (S13-T1 `/card-start`); ADR-013 §8, amended 2026-12-08 |
| The order | The image and the zones, then the surface, then the lit model with the sun, then local lights, then the sky. Culling the local lights stays E2b's. | Miguel, Dec 8 |
| The surface comes first | The forward pass reads every input of the standard material (ADR-029 §7) before any light uses them, and view modes show each input. Khronos's MetalRoughSpheres and normal tangent test models are the test scenes: fixed materials across the whole metallic and roughness grid, under lights that the inspector already edits live. | Miguel, Dec 8 |

## The light loop

```mermaid
flowchart LR
    S["Surface inputs<br/>base colour, roughness, metallic,<br/>specular, normal, occlusion"] --> L
    Sun["The sun<br/>lux, disk for specular"] --> L["Light loop<br/>per light: falloff, cone,<br/>visibility = 1 in E2"]
    B["Light buffer<br/>point and spot"] -->|"the lights in the<br/>pixel's tile and depth bin"| L
    L --> Lo["Lobes<br/>Chan diffuse, GGX specular,<br/>Turquin compensation"]
    Sky["Sky<br/>prefiltered cube, SH, DFG"] --> A["Ambient term<br/>Fdez-Agüera specular,<br/>SH × DFG blue"]
    Lo --> O["HDR colour × exposure"]
    A --> O
    O --> F["Final pass<br/>tonemap, sRGB encode"]
```

- **The sun is its own term**, outside the light buffer. That answers the fifth question of
  [[Renderer - Clustered Shading Report]] before E2b asks it.
- **The visibility factor is a multiply by 1 in E2.** It costs nothing and marks the one place
  E3 changes. No lobe sees it (ADR-029 §2).
- **Unlit materials skip the loop** (ADR-029 §3) but still take the exposure, so an unlit
  emissive and a lit surface share one brightness scale.

## The lit model's formulas

Each formula below was checked against its source on Dec 8 (§ *Sources*).

- **D**, GGX: α² / (π((n·h)²(α² − 1) + 1)²), with α = roughness² (Burley 2012, Walter 2007).
- **V**, height-correlated Smith: 0.5 / (NoL · sqrt(NoV²(1 − α²) + α²) + NoV · sqrt(NoL²(1 − α²) + α²)).
  It is Heitz 2014's Eq. 99, G2 = 1 / (1 + Λ(v) + Λ(l)), with GGX's Λ(θ) = (−1 + sqrt(1 + 1/a²)) / 2
  and a = 1 / (α tan θ) (Eq. 72), divided by 4·NoL·NoV and expanded by hand.
- **F**, Schlick: F0 + (1 − F0)(1 − VoH)⁵.
- **Energy compensation:** specular × (1 + F0 × (1/Ess − 1)). Turquin 2019 Eq. 8 to 10 with
  F_ms = F0; Filament writes the same line.
- **The sky's specular** (Fdez-Agüera 2019, Listing 1): FssEss = F0·a + b from the table,
  Ess = a + b, Favg = F0 + (1 − F0)/21, Fms = FssEss·Favg / (1 − Favg(1 − Ess)), and the
  result is FssEss × radiance + Fms × (1 − Ess) × irradiance. The paper calls it exact for a
  uniform sky and poor for narrow lights, which is why the lights use Turquin's form. Its
  listing also swaps F0 for a roughness-dependent Fresnel, kS = F0 + (max(1 − roughness, F0) − F0)
  × (1 − NoV)⁵, in FssEss. The engine uses F0, Eq. 16's form, because the table's red and green
  were integrated with Schlick from F0 and the lights' compensation uses F0 too (Miguel, Dec 17,
  S13-T17 `/card-start`).
- **Roughness has a floor of 0.045** before any lobe reads it (§ *Decided: the lit model*).

## The surface's formulas

From the glTF 2.0 specification's *Materials* section and Appendix B, read on Dec 8. The texture
formats are [[Content Pipeline - Design]] § *Texture import*'s.

- **Base colour** = factor × texture, with the texture's RGB decoded from sRGB to linear first;
  the `BC7_SRGB` format decodes in the sampler. Alpha is linear. glTF also multiplies by `COLOR_0`,
  but the mesh file keeps no colour stream, so L3 ignores it.
- **Roughness and metallic** = factor × the packed map's green and blue, which are linear. A
  missing texture counts as 1.0, so the factor stands alone. A material imported with a normal map has
  its roughness factor inside the packed map ([[Content Pipeline - Design]] § *Roughness from the normal
  map*).
- **Occlusion** = 1 + strength × (the packed map's red − 1). glTF: it "indicates areas that
  receive less indirect lighting"; "direct lighting is not affected". So it scales the sky's
  terms only, never the sun or a local light.
- **The normal**: glTF maps red, green and blue to tangent X, Y and Z in [−1, 1], multiplies X
  and Y by the scale, then normalizes. Our normal maps are BC5, two channels, so Z is rebuilt as
  sqrt(1 − x² − y²) from the unscaled X and Y before the scale applies; that order is S12-D6's.
- **The tangent frame**: B = (N × T) × T.w, with T.w ±1. The upload stores 1 − v and keeps
  T.w ([[Renderer - Design]] § *Decided*, *Which way V runs*), so the shader uses this
  formula unchanged.
- **Emissive** = factor × texture, decoded from sRGB like the base colour.
- **glTF's own reference BRDF** (Appendix B) is GGX with the height-correlated Smith term, our
  specular, over a Lambertian diffuse with F0 = 0.04 for dielectrics. Ours differs on purpose in
  the diffuse (Chan) and in F0 (the `specular` value, whose default 0.5 gives the same 0.04).

## The surface as built

Built by S13-T3 (#269, `98ce54e6`, Dec 12), by § *The surface's formulas* and the rows *Two
structs, not one*, *Emissive's unit* and *A data view's byte*.

- **The files.** `evaluateSurface` (`engine/assets/client/shaders/surface/StandardSurface.glsl`) is the
  standard surface. `Surface.glsl` holds both structs and `toShadingInputs`. `Forward.frag.glsl`
  includes the surface directly, because no program assembly exists yet (ADR-029 §5).
- **A missing texture is skipped by its handle**, never sampled: the factor stands alone, the
  vertex normal is the normal, and occlusion is 1.
- **The tangent frame.** The vertex stage passes the tangent with its sign, and flips the sign on
  a mirrored instance, because a negative determinant reverses the bitangent that
  cross(N, T) × w builds. Z is rebuilt with `max(0, …)` under the square root.
- **A back face flips the final normal** (`gl_FrontFacing`). Only double-sided materials reach it,
  and a mirrored double-sided instance now has its own bucket so that the flag is right
  ([[Renderer - Design]] § *Decided*, *A mirrored instance*).
- **No view mode shows emissive** on its own; Lit adds it (§ *The lit model as built*).
- **Tests** are `[gpu][viewmodes]` cases in `FrameRendererTests` on solid BC5 and BC7 blocks built
  by hand.
- **The Khronos test models are in the dev project** since S15-T1 (#315), in `NormalTangents.tescene`.
  Seen on Dec 29: the normal-mapped spheres face the same way as the real ones, mirrored UVs
  included. Two differences from Khronos's own picture are expected. The bright ring at the edge of
  each normal-mapped sphere matches a ring in the *Roughness* view, the roughness that S14-T23 adds
  where a normal map changes sharply. The dark band inside the metal ones is most likely the horizon
  fade (§ *Decided*, *The sky's reflection and the horizon*), because the real surface is a flat quad.

## The lit model as built

Built by S13-T4 (#270, `180dc00a`, Dec 12), by § *The lit model's formulas*, § *Chan's diffuse*,
§ *The DFG table* and the rows *The DFG table's shader*, *The roughness floor* and *Which light is
the sun*.

- **The files.** `Lobes.glsl` holds D, V, F, the gloss mapping and Chan's Fd. Both
  `Forward.frag.glsl` and `Dfg.frag.glsl` include it, so the table integrates the same function
  the lights evaluate. Fd is returned without the albedo and the 1/π, which the caller applies.
- **The sun.** Extraction sets `hasSun` and `sunIndex`, an index into the directional lights.
  `writeViewUniforms` turns that light into the direction to the sun (its transform's +Z, since
  a light shines along −Z), illuminance × colour, and the disk's radius in radians.
- **The disk** moves only the specular's light direction (Frostbite's Listing 6). The diffuse,
  the illuminance and NoL stay on the sun's centre.
- **Before the table exists,** Lit reads DFG as (1, 0, 1), so the energy compensation is 1.
- **The table** takes 1024 samples per channel pair, with each value at its texel's centre, so a
  linear read at (NoV, roughness) needs no remapping. The size is a constant in both
  `FrameRenderer.cpp` and `Dfg.frag.glsl`.
- **`lightSurface`** holds the visibility factor of 1, and an unlit material never calls it.
- **Tests:** `[dfg]` reads nine texels back against a CPU grid integral (tolerance 0.02), and
  `[lit]` covers the sun's direction and the half-float clamp. The units check at EV 15, the
  MetalRoughSpheres capture and the DFG zone in a Tracy capture have not been seen.

## The local lights as built

Built by S13-T5 (#273, `ef5c069e`, Dec 14), by § *Light units and falloff* and the rows *Local
lights* and *Light interpolation*.

- **The buffer.** `LightList::build` (`engine/client/src/render/LightList.cpp`) runs in
  `FrameRenderer::prepare` and writes one 64-byte `GpuLight` per point light, then per spot
  light: candela × colour, 1/range², the cone's scale and offset, the position from `world[3]`
  and the direction from `-world[2]`, and since S15-T11 the sphere that the tiles and bins test. A point light keeps a scale of 0 and an offset of 1, so
  the shader's loop has no branch. It is std430 binding 3, and `lightCount` sits in the frame
  uniforms; with no lights, or no light masks for the view, it is 0 and nothing is bound.
- **Left out of the buffer:** a light whose range is 0, and a spot light whose entity is scaled
  to 0 along Z, because it has no direction. These were S13-T5's calls (Miguel, Dec 14).
- **The cone** comes from `SpotLight::getCone()` since S14-T8, so the intensity, the scale and the
  offset share one pair of valid angles. S13-T5 floored the intensity and the scale separately,
  which dimmed a cone under about 2.56° on its own axis.
- **The shader.** `lightLocal` applies the window and the squared cone, then calls
  `evaluateLobes`, which `lightSun` now shares; a local light passes one direction for both
  lobes, and only the sun passes its disk's direction for the specular.
- **Interpolation.** `PacketHistory::interpolateWorlds` is one template for instances and the
  three light kinds, and `FrameView` holds one interpolated world per light.
- **The stats** count the sun, when there is one, plus the buffer's lights
  ([[Renderer - Design]] § *The stats record and debug names*).
- **The formula comments** in `Lobes.glsl` and `Forward.frag.glsl` name their source papers,
  which `CONVENTIONS.md` § *Comments* allows in GLSL since #273.
- **Seen in a window:** Sponza lit by point and spot lights at EV 5.4, with a 100 lux sun, and
  MetalRoughSpheres. The tests (`[lights]`, `[history][lights]` and a `[gpu][lit]` case) were not
  reported run in the session; CI is their proof.

## Chan's diffuse

From Chan's course notes, § 5.8 and the appendix's `Diffuse_Multiscattering_Primary`, with
g the gloss from 0 (rough) to 1 (smooth):

- Fd0 = LdotH + (1 − LdotH)⁵, the rough end.
- Fd1 = lerp(1, 0.25, (1 − NdotL)⁵) × lerp(1, 0.25, (1 − NdotV)⁵), the smooth end.
- Fd = lerp(Fd0, Fd1, saturate(2.2g − 0.5)) + A × exp2(−B × sqrt(NdotH)) × LdotH, with
  A = 34.5g² − 59g + 24.5 and B = max(73.2g − 21.2, 8.9), the retroreflective bump.
- The lobe is albedo / π × Fd.

**Gloss comes from roughness.** Chan's notes define α² = 2 / (1 + 2^(18g)) (Eq. 2, with the
slides' errata), so g = log2(2/α² − 1) / 18, clamped to 0 and 1. The inversion is S12-D6's
algebra, not Chan's, and the lit model card checks it. A perceptual roughness of 0.5 gives
g ≈ 0.28.

**What the fit assumes** (§ 5.9): F0 = 4% and a diffuse albedo of 1 in the simulation it was
fitted to. A material whose `specular` sits far from 0.5 drifts slightly from it.

**Why Chan and not the others.** Chan's own comparison (§ 5.4): Oren-Nayar, and so EON,
"becomes Lambertian for smooth surfaces" and does not round them, and Burley's albedo exceeds
one. Lambert does neither, and Sponza is mostly rough stone, plaster and fabric, where the
flattening shows. No source says how to light Chan's lobe from a sky, so this note does it
the way HDRP does it for Burley: through the DFG table's third channel.

## The DFG table

The sky lights a point from every direction. Karis's split sum (2013, Eq. 7) breaks that
integral into a prefiltered sky, which depends on the sky, and the BRDF's own integral, which
depends only on the lit model. The DFG table holds the second part, once for the engine.

| Channel | Holds | Read by |
|---|---|---|
| Red, green | The specular's scale and bias to F0 for a view angle and a roughness. Their sum is Ess. | The sky's specular, and every light's energy compensation |
| Blue | Chan's diffuse integrated over the hemisphere, for a view angle and a gloss | The sky's diffuse, × the SH irradiance |
| Alpha | Free | |

- **Why 16-bit floats:** Karis and Filament both found 8 bits too coarse. The device has no
  two-channel float format, so `Rgba16F` costs nothing over RG16F here.
- **Why at startup:** a change to the lit model cannot leave a stale file behind, which a
  committed asset could, as `Shape.teshader` once did. A 128² fragment pass takes a few
  milliseconds. Frostbite uses the same size.
- **Red and green** (Karis's `IntegrateBRDF`): for N GGX samples of H around n, with
  L = 2(V·H)H − V and NoL > 0, each sample adds Gv × (1 − Fc) to red and Gv × Fc to green, where
  Fc = (1 − VoH)⁵ and Gv = 4 × Vis × NoL × VoH / NoH, then both divide by N. Karis writes Gv as
  G × VoH / (NoH × NoV) with his own G; the form with our height-correlated Vis is S12-D6's
  algebra (G = 4 × Vis × NoL × NoV).
- **Blue** is (1/π) ∫ Fd × NoL over the hemisphere, with Chan's Fd and a white albedo, so
  Lambert would give exactly 1. The sky's diffuse is then albedo × blue × E(n) / π, with E the
  SH irradiance. This normalisation is S12-D6's, not a source's.
- **The blue channel is the part no source checks.** The sky card proves it with a white
  furnace test: a uniform grey sky must light smooth to rough spheres at the brightness that
  a numerical integral of Chan's lobe gives.

## Light units and falloff

| Light | The component holds | The loop uses |
|---|---|---|
| `DirectionalLight` | `illuminance` in lux, `color`, an angular diameter (new, default 0.53°), a `sun` flag (new) | E⊥ × NoL; the specular's direction moved onto the disk |
| `PointLight` | `luminousPower` in lumens, `range` | I = Φ / 4π |
| `SpotLight` | the point light's fields, inner and outer half angles | I = Φ / (2π(1 − cos θ_outer)) |

- **Distance:** 1 / max(d², 0.01²) × saturate(1 − (d²/r²)²)², with r the component's range
  (Frostbite's `getDistanceAtt`, Filament's Listing 21). Karis divides by d² + 1 instead, in
  Unreal's centimetres.
- **Cone:** saturate(cos × scale + offset)², with scale = 1 / (cos inner − cos outer)
  and offset = −cos outer × scale, both computed once per light on the CPU. The angles are the
  ones `getCone()` returns, at least 0.1° apart, so the scale needs no floor of its own.
- **The sun's disk** (Frostbite Listing 6): with D the direction to the sun, R the reflected
  view, r = sin(angular radius) and d = cos(angular radius), let S = R − (D·R)D. The specular's
  light direction is R when D·R ≥ d, and normalize(d·D + normalize(S)·r) otherwise. The angular
  radius is half the component's diameter. The diffuse treats the sun as a point. Filament skips the disk as not worth its cost;
  it is a dot, a normalize and a select for one light.
- **The spot's coupling is deliberate:** narrowing a cone in lumens makes it brighter, as in
  Unreal. Unreal's candela mode, which keeps the brightness, is not offered.

## The image

- **Targets:** each view's colour target becomes `Rgba16F`; depth stays `Depth32F`.
- **Exposure:** the camera's EV100 (already on `Camera`, default 0) scales the lit colour by
  1 / (1.2 × 2^EV100). The 1.2 is 78 / (100 × 0.65), the saturation-based sensitivity with
  a lens attenuation of 0.65 (Frostbite `convertEV100ToExposure`, Filament § 8.1).
- **The final pass** reads the HDR target and writes the window or the view's display
  texture: a simple tonemap, then the sRGB encode that the forward fragment stage did before
  ([[Renderer - Design]] § *Decided*, *Where linear becomes sRGB*). Blending then happens on
  linear values. E2's final image card only chooses the default
  curve (§ *Decided: lights, the image and the sky*, *E2's finished image*).
- **What shows the cost:** one GPU zone per render pass from the first card, so the final pass
  and the view's pass each show their own time. The grid and the shapes are inside the view's
  pass, so its zone includes them.

## The image as built

Built by S13-T1 (#267, `ea44f329`, Dec 11), by § *Decided: lights, the image and the sky*.

- **The targets.** Each `ViewTarget` (`engine/client/src/render/ViewTargets.hpp`) holds a
  resident `Rgba16F` image and its depth, which the forward pass draws, and an `Rgba8` display
  texture, which the final pass writes and ImGui shows. The window has its own target with no
  display texture, kept at the framebuffer's size and the anti-aliasing setting's
  sample count by `ViewTargets::updateWindowTarget` (S14-T15, #298), and
  freed while the window is minimized.
- **The two passes.** `FrameRenderer::draw` runs `drawForward`, then `drawFinal`. The final pass
  is one triangle that `texelFetch`es the image through its bindless handle and writes the
  window or the display texture. It clears first, so a view shows the clear colour until the
  final shader arrives.
- **Exposure and the curve** apply only in the Lit view mode: the forward stage multiplies by
  `FrameRenderer::getExposure`, and `Final.frag.glsl` applies the curve. The curves live in
  `ColorSpace.glsl` beside `linearToSrgb`.
- **The clear colour is never exposed,** but it goes through the curve in a Lit view, so a clear
  of 1.0 no longer reaches 255.
- **The zones.** A call site declares a static record with `TE_PROFILER_GPU_SITE` and the pass
  description carries it. `GlRenderDevice` opens a `tracy::GpuCtxScope` on it in
  `beginRenderPass`, creates the GPU context in `start` and collects in `present`. The passes
  are named *Window*, *View* and *Final*. No Tracy capture of them has been seen yet.

## The sky

```mermaid
flowchart LR
    I["Sky image<br/>2D RGB9E5, equirect"] -->|"SkyLight names it"| C["Source cube<br/>one pass per face,<br/>then generateMipmaps"]
    C --> M["Specular mips<br/>filtered importance sampling,<br/>one roughness per mip"]
    C -->|"16 × 16 mip"| H["9 SH coefficients<br/>cosine-convolved,<br/>a 9 × 1 texture"]
    M --> A["Ambient term"]
    H --> A
    T["DFG table"] --> A
    I --> BG["Background<br/>if Draw as background"]
```

- **When:** at load and whenever the `SkyLight`'s image changes. E3's moving sun reruns the
  same passes, which is why the prefilter is not done at import: Frostbite also prefilters at
  runtime because time of day changes the sky.
- **The mips:** at least 256² for mirror-like surfaces (Frostbite). Mip = perceptual roughness
  × the last mip (Filament). Each texel's sample picks its source mip from the sample's solid
  angle, Ωs = 1/(N × pdf) (Colbert and Křivánek), so 32 samples suffice where plain importance
  sampling needs about a thousand (Frostbite uses 32; Karis's reference code uses 1024). That holds
  for a sky without a sun: with one, the bake uses Filament's 1024 and compresses each sample
  (§ *Decided*, *Bright samples in the prefilter*).
- **The SH:** 9 coefficients, with an average error under 3% for any sky (Ramamoorthi and
  Hanrahan 2001). They are pre-convolved with the cosine lobe, as Filament does.
- **Cubemaps, not equirect mips:** all of Unreal, Frostbite and Filament store cubes, and an
  equirect image stretches at its poles. GL 4.6 filters across cube faces, which answers the
  reason Colbert and Křivánek gave for avoiding them.
- **Intensity:** the sky's luminance in cd/m² is the image's value times the `SkyLight`'s
  scale, as in Unreal.
- **A cut-short `.hdr` is refused at import** (S13-T14, #282), flat or run-length, so it no
  longer becomes a partly black sky. It was [[Known Issues]] D11, now deleted.

## The sky's formulas

Checked on Dec 8 against Karis 2013, Frostbite's Listing 19 and Ramamoorthi and Hanrahan 2001.

- **A GGX sample** (Karis's `ImportanceSampleGGX`): for a Hammersley point (u, v), φ = 2πu and
  cos θ = sqrt((1 − v) / (1 + (α² − 1)v)) give H in the tangent frame of n.
- **Prefiltering one texel** (Karis's `PrefilterEnvMap`): n = v = the texel's direction R. Each
  sample's L = 2(V·H)H − V with NoL > 0 adds the sky's radiance along L × NoL, and the sum
  divides by the total NoL.
- **The source mip of a sample** (Frostbite Listing 19, after Colbert and Křivánek):
  pdf = D × NoH / (4 × LoH), Ωs = 1 / (N × pdf), Ωp = 4π / (6 × w²) for a cube face of w²
  texels, and mip = clamp(0.5 × log2(Ωs / Ωp) + 1, 0, last mip). The + 1 is Filament's K = 4
  (§ 9.2.2): each footprint covers four times the sample's solid angle, so neighbouring samples
  overlap. Without it, the S13-T17 bake showed the Hammersley pattern as petals and rings around a
  bright sun (Miguel, Dec 17). The bias removed most of it; a faint whorl stayed on rough spheres.
  The source chain goes down to 1 × 1, as Filament's does; cutting it at 8 × 8 made the pattern
  worse.
- **A random azimuth per texel** (Cranley and Patterson 1976): each prefiltered texel turns its
  Hammersley set around the normal by an angle from a PCG3D hash of its coordinates and face, so
  the leftover pattern becomes even noise instead of a whorl that follows the tangent frame. It
  changes no energy. A sun still showed through as even grain, which the compression in
  § *Decided*, *Bright samples in the prefilter*, answers (Miguel, Dec 17).
- **The SH basis** (Eq. 3), for a unit direction (x, y, z): Y00 = 0.282095;
  (Y11, Y10, Y1−1) = 0.488603 (x, z, y); (Y21, Y2−1, Y2−2) = 1.092548 (xz, yz, xy);
  Y20 = 0.315392 (3z² − 1); Y22 = 0.546274 (x² − y²).
- **The coefficients** (Eq. 10): L_lm = Σ L(texel) × Y_lm(direction) × the texel's solid angle,
  over the cube.
- **The pre-convolution** (Eq. 8): the texture stores Â_l × L_lm, with Â0 = π, Â1 = 2π/3 and
  Â2 = π/4, in the order L00, L1−1, L10, L11, L2−2, L2−1, L20, L21, L22. The irradiance is then
  E(n) = Σ texel_i × Y_i(n) with the same basis, and the sky's diffuse divides it by π (Miguel,
  Dec 17, S13-T17 `/card-start`). Filament also stores the convolved coefficients.
- **The irradiance** (Eq. 13) is the same sum written out, which checks the Â values: with
  c1 = 0.429043, c2 = 0.511664, c3 = 0.743125, c4 = 0.886227 and c5 = 0.247708,
  E(n) = c1 L22 (x² − y²) + c3 L20 z² + c4 L00 − c5 L20 + 2c1 (L2−2 xy + L21 xz + L2−1 yz)
  + 2c2 (L11 x + L1−1 y + L10 z). For example, c4 = Â0 × Y00.
- **The paper's z is up.** The engine's y is up, so `Sh.glsl` writes the basis with the engine's
  y in the paper's z, and both the projection and the irradiance read that one basis. Any
  consistent assignment gives the same irradiance, so the mapping only names the coefficients;
  the test of a sky lit from +Y checks that `equirectUv` and the cube's directions agree.
- **Grace Cathedral is not a test.** The paper's Figure 2 lists the nine RGB coefficients of
  three light probes "for checking the correctness of implementations", but the probe is an
  angular map, so the test would need a conversion of its own, and its file would live in the
  repo (Miguel, Dec 17, S13-T17 `/card-start`).

## The sky as built

Built by S13-T14 (#282, `0bbd3f1e`, Dec 17) and S13-T17 (#283, `7a282c67`, Dec 17), by § *The sky*, § *The sky's formulas* and the Dec 17
rows in § *Decided*.

- **The background** (S13-T14): `FrameRenderer::drawSky` draws one full-screen triangle into the
  view's HDR target before the forward pass, which then loads the colour instead of clearing it.
  It samples the 2D image through `equirectUv` at lod 0, in its own *Sky* GPU zone.
- **The owner.** `SkyLighting` (`engine/client/src/render/SkyLighting.cpp`) holds the source cube,
  the output cube, the 9 × 1 SH texture and the three bake programs, which `FrameRenderer::prepare`
  hands it on every shader upload. `prepare` calls `update` each frame, and it bakes when the
  active sky light's image is not the one last baked. An image is its texture and its bindless
  handle, because a sampler edit keeps the texture and changes only the handle (S14-T13, #309). A
  bake that cannot create its textures is not tried again until the image or the bake shaders
  change, so it logs once.
- **The passes.** *Sky source* (six draws), *Sky prefilter* (thirty, one per level and face) and
  *Sky SH* (one) each draw a full-screen triangle into one level and one face, and each opens a GPU
  zone. The shaders are under `shaders/sky/`; `SkyBake.glsl` holds their uniforms and GL's face table.
- **The cube pass's lod** comes from the image's v footprint alone. The longer of the two axes
  over-blurred the poles and smeared a high sun into a lumpy blob.
- **The image's height arrives as a uniform**, in `SkyBakeUniforms::sourceSize`, from
  `GpuCopy::textureHeight`. `textureSize` on a bindless `sampler2D` crashed Mesa's shader compiler
  under zink and failed every Linux GPU test (`929fbc7c`), and `textureSamples` did the same in
  S14-T15 (#298). No engine shader may query a bindless texture's size, levels or samples: zink's
  `lower_bindless_instr` reads a coordinate that these queries do not have (read in Mesa 26.2.4's
  source, Dec 21).
- **The forward pass** reads the cube and the SH only when the packet's active sky light names the
  image last baked (`FrameRenderer::writeViewUniforms`), and `lightSky` in `Forward.frag.glsl` adds
  the term.
- **Tests:** eight `[gpu][sky]` cases: the background, the SH of a uniform sky and of a sky lit from
  above, the cube's face axes, a white furnace, image changes, occlusion, and a sun at the zenith
  that leaves no pattern. The furnace reads two pixels of a flat face, not spheres. S14-T13 added a
  case for a sampler change.
- **Seen in a window:** MetalRoughSpheres lit by the sky alone; the sun's sample pattern was found
  in Nsight. Not seen: the bake's GPU zones in Tracy, so its cost at 1024 samples is unmeasured.

## Shadows

None in E2. E3's Design card writes this section. Its starting reading, queued in
[[Research]] on Dec 8: Zhang et al. 2006 (parallel-split shadow maps), Lauritzen et al. 2011
(sample distribution shadow maps), Fernando 2005 (percentage-closer soft shadows), Peters and
Klein 2015 (moment shadow maps), and Unreal's *Virtual Shadow Maps* documentation, which
Unreal now uses by default in place of cascades.

## The baseline

| Decision | Unreal | Unity | Frostbite | Filament | TechEngine |
|---|---|---|---|---|---|
| Diffuse | Lambert in Default Lit; Chan's 2024 model in Substrate, EON as an option | Burley in HDRP, Lambert in URP | Burley, renormalized | Lambert | Chan 2018 |
| Sky diffuse with a non-Lambert lobe | Not found | A Disney channel in HDRP's DFG table | A Disney channel in its DFG table | Not needed | A Chan channel in the DFG table |
| Energy compensation | Not documented for Default Lit; Substrate "ensures energy preservation" | HDRP applies it | Not covered | Turquin's form | Turquin's and Fdez-Agüera's |
| Dielectric F0 | `Specular`, 0.08 × s; Substrate takes F0 | Fixed 4% in URP | `reflectance`, 0.16 × r² | `reflectance`, 0.16 × r² | `specular`, 0.08 × s |
| Spot lumens | Over the cone's solid angle | Not read | Φ / π | Both offered | Over the cone's solid angle |
| Narrow or reversed cones | Not read | URP raises the outer angle to at least 1.3° and floors the cosine difference at 0.001 | Not read | Both angles held to 0.5-90°, the outer wins, the cosine difference floored at 1/1024 | Outer held to 0.5-90° and wins, inner at least 0.1° below, no cosine floor |
| Sun | Lux | Lux | Lux, a 0.53° disk | Lux, a point | Lux, a 0.53° disk |
| Sky | SkyLight, cd/m² | Not read | Runtime prefilter, 32 samples | Offline or runtime | `SkyLight`, prefiltered at load |

Unity's columns rest on its public `Lit.hlsl`, `BSDF.hlsl`, `PreIntegratedFGD.hlsl` and URP's
`BRDF.hlsl` and `Lighting.hlsl`, read on Dec 8. The narrow-cone row rests on URP's
`UniversalRenderPipelineCore.cs` and Filament's `LightManager.cpp`, read on Dec 23 for S14-T8.
Unreal's source is private, so its diffuse
rows rest on a blog that quotes `BRDF.ush` and on a forum quote of an Epic commit.

## Sources

Read on Dec 8 for S12-D6, in full or at the cited section, unless the row says otherwise.

| Source | Read how |
|---|---|
| Karis 2013, *Real Shading in Unreal Engine 4* | The notes' text, downloaded and extracted |
| Lagarde and de Rousiers 2014, *Moving Frostbite to PBR 3.0*, v3.2 | The notes' text, downloaded and extracted |
| Heitz 2014, Walter et al. 2007, Burley 2012 | The papers' text |
| Turquin 2019, Fdez-Agüera 2019 | The papers' text |
| Chan 2018, *Material Advances in Call of Duty: WWII* | The course notes and the slides' text |
| Ramamoorthi and Hanrahan 2001 | The paper's text, for the constants and the error bound |
| Colbert and Křivánek 2007, GPU Gems 3 ch. 20 | The web chapter; its equations are images, so only the prose was read |
| Portsmouth, Kutz and Hill 2025, EON | The arXiv HTML, without its reference list |
| Filament, *Physically Based Rendering in Filament* | The web document, `main/filament.html` |
| glTF 2.0 specification, *Materials* and Appendix B | The AsciiDoc source on GitHub, at the cited sections |
| Unreal, Unity HDRP | The physical light unit pages, and Unreal's Substrate overview |
| Kulla and Conty 2017 | Not read; Turquin § 2 restates its formulas and table sizes |
| Chan 2024, Unreal's current diffuse | Not available; Unreal's source cites it as unpublished |

## Open questions

- **A normalized or a raw tangent frame.** The surface normalizes the interpolated normal and
  tangent before it builds the frame. MikkTSpace's header (`mikktspace.h:117-124`) asks for the raw
  interpolated vectors, so the result matches the tools that bake the maps. The two differ slightly
  on smooth meshes. NormalTangentTest and NormalTangentMirrorTest cannot show it (S15-T1): wherever
  their surface curves, the normal map is flat, and both frames then give the same normal. Going raw
  also needs the vertex stage to normalize both vectors, or an instance's scale would skew the bumps.
  Owner: whoever first sees shading seams on a smooth model with a baked normal map.

## References

- The forward stages the lit model card rewrites:
  `engine/assets/client/shaders/forward/Forward.frag.glsl`, `ForwardCommon.glsl`, and the structs it
  reads in `Surface.glsl`.
- The light components: `engine/core/include/TechEngine/core/components/light/`.
- The view targets: `engine/client/src/render/ViewTargets.cpp:167`.
- The exposure: `engine/core/include/TechEngine/core/components/Camera.hpp:35`, read by
  `FrameRenderer::getExposure`.
