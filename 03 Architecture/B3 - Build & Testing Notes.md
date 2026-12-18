# 🔧 B3: Build & Testing Notes

Working notes feeding the **B3 build + testing baseline ADR** (the *how*, executes
ADR-005/006). Decisions already made live in the ADRs (linked); this collects
**net-new conventions** + a scaffold checklist so B3 starts warm.

## CMake conventions (net-new here)

- **Link what you use.** Every target links *exactly* the libraries it **directly**
  uses (directly `#include`s / calls). **Never rely on transitive visibility for
  correctness**, e.g. `client` declares `base` itself, even though `base` is reachable
  via `platform`; otherwise a change to `platform`'s link visibility silently breaks
  `client`. Static libs dedup at the final exe link, so a direct edge costs nothing.
- **Link visibility rule:** `PUBLIC` if the dep appears in the target's **public
  headers** (propagate to consumers); `PRIVATE` if used only in `.cpp`. Applies to both
  `target_link_libraries` and `target_include_directories`.
- **Per-module include boundary** (from [[ADR-006 - v2 core architecture & module layout]] §3):
  `include/TechEngine/<module>/` **PUBLIC**, `src/` **PRIVATE**; a private include must
  not resolve for a consumer.
- **No `GLOB`**: explicit source lists (v1 F6).
  Re-tested 2026-08-24, rule stands: see *Source listing* below.
- **One shared `techengine_module()` helper** to stamp out the per-module boilerplate
  (include dirs, visibility, warnings) consistently.

## What B3 executes (decisions already in the ADRs: don't restate, link)

- **Toolchain / std / deps / CI / sanitizers / test framework** → [[ADR-005 - v2 tech stack & toolchain]]:
  C++20, MSVC + Linux/Clang CI matrix, **CMakePresets**, **FetchContent** (+ CI
  dependency **caching** (ccache / actions cache) or build times creep), Catch2 v3 +
  CTest, clang-format CI-enforced, clang-tidy advisory, `/W4` with warnings never fatal
  (ADR-005's 2026-10-09 amendment), ASan (Win) / UBSan+TSan (Linux).
- **Module/target graph + linkage** → [[ADR-006 - v2 core architecture & module layout]] §1:
  `base → platform → core → client → app` static libs + leaf exes (`runtime`, `editor`,
  `tests`), one linkage story, no engine DLLs.
- **Tests** → per-module Catch2 targets under CTest, **not core-only**; rendering
  verified by demo scenes + captures, not unit tests.
- **★ SDK smoke CI target** → compile a sample script against `TechEngine::sdk` **alone**; a
  private type leaking into the SDK fails CI (the F11 acid test, automated).
- **Test-bed = sample project(s)** loaded by `runtime`/`editor` (content), not a
  separate exe; `app` exposes a headless/sim-only mode (exercised by `tests`).

## CI operational notes (observed on the first real runs, 2026-07-24)

**Why the `push` → `master` backstop stays: it warms the shared ccache.** The obvious
argument for deleting it is redundancy: with "require branches up to date" on
([[ADR-009 - Branching strategy & merge rules]] §2), a squash-merge produces the tree the PR
already tested, so the backstop re-tests it. The reason to keep it anyway is **GitHub Actions
cache scoping**: a cache saved on a branch is visible to that branch and its children, but a
cache saved on the **default branch is visible to every branch**. PR runs restore only from
their own branch or `master`, so the backstop run is what keeps the cache every future PR
pulls from fresh. Delete it and each PR starts from whatever stale `master` cache was last
written, directly against ADR-008 §9's "CI time rides entirely on caching working".
(Backstop guarantees are ADR-009 §4; this is the *practical* reason, which that ADR doesn't
state.)

**clang-tidy runs on the Linux legs only, and a green leg says nothing about it.** The
MSVC-side tidy integration segfaults locally, so the Linux/Clang legs are the only place tidy
runs. Since #78 (Sep 8) its findings are warnings that never fail the leg
([[ADR-008 - v2 build & testing baseline]]'s 2026-10-09 amendment), so the only way to see them
is to read that leg's build log.

## Profiling builds (Tracy): the pin is two-sided

**Tracy `v0.14.1`** (`cmake/deps.cmake:117`), since #46 on 2026-08-24. This line said `v0.13.1`
until 2026-10-09, because nothing recorded the bump. Recorded here because it is the one dep whose
version is **not** a local matter: Tracy compiles its wire `ProtocolVersion` into client *and*
consumer, so the **Tracy desktop app / `tracy-capture` in use must be the same release**:
a mismatched pair connects to nothing, silently. Bumping the tag means re-downloading the
app ([[ADR-013 - Profiler (Tracy-backed instrumentation)]] §1). Neither tool is built here.

Observed on the first `TE_PROFILE=ON` build (2026-08-03, S3-T3, MSVC only):

- **Default builds are untouched**: the fetch is `if(TE_PROFILE)`-guarded, so `build/windows`
  has no `tracy-src` at all.
- **`/W4 /WX` needed no exemption.** CMake 3.28 emits `-external:W0` beside `-external:I` for
  SYSTEM includes, and Tracy marks its own include dir SYSTEM. No `te_warnings` change. `/WX`
  itself was removed later, in #78.
- **Editing `deps.cmake` invalidates CI's dep cache once**: `ci.yml`'s key is
  `hashFiles('cmake/deps.cmake')`, so the next run re-clones every dep. One-time, per edit.
- **`linux-profile` is unverified and CI never builds it.** The profiled config can rot
  silently on the Clang leg; the named antidote is a nightly profile leg (ADR-008 §9).

### Overhead: measured 2026-08-08 (S3-T6)

`windows-release`, MSVC, one machine, median of 3 runs each.

| Build | µs/frame | vs OFF |
|---|---|---|
| `TE_PROFILE=OFF` | 0.0206 | - |
| ON, no consumer connected | 0.0339 | +0.0133 µs · +65% |
| ON, `tracy-capture` attached | 0.1583 | +0.1377 µs · +669% |

**What the loop was doing**: it is the denominator, so it is half the number. Unpaced (the
60 Hz spin pacer deleted), `advance` fed a synthetic `FIXED_DELTA_TIME` so every frame runs
exactly one fixed tick, `-DTE_LOG_ACTIVE_LEVEL=6` so no log line executes, 100 000 frames.
Per frame: **5 zones + 1 frame mark**: `FrameLoop::advance` · `FixedSteps` · `MakeVisible` ×2 ·
`Retire` · `TE_PROFILER_FRAME`. The harness was a throwaway local patch; none of it merged.

**Against ADR-013 §6's < 5% bar: 0.1377 µs on a 16.6 ms frame is 0.0008%.** Passes by ~6000×.

**The +669% is real and says nothing about the profiler.** The denominator is a loop doing
0.02 µs of work, so §6's *ratio* form is not evaluable at M1; the absolute per-frame cost is
the checkable figure until the loop has real per-frame content. It becomes a ratio again at
M2's task graph and R1's renderer, which is when §6 says to re-run this anyway.

Two things the three-way split shows, neither of them a problem:

- **Disconnected costs 2.2 ns per call site** (13.3 ns ÷ 6). That is `TRACY_ON_DEMAND`'s
  early-out, and it lands on Tracy's own quoted ~2.25 ns/zone almost exactly.
- **Connected costs ~23 ns per record** (137.7 ns ÷ 6), ~10× the disconnected path: the queue
  write plus the serialisation thread. Not chased; §6 is not missed, so there is no cause to
  name.

The ON builds also compile in S3-T5's global `new`/`delete` replacement, so the delta covers
every allocation as well as every zone. This loop allocates nothing in steady state, so that
contributes ~0 **here**, which will not survive the first system that allocates per frame.

## Source listing: re-tested 2026-08-24 (S4-P2)

The **No `GLOB`** rule above came from v1's F6 and was never re-tested against v2. S4-P2
tested it. **The rule stands, unchanged.** What did change is
[[ADR-008 - v2 build & testing baseline]] §2, which stated the rule without ever naming the
condition that would reopen it. It now carries one.

### What the tree costs today

Measured across the whole repo at engine `a0d1d1b3`:

| Measure | Value |
|---|---|
| Tracked `.cpp` and `.hpp` files | 74 |
| Commits on `master` | 54 |
| Commits that added a source file | 21, median 2 to 3 files each |
| `.cpp` files on disk missing from a `SOURCES` list | **0** |
| Headers on disk missing from a `HEADERS` list | **4** |

The explicit list costs roughly **one added line per new file**, and it has never once been
wrong for a `.cpp`. That is the entire tax the alternatives exist to remove.

The four header misses are `base/src/diagnostics/{FormatBuffer,LogInternal,SourceName}.hpp`
and `core/tests/events/AssertCapture.hpp`. `HEADERS` is IDE grouping only
(`cmake/techengine_module.cmake:3`), so nothing builds differently. `sdk` and
`tests/support` list no headers at all, and that is correct: both are INTERFACE targets.

### The three options

| Option | Cost here | How it fails |
|---|---|---|
| **Explicit lists** (current) | ~1 line per new file | An unlisted `.cpp` fails **loud** at link. It is silent only when nothing references its symbols. |
| **`CONFIGURE_DEPENDS` glob** | A directory re-scan on every build | The portability guarantee does not exist. See the quote below. |
| **Generator script** | A new tool, plus a CI check to catch a stale list | It trades a one-line edit for a tool to maintain, and drift only becomes visible when CI runs. |

CMake's own documentation is the deciding evidence against the glob. It says plainly:

> "We do not recommend using GLOB to collect a list of source files from your source tree."
> ([`file()` command reference](https://cmake.org/cmake/help/latest/command/file.html))

The same paragraph adds that `CONFIGURE_DEPENDS` may not work reliably on all generators, and
it **declines to name which generators do work**. That silence is the finding. Our two legs
are both Ninja and would very likely work today, but there is no contract to hold CMake to,
and a future generator move would be a second F6.

### The one case where the explicit list fails silently

A `.cpp` whose only job is **self-registration** has no symbol that any other TU references.
Forget to list it and it does not fail to link. It simply is not there, and the type it would
have registered is missing at runtime.

This is not hypothetical here. ADR-016's type-registration seam, and the event and component
registries, are exactly that shape.

**The fix, when it arrives, is a CI staleness check, not a glob.** A glob would solve it by
removing the list, which costs the filtering the list does: a throwaway demo `.cpp` under
`src/` must not enter the build. A check keeps both.

### Decided

- **`SOURCES` and `HEADERS` both stay explicit.** One mechanism, not two. Relaxing `HEADERS`
  alone was considered and declined: it buys back cosmetic drift at the price of a second
  rule inside the same helper.
- **`CONVENTIONS.md` is unchanged.** Its *CMake* section already carries the rule, correctly.
- **The four drifted headers ride along** with the next card that touches `base` or `core`.
  They are IDE grouping only, so they may sit a while, and that is acceptable.

## Code coverage (S4-P3, 2026-08-27)

Clang source-based coverage on the Linux leg. The instrumentation flags ride `te_warnings`
(`cmake/coverage.cmake`), so first-party targets are measured and FetchContent deps never are.
`techengine_test()` appends each test exe to a global `TE_TEST_TARGETS` property and
`cmake/coverage_report.cmake` builds llvm-cov's `-object` list from it, so a new module needs
no coverage edit.

**The gate is 85% of changed lines, not of the project.** A global threshold falls every time
`client` grows, because rendering is proven by demo scenes rather than unit tests, and a gate
bypassed weekly teaches nothing. `diff-cover` computes it against the merge base.

The run now prints that verdict and nothing else. A whole-project `llvm-cov report` table used
to print beside it and read as the cause of the failure, which it never was: its exit code was
ignored. Removed 2026-08-29. The lcov export and the browsable HTML stay whole-project, because
`diff-cover` needs the full report to intersect against the diff.

### The bypass and the floor

**The bypass is `[skip-coverage]` in the pull request description.** It is the **first step of
the job**, before a single apt package, and every later step carries a guard against its output.
A bypassed run finishes in seconds instead of spending about two minutes on clang, `diff-cover`
and an instrumented build to reach a conclusion it already had.

**It skips steps, never the job,** because a job-level `if:` can only read the frozen event
payload (*The bypass reads the API* below). Until S8-D3 there was a second reason: `sanitizers`
needed this job to succeed. No job depends on `coverage` any more. The cost of that shape is
that a bypassed run reports no percentage and uploads no HTML, which is the trade taken
knowingly: the old shape built everything to print a figure it was about to ignore.

**On a `master` push or a dispatch the job only builds.** There is no diff to score, so the
bypass, the `Coverage` step and the upload are `pull_request`-only, and the run exists to save
the `linux-coverage` ccache that PRs restore (*Four legs start every PR cold*, below).

**Below 10 changed measurable lines the gate stops scoring and passes.** Measurable means the
changed lines that carry coverage mapping, which is the set the percentage is computed over. At
four of them one line is worth 25 points, so a rename plus one unreachable error branch reads as
a failure with nothing to fix. The floor is `TE_COVERAGE_MIN_LINES`, added 2026-08-29. Its count
is `diff-cover`'s own `Total`, parsed rather than recomputed, so the floor and the percentage
cannot disagree about what changed. A parse miss falls through to the normal verdict, never to a
pass.

`coverage_report.cmake` checks its own bypass before the floor. That path is local-only now,
since CI bypasses by never reaching the step, but the order still holds there: an explicit signal
should be what the log reports, not an automatic fallback that happened to fire first.

### What the gate excludes

**Test sources only.** `coverage_report.cmake` drops them twice: by llvm-cov's filename regex
and by name in `diff-cover`'s `--exclude`.

**`engine/app/src/App.cpp` was the one other exclusion, removed by #125 (`82d7a11c`,
2026-10-09, S7-P1).** #59 added it while `App.cpp` still held the demo blocks, which no CI job runs,
and a card that shipped one landed near 55% ([[Window - Design]]). #63 then moved the demos to
`apps/runtime/src/demo/`. Since then `App.cpp` holds only the lifecycle, which
`engine/app/tests/AppTests.cpp` drives, so the exclusion was hiding tested code from the gate.

The move did not end the problem. `apps/runtime/src/demo/` was measured and no test drove it,
which is why #111 and #117 shipped with `[skip-coverage]`. S8-T14 (Oct 11) deleted the
directory, so that cause of a skipped gate is gone.

### Running it locally

Two commands, and CI runs the identical target. Threshold, base branch, the floor and the
bypass all reach it through the environment, so there is no second code path to drift. Only
where CI *sources* the bypass is CI-specific, and that is the next section.

```bash
cmake --preset linux-coverage
cmake --build --preset linux-coverage --target coverage
```

The browsable per-file report lands at `build/linux-coverage/coverage/html/index.html`.

### The bypass reads the API, not the event payload

Found 2026-08-29, on a bypass that would not take. `github.event.pull_request.body` is the
**event payload**, and the payload is frozen at the instant the event fired. Adding
`[skip-coverage]` to an already-open pull request therefore changed nothing. Worse, **"Re-run
all jobs" replays that same stale payload**, so no number of re-runs could ever see the edited
description. The only thing that worked was a new commit.

The Coverage step now asks the API for the live body with `gh pr view`, which is why the job
carries `pull-requests: read` and pins `GH_REPO` (the PR checkout is a detached merge ref, so
there is nothing to infer from). The flow is: edit the description, then **Re-run failed jobs**.
No commit. That also re-runs the build and sanitizer legs, which were skipped when coverage
failed, so the PR ends up fully green.

`edited` was deliberately kept out of the `pull_request` trigger. It fires on **title** edits
too, so fixing a typo would buy a full nine-leg matrix run, three of them Windows at 2×. One
manual click is cheaper than that against a ~2k minute month.

### Setup, and the four things that bit

Miguel develops on Windows, so local coverage means WSL. **Use Ubuntu 24.04**, because
`ubuntu-latest` is 24.04 and 22.04's libstdc++ 11 has neither `<format>` nor
`chrono::clock_cast`, so the tree does not compile there at all.

- **`diff-cover` is pinned to the version CI pins**, checked at configure time rather than
  after a build and 183 tests. The distro package is older and its CLI differs: it wants
  `--markdown-report FILENAME` where this expects `--format markdown:PATH`. Install with
  `pipx install diff-cover==10.5.1`, then `pipx ensurepath` and a new shell.
- **Set `core.autocrlf true` in WSL** when working through `/mnt/c`. Windows has it on and
  there is no `.gitattributes`, so the working tree holds CRLF while the index holds LF. WSL
  git defaults to `false`, sees every line of every file as modified, and diff coverage then
  measures the entire codebase instead of the diff.
- **Never build with `sudo`.** It leaves root-owned files in `build/` and in the tests' own
  `/tmp/TechEngineTests` scratch root, and the next ordinary run fails on permissions for an
  unrelated-looking reason. `/mnt/c` needs no elevation.
- **`llvm` is a separate apt package** from `clang`, and `llvm-profdata` must match clang's
  major version or the merge fails on an unsupported profile format.

### First numbers, 2026-08-27

Measured locally on `linux-coverage`, 183 of 183 tests passing under instrumentation.

| Scope | Regions | Lines |
|---|---|---|
| Whole project | 85.57% | 94.80% |
| The serialization card's diff (`4928447c...`) | - | 91% of 365 changed lines |

That second row is the useful one: real work on this codebase clears the 85% bar without
being written for it. **The CI minute cost is still unmeasured**, because the job has not run
yet. It belongs in this section once it has.

## ccache keys (S4-P1, #76, S7-P10)

The key is `v2-<leg>-<hash of cmake/deps.cmake>-<sha>` with `append-timestamp: false`, and it
restores by the `v2-<leg>-<deps hash>` prefix. Every run saves a fresh snapshot, so engine
TUs stay warm as well as dependencies. That makes storage the cost, and two pieces bound it:

- **`cache-prune` in `ci.yml`** keeps the newest entry per key family on the run's own ref and
  deletes the rest. A family is the key without its trailing hash, sha and `-` segments.
- **`cache-cleanup.yml`** deletes every entry on `refs/pull/N/merge` when the PR closes.

**Why per ref.** A PR can read caches from its own merge ref and from `master`, nothing else.
A closed PR's entries are therefore unreadable, and only the newest `master` snapshot per leg
is ever restored. On a dry run on Oct 1, 2026, the steady state on `master` was eight
entries and about 730 MB, and an open PR adds at most one entry per leg. Since S8-D3,
`master` also holds one entry for each of the four PR-only legs.

### Four legs start every PR cold (S8-P6, 2026-10-16)

`diff coverage`, `linux UBSan`, `linux TSan` and `win ASan` never restore a cache on a PR's
first run. Each has its own key family, and a run restores only from its own ref or `master`.
**`master` never writes those families**, because the four jobs are `pull_request`-only
(`ci.yml` `coverage:` and `sanitizers:` `if:`). The entry a PR saves lives on
`refs/pull/N/merge`, so it warms only that PR's later pushes, and `cache-cleanup.yml`
deletes it when the PR closes. The next PR starts cold again.

PR #139's two runs on Oct 15 show the size of it. Run 38807657731 was the first push;
run 38809485445 came 14 minutes later on the same PR and restored the first run's entries.

| Job | Build, cold → warm | Job, cold → warm | Billed, private rules |
|---|---|---|---|
| `diff coverage` | 227 s → 36 s | 5:16 → 2:07 | 6 → 3 |
| `linux UBSan` | 110 s → 26 s | 2:52 → 1:50 | 3 → 2 |
| `linux TSan` | 200 s → 22 s | 5:13 → 1:41 | 6 → 2 |
| `win ASan` (×2) | 222 s → 28 s | 8:18 → 5:05 | 18 → 12 |
| **Total** | | | **33 → 19** |

**Measured in billed minutes, warming them on `master` did not pay.** Running the four jobs on
every `master` push costs at least the warm column, about 19 billed minutes per merge, and
saves at most about 14 on the next PR's first run.

**Reversed by S8-D3 (Oct 19), because minutes are not the cost.** The repository is public and
its runners report 0 billable minutes (§ *CI cost per code PR, re-measured*), so the trade is
wall time against cache storage, and wall time is what Miguel waits on before every merge. #146's
PR run (39300560487) took 17.5 minutes with 0 cache hits on all four legs, against 14.5 for
#142's. #143 had just made every call cacheable, which only helps where a cache exists, and on
these legs it meant compiling Jolt cold without its precompiled header. So the four legs now
also run on every `master` push and dispatch, `diff coverage` there builds without scoring a
diff, and no leg waits for `diff coverage` any more
([[ADR-008 - v2 build & testing baseline]]'s amendment of Oct 19).

**Measured after S8-D3 (#147, Oct 19-20)**, one run per row:

| PR run | End to end | The four legs' cache hits | Their Build step |
|---|---|---|---|
| #146, before S8-D3 | 17.5 min | 0% | 268-316 s |
| #147, gate removed, still cold | 9.9 min | 0% | 283-345 s |
| #148, first push after `master` saved them | **4.9 min** | 99.76% (one changed file) | 9-18 s |

On #148 the critical path is `win ASan`'s **test** step (203 s), not a build. S11-D5 took
`[stress]` off that leg (§ *Test tiers*).

**Storage:** `cache-prune` keeps one entry per family on `master`, so four families add four
entries. Checked at #149's merge (Oct 20): the prune deleted 9 stale entries, `master` held
exactly one `ccache-v2-<leg>` per leg (eight), and all of `master`'s caches came to about
1.27 GB. **If the repository goes private**, the `master`
run becomes a build-only warm job or a nightly one.

### Jolt's precompiled header is never cached (S8-P7, 2026-10-19)

Every build has had **139 uncacheable calls**. They are Jolt's 138 TUs plus the object that
builds Jolt's PCH. Jolt's own CMake (`Jolt/Jolt.cmake`) calls `target_precompile_headers(Jolt
PRIVATE Jolt.h)` on every config except `ReleaseCoverage`. ccache refuses a PCH unless its
`sloppiness` setting allows it, and ours is the default, which is empty. Its log says so for
each call: the PCH object needs `pch_defines,time_macros`, and each TU that uses the PCH needs
`time_macros`. All 139 are counted as `Could not use precompiled header`.

Measured on Oct 19 in the cloud sandbox, `linux-debug` with clang-tidy on as CI runs it, on
engine `39943f19`. Each shape had a fresh cache dir and two builds from an empty build dir.

| Shape | Cacheable | Warm hits | Cold build | Warm build |
|---|---|---|---|---|
| As CI runs it today | 276 / 415 | 276 / 276 | 254 s | 135 s |
| `CCACHE_SLOPPINESS=pch_defines,time_macros` and `-Xclang -fno-pch-timestamp` | 415 / 415 | 415 / 415 | 244 s | 115 s |
| `CMAKE_DISABLE_PRECOMPILE_HEADERS=ON` | 414 / 414 | 414 / 414 | 274 s | 114 s |

Either fix saves about 20 seconds on a warm Linux build. Without the PCH, a cold build
costs about 30 seconds more. Each time is one sample on a shared machine, so read the
seconds as rough. clang-tidy is still most of the warm build, and ccache never caches it.

The sloppiness shape was tested only together with `-fno-pch-timestamp`, which ccache's manual
requires for clang. The first shape is a `ci.yml` edit; the second is a `cmake/deps.cmake`
edit, or a `DISABLE_PRECOMPILE_HEADERS` property on the `Jolt` target only. S8-T21 (#143,
`83ba4d47`, Oct 19) takes the second shape, on the `Jolt` target only, because it covers the
MSVC legs too and its own PR tests it, where a `ci.yml` edit is not.

The Windows legs had also reported 139 uncacheable calls out of 410 (run 39162335162), with no
reason in their `ccache -s`. #143's own run (39231921663) confirms the PCH was the cause there
too: `win-msvc Debug` reports 3 uncacheable calls out of 409, and `linux-clang Debug` reports
414 of 414 cacheable. The last 3 Windows calls still have no logged reason. What it saved on CI is in
*What #143 saved on CI*, below. **On a PR it first made things
worse:** the four PR-only legs had no cache to hit, so they compiled Jolt cold without the PCH,
and #146's PR run took 17.5 minutes against #142's 14.5 (*Four legs start every PR cold*).

### What #143 saved on CI (S8-P10, 2026-10-20)

Read from the Actions API: `ccache -s` and the `Build` step's duration, one sample each. The
`master` pair is run 39162335162 (#142's merge, before #143) against run 39294075221 (#144's
merge), the first `master` run warm under the deps hash #143 changed. The PR pair is #142's run
39161117189 against #146's first run 39300560487, the first code PR after that.

| Leg | Cacheable | `master` hits / misses | `master` build | PR hits / misses | PR build |
|---|---|---|---|---|---|
| `linux-clang Debug` | 276/415 → 414/414 | 263/13 → 414/0 | 203 → 116 s | 263/13 → 405/9 | 203 → 118 s |
| `linux-clang Release` | 276/415 → 414/414 | 263/13 → 414/0 | 189 → 154 s | 263/13 → 405/9 | 144 → 173 s |
| `win-msvc Debug` | 271/410 → 406/409 | 258/13 → 406/0 | 46 → 27 s | 258/13 → 397/9 | 32 → 28 s |
| `win-msvc Release` | 271/410 → 406/409 | 258/13 → 406/0 | 47 → 23 s | 258/13 → 397/9 | 41 → 28 s |

- **`linux-clang Debug` gained the most: about 85 s, on both pairs.** That is four times the
  20 s the sandbox measured, plausibly because the runner has fewer cores for Jolt's 138 TUs.
- **`linux-clang Release` did not get reliably faster** (−35 s on `master`, +29 s on the PR).
  With every call a hit it still builds for 154 s, so something ccache does not cover sets
  that leg's time; clang-tidy is the known candidate ([[Backlog]], *Builds, not tests, set CI
  wall time*). This data cannot separate the two.
- **Windows saved 4 to 24 s.** Its build step was already short.
- **Windows still has 3 uncacheable calls out of 409**, on every run after #143, `master` and
  PR alike. `ccache -s` still gives no reason.
- The `master` pair flatters the change: #144 changed only comments, so its run missed nothing,
  while #142's missed 13. The PR pair, with 9 and 13 misses, is the fairer comparison.

### How it got here

| Shape | What went wrong |
|---|---|
| Timestamped key (default) | Every run saved under a fresh name: 111 entries and 3.62 GB in four days. |
| `v1-<leg>-<deps hash>` (S4-P1, Aug 28) | The count held, but entries were write-once and froze at 21% hits. |
| `v2-...-<sha>` (#76, Sep 6) | Hits recovered, but nothing deleted old snapshots. The cap filled on Oct 1 with 10.77 GB, of which 6.2 GB sat on closed PRs. |

### Recovery

A runner image that bumps clang or MSVC invalidates every entry. That now heals itself: one
cold run per leg saves a fresh snapshot. Bump `v2` to `v3` only to discard entries that are
known to be bad. The prune treats `v2` and `v3` as different families, so after a bump the
old `v2` entries on `master` have to be deleted by hand.

### ccache on Windows is installed before the action (#261, Dec 10)

`ccache-action` unpacks its Windows binary with `unzip`, which Git for Windows 2.56.1 stopped
shipping, so the action fails on `windows-2022` images from 20261207 on
(hendrikmuhs/ccache-action#487). The Windows jobs of `build-test` and `sanitizers` now download
ccache 4.13.6 with PowerShell, check its SHA-256, extract it with `Expand-Archive` and put it on
`PATH`. The action's default `install: detect` then finds it and skips its own install. The step
goes once the action extracts without `unzip`; a ccache bump changes its version and checksum.

## Docs-only PRs (S4-P4, 2026-08-28)

A change that cannot alter a build artifact does not get a build. `ci.yml` carries
`paths-ignore` for **three** paths: `**.md`, `.claude/**` and `.github/workflows/**`.
Everything else still runs the full matrix, `.gitignore` and `.githooks/` included. The rule
itself lives in `ci.yml`'s header, not here, because a fresh clone has no `docs/` (ADR-012 §1).

> **Corrected 2026-08-29.** This section shipped saying "the workflow files included, still
> runs the full matrix". That was true when it was written and false hours later: the third
> path landed the same day and nothing swept the note. Workflow files are now the one thing
> that does **not** get a build.

`ci-docs.yml` is the other half. A workflow skipped by a path filter never reports its
contexts, and a required context that never reports leaves the PR pending rather than
mergeable, so a stand-in has to report the same names. It is one matrix job spelling all nine.

**Cost, measured on #52:** **9 billed minutes against 16.1** for a real run. The saving is
about 44%, not the ~100% the card assumed, because GitHub rounds **every job up to the
nearest minute** and nine trivial jobs are still nine jobs. The cheaper shape, if that stops
being enough, is one job posting nine check runs through the Checks API for ~1 minute, at the
price of a token permission and more moving parts.

### Four things that bite

- **`ci.yml` is never tested by its own PR.** It excludes `.github/workflows/**`, so breaking
  the YAML, renaming a leg or dropping a job still shows nine green checks from the stand-in
  and merges clean. It is worse than it looks: `ci-docs.yml` hardcodes the nine context names,
  so renaming a leg silently uncovers it and every later docs-only PR hangs unmergeable with
  no clue why. Same shape as S4-P1, whose fix merged its own verification out of reach.
  **The merge does not test it either**, because the push filter excludes the same paths.
  Land workflow edits alone, then run `ci.yml` by `workflow_dispatch` on `master` and read
  that run before building on the change ([[ADR-009 - Branching strategy & merge rules]]'s
  2026-10-09 amendment). See *What a dispatch covers* below.
- **`ci-docs.yml` is the opposite: it does run on its own PR.** It has no path filter, and a
  `pull_request` run uses the PR's copy of the workflow. #104 (S7-P9) is the evidence: its own
  run reported the nine contexts from the file it had just fixed. So a wrong context name in
  it hangs that PR pending, which is loud. The quiet case is a PR that also touches code,
  because `scope` then stands the stand-in down and the edit waits for the next no-code PR.
- **A skipped matrix job does not expand.** Measured on #49's push run, where `sanitizers`
  was skipped by its `if:`: it reported **one** check literally named `matrix.name`, and
  `win ASan` / `linux UBSan` / `linux TSan` reported nothing at all. A skipped *plain* job is
  different and does keep its context (`diff coverage` came back `skipped`). Seven of the nine
  required contexts are matrix legs, so gating the real jobs with `if:` would hang every
  docs-only PR. This is why the stand-in is a separate workflow. A skipped plain job is also
  harmless to the merge box, because GitHub documents a skipped required check as passing. So
  `diff coverage` does not keep its bypass inside the job to protect its own context;
  `ci.yml`'s comment on that job gives the two real reasons.
- **The no-code list is spelled three times.** `paths` fires when *any* changed file matches,
  while `paths-ignore` skips only when *all* of them do, and Actions has no "all changed files
  match" filter. Until 2026-08-29, a mixed PR therefore ran both workflows, and the merge box
  took whichever run reported last. Since then `ci-docs.yml` has no path filter; its `scope`
  job reads the real diff, so exactly one workflow reports. The price is that the list lives
  in `ci.yml`'s two `paths-ignore` blocks and in `scope`'s regex, and the three must match.

### What a dispatch covers (verified 2026-10-09, S7-P4)

- **A workflow-only merge draws no `ci.yml` run.** #110 (`16b934d6`) and #112 (`8c32ea7b`)
  each produced a `ci-docs.yml` push run on `master` and no `ci.yml` run.
- **No `workflow_dispatch` had ever run** before 2026-10-09. Both merges were first exercised
  by the next code PR, which is the gap the ADR-009 amendment closes.
- **A dispatch runs the same jobs as a `master` push.** Until S8-D3 that was clang-format,
  the four build legs and `prune caches`, with `diff coverage` skipped and the sanitizer matrix
  collapsed to one skipped `matrix.name` (#120's push run, `37971487921`, Oct 9). Since S8-D3
  it is every leg, the sanitizers included, and `diff coverage` builds without scoring. So a
  dispatch now checks every job except the diff gate, which only a code PR runs.
- No dispatch was triggered to show this, because on an unchanged `master` it would have
  repeated #120's push run.

## Cached apt install (#112, 2026-10-01; v2 since #261)

**#112 (`8c32ea7b`) replaced `apt-get update && apt-get install` on all three Linux jobs**
(`build-test`, `coverage`, `sanitizers`) with `awalsh128/cache-apt-pkgs-action`, each step
capped by `timeout-minutes: 5`. The mirror was what stalled, and the action never touches it
on a cache hit: it restores the `.deb`s. Only a miss runs `apt update` and installs.

**#261 (`5b3e0dd`, Dec 10) moved all three steps from `@v1` to `@v2`.** `ubuntu-latest` now
resolves to ubuntu-26.04, where v1's frozen resolver mis-resolved a package
(awalsh128/cache-apt-pkgs-action#218), installed nothing, reported success and cached the empty
install, so `linux-clang Release` failed with `glxinfo: not found`. v2 installs the names as
given, runs `apt update` before a fresh install, and fails the step instead of caching a failed
install. Its inputs are the same. Stay on v2.

**`xorg-dev` became an explicit list**: `libx11-dev`, `libxrandr-dev`, `libxinerama-dev`,
`libxcursor-dev`, `libxi-dev` and `libxext-dev`, which is exactly what GLFW 3.4's CMake checks
for. A configure that fails with "headers not found" means GLFW grew a dependency: add its
`-dev` package to all three lists, not `xorg-dev` back. `ci.yml`'s comment on
`build-test` says the same.

**Measured effect** (S8-P2, Oct 13), over every successful first-attempt PR run of `ci.yml`
from Sep 15 to Oct 13, 21 before the merge and 25 after:

| Install step, per run | Before #112 | After |
|---|---|---|
| Mean across the run's Linux jobs, median run | 20.8 s | 12.2 s |
| Slowest Linux job, median run | 30 s | 20 s |

A cache miss still costs a full install: the worst run since then took 56 s (Oct 8).

**Open, and Miguel's call: pinning.** `@v2` is a third-party major tag that its owner can
move. It can be pinned to a release tag or to a full commit sha, and nothing has been decided.

## CI cost per code PR, re-measured (S8-P2, 2026-10-13)

The lane's cost model uses **16.1 billed minutes per code PR**
([[Autonomous Lane - Design]] § *Cost model*). Recomputed from the Actions jobs API with
private-repo rules (each job rounded up to a whole minute, Windows ×2), over the same 46 runs:

| Run | Jobs | Billed-equivalent minutes |
|---|---|---|
| PR run, before #112 (21 runs) | 9 | median 43, range 32-56 |
| PR run, after #112 (25 runs) | 10 (`prune caches` added) | median 49, range 32-60 |
| `master` push after the merge (5 runs, Oct 11-13) | 6 | 20-25 |

**A code PR is therefore about 70 minutes under those rules, roughly four times 16.1.** The
three sanitizer legs and the three Windows jobs are most of it. Re-runs and red runs come on top.

**But the repository is public**, and GitHub's run-timing API reports **0 billable
milliseconds** for every run checked, from Aug 27 to Oct 13. Standard GitHub-hosted runners
are free for public repositories, so the ~2,000-minute budget that ADR-008 §9 sets for a
private repo may not bind at all. Only the account's billing page can confirm this, and the
cost rows that cite 16.1 wait on that answer. Those rows are in [[Autonomous Lane - Design]],
[[Autonomous Lane - Routine Prompt]] and [[Planning Workflow - Artifact Gate]].

## `<format>` header weight (S4-T1, 2026-08-29)

One TU per header, holding that single `#include` and nothing else. Flags copied verbatim
from `build/windows/compile_commands.json` (Debug), minus `/Zi`. Best of 7 on MSVC, best of 5
on Clang, each after a warm-up pass. The preprocessed line count is the half that does not
move with machine load, so trust it over the milliseconds.

### The finding: `<chrono>` already contains `<format>`

Adding `#include <format>` **after** `#include <chrono>` changes the preprocessed line count
by exactly zero. That holds on both toolchains. It is the whole result, and the timings below
only put a price on it.

`diagnostics/Log.hpp` and `time/Clock.hpp` both include `<chrono>`. Every TU that logs, or
that reads the clock, has therefore already paid for `<format>` in full.

This also rules out one of the three options S4-T1 was written to weigh. "Drop `<format>`" is
not reachable while `Log.hpp` carries a `std::chrono::system_clock::time_point` member.

### MSVC 19.38, Debug, best of 7

Baseline (empty TU) is 35 ms.

| TU | ms | Δ | PP lines |
|---|---|---|---|
| `<format>` | 813 | +778 | 59,483 |
| `<chrono>` | 1204 | +1169 | 73,297 |
| `<chrono>` then `<format>` | 1214 | +1179 | **73,297** |
| `math/Math.hpp` | 463 | +428 | 46,119 |
| `math/Format.hpp` | 994 | +959 | 76,526 |
| `stringid/StringId.hpp` | 468 | +433 | 44,274 |
| `stringid/Format.hpp` | 1024 | +989 | 67,241 |
| `diagnostics/Assert.hpp` | 868 | +833 | 59,623 |
| `diagnostics/Log.hpp` | 1285 | +1250 | 73,491 |
| `time/Clock.hpp` | 1239 | +1204 | 73,316 |
| `Log.hpp` + `Math.hpp` | 1384 | - | 90,443 |
| `Log.hpp` + `math/Format.hpp` | 1391 | - | 90,533 |

### Clang 18 / libstdc++, best of 5

Baseline is 36 ms. Same shape, larger numbers.

| TU | ms | PP lines |
|---|---|---|
| `<format>` | 1572 | 55,403 |
| `<chrono>` | 2059 | 82,213 |
| `<chrono>` then `<format>` | 2075 | **82,213** |
| `math/Math.hpp` | 1317 | 44,051 |
| `math/Format.hpp` | 2134 | 83,256 |
| `diagnostics/Log.hpp` | 2034 | 82,476 |
| `time/Clock.hpp` | 2092 | 82,242 |
| `Log.hpp` + `Math.hpp` | 3089 | 110,112 |
| `Log.hpp` + `math/Format.hpp` | 3177 | 110,223 |

### What a separate formatter header actually buys

It only pays in a TU that includes the type and does no logging.

| The TU already includes | Folding the formatter in costs, MSVC | Clang |
|---|---|---|
| `Math.hpp`, no logging | +531 ms | +817 ms |
| `Math.hpp` and `Log.hpp` | +7 ms, +90 lines | +88 ms, +111 lines |

The call went to **fold back**, and the merge landed inside S4-T1 rather than in a follow-up
card (9e8d8f2a, #58, 2026-08-29). `math/Format.hpp` and `stringid/Format.hpp` are gone; their
contents sit in `Math.hpp` and `StringId.hpp`. The reasoning and the condition that would
reverse it live in [[Math - Design]] § *Formatters ship with the types*.

**The bigger number in these tables is `<chrono>`, not `<format>`.** It costs ~1200 ms and
73k preprocessed lines per TU on MSVC, and `Log.hpp` carries it into everything that logs.
That is on [[Backlog]], not carded.

## Test tiers (S11-D5, 2026-11-14)

Decided in [[ADR-008 - v2 build & testing baseline]]'s amendment of Nov 14. The ADR holds the
decision; this section holds the baseline, the audit and the mechanism.

### How Unreal, Unity and Godot tier their tests

| Engine | Tiers | How a test says what it needs | Real rendering in CI |
|---|---|---|---|
| Godot | One doctest suite. Tags such as `[SceneTree]`, `[Editor]` and `[Audio]` pick a mock environment, and `[Stress]` marks long cases. | The tag. `[SceneTree]` gets a mock display server, `DisplayServerMock`, whose rendering driver is a dummy rasterizer (S12-D4, Dec 7). | One project test, on one Linux sanitizer job, with `mesa-vulkan-drivers` installed. None on Windows. |
| Unreal | Low-Level Tests (Catch2, per module, no engine needed), Automation tests (Smoke, Unit, Feature, Content Stress, Screenshot Comparison), and Gauntlet for whole sessions. | Flags on the test. A Smoke test should finish within about one second. | Screenshot comparison against a ground-truth image, bucketed by platform, RHI and shader model. |
| Unity | EditMode, PlayMode and Player tests, with NUnit categories. Graphics and performance tests are separate packages. | `[UnityPlatform]` on the test, and `-testCategory` with `!` to exclude. | Reference images per colour space, platform and graphics API. |

**TechEngine takes Godot's split.** A test declares the environment it needs, and the default
tier needs none. Only the cases that really draw or load GL touch a driver, and CI runs them on
Linux only. Godot's facts come from its `linux_builds.yml`, `windows_builds.yml` and unit testing
page, read on Nov 14. The pages read did not define Unreal's `EAutomationTestFlags` filters, and
they did not say whether Unity's graphics jobs run per PR or nightly.

### The audit: what each case really is

Generated on Nov 14 from every `TEST_CASE` at engine `6836c87` (1271 cases), then spot-checked by
hand. The times come from S11-D1's spike, where `linux-debug` ran its 1273 tests over zink in
27.5 s (job 132474737119 is TSan, job 132474737141 is Debug).

| Type | Cases | How it was found | Time in `linux-debug` |
|---|---|---|---|
| Opens a window and needs GL: `[gpu]` | 62 | Exactly the 62 cases that failed under TSan in the spike | 9.2 s |
| Real disk or a real process: `[os]` | 277 | The case or its fixture uses `ScratchDirectory`, a file stream, or `[process]` | 2.8 s |
| Stress: `[stress]` | 2 | The two `... does not depend on recursion depth` cases | 8.5 s |
| Pure, with no tier tag | 930 | Everything else | 7.8 s |

A case carries every tier tag its needs earn: 39 of the 62 `[gpu]` cases also touch the disk, so
316 cases carry `[os]`.
Two more types turned up, and neither gets a tier:

- **Concurrency:** 181 cases start threads, 159 of them in the pure tier. They are why TSan
  matters, and they stay on it.
- **Timing-dependent:** 23 cases wait on the clock (`sleep_for`, `wait_for`, `steady_clock`).
  They are the first suspects when a sanitizer's slowdown makes a case flaky. 13 are pure, 7
  are `[gpu]` and 3 are `[os]`.

**Integration is not a type here.** ADR-008 §6 planned a top-level `tests/integration/` exe, and
it was never built: `tests/` holds only `support/`. Cross-module cases live in the app test exes,
which link every module. The six `[integration]` cases are three `[os]`, two `[gpu]` and one pure.

### Cases whose tags say otherwise

- **Three cases open a window under `[editor]` alone**, because `bootstrap()` opens one:
  `apps/editor/tests/EditorAppTests.cpp:220`, `:234` and `:847`.
- **Two `[window]` cases open no window**, so they are pure:
  `engine/platform/tests/window/WindowErrorTests.cpp:12` and
  `engine/platform/tests/window/WindowTests.cpp:97`.
- **The `[files]` family is not the disk tier.** 20 cases tagged `[files]`, `[mounttable]`,
  `[fileerror]` or `[virtualpath]` are pure: both in `FileErrorTests.cpp`, ten in
  `MountTableTests.cpp` and all eight in `VirtualPathTests.cpp`. And 200 disk cases carry no
  `[files]`-family tag at all, most of them in `apps/editor`. A subsystem tag cannot stand in
  for a tier, which is why the tier is a tag of its own.

### Where each tier runs

Legs **exclude** by label (`ctest -LE`) and never include, so a case that misses its tag runs
more rather than less, and fails loudly on a leg with no driver. The test presets exclude
nothing. A plain local `ctest` runs every tier, which is how Windows runs `[gpu]`: locally, on
Miguel's GPU.

| Leg | Pure | `[os]` | `[stress]` | `[gpu]` | `[lfs]` |
|---|---|---|---|---|---|
| `win-msvc Debug`, `win-msvc Release` | yes | yes | yes | no | no |
| `win ASan` | yes | yes | no | no | no |
| `linux-clang Debug`, `linux-clang Release` | yes | yes | yes | yes, over zink | no |
| `linux UBSan` | yes | yes | no | yes, over zink | no |
| `linux TSan` | yes | yes | no | no | no |
| `diff coverage` | yes | yes | yes | yes, over zink | no, `cmake/coverage.cmake` excludes it |
| The unattended lane | yes | yes | yes | no, because zink does not start in its sandbox (S10-P2) | no |

`[lfs]` (S11-T1, Nov 20) marks a case that reads Git LFS files from `projects/`. No checkout on
CI or in the lane fetches LFS content, so those files are pointer files there, and the case runs
only in Miguel's local `ctest`. Today it is one case: the dev-project export in
`apps/editor/tests/project/ProjectTests.cpp`, whose scene reaches Sponza's textures.

Every other tier runs on every PR and nothing is scheduled, so no run exists that a PR does not
show, and none needs a reader. `[stress]` leaving the sanitizer legs takes about 21 s off
`win ASan`'s test step, which was the PR's critical path (§ *Four legs start every PR cold*).

### Mechanism, for S11-D5's PR

- **Labels:** `ADD_TAGS_AS_LABELS` goes on both `catch_discover_tests` calls,
  `cmake/techengine_test.cmake:43` and `cmake/techengine_app.cmake:77`. The second one registers
  the `apps/` cases, which hold 39 of the 62 `[gpu]` cases.
- **Zink**, as the spike ran it on the `S11-D1/ci-gl-floor` branch: `mesa-vulkan-drivers` in the
  apt list, then `LIBGL_ALWAYS_SOFTWARE=1`, `GALLIUM_DRIVER=zink` and `VK_DRIVER_FILES` set to
  lavapipe's ICD, `/usr/share/vulkan/icd.d/lvp_icd.json`.
- **EGL always on Linux**, not only on CI, so what CI tests is what ships. The spike's change is
  `GLFW_CONTEXT_CREATION_API` set to `GLFW_EGL_CONTEXT_API` under `__linux__`.
- **The coverage gate needs no filter.** The leg runs every tier, so no code the gate scores is
  covered only by a skipped tier. `cmake/coverage.cmake:94` runs a bare `ctest`, and its CI step
  needs only the zink environment beside `xvfb-run`. Windows-only code stays outside the gate,
  as it always was, because no Linux leg compiles it.
- **TSan's `LP_NUM_THREADS=0`** (`.github/workflows/ci.yml:466-468`) guards nothing while TSan
  runs no `[gpu]` case, but it stays. Today's window cases pass under TSan over llvmpipe with it;
  only zink is what TSan cannot run. The eight window-only cases below will need it again.
- **The lane's prompt** changes its `ctest` line to exclude `[gpu]`
  ([[Autonomous Lane - Routine Prompt]] step 6).

### Parallel `ctest`

Every test preset sets `execution.jobs` to 4. Before, no preset set it, so `ctest` ran one case
at a time on 4-core runners. Each case is already its own process, so parallel runs share no
in-process state. On Oct 13, about 89 of `win ASan`'s 173 s test step was process starts, which
is the work that overlaps best.

- **Scratch folders:** `ScratchDirectory` deletes its folder when it is created
  (`tests/support/include/TechEngine/testing/ScratchDirectory.hpp:10-11`). Two cases with one
  name would delete each other's files, and only when they overlap. Names are unique today, but
  only because nobody reused one, so the folder name now carries the process id. That also keeps
  two presets run at once on one machine apart.
- **Fixed paths outside `ScratchDirectory`:** the first parallel run (#205) failed on Windows
  twice. Two log cases shared one stderr file in the temp folder
  (`engine/base/tests/diagnostics/LogTests.cpp`), and every `App::run()` writes
  `logs/techengine.log` into the working directory, which ctest shares between an exe's cases,
  so the diagnostics case could not delete it. Both now work in their own scratch folder. Linux
  allows the shared file, so only Windows showed it.
- **Coverage stays serial.** The coverage target runs a bare `ctest` (`cmake/coverage.cmake:94`),
  which no test preset reaches, so its cases still run one at a time. Its profiles are named
  `%m.profraw` (`:93`), and with `%m` LLVM merges concurrent processes of one binary, so making
  it parallel later should be safe. That comes from LLVM's documented behaviour, not from a run.
- **Load:** the 23 timing-dependent cases (§ *The audit*) are the first to watch for flakes,
  and llvmpipe and lavapipe start worker threads in every GL process. If `[gpu]` cases slow down
  or flake, they run in a second, serial `ctest -L gpu` call.
- **Private runners:** a private repository's standard runner has about 2 vCPU and 8 GB, against
  4 and 16 for a public one, by third-party sources read on Nov 14. The gain roughly halves, and
  four sanitizer processes have half the memory.
- **Measured by S11-D5's PR:** `win ASan`'s test step before and after.

### The interim, and how `[gpu]` shrinks

`[gpu]` is meant to hold only the cases that draw or load GL. It also holds every case that
opens a window, because nothing lets the client start without a GL context. S11-D5's merge
counted 62; on Dec 7, at engine `b932722e`, it holds **111**. S12-D4 re-audited them by reading
their bodies ([[Renderer - Design]] § *The null device*):

| Group | Cases | Leaves `[gpu]` through |
|---|---|---|
| App lifecycle: `EditorAppTests.cpp` (40 of 41) and `RuntimeAppTests.cpp:547`, `:1130` | 42 | The null device |
| Render thread lifecycle and ImGui hook: `RenderThreadTests.cpp:68`, `:82`, `:96`, `:124`, `:145`, `:186` | 6 | The null device, once the test hook stops querying GL (`RecordingImGuiHook.hpp:68-70`) |
| Client lifecycle: `ClientTests.cpp:45`, `:61`, `:85`, `:105` | 4 | The null device |
| Window only, no GL: `WindowTests.cpp:36`, `:51`, `:162`, `:236`, `:291`, `:328`, `:357`, `:398` | 8 | The window asking for the renderer's GL version (*platform*, [[Backlog]]) |
| Driver contract: `RenderThreadTests.cpp:37`, `ClientTests.cpp:28`, `EditorAppTests.cpp:998` (ImGui's OpenGL backend), `WindowTests.cpp:19`, `:109`, `:129`, and `FrameRendererTests.cpp` (14) | 20 | Nothing, because these really need a driver |
| The GL device and its users: `RenderDeviceTests.cpp` (13), `GpuCopiesTests.cpp` (12), `ViewTargetsTests.cpp` (5), `MaterialBufferTests.cpp` (1) | 31 | Nothing as written: each builds a GL device on a context and checks GL state (`glGetError`, texture residency, a patched glad pointer). Their bookkeeping halves could move to the null device later. |

So the null device takes 52 cases out of `[gpu]` and leaves 59. Until it lands, no Windows leg,
no TSan run and no lane run reaches any of the 111. That includes every editor case that
bootstraps, so the close-cancels case S13-T9 owes runs under TSan only once the null device lands.

**The counts above are Dec 7's and have grown since** (checked Dec 18 at engine `7a282c67`):
Sprint 13 added `[gpu]` cases, so `EditorAppTests.cpp` holds 45 of 49 and `RenderDeviceTests.cpp`
24 of 27. The table's line citations still resolve but were not re-read. The null device's card,
S13-T6, recounts the table before it moves a case.

### Shapes for the tiers that are not wired

| Tier | Shape | Trigger |
|---|---|---|
| Visual | Render a fixed scene offscreen, read it back and compare it with a reference image per driver, within a tolerance: zink over lavapipe on CI, Miguel's GPU locally. `FrameRendererTests.cpp:93` already reads pixels back and checks them by hand. | R1's first card that draws a lit frame |
| Performance | A repeatable scene with its frame time recorded. The million cubes entry in the [[Backlog]] (*etc*) is the first candidate. | That entry's own trigger, scripting (E11) |
| Functional | The runtime opens a scene, runs a fixed number of frames and exits, and the exit code and the log are checked, as Unreal's Gauntlet does. | None yet: the runtime takes no arguments today |

## Scaffold checklist

Moved: this note fed the ADR, and the ADR is where the checklist landed:
[[ADR-008 - v2 build & testing baseline]] → *Scaffold checklist*, **closed 2026-07-24**
(all green on CI, both legs). Kept in one place so it can't rot in two.
