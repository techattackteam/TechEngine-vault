# Cinematics: Design

**Module:** `core` (components, path evaluation, playback system), `client` (cut-aware camera interpolation, path visualizers), `apps/editor` (timeline panel, preview override, key commands), `apps/runtime` (playback system registration and E2 keybind)
**Kind:** system
**Status:** draft
**ADRs:** [[ADR-018 - Main and simulation threads, render-owned GL]] · [[ADR-019 - Fixed simulation ticks, render interpolation and shared clock]] · [[ADR-021 - Immediate Scene transform propagation]] · [[ADR-027 - Editor threads, edit commands and play sessions]]
**Brief:** [[Cinematics - Brief]]
**Backlog:** [[Backlog]]

## Purpose

Cinematics lets a scene author a keyed camera path in the editor, preview it in the game view
while seeing the path line in the scene view, and play it back smoothly in the exported runtime
for OBS showcase recording ([[Roadmap]] rung **T9**). In E2 it covers camera paths only, and
keeps its runtime playback state clean so E11 scripting can trigger cut-scenes later without
redesigning the data model.

## Decided

| Decision | Answer | Source |
|---|---|---|
| Key storage | Child entities under the path entity (`Transform` + `CameraPathKey`), ordered by `time` rather than sibling order. | Miguel, 2026-12-17 (S13-D2) |
| Path entity placement | A separate entity holds `CameraPath` and parents the key entities. It drives the scene's active main `Camera` by default, or an optional `Camera` `Entity` reference. | Miguel, 2026-12-17 (S13-D2) |
| Active path selection | `CameraPath::active` uses `ComponentFlag` so multiple paths can live in one scene and the first active one in hierarchy order plays in the runtime. | Miguel, 2026-12-17 (S13-D2) |
| Interpolation | Centripetal Catmull-Rom (α = 0.5) with per-segment arc-length sampling for even speed, shortest-arc Slerp with optional horizon stabilization (`keepHorizonLevel`, on by default), clamped Catmull-Rom for FOV and exposure, plus `Linear` and `Step` (hard cut). | Miguel, 2026-12-17 (S13-D2) |
| Hard cut handling | `Step` breaks spline continuity on both sides. A tick that jumps the camera adds one to `Camera::cutCount` (unsaved), and `PacketHistory` snaps instead of blending whenever two packets disagree on the count or on the main camera entity. A one-tick `FramePacket` flag was dropped because render can miss the packet that carries it (§ *Render thread camera interpolation*). | Miguel, 2026-12-17 (S13-D2); carrier changed in S14-T2 (#287), Dec 19 |
| Editor preview while Stopped | Non-dirtying preview override: the editor advances preview time on main and evaluates the path into the game view's camera during frame extraction without mutating the `Scene` or raising `editRevision`. | Miguel, 2026-12-17 (S13-D2) |
| One active path per scene in the editor | `CameraPath` is registered with its flag (`registerComponent<CameraPath, &CameraPath::active>`), so the registry record's shared rule applies: ticking `active` clears it on every other path in the same edit, a path added while another is active starts cleared, and a load with several warns, with the first in hierarchy order winning. No helper is owed; S14-T1 registers the flag in both apps ([[Editor - Design]] § *Decided*, *One flagged component per scene*). | S13-T14 (#282), Dec 17; closed Dec 18 |
| E2 runtime playback start | Runtime starts paused at key 0 on the active path, one frame after the camera's saved pose. `Space` starts or pauses playback, and restarts a finished path that does not loop; `R` resets to key 0 paused. Replaced by E11 scripting triggers later. | Miguel, 2026-12-17 (S13-D2); first frame from S14-T2 (#287), Dec 19 |
| Evaluator shape | `CameraPathEvaluator::build(scene, path)` copies the keys and targets (rebuild after they move); `evaluate(time, sample)` fills position, rotation, FOV and exposure; the cut is a query, `crossesCut(from, to)`, true across a `Step` cut, two keys at one time, or a loop wrap (even on a closed loop). Lives in `core/cinematics/`. | S14-T1 (#284), lane decision, Dec 18; kept at merge |
| `easing` before T9-5 | Stored and saved from T9-1 but not applied, so T9-5 does not change `CameraPathKey`'s payload (a changed payload makes a load skip every saved key). Both enums are saved as `uint8`; an unknown byte reads back as the default. | S14-T1 (#284), lane decision, Dec 18; kept at merge |
| Lens and horizon details | FOV and exposure on a `Smooth` segment use uniform Catmull-Rom over the time fraction, clamped between the segment's two keys, so they never overshoot. `keepHorizonLevel` levels every pose, keys and held `Step` keys included. Look-at always keeps world up. Two keys at one time break the spline like a `Step`. A negative or NaN key time counts as 0. | S14-T1 (#284), lane decision, Dec 18; kept at merge |

## Why a separate path entity

Putting `CameraPath` on the `Camera` entity while parenting keys beneath it collides with two
existing rules. First, [[ADR-021 - Immediate Scene transform propagation]] propagates parent
world transforms to children immediately, so moving the `Camera` entity at runtime would drag
every child key along with it unless the system baked world positions upfront. Second, an
entity holds at most one `CameraPath`, which would force multiple `Camera` entities whenever a
scene holds several showcase paths.

Keeping `CameraPath` on its own entity solves both: moving the camera never moves keys, moving
the path root relocates the whole path at once, and multiple paths in a scene share the single
main `Camera`. Because `CameraPathKey` entities have a normal `Transform`, Hierarchy selection,
ImGuizmo, and `SceneAsset` work with no custom gizmo plumbing.

## Data model and components

Both components live in `engine/core/include/TechEngine/core/components/` and are registered in
both `EditorApp` and `RuntimeApp` (`RuntimeApp.cpp:47-55`). `SceneAsset` already serializes and
remaps `Entity` references through `ReferenceVisitor` (`SceneAsset.cpp:54-83`,
`ReferenceVisitor.hpp:44-48`), so no scene format redesign is required.

### `CameraPath` (`TechEngine::CameraPath`)

| Field | Type | Default | Meaning |
|---|---|---|---|
| `active` | `bool` | `true` | Marks the path the runtime plays; resolved via `ComponentFlag` (`ComponentFlag.hpp:13-47`). |
| `loop` | `bool` | `false` | Wraps time back to key 0 after the last key instead of stopping on the last frame. |
| `keepHorizonLevel` | `bool` | `true` | Keeps world up vertical during rotation interpolation so Slerp never tilts the horizon unless turned off for banked shots. |
| `camera` | `Entity` | invalid | Optional target camera entity; when invalid, drives the scene's active main `Camera`. |

### `CameraPathKey` (`TechEngine::CameraPathKey`)

| Field | Type | Default | Meaning |
|---|---|---|---|
| `time` | `float` | `0.0f` | Timestamp in seconds from the start of the path (`>= 0`). |
| `interpolation` | `CameraPathInterpolation` (`uint8_t`) | `Smooth` | Segment mode from this key to the next: `Smooth`, `Linear`, or `Step`. |
| `easing` | `CameraPathEasing` (`uint8_t`) | `Linear` | Should: per-segment speed curve (`Linear`, `EaseIn`, `EaseOut`, `EaseInOut`). |
| `verticalFieldOfView` | `float` | `60.0f` | Keyed camera vertical FOV in degrees, clamped to `[1.0, 179.0]` (`Camera.hpp:26`). |
| `exposure` | `float` | `0.0f` | Keyed EV100 exposure, clamped to `[-10.0, 20.0]` (`Camera.hpp:30`). |
| `lookAtTarget` | `Entity` | invalid | Optional entity whose world position overrides key rotation when valid. |

A path collects its direct children that carry both `Transform` and `CameraPathKey`, sorts them
stably by `(time, hierarchy order)`, and evaluates against their world transforms. A path with
zero keys does nothing; a path with one key holds that key's pose. Duplicate timestamps act as
an instantaneous cut to the later key in sort order.

## Interpolation and evaluation

Path evaluation is a pure, headless helper in `core` (`CameraPathEvaluator`) shared by the
runtime system, the editor preview override, and the visualizer builder.

### Segment parameter and easing

Given sorted keys `K[0] ... K[n - 1]` and sample time `t`:
1. Clamp `t` to `[t0, t_last]` when `loop` is false; when `loop` is true and `t_last > t0`,
   wrap `t = t0 + fmod(t - t0, t_last - t0)`.
2. Locate segment `[K[i], K[i + 1]]` with `t_i <= t <= t_{i+1}` and compute
   `u = (t - t_i) / (t_{i+1} - t_i)`.
3. If `K[i].interpolation == Step`: hold `K[i]` for `t < t_{i+1}` and snap to `K[i + 1]`
   when crossing `t_{i+1}`, setting `sample.cut = true` on the tick that crosses the cut.
4. For the Should easing modes, remap `u` with a monotonic curve (`Linear`: `u`; `EaseIn`:
   `u²`; `EaseOut`: `1 - (1 - u)²`; `EaseInOut`: `3u² - 2u³`).

### Position, lens, and orientation

- **Position (`Linear`):** `glm::mix(p_i, p_{i+1}, u)`.
- **Position (`Smooth`):** **Centripetal Catmull-Rom** (α = 0.5) over
  `(P[i - 1], P[i], P[i + 1], P[i + 2])`, re-parameterized through a 16-sample per-segment
  **arc-length lookup table** (binary-searched and linearly interpolated) so the camera moves
  at constant spatial speed along curved bends before easing is applied. At path ends or across
  a `Step` boundary (where `K[i - 1]` or `K[i]` is `Step`), mirror the adjacent endpoint
  (`P[i - 1] = 2 × P[i] - P[i + 1]`, `P[i + 2] = 2 × P[i + 1] - P[i]`) so curves never
  overshoot into or out of a hard cut. Duplicate neighbor positions fall back to linear to
  avoid zero knot intervals.
- **FOV and exposure:** linear lerp for `Linear`, Catmull-Rom (with the same `Step` boundary
  breaks) for `Smooth`, clamped to `Camera`'s valid ranges (`[1, 179]` and `[-10, 20]`).
- **Orientation, look-at, and horizon stabilization:** compute each key's effective world
  rotation first. If a key's `lookAtTarget` resolves to an entity with `Transform`, build a
  look-at quaternion from the evaluated position (or key position at the endpoints) toward the
  target's world position with world up `(0, 1, 0)` (falling back to the key's `Transform`
  rotation if the camera sits on the target or looks straight up or down). Across a segment:
  - If both `K[i]` and `K[i + 1]` share the same valid `lookAtTarget`, aim directly at that
    target from the interpolated camera position every sample so orbits stay dead-center.
  - Otherwise, interpolate between the two effective orientations with shortest-arc
    `glm::slerp` (hemisphere-aligned so `dot(q0, q1) >= 0`). When `CameraPath::keepHorizonLevel`
    is true, re-orthogonalize the interpolated forward direction (`q * (0, 0, -1)`) against world
    up `(0, 1, 0)` (falling back to raw `q` near vertical pitch) so turning in both yaw and
    pitch never introduces unintended Dutch-angle roll mid-segment. Turn `keepHorizonLevel` off
    for intentionally banked fly-throughs.

## Runtime playback and render interpolation

### Runtime playback (`CameraPathSystem`)

`CameraPathSystem` (`engine/core/src/cinematics/CameraPathSystem.cpp`) is an `ISystem` in the
fixed 60 Hz tick, and `RuntimeApp` schedules it as its only system. `EditorApp` never schedules
it. As built by S14-T2 (#287, Dec 19):

1. Each tick it finds the active `CameraPath` with `ComponentFlag::findFirst` and its camera:
   `path.camera` when that entity has a `Camera`, otherwise the main camera. With no path or no
   camera it leaves every camera alone and forgets the path.
2. When the active path differs from the one it played last tick, it rebuilds the evaluator,
   pauses at the first key's time, and writes that key as a cut. The system first ticks after
   the first frame, so that frame shows the camera's saved pose, then the view cuts to key 0.
3. `Space` (an `onInput` handler, before the tick) toggles playing and paused. A tick that
   starts playing at the end of a path that does not loop rewinds to the first key, and that
   counts as a cut. `R` forgets the path, so the next tick rebuilds it as in step 2.
4. While playing, time advances by `fixedDeltaTime` and stops on the last key unless the path
   loops. The sample goes to the camera's `Transform` (`setWorld`, keeping its scale) and to its
   `Camera` (`verticalFieldOfView`, `exposure`). A tick counts a cut when it rewound or
   `crossesCut(previous, current)` is true.

### Render thread camera interpolation (`PacketHistory`)

A cut adds one to `Camera::cutCount`, which is not saved or shown. A one-tick flag on
`FramePacket` was the first design, but render would lose it whenever the simulation runs
several ticks before it publishes, or the mailbox replaces a packet render never took. A
counter survives both, because render compares two packets' counts, not one packet's flag.

`PacketHistory::interpolateScene` copies the current packet's camera, then blends only when
`continuesCamera` holds: both packets carry the same main camera entity with the same
`cutCount` (`engine/client/src/render/PacketHistory.cpp:130-140`). `blendCamera` decomposes both
worlds, lerps position and scale, slerps rotation along the short arc, and lerps
`verticalFieldOfView` and `exposure`. The planes come from the current packet (`:150-179`).

## Editor preview and Timeline panel

### Non-dirtying preview override

Per [[ADR-027 - Editor threads, edit commands and play sessions]], the editor stays Stopped
until E11 (T6). Timeline preview must therefore run without mutating the `Scene` or advancing
`editRevision`:

```mermaid
flowchart LR
    TL["Timeline Panel (main)<br/>Play / Pause / Stop / Scrub"] -->|"updates time, requests frame"| PS["EditorPreviewState<br/>(activePath, time, active)"]
    PS -->|"EditorCommand: SetPreview"| SIM["Simulation Thread (idle)<br/>evaluates CameraPathEvaluator"]
    SIM -->|"override game-view PacketCamera<br/>(Scene untouched)"| FP["FramePacket"]
    FP -->|"game view draws preview"| GV["Game View"]
    FP -->|"scene view draws path line<br/>+ preview frustum"| SV["Scene View"]
```

- When the user drags the scrub bar or presses Play in the Timeline panel, main stores the
  active preview state (`previewActive`, `playing`, `pathEntity`, `time`) and sends a
  lightweight non-edit `SetCameraPathPreviewCommand` to the simulation thread.
- While `playing`, main advances `time` by ImGui's delta time each frame and calls
  `requestMainFrame` (the same mechanism `TaskList` uses) so frames keep flowing smoothly
  without a periodic background timer.
- During `FrameExtraction::extractCameras` (`FrameExtraction.cpp:17-34`), if a preview is
  active, the simulation thread evaluates `CameraPathEvaluator` and overrides only the game
  view's `PacketCamera` (plus emits a preview frustum marker for the scene view). Neither the
  camera entity's `Transform` nor its `Camera` component is modified, so `editRevision` stays
  unchanged and pressing **Stop** simply clears the preview override.

### Timeline panel UI

A new dockable `TimelinePanel` (`apps/editor/src/ui/panels/TimelinePanel.{hpp,cpp}`) opened
from the *Window* menu (alongside *Background Tasks*):
- **Toolbar:** path selector dropdown (lists every `CameraPath` entity in the snapshot),
  **Play / Pause**, **Stop**, **Loop** toggle, numeric current-time input, **Add Key** (at
  current time), **Capture from Scene Camera** (creates a new key at current time by copying
  the scene view `FlyCamera`'s full parameters: world position, world rotation,
  `verticalFieldOfView`, and `exposure` from `FlyCamera::getWorld()` and
  `FlyCamera::getSettings()`, `FlyCamera.hpp:77-79`), **Update from Scene Camera** (overwrites
  the selected key with `FlyCamera`'s current parameters), **Jump Scene Camera to Key**
  (moves `FlyCamera` to the selected key's pose, FOV, and exposure—also triggered by
  double-clicking a key marker—via a `FlyCamera::setPose` helper using the yaw/pitch extraction
  in `FlyCamera.cpp:44-47`), and **Distribute Times by Distance** (prompts for total duration
  or speed in m/s and assigns timestamps across non-`Step` keys in proportion to each segment's
  evaluated arc length).
- **Track ruler:** horizontal time ruler with zoom/pan, draggable playhead (live scrubbing),
  and clickable key markers whose shape matches the key's interpolation mode (circle for
  `Smooth`, diamond for `Linear`, square for `Step`, following Unreal Sequencer's visual cue
  so hard cuts stand out immediately).
- **Selection sync:** clicking a key marker selects that key entity in the Hierarchy and
  Inspector, where its `Transform`, `time`, `interpolation`, `easing`, `verticalFieldOfView`,
  `exposure`, and `lookAtTarget` are edited through standard edit commands. Dragging a marker
  horizontally edits its `time` through a normal edit command on release (avoiding command
  flooding mid-drag).
- **Inspector entity picker note:** `FieldKind::Entity` is currently read-only in the
  inspector (`FieldValue.hpp:12-16`). Picking `CameraPath::camera` and
  `CameraPathKey::lookAtTarget` needs an entity dropdown or Hierarchy drag-drop target in the
  inspector (included in T9's editor card below).

## Scene-view path visualization

Path lines plug directly into `Visualizers` (`Visualizers.hpp:31-62`, `Visualizers.cpp:20-40`),
so they draw in the scene view only and never appear in the game view or the runtime:
- `FramePacket` carries a lightweight `std::vector<PacketCameraPath>` extracted by
  `FrameExtraction` (one record per `CameraPath` entity: entity id, key entity ids, evaluated
  polyline segments tagged as curve vs. cut, and optional preview camera frustum when preview
  is active).
- `Visualizers::build` appends line pairs (`ShapeVertex`) for each path:
  - **Curve segments:** sample `Smooth` segments at 16 subdivisions (1 segment for `Linear`)
    with a distinct path colour, brighter when the path or any of its key entities is selected.
  - **Hard cuts (`Step`):** draw a dashed line (or omit the solid line with a small cut tick)
    between the two keys so cuts read clearly apart from continuous motion.
  - **Key markers:** draw a small forward-pointing chevron or mini-frustum at each key,
    highlighted when that key entity is selected.
  - **Preview ghost:** while Timeline preview is active, draw a camera frustum at the current
    preview pose along the path so Miguel can see where the game camera is from the scene view.

## Baseline: Unity, Unreal, Blender, and Cinema 4D

Checked against official documentation on 2026-12-17.

| Aspect | Unity Timeline + Cinemachine 3 | Unreal Engine 5.9 Sequencer | Blender 5.3 | Cinema 4D | TechEngine (T9) |
|---|---|---|---|---|---|
| Path & timing separation | `CinemachineSplineDolly` separates spline geometry from keyed `CameraPosition` (`Knot`, `Distance`, or `Normalized`) | `Camera Rig Rail` (Blueprint Spline) + keyed `Current Position on Rail` (`0..1`) in `LevelSequence` | `Follow Path` constraint (`Fixed Position` `0..1`) + `Offset Factor` keyed in Graph Editor | `Align To Spline` tag (`Uniform` intermediate points) + keyed `Position` (`0..100%`) | Child `CameraPathKey` entities with explicit `time`, per-segment arc-length LUT, and **Distribute Times by Distance** |
| Viewport framing & keying | Scene view waypoints + Timeline Record (auto-key) button | Pilot (`Lock Cine Camera`) inside viewport + `Enter` hotkey to key Transform | `Align Active Camera to View` + `Lock Camera to View` + `I` keyframe hotkey | `Cameras / Use Camera` viewport link + record keyframes or `Camera Morph` | **Capture / Update from Scene Camera** (`FlyCamera` pose + FOV + EV100) + **Jump Scene Camera to Key** |
| Interpolation & visual cues | Spline curve + Animation Track curves | Cubic Auto/User/Break, Linear, Constant (hotkeys `1–5`), distinct key icon shapes | Bezier (default ease), Linear, Constant (`T` menu in Graph Editor) | Linear, Cubic (`Soft 1`), Akima (`Soft 2`) in `Camera Morph` + F-Curves | Centripetal Catmull-Rom (`Smooth`), `Linear`, `Step`, easing presets (Should), distinct key shapes |
| Orientation, look-at, roll | Look-At target + `Path` / `Path No Roll` + `Cinemachine Spline Roll` | `Lock Orientation to Rail` + CineCamera Lookat Tracking | `Track To` constraint (`-Z` track, `Y` up) stacked below `Follow Path` | `Target` tag (Null, optionally on a second spline) + `Camera Morph` `Stabilize` (zero roll) | Per-key `lookAtTarget` entity + `keepHorizonLevel` (default on) to prevent Slerp roll tilt |
| Hard cuts | Virtual Camera clips / cuts on Cinemachine Track | Dedicated Camera Cuts track + Constant tangents | Scene Timeline camera markers (`Bind Camera to Markers`) | `Stage` object switching between cameras | `Step` key mode + `Camera::cutCount`, which makes `PacketHistory` snap instead of blend |
| Editor preview | Timeline Preview mode (FixedSpeed Auto-Dolly runs in Play only) | Sequencer scrubs live and restores pre-animated state on close | Scrubs live in 3D Viewport / Camera View | Scrubs live in Perspective View | Non-dirtying extraction override; `Scene` components are never mutated |

### Intentionally deferred from the baseline

Recorded so they read as scoped choices rather than oversights:
- **Tangent-only orientation (`FollowPath`)** and **path-level default `lookAtTarget`**: easy
  additions later if showcase paths need long un-aimed corridor flights or 20-key orbits.
- **Game-view Piloting (`Lock Camera to View`)** and **Auto-Key record mode**: `FlyCamera` +
  Capture/Update/Jump gives fast framing without wiring navigation input into `GameViewPanel`.
- **Two-spline animated look-at targets, multi-camera morphing, and Graph/F-Curve editors**:
  out of scope for T9; revisit if in-game cut-scenes need them after E11.

### Sources

Read on 2026-12-17 for S13-D2:

| Source | Documentation consulted |
|---|---|
| Unity Cinemachine 3.1.8 / 6.7.0 | `CinemachineSplineDolly` manual & API, `CinemachineUsingSplinePaths` manual (`docs.unity3d.com`) |
| Unreal Engine 5.9 | *Camera Jibs and Dollies*, *How to Animate Cinematic Cameras*, *Creating Animation Keyframes*, *Sequencer Hotkeys* (`dev.epicgames.com`) |
| Blender 5.3 Manual | *Camera View* (`Align Active Camera to View`, `Lock Camera to View`), `Follow Path` + `Track To` workflows (`docs.blender.org`) |
| Maxon Cinema 4D Help | *Camera Object*, *Align To Spline: Tag Properties*, *Camera Morph* & *Tag Properties* (`help.maxon.net`) |

## T9 build cards (cut for a later sprint)

Cut against [[Cinematics - Brief]] and this design note for `/sprint-prep` to schedule once E2
has capacity (target: Sprint 14 or 15). Every card fits one 2–6h session.

### Core and runtime cards (T9-1, T9-2)

1. **T9-1 · `CameraPath` components and `CameraPathEvaluator`** · `P1` · 🟠 Moderate (2–3h) ·
   *Candidate 🤖 Claude.*
   - `done:` `CameraPath` (with `active`, `loop`, `keepHorizonLevel`, `camera`) and `CameraPathKey`
     in `engine/core/include/TechEngine/core/components/`, registered in both apps;
     `CameraPathEvaluator` in `core` supporting `Smooth` (centripetal Catmull-Rom with 16-sample
     per-segment arc-length LUT), `Linear`, `Step` (with cut flag and spline break), `loop`,
     FOV/exposure clamping, `keepHorizonLevel` roll stabilization, and `lookAtTarget` (including
     shared-target orbit); `SceneAsset` round-trips a path with child keys and `Entity` references.
   - *Tests (headless):* single-key, multi-key smooth/linear/step evaluation, arc-length speed
     uniformity on curved segments, `keepHorizonLevel` eliminating mid-segment roll tilt (and
     preserving intentional roll when false), spline continuity broken across `Step`, uneven key
     spacing with no overshoot/NaN, look-at orbit orientation, loop wrap, and `SceneAsset`
     save/load round-trip.
2. **T9-2 · Runtime playback and cut-aware camera interpolation** · `P1` · 🟠 Moderate (2–3h) ·
   After T9-1.
   - `done:` `CameraPathSystem` in `core` wired into `RuntimeApp`; starts paused on key 0 of the
     active path (`ComponentFlag`), `Space` toggles Play/Pause, `R` resets to key 0 paused;
     `FramePacket::mainCameraCut` snaps `PacketHistory` on hard cuts and resets; `PacketHistory`
     interpolates camera rotation with slerp and `verticalFieldOfView`/`exposure` with `lerp`
     when not cut.
   - *Tests (headless):* `CameraPathSystem` tick progression, `Space` play/pause/restart-at-end,
     `R` reset, `mainCameraCut` suppressing `PacketHistory` blend, and FOV/exposure interpolation.

### Editor cards (T9-3 to T9-5)

3. **T9-3 · Scene-view path visualizers and editor preview override** · `P1` · 🟠 Moderate (2–3h) ·
   After T9-1 and T9-2.
   - `done:` `FrameExtraction` extracts `PacketCameraPath` and applies the editor's non-dirtying
     preview override to the game view camera plus a preview frustum marker; `Visualizers` draws
     curve segments, dashed `Step` cuts, key markers, selection highlight, and the preview
     frustum in the scene view only; `EditorApp` accepts `SetCameraPathPreviewCommand` without
     raising `editRevision`.
   - *Tests (headless):* visualizer vertex counts for smooth/linear/step paths and selection
     colours; preview override changes game-view `PacketCamera` while leaving `Scene` camera
     `Transform` and `editRevision` unchanged.
4. **T9-4 · Timeline panel and inspector entity picker** · `P1` · 🟢 Deep (4–6h) · After T9-3.
   - `done:` dockable `TimelinePanel` under the *Window* menu with path selector, Play/Pause,
     Stop, Loop, time ruler, live playhead scrubbing, distinct key marker shapes (`Smooth` circle,
     `Linear` diamond, `Step` square) synced with Hierarchy/Inspector selection, horizontal time
     drag, Add Key, Capture/Update from Scene Camera (copying `FlyCamera`'s position, rotation,
     `verticalFieldOfView`, and `exposure`), Jump Scene Camera to Key (`FlyCamera::setPose`, also
     on marker double-click), and Distribute Times by Distance; Inspector supports editing
     `FieldKind::Entity` fields (`CameraPath::camera`, `CameraPathKey::lookAtTarget`) via entity
     picker/drag-drop; `EditorApp` drives smooth preview playback via `requestMainFrame`.
   - *Tests:* command tests for Add Key, Capture/Update from Scene Camera (verifying position,
     rotation, FOV, and exposure match `FlyCamera`), Distribute Times by Distance, and time drag;
     unit test for `FlyCamera::setPose`; windowed check authoring a Sponza fly-through with
     FOV/exposure, look-at orbit, and a hard cut, then exporting and playing it in `runtime.exe`
     with `Space`/`R`.
5. **T9-5 · Per-segment speed easing (Should)** · `P3` · 🟡 Light (1–2h) · *Candidate 🤖 Auto.*
   After T9-1 and T9-4.
   - `done:` `EaseIn`, `EaseOut`, and `EaseInOut` remapping in `CameraPathEvaluator`, exposed on
     `CameraPathKey` in the Inspector and reflected in Timeline key tooltips. Cut first if E2
     runs long.
   - *Tests (headless):* monotonic boundary values (`u = 0, 0.5, 1`) and midpoint slopes for all
     four easing modes.

## Open questions

- **Scripted cut-scene playback API and camera blending:** how a game script starts, stops,
  listens for completion, and blends back to the player camera. Owner: E11 (A1) design.

## References

- Components and one-active helper: `engine/core/include/TechEngine/core/components/Camera.hpp:13-37`,
  `engine/core/include/TechEngine/core/scene/ComponentFlag.hpp:13-47`.
- Entity reference serialization: `engine/core/src/scene/SceneAsset.cpp:54-83`,
  `engine/core/include/TechEngine/core/serialization/ReferenceVisitor.hpp:14-60`.
- Inspector entity field kind and scene camera:
  `apps/editor/src/edit/fields/FieldValue.hpp:12-16`,
  `apps/editor/src/edit/camera/FlyCamera.hpp:31-80`,
  `apps/editor/src/edit/camera/FlyCamera.cpp:44-47`.
- Extraction, camera interpolation, and visualizers:
  `engine/client/include/TechEngine/client/render/FramePacket.hpp:20-69`,
  `engine/client/src/render/FrameExtraction.cpp:17-34`,
  `engine/client/src/render/PacketHistory.cpp:104-135`,
  `engine/client/src/render/Visualizers.hpp:14-62`,
  `engine/client/src/render/Visualizers.cpp:20-40`.
- Runtime registration: `apps/runtime/src/RuntimeApp.cpp:47-63`.
