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

### D19: The light culling test can pass without testing anything

The `[gpu]` case that compares the culled image with one that has every light's bit set builds its second
shader in `makeUnculledForward`, which replaces only the **first** `getLightMask(word)` it finds
(`engine/client/tests/render/FrameRendererTests.cpp:3187` at `eb58ebbb`). Since `S15-T12` the forward shader
calls it twice: in `lightSurface`, the lit loop, and in `countShownLights`, which the *Shaded lights* view
uses (`engine/assets/client/shaders/forward/Forward.frag.glsl:168` and `:202`). Found by `S15-T12`'s
`/card-review` (#326).

**Not reached today** (checked Jan 1): `lightSurface` comes first in the file, so the right call is replaced.

**Silent because** with the order reversed, the test would compare two culled images, which are always the
same, and it would pass whatever the culling drops.

**Fix:** replace every `getLightMask(word)` in the fragment stage.

**Trigger:** the next change to `makeUnculledForward` or to the order of the functions in `Forward.frag.glsl`.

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
