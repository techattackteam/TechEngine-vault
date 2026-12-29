# Resources: Design

> Living design doc. The ADRs hold the decisions that are hard to reverse. This note holds the
> *how*, and it is the M6 hub: plan and ground M6 work from here.

**Module:** `core` (cache, loaders, pack reader and writer) · `apps/editor` (bake driver, id
index) · `client` (GPU mirror, from R1)
**Kind:** helper service (ADR-006 §5), not a scheduled System
**Status:** implementing. Both ADRs were **Accepted** on 2026-10-10. Built so far: `ResourceId`
and the scene asset (S8-T3, #127, 2026-10-11), the pack writer and reader (S8-T4, #128, 2026-10-11),
the boot record, `AssetSource` and the pack source (S8-T5, #129, 2026-10-11), and the editor's
`AssetIndex` and loose source (S8-T6, #131, 2026-10-12), the client export target (S8-T7,
#132, 2026-10-12), id generation with the editor's startup scene (S8-T13, #138, 2026-10-15),
the runtime's startup load (S8-T9, #139, 2026-10-15), the cache core (S8-T10, #141,
2026-10-18), its loads on the `JobSystem` (S8-T11, #142, 2026-10-18), and the scene as a cache
entry, loaded by the runtime's startup load (S9-T1, #154, 2026-10-24), the mesh resource type
(S9-T4, #155, 2026-10-24), the reference fields and their walk (S9-T2, #157, 2026-10-24),
the editor's mesh asset and `MeshRenderer` (S9-T5, #158, 2026-10-25), the loaded scene's
acquires of its references (S9-T3, #159, 2026-10-25), the editor's startup load through the
cache (S9-T6, #160, 2026-10-26), the bake of what the startup scene reaches (S9-T7, #161,
2026-10-26), File → Export with the runtime copy and folder reuse (S10-T3, #179, 2026-11-02),
and File → Run (S10-T4, #181, 2026-11-03).
**ADRs:** [[ADR-024 - Resources (64-bit ids, value handles, async loads)]] ·
[[ADR-025 - Content packs (.tepack and the runtime load path)]] ·
[[ADR-026 - Reference fields and scene-held acquires]] ·
[[ADR-006 - v2 core architecture & module layout]] §1 §4 ·
[[ADR-007 - v2 networking & ECS replication foundation]] §1 ·
[[ADR-016 - Serialization (binary primitives & describe-once seam)]] ·
[[ADR-017 - Bootstrapping (editor manifest, fixed runtime layout)]] ·
[[ADR-018 - Main and simulation threads, render-owned GL]] · [[ADR-023 - Public error handling]]
**Backlog:** [[Backlog]] → `core`

## Purpose

Resources is how the engine names, loads, shares and frees content. The editor works on loose
asset files under a project's `assets/`. The runtime loads `.tepack` files that hold the same
assets already in their runtime form. One id finds an asset in both places, loads run on the
`JobSystem`, and callers hold value handles that never dangle.

## Evidence and freshness

Drafted Oct 10, 2026, against engine `82d7a11c`, which the vault was reconciled against that
day. v1 citations refer to the `v1-reference` tag (`00e63207d24518b4e79a0d95ad2dd983e901aa13`);
read them with `git show v1-reference:<path>`. The v1 map was a static read; nothing was
built or run.

## Decided

### Decided: the resource model

| Fact | Where |
|---|---|
| An **asset** is content on disk, loose or packed; a **resource** is an asset loaded in memory. | ADR-024 §10 |
| Identity is a random 64-bit `ResourceId` in the asset's own header. Zero is null; a duplicate is an error. | ADR-024 §2 |
| The virtual path only locates, in the editor. The runtime never looks a resource up by path. | ADR-024 §2 |
| Every reference on disk is a `ResourceId`; loading remaps it to a handle. | ADR-024 §2 |
| Callers hold a generational handle that owns nothing. | ADR-024 §3 |
| The cache counts acquires per entry, not per copy; an entry holds acquires on its dependencies. | ADR-024 §3 |
| References live in data. A system reaches its own content through a settings asset; code never holds an asset id. | ADR-024 §4 |
| Hard references load only in a loading phase, while nothing ticks; a scene loads everything it hard-references. | ADR-024 §4 |
| A scene change acquires the new scene's references before releasing the old scene's. | ADR-024 §4 |
| Loads are asynchronous: pending, then ready or failed. A request fills a handle and returns a `std::error_code`. | ADR-024 §4, ADR-023 §2 |
| Reading and decoding run on the `JobSystem`; a task writes only its own entry, and a loader returns its dependencies instead of waiting. | ADR-024 §4 |
| The simulation thread owns the cache in the runtime and the editor; the editor's UI sends it load commands. Not on `EngineContext`. | ADR-024 §4 |
| Loader registration closes in `configureSimulation()`. | ADR-024 §4 |
| A failed startup load ends the run with its error; nothing substitutes a default. | ADR-024 §4 |
| Soft references load at any time: requested through a command buffer, loaded on the pool, published at the Tick barrier's last step. Built with A1. | ADR-024 §5 |
| Entry storage never relocates. Other threads read published copies or fenced data. | ADR-024 §6 |
| An id whose side this role never opens gets an absent-for-role entry, not an error. | ADR-024 §7 |
| Replicated components carry a `ResourceId`, never a handle. | ADR-024 §7, ADR-007 §2 |
| A scene is an entry with an id, streamed into the live `Scene`; no parsed copy is cached. | ADR-024 §8 (amended Oct 24) |
| Scene components are framed by stable tag and byte length. Per-type versions land with T1's scene save. | ADR-024 §8 |
| A reload swaps data behind a live handle in a loading phase, acquiring new dependencies before releasing old ones. Built as `ResourceCache::reload(ids)` (S10-T21, #203), used by re-import while the editor is Stopped; reload on a file change and eviction (explicit release only) still wait. | ADR-024 §9 (amended Nov 9); [[Content Pipeline - Design]] § *The reload as built* |
| The cache is `ResourceCache`, owned by `App`; one instance holds every type behind its type tag. | ADR-024 §1 (amended Oct 18); § *The cache as built* |
| A reference cycle is invalid content: the loading phase rejects the edge that closes one. | Miguel, Oct 18; § *The cache as built* |
| A loading phase is two non-blocking halves, submit and drain, looped until nothing is pending or loading. A failure does not stop it; the phase returns the first error drained. | Miguel, Oct 18; § *Loads on the job system, as built* |
| The cache shuts down on the simulation thread right after `simulationShutdown()`, and again from its destructor. | Miguel, Oct 18; § *Loads on the job system, as built* |
| A loaded scene acquires each distinct id its components reference, once, and holds those acquires. A reference field owns nothing, so removing a component releases nothing. | ADR-026 §1 |
| An `Entity` field holds the live handle and saves its target's authoring row. An `AssetRef<T>` holds `{ResourceId, ResourceHandle<T>}` and saves the id. An empty field is valid. A replicated component holds a bare `ResourceId`. | ADR-026 §2 |
| One reference visitor over `visit` serves the scene writer, the reader's second pass, the scene's acquire set and the bake. The scene header has no dependency table. | ADR-026 §3 |
| A live `AssetRef<T>` names only an asset its scene holds. An editor edit acquires the new asset at once and releases the old one when the scene reloads. | ADR-026 §4 |
| A scene save rewrites each `Entity` to its row on a copy of the component, so the live scene is untouched. A target with no row saves as empty with a warning, a row past the last entity is `Malformed`, and a vector of `Entity` or `AssetRef` is never bulk-copied. A bare vector of either does not compile; a vector of a visited type, such as `MeshRenderer`'s slot list, is walked element by element. | Miguel, Oct 24 and Nov 9; S10-T18 (#199), Nov 10; § *Reference fields*; [[Content Pipeline - Design]] § *Materials per slot* |
| The mesh is the second resource type. Before T4 the editor writes one in code, and until R1 it is loaded, not drawn. | Miguel, Oct 18; § *Reference fields* |
| A loaded scene is a cache entry, and its references are that entry's dependencies, so releasing the scene releases them. | ADR-024 §3 §8, Miguel, Oct 20; § *Reference fields* |
| Loading a scene through the cache is one `core` function, which every app's startup load calls with its own source. | Miguel, Oct 23; § *Reference fields* |
| That function is `SceneAsset::load`. The app holds the scene's handle in `App::m_sceneHandle` and releases it in the base `simulationShutdown()`. | Miguel, Oct 24; § *Reference fields* |
| A scene is loaded at most once while it is held: a second load warns and returns `ReadError::AlreadyLoaded`. A released scene is drained before it loads again. | Miguel, Oct 24; § *Reference fields* |
| A dependency the owner adds to a Ready entry that fails returns its error and leaves the holder Ready; a completion's failed dependency still fails its holder. | Miguel, Oct 24; § *The cache as built* |
| A loaded payload is also replaced from memory, behind its live handle, with `replace`. It shares the swap that a reload uses. | Miguel, 2026-12-19 (S14-D1), built by S14-T10 (#306); ADR-024 §9; § *The replacement as built* |
| `addDependency` returns the dependency's slot through an out-param, so the scene load fills its handles without a lookup by id. | Miguel, Oct 25; § *The cache as built* |
| A reference that fails to be added or loaded fails the scene load, which clears the `Scene` and releases the scene entry. A reference absent for the role is not a failure: its handle names the absent entry. Since 2026-11-21, neither is a reference to an id that no file holds: it loads as absent and logs a warning, in a scene and in every loader that adds dependencies (a material's textures), so a scene still opens after an asset it names is deleted. A file that exists and fails to load still fails. | Miguel, Oct 25; the missing id 2026-11-21 (S11-D3), [[Content Pipeline - Design]] § *Deleting an asset*; § *Reference fields* |

### Decided: packs and the runtime layout

| Fact | Where |
|---|---|
| A pack is a header, a table sorted by id, and 16-byte-aligned payloads. | ADR-025 §1 |
| A pack has its own magic and version, separate from scenes. Compression goes behind `flags`. | ADR-025 §2 |
| The bake ships only what its roots reach (exported scenes, systems' settings assets), hard and soft references alike, engine assets included. | ADR-025 §6 |
| A pack is never read whole: its table at open, each entry by a ranged read. `FileAccess` gains a byte-range read. Mappable later. | ADR-025 §3 |
| One pack per side; an id lives on exactly one side. | ADR-025 §4 |
| A pack reader in `core` on top of `FileAccess`, not an archive mount. | ADR-025 §5 |
| Writer and reader both in `core`, at M6; the bake driver stays in the editor. | ADR-025 §6 |
| The runtime mounts `assets` beside its executable and follows the boot record. | ADR-025 §7 |
| A developer's own shaders are client assets, under `assets/client/`; the engine's are engine assets. | Miguel, Oct 10, narrowed Nov 30 (S12-D2); [[Project - Design]] |
| The bake walks the startup scene's file and packs each asset it references, then each asset those name as dependencies, through the editor's registered loaders. A reference the index does not know fails the export with `UnknownReference`; a reference on a side the target does not ship is listed in the boot record's sides, not packed. The refusal stays, also for a reference to an asset deleted from the browser, so a shipped build never lacks content. | Miguel, Oct 26 (S9-T7); the dependency walk, Miguel, Nov 20 (S11-T1); the refusal kept, Miguel, Dec 29 (S14-D3); § *Export and the runtime layout* |
| The export is an editor function per **export target**, a `Role` value. It writes one target into `<folder>/<project name>/assets/`. File → Export sends the client target into the editor's executable folder, and a repeat export reuses the folder (S10-T3, two rows down). Until S10-T3 the startup load exported and numbered `<name>(1)`, `<name>(2)`. | Miguel, Oct 11, 12 and 15; § *Export targets* |
| The export copies the runtime executable into the target's folder, beside its `assets/`, so the runtime reads `assets` beside itself as ADR-025 §7 says, and `main`'s `<exe dir>/Dev` stopgap goes. Nothing takes a path argument. What else the copy needs, and whether a repeat export reuses its folder, are the T2 export card's to decide. | Miguel, Oct 31 (S9-D5); § *Export targets* |
| The copy is the runtime executable alone, taken from the editor's own folder. A repeat export **reuses** `<folder>/<project name>/` and replaces only the files the export owns. File → Export writes to the editor's executable folder, with no folder picker in E1. The Run button starts `<folder>/<project name>/runtime[.exe]`, so no "last export" is stored. | Lane, Nov 2 (S10-D1, under Miguel's Oct 31 hand-off above); § *The export command* |
| The editor's engine folder is `<exe dir>/engine`, so `<exe dir>/assets` holds only packs. A development editor reads the repository's `engine/` in place instead. | Miguel, Oct 11, Nov 30 (S12-D2); [[Project - Design]] § *Engine assets* |
| An engine asset gets its id like any asset, in its own header. The index scans `engine://assets/<side>/` beside the project's sides, and its records are engine-owned, so delete and rename refuse them. The bake packs the ones its roots reach. | Miguel, Nov 30 (S12-D2); § *Engine assets in the index* |
| The browser hides engine assets in E2; the reference pickers list them, because pickers read index records. | Miguel, Nov 30 (S12-D2); § *Engine assets in the index* |
| A system's settings asset is a project asset, named in `project.toml`'s `[settings]` by the system's registration name. | Miguel, Nov 30 (S12-D2); [[Project - Design]] § *Settings in the manifest* |
| A source answers `Present`, `AbsentForRole` or `Unknown` through a query; only its `read` returns a `std::error_code`. | Miguel, Oct 11; § *Two sources, one cache* |
| An id missing from the role's packs but listed in the boot record's sides is absent for the role; in neither, it is unknown. | Miguel, Oct 11; § *The pack source* |
| A known boot section at a version the reader does not know is `BadVersion`; an unknown tag is skipped. | Miguel, Oct 11; § *The boot record* |
| The index knows an asset by its header's magic, paired with a `StringId` type tag; the tag is what the pack table stores and loaders register by. | Miguel, Oct 12; § *The editor's id index* |
| A file the index cannot read as a known asset is skipped with a warning; only a side folder that cannot be listed fails the index. | Miguel, Oct 12; § *The editor's id index* |
| A duplicate id is indexed under neither path, and the pair is kept as data (ADR-024 §2). | Miguel, Oct 12; § *The editor's id index* |

## v1 reuse boundary

The port/adapt/drop table is a decision, so it lives in
[[ADR-024 - Resources (64-bit ids, value handles, async loads)]] § *1. Port v1's identity;
replace its API*, with a `v1-reference` citation and a reason on every row.

## Design

### Two sources, one cache

The cache never touches a file path. It asks a **source** for an id's bytes, and the source
reads them through `FileAccess`. Both sources are real from M6, so this is an interface with
two implementations, on the `core` side. `FileAccess` stays a byte mover with no interface
([[File Access - Design]] § *Why there is no interface*).

```mermaid
flowchart LR
  subgraph editor["editor"]
    files["project assets/common · client<br/>loose runtime-form files"] --> index["id index<br/>id → virtual path"]
    index --> loose["loose source"]
  end
  subgraph runtime["runtime"]
    packs["exe dir assets/&lt;side&gt;.tepack"] --> merged["merged table<br/>id → pack, offset, size"]
    merged --> packsrc["pack source"]
  end
  loose & packsrc --> cache["resource cache (core)<br/>loaders by type tag"]
  cache --> handles["handles held by callers"]
```

The interface is `AssetSource`, in `engine/core/include/TechEngine/core/assets/`, named for what
it serves: asset bytes, not loaded resources (ADR-024 §10). `find(id)` returns an
`AssetAvailability` of `Present`, `AbsentForRole` or `Unknown`, and `read(id, out)` returns only
file and read failures. Reading an id that is not present is a `TE_CHECK`, so a caller asks
`find` first. Absence is a query result, not an error code, because ADR-023 §1 reports an
absence that is not a failure as data, and ADR-023 §2 gives `core` one error enum, `ReadError`.
An id the source answers `Unknown` for is `ReadError::UnknownResource`, a value S8-T10 added to
that same enum rather than opening a second one.

### The editor's id index

The editor builds its index at project open by reading the header of every runtime-form file.
It loads only from `common` and `client`, the sides a client mounts ([[Project - Design]] §
*The project layout*), and reads `server` headers only to record each id's side, so a
reference to a server asset is absent for the role rather than unknown. It scans each side
through `project://assets/<side>/`, not through the `assets` alias, because `list` returns only
the winning mount ([[File Access - Design]] § *`list` returns one mount*).

**Every asset is known; only what is used is loaded.** The index gives the content browser and
the reference pickers every asset's id, type, name and side from headers alone. An asset's data
loads on demand: the open scene's references, and whatever the inspector or a preview shows.
This is how Unity's AssetDatabase and Unreal's Asset Registry work. If on-demand loading is
ever measured as slow, the idle simulation thread can preload in the background while stopped.

A duplicate id, such as a file copied outside the editor, is reported at index time with both
paths. The index is not persisted, and rebuilding it on file changes waits for file watching
([[Backlog]] → `platform`).

**As built** (S8-T6, #131, 2026-10-12). `AssetIndex` lives in `apps/editor/src/assets/index/`, and
`EditorApp::init()` builds it right after the project mounts, with `TE_CHECK` on failure, like
the project load. Miguel settled these at `/card-start`:

- **An asset kind is a magic paired with a type tag.** The index reads the first 16 bytes (the
  header and the id) and looks the magic up in a table in `AssetIndex.cpp`. Scene was its first
  row, with `SCENE_TYPE_TAG` (`"TechEngine.Scene"`) beside `SCENE_KIND` in `SceneAsset.hpp`; the
  mesh is the second (S9-T4). A
  record holds the id, the type tag, the side and the virtual path, which is the "name" the
  pack's names block also stores.
- **Anything else is skipped with a warning**: a directory (silently), a file under 16 bytes,
  an unknown magic, a known kind at another version, a null id, or a file that fails to read.
  On `projects/dev` that is the `.gitkeep` files and the two raw GLSL shaders, until R1 makes
  shaders assets. Only a side folder that cannot be listed fails `build`.
- **A duplicate id is indexed under neither path.** Each extra path becomes a `DuplicateAsset`
  paired with the first, and a warning names both. The loose source then answers `Unknown`.
- **Records stay sorted by id**, and `find` is a binary search over them. `add` keeps that order
  (S8-T13): it inserts at the id's position and `TE_CHECK`s a null id, an id already indexed, and
  an id reported as a duplicate. `generateId` draws a random id and draws again on zero or on any
  of those ids. It reads two 32-bit values from `std::random_device`; a once-seeded `mt19937_64`
  was rejected, because a 32-bit seed would give two editor sessions the same id sequence.

The loose source is `LooseSource`, beside the index. It serves `common` and `client` and
reports a `server` id as `AbsentForRole`, so it takes no role. It serves runtime-form files only;
PNG, glTF and other source files reach it through T4's importers (ADR-025 §5, §6). Its first
caller is the editor's startup load (S9-T6, § *Reference fields*).

### Handles, counts and the load lifecycle

A handle is `{u32 index, u32 generation}`, typed per resource type and trivially copyable.
Resolving checks the generation, so a stale handle yields nothing. A slot keeps its generation
across reuse, as `Entity` slots do ([[Scene - Design]] § *Local entity handles*). Slots live in
fixed-size blocks that never move, which is what lets a fenced reader keep a pointer.

```mermaid
stateDiagram-v2
  [*] --> Pending: request (owner)
  [*] --> AbsentForRole: id on a side this role never opens
  [*] --> Missing: held id that no file holds (S11-T23)
  Pending --> Pending: dependencies requested (next round)
  Pending --> Ready: published by the owner
  Pending --> Failed: error kept on the entry
  Ready --> Freed: count zero, drained in a loading phase or at the barrier (A1)
  Failed --> Freed: count zero
```

A request on the simulation thread finds or creates the entry and adds one to its count. An
unknown id fails at once when nothing holds it, and a held one gets a `Missing` entry (§ *The
cache as built*). A new entry gets a `JobSystem` task that reads and decodes, then
pushes a completion that carries the payload and the ids it depends on (since #203 a task no
longer writes its entry; § *Loads on the job system, as built*); the completion queue's lock
is the only lock a load task takes. The owner drains completions
during the loading phase: it publishes ready entries and requests dependencies as the next
round, until nothing is pending. `release` takes one off the count, and an entry at zero joins
a pending-free list drained in the next loading phase, or at the barrier's resource step once
A1 lands. A free waits only for the task of the entry being freed; an entry still loading
defers its free to a later drain, so a drain never stalls a Tick. At shutdown the owner waits
for every batch still in flight, which is legal because the simulation thread is not a pool
worker, and then logs every non-zero count.

The surface is `ResourceCache` (§ *The cache as built*), not `…System` (ADR-006 §5); ADR-006
§4's sketch had called it `ResourceRegistry`. `ResourceId` itself shipped early, at S8-T3,
because the scene header needs it: a strong `u64` type in
`engine/core/include/TechEngine/core/resources/ResourceId.hpp`, where zero is null. It has no
generator of its own: ids are created only in the editor, by `AssetIndex::generateId`
(§ *The editor's id index*, S8-T13).

### The cache as built

**As built** (S8-T10, #141, 2026-10-18), in `engine/core/{include/TechEngine/core,src}/resources/`.
`App` owns it and closes loader registration right after `configureSimulation()`. Its first
product caller is the runtime's startup load, since S9-T1. Miguel settled these at
`/card-start`:

- **One cache holds every type**, behind a `StringId` type tag, rather than a `ResourceCache<T>`
  per type. A handle is `ResourceHandle<T>`, the `{u32 index, u32 generation}` of ADR-024 §3;
  `resolve<T>` checks the tag, so a handle resolved as the wrong type is a `TE_CHECK`.
- **A typed request for an asset of another type returns `ReadError::BadMagic`, loaded or not**
  (S13-T16, #280). Cold, the load task's kind check covers the first load as well as a reload,
  so the entry ends `Failed` and the loading phase returns the code. On a hit, the request
  compares the entry's type tag with its own whenever both are known, and acquires nothing on a
  mismatch. An entry's tag is the first typed request's until it loads, so a typed entry whose
  load failed this way also refuses a later request of the file's real type until it is freed
  or reloaded. A hit on an entry that only a dependency requested, whose type is not known yet,
  is still acquired; that case and export's check of a settings asset's type are in the
  [[Backlog]]'s *Design the resource lifecycle and its dependency contracts*.
- **A loader registers under its asset's blob magic paired with its type tag**, and the cache
  picks the loader by the leading magic of the bytes it read. A dependency arrives as a bare id
  with no caller to name its type, and `AssetSource` serves only bytes, so the magic is the only
  thing that can choose. It is the pairing the editor's index already uses
  (§ *The editor's id index*). `registerLoader` takes the type as a template parameter, because
  the slot store needs its size, alignment and destructor.
- **A loader names its dependencies and never waits**: one hook, bytes in, payload out,
  dependency ids appended. Nothing writes a handle back into a payload until S8-D1 settles the
  reference field shape, so an entry records the dependencies it acquired and nothing more.
- **A payload is one allocation owned by its slot**, not a per-type pool. Only the slots have
  to stay put, and the blocks that hold them take 256 entries each.
- **Exhaustion and generation wrap are guarded** the way `EntitySlots` guards them: `create`
  `TE_CHECK`s the slot limit instead of handing out an index that reads as null, and a slot
  whose generation reaches its limit is retired rather than recycled.
- **A reference cycle is invalid content.** Counting cannot free one, so the loading phase
  rejects the dependency edge that would close a cycle with `ReadError::CyclicReference` and
  releases the acquire it had just taken. The alternative, a reachability collector, is what
  Unreal's GC does and what ADR-024 §3's counted entries rule out.
- **A null dependency id is a `TE_CHECK`**, not a skipped reference. An empty authored field is
  valid content (ADR-026 §2), but the reference walk skips it before any id reaches a loader's
  list, so the check stands.

S9-T1 (#154, 2026-10-24) added two owner-only calls, settled at its `/card-start`:

- **`addDependency(holder, id, out)` adds a dependency to a Ready entry.** It shares one private
  helper with the completion path, so it gets the same unknown-id and cycle checks. On failure
  it returns the error, holds no acquire and leaves the holder Ready; only a completion marks its
  holder Failed. A holder that is not Ready is a `TE_CHECK`. Since S9-T3 (#159) it writes the
  dependency's slot to `out`, which is how the scene load fills its handles. Since S14-T10 (#306)
  a holder of an uploaded type is a `TE_CHECK` too, because render would never see the addition;
  its dependencies change only through `replace`.
- **`takePayload(handle, out)` moves a Ready payload out** and leaves a default one in its place;
  it returns `false` for any entry that is not Ready. It exists because `resolve` returns a const
  payload, and the scene load must free its bytes while the entry stays held.

S11-T23 (#231, `5b27fb9`, Nov 24) made a missing reference load as absent. These calls are the
lane's, listed in #231, and all of them merged unchanged:

- **A held id that no file holds gets a `Missing` entry**, a state of its own beside
  `AbsentForRole`, and the cache logs one warning that names the holder and the id. The check sits
  in `requestEntry`, which now takes the holder's slot, so a scene's references, a loader's
  dependencies and the editor's `addDependency` callers all take it at one point.
- **A request with no holder still fails** with `UnknownResource`, so a missing startup scene
  still ends the run.
- **A `Missing` entry keeps its place** in its holder's dependency list, because render reads a
  material's textures and a mesh's default materials by position. `reload` skips it, and a reload
  whose new bytes name a missing id now publishes instead of failing.

### The reload as built

S10-T21 (#203) added `reload(ids)`, an owner-only call that runs as a loading phase. It
reads each loaded id again and replaces its payload behind the live handle, so the slot, the
generation and the acquire count stay. New dependencies are acquired before the old ones are
released, and a failed reload keeps the old payload. The calls it took are in
[[Content Pipeline - Design]] § *The reload as built*.

### The replacement as built

S14-T10 (#306, 2026-12-23) added `replace(id, payload, dependencies)`, an owner-only call for the
editor's asset edits ([[Editor - Design]] § *Asset edit path*). It shares `replacePayload` with the
reload, so a dependency cycle returns `CyclicReference` and keeps the old payload and dependencies.
Miguel settled these calls while building it:

- **The caller must know that the entry is Ready.** An entry that is not Ready, or one of another
  type, is a `TE_CHECK`, so an editor command confirms both before it calls. An id the cache does
  not hold returns `UnknownResource`.
- **The caller passes a finished payload.** It copies the loaded one and edits the copy.
- **The caller lists the dependencies in the loader's order**, because render finds them by
  position. Nothing checks that order ([[Backlog]] § *client*).
- **The caller runs the loading phase afterwards**, because a dependency that is new to the cache
  is only requested by the call.
- **The caller may promise that a texture's pixels did not change**, with a flag that is false by
  default (S14-T13, #309). Nothing checks the promise ([[Editor - Design]] § *Sampler editing as
  built*).

### Loads on the job system, as built

**As built** (S8-T11, #142, 2026-10-18). The cache takes the `App`'s `JobSystem` at
construction, and `App` declares the job system first, so it outlives the cache. Miguel settled
these at `/card-start`:

- **A phase is two halves that never block.** `submitLoads()` turns every pending entry into
  one task in a single batch and marks it loading. `removeCompletions()` publishes what has
  finished and requests each completion's dependencies as pending entries for the next round.
  `runLoadingPhase()` loops submit, a wait on the in-flight batches, and the drain, until no
  entry is pending or loading, and then drains frees. The halves exist so that a test, and
  later A1's barrier step, can hold an entry in flight outside a phase.
- **A failed load does not stop the phase.** Every round still runs, each failure keeps its
  error on its own entry (`getError`), and the phase returns the first error it drained. A
  holder whose dependency fails to load stays Ready; a holder that names an unknown dependency
  id, or one that closes a cycle, fails itself.
- **A task touches only the completion queue.** It pushes a completion holding the slot, the
  payload, the type tag, the error and the dependency ids, and the owner installs all of it into
  the entry when it drains. It never looks an entry up through the slot store, because the owner
  grows that store while tasks run. Until S10-T21 (#203) a task wrote its own entry; the change
  is what lets a failed reload keep the old payload.
- **A free never waits.** `drainFrees` keeps an entry that is still loading, or that was
  acquired again, in the pending-free list for a later drain.
- **Shutdown runs after the app's own.** `SimulationThread` calls `ResourceCache::shutdown()`
  right after `app.simulationShutdown()`, so the app's releases land first and the log names
  only real leaks: it waits for every in-flight batch, then warns once per entry whose count is
  not zero. Since S9-T7 the base `simulationShutdown()` drains frees after releasing the scene,
  because a released scene holds its references until its entry is freed, and every one of them
  was logged as a leak. The destructor calls it again as a safety net for an App whose simulation never
  ran, and that second call logs the same entries again. An `AppTests` case pins the order over
  the real simulation thread: a release in `simulationShutdown()` leaves the log empty, and a
  kept entry is logged once, after it (S9-T8).

### Loading phases and other threads

| When | Thread | What happens |
|---|---|---|
| `configureSimulation()` | Main, before the simulation thread starts | Loaders register, then registration closes. |
| Startup loading phase | Simulation, after readiness, before the first Tick | The boot roots (startup scene, selected systems' settings assets) and everything they hard-reference load, then systems read their settings. The first Tick waits, and the timeline restarts after the phase so the load time is not replayed as catch-up ticks. A failure ends a runtime's run with its `std::error_code`; the editor reports it and stays open. The hook is `App::simulationStartupLoad()` ([[Simulation Thread - Design]] § *Lifecycle*). The editor's override loads a named startup scene through the cache, or creates or adopts one when none is named, then runs the startup export (S9-T6, S8-T13). |
| Scene change (T1 and later) | Simulation, with ticking stopped | Acquire the new scene's references, then release the old scene's, then drain frees. Shared content is never reloaded. |
| Editor load commands (T1) | Simulation, stopped or paused | Main's UI sends load commands through the main-to-simulation queue. A stopped or paused simulation does not tick, so each command runs as a loading phase; results come back as published copies. |
| Barrier resource step (A1) | Simulation | After structural commands and NetId assignment: issue the Tick's soft requests, publish finished loads, drain frees. Its order against the event step is A1's to fix. |
| `simulationShutdown()` | Simulation | The app releases what it holds and drains frees, so a released scene's references go with it (S9-T7); then the cache waits for its load batches and logs what is still counted (S8-T11). Nothing releases the leftovers. |

The startup load runs **after** readiness on purpose. `SimulationThread::start` blocks main
until the thread signals ready (`engine/app/src/SimulationThread.cpp:50`), so a load inside
`simulationInit()` would freeze main's event pump.

A system never acquires or releases from `tick`, though it may resolve ready entries on any
thread. Hard references are already loaded, and a soft request goes into a request list the
executor owns beside each system's structural buffer. The list is discarded with that buffer on
a failed Tick and merged in graph order at the barrier, so `Scene` never applies resource
requests and P1 moving systems onto workers cannot race the cache. Only the simulation thread creates, publishes and
frees entries; a load task writes only its own entry's payload. Main and render read only
copies the simulation published, or data pinned behind a fence that a free waits for. R1 adds
render's fence and T1 adds main's; M6 has neither.

### Settings assets

A system that needs content of its own, such as R1's renderer and its shaders, gets it from a
**settings asset**: an ordinary asset holding that system's configuration and hard references,
edited in the inspector since S14-T12 (#308, [[Editor - Design]] § *Asset editing as built*). The app that owns the
system loads it in the startup loading phase and holds its handle: for the renderer, which is
not a scheduled System, that is `ClientApp::loadRendererSettings` (S12-T15, Dec 1;
[[Renderer - Design]] § *The renderer's settings asset as built*). Unity's Graphics settings and
render pipeline asset are the same idea. The bake walks it like a scene, and the boot record lists
each selected system's settings asset, keyed by the system's registration name, as roots the
startup phase loads.

**The project names it** (S12-D2, Nov 30): it is a project asset, and `project.toml`'s
`[settings]` table maps the registration name to its id ([[Project - Design]] § *Settings in the
manifest*). It references the engine assets it needs, such as the renderer's shaders, by id. Since
Dec 3 (S12-T6) the renderer's default is an engine asset that the editor fills at startup
([[Renderer - Design]] § *Decided*). The bake's roots grow from the startup scene to the startup scene plus these entries, which is
ADR-025 §6 as written, so the ADR does not change.

### Engine assets in the index

Decided Nov 30 (S12-D2). An engine asset is an ordinary asset that lives in the engine's folder
([[Project - Design]] § *Engine assets*) instead of a project's.

- **Its id is in its own header**, generated once and committed (ADR-024 §2). A text source,
  such as a `.glsl` file, follows the import model ([[Content Pipeline - Design]] § *The import
  block*): the source stays plain text, and a runtime-form asset beside it holds the id and an
  import block naming the source. [[Renderer - Design]] § *Decided* has the shader's row.
- **The index builds from two roots**: `project://assets/<side>/` and `engine://assets/<side>/`,
  with the same side rules. A refresh rescans both. An id held in both is a duplicate, handled
  as today. The loose source needs no change, because it reads whatever path a record holds.
- **Engine records are engine-owned.** Delete, rename and move refuse them, so a project edit
  never changes engine content.
- **The browser does not list them in E2**, as Unreal hides engine content by default. A
  reference picker does, since it reads index records, not the browser's listing.

### Engine assets in the index, as built

Built by S12-T13 (#243, Dec 1). These are the card's calls, which no PR list recorded:

- **Ownership is the path's root.** `AssetIndex::isEngineOwned(path)` is true at or under the
  engine root of the last successful build, so a record has no ownership field.
- **The engine root has only `common` and `client`**, the folders [[Project - Design]] §
  *Engine assets* names. A missing one fails the build, as a missing project side does.
- **Engine files never enter the listing**, so the browser needs no filter. Pickers show the
  full `engine://` path.
- **Delete refuses any selected path that is engine-owned**, including an empty engine folder,
  with `ProjectError::DeletesEngineAsset`. An open scene is refused first. Rename and move do not
  exist yet; when they land, they refuse the same paths.
- **An empty engine root indexes the project alone**, which is what the tests that build an
  index without an engine use.

### Scene assets

A scene asset is a `.tescene` file under the side that ships it: `assets/common/` for a scene
every export target opens, or one side's folder for a scene only that program opens, such as a
client's menu (§ *Export targets*).
It shipped at S8-T3 (#127, 2026-10-11) in
`engine/core/include/TechEngine/core/scene/SceneAsset.hpp`. Since S8-T5 it is a `SceneAsset`
struct that holds the asset's `ResourceId`, with `write(scene, out)` and `read(bytes, scene)`;
before that it was two free functions, which Miguel removed because a type's operations are its
members. The code says "scene asset" where earlier notes and cards said "scene document",
following ADR-024 §10's vocabulary.

| Part | Content |
|---|---|
| Header | `SCENE_KIND` (magic "TESC", version 2 since S14-T5, #302), then the scene's `ResourceId` as a `u64` |
| Entity count | `u32` |
| Per entity | Authoring id (`u32`, equal to its row; ADR-007 §1), parent row (`u32`, `0xFFFFFFFF` for a root), block count (`u32`), then that entity's blocks |
| Per block | Stable tag (`u64`), byte length (`u32`), then the visited payload |

- **Rows list parents before children, and children in sibling order**, so the reader appends
  each child and child order survives. Since S14-T9 the writer lists them in `Scene`'s tree order,
  which is depth-first ([[Scene - Design]] § *Built-in hierarchy*); the reader accepts any order
  that keeps these two rules. Since S10-B2 (#197) root order is kept too: a save and a read keep
  the roots in `Scene`'s order.
- **Every count comes before what it counts**, so any truncation is detected as `Truncated`.
- **A component is written when its type has a `visit` for both archives.** Registration fills
  the record's adapters automatically. `Hierarchy` has none, so it is rebuilt from parent rows.
- **A block with an unregistered tag is skipped with a warning.** Keeping it as raw bytes for
  the next save, which ADR-024 §8 requires, did not land with T1's scene save (S9-T18), so a save
  drops it ([[Known Issues]] D16). A registered block whose payload does
  not consume exactly its length is also skipped with a warning; until T1 adds per-type
  versions, its data is lost on the next save.
- **The reader takes an empty `Scene` and leaves it empty on any failure.** A table that breaks
  the row rules (an id that is not its row, a parent that is not an earlier row, bytes after
  the last entity) is `ReadError::Malformed`. `SceneAsset::id` is set only on success.
- An `Entity` field is saved as its target's row (`u32`, `0xFFFFFFFF` when empty), and an
  `AssetRef<T>` as its id (`u64`, zero when empty). The reader maps rows back to entities in a
  second pass, and S9-T3's load fills the handles (§ *Reference fields*).

### Reference fields

Decided on Oct 18 at S8-D1 ([[ADR-026 - Reference fields and scene-held acquires]], Accepted Oct 19).
Built for the startup load: the scene as a cache entry landed with S9-T1, the fields and the
walk with S9-T2, the editor's mesh and `MeshRenderer` with S9-T5, the acquires with S9-T3, and the editor's load
with S9-T6, and the bake's walk with S9-T7.

| Job | What the reference walk does |
|---|---|
| Scene write | Maps each `Entity` to its row; writes each `AssetRef<T>` as its id |
| Scene read, second pass | After the last row: maps rows to entities. After the loading phase: fills each `AssetRef<T>` handle |
| Scene load | Collects the distinct ids, which the loaded scene acquires once each |
| Bake | Collects the ids each root scene reaches, so only those are packed |

- **The lifecycle.** The startup load and every later scene change acquire the new scene's ids
  before releasing the old scene's (ADR-024 §4), so content the two share never reloads. Nothing
  else releases a scene's acquires.
- **Where the acquires live** (decided Oct 20, at S8-D2). The scene is an entry in the cache. Its
  loader keeps the file's bytes as the payload and names no dependencies, because a load task
  cannot touch the live `Scene`. On the simulation thread, after the loading phase publishes the
  entry, the load streams the bytes into the live `Scene` and frees them, so no parsed copy is
  kept (ADR-024 §8). It then walks the live scene and adds each distinct id as a dependency of
  the scene entry, through a call only the owner makes, and runs another loading phase.
  Releasing the scene entry releases its references, and the cycle check and the shutdown log
  cover them unchanged. Keeping the set beside the live `Scene` was rejected: it would repeat the
  cache's dependency bookkeeping outside it, and it needs a release that takes no type.
- **One load for every app** (decided Oct 23, at S8-D4). The steps above, from the request to
  filling the handles, are one function in `core`, because the cache, the scene asset and the
  live `Scene` all live there. The runtime calls it with its `PackSource` as the cache's source,
  the editor with its `LooseSource`, and a dedicated server will call it too, so it cannot live
  in `ClientApp`. Copying the steps into each app was rejected: the copies would drift.
- **As built** (S9-T1, #154, 2026-10-24): `SceneAsset::load(cache, scene, out)` in
  `SceneAsset.hpp`. The payload is `SceneBytes`, a struct only so the scene has its own type tag;
  `SceneAsset::write` still writes a byte vector. `load` drains frees, requests, refuses a scene
  that is still held, runs a loading phase, takes the bytes out with `takePayload` and reads them
  into the `Scene`, so they die with the call. On any failure it releases its acquire and leaves
  `out` untouched. An id absent for the role fails as `Malformed`. S9-T3 added the reference
  phase, below.
- **The scene's acquires as built** (S9-T3, #159, 2026-10-25): after the read, `load` calls a
  private `acquireReferences`. It walks the live scene's whole tree with
  `SceneAssetIdCollector`, which keeps each id once in walk order, adds each id with
  `addDependency` and keeps the returned slots by id, runs a loading phase, then walks again
  with `SceneAssetHandleFiller` to write each slot into its `AssetRef<T>`. Both visitors sit in
  their own private files under `src/scene/`. The first error from an add or the phase fails
  the load: `load` clears the `Scene` and releases the scene's handle, and the drain that frees
  the entry releases the references already added, so `acquireReferences` undoes nothing itself.
- **A reference that already Failed as built** (S14-T18, #291, 2026-12-20): a phase drains no
  error for an entry that failed before it, such as one another scene still holds. So after the
  phase `acquireReferences` reads each reference's slot in walk order and fails with the first
  Failed entry's own error, through `ResourceCache::getError(ResourceSlotId)`, which was added
  beside `getState`'s slot overload. `Missing` and `AbsentForRole` still load. Only the slots the
  scene added are checked, so a held mesh that is Ready while its material Failed passes a second
  load that a first load would fail ([[Backlog]]'s *A placement or an asset assignment does not
  notice a dependency that Failed*).
- **The editor's load as built** (S9-T6, #160, 2026-10-26): `EditorApp` holds a `LooseSource`
  over its `FileAccess` and `AssetIndex`. `configureSimulation()` registers the scene and mesh
  loaders, and `simulationStartupLoad()` calls `m_resources.setSource(m_source)`, which stores a
  pointer the cache asks for each id's availability and bytes. A named startup scene then loads
  with `SceneAsset::load` into `m_sceneHandle`, which the base `simulationShutdown()` releases. A
  scene that does not load is logged, and the editor opens on an empty scene. Since S10-T8
  (#190 `6764a8a`) a newly created startup scene is cleared and loaded back the same way, so
  it has a scene entry on the first launch. S14-T20 (#293) removed the triangle it once held.
- **The reference walk as built** (S9-T2, #157, 2026-10-24): `AssetRef<T>` in
  `core/resources/AssetRef.hpp`, and `ReferenceVisitor` in `core/serialization/`, an abstract
  class with `visitEntity` and `visitAsset` hooks. Since S11-T24 (#239) `visitAsset` takes the id
  and the handle by reference, so a visitor can empty the field. Its `field` recurses into a type with its own
  `visit`, skips empty fields, and ignores every other type at compile time. Registration fills
  a third record adapter, `visitReferences`. `Writer` writes an `Entity`'s index only, and
  `Reader` reads a row back as `Entity{row, 0}`, a form that lives only between the two passes.
  `write` copies each component into a scratch storage per type and lets `SceneAssetRowWriter`
  rewrite the copy. `read` runs `SceneAssetRowReader` over the live components after the last
  row, because a row may name a later one. Since the core sweep (#184 `ccf1e51`) it runs it
  through the `visitReferences` tree walk, the same walk that the acquire set and the handle
  filler use, instead of its own loop. S11-T24 (#239) made the walk public, so the editor's
  delete empties references through it. Both visitors and `SceneAssetEntity` sit in their own
  private files under `src/scene/` (Miguel, one class per file).
- **The editor.** An inspector edit runs as a loading phase: it acquires the new asset and fills
  the field. The asset it replaced stays held until the scene reloads (T1).
- **The mesh.** It is Sprint 09's second resource type, because the hard-coded triangle in
  `engine/client/src/render/FrameRenderer.cpp` is its consumer. Until T4's importers, the editor
  writes a mesh asset in code, the way S8-T13 writes the startup scene. Until R1 it is loaded and
  never drawn; tests and a runtime log line prove the load. Drawing it needs render's fence and
  a GPU copy keyed by handle, which are R1's. Its payload is a placeholder with the triangle's
  shape. [[ADR-028 - Render device seam and frame packets]] §5 (Nov 6) owns the GPU vertex
  streams, and `Content Pipeline - Design` (S10-D9) owns the mesh file that replaces it. The
  fence and the GPU copy are ADR-028 §4. The editor writes the mesh only
  once (S9-T5, below), so that change also has to replace the old file: the index skips a file
  at another version, and `createAsset` refuses to overwrite a file the index does not know.
- **The mesh as built** (S9-T4, #155, 2026-10-24): `Mesh` in
  `engine/core/include/TechEngine/core/mesh/Mesh.hpp`, a folder of its own because `resources/`
  holds the cache and the packs, not the types they load. One struct is both the asset and the
  cache payload, shaped like `SceneAsset`: an id, `std::vector<Vec3>` positions and `u32`
  indices, with `write` and `read`. `MESH_KIND` is magic "TEMS", version 1, and `MESH_TYPE_TAG`
  is `"TechEngine.Mesh"`; a mesh file is `.temesh`. `read` returns `Malformed` for an index past
  the last position, an index count that is not whole triangles, or bytes after the indices, and
  assigns the mesh only on success. `Mesh::loadPayload` names no dependencies (#156 made the
  loader hooks members of their payload types). The editor registers it (S9-T6), and so does the runtime, with `MeshRenderer` (S9-T7).
- **The mesh component as built** (S9-T5, #158, 2026-10-25): `MeshRenderer` in
  `core/components/MeshRenderer.hpp` holds one `AssetRef<Mesh>`. The name follows v1, whose
  `MeshRenderer` paired a mesh with a material. Since S10-T18 (#199, Nov 10) it also holds one
  material per mesh slot ([[Content Pipeline - Design]] § *Materials per slot*). The editor registers it in `configureSimulation()`.
  Since S14-T20 (#293) the startup scene the editor creates references no mesh: it holds a camera
  and a sun ([[Editor - Design]] § *Creating a scene*). It goes through
  `EditorApp::createAsset(path, typeTag, side, write)`, which refuses a path that exists, draws
  the id, writes the file and adds the index record.

### Pack layout and the boot record

| Part | Content |
|---|---|
| Header | `PACK_KIND` (magic "TEPK", version 1) with `flags` (compression later), the entry count (`u32`), then the boot record's offset and size (`u64` each, both zero when there is none). 28 bytes. |
| Table | Per entry, sorted by id: `ResourceId`, type tag (`u64`), offset (`u64`), size (`u64`), name offset (`u32`). 36 bytes, so row `k` is found without reading the rows before it. |
| Names | The source virtual path of each entry, as a debug label: a `u32` length and the bytes. A name offset counts from the start of this block. |
| Payloads | Each at a 16-byte-aligned absolute offset, with zero padding between. In-place use assumes the buffer a ranged read fills is itself 16-byte aligned, which default `new` gives on every current target. |
| Boot record | In `common.tepack` only, at the next 16-byte boundary after the last payload. |

The pack header points to the boot record, so no reserved id exists; its format is
§ *The boot record*. `ReadError` already covers a bad magic or version; the serialization change
to per-kind magic and version is [[Serialization - Design]]'s.

### The boot record

The boot record is a list of tagged sections, so a runtime skips a section it does not know
and an older runtime still starts. It is `BootRecord` in
`engine/core/include/TechEngine/core/resources/BootRecord.hpp`, which writes and reads itself
(`write`, `read`). It starts with a `u32` section count, so a cut at a section boundary is still
`Truncated`. Each section is a `StringId` tag, a `u16` version (1 for all four) and a `u32` byte
length, then its payload. This table is the one home for the section list; adding a row needs
no ADR amendment (ADR-025 §7).

| Section | Tag | Payload | Since |
|---|---|---|---|
| Startup scene | `TechEngine.Boot.StartupScene` | The scene's `ResourceId` (`u64`) | M6 |
| System settings | `TechEngine.Boot.SystemSettings` | A `u32` count, then per selected system its registration name (a string) and its settings asset's `u64` id. Written with a count of zero until R1. | M6 (first used by R1) |
| Packs per role | `TechEngine.Boot.RolePacks` | A `u32` count, then per role a `u8` `Role`, a `u32` count and the file names of the packs it opens | M6 |
| Sides | `TechEngine.Boot.Sides` | A `u32` count, then per id its `u64` value and a `u8` `Side` (`core/resources/Side.hpp`) | M6 |

- **An unknown tag is skipped by its length**, with a warning, before its version is read.
- **A known tag at another version is `BadVersion`.** Skipping it would turn a newer
  startup-scene section into a confusing "no startup scene" error later.
- **A known payload that does not fill exactly its length is `Malformed`**, and so is a `Role`
  or `Side` byte outside its enum or a null id in the sides. Scene blocks are skipped instead,
  because they have no per-type version yet. The writer asserts on a null id in the sides.
- **`read` assigns the record only on success.** A duplicate known section is not rejected,
  because the writer cannot produce one.

### Pack writer and reader

The writer and reader shipped at S8-T4 (#128, 2026-10-11). Since S8-T5 their declarations are
split by job in `engine/core/include/TechEngine/core/resources/`: `PackFormat.hpp` holds the
kind, sizes and alignment, `PackReader.hpp` holds `PackReader` and `PackEntry`, and
`PackWriter.hpp` holds `PackWriter` and `PackInput`, so each `.cpp` pairs with its header.
`PackReader::getEntries()` was added at S8-T5 for the pack source's merge. Miguel settled these
at S8-T4's `/card-start`:

- **`PackWriter` builds the pack in memory**, and the bake writes it with `FileAccess::write`.
  `add` keeps the caller's views, so payloads must outlive `write`; a null or duplicate id is a
  `TE_CHECK` in `add`, because S8-T6's index already reports duplicates as data errors.
- **`PackReader::open` checks everything at open**, so a bad pack fails once and never during a
  load: ids non-null and strictly ascending, offsets aligned, and every payload and the boot
  range after the table and inside the file. A failure is `ReadError::Malformed`, a file shorter
  than its header or table is `Truncated`, and any other file error comes back unchanged. The
  reader is left empty on any failure. It never reads the names.
- **An absent id is `find` returning `false`**, because `core` owns only `ReadError` and none of
  its codes means "not here". `bootRecord` returns the boot range as a `PackEntry`, and `read`
  serves both with one ranged read.

### The pack source

`PackSource`, in `engine/core/include/TechEngine/core/assets/`, is the runtime's `AssetSource`.
One `PackReader` reads one file; one `PackSource` serves everything a role can see, so the cache
holds one source in either process.

- **`open(record, role, directory)` opens the packs the record lists for that role**, each at
  `directory` plus its name (`assets://common.tepack`), and merges their tables into one table
  sorted by id: id to pack, offset and size. It also keeps the sides' ids, sorted.
- **`open` returns `Malformed` when the record does not list the role**, or when two opened packs
  hold the same id (a bake error, ADR-025 §4). A pack's file error comes back unchanged. It builds
  into locals and starts by clearing, so the source is empty after any failure.
- **`find` checks the merged table first, then the sides.** The order matters, because the sides
  list every id, the role's own included. The cost: a common id that a bake wrongly leaves out
  of `common.tepack` reads as absent for the role, not as an error.
- **`read` is one ranged read through the id's own pack**, so nothing is read at open beyond the
  headers and tables.

### Export and the runtime layout

```mermaid
flowchart LR
  toml["project.toml<br/>export.client.startupScene"] --> export
  assets["project assets/common · client · server"] --> export["Project::exportTo (editor)<br/>pack writer (core)"]
  export --> out["&lt;folder&gt;/assets/common.tepack<br/>and the target's side packs"]
  out --> rt["runtime: mount assets beside the exe,<br/>open common, read the boot record,<br/>open the role's packs, load the startup scene"]
```

Each export target's startup scene is a key in `project.toml`; [[Project - Design]] owns the
schema. The export walks hard and soft references from the target's roots, its startup scene and
the selected systems' settings assets (in M6, the startup scene alone), and packs only what they
reach, each asset into its side's pack. Engine assets, which the editor indexes from its
`engine` alias (§ *Engine assets in the index*), travel the same way, so the runtime needs no `engine` alias and F27's
copy-per-project problem does not return: the bake copies only into the shipped pack. M6's bake
packs files as they are, because every M6 asset is engine-native. T4 adds importers that write
runtime-form files first, and the bake does not change.

**The export is a function, and its trigger changes with the rungs** (decided Oct 11).
`Project::exportTo` takes an export target, the id index, the runtime's path and an output
folder. File → Export calls it since S10-T3 (§ *The export command*); before that the editor
exported the client target once in its startup load (S8-T13). A command-line mode was considered and dropped: the shipped editor calls the function
from its UI, so parsing flags would be code nothing keeps. Unity is the same shape: its build
menu and `-executeMethod` both call `BuildPipeline.BuildPlayer`. The output defaults to the
editor's own executable folder. Both executables build into one `${CMAKE_BINARY_DIR}/bin`
(`CMakeLists.txt:29`), and the editor's engine folder moved from `<exe dir>/assets` to
`<exe dir>/engine`, matching its alias, so `assets/` there was free for packs.

**The development export lands in `bin/<config>/Dev/`**, the runtime copy beside its
`assets/`, and a repeat export reuses it (§ *The export command*). `Dev(1)` and later folders that
earlier builds left are never read again; delete them by hand.

**The bake as built** (S9-T7, #161, 2026-10-26). `exportTo` takes the editor's
`ComponentRegistry`, reads the startup scene's file into a scratch `Scene`, and collects its ids
with `SceneAsset::collectReferences`, the collector the scene load uses. It walks the file, not
the live scene, so what is walked is what is packed. Every reached id goes into the boot record's sides.

**The dependency walk** (S11-T1, Nov 20). The walk was one level deep while only scenes held
references. Once meshes named default materials and materials named textures, the runtime failed
its startup load with `UnknownResource`, because those were never packed. `collectReachedAssets`
now reads each reached file and asks `ResourceCache::listDependencies` for the ids its loader
names, so the editor's own cache is the one table of loaders. It visits each id once, because
assets share dependencies. It reads every reached file, including one on a side the target does
not ship, and follows that file's dependencies too. A scene that does
not parse fails the export with its read error, and a scene that references itself is packed
once. Every failure comes before the project folder is chosen.

### The runtime's startup load

Built at S8-T9 (#139, 2026-10-15) as `RuntimeApp::simulationStartupLoad()` in
`apps/runtime/src/RuntimeApp.cpp`. Since S9-T1 (#154, 2026-10-24) it loads the scene through
the cache: `RuntimeApp` holds its `PackSource` as a member, sets it as the cache's source,
registers the scene loader in `configureSimulation()`, and calls `SceneAsset::load` into
`m_sceneHandle` (§ *Reference fields*). Since S9-T7 (#161) it also registers `MeshRenderer` and
the mesh loader, and its scene log names each entity's mesh. Miguel settled these at S8-T9's `/card-start`:

- **`RuntimeApp` takes a folder and mounts `<folder>/assets` in `init()`**, through a protected
  `mountAssets()` that the headless tests call, since `init()` also opens the window. Since S10-T3
  (#179) `main` passes the executable's own folder, as ADR-025 §7 says; the `<exe dir>/Dev`
  stopgap is gone (§ *The export command*).
- **The order:** open `assets://common.tepack`, read its boot record, `PackSource::open` the
  client's packs at `assets://`, then `find` and load the startup scene into the live scene.
- **A missing or broken file returns its own error unchanged** (`FileError::NotFound`,
  `ReadError::Truncated`). **A missing startup scene is `ReadError::Malformed`**: a
  `common.tepack` with no boot record, a null startup-scene id, or an id the client's packs do not
  hold. No error enum outside the editor means "not here", and these are all export errors.
- **The runtime keeps its own `find` before the load**, so an id the client's packs do not hold
  stays `Malformed`. Through the cache alone, an unknown id would come back as
  `UnknownResource`.
- After a successful load, the runtime logs the scene's tree with each entity's local position,
  because nothing draws entities yet.

### Export targets

An export target is a program the user ships: the client game, a dedicated server or a
listen-server (decided Oct 12). It is a `Role` value, so no second enum exists. Each target has
its own startup scene, because a client may start in a menu while a server starts in the world.
Unreal splits *Game Default Map* from *Server Default Map* for the same reason, and Unity's
build profiles each carry their own scene list (both from memory).

| Target | Packs written | Boot record lists |
|---|---|---|
| Client | `common`, `client` | Client |
| Dedicated server | `common`, `server` | DedicatedServer |
| Listen-server | `common`, `client`, `server` | ListenServer |

- **`exportTo` writes one target into `<folder>/<project name>/assets/`**: only that target's
  packs, with the boot record in its `common.tepack`. A repeat export reuses
  `<project name>/` (§ *The export command*); before S10-T3 it numbered `(1)`, `(2)` instead. The
  folder is touched only after the startup scene and the runtime file are validated, so a failed
  export claims no folder. Miguel added the project folder at S8-T13 (#138, 2026-10-15). The project folder is a
  complete layout once a runtime executable sits beside its `assets/` (T5).
- **Several targets are T2's job.** While only the client target exists, its folder is
  `<project name>` with no target in the name (S10-D1). How a server target is named beside it
  is decided when the first server target lands, because with folder reuse two targets must
  not share one folder.
- **The startup scene must be on a side the target ships.** A client target whose scene is a
  server asset fails the export, because the client could never open it.
- **Built at S8-T7 for the client target only** (#132, 2026-10-12), as `Project::exportTo` in
  `apps/editor/src/project/Project.cpp`. A table lists which sides each target ships, and the two
  server rows sit commented out until a server executable or hosting exists. A missing, unindexed
  or unshipped startup scene returns `NoStartupScene`, `UnknownStartupScene` or
  `StartupSceneNotInTarget`; a target missing from the table is a `TE_CHECK`.

### The export command

Designed Nov 2 by S10-D1, a 🤖 Claude Design card, under Miguel's Oct 31 hand-off (§ *Decided:
packs and the runtime layout*). Built by S10-T3 (#179, 2026-11-02) as `ExportCommand` in
`apps/editor/src/edit/project/`. S10-T4 built the Run button (#181, 2026-11-03).

- **The copy is the runtime executable alone**: `runtime.exe` on Windows, `runtime` on Linux.
  Every first-party library and dependency links statically (`cmake/deps.cmake`), engine assets
  travel in the packs, and the runtime reads no other file. No `.pdb` is copied: an MSVC
  executable records its PDB's absolute path, so a debugger on the same machine still finds it.
  The dynamic MSVC runtime the build uses (`/MDd`, `/MD` in Release) is present wherever Visual
  Studio is, so redistributables wait for T5's distributable. On Linux the copy keeps the execute bit, which
  `std::filesystem::copy_file` carries over with the file's permissions.
- **`exportTo` takes the runtime's path**, and the editor passes `<exe dir>/runtime[.exe]`: both
  executables build into one `bin` folder (`CMakeLists.txt:29`). Tests pass a stand-in file. A
  missing runtime fails the export before any folder is touched. `editor` gains
  `add_dependencies(editor runtime)`, so an editor build always has one to copy.
- **A repeat export reuses `<folder>/<project name>/`.** Numbered folders go, and so does
  `findFreeExportFolder`. The export replaces only what it owns: the runtime file, then each of
  the three pack names, writing the ones the target ships and removing the others. Nothing else
  in the folder is touched. The runtime goes first, so a runtime that is still running (Windows
  locks its file) fails the export before any pack changes.
- **File → Export writes to the editor's executable folder**, the output `exportTo` already
  defaults to, so the dev export lands in `bin/<config>/Dev/`. E1 has no folder picker, because no
  file-dialog dependency exists; the picker is a [[Backlog]] entry for T5.
- **The export runs on the simulation thread as an editor command**, like Save, because the id
  index and the project's files are the simulation's there. It exports the saved files, since
  the bake walks the startup scene's file; with unsaved edits it warns that they are not in the
  export. The startup load stops exporting.
- **The runtime mounts `assets` beside itself**: `main` passes `executablePath().parent_path()`,
  as ADR-025 §7 says. A runtime started from `bin/` itself therefore fails with `NotFound`.

**Calls S10-T3 took as built** (#179, by the lane, merged with no review conversation):

- **The menu reaches the export through a callback.** `PanelsManager` takes a
  `std::function<void()>`, and `EditorApp` builds and submits the command, because
  `EditorCommands` holds neither the `Project` nor the `AssetIndex` nor a non-const registry.
  S10-T4's Run item took the same shape. [[Editor - Design]] § *Decided* records the exception.
- **A missing runtime is the plain `FileError::NotFound`**, logged with its path, and a runtime
  path that is a folder is `IsADirectory`; no `ProjectError` value was added. The runtime's file
  name comes from CMake (`$<TARGET_FILE_NAME:runtime>`), not from a guessed suffix.
- **The unsaved-edits warning reads `EditSession::hasUnsavedEdits()`** on the simulation
  thread, because main's snapshot can be one edit behind.
- `TE_EDITOR_DEFAULT_PROJECT_ROOT` moved to `te_editor_objects` as PUBLIC, so a test exports
  `projects/dev` and opens it the way the runtime does.
- **Not covered by any test or CI leg:** the Windows file lock on a running `runtime.exe`, which
  the reuse bullet above relies on to fail an export before any pack changes.

### The Run button

Designed with § *The export command* (S10-D1). Built by S10-T4 (#181, 2026-11-03), which the
lane wrote and Miguel changed in review so that Run exports first.

- **File → Run exports, then starts `<folder>/<project name>/runtime[.exe]`.** It sits below
  Export, and each click submits the same export command as File → Export. The runtime starts on
  main's next update, and only if that export succeeded; a failed export logs that Run started
  nothing. Run therefore never needs an earlier export, and never starts an export older than the
  last save. Reuse fixes the path, so no "last export" is stored.
- **Run is disabled from the click until its export finishes, and while the runtime it started
  still runs.** `ExportCommand` takes an optional `std::function<void(bool exported)>`, called on
  the simulation thread; Run's callback stores the result in an atomic and wakes main.
- **Starting a process is `platform`'s `Process` class** (`TechEngine/platform/process/Process.hpp`),
  ADR-006 §1's OS seam: `posix_spawn` on Linux, `CreateProcessW` on Windows. It owns the child's
  handle until the exit is seen. The child runs in the export folder and inherits the editor's
  console. Closing the editor neither waits for the runtime nor stops it.
- **`start()` fails through the existing `FileError` codes**, checked before anything spawns, so
  both platforms agree: `NotFound`, `IsADirectory`, `NotADirectory`, `AccessDenied`, else
  `IoError`. A relative executable is made absolute first, because the child changes directory.
- **Main polls for the exit once per update** and logs the exit code. An idle editor sleeps in
  `waitEvents()`, so the exit is logged at its next event, usually the focus returning when the
  runtime's window closes. A waiter thread would make the editor's close wait for the runtime.
  On Linux a child killed by a signal reports 128 plus the signal number, as a shell does.

### What later rungs inherit

| Rung | Uses |
|---|---|
| **R1** | Mesh, shader and material loaders; a GPU mirror keyed by handle; render's read fence. |
| **T1** | Scene save through the document writer; per-type component versions; main's read fence; opening another scene during a run. |
| **T2** | The editor's save and export commands, on top of `exportTo`; the export command writes each chosen target into its own subfolder. |
| **T4** | Importers that write runtime-form files, and the sidecar-or-registry choice for source ids. |
| **T5** | The runtime executable plus `assets/`, as a distributable. |
| **P1** | Soft loads share the pool with the parallel executor; priorities if one delays a Tick. |
| **A1** | Soft references: the field type, the command-buffer request, and the Tick barrier step. |
| **N3** | Replicated components carry `ResourceId`s, never handles (ADR-007 §2). |

## Open questions

- **Whether `PackReader::open` rejects non-zero `flags`.** Today it ignores them, so a future
  compressed pack would be read as raw bytes. Owner: whoever adds compression behind `flags`.
- **What an export guarantees when it fails partway.** Packs are replaced one at a time, so a
  failed export can leave packs from two exports, and the reader cannot tell
  ([[Backlog]]'s *A failed export can leave packs from two exports*). Whether an export publishes
  a whole generation or nothing, and how a reader proves its packs belong together, need planning
  here (Miguel, Dec 16;
  [[2026-12-16 TechEngine Code and Architecture Review#R04 Mixed export generations|Review R04]]).
  Owner: T5's distributable.
- **The editor's stopped, playing and paused states.** Decided Oct 10: only Play ticks; stopped
  and paused do not, and the simulation thread stays alive and idle between commands. ADR-027 §4-5
  (Oct 25) adds that Play ticks a copy of the scene and Stop discards it. Stopped is built: the
  wake on a command shipped in S9-T12 and the idle loop in S9-T13
  ([[Simulation Thread - Design]] § *Lifecycle*). Playing and Paused stay open. Owner: E11.
- **Changing scene during a run**, and whether that ends an ADR-022 simulation session. The
  cache lives per process either way (ADR-024 §4). The editor's stopped open is decided
  ([[Editor - Design]] § *Opening a scene*, S14-D4, Dec 20): it clears the live `Scene`, loads
  the new scene while the old scene's handle is held, then releases it. A change while a game
  runs, in the runtime or in Play, stays open, with no owner until a game needs one
  ([[Editor - Brief]]'s Won't, *scripts that change the scene at runtime*).
- **How a system holds a soft reference and learns it is ready.** Owner: A1.
- **What a listen-server opens.** Probably all three packs. Owner: netcode, with
  [[Project - Design]] § *Open questions*.
- **Whether `Window` outlives a project reload** ([[Window - Design]] § *Open questions*) stays
  open: M6 loads one project per process and never swaps it.

## References

- [[v1 Code Audit]]: F7, F13, F23, F30, F31.
- [[Lessons from v1 (reference prototype)]]: the Resources row, "redesign API, port the UUID and
  cache model".
- [[Serialization - Design]]: `Writer`, `Reader`, `visit`, and § *Composing with `FileAccess`*.
- [[Project - Design]]: the asset split, the mount set and the editor's `engine` alias.
- [[Scene - Design]]: the single live `Scene` and its reference-remapping gate.
- [[Concurrency - Design]]: the pool the load tasks run on.
- Code at `82d7a11c`: `engine/core/include/TechEngine/core/EngineContext.hpp:8-12`,
  `engine/core/include/TechEngine/core/scene/Entity.hpp:10-22`,
  `engine/core/include/TechEngine/core/jobs/JobSystem.hpp`,
  `apps/runtime/src/RuntimeApp.cpp:27-34`.
