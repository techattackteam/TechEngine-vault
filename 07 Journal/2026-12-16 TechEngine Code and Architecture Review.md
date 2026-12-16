---
title: TechEngine Code and Architecture Review
date: 2026-12-16
type: engineering-review
engine_revision: "b6f70cba00e9e5cea57ab4e408d0a293ba36ea65"
vault_revision: "bfc8d834d10c5fe0e5fd8a7f2b81ed0f9b6c9815"
verification: static-review-only
---

# TechEngine Code and Architecture Review

## Review summary

**The engine's main design risk is confusing submission, completion, publication and observation.** A written file may not be indexed. A decoded mesh may depend on a failed material. A displayed scene revision may not include the last accepted edit. The remedy is to make the owner of each transition explicit.

This review covers selected editor, application, resource, serialization and renderer paths, with relevant tests and vault notes. It is not an exhaustive clone scan or a runtime verification. All scenarios below are proposed checks, not test results. The suggested routes are provisional, not sprint commitments.

**Start with authored content:** R01, R02, R03 and R04. Check R05 before relying on invalid project data being handled consistently. R06–R10 address asynchronous work. R11–R16 consolidate duplicated rules and prepare for undo. R17–R19 cover rendering correctness and cost.

Keep generational handles, simulation ownership, snapshot-based UI, the serialization visitor, immutable schedules and CPU/GPU separation. Prefer small local transition functions over a generic state-machine framework.

## Authored content and startup

### R01 Scene round-trip

**High impact · Static data-loss path · Check as a current bug.**

`SceneAsset::read` warns and skips a component with an unregistered tag but returns success. `write` enumerates registered components only. An unrelated edit followed by Save can overwrite the original scene without the skipped component.

- **Evidence:** `engine/core/src/scene/SceneAsset.cpp`, `apps/editor/src/edit/project/SaveSceneCommand.cpp`, `engine/core/tests/scene/SceneAssetTests.cpp` (unregistered-tag case).
- **Vault:** [[ADR-024 - Resources (64-bit ids, value handles, async loads)]] §8 requires preservation. [[Resources - Design]] records deferral. This differs from a malformed registered payload or a rejected file version.
- **Option:** Preserve opaque blocks with their owning entities, accounting for row remapping, or block destructive saves after a lossy read until preservation is safe.
- **Check:** Write a scene with a test component, open without its registration, rename an entity, save, then restore registration. The component must survive or the original file must remain untouched.

### R02 Closing with unobserved edits

**High impact · Timing-dependent · Verify the interleaving before filing.**

`EditorApp::mainThreadUpdate` checks the close request before `buildImGuiFrame` takes the latest snapshot. A clean displayed revision can hide an already-published dirty revision. Accepted edits may also still be queued. The next outer loop can stop without prompting.

- **Evidence:** `apps/editor/src/EditorApp.cpp` (`mainThreadUpdate`, `handleCloseRequest`, `buildImGuiFrame`), `engine/app/src/App.cpp` (`runMainThread`, `applyCommands`), `apps/editor/src/edit/project/SaveSceneCommand.cpp`.
- **Option:** Cancel the native close while the simulation acknowledges earlier edits. Stop admitting new edits during this decision. Use `Editing → Close requested → Edits settled → Confirm or close`. Save closes only on success; failure and Cancel return to editing. Reading the snapshot earlier alone does not settle pending commands.
- **Check:** Close with a dirty snapshot waiting, then with an accepted edit still queued. Neither case should discard work without confirmation. Also check save failure and Cancel.

### R03 Selection order changes world transforms

**High impact · Deterministic source trace · Check as a current bug.**

With a parent at world X = 0 and an unrotated, unit-scale child at X = 2, select the child first and then its parent. Set both world X values to 10. The child reaches 10, then moves with its parent to 20. Parent-first order instead leaves both at 10.

- **Evidence:** `apps/editor/src/ui/panels/HierarchyPanel.cpp` (`applySelectionRequests`), `apps/editor/src/edit/scene/InspectorCommands.cpp` (`SetWorldAxisCommand::apply`), `engine/core/src/components/Transform.cpp` (`setWorld`, `setLocal`).
- **Option:** Capture original world targets before any writes, then apply absolute targets parent-first. Keep this distinct from a gizmo applying a relative delta to topmost selections.
- **Check:** Extend `apps/editor/tests/edit/scene/InspectorCommandsTests.cpp` with both selection orders and a nested three-level selection. Check untouched axes and inverse records too.

### R04 Mixed export generations

**High impact · Conditional on a failed export · Check writer and reader separately.**

The runtime and packs are replaced individually. If the common pack is replaced but the client pack fails, the output can mix generations. `PackSource::open` retains IDs from `record.sides` without their side. `find` can report a missing required client asset as `AbsentForRole`.

- **Evidence:** `apps/editor/src/project/Project.cpp` (`exportTo`, `replaceRuntime`, `ExportTargetSides::ships`), `engine/core/src/assets/PackSource.cpp` (`open`, `find`).
- **Option:** Stage a complete generation before publishing it. Validate required sides at open; consider a shared build identity to catch same-ID content mismatches. A per-file atomic write is not a transaction over the export.
- **Check:** Fail the second pack write during a repeat export. The previous export should remain usable or the mixed set should be rejected. A genuinely server-only asset must remain validly absent on a client.

### R05 Cache history changes type validation

**High impact · Static control-flow difference · Check as a current bug.**

Export checks whether settings exist and ship for the target, not whether they have the expected type. A renderer settings ID pointing at a mesh hits a fatal type check on a cold load. A cache hit increments the count without checking the requested type. `ClientApp::loadRendererSettings` can then accept a successful phase; later typed resolution can still fail.

- **Evidence:** `apps/editor/src/project/Project.cpp` (`collectSystemSettings`), `engine/core/src/resources/ResourceCache.cpp` (`requestEntry`, `runLoadTask`, `resolvePayload`), `apps/clientapp/src/ClientApp.cpp`, `apps/runtime/src/RuntimeApp.cpp`.
- **Option:** Declare the expected settings type alongside the system name. Validate external data at export and return the same recoverable mismatch on cold and warm acquisitions.
- **Check:** Point settings at an existing client mesh, once referenced by the startup scene and once not. Both cases should report the same actionable error without acquiring an incompatible handle.

## Hidden state machines

### R06 Job lifetime versus notification lifetime

**Mixed finding · Separate the documented UI policy from the possible ordering defect.**

Three undismissed failures occupy all toast positions. Later successful jobs cannot begin their expiration countdown, so retained entries can grow. This behavior is deliberate in [[Editor - Design]] and `TaskListTests.cpp`. It is a policy and retention question, not automatically a bug.

Separately, `BackgroundTasks::start` exposes an entry before storing its batch ID. A fast worker could finish before assignment. If removal occurs in that interval, waiting on the invalid batch returns immediately. Verify that interleaving with actual callers before assigning a defect ID.

- **Evidence:** `apps/editor/src/edit/tasks/BackgroundTasks.cpp`, `apps/editor/src/edit/tasks/TaskList.cpp`, `engine/core/src/jobs/JobSystem.cpp`.
- **Option:** Separate execution (`Submitting → Running → Finished`, with cancellation), result (`Succeeded`, `Failed`, `Cancelled`) and notification (`Queued → Visible → Dismissed`). Keep outstanding batches independent of UI history.
- **Check:** Retain three errors and finish 100 successes. Separately force early completion and delay the job's final return; ensure dismissal cannot bypass the wait.
- **Overlap:** Check S13-T9 and D9. D9 concerns virtual callbacks during editor destruction, not the batch-publication window. Do not duplicate or expand an active card without agreement.

### R07 Import completion before indexing

**Behavior and duplication · Clarify what Done promises.**

Model and sky commands repeat name validation, task creation, progress forwarding, error handling, refresh submission and completion. Both call `finish(id, {})` even after refresh rejection. An accepted refresh may subsequently fail, keeping the old index. Retrying creation can write a suffixed duplicate.

- **Evidence:** `apps/editor/src/edit/assets/ImportModelCommand.cpp`, `ImportSkyCommand.cpp`, `RefreshAssetsCommand.cpp` in that folder; `apps/editor/tests/edit/assets/ImportSkyCommandTests.cpp` accepts Done with an empty index when no simulation runs.
- **Option:** Share orchestration, not the import algorithms. Use `Validating → Importing → Files written → Indexing → Available`. Report partial success as “files written, refresh failed” and allow an index-only retry.
- **Check:** Force both queue rejection and index rebuild failure. Retry publication without creating a second asset. Treat the workflow extraction separately from any confirmed incorrect user message.

### R08 Rejected commands leave unanswered requests

**Static failure path · Check as a current bug.**

The bounded queue returns an error when full or closed. `EditorCommands::submit` logs it and returns no result. `HierarchyPanel` can advance its selection sequence and ignore snapshots that can never acknowledge it. `AssetBrowserPanel` can keep showing “Finding the files that use it...” with Delete disabled until the user cancels.

- **Evidence:** `engine/app/src/CommandQueue.cpp`, `apps/editor/src/edit/EditorCommands.cpp`, `apps/editor/src/ui/panels/HierarchyPanel.cpp` (`sendSelection`, `adoptSnapshotSelection`), `AssetBrowserPanel.cpp` (`openDeleteDialog`, `drawDeleteDialog`).
- **Option:** Return the admission result. Enter `Pending` only after acceptance; settle it with an answer or cancellation. On rejection restore the last acknowledged selection or offer retry.
- **Check:** Fill the command queue, attempt each operation, drain the queue and publish another snapshot. Verify the UI recovers without a second selection or reopening the dialog.

### R09 Payload readiness versus dependency readiness

**Existing backlog overlap · Check the current editor paths as well.**

`publishCompletion` marks a decoded mesh Ready and can record an upload before a referenced material finishes loading. If that material fails later, the mesh can remain Ready. The phase reports only errors drained during that invocation. Scene loading checks the phase; placement and assignment inspect their direct target. Retrying against retained entries can change the result.

- **Evidence:** `engine/core/src/resources/ResourceCache.cpp`, `engine/core/src/scene/SceneAsset.cpp` (`acquireReferences`), `apps/editor/src/edit/scene/PlaceModelCommand.cpp` (`loadMeshes`), `InspectorCommands.cpp` (`SetAssetFieldCommand::apply`).
- **Overlap:** Find “A scene load does not notice a reference that was already Failed” in [[Backlog]]. Do not create a duplicate. Check whether failed editor operations retain acquisitions before validation.
- **Option:** Keep payload state, required-dependency result and GPU availability distinct. Compute success for the requested root rather than the last batch. Preserve intentional `Missing` and `AbsentForRole` policies.
- **Check:** Load a valid mesh with a malformed material, repeat while held, then attempt placement and assignment. Compare results and acquisition counts before and after refusals.

### R10 GPU replacement without a commit step

**Conditional risk · Verify reachability and whether the failure is silent.**

When creating a replacement texture fails, `uploadTexture` returns without refreshing dependent material bindings. `GpuCopies::apply` still exchanges the old copy and retires it. When the fence completes, a material may retain the old handle. Finishing consumption of a CPU payload is not the same as successfully replacing a GPU resource.

- **Evidence:** `engine/client/src/render/GpuCopies.cpp` (`apply`, `uploadTexture`, `refreshMaterialsNaming`, `retire`, `dropFinished`), `apps/editor/src/edit/assets/ReloadShadersCommand.cpp`.
- **Scope:** At review time, the editor's reload caller handled shaders, not texture replacement. Creation errors are logged. Check whether any downstream stale binding is genuinely silent before considering [[Known Issues]]. This is distinct from D13.
- **Option:** `Resident → Preparing replacement → Commit → Retire old`. On failure retain the old copy and bindings. Acknowledge payload consumption separately.
- **Check:** Inject a same-slot texture creation failure, advance past the retirement fence and inspect the original texture and every dependent binding. Repeat with a successful replacement.

## Duplicated rules and edit history

### R11 Client component and loader registration

**Already in the apps backlog at review time.**

`apps/editor/src/EditorApp.cpp` and `apps/runtime/src/RuntimeApp.cpp` repeat five component registrations, six resource loaders and five upload markings in `configureSimulation`.

- **Option:** Share client defaults in `ClientApp` or a narrowly scoped registration function. Preserve project-specific additions and keep server registration independent.
- **Check:** Compare client registrations and upload flags after adding a representative type. Update “Code sweep leftovers: apps” only if there is new evidence.

### R12 Dependency order duplicated across CPU and GPU

**Design risk · No present binding swap demonstrated.**

Loaders omit empty IDs and emit compact dependency lists. Render reconstructs their meaning by repeating the same order and null filtering. Reordering only one side can exchange bindings without changing the count.

- **Evidence:** `engine/core/src/material/Material.cpp`, `engine/core/src/mesh/Mesh.cpp`, `engine/core/src/renderer/RendererSettings.cpp` (`loadPayload`); `engine/client/src/render/GpuCopies.cpp` (`resolveTextureSlots`, `resolveMeshSlots`, `uploadRendererSettings`); `engine/assets/client/shaders/StandardSurface.glsl`.
- **Option:** Describe dependency roles once per asset, using the existing visitor pattern where suitable. Preserve duplicate references and sparse inputs. Let load, inspection and GPU binding consume that definition.
- **Check:** Exercise all 16 material texture masks, all 32 shader masks, repeated IDs and sparse mesh defaults through load and binding. D13 addresses later mutations, not this positional coupling.

### R13 Delete preview and export disagree

**Potential incorrect deletion warning · Check as a current bug.**

Delete preview only checks scenes, models, meshes and materials. Renderer settings can name five shaders. A project-owned shader referenced by project settings can therefore receive a “No other file uses it” message while export follows that dependency. A failed read of the saved open scene also bypasses collection of its live unsaved references.

- **Evidence:** `apps/editor/src/edit/assets/PreviewDeleteCommand.cpp` (`readReferences`, `apply`), `DeleteAssetsCommand.cpp`, `apps/editor/src/project/Project.cpp` (`collectReachedAssets`), `engine/core/src/renderer/RendererSettings.cpp`.
- **Option:** Share dependency enumeration, retaining specialized scene/model readers. Collect live references independently. Distinguish incomplete scans from zero users.
- **Check:** Reference a project shader from `.terenderer`, then preview deleting the shader. Separately make the saved scene unreadable while a new live reference exists. Do not confuse this with the backlog policy on exporting missing references.

### R14 Positional inspector fields

**Maintenance risk · Check existing field-description work.**

Inspector UI and commands know that transform rotation starts at field 3, scale at 7, camera main is field 4 and material slots occupy pairs. These duplicate details of the component visit order.

- **Evidence:** `apps/editor/src/ui/panels/InspectorPanel.cpp`, `apps/editor/src/edit/scene/InspectorCommands.cpp`, [[Serialization - Design]].
- **Option:** Give special editor fields semantic identities through existing metadata or typed accessors. Keep positional indices internal and do not change serialized field order casually.
- **Check:** Ensure editor actions resolve the intended property even if an unrelated editable field is inserted. Keep byte-format compatibility as a separate concern.

### R15 Repeated entity command loops

**Already partly tracked · Merge with the apps sweep.**

`HierarchyCommands.cpp`, `InspectorCommands.cpp` and `GizmoEditCommand.cpp` under `apps/editor/src/edit/scene/` repeat live-entity checks, mutation, old-value capture, record creation and dirty tracking.

- **Option:** Share the common validation and record-on-change behavior. Preserve the distinction between skipping one refused entity and rejecting an entire operation. Do not couple a small cleanup to a full undo redesign.
- **Check:** Cover invalid, dead, unchanged and partially accepted selections. Verify warnings, records and revisions. Check “Code sweep leftovers: apps” in [[Backlog]] first.

### R16 Undo needs complete user actions

**Future design constraint · Not a claim that a shipped Undo command fails.**

Changing a mesh records its previous ID but can drop customized slot overrides. A camera switch produces several records. Gizmo grouping relies on transient session state. Creation and destruction mark the scene dirty without recording equivalent inverse actions.

- **Evidence:** `apps/editor/src/edit/session/EditSession.cpp`, `EditRecord.hpp`, `apps/editor/src/edit/scene/InspectorCommands.cpp`, `HierarchyCommands.cpp`, `engine/core/src/components/MeshRenderer.cpp` (`rebuildSlots`).
- **Option:** One transaction per user action: `Begin → Capture → Apply → Commit or rollback`. Capture mesh and named overrides together. Separate history position, saved position and snapshot revision.
- **Check:** Customize Glass on mesh A, switch to mesh B without Glass, then restore A. The override must survive. Also check one undo for a camera switch, a drag and a multi-selection edit, and returning to the saved state.
- **Route:** Check the asset-edit path, undo plans, [[Editor - Design]] and [[Roadmap]] before opening any backlog entry. An architectural proposal is not an accepted decision.

## Rendering correctness and cost

### R17 A half-turn collapses an interpolated transform

**Known approximation · New boundary case to evaluate.**

At half blend, column-wise interpolation between identity and a 180° Y rotation gives a linear part with diagonal `(0, 1, 0)` in exact arithmetic. The vertex shader inverts this matrix. A spotlight can be omitted because its direction is nearly zero. Normalizing a zero axis cannot recover a direction. Main-camera blending also does not check entity continuity.

- **Evidence:** `engine/client/src/render/PacketHistory.cpp` (`blendWorld`, `interpolateScene`), `LightList.cpp`, `engine/assets/client/shaders/Forward.vert.glsl`, `engine/client/tests/render/PacketHistoryTests.cpp`.
- **Vault:** [[Renderer - Design]] already records shrink and skew as open work. [[Lighting - Design]] explicitly chose axis normalization. Add the half-turn evidence to the existing discussion; distinguish a supported visible failure from an approximation.
- **Option:** Interpolate rigid rotations with quaternions. Define fallbacks for shear, scale-sign changes and camera cuts.
- **Check:** Compare 90° and 180° midpoint blends, finite normals, spotlight count and a switch between unrelated camera entities.

### R18 Spotlight intensity and attenuation disagree

**Numerical consequence of the specified formula · Verify expected behavior.**

The intensity calculation floors the outer angle at 0.5°, but attenuation uses the original angle and floors the cosine difference at 0.001. At inner and outer angles of zero the on-axis cone term is zero. Even with inner 0° and outer 0.5°, the squared on-axis term is approximately `((1 − cos(0.5°)) / 0.001)² ≈ 0.00145`, not 1.

- **Evidence:** `engine/core/include/TechEngine/core/components/light/SpotLight.hpp`, `engine/client/src/render/LightList.cpp`, `engine/assets/client/shaders/Forward.frag.glsl` (`lightLocal`).
- **Overlap:** Check [[Lighting - Design]] and the core backlog entry “Rules across two fields of a component”. Valid narrow cones can exhibit this independently of reversed angles.
- **Option:** Derive intensity and attenuation from one validated cone. Decide the meaning of zero-width and hard edges.
- **Check:** Evaluate the whole shader formula at the center and both boundaries for zero, narrow, equal and ordinary angles. If supported inputs contradict the intended result, propose a bug rather than only a validation refactor.

### R19 Quadratic packet matching fallback

**Performance hypothesis · No measured slowdown.**

`engine/client/src/render/PacketHistory.cpp` (`interpolateWorlds`) checks the same position first, then scans the previous list when entity order differs. Reversed or heavily shifted lists can take quadratic work.

- **Option:** Only if measured, consider a reusable entity-to-index lookup that includes generation. Avoid adding steady-state allocations.
- **Check:** Profile stable, shifted and reversed packet order at several scene sizes. Compare CPU time and allocations. Reuse an existing stress-scene or profiling question if it covers this; complexity alone is not a bug.


## Integration record

This section records provenance, not live task status. Update these lines on a rerun instead of
appending a new set.

### Provenance

- **Checked on:** 2026-12-16, in an attended Claude cloud session. Static recheck only: no build,
  test or run. Every disposition below rests on reading the source on its failure path, and
  none is reproduced.
- **Engine:** `b6f70cba` on `claude/intelligent-cannon-v55lyq`, the same commit as
  `origin/master` and as this review. Shallow clone of 50 commits, no edits before or after.
- **Vault:** `8f7d501e` on `claude/intelligent-cannon-v55lyq`, one commit past this review's
  `bfc8d834`. That commit is the Dec 16 afternoon run, which added the import commands' shared
  shape to *Code sweep leftovers: apps* ([[2026-12-16 14-09 Auto Run]]). Shallow, history from
  Dec 7, and no edits before this integration.
- **Defect IDs:** the local history was too short, so the IDs were checked against GitHub's
  history of [[Known Issues]] since Nov 14. D13 to D15 were the last opened, and D14 and D15 are
  retired, so D16 was the next free ID.
- **Not touched:** the Dashboard's stamp (`14708d58`), the sprint note and the board, the
  ceremonies, and [[07 Journal]]'s index, which lists only weekly reviews and retros and has not
  been updated since Oct 24.

### Routing

- **R01:** Known Issue [[Known Issues]] D16. Nothing writes an unregistered tag today. The
  half about a registered block that does not match its length is ADR-024 §8's accepted cost, so
  it gets no action. [[Resources - Design]]'s sentence saying preservation "moved to Sprint 09"
  now points at D16.
- **R02:** part of the Backlog's *Design the editor operation lifecycle* (Dec 16). The order is
  confirmed: `handleCloseRequest` reads the previous frame's snapshot
  (`apps/editor/src/EditorApp.cpp:233-236`). The window is one main frame between an edit and its snapshot, and nobody has seen it close
  without a prompt. Save already closes only on success (`SaveSceneCommand.cpp:27-37`).
- **R03:** Current bug, from a static trace. Carded as S13-B1, 🤖 Auto, in Sprint 13's Story H
  (Miguel, Dec 16). It displaces one free afternoon sweep fire and runs before S13-T14.
- **R04:** Backlog, editor: *A failed export can leave packs from two exports*. The export
  reports its own failure, so this is not a Known Issue. Also an open question in
  [[Resources - Design]], for planning there (Dec 16).
- **R05:** carded as S13-T16, 🤖 Auto, in Sprint 13's Story J (Miguel, Dec 16), and moved out
  of the Backlog. A cold request and a warm one both end in `TE_CHECK`, at different times. Only a
  hand-edited file reaches it, and it is loud, so it is not a bug card. Its untyped-dependency
  case and export's type check stay in *Design the resource lifecycle and its dependency
  contracts*.
- **R06a (toast retention):** deliberate, by [[Editor - Design]]'s row *A finished toast closes
  itself*. No action.
- **R06b (batch ID):** real in the source
  (`apps/editor/src/edit/tasks/BackgroundTasks.cpp:20-35`), but a removal inside that window
  needs main to draw the finished entry and wait 3 seconds, or a person to dismiss it, while
  `start()` sits between `submit` and its lock. No ID. Miguel expanded S13-T9 on Dec 16 to bring
  in the `Submitting` and `Cancelling` task states, which close this window.
- **R07:** the shared shape is already in *Code sweep leftovers: apps*. The behaviour, *Done*
  after a refused refresh, is part of the Backlog's *Design the editor operation lifecycle*.
- **R08:** carded as S13-T15, 🤖 Claude, in Sprint 13's Story I (Miguel, Dec 16), and moved
  out of the Backlog. R09's entry was raised to `#prio/high` the same day.
- **R09:** merged into the core entry *A scene load does not notice a reference that was
  already Failed*, which now names the editor's placement and assignment paths. Its trigger is
  not marked fired.
- **R10:** no ticket. Only shaders are reloaded today (`ReloadShadersCommand.cpp:47`), and the
  failed create logs an error. The evidence is added to the Backlog's *Design the asset edit
  path*, the first path that will replace a texture. Distinct from D13.
- **R11:** already covered by *Code sweep leftovers: apps* (the `configureSimulation` item).
- **R12:** Backlog, client: *Loaders and render agree on dependency order only by repeating it*.
  No swap exists today.
- **R13:** Backlog, editor: *The delete warning can miss a file that uses the selection*.
- **R14:** Backlog, editor: *The editor finds some fields by their position in `visit`*. The
  camera's field belongs to *The editor keeps one flagged component per scene*.
- **R15:** already covered by *Code sweep leftovers: apps* (the guard item, `GizmoEditCommand`
  included, and the shared `SetField` loop). No action.
- **R16:** no ticket. The facts hold: `MeshRenderer::rebuildSlots` drops the overrides of slots
  the new mesh lacks (`engine/core/src/components/MeshRenderer.cpp:8-27`), and `EditRecord` has no
  create or destroy record (`apps/editor/src/edit/session/EditRecord.hpp:52`). It is a constraint
  for T8's undo design ([[Roadmap]], [[Editor - Brief]]). Since Dec 16 it is part of the
  Backlog's *Design the asset edit path*, as edit transactions and history.
- **R17:** evidence added to [[Renderer - Design]] § *Open questions*, *How a mesh's world matrix
  is interpolated*. A known approximation; no card.
- **R18:** a small design decision (Dec 16), recorded as an open question in [[Lighting - Design]].
  The arithmetic holds: outer angles under about 2.56° light their own axis at less than full
  strength.
- **R19:** a clause added to [[Renderer - Design]] § *Open questions*, *Whether instance
  interpolation moves to the GPU*, for E2b's measurement. Unmeasured; no card.

### Miguel's triage (Dec 16)

Miguel sorted the findings by the work each needs. No generic state machine framework yet.

- **Fix directly, through cards with regression tests:** R03, R05, R08, R11, R13 and R15
  (R15 without changing behaviour).
- **Small design decisions, no ADR expected:** R01, R02, R06, R07, R10, R14 and R18.
- **Proper planning:** R04, R09, R12, R16 and R17. R19 waits for a profile.
- **Three design topics,** each now a [[Backlog]] entry: the editor operation lifecycle (R02,
  R06, R07, R08), the resource lifecycle and its dependency contracts (R09, R10, R12), and edit
  transactions and history (R15, R16), folded into *Design the asset edit path*. Export and
  interpolation stay in [[Resources - Design]] and [[Renderer - Design]].
- **Explicit states where they earn it:** a close (Editing, AwaitingEdits, Confirming, Saving,
  Closing) and a task (Submitting, Running, Cancelling, Succeeded, Failed, Cancelled), with a
  notification's visibility kept apart from its task. An import gets states only if its middle
  steps can be observed, cancelled or resumed; otherwise it stays one sequence with early
  returns. The cache keeps payload state, dependency readiness, GPU synchronization and ownership
  as separate dimensions, never one enum. Undo and GPU replacement use prepare, commit or roll
  back, not states.
- **How a state machine is written** (kept in this note to explore further, not yet a
  convention, Miguel, Dec 16): an `enum class`, one owner, explicit transition functions
  that refuse an illegal transition, and tests of the transitions and the failure paths. No
  inheritance, virtual state objects, FSM library or event framework. A shared utility is
  extracted only once several built machines repeat the same structure.

### Awaiting Miguel

Proposals, not scheduled work.

- **R18 and R02** are now small design decisions: R18 in [[Lighting - Design]] § *Open
  questions*, R02 in the operation lifecycle topic.
