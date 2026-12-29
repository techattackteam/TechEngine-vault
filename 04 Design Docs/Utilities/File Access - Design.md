# File Access: Design

> Living design doc. The ADR holds the decision that is hard to reverse. This doc holds the *how*.

**Module:** `platform` · **Kind:** utility (helper *service*) · **Status:** read and mutating calls shipped by S5-T3 (2026-09-03); overlay and const-access questions remain on [[Backlog]]
**ADRs:** [[ADR-006 - v2 core architecture & module layout]] §1 §4 §5 ·
**v1:** [[v1 Code Audit]] F30 · F16 · **Backlog:** [[Backlog]] → `platform`

## Purpose

`FileAccess` is the engine's virtual filesystem. Code above `platform` asks for
`assets://textures/brick.png`. It never asks for
`C:/dev/TechEngine/engine/app/assets/textures/brick.png`. `FileAccess` turns the first into
the second and reads the bytes.

Every asset, shader and config load goes through it. Consumers use virtual paths.
The app composition root supplies physical mount roots; gameplay and resource loaders
do not bake a machine's layout into their requests.

### What this fixes from v1

**F30: the shipped runtime could not load an asset.**

v1 declared the `IFileSystem` interface in `core`, but wrote the only implementation in
`editor`. `runtime` links `core` and not `editor`. So a shipped game held an interface with
nothing behind it. The fix is to put both the header and the implementation in `platform`.
Every module links `platform`, so every module gets a working one.

**F16: it was modelled as a System, and it is not one.**

v1 wrote `class FileSystem : public System, public IFileSystem`. In v2, "System" means a
specific thing (ADR-006 §5). A System ticks every frame, touches `Scene` state, and the
order it runs in matters. File access does none of that. It is a helper you call. So it does
not inherit `System`, and it does not carry the `…System` suffix.

## Decided

This table is the summary. Every row that needed an argument has one in *Design* below.

| What | Call | Ref |
|---|---|---|
| **Name** | `FileAccess`. No `…System` suffix. | ADR-006 §5, F16 |
| **Module** | `platform`, both the header and the implementation. | ADR-006 §1 |
| **Kind** | A helper service. The composition root owns it and injects it. Never looked up globally. | ADR-006 §5 |
| **Interface** | None. One concrete class, no `IFileAccess`. | S3-T12 |
| **Wiring** | `EngineContext` carries `FileAccess& files`. | ADR-006 §4 (F13) |
| **Path scheme** | `alias://relative/path`, kept from v1. Mount priority is an `int`, highest first. | v1 `FileSystem.cpp:8-17` |
| **Case** | Case-sensitive on every platform. The resolver never case-folds. | See *Case sensitivity* |
| **Errors** | A `std::error_code` in the `FileError` category is the return value; `{}` is success. Data comes back through an out-param. No exceptions. OS errors are mapped to `FileError` codes. `FileResult` until 2026-10-09. | See *Resolution* · [[ADR-023 - Public error handling]] §2 |
| **Path validation** | A malformed path is rejected before it reaches a mount. | S3-T11 |
| **Alias validation** | `mount()` rejects an empty alias, a `/` and a `:` with fatal checks, so the two ends cannot disagree about what an alias is. The rules mirror `splitVirtualPath`'s. | S5-T2 |
| **Async** | None. Every call is synchronous. | See *Open questions* |
| **Surface** | One class. `read`, `write` and the five other mutating calls live on `FileAccess`. | See *The write surface* |
| **Mount authority** | Only the composition root mounts. `mount()` lives on `MountTable`. | See *Wiring* |

## Design

### The two types

`MountTable` holds the mounts. `FileAccess` reads and writes. There is no third type; see
*Why the write split was dropped*.

`MountTable` is its own type rather than a private member, because the two paths read it
under different rules. The read path walks every mount that matches. The write path takes
only the top one. See *Resolution*.

```mermaid
flowchart TB
  root["composition root (app)<br/>owns both by value"]
  mt["MountTable<br/>alias → physical roots + priority"]
  fa["FileAccess<br/>resolve · read · write · status · list"]
  ec["EngineContext.files : FileAccess&"]
  ed["editor asset pipeline"]

  root --> mt & fa
  fa --> mt
  ec -.-> fa
  ed -.-> fa
  %% solid = owns, dashed = holds a non-owning ref
```

### Why the write split was dropped

**This was a three-type split until 2026-08-30.** A separate `FileWriteAccess` was to arrive
at M3, carrying the whole mutating half. S4-T7 dropped it and put `write` on `FileAccess`.

The split rested on binary size. `runtime` would build the read half and link nothing else,
so a shipped game would not carry write code it never calls. In a static library the linker
drops an uncalled function anyway, and nobody ever measured the difference. That is the
speculative optimization `CLAUDE.md` § *Performance* rules out.

**The cost is real and it is not binary size.** `EngineContext` carries `FileAccess& files`,
so every system holding the context can write to disk. The script SDK inherits that risk if
file access reaches it. The intended `const FileAccess&` read-only convention does not hold:
`copy`, `move` and `rename` are `const` and write to disk, while `write`,
`createDirectory` and `remove` are non-const. [[Backlog]] § *platform* records the open
API correction; this note does not settle it.

**Reversal trigger:** the first consumer that must be handed file access it provably cannot
write with. The SDK boundary (ADR-006 §3) is the likely one. Extraction now involves all
six mutating methods, so it is no longer just a move of `write`.

### Wiring

`App` owns `MountTable` and `FileAccess` **by value** and builds `EngineContext` over
them. `EditorApp::init()` mounts project roots before simulation starts; the runtime
mount set remains M6 work.

That order matters. `EngineContext` holds a reference, not a copy, so a mount added after
the context is built is still visible through it. A Catch2 case pins this. The case exists
because a future `FileAccess` that snapshotted the table in its constructor would pass every
other test and quietly break this one.

`EngineContext` currently carries `FileAccess& files`, `JobSystem& jobs` and
`const Clock& clock`. `App` owns all three services. The fixed `SimulationContext`
holds a `const EngineContext&`; event streams remain Scene-owned under ADR-014.

### The removed demo mount

The former demo mounted `engine/app/assets/` through `TE_DEMO_ASSETS_DIR`, a path baked in
at configure time. #63 removed the demo body; #65 removed the define, the TODO and the
assets directory.

That source-tree path could not serve an installed build. The editor now mounts roots in
`EditorApp::init()` using its project root and `platform::executablePath()`. The runtime's
fixed exported layout remains M6 work; there is no demo mount set left to replace.

The real fix is `platform::executablePath()`, **shipped at S5-T1 on 2026-09-03**
(`engine/platform/src/ExecutablePath.cpp`). Mount
relative to the binary, not to the source tree. v1 had that function on Windows only and
fell back to `current_path()` elsewhere, which breaks as soon as the game is launched from
a different working directory.

### Why there is no interface

There is one implementation, and no carded work needs a second. So there is no
`IFileAccess`.

Two things that look like they would need one do not. Archive mounts are a `MountTable`
concern, not a second `FileAccess`. And the tests need no fake, because they run against
real scratch directories.

**ADR-006 §4 does list `IFileSystem& fs`, and that is a v1 leftover rather than a decision.**
Look at the rest of that sketch: `JobSystem&`, `Clock&`, `FrameAllocator&`,
`ResourceRegistry&`, `EventBus&`. All concrete. File access was the only interface in the
list, and F30 is the reason. In v1 the declaration and the implementation lived in different
modules, so an interface was the only way to bridge them. Put the implementation in
`platform` and there is no gap left to bridge.

**It is still recorded as a `decision` amendment on ADR-006** (2026-08-20). "Leftover rather
than a decision" is about the ADR's *intent*; the amendment policy's gate is *effect*, and a
reader following §4 plus its 2026-08-02 amendment would have built an `IFileAccess`. That is
[[ADR Index]] § *What is not an amendment* → the mirror case: the ADR said it, this note now
says otherwise, so it gets declared rather than left to rot.

Bring the interface back when a second implementation is real. The candidates are a
network-backed one, or a null one for a dedicated server with no assets. An archive-backed
one is no longer a candidate: packs are read by a reader in `core` on top of this class
([[ADR-025 - Content packs (.tepack and the runtime load path)]] §5). Extraction is mechanical. Every call site already goes through the five read methods
that would become the interface.

### The read surface

```cpp
enum class FileError : std::uint8_t { InvalidPath = 1, NoMount, NotFound,
                                      IsADirectory, NotADirectory, AlreadyExists, NotEmpty,
                                      AccessDenied, IoError, OutOfRange };   // + a std::error_category

struct FileStatus {
    std::filesystem::path physicalPath;
    bool          isDirectory  = false;
    std::uint64_t size         = 0;
    std::uint64_t lastModified = 0;   // Seconds since the Unix epoch, on every platform
};

class FileAccess {                    // ctor takes const MountTable&, stores a non-owning ptr
public:
    std::error_code read(std::string_view virtualPath, std::vector<std::byte>& out) const;
    std::error_code readRange(std::string_view virtualPath, std::uint64_t offset,
                              std::uint64_t size, std::vector<std::byte>& out) const;
    std::error_code status(std::string_view virtualPath, FileStatus& out) const;
    std::error_code list(std::string_view virtualPath, bool recursive,
                         std::vector<std::string>& out) const;
    std::error_code resolve(std::string_view virtualPath, std::filesystem::path& out) const;
};
```

**`readRange` shipped at S8-T1 (#126, 2026-10-11)** for ADR-025 §3: the pack reader reads each
entry at its offset instead of reading a pack whole. It still knows nothing of packs.

| Question | Call |
|---|---|
| A range past the end | `OutOfRange`, a code of its own, so a corrupt pack offset is not mistaken for a disk failure (`IoError`). |
| An offset and size whose sum overflows `u64` | `OutOfRange`. |
| A range that ends exactly at the end of the file | Succeeds. |
| A zero-size range, inside the file or at its end | Succeeds with an empty buffer. |
| A directory, or a miss | The same codes as `read`. |
| `out` after any failure | **Untouched**, even when the read fails after the range check. `read` instead clears `out` on a mid-read `IoError`. |

**All five read methods are `const`.** `FileAccess` holds a non-owning
`const MountTable*`. The mutating calls are also on this class; their current mixed
constness is recorded in *Why the write split was dropped*.

**`read` on a directory returns `IsADirectory`.** The check has to be explicit, because
`std::ifstream` opens a directory successfully on Linux and fails on Windows. Without it,
the same call gives an empty buffer on one CI leg and an error on the other. `list` has the
mirror result, `NotADirectory`.

**`lastModified` is seconds since the Unix epoch, on every platform.** It is deliberately
not a `file_time_type`, because that type's epoch is unspecified. MSVC counts from 1601 and
libstdc++ counts from 1970, so the raw number means different things on the two legs.
Converting is awkward too: an implementation only has to provide one of `file_clock::to_sys`
and `file_clock::to_utc`. `std::chrono::clock_cast` is the one spelling that works either
way.

**`FileStatus` keeps four fields.** v1's version also carried `alias`, `virtualPath`, `name`
and `extension`. The caller already passed the virtual path in, and the other three come out
of `physicalPath`. v1's `exists` flag is what the error code replaced.

### `list` returns one mount, not the union

`list` returns the contents of whichever mount wins the existence walk. A file that only a
lower-priority mount holds is readable through `read`, but it never appears in `list`.

That is inconsistent, and it is deliberate. A union would need a dedupe pass, plus a rule
for the case where one name is a file in one mount and a directory in another. Nothing needs
that today. M6's id index does not: it scans each side through `project://assets/<side>/`
([[Resources - Design]] § *The editor's id index*).

### The write surface

```cpp
std::error_code write(std::string_view virtualPath, std::span<const std::byte> bytes);
```

**`write` shipped at S4-T7 (2026-08-30)**, ahead of the M3 plan this section used to carry.
That card's demo round-trips a struct through disk, and reaching past `platform` to an
`ofstream` to do it would have been worse than shipping the one method.

Three calls it makes, each pinned by a Catch2 case:

| Question | Call |
|---|---|
| The mount root, `assets://` | `InvalidPath`. The read side accepts it, because listing a root is meaningful. Nothing can create a file over a directory. |
| A file that already exists | Replaced whole, never appended. Note the asymmetry with `Writer`, which appends to its buffer. Since S9-T18 (#174, 2026-10-31) the bytes go to a sibling `<name>.tewrite` file that a rename moves over the target, so a failed write leaves the old file untouched and removes its partial file. A crash between the write and the rename can leave a `.tewrite` behind, and nothing flushes to disk before the rename, so power loss is not covered. |
| A missing parent directory | **Not created**, and the caller gets `NotFound` as of S5-T3 (2026-09-03). `createDirectory` is the call whose job that is ([[Project - Design]] § *The five mutating calls*). |

`close()` runs before the stream is checked, because a full disk fails on the flush rather
than on `write()`.

**The rest of the mutating half shipped at S5-T3 (2026-09-03)**: `createDirectory`, `remove`,
`copy`, `move` and `rename`, over both files and directories, on the same error
convention. Their semantics live in [[Project - Design]] § *The five mutating calls*, which is
where M3's real writes shaped them.

**Two calls hold against a concurrent caller** since Story H's review (#203, 2026-11-14),
because two import jobs can write the same output:

- **`createDirectory`** creates the parents, then the last folder with
  `std::filesystem::create_directory`. Of several callers creating one directory at once, exactly
  one succeeds and the rest get `AlreadyExists`.
- **`createFile`** writes a file that must not exist yet. The bytes go to a temporary with a
  random name, which a hard link puts in place, so an existing target is refused with
  `AlreadyExists` and never replaced, and the file appears whole. A volume without hard links,
  such as FAT32 or exFAT, would fail it with `IoError`; neither has been tried, nor Windows.

### Resolution

Both paths start by splitting `alias://rel` into an alias and a relative path. They differ
after that, and they are two functions on `MountTable`: `resolveExisting` serves the read
path, `resolveForCreate` the write path.

| | Read path | Write path |
|---|---|---|
| Which mount wins | Walks every mount with that alias, in priority order. The first one where the file **exists** wins. | Takes the highest-priority mount with that alias. It never probes for existence. |
| Nothing found | `NoMount` if the alias was never mounted. `NotFound` if it was, but no mount holds the file. | `NoMount` only. |
| `alias://` with no relative | Resolves to the mount root, which `list` and `status` both want. | `InvalidPath`. |
| Missing parent dirs | Not applicable. | **Not created.** `write` and the mutating calls return `NotFound`; only `createDirectory` makes them. See *The write surface*. |

The read path probes because mounts overlay. A higher-priority mount shadows a lower one,
and walking in priority order is what makes that work. The write path does not probe,
because a write goes to the top mount whether the file is already there or not.

**`resolveForCreate` reads the top mount off `m_entries[0]` for that alias**, and that is
correct only because `mount()` keeps the vector in descending priority order. Nothing in the
function itself checks that, so the invariant lives in `mount()` and the ordering case in
`MountTableTests.cpp` is what holds it up.

**Telling `NoMount` and `NotFound` apart is why the error carries a code at all.** v1 returned
a `bool` and logged through `TE_LOGGER_ERROR` on failure. Looking for an *optional* file
therefore printed an error every time it was absent, which is the normal path.

**Only `IoError` logs.** Where `FileAccess` maps an OS or stream failure to `IoError`, it logs
the physical path and the OS message (or, for a stream, the operation) at warn first, as
`CONVENTIONS.md` § *Error handling* asks of a mapping site. `NotFound`, `NoMount` and the other
codes stay silent, because a mount probe misses on purpose. Added by S9-T9 (#168, Oct 28).

### What counts as a valid path

`splitVirtualPath` is the gate. A path that fails it never reaches a mount, and
`resolveExisting` returns `InvalidPath` without touching the disk. Five things are rejected.

| Rejected | Why |
|---|---|
| No `://`, or an empty alias before it | It is not a virtual path. v1 could not catch this: it wrote `find('://')`, which is a multi-character `char` literal rather than a string. It truncated to `'/'`, so the check passed for any path containing a slash. |
| A `/` or a `:` inside the alias | The alias is a key. It is not itself a path. |
| A relative part that starts with `/`, or contains `:` | This is the dangerous one. `root / "/etc/passwd"` and `root / "C:/Windows"` each evaluate to the right-hand side alone. `std::filesystem::operator/` discards the left side when the right side is absolute or names a different root. An unchecked path escapes the mount completely. |
| A `..` **segment** | It escapes the mount root. `..hidden` and `icon..png` stay legal, because the rule is about a whole segment. |
| A backslash anywhere | Windows reads it as a separator, which re-opens the two rows above. |

**`..` is rejected, not normalised away.** That is the less obvious choice, so here is the
reasoning.

A virtual path is an **identity**, not just a lookup key. The editor's id index and the watcher
map key on the exact string, and so does anything else that stores a path. If `a://x/../y/f.png`
and `a://y/f.png` both resolved, one file would appear twice under two names. (The resource
cache itself keys on a `ResourceId`, not a path: [[ADR-024 - Resources (64-bit ids, value handles, async loads)]] §2.)

Nothing in the engine produces `..` anyway. `list()` returns normalised paths, and manifests
are written by tools. When one asset references another relatively, the loader resolves that
a rung above the VFS and hands down a composed path.

There is a mechanical reason too. `VirtualPathParts` holds `string_view`s pointing into the
caller's string. A normalised path would be a new string, so the views would have nothing to
point at.

### Case sensitivity

**`alias://Foo/Bar.png` and `alias://foo/bar.png` are two different paths, on Windows as
well as on Linux.** The resolver never folds case. A Catch2 case pins that a wrong-case path
returns `NotFound` instead of quietly opening the file.

The reason is CI. Windows resolves the wrong case happily and Linux does not, so a
case-typo bug would pass locally and fail on one leg only. Case-sensitive everywhere is the
one rule that behaves identically on both.

**`std::filesystem` does not solve this for us.** It abstracts the API, not the filesystem's
behaviour. `exists()` forwards straight to the OS and inherits whatever that OS does.

It is not even one behaviour per platform. APFS on macOS is case-insensitive by default.
NTFS has supported per-directory case sensitivity since Windows 10 1803. The answer depends
on the volume, not only on the OS.

**So `exists()` is only the cheap first pass.** Every candidate that survives it still has to
prove its spelling. A plain lexical compare is not enough on its own, even though
`std::filesystem::path::operator==` *is* case-sensitive on MSVC. That operator never touches
the disk, so it only compares what the caller wrote against what the caller wrote.

The mechanism walks the requested path one component at a time from the mount's physical
root, and looks each component's spelling up in its directory's listing
(`engine/platform/src/files/MountTable.cpp:13`). It never leaves the logical path, so a symlink
below the root is transparent. Empty and `.` components are skipped.

**Changed by S9-T10 (#169, Oct 29).** The first mechanism compared `canonical()` of the
candidate against the canonical root plus the requested path. `canonical()` also resolves
symlinks, so a link inside a mount turned into its target's name and a correctly-cased file
reported `NotFound` (former Known Issue D3). The walk costs one directory listing per
component on every hit; nothing has measured that on the asset-load path yet.

`MountEntry::canonicalRoot` is still computed at mount time, but nothing reads it since #169.
Its removal is in the [[Backlog]].

### Threading

All mounting happens in app initialization before simulation starts. The table is then
frozen for concurrent readers; file operations use their own OS calls and results.

**This rule is about *when*, not *who*.** Code called from `init()` on the one thread, such as
the editor's project bootstrap, could mount without breaking anything here. The Decided table's
"only the composition root mounts" is a **legibility** rule on top of this one, so that the
whole mount set reads in one place. Do not cite threading as its reason.

This is worth stating because v1 took a `shared_mutex` on every single read. The difference
is not that v2 is braver. It follows from moving `mount()` off the interface that every
consumer held. When anyone can mount at any time, every read needs a lock.

ADR-018's thread split does not move mount authority or permit mounts during execution.

### Buffer type

`read` fills a `std::vector<std::byte>` out-param, and that is the settled answer rather than
a bridge to something else.

**This section used to predict the opposite**, and S4-T6 settled it the other way
(2026-08-27). It said serialization would land a `Buffer` type in Sprint 04 and that the
out-param was temporary until it did. Serialization shipped with **no** buffer type at all:
v1's `Buffer` was an owner and a non-owning view in one class, with no destructor and a
shallow copy constructor, and the standard library already splits those two jobs into
`std::vector` and `std::span`. So nothing here changes and no call site needs editing.

The two halves compose with no conversion, because `Reader` takes a
`std::span<const std::byte>` and a vector converts to one. The worked example, including the
two failure surfaces a caller has to check, is in [[Serialization - Design]] §
*Composing with `FileAccess`*.

## Who uses it

| Rung | Uses |
|---|---|
| **M3** project | `EditorApp::init()` mounts project and asset roots, then `Project` reads `project.toml`. S5-T3 supplied the five other mutating calls. |
| **M6** resources | The editor's loose loads by virtual path; the runtime's pack reader by byte-range reads of `assets://<side>.tepack`. No resource is looked up by path at run time (ADR-024 §2). |
| editor | The asset pipeline's import and bake steps, which write. |

## Open questions

- **Read-only access.** `copy`, `move` and `rename` remain callable through
  `const FileAccess&` even though they write to disk. Decide whether to correct their
  constness or extract a separate write surface before an SDK consumer needs a
  provably read-only view. **Trigger:** the SDK boundary (A1), or the next signature change
  to `FileAccess`.
- **File watching.** v1 had `IFileWatcher` for editor hot-reload. It is out of M1, and it
  needs more than a port. It was built on callback subscriptions, which
  [[ADR-014 - Events (buffered streams) & StringId]] rules out. Re-read it against that ADR
  before designing a v2 one.
- **Archive mounts.** Closed 2026-10-10: packs are not mounted. ADR-025 §5 puts a pack reader
  in `core` on top of `FileAccess`, because `platform` cannot parse a format `core` encodes.
- **No live defect.** D3 (`canonical()` and symlinks) came out of S3-T11's review and was
  fixed by S9-T10 on 2026-10-29; see *Case sensitivity*.

## References

- [[ADR-006 - v2 core architecture & module layout]] §1 (module contents) · §4 (DI and
  `EngineContext`) · §5 (the System and helper taxonomy)
- [[v1 Code Audit]] **F30** (the implementation was editor-only) · **F16** (everything was a
  System)
- v1 prior art at the `v1-reference` tag:
  `engine/core/include/TechEngine/core/fileSystem/IFileSystem.hpp` ·
  `runtime/editor/src/fileSystem/FileSystem.cpp` ·
  `runtime/editor/src/project/ProjectManager.cpp:262-271`
- Code: headers in `engine/platform/include/TechEngine/platform/files/` are `FileAccess.hpp`
  · `MountTable.hpp` · `VirtualPath.hpp` · `FileError.hpp`. Implementations are under
  `src/files/`. Catch2 cases are in `tests/files/` (`TechEnginePlatformTests`, new at
  S3-T11).
- Wiring: `engine/core/include/TechEngine/core/EngineContext.hpp` and
  `engine/app/src/App.cpp`. F30's regression case is
  `engine/core/tests/EngineContextTests.cpp`.
