# Project: Design

> Living design doc. The ADR holds the decision that is hard to reverse. This doc holds the *how*.

**Module:** `apps/editor` (exe-local, not a library) · **Kind:** helper service · **Status:** editor Project and bootstrap shipped in Sprint 05; the runtime layout is decided (ADR-025 §7) and built in M6
**ADRs:** [[ADR-017 - Bootstrapping (editor manifest, fixed runtime layout)]] ·
[[ADR-006 - v2 core architecture & module layout]] §1 §4
**Sibling:** [[File Access - Design]] · **Backlog:** [[Backlog]] → `platform`

## Purpose

A project is a directory with a `project.toml` in it. `Project` is the type that reads and
writes that file, and it answers two questions: what is this project called, and where is its
root. Which physical directories the virtual filesystem overlays follows from that root by
convention, and the editor's bootstrap does that derivation
(§ *The project layout*, § *Why `Project` does not mount*).

**It belongs to the editor alone.** A shipped runtime never reads a manifest. It mounts a
fixed layout relative to its own executable, because the editor's export step already
flattened the project into that layout. This is the same seam as ADR-006 §1's "runtime
consumes only baked binary": the manifest is authoring data, and authoring is the editor's job.

### What this fixes from v1

v1 split one logical operation across two types. `Project::loadProject` took a `YAML::Node&`
that `ProjectManager` had already parsed, and `Project::saveProject` returned a node and wrote
nothing. Neither type owned load or save. Both halves lived in the caller.

The rest of the damage followed from that split:

| v1 | Where | Effect |
|---|---|---|
| The project name lived in the `.teproj` **filename**, found by scanning the directory for the extension. It was also a key **inside** the file. | `ProjectManager.cpp:41-46` | Two sources of truth. Renaming the file renamed the project. |
| `loadProject` read `config["Project Name"]` into a local and never stored it. | `ProjectManager.cpp:250-253` | `getProjectConfigs()[ProjectName]` was empty after any normal load. |
| A missing project root silently called `createDefaultProject()`. | `ProjectManager.cpp:37-40` | A typo in the path created a project instead of failing. |
| Every value was a `std::string` in an `unordered_map<ProjectConfig, std::string>`, with an enum-to-string function beside it. | `Project.hpp:31` | No type checking, and a schema change meant editing three places. |
| Paths were keyed by `pathType * 10 + appType` into an `unordered_map<int, path>`. | `Project.cpp:79` | A hand-rolled composite key where the mount table's alias plus priority already does the job. |
| Nothing returned an error. Every failure logged through `TE_LOGGER_ERROR` and carried on with a default. | throughout | The caller could not tell a loaded project from a fabricated one. |

All `path:line` refs above are at the `v1-reference` tag.

## Decided

| What | Call | Ref |
|---|---|---|
| **Audience** | Editor only. The runtime has a fixed bootstrap and never reads a manifest. | ADR-017 § *Decision* 1 |
| **Placement** | `apps/editor/src/project/`, compiled into the editor executable. Not a library. | ADR-017 § *Decision* 2 |
| **Bootstrap seam** | Each executable subclasses `App`. The editor mounts in `init()`; the runtime mounts `assets` beside its executable (ADR-025 §7). One `MountTable` belongs to the base. | ADR-017 § *Decision* 3; ADR-018 §3 |
| **Format** | `project.toml`, parsed with toml++ in its non-throwing mode. | [[Roadmap]] § *Done: the foundation chain* (M3) |
| **Filename** | Fixed. `project.toml`, never a scan for an extension. | Fixes v1's two sources of truth for the name |
| **Schema** | `name`; one `[export.<target>]` table per export target, holding its `startupScene` (a `ResourceId`); and one `[settings]` table that names each system's settings asset, keyed by the system's registration name. Only `export.client` exists so far. Changed 2026-10-12 at S8-T7 from one top-level `exportStartupScene`; `[settings]` added 2026-11-30 (S12-D2). Nothing else. | See *The manifest*; ADR-025 §7; [[Resources - Design]] § *Settings assets* |
| **Root** | Derived from the manifest's own location. Never stored inside it. | See *The manifest* |
| **Errors** | A `std::error_code`, returned: `ProjectError` for the manifest's own failures and for `exportTo`'s startup scene (S8-T7), and `FileError` passed through unchanged for file failures. No exceptions, no silent defaults. `ProjectResult` until 2026-10-09. | [[ADR-023 - Public error handling]] §2, [[File Access - Design]] § *Resolution* |
| **Load and save** | Both owned by `Project`, both through `FileAccess`. | Fixes v1's split |
| **Toolchain paths** | Not on `Project` and not in the manifest. | See *Why the CMake paths are gone* |
| **Mount authority** | Only the composition root mounts into the shared table. The one exception is `Project::exportTo`, which mounts its output folder in a private table that it drops on return (S8-T7). | See *Why `Project` does not mount* |
| **New `FileResult` values** (now `FileError`) | `AlreadyExists` and `NotEmpty`. | See *The five mutating calls* |
| **Missing parents** | `write` does not create them and returns `NotFound`. `createDirectory` does create them. | Answers [[File Access - Design]] § *Open questions* |
| **Layout** | The root holds `project.toml` and an `assets/` split into `common`, `client` and `server`. A developer's own shaders are client assets under `assets/client/`; the engine's shaders are engine assets. Changed 2026-10-10, narrowed 2026-11-30 (S12-D2); built: the editor mounts the split, and `projects/dev/assets/` holds all three. | See *The project layout*, *Engine assets* |
| **Engine assets** | They live once, in the repository's `engine/assets/`, split into `common` and `client`, and the editor reads them where they are. A development editor mounts `engine` at the repository's `engine/` folder, a path CMake supplies, so they are `engine://assets/<side>/`; a shipped editor's install step copies `assets/` and `editor/` to `<exe dir>/engine` (T5). Nothing is copied into a project. Replaces `<exe dir>/engine` as the development home. | Miguel, 2026-11-30 (S12-D2); see *Engine assets* |
| **Editor-only engine files** | Fonts and icons live in the repository's `engine/editor/`, read through the `engine` alias. They have no id, are never indexed and never ship. | Miguel, 2026-11-30 (S12-D2) |
| **Which roots a role mounts** | In the editor, derived from the root, not configured: `assets/common` at priority 0 and `assets/<side>` at 100. A runtime mounts one `assets/` beside its executable and opens the packs its boot record lists (ADR-025 §7). | See *The project layout* |
| **Creation** | The directories plus the manifest, and nothing else. No template tree is copied. | See *Why no template tree* |
| **Project launcher** | Lives inside the editor executable, not in a separate program. It will list, open and create projects; storage for its known-project list remains open. | Decided 2026-09-03; see *Open questions* |

## Design

### Where the type lives

`Project` is exe-local editor code, in `apps/editor/src/project/`. The runtime cannot link it
even by mistake, which is the strongest form of "editor only" available.

### Testing an executable

`techengine_test()` links
`TechEngine::<module>` (`cmake/techengine_test.cmake:32`), and no such target exists for an
app. An executable is not linkable either, unless it is given `ENABLE_EXPORTS`, which makes
the shipped game export its symbols to serve a test.

**So each app compiles its sources into an OBJECT library**, and both the exe and its test exe
consume the objects:

```cmake
add_library(editor_obj OBJECT src/project/Project.cpp)
add_executable(editor src/main.cpp)
target_link_libraries(editor PRIVATE editor_obj)
add_executable(TechEngineEditorTests tests/project/ProjectTests.cpp)
target_link_libraries(TechEngineEditorTests PRIVATE editor_obj Catch2::Catch2WithMain)
```

The consumers **link** the object library rather than splicing `$<TARGET_OBJECTS:>` in, because
linking carries the include directories and the dependencies through as well as the objects.
That is what shipped. See § *`techengine_app()`, as shipped*.

An object library produces no archive and can be nobody's link dependency, so `editor` stays
the leaf executable ADR-006 §1 calls it. A static library would hand out a `.lib` that
something could link against, which is the property §1 wants absent.

The alternative is listing the sources in both executables and compiling them twice. That
duplicates the source list in two places, which is the drift class ADR-008 §2 bans `GLOB` to
prevent (F6).

### `techengine_app()`, as shipped

**S5-T10, 2026-08-31, `76056402`**, in `cmake/techengine_app.cmake`. Arguments: `MAIN` (the
`.cpp` holding `main()`), `SOURCES`, `HEADERS`, `DEPS`, `LIBS` and `TESTS`. It stamps out all
three targets and appends the suite to `TE_TEST_TARGETS`, so app tests reach the coverage
wiring like any module's.

Two calls differ from `techengine_module()`:

- **The exe links the object library target** rather than splicing `$<TARGET_OBJECTS:>` in.
  Linking is what carries the include directories and `DEPS` through as well as the objects.
- **`src/` is PUBLIC** on the object library, where a module keeps it PRIVATE. An app has no
  `include/`, and its only consumers are its own exe and its own suite.

`SOURCES` is required, exactly as on `techengine_module()`. Both apps held nothing but
`main.cpp` when the card was cut, so each was given a placeholder type rather than teaching
the helper to tolerate an empty object library.

**A third tier is the standing alternative.** ADR-006 §1's executable table already composes
the editor as "app + client + core + **tooling**", but `tooling` has no row in the library
table. The ADR names a tier it never defines. `apps/editor/CMakeLists.txt:2` used to repeat the
same composition and no longer does: S5-T10 rewrote it to "app + client + core", recording that
ADR-017 created no `tooling` tier. The argument stands on the ADR alone now. When
M6's asset pipeline needs a home, defining `tooling` and moving `Project` into it is a file
move plus a CMake edit.

### The manifest

```toml
name = "Sandbox"

[export.client]
startupScene = "0x3f9a2c41d07e88b5"   # the client game's first scene

[settings]
renderer = "0x9d01e6a2b4c7f315"       # a system's registration name, then its settings asset
```

**`name`, one table per export target and the `[settings]` table, and that is the whole
schema.** `[settings]` is § *Settings in the manifest*. Each
`[export.<target>]` table holds that program's startup scene, which the export copies into the
boot record ([[Resources - Design]] § *Export targets*). Only `export.client` exists so far. The
scene was one top-level `startupScene` from 2026-10-10, renamed `exportStartupScene` at S8-T6,
and split per target at S8-T7 on 2026-10-12, because a client may start in a menu while a server
starts in the world. It names the scene a shipped program boots into, not the scene the editor
has open; it changes only when the export setting does. The scene
the editor reopens is per-user state, not this key: it is in `editorSettings/scenes.toml`
([[Editor - Design]] § *Which scene the editor opens*). The rest of this
paragraph is the original 2026-09-04 reasoning for `name` alone. Decided 2026-09-04, when § *The project layout*
made the directories a convention. `shaderDir` and `assetDirs` were dropped the same day: once
the bootstrap derives every root from the project root, a manifest key naming those directories
is configuration nothing varies, and half-convention is worse than either extreme. The asset
registry did not land here: it is the editor's id index, built from file headers.

**The manifest holds no paths at all**, which removes a whole class of validation. There is no
absolute path to reject and no `..` segment to catch, because the only path the type handles is
the root it derives.

**The root is not in the file.** It is the parent directory of the `project.toml` that was
loaded. A file that stores its own location is wrong the moment the directory is moved or
copied, and v1 stored exactly that as `ProjectConfig::ProjectPath`.

**So why keep a manifest.** Its presence is what marks a directory as a project root, it is
the one home for the name, and it is where M6's scene binding and asset registry land. A
launcher scanning for projects looks for this file.

**The overlay is still what makes the split work.** v1 kept the same three trees but reached
them through a composite integer key, `pathType * 10 + appType` (`Project.cpp:79` @
`v1-reference`). In v2 the two roots a role selects sit under **one** alias at descending
priority, so the read path's existence walk does the shadowing for free and no caller builds a
key.

### The project layout

**A created project is a manifest and a three-way `assets/` split. Nothing is copied into it.**

```mermaid
flowchart TD
  project["MyGame/"] --> manifest["project.toml"] & assets["assets/"]
  assets --> common["common/"] & client["client/"] & server["server/"]
```

Creation writes those directories and the manifest, then stops. Decided 2026-09-04.

**Why the split lands before the server does.** ADR-006 §2 already decides that a dedicated
server is `app + core` plus `net` and links no `client`, and `SimulationContext.hpp:10` ships
`Role::Client · ListenServer · DedicatedServer`. The layout is where that seam meets the disk.
Deciding it later is cheap in plumbing and expensive in people: `resolveExisting` probes every
entry for an alias in priority order (`engine/platform/src/files/MountTable.cpp:79-107`), so
`assets://meshes/cube.temesh` resolves wherever the file sits, but somebody still has to
classify every existing asset by hand long after its author has moved on. The split buys the
classification, not the plumbing.

**The directories are a convention, not configuration.** Every root is derived from the project
root, so the manifest names none of them: `assets/common` at priority 0 and
`assets/<side>` at 100, where the side comes from the role. That is what reduced the schema to
one key (§ *The manifest*). The names live in `EditorApp::init()`, which is the one place to
read for the whole mount set, and `Project` never holds them.

| Executable | Mounts under `assets` |
|---|---|
| The editor | `assets/common`, then `assets/client` |
| `runtime` and `runtime-server` | ADR-025 §7: one `assets/` beside the executable; the role's packs come from the boot record, not from these roots. |
| `runtime` as a listen-server | Open. It runs authoritative sim, so it may need both. |

**The editor mounts what a client mounts**, so play-in-editor sees what a shipped client sees.
It needs no view of `assets/server`. Export is a bake and package step run over the server
directory, and it produces the layout the runtime bootstrap reads (§ *Open questions*). A step
that walks a directory to produce a package does not need that directory resolvable through the
`assets` alias.

**A developer's own shaders live in `assets/client/`**, decided 2026-10-10 and narrowed to
developers' shaders on 2026-11-30 (S12-D2). A dedicated server loads no shaders, so they are
client assets like any other and ride `client.tepack`
([[ADR-025 - Content packs (.tepack and the runtime load path)]] §4). This replaced a separate
`shaders/` root and its `shaders` mount, which S8-T2 removed (#127, 2026-10-11). The engine's
own shaders are engine assets (§ *Engine assets*), so the unused
`projects/dev/assets/client/shaders/` files go with S12-T1.

### Engine assets

**Decided 2026-11-30 (S12-D2).** The engine's own assets live once, in the repository's
`engine/assets/common/` and `engine/assets/client/`, and the editor reads them in place. Its
`engine` alias mounts the repository's `engine/` folder, at an absolute path CMake supplies the
way it supplies `TE_EDITOR_DEFAULT_PROJECT_ROOT` (§ *The mount set*). A shipped editor's install
step copies `assets/` and `editor/` to `<exe dir>/engine` (T5). The alias also sees the module
sources in a development build; nothing lists them.

**Why in place, not copied.** *Reload shaders* (S12-T2) only helps if the file you edit is the
file the editor reads. A build step copying into `bin/` would serve a stale copy until the next
build, and a symlink needs Developer Mode on Windows. A copy inside each project, floated on
Nov 24, is v1's **F27** again ([[v1 Code Audit]]): even as a git-ignored cache it would be
overwritten on its next refresh, so engine work would always edit the wrong file.

**The baseline** (from memory): Unreal reads `Engine/Content` and `Engine/Shaders` in the
engine install, which is the repository in a source build. Unity keeps its pipeline shaders in
packages, cached read-only in a git-ignored `Library/PackageCache`. Godot compiles its built-in
shaders into the binary.

**A shipped game carries no engine folder.** The bake packs the engine assets its roots reach,
like any other (ADR-025 §6), so the runtime still needs no `engine` alias. How they get ids and
enter the editor's index is [[Resources - Design]] § *Engine assets in the index*.

**Editor-only files** (the editor's typeface, which is in the [[Backlog]], and later its icons) sit in `engine/editor/`, read as
`engine://editor/...`. They are plain files with no id, never indexed and never shipped.

### Settings in the manifest

**Decided 2026-11-30 (S12-D2).** `[settings]` maps a system's registration name to its
settings asset's id, written like `startupScene`: `0x` and 16 hex digits. A project may commit
its own settings asset, as Unity's render pipeline asset, Unreal's `DefaultEngine.ini` and Godot's
`project.godot` settings all are per project. By default it names the engine's own, which the
editor keeps filled with the engine's shaders (Miguel, Dec 3, S12-T6; [[Renderer - Design]] §
*Decided*). A settings asset references the engine assets it needs by id.

- **The table and each key are optional to `load`.** A value that is not an id string is
  `SchemaInvalid`. A missing entry fails where a system needs it, not here (ADR-025 §7).
- **The export copies the entries of the systems its target selects** into the boot record's
  system settings section. A selected system with no entry fails the export.
- **No code names a default id** (ADR-024 §4). `projects/dev`'s key names the engine's renderer
  settings asset, and the launcher will write that key when it creates a project.

**As built** (S12-T15, #246, Dec 1):

- **`[settings]` that is not a table, or a value that is not `0x` and 16 hex digits, is
  `SchemaInvalid`.** Every key loads, including a system this editor does not know, and `save`
  writes them all back as one table, which it leaves out while there are none. The startup scene
  and the settings parse their ids through `parseResourceId`, a free function in
  `apps/editor/src/project/ResourceIdText.hpp` since S14-T22 (#304), which `RememberedScenes` also
  calls.
- **An export target lists the systems it selects** (`ExportTargetSides::settingsSystems` in
  `Project.cpp`); the client target lists `renderer`. Each one needs an entry (`NoSystemSettings`),
  an indexed asset (`UnknownSystemSettings`), and a side the target ships
  (`SystemSettingsNotInTarget`, as the startup scene's `StartupSceneNotInTarget`). All three fail
  before any folder is claimed.
- **A delete refuses a settings asset `[settings]` names**, or a folder that holds it
  ([[Content Pipeline - Design]] § *Deleting an asset*). Losing it would fail every export and the
  runtime's start, so it cannot load as missing the way a scene's references do.

### Why no template tree

v1's `templates/project/` held **588 files**, and 7 of them were anything like a starter. The
tree fused four unrelated things into one recursive copy, so every created project carried the
engine's own content and could then drift from it.

| v1 template part | Files | Where it goes in v2 |
|---|---|---|
| Vendored GLM, `Find*.cmake` | 538 | The scripting rung's toolchain. See § *Why the CMake paths are gone*. |
| Engine shaders | 36 | Engine assets in the repository's `engine/assets/client/`, read in place through the `engine` alias (§ *Engine assets*), never copied into a project. Fixes [[v1 Code Audit]] **F27**. A shipped build gets the ones it references through the bake (ADR-025 §6). |
| `.idea/` IDE config | 7 | Nowhere. An engine does not author a user's IDE state. |
| Default material, cube mesh | 2 | The `engine` mount, as editor defaults. |
| Script scaffold, UI yaml | 5 | The scripting rung, when it has a card. |

**`cache/` gets no directory yet.** It is a deferred mount-set row (§ *The mount set*) with no
settled definition. `resources/` was retired on 2026-10-10: the bake writes packs to an export
directory, and a shipped game keeps them in `assets/` (ADR-025 §7).

**This is what `projects/dev/` commits at S5-T5**, and what the project launcher later writes
([[Backlog]] → *editor & tooling*).

### Two bootstraps

The editor starts with a project root, mounts it, reads `project.toml` for the name,
then derives the remaining mounts from the root by convention. `RuntimeApp::init()` mounts
one `assets` alias at `<folder>/assets`, where `main` passes `<exe dir>/Dev` until the export
command settles the layout (S8-T9, [[Resources - Design]] § *The runtime's startup load*).
`App` owns the shared `MountTable`, `FileAccess`, Clock, JobSystem and simulation
runner. [[Simulation Thread - Design]] owns the loop and hook lifecycle.

### The `App` base class

`App` owns the mount table, so `EditorApp::init()` mounts into the one used throughout
execution. There is no second table. `EditorApp` is the only subclass that knows
`Project`; the base and runtime do not link it.

S5-T11 initially shipped four pure hooks, but #81 supplied the optional defaults and
separate main/simulation hooks. `init()` is the only pure virtual now. ADR-018 partially
supersedes ADR-017's single-loop/four-hook restriction, and ADR-019 fixes the simulation
context and publication shape. [[Simulation Thread - Design]] § *Lifecycle* lists the
current hooks and their owning threads; `App.hpp` is the code source.

### Entry point and presentation boundary

Each executable's own `main.cpp` constructs its App subclass and calls `run()`.
ADR-017 § *Decision* 3 instead specifies a shared `EntryPoint.hpp` defining
`main()`; that clause did not ship and remains a decision reconciliation on
[[Backlog]]. No `main()` is compiled into the `app` library.

The old `update(FrameContext)` hook is gone. Simulation runs the systems that
`configureSimulation()` scheduled, then calls `publishFrame(scene, simulation)`
([[Simulation Thread - Design]] § *Lifecycle*);
rendering consumes the frame packets it moves in and owns every GL call under ADR-015 §2 and
ADR-019.
The alternative mount seams remain in ADR-017 § *Alternatives*.

### The mount set

`EditorApp::init()` runs three steps, because the manifest is itself a file that has to be
read through the VFS.

1. **Bootstrap.** Mount alias `project` at the root taken from `argv`, and `engine` at the
   repository's `engine/` folder, the absolute `TE_EDITOR_ENGINE_ROOT` that CMake supplies
   (§ *Engine assets*; built by S12-T13, #243, Dec 1). The root is known before anything is
   parsed, so this needs no manifest.
   With no argument the editor opens the absolute `${PROJECT_SOURCE_DIR}/projects/dev` path
   supplied by CMake through `TE_EDITOR_DEFAULT_PROJECT_ROOT`, public on `te_editor_objects`
   so the editor's tests get it too (`apps/editor/CMakeLists.txt:231-232`, `apps/editor/src/main.cpp:9`). An explicit argument still
   wins; relative arguments resolve from the working directory.
2. **Read.** `Project::load` reads `project://project.toml` through the base class's
   `FileAccess`. No disk path leaves `platform`.
3. **Project mounts.** Derive the three roots from `project.root()` and add them to the same
   table (§ *The project layout*). A mount added after the `EngineContext` is built is still
   visible through it, which [[File Access - Design]] § *Wiring* pins with a Catch2 case.

S5-B1 uses a configure-time path because this is a development testbed default, which the
launcher replaces ([[Backlog]] → *editor & tooling*); the runtime receives no source path.
Walking upward from `executablePath()` was rejected because an out-of-tree build need not
have the checkout among its ancestors. Moving the checkout requires reconfiguring and
rebuilding the editor. Merged 2026-09-05 as `4512024d` (#73). The PR's Windows/Linux build
and sanitizer checks succeeded; CLion launch and explicit-argument checks were not recorded.

The v1 set, at `ProjectManager.cpp:262-271` @ `v1-reference`, maps onto this as follows.

| v1 alias | v2 alias | Physical root | Rung |
|---|---|---|---|
| `editorAssets://` | `engine` | The repository's `engine/` in a development editor, `executablePath()/engine` in a shipped one (S12-D2, 2026-11-30; § *Engine assets*). The development path landed with S12-T13 (#243, Dec 1); the shipped one waits for T5. It was `executablePath()/engine` from S8-T2 (#127, 2026-10-11), so `assets/` beside the executables holds only packs, and `executablePath()/assets` before that. | M3 |
| `editorAssetsClient://` | `assets` | `<root>/assets/common` at priority 0, `<root>/assets/<side>` at 100 | M3 |
| (none) | `shaders` | `<root>/shaders` | M3; retired 2026-10-10, removed at S8-T2 (#127) |
| (none) | `project` | The root itself, for the manifest | M3 |
| `projectResources://` | `resources` | The bake output directory | Retired 2026-10-10: packs live in `assets/` beside the runtime (ADR-025 §7) |
| `projectCache://` | `cache` | The build and import cache | Deferred to the scripting rung |

`cache` is deferred rather than dropped, and what it means is itself open
(§ *Open questions*). Mounting a directory nothing reads is how v1 ended up with a mount set
nobody could explain.

### Why `Project` does not mount

`Project` reaches the mount table for **reading**, through the `const FileAccess&` that
`load` takes. It never writes to it, and it holds no method that produces a mount list either.

**The reason is legibility, not thread safety, and the distinction matters.**
[[File Access - Design]] § *Threading* constrains **when** mounting happens, not **who** does
it: everything mounts before the loop starts, so the table is frozen for every concurrent
reader. A `Project` that mounted during `EditorApp::init()` would satisfy that perfectly well.

What it would cost is the single place to read. `EditorApp::init()` assembles the whole mount
set in a few explicit `mount()` calls, and a reader sees all of it there. A `mountInto()` on
`Project` would hide half the set one level down for one caller's benefit. The alternative
returns if a second bootstrap ever needs the same derivation, and today none does: the runtime
mounts an exported fixed layout and reads no manifest (ADR-017 § *Decision* 1).

### Two v1 defects the port must not inherit

- **The aliases are stored bare, with no `://`.** v1 wrote `mount("editorAssets://", ...)`,
  which stores the separator as part of the key so no virtual path can ever match it. S5-T2
  closed that on 2026-09-01: `mount()` now rejects an empty alias, a `/` and a `:` with three
  fatal `TE_CHECK`s, so the v1 spelling cannot reach the table at all.
- **`executablePath()`, never `current_path()`.** v1 built its runtime paths from
  `std::filesystem::current_path()` (`ProjectManager.hpp:51`), which breaks the moment the
  binary is launched from another working directory. S5-T1 shipped the replacement on
  2026-09-03, and no `current_path()` remains under `engine/` or `apps/`.

### The five mutating calls

All five land on `FileAccess` and all return a `std::error_code` in the `FileError` category. **Destinations** resolve through
`MountTable::resolveForCreate`. That is the write path, so the highest-priority mount for the
alias wins and existence is never probed ([[File Access - Design]] § *Resolution*).

**Sources resolve through `resolveExisting` instead, decided 2026-09-03 at S5-T3.** `copy`,
`move` and `rename` each name a path that must already exist. `resolveForCreate` takes the top
mount and stops, so a source held by a lower-priority mount in an overlay would resolve to a
path that is not there and return `NotFound` for a file the caller can read. Probing is the
whole reason the read path exists.

| Call | Signature | Destination exists | Missing parent |
|---|---|---|---|
| `createDirectory` | `(virtualPath)` | `AlreadyExists`, whether what is there is a directory or a file. | Created. This is the call whose job that is. |
| `remove` | `(virtualPath, bool recursive)` | not applicable | `NotFound` |
| `copy` | `(from, to)` | `AlreadyExists` | `NotFound` |
| `move` | `(from, to)` | `AlreadyExists` | `NotFound` |
| `rename` | `(virtualPath, newName)` | `AlreadyExists` | not applicable |

**`newName` is one path component, never a path.** Empty, `.`, `..`, or anything carrying `/`
or `\\` returns `InvalidPath`, checked before the source is resolved. Decided at S5-T3 on
2026-09-03: accepting a separator would turn `rename` into a `move` that skips the
destination's mount resolution.

**`move` and `rename` are one syscall and two call sites.** `rename` takes a bare leaf name
with no separator in it, and fails validation if it contains one. `move` takes a full
destination virtual path, which may sit under a different alias. Keeping both means neither
call site has to rebuild a path just to change a name.

**`remove` takes a `recursive` flag, mirroring `list`.** A non-recursive `remove` on a
directory that still has contents returns `NotEmpty`. Recursive delete is not the default,
because in an editor the call is usually reached from a user clicking a folder.

**Two new `FileResult` values, not one** (`FileError` since #124). `AlreadyExists` was agreed. `NotEmpty` follows the
same rule and is flagged here because it was not: the enum exists so a caller can *act* on the
answer, and "retry with `recursive`" is an action a collapsed `IoError` takes away. This is
the same argument that made `NoMount` and `NotFound` separate values.

### Missing parent directories

[[File Access - Design]] § *Open questions* asked whether `write` should create missing parent
directories, and left it to be decided alongside `createDirectory`. It is decided here.

**`write` does not create them, and stops returning `IoError` when they are missing.** It
checks the parent before opening the stream and returns `NotFound`. On the write path
`NotFound` is unambiguous, because `write` creates its target file and so has no other reason
to report something missing.

The reasoning is that a strict `write` fails loudly on a typo'd path instead of quietly
building a directory tree nobody asked for. Once `createDirectory` exists, a caller who does
want the tree has a one-line way to say so, and the intent is visible at the call site.

### Load and save

```cpp
enum class ProjectError : std::uint8_t { ParseFailed = 1, SchemaInvalid };   // + a category

class Project {
public:
    std::error_code load(const FileAccess& files, std::string_view manifestPath);
    std::error_code save(FileAccess& files, std::string_view manifestPath) const;

    const std::filesystem::path& root() const;
    const std::string& name() const;
};
```

`Project` owns both halves. Neither hands a half-parsed document back to a caller, which is
the v1 shape this replaces.

`load` writes `m_root` and `m_name` last, on the success path only, so a failed load leaves
the object as it was. It was a `static` with an out-param, matching `FileAccess`'s shape,
until S5-T5 (#71) made it a member so `EditorApp` can hold the loaded `Project` directly.

**toml++ must be used in its non-throwing form**, and that is a build setting rather than a
call choice. `TOML_EXCEPTIONS` defaults to 1 whenever the compiler has exceptions, and in that
mode `toml::parse_result` is a plain **alias for `toml::table`**, so a failure check against
it compiles, never fires, and `parse()` throws instead. Wired at S5-T4 on 2026-09-04 as
`TechEngine::tomlplusplus` in `cmake/deps.cmake`, an INTERFACE wrapper carrying
`TOML_EXCEPTIONS=0`. Consumers link the wrapper, never the upstream target.

**The failures are distinguishable on purpose.** A file failure comes back as the
`FileError` that `FileAccess` reported, unchanged: `NotFound` for a missing manifest,
`InvalidPath` for a `manifestPath` the mount table refuses, and the same codes from `save`.
Until 2026-10-09 these were folded into `ReadFailed` and `WriteFailed`. `ParseFailed` means the
bytes are not TOML. `SchemaInvalid` means it is valid TOML with `name` missing or not a
string, or with an `export.client.startupScene` or a `[settings]` value that is not a string
of `0x` and 16 hex digits. An
editor reports each of these very differently.

**`export.client.startupScene` is optional** (S8-T6, #131, 2026-10-12; moved under
`[export.client]` at S8-T7). An absent key loads as a null
`ResourceId`, so `Project` holds no `std::optional`; `save` omits the key while it is null and
otherwise writes `0x` and 16 zero-padded hex digits. A TOML integer cannot hold every id, which
is why the value is a string. `load` commits the root, the name and the id together, on
success only.

**An empty file is not a parse error.** It is valid TOML and parses to an empty table, so it
lands on `SchemaInvalid` for the missing `name`.

### Why the CMake paths are gone

v1's `ProjectManager` carried four toolchain fields. Their only consumer was `ScriptsCompiler`
(`ScriptsCompiler.cpp:38-64` @ `v1-reference`), which shelled out to CMake to build the
project's gameplay scripts.

They do not come back, and the state they were in is most of the argument:

- `m_cmakePath` was hardcoded to `"C:/Program Files/CMake/bin/cmake.exe"`, quotes included, at
  `ProjectManager.hpp:35`. That is one machine's install path compiled into the editor.
- `m_techEngineClientLibPath` and `m_techEngineServerLibPath` were declared and **never
  assigned** anywhere in the file.
- `getCmakeListPath()` ignored the field it named and returned `m_assetsPath`
  (`ProjectManager.cpp:190`). The field stayed empty.

Only `getCmakeBuildPath()` did real work, and it derived its answer from the cache directory
rather than storing anything.

**The split that replaces them.** A build directory is derivable from the root, so it is
computed where it is needed. A `cmake.exe` location is per-machine user configuration, not
project data, and it must not ship inside a file that travels with the project. Both belong to
the scripting rung, and neither belongs in `project.toml`, which [[Roadmap]] `Roadmap.md:112`
pins to root, name, shader dir and asset dirs.

## Open questions

- **Where per-user settings live.** The future launcher needs a known-project list;
  its storage location is undecided. The `cmake.exe` path also needs a home that is not
  `project.toml` and is not committed. Owner: the editor UI and scripting rungs. The editor's
  panel layout is answered at product level: a git-ignored file inside the project, one per
  user ([[Editor - Brief]], 2026-10-25). It is `<project>/editorSettings/layout.ini`, in a
  git-ignored folder that holds only per-user editor settings (ADR-027 §6). Since S14-T22 (#304)
  `scenes.toml` beside it holds the last opened scene and each scene's camera. The folder may also suit
  the `cmake.exe` path.
- **Creating a project.** **What** it writes is decided in § *The project layout*.
  The editor's project launcher will write it ([[Backlog]] → *editor & tooling*);
  the UI is not built yet. `projects/dev/` is committed by hand until then.
- **What a listen-server mounts.** ADR-006 §2 makes a listen-server the `runtime` client also
  running authoritative sim, so it may need `assets/server` as well as `assets/client`.
  `Role::ListenServer` ships in `SimulationContext.hpp:10` and nothing maps it to roots yet. Owner:
  netcode.
- **What `cache/` is, and where it lives.** It is not created today. Exporting a project and
  what the runtime mounts were answered on 2026-10-10 by ADR-025 §6-§7, and `resources/` was
  retired with them. Two constraints are already set. Editor content is **not** project data and has a home
  in the `engine` alias, off `executablePath()`. And a cache must hold only regenerable output
  that is safe to delete: v1 broke that by keeping vendored GLM and `Find*.cmake` under
  `cache/`, so emptying it broke the project. Owner: the scripting rung.
- **Authoring a server-only asset.** The editor mounts no `assets/server`, so nothing in its UI
  can create or edit one. Whether that matters depends on what a server-only asset turns out to
  be, which netcode decides.
- **Reloading.** Editing `project.toml` while the editor runs does nothing today. It needs the
  file watching that [[File Access - Design]] § *Open questions* already defers.

## Consequences

- **S5-T5's `done:` clause was reworded on 2026-08-31**, on [[Sprint Board]] and in the sprint
  note. It had read "the runtime loads it by default". With the manifest editor-only,
  `projects/dev/` is the editor's testbed; the runtime's fixed exported layout is M6 work.
- **S5-T5 committed the layout**, not just the mount set. `projects/dev/` got the
  three-way `assets/` split and `shaders/`, and `EditorApp::init()` derives its three roots
  from `project.root()` rather than mounting what the manifest names. The card's `done:` clause
  was reworded for both on 2026-09-04.
- **S5-T2 becomes a hard prerequisite of the mount port**, not just an ordering preference.
  The v1 alias spelling carries the defect in. **Closed 2026-09-01.**
- **`FileResult` gained two values** at S5-T3 on 2026-09-03, and [[File Access - Design]]
  records them with the shipped mutating surface. Its const-access question remains on
  [[Backlog]] → `platform`.
- **`run()` became the `App` base class**, so both `main()` files and the composition
  root changed shape in S5-T5.
- **The editor moved into the app lifecycle**, which partially supersedes ADR-006 §1's editor
  row. Rowed in [[ADR Index]] § *Partial supersessions*. That row's clause fixes
  [[v1 Code Audit]] **F14**, so ADR-017 § *Consequences* carries why the reversal is safe and
  what it costs.
- **`techengine_app()` shipped at S5-T10** for both executables and their tests.

## References

- [[File Access - Design]]: the VFS this sits on. § *Resolution*, § *The write surface*,
  § *What counts as a valid path*.
- [[ADR-017 - Bootstrapping (editor manifest, fixed runtime layout)]]: the three decisions
  this note builds the *how* for, plus the alternatives and the reversal triggers.
- [[ADR-006 - v2 core architecture & module layout]] §1 (module and executable graph, and the
  undefined `tooling` tier) · §4 (composition root and `EngineContext`)
- v1 prior art at the `v1-reference` tag: `runtime/editor/src/project/Project.cpp` ·
  `runtime/editor/src/project/ProjectManager.cpp` ·
  `runtime/editor/src/scripting/ScriptsCompiler.cpp`
- Code: `apps/editor/src/project/` for the type, `apps/editor/src/EditorApp.cpp:102-109`
  for the mount set, and `engine/app/include/TechEngine/app/App.hpp` for shared ownership.
  The demo mount it replaced is gone since #65.
