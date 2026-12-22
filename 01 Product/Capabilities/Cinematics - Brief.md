# Cinematics: Brief

**Map:** [[Capability Map]] § *Cinematics*
**Goals:** E2 (T9 camera paths); in-game cut-scenes later (after the demo, with E11 scripting).
**Status:** agreed (2026-12-17)
**Feeds:** [[Cinematics - Design]] (S13-D2).

## Who uses it

- **Players:** nobody in Phase 1 or in the TechAttack demo. Later, players watch real-time
  cut-scenes built on the same camera path system.
- **Developers:** in Phase 1, Miguel recording monthly YouTube showcases of the engine in the
  exported runtime. Later, developers building real-time cut-scenes and showcase fly-throughs
  in their own games.

## Scenarios

1. Miguel opens `projects/dev` in the editor, adds a camera path to Sponza, flies the scene
   view camera to a framing he likes, and captures a key on the timeline.
2. He builds an orbit around an object using a look-at target, adds a smooth move from a
   shaded colonnade into direct sunlight with a keyed exposure and FOV change, and inserts a
   hard cut to a second angle.
3. He drags the playhead on the timeline to inspect any moment in the game view, then presses
   Play in the timeline panel. The game view flies the path while the scene view camera stays
   put and draws the path line through its keys. When he presses Stop, the scene stays clean
   with no unsaved changes from previewing.
4. He exports the project, opens `runtime.exe`, and sees the scene paused on key 0. He starts
   OBS recording, presses `Space` to start the fly-through, and presses `R` to reset to key 0
   if he wants another take.
5. He edits several recorded shots from one or more paths together in external video editing
   software to publish the showcase.

## Requirements

| | Requirement | Why |
|---|---|---|
| **Must, showcase** | Smooth curves, linear segments, and hard cuts (step) on a camera path, with even spatial speed along curves, a level horizon by default (with optional roll), and no one-frame motion smear across a hard cut. | Scenarios 2 and 4; professional showcase camera motion ([[Channel]]) |
| **Must, showcase** | Each key controls position, rotation, camera vertical FOV, camera exposure (EV100), and an optional look-at target. | Scenario 2; showcases transition between lit and shaded spaces and orbit subjects |
| **Must, showcase** | A timeline panel in the editor with Play, Pause, Stop, live scrubbing into the game view, a Loop toggle for preview, distinct marker shapes per interpolation mode, and a one-click constant-speed time distributor. | Scenarios 1 and 3; [[Capability Map]] § *Cinematics* |
| **Must, showcase** | A mechanism to create a new key (or update the selected key) directly from the scene-view camera's current parameters (position, rotation, vertical FOV, and exposure), and to jump the scene-view camera to any key to refine its framing. | Scenario 1; fast, intuitive shot framing without hand-typing transforms |
| **Must, showcase** | Previewing or scrubbing in the editor never leaves the camera modified or the scene dirty after Stop. | Scenario 3; safe authoring before T8 undo and T6 Play mode exist |
| **Must, showcase** | The scene view draws each camera path as a line through its keys while the scene view camera stays still. | Scenario 3; [[Capability Map]] § *Cinematics* |
| **Must, showcase** | Multiple camera paths can live in one scene, with one marked active for the runtime. The runtime starts paused on key 0, starts and pauses on a hardcoded key (`Space`), resets to key 0 on `R`, and stops on the last key (unless Loop is set). | Scenarios 4 and 5; clean OBS takes without trimming launch frames |
| **Must, demo** | None. TechAttack's Phase 2 demo requires no cinematics; in-game cut-scenes stay in Later. | [[Capability Map]] § *Cinematics*, confirmed 2026-12-17 |
| **Should** | Per-segment speed: how long the camera speeds up and slows down between two keys, shown and dragged in the Timeline, with ease-in, ease-out and ease-in-out presets. | Improves camera starts and stops, and makes them visible while authoring |
| **Won't, for now** | Built-in video recording or fixed-frame image capture. | Miguel records the runtime in real time with OBS ([[Capability Map]], 2026-11-27) |
| **Won't, for now** | Multi-camera switching inside one timeline or shot sequencer. | Separate shots are edited together in video software |
| **Won't, for now** | Animating non-camera entities (lights, meshes, materials), audio tracks, event tracks, or a curve/graph editor. | Out of scope for T9; cut-scenes and scripting arrive later |
| **Won't, for now** | Script-driven playback triggers and gameplay camera handoff. | Waits for E11 scripting (A1) and Later cut-scenes |
| **Won't, for now** | Undo for timeline edits. | Waits for T8 editor workflow alongside E3 |

## Numbers

| Budget | Value |
|---|---|
| Path length | Up to about 2 minutes per path for a single showcase take. |
| Keys per path | Up to about 50 keys per path, with smooth editing and scrubbing at 60 fps. |
| Paths per scene | Several paths per scene (for example, 3 to 10 shots in Sponza), with one active for the runtime. |
| Runtime cost | Negligible fraction of the 16.6 ms frame budget; holds the shared 60 fps at 1080p target. |

## What developers will expect

Checked against official documentation on 2026-12-17 (sources listed in [[Cinematics - Design]]):

- **Unity Timeline + Cinemachine 3 (`CinemachineSplineDolly`):** separates path geometry from
  path position (keyed in normalized/distance units), supports look-at targets and `Path No Roll`,
  and uses auto-key recording in Timeline. TechEngine meets smooth splines, constant-speed
  traversal, horizon leveling, look-at, and scrubbing, and leaves multi-camera blending,
  tangent-only orientation, and auto-key recording out for E2.
- **Unreal Engine 5 Sequencer (`Camera Rig Rail`):** supports viewport camera piloting with
  hotkey keying (`Enter`), distinct keyframe icons by tangent type (Cubic Auto/User/Break,
  Linear, Constant), Camera Cuts tracks, and offline rendering. TechEngine meets viewport-based
  key capture/jump, distinct key shapes, lens/exposure keying, and hard cuts, and omits game-view
  piloting, manual tangent handles, and offline video export on purpose.
- **Blender 5.3 (`Follow Path` + `Track To` + `Camera View`):** aligns the active camera to the
  viewport (`Align Active Camera to View`), locks camera to view, tracks a target Empty, and
  edits timing in the Graph Editor. TechEngine meets viewport-to-key capture/jump, entity look-at
  targets, and constant-speed path motion, and leaves curve editors and camera-to-view lock out.
- **Cinema 4D (`Align To Spline` + `Target` + `Camera Morph`):** offers uniform spline speed,
  target nulls, and a `Stabilize` toggle to prevent unwanted horizon roll when morphing between
  cameras. TechEngine adopts horizon stabilization (`keepHorizonLevel`) and uniform arc-length
  traversal, and defers multi-camera morphing and two-spline target rigs.

## Depends on and constrains

- **Leans on:** `Camera` (`verticalFieldOfView`, `exposure`) and `Transform` in `core`,
  `Visualizers` in `client` for the scene-view path line, `SceneAsset` for saving paths with
  scenes, and `RuntimeApp` input delivery (`InputBuffer`) for the E2 start/reset keys.
- **Leans on ADR-027:** the editor runs Stopped only until E11 (T6 Play mode), so timeline
  playback and scrubbing must preview in the game view without requiring a Play session.
- **Constrains [[Cinematics - Design]]:** the component model must allow multiple paths per
  scene without moving keys when the camera moves, must keep the scene untouched during editor
  preview, and must stay cleanly triggerable from scripts once E11 arrives.

## Product check

- **P1 (reference game decides):** TechAttack's demo needs no cinematics. Cinematics exists
  for Phase 1 showcases ([[Channel]], [[Principles]] P4), approved at `/triage` on 2026-11-27.
  FOV/exposure keying and look-at targets serve P4's showcase quality bar while remaining
  general for future cut-scenes (P5).
- **P2 (built the way users build):** clean; playback is a general engine capability, and E2's
  hardcoded keybind is temporary until E11 scripting triggers playback.
- **P4 (show it) and shared targets:** clean; every Must appears directly on screen in the
  showcase at 60 fps and 1080p on Windows.

## Open questions

None for E2. How scripts start, stop, and blend out of a cut-scene camera path is deferred to
E11 (A1) when the scripting SDK is designed.

## Decided

| Question | Answer | Date |
|---|---|---|
| Runtime playback start in E2 | Start paused on key 0 until a hardcoded key (`Space`) starts playback, with `R` to reset to key 0. Scripting triggers playback later for cut-scenes. | 2026-12-17 |
| What a key controls in E2 | Position, rotation, vertical FOV, exposure (EV100), and an optional look-at target are all Musts. | 2026-12-17 |
| Motion types and shot structure | Smooth curves, linear segments, and hard cuts (step) on one path. Multi-shot editing stays in video software. | 2026-12-17 |
| Speed easing | Per-segment ease-in / ease-out is a Should (cut first if E2 runs long). | 2026-12-17 |
| Adjustable speed ramps | The amount is adjustable, with fade-style handles in the Timeline. Miguel accepted a working trial for now, without a `/triage`. The curve editor stays a Won't for now. | 2026-12-22 |
| TechAttack demo scope | Showcase-only for Phase 1 and the demo; in-game cut-scenes stay in Later. | 2026-12-17 |
| Editor authoring controls | Live timeline scrubbing into the game view, creating/updating keys from the scene-view camera's full parameters (position, rotation, FOV, exposure), jumping the scene camera to any key, distinct marker shapes per mode, constant-speed time distribution, and clean restore on Stop are Musts. | 2026-12-17 |
| Horizon and curve speed | Keep the horizon level during rotation interpolation by default (`keepHorizonLevel`), and keep speed even along curved segments via arc-length sampling. | 2026-12-17 |
| Numbers and scene capacity | Multiple paths per scene (one active for runtime), up to about 50 keys and 2 minutes per path, at 60 fps. | 2026-12-17 |
| End of path and Won't for now | Stop on the last key by default with a Loop toggle. Non-camera tracks, audio/event tracks, and graph/curve editors are Won't for now. | 2026-12-17 |
