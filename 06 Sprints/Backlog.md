# 🗃️ Backlog

A parking lot for ideas, observed problems and future work. **One bullet per item.**
It supplies candidates at `/sprint-plan`, not design decisions or implementation specs.

- **Each triaged entry is one bullet with `#prio/…`; `Trigger:` is optional.** Use a
  trigger only when a concrete event would make the work timely. An entry that grows
  a decision, a rationale or a `How:` has outgrown this file. Move that content to an
  ADR or a design note ([[Planning Workflow - Artifact Gate]]).
- **Prio means *want*; a trigger marks a reason to act now.** At sprint planning, turn
  every still-valid fired entry into a task after checking its evidence. **Every sprint takes at
  least one entry, ideally two or three**, by priority with Miguel (2026-11-27). An item does not
  need a fired trigger to be chosen, and a pulled entry that turns out invalid may be dropped
  mid-sprint, said out loud.
- **Two rituals keep it short.** `/weekly-review` (and `/sprint-plan` on a boundary weekend)
  deletes every *finished* entry without asking: fixed, its code gone, the event its own text
  names has happened, or decided, scheduled or on the ladder. `/sprint-prep` grooms the rest
  with Miguel: at most 15 old, untriggered or low-priority entries a sprint, each kept,
  re-prioritized or dropped. A kept entry carries `**Kept <date>.**`.
  This is not the board's `P1/P2/P3`. That scores value against one sprint's goal
  ([[Planning Workflow - Artifact Gate]] → *Priority + weight*). This scores whether a thing
  has value in the backlog.
- **Five levels, re-bucketed at `/sprint-prep`'s grooming:** `#prio/xhigh` › `#prio/high` ›
  `#prio/medium` › `#prio/low` › `#prio/xlow`. Filter with `tag:#prio/high` in search, or use
  the tag pane. A bucket that nobody ever re-scores downward is a broken bucket, so that pass
  is part of grooming rather than optional.
- **Decided means deleted.** The moment a decision lands in an ADR or a design note, the entry
  goes. No tombstone, and no trace. [[ADR Index]] is the record of what is settled.
- **Scheduled means deleted.** Pulling an entry into a sprint is a **move**, not a copy. The
  entry is cut as the card is written. There is no `✅ Scheduled` state and no "done" state.
- **On the ladder means deleted.** [[Roadmap]] owns *sequencing*, which is what a `Trigger:`
  was doing. An entry that is only a thing plus a trigger is superseded the moment a rung
  carries it. What survives here is what no rung names.

Entries are grouped by module ([[ADR-006 - v2 core architecture & module layout]] §1). Empty
groups are kept, because they show where future work will land.

---

## base

- #prio/low · **Get `<chrono>` out of `Log.hpp`**: `LogRecord`'s `system_clock::time_point`
  is the only reason it is there, and `<chrono>` costs ~1200 ms and 73k preprocessed lines per
  TU on MSVC (S4-T1's numbers, [[B3 - Build & Testing Notes]]). It is the engine's most widely
  included header. **Trigger:** a full-rebuild time that actually hurts, measured not guessed. **Kept 2026-11-24.**
- #prio/low · **Allocators**: a Pool primitive. **Trigger:** a first consumer. Events
  declined it ([[ADR-014 - Events (buffered streams) & StringId]] §7, contiguous streams, no
  node churn); next candidate: script instance storage (ADR-010 §2a's pool option → scripting
  ADR). **Kept 2026-11-24.**
- #prio/low · **The crash path needs a ring read that does not allocate**: since S10-T11,
  `ringSnapshot` appends `StoredLogRecord`s, so it allocates a string per record, and a crash
  handler cannot rely on the heap. [[Logger - Design]] still says the crash path flushes the
  ring. Found at S10-T11's close, Nov 5. **Trigger:** the platform crash handler is built.

- #prio/medium · **Code sweep leftovers: base**: Found by the code sweep on Dec 23, 2026
  ([[2026-12-23 14-09 Auto Run]]), and carried from Dec 8 ([[2026-12-08 14-07 Auto Run]]) and
  Nov 26 ([[2026-11-26 14-09 Auto Run]]). Every citation was re-checked at engine `804d4402`.
  The first two bullets came from the `core` sweep on Nov 4 ([[2026-11-04 14-12 Auto Run]]) and the
  `apps` sweep on Nov 10. Together the items would remove about 80 lines.
  - The boost hash-combine formula (`0x9e3779b9 + (seed << 6) + (seed >> 2)`) is written twice:
    `engine/core/include/TechEngine/core/scene/Entity.hpp:31` and
    `engine/core/src/scene/ArchetypeStorage.cpp:169`. A `hashCombine` in `base` would serve both.
    It is a new public symbol, and saves about 2 lines.
  - Added by the `apps` sweep on Nov 10 ([[2026-11-10 14-12 Auto Run]]). The console names a log level and formats a
    record's time by hand (`apps/editor/src/ui/panels/ConsolePanel.cpp:26`, `:69`, `:173`), as `base`
    does privately (`engine/base/src/diagnostics/Log.cpp:119`, `:398`). The `localTime` copy is the
    editor's entry "The console repeats `Log.cpp`'s `localTime`". About 25 lines.
  - `logChannelModule` (`engine/base/include/TechEngine/base/diagnostics/Log.hpp:117`),
    `isEnabled` (`Log.hpp:129`) and `assertKindName`
    (`engine/base/include/TechEngine/base/diagnostics/Assert.hpp:41`) are public, but nothing
    outside their own `.cpp` calls them, tests included. Each could be `static` there. Removing a
    used public symbol is your call. About 6 lines.
  - `RateCounter::sampleIndex` (`engine/base/include/TechEngine/base/time/RateCounter.hpp:16`) has
    no caller outside `RateCounterTests.cpp`, which checks it in all three cases. Its two users
    (`SimulationThread.cpp:163`, `RenderThread.cpp:200`) read only `rate()`. Removing it means
    rewriting those checks, so it is your call. About 5 lines.
  - Test-only: `FillerSink` (`engine/base/tests/diagnostics/LogErrorTests.cpp:20`) is the
    no-op sink that `CountingSink` (`engine/base/tests/diagnostics/LogTests.cpp:39`) already is,
    in the same test executable. Sharing it needs a new test header. About 5 lines.
  - Test-only, across modules: the same "poll until a condition holds or a deadline passes"
    loop is written out 22 times. `waitUntil` (`engine/base/tests/diagnostics/LogTests.cpp:82`)
    is the one general helper. The others are `engine/platform/tests/process/ProcessTests.cpp:22`,
    `engine/app/tests/CommandQueueTests.cpp:166`, `engine/app/tests/AppTests.cpp:533`,
    `engine/client/tests/ClientTests.cpp:72`, `:79` and `:147`,
    `engine/client/tests/render/RenderThreadTests.cpp:197`,
    `engine/client/tests/render/UploadChannelTests.cpp:119`,
    `apps/clientapp/tests/ClientAppTests.cpp:106`,
    `apps/editor/tests/edit/snapshot/EditorSnapshotSlotTests.cpp:126`,
    `apps/editor/tests/edit/assets/ImportSkyCommandTests.cpp:182`,
    `apps/editor/tests/edit/assets/ImportModelCommandTests.cpp:190`,
    `apps/editor/tests/edit/tasks/BackgroundTasksTests.cpp:116`,
    `apps/editor/tests/edit/EditorCommandsTests.cpp:152`,
    `apps/editor/tests/EditorAppTests.cpp:803`, `:1463`, `:1484` and `:1491`, and
    `apps/runtime/tests/RuntimeAppTests.cpp:1151`, `:1181` and `:1186`. One
    `waitUntil(predicate, timeout)` in `tests/support` could serve them. The loops differ in whether
    they sleep, yield or spin, and some do work on each pass, so picking one wait is a small
    decision. About 40 lines.

## platform

- #prio/low · **`FileAccess` cannot fail a write on purpose**, so no test reaches the import's
  write-failure and folder-creation paths in `ModelImporter.cpp`. They count against diff
  coverage on every card that touches them: S11-T17 (#224) re-indented five of them and passed
  the gate only through a sky test on an unmounted alias. A test hook that makes the next write
  or `createDirectory` fail would cover them. **Trigger:** the next card whose diff coverage
  fails on those lines.
- #prio/low · **`Platform.hpp` declares only `executablePath()`**: S11-T14 (#212) removed
  `platformVersion()`, so the header's name no longer says what it holds, and its `.cpp` is
  `engine/platform/src/ExecutablePath.cpp`. A rename to `ExecutablePath.hpp` touches five
  includers: `ExecutablePath.cpp`, its tests, both apps' `main.cpp` and `EditorApp.cpp`. Where the
  header lives is Miguel's call, and it decides the `CONVENTIONS.md` example in *etc*. Found by the
  lane on Nov 17 ([[2026-11-17 14-10 Auto Run]]). **Trigger:** the next card that adds a
  declaration to `platform`'s root, or a 🤖 Auto slot once the name is chosen.

- #prio/medium · **File watching**: v1's `IFileWatcher`, for editor hot-reload; its
  callback-subscription shape needs re-reading against
  [[ADR-014 - Events (buffered streams) & StringId]]. Miguel, Nov 27 (S11-T24): the editor
  should also learn of a file moved or removed outside it, as v1 did; until then *Refresh*
  re-lists. **Trigger:** hot-reload being wanted (M6+). **Kept 2026-11-24.**

- #prio/xlow · **`executablePath()` aborts on a Windows path longer than `MAX_PATH`**:
  `resolveExecutablePath` calls `GetModuleFileNameW` into a fixed `wchar_t[MAX_PATH]` and
  `TE_CHECK`s that the result fit (`engine/platform/src/ExecutablePath.cpp:16-19`). 260
  characters is not the Windows limit, so a deep install path is legal and kills the process.
  The alternative is retrying into a growing buffer until the call stops truncating. Taken
  deliberately at S5-T1 with the trade named: a fatal is honest, and nothing ships to a deep
  path today. **Loud, not silent**, so it is here rather than in [[Known Issues]].
  **Trigger:** the first install or CI checkout under a long path, or long-path support being
  turned on. **Kept 2026-11-24.**

- #prio/low · **`FileAccess::move` cannot cross a filesystem boundary**:
  `std::filesystem::rename` fails with `cross_device_link` when two mounts on one alias sit on
  different drives, and `move` surfaces that as the generic `IoError`
  (`engine/platform/src/files/FileAccess.cpp:262`). The alternative is falling back to
  copy-then-remove, which is not atomic and needs its own decision about a partial copy. Left
  undecided at S5-T3. No test covers it. **The comment this entry credited does not exist:**
  it was filed saying `move` carries "a comment saying so", and `cross_device`, `cross-device`
  and `filesystem boundary` return no hit anywhere under `engine/`, `apps/`, `sdk/` or
  `cmake/`. Either it was dropped in review under `CLAUDE.md` § *Code conventions*' default-to-no-comment
  rule or it was never written, so this entry is the only record of the decision.
  **Trigger:** the first project mounted from a different drive than the engine, which the
  editor's two-root bootstrap (S5-T5) makes reachable. **Kept 2026-11-24.**

- #prio/medium · **`FileAccess::remove` resolves a must-exist path through `resolveForCreate`**:
  `remove` takes the highest-priority mount for the alias and never probes
  (`engine/platform/src/files/FileAccess.cpp:190`), so a file held only by a lower-priority
  mount in an overlay comes back `NotFound` while `read` and `list` both find it. That is the
  same shape S5-T3's review corrected for `copy`, `move` and `rename`, whose sources moved to
  `resolveExisting`; `remove`'s argument must already exist for exactly the same reason and did
  not move with them. [[Project - Design]] § *The five mutating calls* names only those three in
  its sources rule, so the note decides `remove` neither way. **Both readings are defensible**,
  which is why this is a decision and not a one-line change: a delete that reaches through an
  overlay into a lower and possibly read-only mount may be precisely what should not happen.
  `copy` has an overlay case (`engine/platform/tests/files/FileAccessTests.cpp:526`) and
  `remove` has none. **Silent**, because `NotFound` is a legitimate answer and the caller cannot
  tell it from the resolver having taken the wrong mount. **Trigger:** the first overlay mount
  set with a delete over it, which S5-T5's editor bootstrap makes reachable, or the next edit to
  that section. **Kept 2026-11-24.**

- #prio/medium · **Code sweep leftovers: platform**: Found by the code sweep on Dec 24, 2026
  ([[2026-12-24 14-09 Auto Run]]), and carried from the Oct 9, Oct 30, Nov 12, Nov 27 and Dec 9
  sweeps. Together the items would remove about 85 lines.
  - The input event builders (`keyEvent`, `buttonEvent`, `focusEvent`, `motionEvent`) are copied in
    four test files: `engine/platform/tests/input/InputStateTests.cpp:17`,
    `engine/platform/tests/input/InputBufferTests.cpp:16`,
    `engine/core/tests/systems/InputDeliveryTests.cpp:262`, and two of them in
    `engine/app/tests/SimulationThreadTests.cpp:44`. Sharing them needs a new header in
    `tests/support`. About 40 lines.
  - `InputWindowFixture` takes a `WindowPlatform` that defaults to `Native`
    (`engine/platform/tests/window/WindowTests.cpp:146`), but all four cases pass `Null` since #286.
    The fixture can always use `Null`. About 1 line, and four shorter calls.
  - `InputState::apply` repeats its press and release logic for keys and buttons
    (`engine/platform/src/input/InputState.cpp:8`). A helper would be a template over the bitset
    size in a public header. About 8 lines.
  - `FileAccess::list` splits the virtual path before `resolveExisting` splits it again
    (`engine/platform/src/files/FileAccess.cpp:199`). About 2 lines.
  - Added by the `apps` sweep on Nov 10 ([[2026-11-10 14-12 Auto Run]]). The editor converts between text and
    `FileAccess`'s bytes by hand (`apps/editor/src/project/Project.cpp:84`, `:158`;
    `apps/editor/src/EditorApp.cpp:394`, `:408`;
    `apps/editor/src/edit/session/RememberedScenes.cpp:45`, `:107`;
    `apps/editor/src/assets/import/ShaderImporter.cpp:368`), and treats `AlreadyExists` after
    `createDirectory` and `NotFound` after `remove` as success (`Project.cpp:253`, `:265`, `:282`,
    `:408`; `EditorApp.cpp:437`; `apps/editor/src/edit/assets/DeleteAssetsCommand.cpp:88`). Text and idempotent calls in `FileAccess` would serve them.
    These are new public symbols. About 10 lines.
  - `InputState::capturedAt` is written by `apply` (`engine/platform/src/input/InputState.cpp:6`)
    and read nowhere, tests included. `InputEvent::capturedAt` is the one that is read. Deleting
    the field drops the age of the presentation copy, which a renderer may want. About 2 lines.
  - Added by the `apps` sweep on Dec 7 ([[2026-12-07 14-09 Auto Run]]). A virtual path is built
    from an alias and a relative path by hand, `alias + "://" + relative`, five times in
    `apps/editor/src/assets/import/ShaderImporter.cpp` (`:192`, `:323`, `:361`, `:441`, `:451`) and
    once in `engine/platform/src/files/FileAccess.cpp:222`. `VirtualPath.hpp` offers only
    `splitVirtualPath`; its inverse beside it would serve all six. A new public symbol. About 6 lines.
  - Cross-module: the start-racers-from-one-latch scaffold. #238 shares it inside
    `FileAccessTests.cpp` as `raceCalls` (`engine/platform/tests/files/FileAccessTests.cpp:83`); the
    same latch, thread list and join loop is written again in
    `apps/editor/tests/assets/import/ModelImporterTests.cpp:590` and
    `apps/editor/tests/assets/import/SkyImportTests.cpp:246`, which also fill a result array. A
    helper in `tests/support` is a new header. About 15 lines.

- #prio/low · **Restore a read-only FileAccess boundary**: `copy`, `move` and
  `rename` are `const` but write to disk. [[File Access - Design]] § *Open questions*
  records the options. **Trigger:** the SDK boundary or the next FileAccess API edit.
  **Fired Oct 11:** S8-T1 (#126) added `FileAccess::readRange`. The three calls are still
  `const`, and the note's *Open questions* still records the options. **Re-armed Oct 24:** not
  picked for Sprint 09, which edits no `FileAccess` signature; the trigger is now the SDK
  boundary (A1) or the next signature change. **Kept 2026-11-24.**

## core

- #prio/medium · **Finer control over a camera path's curve**: the path is centripetal Catmull-Rom
  with no per-key shape control, and authoring the showcase demos may need more. Two directions
  to investigate: Kochanek-Bartels (tension, continuity and bias per key, three Inspector fields,
  no handle UI, and all at 0 gives plain Catmull-Rom; how it combines with the *centripetal*
  form is the open question), or Bézier tangent handles (a scene-view handle gizmo, plus how
  handles interact with the arc-length table and `keepHorizonLevel`). The Cinematics brief lists
  manual tangent handles and a curve editor as **Won't, for now**, so `/triage` comes before any
  research card. **Speed through a key belongs here too:** S14-T5's ramps (#302) always start or end
  at a full stop, so a camera cannot slow to half speed at a key, and the speed jumps where a ramp
  meets a segment without one. Raised by Miguel after S14-T4's windowed check, Dec 20. **Trigger:**
  S14-D3's `/sprint-prep` (Tue Dec 29).

- #prio/low · **A camera path's line is coarser where the camera is fast**: the scene view draws a
  Smooth segment from points at even times (`CAMERA_PATH_CURVE_SUBDIVISIONS` in
  `engine/client/src/render/FrameExtraction.cpp`), so on a segment with speed ramps they bunch up at
  the slow end. The points still sit on the curve, and playback is not affected. Found in S14-T5's PR
  (#302), Dec 22. **Trigger:** a visibly angular path line.

- #prio/low · **A field of view of 0 from a scene file breaks the projection**: an edit is held to
  1-179, but scene load and gameplay code write `Camera::verticalFieldOfView` directly, and
  `Camera::getProjection` (`engine/core/src/components/Camera.cpp`) divides by its tangent.
  `getClipPlanes()` already corrects the planes at that point. Left out of S14-T8 (#305), Dec 23.
  **Trigger:** the next change to `Camera`'s projection, or the entry below, which would give the
  range named constants.

- #prio/low · **The `Camera` ranges are written twice**: FOV 1 to 179 and EV100 -10 to 20 live in
  `Camera`'s field labels and again as constants in
  `engine/core/src/cinematics/CameraPathEvaluator.cpp`, which clamps keys to them. `Camera` has no
  named constants for both to share, so a changed range must be changed in both. Found in
  S14-T1's PR (#284), Dec 18.

- #prio/medium · **A `size_t` count picks `Writer::write`'s 64-bit overload**: `size_t` is
  `std::uint64_t` on both toolchains, so `write(items.size())` writes 8 bytes where every
  format's count is a `u32` (`engine/core/include/TechEngine/core/serialization/Writer.hpp:44`,
  `:48`). Each writer casts by hand, and S12-T14's first import failed on a missed cast. Found
  in S12-T14, Dec 1.

- #prio/medium · **Classify the failures behind Scene's and `Transform`'s `bool` mutators**:
  `setParent`, `unparent`, `reorderChild`, `destroyEntity`, `fromLocalToWorld`,
  `fromWorldToLocal`, `setLocal`, `setWorld`, and since S9-T17 `addComponentRaw` and
  `removeComponentRaw`, are the known exception to
  [[ADR-023 - Public error handling]]. One `false` covers a dead entity, a cycle, a position out
  of range, a singular transform and corrupt sibling links. Each reason needs its lane (assert or
  `std::error_code`) before a `SceneError` can exist. **Trigger:** the first caller that has to
  tell two of those reasons apart, likely the editor's hierarchy panel.

- #prio/high · **Design the resource lifecycle and its dependency contracts**: `ResourceState`
  holds one state per entry, and three other dimensions live beside it with no contract: whether
  the dependencies an entry needs are ready (R09), whether render's copy matches the payload and
  survives a failed replacement (R10, built by S14-T10, #306, with [[Known Issues]] D18 left), and which slot a dependency fills,
  which loaders and render each work out from field order (R12). Ownership, the acquire counts and
  the deferred release, is the fourth. Miguel, Dec 16: keep them as separate dimensions, never one
  enum, and plan it properly, because it crosses serialization, loading and rendering and may
  amend ADR-024. Its entries here: *A placement or an asset assignment does not notice a
  dependency that Failed*, *Loaders and render agree on dependency order only by repeating it*, and R10's clause,
  which moved with *Design the asset edit path* into S14-D1
  ([[2026-12 Sprint 14 - Camera Paths and E2 Gates]])
  ([[2026-12-16 TechEngine Code and Architecture Review#Miguel's triage (Dec 16)|the review's triage]]).
  Left here by S13-T16, which makes a typed request refuse an asset of another type (R05): a hit
  on an entry whose type is not known yet, because only a dependency requested it, so the first
  `resolve` still stops on `TE_CHECK`; and export, which checks that a settings asset exists and
  ships but not its type (`apps/editor/src/project/Project.cpp:322-339`).

- #prio/high · **A placement or an asset assignment does not notice a dependency that Failed**:
  a dependency that fails after its holder slips through. `publishCompletion` marks a mesh Ready
  before its materials load (`engine/core/src/resources/ResourceCache.cpp:290`), and a material
  that fails later leaves the mesh Ready. The editor's placement and asset assignment check only
  their direct target after their phase (`apps/editor/src/edit/scene/PlaceModelCommand.cpp:137-145`,
  `InspectorCommands.cpp:201-212`), and a refused attempt keeps the dependencies it added to the
  scene's entry, so a retry meets the same Failed entry. The scene load checks only its direct
  references too (S14-T18, #291), so a second scene sharing such a mesh loads, where a first load
  fails on the material's error
  ([[2026-12-16 TechEngine Code and Architecture Review#R09 Payload readiness versus dependency readiness|Review R09]],
  Dec 16). **Trigger:** the first placed model or assigned asset whose own dependency fails to load, or
  the next change to either command.

- #prio/low · **Remove call-site access and ordering from `Schedule::add`**: S7-T3 moves
  declarations into `ISystem::init`, but `add<T>(DeclareAccess<…>)` and the returned
  registration's `setPriority`, `setSlot`, `before` and `after` still work. They run after
  `init`, so they silently merge with or override a system's own declaration. The schedule
  and graph tests use them heavily. S7-T4 added `onEvent<Event>` to the same handle, and a
  `ScheduleTests` case now pins a handle declaration after the `init` handlers. The
  constructor-injection entry below depends on removing this parameter. **Trigger:** a bug
  where a call-site declaration hides a system's own, or the next rewrite of those tests. **Kept 2026-11-24.**

- #prio/medium · **Systems cannot receive services through their constructor**:
  `Schedule::add` requires `std::default_initializable<T>` and builds the instance with
  `std::make_unique<T>()` (`engine/core/include/TechEngine/core/systems/Schedule.hpp:55`,
  `:74`), and `ISystem::init` receives only the registration. ADR-006 §4 and ADR-022
  *Decision* both name constructor injection as the way services reach systems, so the only
  path left is `SimulationContext::engine` during `tick`, which hands every system the whole
  context. A system that needs a service at startup, such as a physics system creating its
  Jolt world with the `JobSystem`, has to defer that setup to its first Tick. Letting `add<T>`
  forward constructor arguments collides with the call-site `DeclareAccess` parameter, so this
  depends on the entry above. Found at the ownership review, Sep 27. **Trigger:** the first
  system that needs a service, S1's physics system at the latest. **Kept 2026-11-24.**

- #prio/low · **Rename `EngineContext` to `EngineServices`**: the struct holds only
  process-lifetime services (`FileAccess`, `JobSystem`, `Clock`), but its name makes it look
  like the same kind of thing as the per-Tick `SimulationContext`. The new name would make the
  split between engine services and per-Tick values visible in the code. ADR-006 §4 and several
  later ADRs use the current name, so the rename needs a naming amendment in ADR-006's header,
  like its Jul 24 vocabulary amendment. Proposed by Miguel at the ownership review, Sep 27.
  **Trigger:** before an SDK surface exposes the name to project code, because a rename after
  that breaks projects. **Kept 2026-11-24.**

- #prio/low · **Declare the event types a system publishes**: ADR-014 §4 makes event
  access a declared `SystemAccess` category, and only the reader side was amended to
  handlers. `Scene::publish` accepts any registered type from any system, and no card owns
  the publish declaration. The shape is a publish declaration on S7-T4's entry-scoped
  surface, checked in `Scene::publish` the way `validateWrite` checks components. Found at
  S7-T6's review, Sep 27. **Trigger:** P1's parallel executor, where an undeclared publisher
  becomes a race. Its first trigger (S7-T4's surface, #99) fired on Sep 27, and Sprint 08's
  planning re-triggered it on Oct 11 because no M6 card needs it. **Kept 2026-11-24.**

- #prio/low · **Should `SerialExecutor` borrow the graph instead of copying it?**: its
  constructor copies each `TaskGraphNode`'s access mask and system pointer into its own node,
  then drops the graph (`engine/core/src/systems/SerialExecutor.cpp:29`). Only per-node runtime
  state, such as the command buffer, has to live in the executor; the parallel executor needs
  that split, but not the copy. Borrowing a `const TaskGraph*`, as it already borrows systems
  from the schedule, would remove the duplicate `ScheduleAccess` and handler copies. Analyse
  the options, including the executor-before-graph lifetime in `App` and the tests, and
  implement the better one if borrowing wins. Found at S7-T4, Sep 27. **Trigger:** the parallel
  executor at P1. S7-T7's dispatch (#100) fired the first trigger on Sep 27; Sprint 08's
  planning re-triggered it on Oct 11 because no M6 card needs it. **Kept 2026-11-24.**

- #prio/low · **Events published in a failed Tick stay staged**: a failed phase discards its
  structural commands but not its publications, so a retried Tick would make them visible
  alongside the retry's own. Today a failed phase ends the simulation, so nothing retries.
  S7-T7's failure test publishes nothing in the failing Tick, so no test pins either answer.
  Found at S7-T7, Sep 27. **Trigger:** the first path that re-executes a Tick after a failure. **Kept 2026-12-08.**


- #prio/low · **Component registration still takes its tag as an argument**: since S7-T8,
  `registerEvent<T>()` reads `T::tag`, while `registerComponent<T>(T::tag)` still passes a tag
  that every component already carries as `T::tag`, so the two registries differ. Aligning
  components would also let a component concept reject a type with no tag. Found at S7-T8,
  Sep 27. **Trigger:** the next change to `ComponentRegistry`'s registration call.
  **Fired Oct 11:** S8-T3 (#127) changed `registerComponent`'s body to fill the serialization
  adapters, and it still takes the tag as an argument
  (`engine/core/include/TechEngine/core/scene/ComponentRegistry.hpp:51` at `e59d77c`). **Re-armed Oct 24:**
  not picked for Sprint 09; the trigger is now the next change to `registerComponent`'s
  signature. **Kept 2026-12-08.** **Fired Dec 17:** S13-T14 (#282) added a flag overload,
  `registerComponent<T, &T::flag>(tag)`, and both overloads still take the tag
  (`engine/core/include/TechEngine/core/scene/ComponentRegistry.hpp:58`, `:80`).

- #prio/low · **Intra-system chunking for heavy systems**: parallelize a system's entity
  iteration without changing whole-system graph semantics. **Trigger:** profiling after the
  parallel executor shows one system node dominates a tick. **Kept 2026-12-08.**

- #prio/medium · **Code sweep leftovers: core**: Found by the code sweep on Dec 25, 2026
  ([[2026-12-25 14-09 Auto Run]]), and carried from Dec 10 ([[2026-12-10 14-09 Auto Run]]), Dec 2 ([[2026-12-02 14-09 Auto Run]]),
  Nov 19 ([[2026-11-19 14-10 Auto Run]]),
  Nov 4 ([[2026-11-04 14-12 Auto Run]]) and Oct 20 ([[2026-10-20 15-09 Auto Run]]).
  The `engine/app` sweep on Nov 6 added the built-in registration line ([[2026-11-06 14-07 Auto Run]]).
  #149, #184, #216, #249, #261 and #311 fixed what needed no decision (#216 also took the asset prologue and the
  shared test source, by Miguel's call on Nov 19); these need a decision, a new header or a new
  public symbol, or cost about as much as they save. Most line numbers were
  refreshed on Dec 25, against the branch of #311.
  - `ArchetypeStorage`'s typed `addComponent<T>` and `removeComponent<T>`
    (`engine/core/src/scene/ArchetypeStorage.hpp:54-67`) exist only for tests. Since #311 they only
    forward to the type-erased path, and `ComponentStorage<T>::set` (`ComponentStorage.hpp:101`) has
    only a test caller (`ArchetypeStorageTests.cpp:177`). About 15 lines, but the scene tests call
    the typed pair about 85 times.
  - `ArchetypeStorage::addEdge` and `removeEdge` (`engine/core/src/scene/ArchetypeStorage.cpp:208-230`)
    differ only in the transition map and the signature edit. About 8 lines.
  - `Transform::toMatrix` (`engine/core/src/components/Transform.cpp:69`) is private, so four places
    build a world matrix from a position and a rotation by hand: `engine/client/src/render/FrameExtraction.cpp:69`
    and `:163`, `apps/editor/src/edit/camera/FlyCamera.cpp:91` and
    `apps/editor/tests/edit/scene/GizmoEditCommandTests.cpp:43`. Making it public is a new public
    symbol; it saves about 4 lines. #311 removed the copy in `Scene.cpp`.
  - Since #261, `Scene::fromWorldToLocal(Entity, const TransformValues&, …)` (`Scene.hpp:178`) has
    only a test caller (`TransformTests.cpp:694`). Deleting it means moving that case to the `Mat4`
    overload. About 4 lines. Found Dec 10.
  - `ArchetypeStorage::eachEntity` (`ArchetypeStorage.hpp:100-113`) hand-writes what
    `Query`'s `IterationGuard` (`Query.hpp:69`) does. Sharing it puts a new `internal::` symbol
    in a public header. About 6 lines.
  - `EntitySlots::clear()` (`engine/core/src/scene/EntitySlots.cpp:63`) repeats `destroy`'s
    retire-or-bump step, but handles the free list differently. About 4 lines.
  - Three identical global-state guards: `SceneEventStateGuard` (`engine/core/tests/scene/SceneEventTests.cpp:63`),
    `InputDeliveryStateGuard` (`engine/core/tests/systems/InputDeliveryTests.cpp:50`) and
    `ExecutorStateGuard` (`engine/core/tests/systems/SerialExecutorTests.cpp:43`). One template
    guard needs a new test header, about 30 lines. Moving the state and guard into
    `InputDeliveryFixture` saves about 38 more across its 19 cases.
  - `HierarchyTests` and `TransformTests` repeat the registry, built-in registration and
    `Scene` setup about 33 times. A `SceneFixture` beside `registerBuiltInSceneComponents` in
    `tests/scene/SceneTestRegistry.hpp` saves about 60 lines.
  - Registering the three built-in components (`Hierarchy`, `Transform`, `Name`) is written by
    hand outside `core`: `engine/app/src/App.cpp:124-132` (only when missing),
    `engine/app/tests/SimulationThreadTests.cpp:96`, `engine/client/tests/render/FrameExtractionTests.cpp:63`,
    `apps/editor/tests/edit/session/EditTestScene.hpp:102`, `EditSessionTests.cpp:111` and `:194`,
    `apps/editor/tests/edit/assets/CreateSceneCommandTests.cpp:45`,
    `apps/editor/tests/project/ProjectTests.cpp:109`, `apps/editor/tests/EditorAppTests.cpp:316` and
    `:1188`, and `apps/runtime/tests/RuntimeAppTests.cpp:450` and `:1057`. `core`'s own tests already share
    `registerBuiltInSceneComponents` (`engine/core/tests/scene/SceneTestRegistry.hpp:31`). A
    public `core` function would serve all of them; it is a new public symbol, and saves about 25 lines.
  - The pack tests copy one scratch fixture (`engine/core/tests/resources/PackTests.cpp:68`,
    `engine/core/tests/assets/PackSourceTests.cpp:58`), `viewOf` and `bytesOf`, and `patch<T>`
    (`PackTests.cpp:123`, `BootRecordTests.cpp:105`). One test header, about 30 lines.
  - **Possible hang:** `ResourceCache::runLoadingPhase` loops while any pending entry is still
    `loading` (`engine/core/src/resources/ResourceCache.cpp:397-423`). If `JobSystem::submit`
    refuses a batch after shutdown (`engine/core/src/jobs/JobSystem.cpp:66`), `submitLoads` has
    already marked its entries `loading` (`ResourceCache.cpp:211`) and keeps no batch, so the loop
    never ends. Looping until `m_pendingLoads` is empty removes about 8 lines, but leaves those
    entries Pending, which is a decision. Found by reading, not by a test.
  - `SceneCommandBuffer::Payload` (`engine/core/include/TechEngine/core/scene/SceneCommandBuffer.hpp:37`)
    hand-rolls the aligned, type-erased value that `IComponentStorage` already provides, as
    `Scene::addComponentRaw` uses it. About 70 lines, at the cost of a vector per command.
  - `ReferenceVisitor`'s two pure virtuals (`engine/core/include/TechEngine/core/serialization/ReferenceVisitor.hpp:20`)
    force an empty override in each of the four `SceneAsset*` visitors. Empty default bodies
    remove about 16 lines and change a public interface.
  - The built-in exclusion `!same_as<…Hierarchy>` and friends is spelled out in `Scene.hpp:89`,
    `:102`, `:108`, `:118`, `Query.hpp:58`, `Schedule.hpp:57` and `ScheduleRegistration.hpp:48`. A
    `UserComponent` concept is a new public symbol; it saves about 4 lines and keeps the
    spellings in sync.
  - `SerialExecutor` rebuilds every input notification for each node, in three loops
    (`engine/core/src/systems/SerialExecutor.cpp:129-147`). One per-Tick list and one loop, about 8 lines.
  - **Outward, found by the `engine/client` sweep on Dec 11** ([[2026-12-11 14-09 Auto Run]]), and
    wider on Dec 25: twelve places test `scene.isRegistered(componentTypeId<T>())` before querying or
    looking up `T`, up from seven, because the lookups go through `ComponentRegistry::getDenseId`,
    which `TE_CHECK`s registration (`engine/core/src/scene/ComponentRegistry.cpp:29`). They are
    `engine/client/src/render/FrameExtraction.cpp:27`, `:46`, `:81`, `:102` and `:147`,
    `engine/core/include/TechEngine/core/scene/ComponentFlag.hpp:17`, `:48` and `:65`,
    `engine/core/src/cinematics/CameraPathEvaluator.cpp:24` and `:30`,
    `apps/editor/src/edit/scene/MaterialSlotRebuild.cpp:67` and
    `apps/editor/src/edit/session/EditSession.cpp:344`. A query or lookup of an unregistered type that
    simply finds nothing would remove the guards; it changes `Scene`'s contract, so it is a decision.
    `CameraPathCommands.cpp` has four more, but those log a warning and would stay. About 18 lines.
  - `Scene::validateRead` and `validateWrite` differ only in `reads`/`writes` and the message
    (`engine/core/src/scene/Scene.cpp:640-654`). Merging them needs a flag argument at five call
    sites, about 6 lines.
  - `Writer::write(std::string_view)` (`Writer.cpp:59`) repeats `writeSpan<char>`, and
    `Reader::read(std::string&)` (`Reader.cpp:91`) repeats `readSpan`. About 14 lines; the
    `TE_ENSURE` text changes.
  - `PackWriter::add` scans for duplicates and `write` copies and sorts (`PackWriter.cpp:17`, `:32`).
    Inserting at `lower_bound` removes both, about 9 lines.
  - `ResourceCache::freeEntry` repeats the null and `acquires` check its only caller just made
    (`ResourceCache.cpp:476`). About 4 lines.
  - `Schedule::getEntryByType` returns its map by value (`Schedule.hpp:66`), and
    `checkedEntry` bounds-checks twice (`Schedule.cpp:79-80`); a test that captures the failed
    `TE_CHECK` would reach the unchecked index if `.at` went. About 2 lines.
  - Test setup: each cache harness (`MeshTests`, `MaterialTests`, `TextureTests`, `SceneAssetTests`)
    still builds its own `JobSystem`, cache and loader registration around the shared
    `MemoryAssetSource` that #216 added, and `ResourceCacheTests.cpp:213`'s `CacheSource` stays its
    own. `BootRecordTests.cpp:111`'s `requireSameRecord` is repeated by hand in `PackTests.cpp:312`
    (a defaulted `operator==` on the boot record types, about 28 lines).
  - Appending a child as the last one is written as
    `setParent(child, parent, scene.getChildren(parent).size())`, which builds the child vector
    only to count it: `apps/editor/src/edit/scene/PlaceModelCommand.cpp:164` and
    `CameraPathCommands.cpp:50`, `apps/editor/tests/edit/session/EditTestScene.hpp:127`,
    and `apps/editor/tests/edit/scene/CameraPathCommandsTests.cpp:113`. Since S14-T9 (#294) `Scene::getChildCount`
    exists, so each call becomes `scene.getChildCount(parent)` with no new symbol: a mechanical fix for
    the `apps` sweep. One allocation per call. #311 fixed the copies in `core`'s tests, and #312 the one
    in `client`'s.
  - Test setup inside one file: `ArchetypeTests`, `ArchetypeStorageTests` and `QueryTests` repeat
    the registry and `ArchetypeStorage` setup in about 27 cases (a fixture per file, 60-80 lines;
    the local components differ per case). `DedicatedThreadTests` repeats its gated entry lambda six
    times (about 12 lines) and `EventStreamManagerTests` its two-type registry four times (about 9).
  - Reading the boot record is four steps by hand over `PackReader` (`engine/core/include/TechEngine/core/resources/PackReader.hpp:37`):
    open, `bootRecord`, `read`, then `BootRecord::read`. Copies: `apps/runtime/src/RuntimeApp.cpp:77-95`
    and `apps/editor/tests/project/ProjectTests.cpp:229` (also filed under *apps*). A
    `PackReader::readBootRecord(BootRecord&)` is a new public symbol, and the runtime keeps a log
    line per step. About 10 lines. Found by the `apps/` sweep on Nov 25.
  - Two cases search the log by hand for one message holding both the id and "no file holds"
    (`engine/core/tests/material/MaterialTests.cpp:482`, `engine/core/tests/scene/SceneAssetTests.cpp:1161`).
    `LogCaptureGuard::contains` of the contiguous text would be stricter than the test, which is a
    choice. About 6 lines.
  - The asset tests build their BadVersion and BadMagic bytes by hand, a header and an id per
    `SECTION`, in five files: `ShaderTests.cpp:222-256`, `MaterialTests.cpp`, `TextureTests.cpp`, `MeshTests.cpp` and `ModelTests.cpp`. One
    `headerOnly(BlobKind, ResourceId)` in a shared test header is a new test symbol; a `static` per
    file would make five copies of it. About 35 lines. Found Dec 2; #311 did `RendererSettingsTests`.
  - Added by the `apps` sweep on Dec 7 ([[2026-12-07 14-09 Auto Run]]). Finding a system's settings
    id by name in a `SystemSettingsEntry` list is written by hand twice: `Project::getSystemSettings`
    (`apps/editor/src/project/Project.cpp:309`) and the runtime's startup load
    (`apps/runtime/src/RuntimeApp.cpp:106`, over `BootRecord::systemSettings`). A lookup on
    `BootRecord` or beside `SystemSettingsEntry` is a new public symbol. About 6 lines.
  - `BoolFieldFinder` (`engine/core/src/scene/BoolFieldFinder.cpp:20-85`) overrides all 17
    `FieldVisitor` calls, and 16 of them only do `m_index++`. If `FieldVisitor`'s calls had a default
    body that forwards to one `visitOther(name, labels)`, the finder would need two overrides. That
    changes a public interface, which today makes a visitor that forgets a type fail to compile.
    About 90 lines. Found Dec 25.
  - The asset and component visits carry an enum as a byte by hand, three lines per field, eight times:
    `CameraPathKey.hpp:32`, `RendererSettings.hpp:56` and `:59`, `Material.hpp:89` and `:92`, and
    `Texture.hpp:60`, `:63` and `:66`. One `enumField(archive, name, value, fallback, labels)` beside
    `Visit.hpp` would hold the cast, the range check and the default. It is a new public symbol.
    About 16 lines. Found Dec 25.
  - `RendererSettings::read` (`engine/core/src/renderer/RendererSettings.cpp:36`) keeps a local for each
    of its nine shaders and assigns them one by one at the end. Reading into a `RendererSettings` and
    moving it into `*this`, as `Material::read` does, removes about 18 lines. It is not a duplicate or
    dead code, so the sweep left it. Miguel asked on Dec 10 to keep this file's shader checks explicit.
    Found Dec 25.
  - `ScheduleAccess::touches` (`engine/core/src/systems/ScheduleAccess.cpp:30`) returns the same as
    `reads`, which already includes writes, and only `ScheduleTests` calls it. About 5 lines. Found Dec 25.

## client

- #prio/high · **Design TAA**: the anti-aliasing setting's fifth value, after MSAA (S14-D2, Dec 19).
  Where its motion vectors come from was decided on Dec 22 ([[Renderer - Design]] § *TAA: where
  motion comes from*), from search excerpts this card must read in full.
  [[Renderer - Design]] § *Open questions*, *TAA's mechanism*, lists what the design must settle,
  against the baseline in § *Anti-aliasing: the baseline*. It cuts TAA's build cards. Its references
  are [[Paper#High Quality Temporal Supersampling]] and, once it is read,
  [[Paper#A Survey of Temporal Antialiasing Techniques]]. One of its test cases is the thin bright
  line on Sponza's flower pot rims under a low light, which S14-T23 (#300) left: in an offline
  script, averaging 16 jittered frames made it much steadier, but about two thirds of its pixels
  still stood out.
  **Trigger:** Sprint 15's cut (`S14-D3`), as its first Design card.
- #prio/medium · **The GL device reports a failed creation**: the fix for [[Known Issues]] D18 is
  decided and written there, about one 🟡 Light to 🟠 Moderate card. **Trigger:** Sprint 15's cut
  (`S14-D3`).
- #prio/medium · **The depth pre-pass is decided but has no card**: ADR-028 §5 puts it in E2's frame
  and the frame draws without one, while the [[Roadmap]] lists it in R2, for E3. E2b may want it
  first: it rejects hidden pixels before the lighting of hundreds of lights runs, and it can show
  which clusters are occupied ([[Renderer - Design]] § *Open questions*). E3's ambient occlusion
  needs depth before the lighting too. It costs a second pass over the geometry's vertices, so
  compare the *View* GPU zone with and without it. TAA does not need it. Found Dec 22.
  **Trigger:** E2b's cluster design, which also decides whether the Roadmap's row moves.
- #prio/medium · **Sprint 13's lighting has no before-and-after captures**: Sprint 13's first
  *Definition of Done* line asked for captures of Sponza and MetalRoughSpheres, and S13-T3, S13-T4
  and S13-T5 each owed one. None was taken; the scenes were only seen lit in the editor. Of the
  Khronos scenes S13-T3 named, only MetalRoughSpheres is in `projects/dev`. S14-T15 (#298, Dec 21)
  owes captures too: Sponza at Off and at 4× (the columns against the sky, the chains, the plants),
  with the *View* and *Final* GPU times at both. The *Renderer* panel's preview switches the scene
  view between them (S14-T16). Look there for overlapping leaves that turn
  see-through, and for bright dots on triangle edges, which could come from vertex outputs that are
  not `centroid` (not the flower pots' rims, which keep theirs with MSAA off). S14-T23 (#300, Dec 22)
  owes the ivy and the stone pedestal from one camera, under a local light and under the sky, before
  and after, the *Roughness* view on a distant bumpy surface, and the *View* GPU time before and
  after. Its "before" needs a build and the Sponza import of `e40dd79c`. **Trigger:** E2's internal
  demo.
- #prio/low · **The editor's window is multisampled for nothing**: with views declared, the window's
  own target is only cleared and then covered by ImGui, but `ViewTargets::updateWindowTarget` builds
  it at the setting's count, about 100 MB at 1080p and 4×, and the final pass resolves it every
  frame. The runtime draws its scene there and does need it. Found at S14-T15's review (Dec 21).
  S14-T16 (#299) left it out, because the fix is in `RenderThread`, which sizes the window's target
  before it reads whether views are declared. **Trigger:** GPU memory or the *Final* zone showing up
  in the editor, or the next card that changes `RenderThread`'s frame.
- #prio/low · **The prefilter's compression threshold is in the image's own units**: `compressHdr`
  (`engine/assets/client/shaders/sky/SkyPrefilter.frag.glsl`) squeezes luminance above 1024 in the
  image's values, before the `SkyLight`'s intensity. A sky image stored in physical cd/m² has a
  daylight sky in the thousands, so all of it would be compressed, not only its sun. Found at
  S13-T17's review (Dec 17). **Trigger:** the first sky image in physical units, or E3's moving sun.
- #prio/low · **No view mode shows the sky's terms**: Lit adds the sky's specular and diffuse
  together, and nothing shows the cube's reflection, the SH irradiance, or a cube mip drawn as the
  background. The sun's sample pattern took Nsight to find (S13-T17, Dec 17). **Trigger:** the next
  sky artifact, or E2's final image card.

- #prio/low · **The pipeline has no depth bias**: `PipelineDescription` cannot offset depth, so
  the editor grid moves itself toward the camera by writing `gl_FragDepth` (`Grid.frag.glsl`),
  which turns off early depth rejection for its pixels. A slope-scaled bias on the pipeline,
  as `glPolygonOffset` gives, would replace it. Found at S12-T6 (#252, Dec 3). **Trigger:** the
  first shadow pass (E3), which needs a bias anyway, or the grid flickering against a floor.
- #prio/low · **No test can make the render thread fail**: `Client` has no way to fail on
  purpose, so `ClientApp`'s failure handling has no test. That covers the stop it requests from
  the render thread, the stop in `mainThreadUpdate()` when `failed()` is set, and the throw in
  `shutdown()` (`apps/clientapp/src/ClientApp.cpp:16-18`, `:52-54`, `:67-69`, S8-T19, #151).
  They were untested before the move too. **Trigger:** the next change to how `Client` reports
  a render failure, or to `ClientApp`'s handling of it.
- #prio/low · **No test reads back what `GeometryBuffers::place` writes**: S11-T7's tests are
  headless, so none checks the three `updateBuffer` writes, their offsets or the interleaved
  record on the GPU (#217). A `[gpu]` case would need `runOnContext`, which is `static` in
  `engine/client/tests/render/device/RenderDeviceTests.cpp`, so it first moves to
  `tests/support`, and the device has no `readBuffer` yet. S11-T9's frame is the first proof
  until then. **Trigger:** a wrong-looking mesh in S11-T9's frame, or the next card that needs a
  GL context in a client test. **Fired Dec 16:** S13-T13 (#278) added `[gpu]` cube cases to
  `engine/client/tests/render/device/RenderDeviceTests.cpp:1242` and `:1334`, and S13-T1 (#267)
  added GL cases too; `runOnContext` is now copied `static` into five client test files
  (listed in *Code sweep leftovers: client* below), and the device still has no
  `readBuffer`. Declined at Sprint 13's fit (Dec 11) for the second sprint.
- #prio/medium · **Blended draws are not sorted**: S11-T9 draws the three blended buckets last,
  in the order of its grouping key ([[Renderer - Design]] § *Decided*, *How blended materials
  draw*). Overlapping transparent surfaces blend in the wrong order, and a re-import that moves a
  mesh's range can change that order. A correct back-to-front order alternates the three blended
  pipelines, so the sort also has to settle how it meets the bucket split; choosing that is a
  Design card. **Trigger:** the first scene with overlapping blended surfaces, or the lit pass
  card. **Fired Dec 12:** the lit pass card, S13-T4 (#270), merged; S12-D6 had declined the sort
  for it, so the draw order is unchanged.
- #prio/low · **Loaders and render agree on dependency order only by repeating it**: a material,
  a mesh and the renderer settings list their dependencies in field order and skip the empty
  ones (`engine/core/src/material/Material.cpp:110`, `mesh/Mesh.cpp:175`,
  `renderer/RendererSettings.cpp:103`). `GpuCopies` works out which slot is which by walking the
  same fields in the same order (`engine/client/src/render/GpuCopies.cpp:311`, `:362`, `:381`).
  Reordering one side alone would swap bindings with the count unchanged, and nothing would
  fail. No swap exists today. A caller of `ResourceCache::replace` passes the same order too, and
  since S14-T12 (#308) the editor takes it from the asset's own `collectDependencies`, which the
  loader also uses, so the order still has two copies. Found by
  [[2026-12-16 TechEngine Code and Architecture Review#R12 Dependency order duplicated across CPU and GPU|Review R12]]
  (Dec 16). **Trigger:** the next change to a loader's dependency list, or a new uploaded type
  with optional dependencies.
- #prio/medium · **Code sweep leftovers: client**: Found by the code sweep on Dec 28, 2026
  ([[2026-12-28 14-09 Auto Run]]), and carried from Dec 11 ([[2026-12-11 14-09 Auto Run]]) and Dec 3
  ([[2026-12-03 14-09 Auto Run]]). The sweeps' PRs (#250, #264, #312) fixed most of what needed no decision.
  What is left needs a new test header or a change to the device's surface, or reshapes code that works.
  Together the items would remove about 200 lines. Line numbers are against the branch of #312.
  - Three test files stamp a packet's tick, time, fixed step and timeline by hand:
    `stamp` (`engine/client/tests/render/FramePacketPoolTests.cpp:25`) and two `packetAt`
    (`PacketMailboxTests.cpp:23`, `PacketHistoryTests.cpp:36`). One test header, about 12 lines.
  - `runOnContext` is copied in five test files: `engine/client/tests/render/device/RenderDeviceTests.cpp:106`,
    `FrameRendererTests.cpp:154`, `GpuCopiesTests.cpp:99`, `MaterialBufferTests.cpp:30` and
    `ViewTargetsTests.cpp:69`. Since #312 the first one also opens the window and requires that GL loaded,
    which is the shape to share. `uploadOf` is copied in `GpuCopiesTests.cpp:86` and
    `FrameRendererTests.cpp:208`, and `requestOf` in `FrameRendererTests.cpp:326` and
    `ViewTargetsTests.cpp:85`. The *No test reads back what `GeometryBuffers::place` writes*
    entry above already moves `runOnContext` to `tests/support`. About 80 lines.
  - The case at `GpuCopiesTests.cpp:157` opens its window and its device by hand, which `runWithCopies`
    (`:762`) does for ten others; the helper has to move above it first. `runWithTargets`
    (`ViewTargetsTests.cpp:95`) returns whether GL loaded, so nine cases check it themselves. A test-only
    fix with no decision in it, which the Dec 28 sweep left out. About 25 lines.
  - Nine places repeat "destroy if valid, then reset the handle": `FrameRenderer::shutdown` and
    `destroyPrograms` (`engine/client/src/render/FrameRenderer.cpp:369`, `:436`),
    `PassProgram::destroy` (`PassProgram.cpp:34`), `FrameStreamBuffer::destroy` (`FrameStreamBuffer.cpp:33`),
    `GeometryBuffers::destroyBlockBuffers` (`GeometryBuffers.cpp:164`), `GpuCopies::destroyTexture`
    (`GpuCopies.cpp:161`), `MaterialBuffer::shutdown` (`MaterialBuffer.cpp:72`), `SkyLighting::shutdown`
    (`SkyLighting.cpp:83`) and `ViewTargets::destroyTarget` (`ViewTargets.cpp:201`). A device call that
    takes the handle by reference and resets it would serve all of them; it changes the device's
    surface. About 35 lines.
  - `DrawBucket` is an alpha mode, a double-sided flag and a mirrored flag written out as twelve names.
    `DrawList::selectBucket` (`engine/client/src/render/DrawList.cpp:66`) builds the name with two
    switches, and `FrameRenderer::describePipeline` (`FrameRenderer.cpp:626-631`) takes it apart again with
    four long `||` chains. Keeping the three values, and computing the index from them, needs neither.
    The enumerator order is the draw order, so the index has to keep it. About 25 lines. Found Dec 28.
  - The renderer settings' nine shader slots are written out one by one in `GpuCopy`
    (`engine/client/src/render/GpuCopies.hpp:61`), in `uploadRendererSettings` and in its comparison with
    the stored copy (`GpuCopies.cpp:322`, `:332`). A small struct of slots with a defaulted `operator==`
    replaces the comparison, and a new shader could no longer be left out of it. About 5 lines. Found Dec 28.

## app

- #prio/medium · **Expose project system contribution and pre-session selection**:
  complete [[ADR-022 - Project system composition and self-description]]'s public
  catalog boundary beyond App's built-in schedule selection. **Trigger:** the first
  project-supplied system or project-code loading card.

- #prio/medium · **No object owns one simulation session**: `App` builds the simulation once
  per lifetime. `finalizeSimulation` returns early after its first run
  (`engine/app/src/App.cpp:99`), `Schedule::freeze` has no inverse, the registries stay
  frozen, and `Scene` rejects a second stream build (`engine/core/src/scene/Scene.cpp:496`).
  ADR-022 *Decision* requires stopping a session, destroying its executor and graph, selecting
  again and rebuilding, but no object has that lifetime: `Scene` and `Schedule` live as long
  as `App`, while the graph and executor are `unique_ptr`s built once. The `Scene` without
  streams until `finalizeSimulation` and the `m_simulationFinalized` flag are symptoms of the
  same gap. What survives between editor sessions (Scene contents, event streams, system
  state) is load-bearing and likely needs an ADR. Found at the ownership review, Sep 27.
  **Trigger:** the project-contribution entry above, or the first editor Play and Stop.

## net

- #prio/medium · **Assign NetIds at the Tick barrier**: connect server-authoritative NetId
  allocation to newly spawned replicated entities. **Trigger:** the first networking or N2
  replication card; move this requirement into that card when scheduled.

- #prio/low · **Debug assert on raw entity indices arriving over the wire**: catches a user
  component holding a slotmap index instead of a `NetId`. **Trigger:** the first replicated
  user component. **Kept 2026-12-08.**

## server *(future module)*

- *(none, lands with N1)*

## scripting / `te_sdk` *(future module)*

- *(none)*

## editor & tooling *(exe)*

- #prio/high · **Investigate: generated tangents may flip a normal map's green channel**: a model
  with no tangents of its own gets them from MikkTSpace, and the geometry upload then negates `w`
  (`engine/client/src/render/GeometryBuffers.cpp`, `interleaveAttributes`), so its bitangent points
  down the picture and bumps would light as dents. Sponza has its own tangents and comes out right,
  but its stored `w` is against the stored V, the opposite of what [[Content Pipeline - Design]] §
  *The import's streams* says. The test that a generated and a file tangent agree uses a quad whose
  `w` has the opposite sign to Sponza's, so it would not catch this. Read from the code and
  Sponza's mesh on Dec 21, not seen in the engine. To check: import Khronos's `NormalTangentTest`
  (no tangents) and `NormalTangentMirrorTest` (its own) and compare how they light. If it is real,
  it becomes a bug card. **Trigger:** Bistro's import, or any model without tangents that lights
  wrongly.
- #prio/low · **No test proves a field's value names reach its Inspector row**: `FieldCollector`
  copies `FieldLabels::options` into `FieldRow::options` and clears `labels.options`
  (`apps/editor/src/edit/fields/FieldCollector.cpp`), the rule `displayName` and `tooltip` follow.
  The case beside them in `apps/editor/tests/edit/session/EditSessionTests.cpp` ("a field row
  carries its field's labels, but never a pointer into the visit") does not cover options, so a
  dropped line would quietly turn the dropdown back into a number field. Found at S14-T17's
  `/card-review`, Dec 20; not fixed before merge.

- #prio/medium · **A camera path preview rebuilds the whole editor snapshot on every frame**: every
  applied command runs `publishEdits` before `publishFrame` (`engine/app/src/SimulationThread.cpp:214-224`),
  and S14-T3 (#288) made the preview a command. S14-T4's 60 fps Timeline playback will therefore rebuild
  the snapshot, asset records included, once per frame for a change the snapshot never shows. Found at
  S14-T3's `/card-start`; not measured. **Trigger:** fired with S14-T4 (#289, Dec 20), whose Timeline
  sends a preview every frame while it plays; still unmeasured, so the next step is a profiler capture
  of Timeline playback.
- #prio/medium · **No `EditorApp` case shows that closing the editor cancels a running create**:
  S13-T9 (#285) owed one "run under TSan once S13-T6 has merged", and its close recorded it as
  waiting for the null device. S13-T6 (#286, Dec 18) put every editor case on the null device and
  TSan, but no such case is in `EditorAppTests.cpp`; only `BackgroundTasksTests.cpp` covers
  `cancelAll` on the board. Found at S13-T6's close. **Trigger:** the next card that touches the
  editor's shutdown or the task board.
- #prio/low · **The editor loads a real typeface**: S12-T11 scales ImGui's built-in vector font,
  which is still Proggy. A proper UI typeface, such as Inter or Roboto, would be a `.ttf` in
  `engine/editor/`, read as `engine://editor/...` ([[Project - Design]] § *Engine assets*).
  Miguel kept it out of S12-T11 on Dec 8, so that the editor's font and the game UI's fonts are
  worked on together. The game UI may bake the same file into an SDF atlas, which ImGui cannot draw
  but its on-demand glyphs do not need. **Trigger:** the first card that works on game UI text or
  imports `.ttf` assets.
- #prio/low · **The editor does not rescale on another monitor**: S12-T11 (#260) reads the
  window's content scale once, after `startClient()` ([[Editor - Design]] § *Decided*). A window
  dragged from a 100% monitor to a 150% one keeps the first scale. ImGui's
  `io.ConfigDpiScaleFonts` follows the monitor, but it is experimental and scales only the font,
  so the sizes would need their own rescale. Found at S12-T11's `/card-start` (Dec 8).
  **Trigger:** the editor is used on two monitors with different scales.
- #prio/low · **The scene view's Global shortcuts during Play**: W, E, R and F are Global
  shortcuts of the scene view ([[Editor - Design]] § *Decided*). While Playing, a game view docked
  beside a visible scene view would pass W to the game and switch the gizmo at the same time. The
  key reads before S12-T10 did the same. Whether the scene view's Global shortcuts give way while
  the game view has focus is the Play card's call. Found by S12-T10's `/card-review` (Dec 8).
  **Trigger:** E11's Play card.
- #prio/med · **Export refuses a reference that no file holds**: since S11-T23 (#231), a scene
  that names a deleted asset opens with that reference missing, but `Project::exportTo` still
  returns `UnknownReference` when a reached asset names an unindexed id, so the project no longer
  exports. Whether the bake should skip such a reference with a warning, or keep refusing so a
  shipped build never lacks content, is Miguel's call. Found by [[2026-11-24 09-08 Auto Run]].
  **Trigger:** #231 merges, or S11-T24's delete lands. **Fired by S11-T24 (#239, Nov 27):** a
  delete from the browser now leaves a project that does not export.
- #prio/low · **A failed export can leave packs from two exports**: `Project::exportTo` replaces
  the runtime, then writes each pack in turn (`apps/editor/src/project/Project.cpp:259`,
  `:269-277`). If `client.tepack` fails after `common.tepack` was replaced, the folder holds the
  new boot record beside the old client pack. A client asset that the new record lists and the
  old pack lacks then reads as `AbsentForRole`, which loads with no warning
  (`engine/core/src/assets/PackSource.cpp:68-77`, `engine/core/src/resources/ResourceCache.cpp:101-102`).
  The export reports its failure, and [[Resources - Design]] § *The pack source* accepts the
  reader's half for a bad bake; a mixed folder is a second way to reach it. Found by
  [[2026-12-16 TechEngine Code and Architecture Review#R04 Mixed export generations|Review R04]]
  (Dec 16). **Trigger:** T5's distributable, or the first export that fails partway.
- #prio/low · **The delete warning can miss a file that uses the selection**:
  `PreviewDeleteCommand` reads references from scenes, models, meshes and materials only
  (`apps/editor/src/edit/assets/PreviewDeleteCommand.cpp:100`), so a project's own `.terenderer`
  that names a project shader is not counted, while export follows it
  (`Project::collectReachedAssets`). When the open scene's file does not read, the loop also skips
  it before adding the live scene's unsaved references (`:65-73`), and the dialog can say *No
  other file uses it*. The dev project reaches neither, because it has no shader of its own.
  Found by
  [[2026-12-16 TechEngine Code and Architecture Review#R13 Delete preview and export disagree|Review R13]]
  (Dec 16). **Trigger:** the first project-owned shader or renderer settings, or the next change
  to the delete preview. **Fired Dec 24:** since S14-T12 (#308) the dev project owns its
  `Renderer.terenderer`. That file names engine shaders only, so the gap is still not reached.
- #prio/low · **The editor finds some fields by their position in `visit`**: the inspector and
  its commands name `Transform`'s rotation as field 3 and its scale as field 7, and
  `MeshRenderer`'s mesh as field 0 with its slots after it
  (`apps/editor/src/ui/panels/InspectorPanel.cpp:47-52`,
  `apps/editor/src/edit/scene/InspectorCommands.cpp:31`). A field inserted earlier in either
  `visit` would make those edits change another value. Found by
  [[2026-12-16 TechEngine Code and Architecture Review#R14 Positional inspector fields|Review R14]]
  (Dec 16). **Trigger:** the next change to `Transform`'s or `MeshRenderer`'s `visit`.
- #prio/low · **Every published snapshot copies the whole asset listing**: `EditorApp::publishEdits`
  copies the index's records and, since S11-T19 (#225, Nov 21), its listing, a few hundred strings
  on Sponza. An inspector drag publishes every frame, so this adds allocations to each of those
  frames. Unmeasured. The revision already says when the listing changed, so main could keep its
  own copy and the snapshot could carry it only on a new revision. **Trigger:** a profile of an
  inspector drag that shows the copy, or a project with thousands of files.
- #prio/low · **A box select from empty grid space keeps ImGui's nav outline**: S11-T22 (#234)
  clears the nav id when `EndMultiSelect` returns a lone clear, which a click on empty space
  does. A box drag that starts in empty space reports its clear from `BeginMultiSelect` on the
  next frame instead, so a box that selects nothing leaves the outline on the last tile clicked,
  and that tile still looks selected (`AssetBrowserPanel.cpp:261-267`). Found while fixing D15,
  not seen in a window. **Trigger:** the next card that changes the grid's selection. S11-T24
  (#239) touched only the tile menu and a dialog, so it did not fix this.
- #prio/low · **The asset browser redoes its layout work every frame**: since S11-T20 (#227, Nov
  21), each visible tile wraps its name by measuring the text again and again
  (`AssetBrowserPanel::wrapLabel`), and each drawn tree node scans the whole listing for its
  children (`EditorSnapshot::collectFolderContents`). Both only change on a new listing revision,
  so they could be kept with `m_contents`. Unmeasured. **Trigger:** a frame-time profile with the
  browser open on a large folder, or a project with thousands of files.
- #prio/low · **The scene view's focus frames by scale, not by size**: meshes carry no bounds, so
  F flies to 2.5 times the selected entity's largest world-scale axis, and never closer than
  1.5 m (`apps/editor/src/edit/camera/FlyCamera.hpp`, S11-T11, #222, Nov 20). A large model at scale 1,
  such as Sponza's root, frames from inside it. Framing the subtree's world bounds fixes it.
  **Trigger:** the first card that gives meshes bounds, such as culling or picking.
- #prio/low · **The hierarchy panel cannot reorder roots**: a drop between two roots draws no
  highlight, and a drop to the root always lands last. Since S10-B2 (#197, Nov 10) `Scene` can do
  both: `reorderChild` accepts a root, and `unparent(child, position, mode)` puts a child at a
  position among the roots. What is missing is `EditorSnapshot::resolveDrop` giving a root
  position, and `ReparentEntityCommand` passing it through for a reorder and a move to the root
  ([[Editor - Design]] § *The hierarchy panel*). Miguel kept it out of S10-B2 on Nov 10.
  **Trigger:** Miguel wants to order roots in the editor, or the next card on the hierarchy panel.
- #prio/high · **Design the editor operation lifecycle**: four editor operations hold state
  across threads with no one owner of it. A close can stop while an accepted edit is still queued
  or unpublished (R02). A task's entry outlives its job, and its toast's timer ties the two
  together (R06). A create reports *Done* even when its refresh is refused, and its files stay
  unlisted until the next refresh (R07; `apps/editor/src/edit/assets/ImportModelCommand.cpp:55-59`,
  `ImportSkyCommand.cpp:43-47`). A refused command
  leaves its panel waiting for an answer that never comes (R08). Miguel grouped them on Dec 16
  as one design topic, a small design with no ADR expected. A close and a task get an explicit
  state each; an import gets one only if its middle states can be observed, cancelled or resumed
  (his sketches are in [[2026-12-16 TechEngine Code and Architecture Review#Miguel's triage (Dec 16)|the review's triage]]).
  R08's fix landed as S13-T15 (#279, Dec 17); a create's refused refresh (R07)
  stays here. S13-T9 brings in the task states (Miguel, Dec 16).
- #prio/low · **The Euler cache is untested**: `InspectorPanel::syncEuler` holds a small state
  machine that no test reaches while it is private to the panel. It waits for the exact
  quaternion it sent in Local mode, and within 1e-4 per component in World mode (S10-T6, #188). Moving it into a class in `edit/` would make it testable. Found at S9-T17;
  the other half of this entry, one rotation edit leaving four records, was fixed by S10-T2's
  set-rotation-axis command (#182). **Trigger:** the rung after R1 that brings undo
  ([[Editor - Brief]]).
- #prio/low · **A `.glb` is read twice at import**: the `extensionsUsed` check reads the whole
  file before assimp reads it again (`ModelImporter::checkGltfExtensions`, S10-T19, #201), while it
  needs only the 20-byte header and the JSON chunk. `FileAccess::readRange` can read just those.
  Nothing is measured. Found while filling S10-T19's stubs. **Trigger:** an import of a large
  `.glb` that is measured to be slow.
- #prio/low · **A `.terenderer` version bump resets a project's own tonemap and anti-aliasing**:
  `ShaderImporter::refreshRendererSettings` keeps the two values only when the file is at the current
  version, so the next bump silently sets a project's file back to the defaults.
  [[Renderer - Design]] § *Decided*, *The dev project owns its settings file*, says this is not agreed
  yet. Found by the freshness check on Dec 25, 2026 ([[2026-12-25 09-10 Auto Run]]). **Trigger:** the
  next card that raises `RENDERER_SETTINGS_KIND`'s version, such as one that adds an engine shader.
- #prio/low · **Clear a component's `AssetRef` in the inspector**: a material's textures have a
  None entry since S14-T12 (#308), but a component's asset field does not, because
  `SetAssetFieldCommand` refuses an id the index does not hold, and an empty id never is.
  Clearing needs its own rule for the empty id (no dependency to add) and a row in
  [[Editor - Design]]. Found at S10-T8. **Trigger:** the first time a reference must be removed
  without removing its component.
- #prio/low · **Frame capture tools**: capturing one frame to inspect its passes and
  resources, such as a RenderDoc integration. Sprint 12's visualizers and view modes took the
  debug-visualization half on Nov 24 ([[Renderer - Design]] § *Decided*). **Trigger:** a
  renderer to inspect (R2). **Kept 2026-11-24.**
- #prio/medium · **The Profiler panel's build**: recording each Play session's tick, render and
  main-frame samples, a file per run under `editorSettings/profiler/`, and the panel that lists
  the runs and graphs the selected one. Designed by S10-D3 on Nov 3, 2026, in [[Editor -
  Design]] § *The Profiler panel*; it opens with how the producers' buffers reach main at Stop.
  About two 🟠 cards. **Trigger:** Play in the editor (E11, [[Editor - Brief]]).
- #prio/medium · **Project launcher UI**: list, open and create projects inside the
  editor executable. [[Project - Design]] records the placement and open storage choice.
  **Trigger:** T5 packaging ([[Editor - Brief]], 2026-10-25).
- #prio/low · **Reopen the scene the editor had open last.** Per-user state, not
  `project.toml`: the `[export.<target>]` keys change only when a shipped program's first
  scene is chosen ([[Project - Design]] § *The manifest*). Found at S8-T6 on Oct 12, 2026. Its
  storage is [[Project - Design]] § *Open questions*' per-user settings question. **Trigger:**
  the rung after R1 that lets the editor open another scene ([[Editor - Brief]], 2026-10-25). **Kept 2026-12-08.**
  **Fired and built:** S14-T22 (#304) did this on Dec 23, 2026, so this entry can be deleted at the
  next `/weekly-review`. Found by the freshness check on Dec 24 ([[2026-12-24 09-10 Auto Run]]).
- #prio/low · **A folder picker for File → Export**: E1's export always writes to the editor's
  executable folder, because no file-dialog dependency exists ([[Resources - Design]] § *The
  export command*). A picker needs a new dependency or per-OS dialog code in `platform`, and the
  chosen folder needs a home in the per-user settings ([[Project - Design]] § *Open questions*).
  Folder reuse makes a picked folder riskier than the fixed one, since the export replaces files
  in it. Found at S10-D1 on Nov 2, 2026. **Trigger:** T5's distributable, or the first export a
  user wants somewhere other than `bin/`.
- #prio/low · **clang-format puts a subfolder's paired header in the private group**: the #174
  nit asked for `<ui/PanelsManager.hpp>` first in `PanelsManager.cpp`, as `CONVENTIONS.md`
  § *Includes* says, but clang-format 19.1.5 (the CI pin) moves it back among `<edit/…>` and
  `<ui/…>`, so the format gate fails. Every `apps/editor` file with a paired header under a
  subfolder has the same order (`SaveSceneCommand.cpp`, `ExportCommand.cpp`). Either
  `.clang-format`'s main-include detection learns these paths, or `CONVENTIONS.md` accepts
  the order. Found by S10-T3 (#179) on Nov 2, 2026; [[2026-11-02 14-37 Auto Run]]. #179 merged
  without deciding it. **Trigger:** the next change to `.clang-format`. **Fired Nov 9:** S10-T15
  (#194) added `assimp` to its third-party include roots, and did not decide this.
- #prio/low · **Import's untested paths**: no FBX fixture exists, so only glTF and OBJ are imported
  in tests, and the cleanup that removes a half-written import folder has no case, because
  nothing in `FileAccess` lets a test fail one write. Found at S10-T15 (#194) on Nov 9, 2026.
  **Trigger:** S10-T19, which rewrites the import's mesh write. **Fired Nov 11, still true after
  #203 (Nov 14):** Story H added glTF, `.glb` and OBJ/MTL fixtures, and still no FBX one.
- #prio/medium · **A showcase that shows Sponza must credit it**: S10-T16 (#196) added
  `Sponza.gltf`, `Sponza.bin` and its import to `projects/dev/assets/client`, about 14.5 MB, by
  Miguel's choice. Since S11-T1 (#220) the sample's `LICENSE.md` and `README.md` sit beside it in
  `projects/dev/assets/client/glTF/`; what is left is crediting it wherever a showcase uses it. Found at S10-T16's close on Nov 10, 2026. **Trigger:** before the first
  showcase or public release that shows Sponza.
- #prio/low · **Placement loads its meshes in one blocking step**: `PlaceModelCommand` runs the
  cache's loading phase on the simulation thread and waits, as `SetAssetFieldCommand` does. The
  UI keeps drawing, since main reads snapshots, but the hierarchy shows the model late. Loading
  over several frames needs a decision on a placement that is still waiting when the scene is
  saved, cleared or replaced. Found at S10-T16 on Nov 10, 2026. **Trigger:** a measured stall,
  or R1 if render then waits on the simulation thread.
- #prio/medium · **A model create encodes its textures one at a time**: a create is one job on one
  pool worker, and `MaterialImporter::write` decodes, mips and BC7-encodes each texture in turn
  (`MaterialImporter.cpp:75-94`). Sponza's 69 textures make the create visibly slow, now that
  S13-T8's toasts show it. The textures are independent, but the create cannot fan them out:
  `JobSystem::wait()` refuses on a pool worker (`JobSystem.cpp:80`), and a worker that runs other
  jobs while it waits is ADR-015's P2. Either each create runs on its own thread, which may wait,
  or `wait()` learns to run queued jobs, which amends ADR-015. The pool's four workers cap the
  gain near 4×. Nothing is measured yet, and the importer has no profiler scope. Found by Miguel
  on Dec 15, 2026, during S13-T8. **Trigger:** a Tracy capture of a Sponza create, in an
  optimized build, that shows the Encoding step dominates.

- #prio/low · **The console repeats `Log.cpp`'s `localTime`**: `ConsolePanel.cpp` formats a
  record's local time with its own copy of the reentrant `localtime_s` / `localtime_r` helper,
  because the one in `engine/base/src/diagnostics/Log.cpp` is `static`. A small helper in
  `base` would serve both. Found at S10-T12 (#189) on Nov 6, 2026. **Trigger:** a third place
  that formats a record's time, or the next change to the console's row format.

- #prio/medium · **Code sweep leftovers: apps**: Found by the code sweep on Dec 16, 2026
  ([[2026-12-16 14-09 Auto Run]]), and carried from Dec 7 ([[2026-12-07 14-09 Auto Run]]), Nov 25
  ([[2026-11-25 14-09 Auto Run]]) and Nov 10 ([[2026-11-10 14-12 Auto Run]]). #195, #237, #257 and
  the Dec 16 sweep PR fixed what needed no decision. The source items' lines were re-checked at
  engine `b932722` on Dec 7; the older test items' lines were not.
  - Nine commands open their entity loop with the same two guards, an `!entity.valid()` warning and
    a `!scene.contains(entity)` warning (`apps/editor/src/edit/scene/HierarchyCommands.cpp:36`,
    `:171`, and `ReparentEntityCommand` at `:66` with `child`; `apps/editor/src/edit/scene/InspectorCommands.cpp:70`,
    `:218`, `:299`, `:357`, `:419`; `apps/editor/src/edit/scene/GizmoEditCommand.cpp:25`, new with
    S12-T9; `SetFieldCommand::applyFlagOnly` at `:117` has a partial tenth). `contains` already refuses an invalid
    entity, so one check would do, but the two warnings would become one. About 33 lines.
  - `SetFieldCommand::apply` and `SetAssetFieldCommand::apply` share their per-entity loop, from
    the guard to the `FieldEditRecord` (`apps/editor/src/edit/scene/InspectorCommands.cpp:69-98`,
    `:218-247`). Their logging and their slot differ, so a shared helper needs choosing. About 25
    lines.
  - The single-entity `EditorSnapshot::resolveDrop` (`apps/editor/src/edit/snapshot/EditorSnapshot.cpp:97`)
    gives the same answer as the span overload for one entity, except when the parent is not in
    the snapshot. Dropping it also drops `HierarchyPanel::resolveDraggedDrop` (`HierarchyPanel.cpp:176`)
    and changes the tests that call it. About 25 lines.
  - `EditorApp::configureSimulation` and `RuntimeApp::configureSimulation` make the same
    registrations (`apps/editor/src/EditorApp.cpp:146`, `apps/runtime/src/RuntimeApp.cpp:47`).
    `ClientApp` could make them once, but that is a new override in its public header. S12-T3 added
    the three lights to both lists, and #247 and #254 the shader and renderer-settings loaders, so
    this is now about 16 lines.
  - `EULER_MIXED_EPSILON` (`apps/editor/src/edit/session/EditSession.cpp:21`) must equal the inspector's
    `EULER_DISPLAY_EPSILON` (`apps/editor/src/ui/panels/InspectorPanel.cpp:40`). One shared
    constant would remove the "must match" comment. About 2 lines.
  - A little-endian `std::uint32_t` read at an offset is written twice: `ImageDecoder::readU32`
    (`apps/editor/src/assets/import/ImageDecoder.cpp:354`) and `ModelImporter::readLittleEndianU32`
    (`ModelImporter.cpp:622`). `core`'s `Reader` reads only in sequence. About 7 lines.
  - Bolt-on: `AssetPaths::sideOf` (`apps/editor/src/assets/index/AssetPaths.cpp`, moved there by
    S12-T14) works out an imported source's side from its own copy of `INDEXED_SIDES`
    (`AssetIndex.cpp:70`), while `SkyCreator::submit`
    (`apps/editor/src/ui/creators/AssetCreators.cpp:80`) drops the `context.side` that the model
    creator passes on (`:57`). `isHdr` likewise re-checks the classification the index already made.
    The vault documents `SourceNotInAssets` as a design call ([[Content Pipeline - Design]]), and a
    test covers it, so this is a decision. About 25 lines.
  - `SkyImportResult` (`apps/editor/src/assets/import/TextureImporter.hpp:35`) holds a vector that
    always holds one record, and its only caller reads `records[0]` (`ImportSkyCommand.cpp:32`).
    A single `AssetRecord` changes about 15 assertions.
  - `ImportModelCommand::apply` and `ImportSkyCommand::apply` are the same shape: the name check,
    the *Creating <name>* title, the `ImportProgress` that forwards to `report`, the `finish` on
    failure, the refresh submit and the final `finish`
    (`apps/editor/src/edit/assets/ImportModelCommand.cpp:27-60`, `ImportSkyCommand.cpp:21-48`, from
    #274). Only the importer, the step count and the log lines differ. A shared helper needs a home
    in a shared header, which is a decision. About 15 lines.
  - Test copies in the editor's test executable, about 230 lines together:
    - The triangle `meshBytes` (`apps/editor/tests/project/ProjectTests.cpp:639`,
      `apps/editor/tests/edit/scene/AssetEditHarness.hpp:159`), and a hand-built mesh at
      `apps/editor/tests/EditorAppTests.cpp:753` with different positions. About 12 lines.
    - `registerExportComponents` (`apps/editor/tests/project/ProjectTests.cpp:99`) is typed out
      again at `apps/editor/tests/EditorAppTests.cpp:320`. About 3 lines.
    - A directory entry count, five times (`apps/editor/tests/assets/import/ModelImporterTests.cpp:149`,
      `MergedMeshImportTests.cpp:146`, `SkyImportTests.cpp:269`, `apps/editor/tests/EditorAppTests.cpp:210`,
      `apps/editor/tests/edit/project/SaveSceneCommandTests.cpp:72`). About 8 lines.
    - "Records nothing, revision kept" checks, about ten times in
      `apps/editor/tests/edit/scene/InspectorCommandsTests.cpp` (from `:171`), and "asset set refused"
      five times (from `:926`). About 12 lines.
    - "File content unchanged", six times in `apps/editor/tests/EditorAppTests.cpp` (from `:641`),
      and "scene held once" twice (`:560`, `:601`). About 13 lines.
    - `ExportScratch::readBootRecord`'s body typed out again at
      `apps/editor/tests/project/ProjectTests.cpp:611`. About 6 lines.
    - Six fixtures mount a scratch project as `MountedProject` does
      (`apps/editor/tests/project/ProjectTests.cpp:74`). The asset command fixtures make
      `assets/{common,client,server}` and mount it again (`RefreshAssetsCommandTests.cpp:41`,
      `CreateFolderCommandTests.cpp:34`, `CreateMaterialCommandTests.cpp:37`, `ImportModelCommandTests.cpp:53`,
      `ImportSkyCommandTests.cpp:50`), with `underClient` three times and `isListed` twice.
      `AssetTestFiles.hpp` could hold the scaffold. About 25 lines.
    - The three import fixtures (`ModelImporterTests.cpp:60`, `MergedMeshImportTests.cpp:46`,
      `MaterialImportTests.cpp:56`) repeat their scratch, mounts, id counter and `readMesh`.
      `checkVec3`, `checkVec2`, `uvBitangent` and `TOLERANCE` are in two of them, and `meshRecords`
      is `MaterialImportTests`' `recordsOf`. `ModelTestFiles.hpp` could hold them. About 60 lines.
    - `appendU32` (`ModelTestFiles.hpp:144`) is `appendLittleEndianU32` (`TextureTestFiles.hpp:22`),
      and `near` with `BC_TOLERANCE` is in `TextureImporterTests.cpp:40` and `MaterialImportTests.cpp:155`.
      About 15 lines.
    - The two import App probes (`ImportModelCommandTests.cpp:45`, `ImportSkyCommandTests.cpp:42`)
      and their 30-second run-until-registered controllers are the same apart from the request and
      command types. Sharing them needs a template in a new header. About 55 lines.
    - The task board's two test fixtures both write `startIdle` and a board copy
      (`apps/editor/tests/edit/tasks/BackgroundTasksTests.cpp:29`, `:36`;
      `apps/editor/tests/edit/tasks/TaskListTests.cpp:30`, `:53`), and both import probes write the
      same `taskList()` (`ImportModelCommandTests.cpp:77`, `ImportSkyCommandTests.cpp:73`). Sharing
      them needs a new test header. About 20 lines.
    - Two export SECTIONs read a packed entry and compare it with the disk file the same way
      (`apps/editor/tests/EditorAppTests.cpp:381`, `:401`). A static helper. About 8 lines.
    - `EditorCommandsTests` builds `EditorCommands` three times through four probe getters
      (`apps/editor/tests/edit/EditorCommandsTests.cpp:156`, `:260`, `:305`). A probe member, as
      `PanelAppProbe` holds one. About 15 lines.
    - `AssetEditHarness` retypes `EditTestScene`'s registry, scene, session, `selectOnly` and
      `snapshot` (`AssetEditHarness.hpp:61-135`). About 15 lines, and it changes the shared fixture.
    - `PlaceModelCommandTests.cpp:516` retypes the harness's private `addAsset`, and
      `InspectorCommandsTests.cpp:413` and `:582` build the same expected payload. About 11 lines.
    - The stall loop and the one-line probe accessors are repeated across the editor and runtime
      test executables (`EditorAppTests.cpp:1056`, `apps/runtime/tests/RuntimeAppTests.cpp:937`;
      `EditorAppTests.cpp:94`, `RuntimeAppTests.cpp:259`). Sharing them needs a test header. About 25 lines.
    - Added Dec 7. Both delete test files rebuild `DeleteTestProject::addRenderer`, which is private
      (`apps/editor/tests/edit/assets/DeleteAssetsCommandTests.cpp:128`, `PreviewDeleteCommandTests.cpp:115`;
      `DeleteTestProject.hpp:206`), and `DeleteTestProject::writeMesh` (`:226`) rebuilds
      `AssetEditHarness::meshBytes` (`AssetEditHarness.hpp:148`). Both change a shared fixture's
      interface. About 15 lines.
    - Added Dec 7. `RendererSettings` is serialized by hand five times, in both test executables
      (`ProjectTests.cpp:124`, `RuntimeAppTests.cpp:418`, `EditorAppTests.cpp:182`,
      `DeleteTestProject.hpp:190`, `ShaderImporterTests.cpp:835`), and a two-stage `Shader` twice
      (`ProjectTests.cpp:133`, `RuntimeAppTests.cpp:890`). A shared header in `tests/support`, or
      an editor-only half in `AssetTestFiles.hpp`, is a choice. About 25 lines.
    - Added Dec 7. Draining and finishing uploads is written in both test executables
      (`RuntimeAppTests.cpp:299`, `ReloadShadersCommandTests.cpp:115`). A `tests/support` header. About 10 lines.
    - Added Dec 7. `GizmoEditCommandTests.cpp:34` and `:51` copy `setLocal` and `checkVec3` from
      `InspectorCommandsTests.cpp:723` and `:727`; `EditTestScene.hpp:182`'s `setEuler` is a special
      case of `setLocal`. Moving them into `EditTestScene.hpp` changes the shared fixture. About 8 lines.
    - Added Dec 7. `DeleteAssetsCommandTests.cpp:47`'s `warned` is the any-Warn check also written
      in `RefreshAssetsCommandTests.cpp:129`; a `LogCaptureGuard::hasLevel` in the engine's test
      support would serve both. About 6 lines.
    - Added Dec 7, small repeats of 2 to 6 lines each: `importFile(FORWARD_SOURCE)` seven times and a
      24-hour file ageing twice in `ShaderImporterTests.cpp` (from `:451`, `:483`); the Holder sample
      selection four times in `EditSessionTests.cpp` (from `:525`); a side lookup four times and a
      renderer-settings check three times in `ProjectTests.cpp` (`:558`, `:551`); the
      `findRefusal(...)` argument tail 13 times in `DeleteAssetsCommandTests.cpp` (from `:229`);
      and the Pending-to-Ready check seven times across `EditorAppTests.cpp` and `RuntimeAppTests.cpp`.
      About 30 lines together. Line numbers are from before the Dec 7 sweep PR.
- #prio/med · **The gizmo sits on the pivot, never on the geometry**: Miguel, Dec 6, during S12-T9.
  The scene view's gizmo is drawn at the active entity's Transform origin
  (`SceneViewPanel::drawGizmo`). Sponza's sub-meshes keep their vertices in model space, so every
  pivot lies near the model's origin, and the gizmo for a vase appears in the middle of the floor.
  Unity's toolbar has a *Pivot / Center* toggle for this, and Center puts the handle at the
  middle of the selection's bounds. It needs bounds that nothing has today: `Mesh` holds no AABB
  (`engine/core/include/TechEngine/core/mesh/Mesh.hpp`), and the snapshot carries no world bounds
  for the selection. `GizmoEditCommand` already moves the other selected entities by the change
  made to the active one; Center would move the active one the same way, so the command side
  changes little. **Trigger:** the first card that gives a mesh its bounds, such as picking or
  frustum culling.

## etc: cross-cutting

- #prio/medium · **No CI leg runs an `[lfs]` test**: checkout does not fetch Git LFS files, so
  every leg excludes the tier (`.github/workflows/ci.yml`, the *Test tiers* comment), and such a
  test runs only on Miguel's machine. *The dev project exports into a folder the runtime opens
  beside itself* broke at S12-T1 (#247) and was found and fixed only at S12-T4 (#251, Dec 3).
  The options are an LFS checkout on one Linux leg, or tests that stop reading LFS files.
  **Trigger:** the next `[lfs]` test found broken locally, or the next edit to `ci.yml`.
  **Fired Dec 24:** the same test broke again in S14-T12 (#308). A pushed `Startup.tescene` held a
  second Sponza whose files were not in the project, and no CI leg reported it. Miguel's local run
  did, and the scene was fixed before the merge.
- #prio/low · **VS 18's MSVC 14.52 does not build Jolt**: a Windows SDK header raises C4865
  inside Jolt, which treats warnings as errors. Found on Nov 27 while building S11-T24 locally;
  VS 2022's 14.44 (`vcvars64.bat -vcvars_ver=14.44`) builds it, and CI's Windows legs are
  green. **Trigger:** Miguel moves to VS 18, or CI's Windows image does.
- #prio/low · **The lane's sandbox has the wrong clang-format**: it ships 18, CI pins 19.1.5, and
  the two format member pointers differently, so S11-T13's first push (#228, Nov 23) failed
  `clang-format` and cost a second CI run. The fire installed 19.1.5 for that session only
  ([[2026-11-23 14-11 Auto Run]]). The fix is to install the pinned version in the environment's
  setup script beside the `docs` link. **Trigger:** the next edit to the lane's setup script, or
  a second format-only CI failure from the lane.

- #prio/low · **`CONVENTIONS.md` § *Headers* cites a deleted file**: its example of "the module's
  own header stays at the root" is `base/Base.hpp`, which S11-T14 (#212) deleted. Pick another
  example or drop the clause; `platform/Platform.hpp` would serve only if the *platform* rename
  above keeps it at the root. Found by the lane on Nov 17 ([[2026-11-17 14-10 Auto Run]]).
  **Trigger:** the *platform* rename is decided, or the next edit to § *Headers*.
- #prio/medium · **An interface takes an `I` prefix, as a written convention, and the old ones are
  renamed**: Miguel's ask, Dec 10, 2026, at S12-T17, which named the device's interface
  `IRenderDevice`. `CONVENTIONS.md` has no naming row for interfaces, so the code mixes both:
  `ISystem`, `IComponentStorage` and `IRenderDevice` carry the prefix, while the pure interfaces
  `AssetSource`, `ImGuiHook`, `Command`, `LogSink`, `FieldVisitor`, `ReferenceVisitor`,
  `TickBarrierServices` and `internal::QuerySource` do not. The row must also say whether an
  abstract base that holds state or default bodies takes the prefix: `App`, `Panel`, `ViewPanel`
  and `AssetCreator` are of that kind. The renames then follow the row, with each header renamed
  to match, as `IRenderDevice.hpp` was. **Trigger:** before an SDK surface exposes any of these
  names to project code, because a rename after that breaks projects.
- #prio/low · **The older `bool` members take the `is` prefix**: Miguel's rule, Dec 24, 2026, at
  S14-T11, now in `CONVENTIONS.md` § *Naming*. About 62 members outside the tests predate it, such
  as `m_running`, `m_playing` and `m_changed`. The card must first decide two cases the rule does
  not settle: members that already read as a question with another word (`m_hasPending`,
  `m_wasFound`), and public `bool` fields of plain structs, which have no `m_`. **Trigger:** a light
  slot for a rename pass, in a week when no open branch touches the same files.
- #prio/medium · **The million cubes as an end-to-end benchmark**: Miguel's ask, Oct 30, 2026.
  [[Renderer - Brief]]'s Should of a million cubes moving on a grid at 60 fps (v1 reached 20)
  exercises one whole frame: a System over the ECS, the task graph's executor, transform
  propagation, the snapshot to the render thread, and instanced drawing. Kept as a repeatable
  scene with its frame time recorded, it is a candidate first case for a perf tier, which S11-D5
  decides ([[2026-11 Sprint 11 - First Frame]]). One System that moves every cube is one node on one level,
  so P1's parallel executor alone does not speed it up. **Trigger:** scripting lands (E11), because
  v1 moved its cubes from scripts and a run without them is not a fair comparison (Miguel, Nov 27,
  S12-D1). It replaces "R1's first card that draws instanced meshes", which S11-T9 met on Nov 20.
- #prio/low · **Log lines that mention an entity print its name**: Miguel's ask, Oct 26, 2026.
  Once entities have names (S9-T15), a warning or error about an entity should print its name
  beside `index:generation`, not the index alone. S9-T15 covers only the runtime's scene log,
  which [[Editor - Brief]] makes a Must. Today one other line mentions an entity, without naming
  it: `engine/core/src/scene/SceneAssetRowWriter.cpp:14`. **Trigger:** S9-T15 merges, then the
  next card that adds or edits a log line about an entity. **Fired by S9-T16 (#171)**: its
  hierarchy commands warn about entities through the new `std::formatter<Entity>`, which prints
  `index:generation` only (`apps/editor/src/edit/scene/HierarchyCommands.cpp`).

- #prio/low · **A workflow file that does not parse can still merge**: #95 broke
  `ci-docs.yml`'s YAML (fixed by S7-P9, #104). A run that fails to parse reports under the
  file's path, which is not a required context, and #95 also touched code, so `ci.yml`
  reported the nine required contexts and the merge went through. Nothing checks that a
  workflow file parses before it lands. Found at S7-P9's close on Sep 28, 2026. **Kept 2026-12-08.**
- #prio/low · **No CI leg builds with the log gate above Info**: S7-B1 (#113, `2b9c921f`)
  made `-DTE_LOG_ACTIVE_LEVEL=3` build cleanly and pass, but only on a local Linux debug run.
  The CI matrix builds every leg at its default level, so a new test that asserts on an Info
  record, or a parameter only an Info log reads, breaks that build unseen. MSVC has never
  built at level 3. The fix is a leg or a step in `.github/workflows/ci.yml`, which costs CI
  minutes and is outside the Auto lane. Policy in [[Logger - Design]] § *Tests under the
  level gate*. Found at S7-B1's close on Oct 2, 2026. **Trigger:** the next CI-matrix card,
  or the first time a level-3 build breaks again.
  **Near miss Oct 6:** #117 added `InputLogSystem::onRecovered`, whose parameter only an Info
  log reads. It got `[[maybe_unused]]` by hand before the commit; nothing would have caught it. **Kept 2026-12-08.**
- #prio/low · **`static` helpers that now belong to a class**: the Sep 29 rule
  (`CONVENTIONS.md` § *Internal linkage*, history in [[B4 - Code Conventions]]) makes a helper
  that serves a class's member functions a private member. About 22 older `static` helpers
  across 11 source files predate it, and some serve no class and correctly stay `static`.
  Convert one when its file is next touched, not in a rename pass. Found by the
  `engine/platform` code sweep on Sep 29, 2026. **Trigger:** the next edit to a file that
  has one. **Kept 2026-12-08.**
- #prio/low · **The checker passes a citation whose line moved**: it reports a range only when it
  falls outside the file, so a line that moved inside the file is never reported. The lane found
  about 25 such citations in design notes and [[Known Issues]] on Dec 2 and Dec 7
  ([[2026-12-02 09-08 Auto Run]], [[2026-12-07 09-08 Auto Run]]), and all of them were fixed at
  `b932722` on Dec 7 ([[2026-12-07 Weekly Review]]). About 35 in this Backlog were not re-read.
  The lasting fix is for the drift check to compare the cited text, not the range, or for notes to
  cite a symbol instead of a line. **Trigger:** the next drift check that finds a moved citation
  by hand.
  **Fired Dec 8** ([[2026-12-08 09-07 Auto Run]]): these were wrong at `eda496d`, most of them moved by #257 and #258.
  - Design notes: [[Content Pipeline - Design]] `HierarchyPanel.cpp:423` is now `:421`, and `FrameRenderer.cpp:242-244`
    is now `:260-262`; [[B3 - Build & Testing Notes]] `RuntimeAppTests.cpp:547` is now `:552`.
  - This Backlog: *base*'s poll-loop citations were refreshed in place by the Dec 8 base sweep,
    which found the runtime loop at `RuntimeAppTests.cpp:1131`, not at `:964`; *client* `FrameRendererTests.cpp:115`
    and `:168` are now `:121` and `:175`, and `FrameRenderer.cpp:172` and `:261` are now `:182` and
    `:320`.
  - *Code sweep leftovers: apps*: `SceneViewPanelTests.cpp:41` is now `:45`,
    `PreviewDeleteCommandTests.cpp:115` is now `:108`, `DeleteTestProject.hpp:206`, `:226` and `:190`
    are now `:214`, `:234` and `:198`, `ShaderImporterTests.cpp:835` is now `:831`, and
    `RuntimeAppTests.cpp:890` is now `:891`. Its stall-loop citation `RuntimeAppTests.cpp:937` points at
    no loop; the runtime's stall probe starts at `:1089`.
  **Fired Dec 10** ([[2026-12-10 09-07 Auto Run]]): checked against #259 and #260.
  [[Content Pipeline - Design]] `EditorApp.cpp:572` is now `:577`, moved by #260. [[Editor - Design]]
  § *Multi-select* cites the payload at `HierarchyPanel.cpp:22`; it is `:21` now and was `:20` at
  `b932722`, so that one predates both commits.
  **Fired Dec 23** ([[2026-12-23 09-09 Auto Run]]): #284 to #302 changed what many older citations
  point at, and the report counts them by kind of note. One is past the end of its file: [[Renderer - Design]]
  § *Uploads: dropping a copy* cites `GlRenderDevice.cpp:672` for the fence check, which is at `:572`.
  **Fired Dec 24** ([[2026-12-24 09-10 Auto Run]]): #303 to #306 moved these in design notes.
  - [[Cinematics - Design]]: `Camera.hpp:26` and `:30` are now `:46` and `:49`.
  - [[Editor - Design]]: `DeleteAssetsCommand.cpp:48` is now `:55`, `Project.hpp:30` is now `:32`, and
    `EditorApp.cpp:212` and `:303` are now `:236` and `:317`.
  - [[Content Pipeline - Design]]: `EditorApp.cpp:572`, listed above as `:577`, is now `:677`.
  **Fired Dec 25** ([[2026-12-25 09-10 Auto Run]]): #307 to #310 moved more lines. These are at
  `7ddeb618`, and they replace the older numbers above for the same citations.
  - [[Editor - Design]]: `GpuCopies.cpp:207` and `:251` are now `:211` and `:262`, and `EditorApp.cpp:212`
    and `:303` are now `:261` and `:346`.
  - [[Content Pipeline - Design]]: `EditorApp.cpp:572` is now `:706`, `PlaceModelCommand.cpp:37` is `:38`,
    `HierarchyPanel.cpp:423` is `:442`, `InspectorPanel.cpp:265-277` is `:340-349`,
    `AssetBrowserPanel.cpp:270` and `:261-267` are `:296` and `:299-303`, and `EditorSnapshot.cpp:231`,
    `:268` and `:292` are `:292`, `:329` and `:353`.
  - [[Renderer - Design]]: the fence check cited at `GlRenderDevice.cpp:672` is at `:602`. The file is now
    longer than 672 lines, so the checker no longer reports this one, and it is still wrong.
  - [[Known Issues]]: `SaveSceneCommand.cpp:26-27` is now `:52-53`, and `EditorApp.cpp:165-169` is now
    `:192-199`.
  **Fired Dec 28** ([[2026-12-28 09-10 Auto Run]]): #311 moved lines in `Scene.cpp`. These were already
  wrong before it, and the numbers are at `04e6d697`.
  - [[Events - Design]]: `Scene.cpp:602` (the publish check) is now `:617-622`, `Scene.cpp:610` (the barrier
    check) is now `:625-630`, `Scene.hpp:139` (`publish`) is now `:165`, and `App.cpp:113` (App constructs
    its Scene) is now `:37`.
  - This Backlog, *No object owns one simulation session*: `Scene.cpp:496` (the second stream build) is
    now `:585`.
- #prio/low · **Seven design notes describe code that has moved on**: Found by the freshness check on
  Dec 23, 2026 ([[2026-12-23 09-09 Auto Run]]), at engine `f72604ea`, when it named five notes. The
  check on Dec 24 ([[2026-12-24 09-10 Auto Run]]), at `78e2fb22`, added three items, and the check on
  Dec 25 ([[2026-12-25 09-10 Auto Run]]), at `7ddeb618`, added the last four. The design is right in
  each; only the description is old. **Trigger:** the next `/weekly-review` (Dec 26-27), or the next
  edit of the section.
  - [[Window - Design]] § *Decided*, *A window with no context*: it says the default stays `Native`
    until the null device's card has `Client::start` pass the choice. S13-T6 (#286) did that
    (`engine/client/src/Client.cpp:34`).
  - [[Lighting - Design]] § *The image as built*: `ViewTargets::resizeWindowTarget` is now
    `updateWindowTarget`, which also takes the anti-aliasing setting (S14-T15, #298).
  - [[Renderer - Design]] § *Decided*, *The material file*, and § *The material file*: they say
    `MATERIAL_KIND` is version 1 and that the emissive texture comes last. It is version 2, and
    `specular` comes last (#268, Dec 12), as [[Lighting - Design]] already says.
  - [[Renderer - Design]] § *The shape and grid passes as built*: the shape pass now has a second,
    see-through triangle pipeline (S14-T3, #288). § *The frame packet*'s table lacks the camera path
    lists. Only [[Cinematics - Design]] has both.
  - [[Renderer - Design]] § *Build notes*, *One main camera per scene*: a tie is settled by the tree-order
    walk, not through `getChildren` (S14-T9, #294).
  - [[Resources - Design]] § *Reference fields* (*The editor's load as built*) and [[Editor - Design]]
    § *Decided*, *A created startup scene is loaded back*: both still give the created scene a
    triangle, which S14-T20 (#293) removed.
  - [[Project - Design]] § *Settings in the manifest*: it says the ids are parsed by one private
    `Project::parseResourceId`. S14-T22 (#304) moved it to a free function in
    `apps/editor/src/project/ResourceIdText.hpp`, which `RememberedScenes` also calls.
  - [[Project - Design]] § *Open questions*, *Where per-user settings live*: it names only
    `layout.ini`. The last opened scene and each scene's camera are in `editorSettings/scenes.toml`
    since S14-T22 (#304), and § *The manifest* still sends the reader to this question for them.
  - [[Content Pipeline - Design]] § *Deleting an asset*, *Refused*: the list lacks the startup scene
    and a folder that holds it (`DeletesStartupScene`, S14-T21, #303). Only [[Editor - Design]] has it.
  - [[Content Pipeline - Design]] § *The browser panel*: it says the selection belongs to main and is
    not a command. Since S14-T12 (#308) the panel also sends the selected assets through
    `SelectAssetsCommand`, and selecting an entity clears the browser's selection.
  - [[Editor - Design]] § *The editor snapshot*: the list of what the snapshot holds lacks the
    selected assets, the inspected asset's row and the unsaved-assets flag (S14-T12, #308).
  - [[Resources - Design]] § *Settings assets*: it says a settings asset is edited in the inspector
    once the asset edit path exists. S14-T12 (#308) built that.
  - [[Renderer - Design]] § *The renderer's settings asset as built*: it gives `.terenderer` as
    version 4 with four shaders and a tonemap. It is version 8, with nine shaders, the tonemap and the
    anti-aliasing. This was already old before #307.
- #prio/low · **A `TE_ENSURE` case passes under `ctest` and fails when the test exe is run
  directly**: report-once is per call site through a function-local static (ADR-011 §5), and
  `catch_discover_tests` hides that by giving every Catch2 case its own process. Two
  `EventRegistryTests` cases hit the duplicate-tag site, and S5-T2 dropped the fire count from
  the second rather than leave the trap armed. That is a patch, not a fix: the next suite that
  asserts a fire twice through one site inherits the same split behaviour, and it will look
  like a flake. Options are a test-only reset hook on the report-once static, or a rule that a
  fire count is asserted at exactly one case per site. **Trigger:** the next card that adds a
  `TE_ENSURE` case, or the first developer confused by a green `ctest` and a red exe. **Kept 2026-11-24.**
- #prio/medium · **Assert the private-plumbing gates still match something**: `ci.yml`'s
  `check()` greps literals, so a rename empties the pattern and the gate passes on an empty
  search instead of failing (S4-T2). **Trigger:** a third gate, or the next rename that
  crosses one of the existing patterns.
  **Fired Oct 18:** S8-T10 (#141) added a `check` to `ci.yml`, for
  `internal::g_(componentTypeSlot|resourceTypeTag)` under `engine/core/include/`. That made four
  gates, not three: the Tracy-spelling gate (#37, Aug 8) is the fourth (`ci.yml:96-107` at
  `e59d77c`). **Re-armed Oct 24:** not picked for Sprint 09; the trigger is now one gate more than
  those four, or the next rename that crosses a pattern. All three log and slot patterns still
  match code at `e59d77c` (checked Nov 6).
- #prio/low · **Reconcile ADR-017's `main()` clause**: each executable defines `main()`
  and calls `runApp<AppType>()`; ADR-017 § *Decision* 3 instead places `main()` in a shared
  header. [[Project - Design]] § *Entry point and presentation boundary* records the
  divergence. **Trigger:** the next ADR-017 decision amendment. **Kept 2026-12-08.**

- #prio/low · **clang-tidy is never cached on the `linux-clang` legs**: with 99.76% ccache hits,
  `linux-clang Debug` and `Release` still build for 91-142 s (#148, Oct 19), because clang-tidy
  runs on every first-party TU and ccache does not cache it. Off the critical path since S8-D3:
  a PR's slowest leg is `win ASan`'s test step (203 s). The other causes of slow CI were fixed
  by S8-T21 (#143) and S8-D3 (#147) ([[B3 - Build & Testing Notes]] § *Four legs start every
  PR cold*). Found while measuring the test step for S8-D3's evidence, Oct 13, 2026.
  **Trigger:** a linux-clang leg becomes the PR's slowest leg. **Kept 2026-12-08.**
- #prio/high · **Memory-management design note**: the engine-wide map (lifetime tiers,
  per-module memory, handles-not-pointers). **Trigger:** after M5 + M6 + R1 are real.
- #prio/medium · **Point later dependency allocator hooks at the profiler**: Jolt
  (`JPH::Allocate`/`Free`/aligned + `JPH_OVERRIDE_NEW_DELETE`) and miniaudio
  (`ma_allocation_callbacks`) remain under [[ADR-013 - Profiler (Tracy-backed instrumentation)]]
  §7. GLFW's hook shipped in S7-T2 (#121); each new hook needs its own pool constant
  ([[Profiler - Design]] § *Memory pools*). **Trigger:** the first init of Jolt or miniaudio.
- #prio/low · **A comma in a test name stops the IDE from rerunning that test**: Catch2 reads a
  comma in a test filter as "or", so CLion's rerun of one test splits its name into two filters
  that match nothing, and the test silently does not run. 59 `TEST_CASE` names on `master` had a
  comma on Oct 26. Rename them, and decide whether `CONVENTIONS.md` § *Unit tests* bans the
  comma. Found in S9-T12, where it made a deterministic failure look like a race. **Trigger:**
  the next test that seems to pass and fail with no code change, or the next sweep of a test file.
  **Fired Nov 5:** the lane swept `RenderThreadTests.cpp` (#185) and `AppTests.cpp` (#191) and
  kept every name, commas included: `engine/client/tests/render/RenderThreadTests.cpp:92` and
  `engine/app/tests/AppTests.cpp:243`, `:721` and `:1026` at `e59d77c`. At `a4c65ce` the same two
  files hold six comma names: `RenderThreadTests.cpp:96`, `:186` and `AppTests.cpp:243`, `:726`,
  `:1035`, `:1292`, all six unchanged at `b932722`. **Fired again Dec 24 (S14-T24, #310):**
  CLion's *Rerun Failed Tests* ran two of the six failing editor tests, and the four it left out
  are the ones with a comma. That card added more such names.
## Ideas (unsorted)

- _drop raw ideas here; untagged until triage gives them a `#prio/…` and, when useful, a `Trigger:`_
- **A graphics settings menu for players**: in a shipped game, players pick the anti-aliasing
  (and later other quality options) in a video settings menu, as most PC games allow. Miguel's
  idea at S14-D2 (Dec 19). The setting itself is decided and lives in `.terenderer`
  ([[Renderer - Design]] § *Decided*, *Anti-aliasing is a setting*); a menu in the runtime is not
  on the [[Capability Map]], so `/triage` comes first.
- **Several renderer settings assets, one active**: create more than one `.terenderer` and pick
  which one `project.toml`'s `[settings]` names, as Unity's Graphics settings pick the active
  render pipeline asset. Miguel's idea at S12-T15 (Dec 1). It is not on the [[Capability Map]], so
  `/triage` comes first. The manifest already holds one id per system, so it needs a create
  command and UI that writes `[settings]`, not a format change; both sit beside *Design the asset
  edit path*.
- **Directional lights other than the sun light the scene**: today only the `DirectionalLight`
  whose `sun` flag is set lights anything, and any other one is drawn and edited but has no
  effect, with nothing to tell the user ([[Lighting - Design]] § *Decided: lights, the image and
  the sky*, *Which light is the sun*). Unreal, Unity and Godot all light the scene with the
  other directional lights too, and keep the sun special only for the sky and the shadows. A
  moon (E3's day and night) and a fill light for a shot are the first users. Raised at S13-T5's
  `/card-start` (Dec 14). It reverses a *Decided* row and is not on the [[Capability Map]], so
  `/triage` comes first. Those lights stay out of the local light buffer, which E2b's clusters
  cull. **Trigger:** E3's Design card.
