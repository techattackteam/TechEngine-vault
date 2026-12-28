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
| Key storage | Child entities under the path entity (`Transform` + `CameraPathKey`). Playback orders them by `time`; the editor keeps their sibling order matching it (*Key order and names*). | Miguel, 2026-12-17 (S13-D2); sibling order from S14-T17 (#290), Dec 20 |
| Key order and names | `CameraPath::orderKeys` puts a path's keys in time order among its children, taking the order from `CameraPathEvaluator`, and names each `Key #n` by its place, whatever name it had. Any other child keeps its slot. Add Key, Capture and Distribute call it; a field edit, Add or Remove Component and Delete reach it through the registry record ([[Editor - Design]] § *Decided*, *An entity its parent orders*). The Hierarchy may delete a key but not rename or move it. A reorder or rename leaves no edit record, because both follow from the times, so an undo that restores a key's `time` must order its path again. A scene saved before this keeps its keys' old names until their first edit. | Miguel at S14-T17's `/card-start`, Dec 20; #290 |
| Path entity placement | A separate entity holds `CameraPath` and parents the key entities. It drives the scene's active main `Camera` by default, or an optional `Camera` `Entity` reference. | Miguel, 2026-12-17 (S13-D2) |
| Active path selection | `CameraPath::active` uses `ComponentFlag` so multiple paths can live in one scene and the first active one in hierarchy order plays in the runtime. | Miguel, 2026-12-17 (S13-D2) |
| Interpolation | Centripetal Catmull-Rom (α = 0.5) with per-segment arc-length sampling for even speed, shortest-arc Slerp with optional horizon stabilization (`keepHorizonLevel`, on by default), clamped Catmull-Rom for FOV and exposure, plus `Linear` and `Step` (hard cut). | Miguel, 2026-12-17 (S13-D2) |
| Hard cut handling | `Step` breaks spline continuity on both sides. A tick that jumps the camera adds one to `Camera::cutCount` (unsaved), and `PacketHistory` snaps instead of blending whenever two packets disagree on the count or on the main camera entity. A one-tick `FramePacket` flag was dropped because render can miss the packet that carries it (§ *Render thread camera interpolation*). | Miguel, 2026-12-17 (S13-D2); carrier changed in S14-T2 (#287), Dec 19 |
| Editor preview while Stopped | Non-dirtying preview override. A non-edit command stores the path and time in `EditSession`, and frame extraction overwrites the target camera's entry in the packet and flags it `previewed`. The packet holds no camera of the game view's own (the game view reads the main camera's entry), and the flagged entry's frustum is the scene view's preview marker. The `Scene` and `editRevision` never change. | Miguel, 2026-12-17 (S13-D2); in place, Miguel at S14-T3's `/card-start` (#288), Dec 19 |
| One active path per scene in the editor | `CameraPath` is registered with its flag (`registerComponent<CameraPath, &CameraPath::active>`), so the registry record's shared rule applies: ticking `active` clears it on every other path in the same edit, a path added while another is active starts cleared, and a load with several warns, with the first in hierarchy order winning. No helper is owed; S14-T1 registers the flag in both apps ([[Editor - Design]] § *Decided*, *One flagged component per scene*). | S13-T14 (#282), Dec 17; closed Dec 18 |
| E2 runtime playback start | Runtime starts paused at key 0 on the active path, one frame after the camera's saved pose. `Space` starts or pauses playback, and restarts a finished path that does not loop; `R` resets to key 0 paused. Replaced by E11 scripting triggers later. | Miguel, 2026-12-17 (S13-D2); first frame from S14-T2 (#287), Dec 19 |
| Evaluator shape | `CameraPathEvaluator::build(scene, path)` copies the keys and targets (rebuild after they move); `evaluate(time, sample)` fills position, rotation, FOV and exposure; the cut is a query, `crossesCut(from, to)`, true across a `Step` cut, two keys at one time, or a loop wrap (even on a closed loop). Lives in `core/cinematics/`. Also public since S14-T3: `getKeys` (sorted, each with its entity), `getKeyRotation` (the rotation the camera takes at a key) and `breaksAfter(key)`, which also sees a cut between two keys at one time, where `crossesCut` has no time to cross. `toPathTime(time)` is public since S14-T4, so the Timeline wraps a looping path with the evaluator's own rule. | S14-T1 (#284), lane decision, Dec 18; kept at merge. Accessors from S14-T3 (#288), Dec 19; `toPathTime` from S14-T4 (#289), Dec 20 |
| Timeline data | The editor snapshot holds one row per camera path, in hierarchy order, each with its `CameraPathEvaluator` already built (`EditorSnapshot::cameraPaths`), so the Timeline reads keys, evaluates poses and wraps loops on main without the scene. | S14-T4 (#289), Dec 20 |
| Key authoring from the Timeline | Add Key takes the path's pose at the playhead, or the scene camera's on a path with no keys. Add Key and Capture are disabled while a key sits at the playhead, because a second key at one time is a hard cut and selecting a key parks the playhead exactly there. Closing the Timeline ends the preview. | S14-T4 (#289); the guard and the close from `/card-review`, Dec 20 |
| Distribute Times by Distance | The first key keeps its time. A Smooth segment is measured along its curve and a Linear one as a straight line. A Step segment, two keys at one time and a turn in place (no distance) keep their duration; the moving segments share what is left of a total duration, or move at a speed. It refuses a total the fixed segments already use up, and a path that never moves. | S14-T4 (#289); the fixed segments from `/card-review`, taken in the fix and kept at merge, Dec 20 |
| Key editing and key preview | The Inspector stays the one editor of a key's fields; the Timeline sets only `time` (marker drag), the pose (Capture/Update) and `interpolation` (marker right-click). Selecting a key parks the preview on its `time`, so the Game View shows the key's shot while it is edited (§ *Timeline panel UI*). | Miguel at S14-T4's `/card-start`, Dec 19 |
| Camera choice | `CameraPath::findCamera` picks the path's named camera when it is a live entity with a `Camera`, else the main camera. The runtime system and the editor preview both call it. | S14-T3 (#288), Dec 19 |
| Scene-view path drawing | Frame extraction samples each path's line into the packet, only when the app asks for it (`ClientApp::describeFrameExtraction`; the runtime asks for none). `Visualizers` only draws it: lines, dashed cuts, and per key a camera marker plus a see-through cube (§ *Scene-view path visualization*). | S14-T3 (#288), Dec 19 |
| Segment speed | A key holds `speedUp` and `slowDown`, the parts of its segment's time spent speeding up from rest and slowing down to rest. They replace the four-value `easing`, so the presets are only quick picks in the Timeline's key menu. The Timeline draws the speed as a bar with a handle per ramp (§ *Timeline panel UI*). A ramp always starts or ends at rest; carrying part of the speed through a key is parked with [[Backlog]]'s *Finer control over a camera path's curve*. The interpolation is saved as `uint8`; an unknown byte reads back as the default. | Miguel, trial accepted "for now" without `/triage`, Dec 22 (S14-T5, #302) |
| Scene version 2 | The two amounts changed `CameraPathKey`'s payload, so `SCENE_KIND` went to version 2: an old scene is refused instead of losing its keys at the next save. The dev project's scene was rewritten in the same PR ([[Serialization - Design]] § *Open questions*). | S14-T5 (#302), Dec 22 |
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
both `EditorApp` and `RuntimeApp` (`RuntimeApp.cpp:52-63`). `SceneAsset` already serializes and
remaps `Entity` references through `ReferenceVisitor` (`SceneAsset.cpp:50-79`,
`ReferenceVisitor.hpp:44-48`), so no scene format redesign is required.

### `CameraPath` (`TechEngine::CameraPath`)

| Field | Type | Default | Meaning |
|---|---|---|---|
| `active` | `bool` | `true` | Marks the path the runtime plays; resolved via `ComponentFlag` (`ComponentFlag.hpp:14-59`). |
| `loop` | `bool` | `false` | Wraps time back to key 0 after the last key instead of stopping on the last frame. |
| `keepHorizonLevel` | `bool` | `true` | Keeps world up vertical during rotation interpolation so Slerp never tilts the horizon unless turned off for banked shots. |
| `camera` | `Entity` | invalid | Optional target camera entity; when invalid, drives the scene's active main `Camera`. |

### `CameraPathKey` (`TechEngine::CameraPathKey`)

| Field | Type | Default | Meaning |
|---|---|---|---|
| `time` | `float` | `0.0f` | Timestamp in seconds from the start of the path (`>= 0`). |
| `interpolation` | `CameraPathInterpolation` (`uint8_t`) | `Smooth` | Segment mode from this key to the next: `Smooth`, `Linear`, or `Step`. |
| `speedUp` | `float` | `0.0f` | Part of the time to the next key spent speeding up from rest, `[0, 1]`. |
| `slowDown` | `float` | `0.0f` | Part of the time to the next key spent slowing down to rest, `[0, 1]`. |
| `verticalFieldOfView` | `float` | `60.0f` | Keyed camera vertical FOV in degrees, clamped to `[1.0, 179.0]` (`Camera.hpp:46`). |
| `exposure` | `float` | `0.0f` | Keyed EV100 exposure, clamped to `[-10.0, 20.0]` (`Camera.hpp:49`). |
| `lookAtTarget` | `Entity` | invalid | Optional entity whose world position overrides key rotation when valid. |

A path collects its direct children that carry both `Transform` and `CameraPathKey`, sorts them
stably by `(time, hierarchy order)`, and evaluates against their world transforms. A path with
zero keys does nothing; a path with one key holds that key's pose. Duplicate timestamps act as
an instantaneous cut to the later key in sort order.

## Interpolation and evaluation

Path evaluation is a pure, headless helper in `core` (`CameraPathEvaluator`) shared by the
runtime system, the editor preview override, and the visualizer builder.

### Segment parameter and speed ramps

Given sorted keys `K[0] ... K[n - 1]` and sample time `t`:
1. Clamp `t` to `[t0, t_last]` when `loop` is false; when `loop` is true and `t_last > t0`,
   wrap `t = t0 + fmod(t - t0, t_last - t0)`.
2. Locate segment `[K[i], K[i + 1]]` with `t_i <= t <= t_{i+1}` and compute
   `u = (t - t_i) / (t_{i+1} - t_i)`.
3. If `K[i].interpolation == Step`: hold `K[i]` for `t < t_{i+1}` and snap to `K[i + 1]`
   when crossing `t_{i+1}`. The caller asks `crossesCut` whether a tick crossed the cut
   (§ *Decided*, *Evaluator shape*).
4. Remap `u` by the key's ramps `a = speedUp` and `b = slowDown`. The speed rises in a straight
   line over `a`, holds at `v = 2 / (2 - a - b)` times the segment's average, and falls over `b`,
   so the camera still arrives on time: `v u² / 2a` while speeding up, `v (u - a / 2)` between, and
   `1 - v (1 - u)² / 2b` while slowing down. When `a + b > 1`, both shrink to fit. `a = 1, b = 0`
   is exactly `u²`.

### Position, lens, and orientation

- **Position (`Linear`):** `glm::mix(p_i, p_{i+1}, u)`.
- **Position (`Smooth`):** **Centripetal Catmull-Rom** (α = 0.5) over
  `(P[i - 1], P[i], P[i + 1], P[i + 2])`, re-parameterized through a 16-sample per-segment
  **arc-length lookup table** (binary-searched and linearly interpolated) so the camera moves
  at constant spatial speed along curved bends before the ramps are applied. At path ends or across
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
    TL["Timeline Panel (main)<br/>Play / Pause / Stop / Scrub"] -->|"SetCameraPathPreviewCommand"| PS["EditSession preview<br/>(active, path, time)"]
    PS -->|"describeFrameExtraction"| SIM["FrameExtraction (simulation thread)<br/>evaluates CameraPathEvaluator"]
    SIM -->|"overwrites the target camera's entry<br/>(Scene untouched)"| FP["FramePacket"]
    FP -->|"game view draws preview"| GV["Game View"]
    FP -->|"scene view draws path line<br/>+ preview frustum"| SV["Scene View"]
```

- When the user drags the scrub bar or presses Play in the Timeline panel, main sends a
  non-edit `SetCameraPathPreviewCommand` (`EditorCommands::setCameraPathPreview`) carrying a
  `CameraPathPreview` (`active`, `path`, `time`). The simulation thread stores it in
  `EditSession` beside the selection. It records nothing, so `editRevision` and the saved state
  stay as they were. Stop sends an inactive preview.
- While `playing`, main advances `time` by ImGui's delta time each frame and calls
  `requestMainFrame` (the same mechanism `TaskList` uses) so frames keep flowing smoothly
  without a periodic background timer.
- `EditorApp::describeFrameExtraction` hands the preview to frame extraction, and
  `FrameExtraction::applyCameraPathPreview` (`FrameExtraction.cpp:42-76`) runs after the
  cameras are extracted. It picks the camera with `CameraPath::findCamera`, evaluates the path
  at the preview time, and overwrites that camera's packet entry: position and rotation, with
  the camera's scale kept as the runtime keeps it, then FOV and exposure. It sets `previewed`,
  and the scene view draws that entry's frustum in the preview colour. Neither the camera
  entity's `Transform` nor its `Camera` component changes.
- A path that is dead, has no `CameraPath` or has no keys previews nothing. While Stopped,
  every packet carries the same tick, so `PacketHistory` replaces the current packet instead of
  blending two, and a preview that jumps needs no `cutCount`.

### Timeline panel UI

A new dockable `TimelinePanel` (`apps/editor/src/ui/panels/TimelinePanel.{hpp,cpp}`) opened
from the *Window* menu (alongside *Background Tasks*):
- **Toolbar:** path selector dropdown (lists every `CameraPath` entity in the snapshot),
  **Play / Pause**, **Stop**, **Loop** toggle, numeric current-time input, **Add Key** (at
  current time), **Capture from Scene Camera** (creates a new key at current time by copying
  the scene view `FlyCamera`'s full parameters: world position, world rotation,
  `verticalFieldOfView`, and `exposure` from `FlyCamera::getWorld()` and
  `FlyCamera::getSettings()`, `FlyCamera.hpp:89-93`), **Update from Scene Camera** (overwrites
  the selected key with `FlyCamera`'s current parameters), **Jump Scene Camera to Key**
  (moves `FlyCamera` to the selected key's pose, FOV, and exposure—also triggered by
  double-clicking a key marker—via a `FlyCamera::setPose` helper using the yaw/pitch extraction
  in `FlyCamera.cpp:44-47`), and **Distribute Times by Distance** (a total duration or a speed
  in m/s; what it measures and which segments keep their time is § *Decided*, *Distribute Times
  by Distance*).
- **Track ruler:** horizontal time ruler with zoom/pan, draggable playhead (live scrubbing),
  and clickable key markers whose shape matches the key's interpolation mode (circle for
  `Smooth`, diamond for `Linear`, square for `Step`, following Unreal Sequencer's visual cue
  so hard cuts stand out immediately). A horizontal scroll bar under the track pans the view;
  its thumb is the visible span over the path's length, so it shrinks as the view zooms in, and
  it still reaches a view panned or scrubbed past the last key (S14-T17, #290).
- **Selection sync:** clicking a key marker selects that key entity in the Hierarchy and
  Inspector, where its `Transform`, `time`, `interpolation`, `speedUp`, `slowDown`, `verticalFieldOfView`,
  `exposure`, and `lookAtTarget` are edited through standard edit commands. The Inspector stays
  the one editor of a key's fields; the Timeline adds only what it can show: a marker's
  right-click menu sets `interpolation` (Smooth, Linear, Step). Dragging a marker
  horizontally edits its `time` through a normal edit command on release (avoiding command
  flooding mid-drag).
- **Speed row (S14-T5, #302):** under the markers, each segment that moves is a bar whose height is
  the camera's speed relative to that segment's average, so equal bars in two segments can be
  different speeds. A cut has no bar. The handle at the inner end of each ramp edits it: the bar
  follows the drag, and one command carries the result on release. A right-click on a marker or a
  bar opens the key menu, which adds four speed presets (Constant Speed, Ease In, Ease Out,
  Ease In Out) to the interpolation modes.
- **Selection parks the preview:** when the selection lands on a key of the shown path (from a
  marker or from the Hierarchy), the Timeline pauses and moves the playhead to that key's
  `time`. The Game View then shows the key's shot, and an Inspector edit to the key shows on
  the next frame, because the preview rebuilds the path from the scene on every extraction.
  Play runs on from the playhead, so it shows the move to the next key. The playhead jumps only
  when the selection changes and never follows the key afterwards, so scrubbing never fights
  the selection.
- **Inspector entity picker:** an `Entity` field (`CameraPath::camera`,
  `CameraPathKey::lookAtTarget`) is a combo over the hierarchy, with None first, and a drop
  target for one entity dragged from the Hierarchy ([[Editor - Design]] § *Fields*).

## Scene-view path visualization

Path lines plug into `Visualizers` (`Visualizers.cpp:26-49`), so they draw only in a view
that asks for shapes, which is the scene view, and never in the game view or the runtime. As
built by S14-T3 (#288, Dec 19):
- **Extraction samples the line.** `FrameExtraction::extractCameraPaths`
  (`FrameExtraction.cpp:143-205`) writes one `PacketCameraPath` per `CameraPath` entity, with
  ranges into `cameraPathKeys` (each key's entity, and a world turned by `getKeyRotation`) and
  `cameraPathPoints`. The points start on the first key. A segment the evaluator
  `breaksAfter` adds one cut point on the next key, a `Linear` segment adds the next key, and a
  `Smooth` segment adds 16 evaluated points ending on it.
- **Lines:** `Visualizers::addCameraPath` (`Visualizers.cpp:96-115`) draws a solid line into
  each point and a dashed line into a cut point (0.25 m dashes and gaps, at least two dashes),
  in the path colour, brighter when the path or any of its keys is selected.
- **Key markers:** a 0.4 m camera shape with a small roll triangle on top, in the selected-key
  colour when that key is selected, plus a 0.08 m cube at 35% opacity on the key's position. The
  cube is triangles, drawn after the lines by the shape pass's second, alpha-blended pipeline
  (`FrameRenderer.cpp:528-534`, `:652-657`).
- **Preview marker:** the previewed camera's own frustum, in the preview colour whether it is
  selected or not (§ *Non-dirtying preview override*).

## Baseline: Unity, Unreal, Blender, and Cinema 4D

Checked against official documentation on 2026-12-17.

| Aspect | Unity Timeline + Cinemachine 3 | Unreal Engine 5.9 Sequencer | Blender 5.3 | Cinema 4D | TechEngine (T9) |
|---|---|---|---|---|---|
| Path & timing separation | `CinemachineSplineDolly` separates spline geometry from keyed `CameraPosition` (`Knot`, `Distance`, or `Normalized`) | `Camera Rig Rail` (Blueprint Spline) + keyed `Current Position on Rail` (`0..1`) in `LevelSequence` | `Follow Path` constraint (`Fixed Position` `0..1`) + `Offset Factor` keyed in Graph Editor | `Align To Spline` tag (`Uniform` intermediate points) + keyed `Position` (`0..100%`) | Child `CameraPathKey` entities with explicit `time`, per-segment arc-length LUT, and **Distribute Times by Distance** |
| Viewport framing & keying | Scene view waypoints + Timeline Record (auto-key) button | Pilot (`Lock Cine Camera`) inside viewport + `Enter` hotkey to key Transform | `Align Active Camera to View` + `Lock Camera to View` + `I` keyframe hotkey | `Cameras / Use Camera` viewport link + record keyframes or `Camera Morph` | **Capture / Update from Scene Camera** (`FlyCamera` pose + FOV + EV100) + **Jump Scene Camera to Key** |
| Interpolation & visual cues | Spline curve + Animation Track curves | Cubic Auto/User/Break, Linear, Constant (hotkeys `1–5`), distinct key icon shapes | Bezier (default ease), Linear, Constant (`T` menu in Graph Editor) | Linear, Cubic (`Soft 1`), Akima (`Soft 2`) in `Camera Morph` + F-Curves | Centripetal Catmull-Rom (`Smooth`), `Linear`, `Step`, two adjustable speed ramps per key with easing presets, distinct key shapes |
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
   After T9-1 and T9-4. Built as two ramps per key instead (§ *Decided*, *Segment speed*).
   - `done:` `EaseIn`, `EaseOut`, and `EaseInOut` remapping in `CameraPathEvaluator`, exposed on
     `CameraPathKey` in the Inspector and reflected in Timeline key tooltips. Cut first if E2
     runs long.
   - *Tests (headless):* monotonic boundary values (`u = 0, 0.5, 1`) and midpoint slopes for all
     four easing modes.

## Open questions

- **Scripted cut-scene playback API and camera blending:** how a game script starts, stops,
  listens for completion, and blends back to the player camera. Owner: E11 (A1) design.

## References

- Components and one-active helper: `engine/core/include/TechEngine/core/components/Camera.hpp:20-60`,
  `engine/core/include/TechEngine/core/scene/ComponentFlag.hpp:14-59`.
- Entity reference serialization: `engine/core/src/scene/SceneAsset.cpp:50-79`,
  `engine/core/include/TechEngine/core/serialization/ReferenceVisitor.hpp:14-60`.
- Inspector entity field kind and scene camera:
  `apps/editor/src/edit/fields/FieldValue.hpp:12-18`,
  `apps/editor/src/edit/camera/FlyCamera.hpp:35-143`,
  `apps/editor/src/edit/camera/FlyCamera.cpp:44-47`.
- Extraction, camera interpolation, and visualizers:
  `engine/client/include/TechEngine/client/render/FramePacket.hpp:22-95`,
  `engine/client/src/render/FrameExtraction.cpp:22-76`,
  `engine/client/src/render/PacketHistory.cpp:109-150`,
  `engine/client/src/render/Visualizers.hpp:39-80`,
  `engine/client/src/render/Visualizers.cpp:26-49`.
- Runtime registration: `apps/runtime/src/RuntimeApp.cpp:52-73`.
