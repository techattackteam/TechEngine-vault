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

### D18: The GL device never reports a failed creation

`GlRenderDevice::createBuffer` and `createTexture`
(`engine/client/src/render/device/GlRenderDevice.cpp:25`, `:74` at `78e2fb22`) return an
error only for a bad description. They never ask GL whether the storage was allocated. Since
S14-T10 a failed replacement keeps the old GPU copy, but only when the handler returns an error, so on a real GPU a refused allocation would still replace a good copy with one
that has no storage. Found by S14-T10's `/card-review` (#306).

**Not reached today:** it needs the driver to refuse an allocation, such as when the GPU runs out
of memory.

**Silent because** the engine logs nothing and the upload counts as finished. The first symptom is
a wrong or missing texture, mesh or material.

**A second symptom, once the error is reported:** after a failed texture upload, render still holds
the old texture. A sampler edit then says that the pixels are unchanged, so render would keep the
old pixels although the cache holds new ones (`engine/client/src/render/GpuCopies.cpp:244` at
`2cb061c1`). Found by S14-T13's `/card-review` (#309).

**Fix** (Miguel, 2026-12-24), in one card:

- `createBuffer` and `createTexture` check `glGetError` after the storage call. On an error they
  delete the object and return an error code. They clear older errors before the call, because
  `glGetError` can return one that another call left.
- `GpuCopies` remembers that a slot's last texture upload failed, so the next sampler edit uploads
  everything.
- Tests: the null device can fail a buffer (`failNextBuffer`) and needs the same for a texture. On
  the GL device, a texture larger than the GPU's maximum size should give the error without filling
  its memory.

**What it will not catch:** a driver may delay the real allocation, so some out-of-memory cases can
still go unreported.

**Trigger:** the first report of missing textures or meshes on a GPU low on memory, or the next
change to how `GlRenderDevice` creates buffers or textures. **Fired Dec 24:** S14-T13 (#309) was such a
change. The card is `S14-T25` ([[2026-12 Sprint 14 - Camera Paths and E2 Gates]] § *Story D*).

### D17: A normal map smaller than its ORM gives wrong roughness mips

`TextureImporter::encodeWithNormalMap` scales the normal map up to the ORM's size
(`apps/editor/src/assets/import/TextureImporter.cpp:138` at `a4f3d651`), which blurs its bumps
before the lost variation is measured. The mips at and above the map's own size then rise a little,
and the ones below it rise too little. Found by S14-T23's `/card-review` (#300).

**How large:** a script with strong 8×8 bumps on a 32×32 ORM of roughness 0.39 gave 0.48 at the
map's own size, where nothing is lost, and 0.66 one mip lower, instead of 0.80. With the ivy's map
on an ORM four times larger, the error was about 0.005.

**Not reached today** (checked Dec 21): every Sponza normal map has its ORM's size.

**Silent because** the surface only looks a little too rough or too shiny at a distance, and nothing
compares it with the right value.

**Fix:** build the normal map's chain at its own size and match the two chains by level size.

**Trigger:** a model whose normal map is smaller than its ORM, or the next change to
`addLostNormalVariation`.

### D16: A save drops a component block whose tag is not registered

`SceneAsset::read` skips a block whose tag the registry does not know, logs a warning, and still
returns success (`engine/core/src/scene/SceneAsset.cpp:155-159`). `write` walks only
the registered types (`:61-63`), so the next save rewrites the file without that block
(`apps/editor/src/edit/project/SaveSceneCommand.cpp:52-53`).
[[ADR-024 - Resources (64-bit ids, value handles, async loads)]] §8 says such a block passes
through a save unchanged, and that half was never built. Found by
[[2026-12-16 TechEngine Code and Architecture Review#R01 Scene round-trip|Review R01]], from the
source, not reproduced.

**Not reached today** (checked Dec 28): the editor and the runtime register the same components
(`apps/editor/src/EditorApp.cpp:192-199`, `apps/runtime/src/RuntimeApp.cpp:54-61`), each tag is a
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
`<editor executable folder>/<project name>/` (`apps/editor/src/EditorApp.cpp:115`, `:633`,
`apps/editor/src/main.cpp`), which is not the editor's working directory in any normal launch,
and it stays disabled until that runtime exits. Two editors launched from one folder do reach it.

**Trigger:** any change that starts a second engine process or moves the runtime's working
directory, or a card that reads the session log back.
