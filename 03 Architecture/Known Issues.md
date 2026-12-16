# 🐞 Known Issues

Defects that are **found, diagnosed, and latent**: nothing misbehaves today, but it will,
and it will do so **silently**. Sibling of [[v1 Code Audit]], pointed at v2.

## What belongs here

Two tests, both required:

1. **Nothing is currently misbehaving.** If something is broken *now* (a wrong output, a
   dead code path, a failing check) that is a **bug**, and a bug is a **card on the
   [[Sprint Board]] this sprint**, not an entry here ([[Planning Workflow - Artifact Gate]] →
   *Task attributes*).
2. **It would fail silently.** A defect that announces itself (build error, failed test,
   visibly wrong output) needs no list: fix it or forget it. The entries worth keeping are
   the ones where the first symptom is *shipping the wrong thing*.

Not a backlog. A [[Backlog]] entry is a **want**; an entry here is a **known wrong**.

## How it works

- **`D<n>`, numbered, never reused.** Code can cite `TODO(D<n>)`
  (`CONVENTIONS.md` → *Comments*).
  Cards die and their IDs go stale: `TODO(S2-T9)` already points at a descoped card. A
  defect ID doesn't.
- **No schedule, by design.** An entry becomes work three ways, and none of them is a date:
  it **blocks** planned work (ordered before it) · it **touches a file** planned work touches
  (fixed in that PR, no card, this is what the `Trigger:` lines mean) · or its condition
  **fires**, and it graduates to a **bug card** and is deleted from here.
- **Read at `/sprint-plan`**, one question: *does any of this block or touch what we're
  planning?*
- **Exit is a commit.** Deleted when fixed, no tombstone, same rule as the [[Backlog]].
- **3+ sprints untouched ⇒ decide.** Card it or delete it. Without that the file only grows,
  and a list nobody empties is one nobody reads.

---

### D16: A save drops a component block whose tag is not registered

`SceneAsset::read` skips a block whose tag the registry does not know, logs a warning, and still
returns success (`engine/core/src/scene/SceneAsset.cpp:159-163` at `b6f70cba`). `write` walks only
the registered types (`:65-67`), so the next save rewrites the file without that block
(`apps/editor/src/edit/project/SaveSceneCommand.cpp:26-27`).
[[ADR-024 - Resources (64-bit ids, value handles, async loads)]] §8 says such a block passes
through a save unchanged, and that half was never built. Found by
[[2026-12-16 TechEngine Code and Architecture Review#R01 Scene round-trip|Review R01]], from the
source, not reproduced.

**Not reached today** (checked Dec 16): the editor and the runtime register the same components
(`apps/editor/src/EditorApp.cpp:165-169`, `apps/runtime/src/RuntimeApp.cpp:49-53`), each tag is a
fixed type name such as `TechEngine::Camera`, and `projects/dev` holds one scene. A registered
block whose payload does not match its length is skipped and lost on save too, but ADR-024 §8
accepts that one.

**Silent because** the load succeeds, the scene looks whole apart from one missing component,
and the save that destroys the data reports success. The only sign is one warning in the
console at load.

**Fix:** not decided. The read could keep each unknown block as bytes beside its entity, which
must survive the row renumbering a save does, or the editor could refuse to save over a file
whose read skipped a block. Choosing is a small design decision, with no ADR expected (Miguel,
Dec 16).

**Trigger:** the first component type removed or renamed; the first component that a project
or a script registers on its own (E11); or a scene saved by a build that registers a component
this one does not, such as a `Startup.tescene` carried uncommitted from S13-T14's `SkyLight`
branch to a branch without it.

### D13: A dependency added after an upload never reaches render

An upload carries the dependency slots its entry held when it turned Ready
(`engine/core/src/resources/ResourceCache.cpp:490` at `8f2a444`). `addDependency` appends to the
entry's list later (`:142`) and records no new upload, so render's copy keeps the old list. Found
by S11-T6's `/card-review` (#213).

**Not reached today** (checked Nov 17): every caller adds to the scene's handle
(`SceneAsset.cpp`, `MaterialSlotRebuild.cpp`, `PlaceModelCommand.cpp`, `InspectorCommands.cpp`),
and a scene is not a marked type.

**Silent because** a material's handler finds its textures through those slots (S11-T8), so a
texture added this way would simply not be bound, and the material would draw without it.

**Fix:** not decided. `addDependency` on a marked type could record a fresh upload, or refuse.

**Trigger:** the first `addDependency` call whose holder is a `Mesh`, `Texture` or `Material`.

### D12: Two processes in one working directory share one session log

`initLogging()` opens `logs/techengine.log`, a path relative to the working directory, and
truncates it (`engine/base/src/diagnostics/Log.cpp:28`, `:257` at `f932dd21`). A second process
started in the same directory truncates the first one's log and then writes into it beside it.
Found when parallel `ctest` turned it into a Windows failure (#205): every `App::run()` case of
one test exe writes that file at once, and only the diagnostics case, now in its own folder,
checks its contents.

**Silent because** nothing reads the session log except a person after something went wrong,
which is when a clobbered log costs the most.

**Fix:** not decided. A per-process or per-role file name is one option.

**Not reached by *File, Run* today** (checked Nov 14): it starts the exported runtime in
`<editor executable folder>/<project name>/` (`apps/editor/src/EditorApp.cpp:101`, `:461`,
`apps/editor/src/main.cpp`), which is not the editor's working directory in any normal launch,
and it stays disabled until that runtime exits. Two editors launched from one folder do reach it.

**Trigger:** any change that starts a second engine process or moves the runtime's working
directory, or a card that reads the session log back.

### D11: A flat `.hdr` cut short after its header imports as a black sky

A Radiance file whose pixel data is missing or cut short, and stored flat rather than
run-length encoded, decodes without an error: stb_image fills the missing pixels with zeros
and returns the image. *Import image...* then writes a valid `RGB9E5` texture that is partly
or wholly black. Logged in #203's description, not fixed.

**Silent because the file is valid.** Every check after the decode passes, the texture loads,
and nothing in the editor draws a sky until R1.

`apps/editor/src/assets/import/ImageDecoder.cpp:70-74` at `25c93a4b`.

**Fix:** not decided. The decoder could compare the bytes a flat image needs against the bytes
after the header before calling stb_image.

**Trigger:** R1's sky card, the first code that draws the image, or the next change to
`ImageDecoder`.

### D9: An editor destroyed during an import races the import's log lines

`EditorApp::~EditorApp()` waits for running imports, but the destructor has already rewritten
the object's vptr when the wait starts. A job that logs meanwhile wakes main through the console,
a virtual call on the app, so the job's read of the vptr races the destructor's write. TSan
reported it on the Linux leg of #194, and the test that reached it was deleted instead of
fixed. `shutdown()` waits first, so it is safe.

**Silent because no normal path reaches it.** `App::run()` calls `shutdown()` whenever `init()`
completed, and an import starts only from the asset browser's menus, while the simulation runs
(the startup import went with S11-T21, #230). Only a caller
that skips `shutdown()` reaches the race: a test that bootstraps an editor and destroys it, or a
new entry point. Outside TSan it is undefined behaviour with no symptom.

`apps/editor/src/EditorApp.cpp:80-86` at `4992a1c5`.

**Fix:** not decided. The job could stop logging through the app before the app dies, or the
editor's imports could be owned by a member destroyed before the app's virtual calls end.

**TSan is the only detector, and it is off for editor tests for now.** From S11-D5's merge until
the null render device lands (designed by S12-D4 on Dec 7, card 3 of its cut for Sprint 13), a
test that bootstraps an editor is `[gpu]`, and TSan does not run `[gpu]`. A new test that
reaches this race would go unreported. That card brings 42 app cases back under TSan, so it may
be the first run to report this race.

**Trigger:** the next change to how `EditorApp` starts or stops imports, or any test that
destroys an editor without `shutdown()`. Card 1 of S12-D5's cut for Sprint 13 replaces the
import batches with a task board whose reports wake main the same way, and card 3 of that cut,
which cancels a task, carries the fix ([[2026-11 Sprint 12 - Renderer Groundwork]]).

**The trigger fired with S13-T7 (#274 `4992a1c5`, Dec 15).** The task board wakes main through the same
virtual call as the console, so a job's progress report is a second way into this race. The fix
is still S13-T9's.
