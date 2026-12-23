# Serialization: Design

> Living design doc. **Status: active.** The decisions live in
> [[ADR-016 - Serialization (binary primitives & describe-once seam)]]; this note is the
> working shape. Created with the ADR at S4-D2 (2026-08-22), mechanism pinned ahead of the
> implementation cards.

**Module:** `core` · **Kind:** system · **Status:** active
**ADRs:** [[ADR-016 - Serialization (binary primitives & describe-once seam)]] ·
[[ADR-005 - v2 tech stack & toolchain]] · [[ADR-007 - v2 networking & ECS replication foundation]] §1 §2 ·
[[ADR-014 - Events (buffered streams) & StringId]] §1
**Roadmap:** M2 built the primitives and the seam; S4-T7 brought `FileAccess::write` forward · M5/M6/T4/N3
bring the document schemas · consumers registered, none built for (ADR-016 §6)

## Decided

| Fact | Where |
|---|---|
| Two paths, one seam: trivially-copyable spans copy as raw bytes; everything else is visited. | ADR-016 §1 |
| One `visit` function per non-POD type; `Writer` and `Reader` are visitors over it. | ADR-016 §2 |
| The visit function is the reflection seam: P2996 would generate it, nothing downstream moves. | ADR-016 §2, ADR-005 |
| Every field has a name, passed first: `archive.field("mesh", value.mesh)`. `Writer`, `Reader` and `ReferenceVisitor` ignore it, so no byte changes; the editor's field visitor uses it. Decided 2026-10-26 for the inspector, built by S9-T14 (#164). The nameless `field(value)` stays as the root entry. | ADR-016 §2; [[Editor - Design]] § *Fields* |
| A field may carry labels, passed third: `archive.field("range", value.range, {.min = 0.0f, .max = 100.0f})`. `FieldLabels` holds a display name, a tooltip, a range, a drag speed and a colour flag. `Writer`, `Reader` and `ReferenceVisitor` ignore them, so no byte changes; the field visitor passes them to every `visit*` function. | Miguel, 2026-12-06 (S12-T5 `/card-start`); § *Field labels* |
| A `Vec3` is one field. `Writer` and `Reader` write its x, y and z as three floats, the bytes three named float fields wrote before, so a scene saved with `color.r`, `color.g` and `color.b` still loads. The field visitor gives it its own kind. | Miguel, 2026-12-06 (S12-T5 `/card-start`); § *Field labels* |
| A field's range is enforced where a single field is set, in the editor's `FieldSetter`, and not only by the inspector's widget. A rule across two fields is a range that `visit` works out from the other field's current value. This reverses S12-T5's "a range clamps the inspector only". | Miguel, 2026-12-23 (S14-T8); § *Field ranges* |
| Little-endian on disk and wire, no swap code, compile-time check documents it. | ADR-016 §3 |
| Blob header is `{magic, u16 formatVersion, flags}`; strings length-prefixed; `StringId` as raw `u64`. | ADR-016 §3 |
| Encoding adds no nondeterminism: same input bytes, identical output bytes. | ADR-016 §3 |
| Each blob kind (scene, pack) carries its own magic and version, so a pack change never strands a scene; a bump means re-bake or re-save. Per-type versions waited for non-regenerable content, which for scenes was T1's first kept save; S9-T18 (#174, 2026-10-31) shipped that save and re-armed the trigger instead of building versions, and on 2026-12-11 Miguel moved migration to between engine releases only: until the first release, the card that bumps a version rewrites the dev project's files (*Open questions*). The split shipped at S8-T1 (#126, 2026-10-11) as a `BlobKind` passed to each header call (*Blob kinds* below). | ADR-016 §4 as amended 2026-10-31 and 2026-12-11, partially superseded by [[ADR-025 - Content packs (.tepack and the runtime load path)]] §2; ADR-024 §8 |
| Type tags are macro-free `constexpr` strings hashed with `StringId` (FNV-1a/64). | ADR-016 §5, ADR-007 §1 as amended |
| Primitives and seam live in `core`; document schemas belong to their consumers. | ADR-016 §6, ADR-006 §1 |
| Disk identity (authoring-id + remap, opt-in UUID) is ADR-007's, not re-opened here. | ADR-007 §1 |
| Asset identity is a random 64-bit `ResourceId`; a reference to an asset is written as that id and remapped to a handle on load. | ADR-024 §2 |
| `Reader`'s sticky failure is a `std::error_code` in the `ReadError` category (`ReadStatus` until 2026-10-09). The sticky shape stays. | [[ADR-023 - Public error handling]] §2 |

## Design

### Surface (pinned 2026-08-22)

- `Writer` appends to a caller-owned `std::vector<std::byte>`; `Reader` walks a
  `std::span<const std::byte>` and fails soft: a truncated or malformed read returns a
  status, never asserts, because the input is data, not program state.
- Primitives: fixed-width integers, `float`/`double` (bit copy), `bool` as one byte,
  length-prefixed `std::string_view`/`std::string`, `StringId` as `u64`, raw byte spans.
- The bulk path takes `std::span<const T>` for trivially-copyable `T` and writes count plus
  bytes; the visited path is `visit(archive, value)` with the archive deciding direction.
- The header is written and checked by the same pair, so no consumer hand-rolls it.

### Blob kinds (decided at S8-T1, 2026-10-11)

`BlobKind` is `{u32 magic, u16 version}` in `BlobHeader.hpp`. It goes to each header call,
`writeHeader(kind, flags)` and `readHeader(kind, out)`, not to the constructor. Component
blocks and pack entries are read by a `Reader` over a slice that has no header, and a
constructor argument would make each of those readers name a kind it never checks.

- **Each kind's constant lives with its consumer** (ADR-016 §6): the scene kind with the scene
  asset (`SCENE_KIND` in `SceneAsset.hpp`, since S8-T3), the pack kind with the pack reader.
  `core/serialization` defines none.
- **The check is exact in both directions.** The magic is checked first, so a blob of another
  kind is `BadMagic`; a different version of the right kind is `BadVersion`, whether newer or
  older. There is no compatibility window, because a bump means re-bake or re-save (ADR-016 §4).
- The header is still 8 bytes and its layout did not change; only the values are per kind.

### Error surface (decided at S4-T6, 2026-08-27)

`Reader` carries its own error, a `std::error_code` in the `ReadError` category: `Truncated`,
`BadMagic`, `BadVersion`, and since S8-T3 (#127) `Malformed`, for bytes that are all present
but describe an invalid structure, such as a scene asset's entity table. It does not reuse
`FileError`. That enum's vocabulary belongs to
`platform`'s mount layer (`NoMount`, `IsADirectory`) and says nothing useful about a memory
buffer. Both travel as the same `std::error_code` type ([[ADR-023 - Public error handling]]).

The status is **sticky**. The first failure latches, every later read is a no-op, and out
params keep whatever the caller left in them. Reads return `void`, so the caller checks
`ok()` once at the end instead of per field. That is the shape a `visit` body needs, because
it enumerates many fields in a row and cannot branch after each one.

Length and count prefixes are `u32`, for strings and for the bulk path alike, so either caps
at 4 GB. Exceeding the cap is a `TE_CHECK` with a defined path (an empty write), never a
silent narrowing. v1 is the reason: `StreamWriter::writeString` wrote a `size_t` length that
`StreamReader::readBuffer` read back as a `uint32_t`.

### The visit shape

One function enumerates fields in a fixed order; both archives walk it. Field order **is**
the format, so reordering fields in a visit is a format change and rides the header version.
A Catch2 case pins that mechanically: it compares a visit's bytes against a hand-written
field-by-field write of the same value.

### How `visit` binds (decided at S4-T7, 2026-08-30)

**An ADL free function**, templated on the archive so one body serves both directions.

```cpp
template<typename Archive>
void visit(Archive& archive, Mesh& value) {
    archive.field("id", value.id);
    archive.field("name", value.name);
    archive.field("bounds", value.bounds);      // nested, visited too
    archive.field("indices", value.indices);    // std::vector, so the bulk path
}
```

**Names as built (S9-T14, #164).** Each archive's `field(std::string_view, T&)` forwards to its
nameless `field(T&)`, which stays as the root entry: `ComponentRegistry`'s payload hooks call
`writer.field(component)` with no enclosing `visit`. So nothing makes a `visit` body name its
fields; a nameless call there still compiles (`engine/core/include/TechEngine/core/serialization/Writer.hpp`).

The alternative was a `Serializer<T>` trait specialization. It was rejected because a
specialization has to be written inside the primary template's namespace, so every describing
type pays a close-namespace and reopen dance, and script types would pay it worst. ADL costs
nothing at the call site and is the shape a P2996 generator would emit (ADR-016 §2).

**The trait's one real advantage was a clean error**, and a concept recovers it.
`Visitable<T, Archive>` sits in `Visit.hpp`, and `field` falls through to `visit` behind a
`static_assert` on it, so an undescribed type is named rather than dumped as overload
resolution noise.

### Field labels (decided at S12-T5, 2026-12-06)

The inspector needs more than a name to draw a field well: a range to clamp a drag, a speed, a
display name, and whether three floats are a colour. Those facts live where the field is
declared, in its `visit`, as an optional third argument to `field`.

```cpp
archive.field("color", value.color, {.color = true});
archive.field("range", value.range, {.min = 0.0f, .max = 1000.0f, .speed = 0.1f});
```

- **The baseline.** Godot passes a property hint when a property is registered
  (`PROPERTY_HINT_RANGE`, `PROPERTY_HINT_COLOR_NO_ALPHA`). Unreal writes
  `meta=(ClampMin, UIMin, DisplayName)` on the `UPROPERTY`. Unity writes `[Range]` on the field.
  In all three the label sits beside the declaration, and in all three a colour is a value with
  its own widget. Ours does both. The rejected option kept labels in the editor's drawer registry
  by field index, which is the index coupling the registry replaces, and gives E11's script
  types no way to declare one.
- **`FieldLabels`** is an aggregate in `core/serialization`: `displayName`, `tooltip`, `min`, `max`,
  `speed` and `color`. Every member defaults to "no label". A range applies only when `min < max`, the
  test ImGui itself uses, and a speed of 0 means the inspector's default.
- **The archives.** Each named `field` takes `const FieldLabels&` with a default, so every
  existing `visit` compiles unchanged. `Writer`, `Reader` and `ReferenceVisitor` drop it.
  The field visitor passes it to each `visit*` function, read-only kinds included, because a
  display name applies to every kind.
- **A range** is enforced on every single-field edit (§ *Field ranges*).
- **The display name.** With no `displayName`, the editor derives one from the field's name: words split
  at each capital letter, a dot becomes a space, and the first letter is capitalised, so
  `luminousPower` reads "Luminous Power". That is Unity's rule. `displayName` points at the
  `visit`'s string literal, so the editor copies it into its own row.
- **The tooltip** shows while the field's label is hovered, as Unity's `[Tooltip]` and Unreal's
  `meta=(ToolTip)` do. It says what a person editing the value needs, such as its unit. Like
  `displayName`, it points into the `visit`, and the editor copies it into its row. Added at
  S12-T5 on Dec 6, by Miguel.
- **`Vec3`.** `Writer::write` and `Reader::read` gain a `Vec3` overload that writes three floats,
  and the field visitor a `Vec3` kind. With `color` set the inspector draws one colour picker;
  without it, three axis drags.

### Field ranges (decided at S14-T8, 2026-12-23)

A range used to clamp only the inspector's drag, so a camera could be left with its near plane
at 80 m and its far plane at 70 m. The check now has one home, and every ranged field uses it.
Built by S14-T8 (#305, `0f150b25`, Dec 23).

- **The check.** `FieldSetter::assign` (`apps/editor/src/edit/fields/FieldSetter.cpp`) clamps a
  number to its field's range before it stores it, and a `Vec3` on each axis. The inspector passes
  the same range to its drag widget, so a drag stops at the limit instead of jumping back.
- **An edit that changes nothing is not recorded.** The command compares the old value with the
  one that was stored, so typing past a limit the field already sits at leaves no record.
- **A rule across two fields** is a live range. `Camera`'s near plane stops just before its far
  plane, and a `SpotLight`'s inner angle stops 0.1° below its outer one, each worked out in
  `visit` from the other field. With several entities selected, each one uses its own values.
- **A live range must never close.** A range applies only when `min < max`, so a range that
  closed would leave its field with no limit at all. Each component keeps a small gap for this:
  the far plane is at least 0.02 m, and the inner angle at most 89.8°.
- **What bypasses it.** Scene load, gameplay code and the camera path commands write a component
  directly. A stored value is therefore not trusted: `Camera::getClipPlanes()` and
  `SpotLight::getCone()` return a valid pair whatever the fields hold, and rendering reads only
  those. A loaded value stays as it was saved until someone edits that field.
- **Left without a live range:** `CameraPathKey`'s `speedUp` and `slowDown`. When they add up to
  more than 1, both shrink to fit in the evaluator ([[Cinematics - Design]]). A live range would
  force an author to lower one before raising the other.

### `field` is the unifying member

`Writer::write` and `Reader::read` share no name, and the bulk path's types differ:
`span<const T>` on one side, `vector<T>&` on the other. So one visit body could not call
either archive as S4-T6 shipped them. `field` is the member added on both to fix that.

It probes with `if constexpr` for a `write`/`read` overload and falls through to `visit`.
**Probing the archive rather than the value is deliberate.** Testing for `visit` first would
put `std::visit` into the ADL set for any `std::string` or `std::vector` field, and that only
stays harmless while every `std::visit` overload happens to be SFINAE-friendly.

`field` takes `T&`, never `const T&`, because one body has to serve the reading direction.
The cost is that a `const` object cannot be written without a cast. That is inherent to
describe-once, not a gap.

### The drift guard, and what it cannot do

**Answered at S4-T7 (2026-08-30): a `static_assert(sizeof(T) == N)` at the top of the visit,
and only on types whose `sizeof` is stable.** Adding a field changes `sizeof`, so the build
breaks at the visit and somebody has to look. It is a tripwire, not a test.

| Limit | Consequence |
|---|---|
| It misses a reorder of two same-sized fields. | The struct and its visit disagree, the assert still passes, and the round-trip case is the only thing left that can catch it. |
| `sizeof` is not portable for a type holding `std::string` or `std::vector`. | MSVC and libstdc++ differ, and MSVC differs again by iterator-debug level. A constant there goes red on a CI leg that was never wrong. |

So the guard sits on the all-scalar types and the container-holding ones get the round-trip
case instead. **That split is the honest answer the card asked for, not a workaround.**

**Considered and not built:** an aggregate arity count through the brace-init trick. It is
portable, would reach the container-holding types, and costs about 15 lines of template
machinery. **Trigger:** the first visited type that holds a container and has no round-trip
case covering every field.

### What the M2 slice proves

A hand-made non-POD struct and a trivially-copyable one both round-trip: write, read back,
compare equal, and a corrupted or truncated buffer fails soft.

The unit cases stay in memory, because `core` sits above `platform` and a disk-touching test
would need a writable directory it does not otherwise want. S4-T7 also shipped a headless
App demo that round-tripped through a real file after `FileAccess::write` landed. The demo
body was removed in #63; the unit cases remain. No schema or compression was added.

### Composing with `FileAccess`

`FileAccess` moves bytes and `Reader` interprets them. Neither knows the other exists, and
`platform` sits below `core` (ADR-006 §1) so it could not call into serialization anyway.
They compose at the caller, with no glue, because they already speak the same types: `read`
fills a `std::vector<std::byte>` and `Reader` takes a `std::span<const std::byte>`.

```cpp
std::vector<std::byte> bytes;
const std::error_code readError = engine.files.read("assets://level.bin", bytes);
if (readError) {
    return;                            // the file never opened
}

Reader reader{bytes};                  // the vector converts to a span
BlobHeader header;
reader.readHeader(LEVEL_KIND, header); // the consumer's own BlobKind

std::uint32_t entityCount = 0;
reader.read(entityCount);
// ... more reads, none of them checked individually

if (!reader.ok()) {
    return;                            // reader.error() names which of the three
}
```

There are two failure surfaces and they stay separate on purpose. `FileError` answers "did
the file open", `ReadError` answers "did the bytes make sense". Checking the first is not
optional. On `NoMount`, `NotFound` or `IsADirectory` the out-param is left untouched, so a
reused buffer still holds the previous file's bytes. A read that *succeeds* replaces the
vector's contents, so reusing one across loads needs no `clear()`.

### The write path

`Writer` **appends** to the caller's vector, where `read` replaces it. Reusing one buffer
across saves means clearing it first. That asymmetry is the cost of letting the caller own
the destination, and it is what lets the finished vector go straight to `FileAccess::write`
and lets N3 reuse one pooled vector every frame.

```cpp
std::vector<std::byte> bytes;          // reused across saves: bytes.clear() first
Writer writer{bytes};
writer.writeHeader(LEVEL_KIND);
writer.write(entityCount);
// ... more writes

engine.files.write("assets://level.bin", bytes);
```

**This section read "No file lands before M3" until 2026-08-30**, and S4-T7 changed it:
`FileAccess::write` shipped at that card ([[File Access - Design]] § *Why the write split was
dropped*), so the M2 demo writes a real file. ADR-016 §6 carries the matching amendment. The
module boundary did not move. Serialization still produces and consumes bytes, and `platform`
moves them.

## Open questions

- **Compression layer** behind the header flags. Trigger: a measured bake-size or load-time
  problem (ADR-016 § *What would move*).
- **Per-type versions + migration.** The first non-regenerable content arrived with the
  editor's save (S9-T18, 2026-10-31), and Miguel re-armed the trigger at its `/card-start`. On
  2026-12-11 he narrowed it: migration runs between engine releases, never during development.
  Trigger now: the first engine release, or an external user project. Until then the card that
  bumps a version or changes a saved `visit` field rewrites the dev project's files itself,
  because an old version still fails with `BadVersion` and the editor refuses to save over a
  scene it could not load (ADR-016 §4 as amended 2026-12-11; [[Editor - Design]] § *Save, the
  unsaved marker and close*).

## References

- [[ADR-016 - Serialization (binary primitives & describe-once seam)]]: the decisions
- [[ADR-007 - v2 networking & ECS replication foundation]] §1 §2: identity and the
  three-fact registration seam this plugs into
- [[StringId - Design]]: the frozen hash and `fromValue`
- [[File Access - Design]] § *The write surface*: the file-writing seam
- [[v1 Code Audit]]: F1 (identity, the real v1 pain)
- Code: `engine/core/include/TechEngine/core/serialization/` holds the pair and the header
  (S4-T6) plus `Visit.hpp` and `field` on both archives (S4-T7) ·
  `engine/core/include/TechEngine/core/events/EventRegistry.hpp:15` (`EventWire`, the seam's
  first edge). The former App disk demo was removed in #63.
