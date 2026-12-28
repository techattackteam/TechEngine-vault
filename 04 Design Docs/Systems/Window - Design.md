# Window: Design

> Living design doc. The decision that is hard to reverse is [[ADR-015 - Threading (sim on main, render thread owns GL)]] §2. This doc holds the *how*.

**Module:** `platform` (the window and input) · `client` (the context, glad2, the render thread) · **Kind:** system · **Status:** M4 window, input and independent simulation/render loops shipped; S5-T8 in #77 and S5-T14-T17/T9 in #81
**ADRs:** [[ADR-015 - Threading (sim on main, render thread owns GL)]] §1 §2 ·
[[ADR-006 - v2 core architecture & module layout]] §1 ·
[[ADR-008 - v2 build & testing baseline]] §4 case 3 · §5 ·
[[ADR-005 - v2 tech stack & toolchain]] (GLFW, glad2, GL 4.5 core, raised to 4.6 by
[[ADR-028 - Render device seam and frame packets]] §2)
**v1:** [[v1 Code Audit]] F22 (the device seam) · **Backlog:** [[Backlog]] → `platform`, `client`

## Purpose

M4 opens the engine's first window and draws its first triangle. That is the visible goal, and
it is the smaller half of the job.

The real job is proving [[ADR-015 - Threading (sim on main, render thread owns GL)]] §2's seam
in code: **a GL context that is current on the render thread and nowhere else**, fed only by
complete per-frame data. Every renderer decision after this is written against that seam, and
retrofitting it across a written renderer is the rewrite M2 exists to prevent.

So M4's output is not a triangle. It is a triangle drawn on the correct thread.

## Decided

This table is the summary. Every row that needed an argument has one in *Design* below.

| What | Call | Ref |
|---|---|---|
| **Accepted time model, Sep 10** | Main is event-driven with no periodic timer; render owns variable work and interpolation with optional vsync. | ADR-019 §2 §5 |
| **Window input fan-out** | Ordered simulation ingress plus independent latest presentation input. Framebuffer size remains copied state. | ADR-019 §4; [[Game Loop - Frame Flow]] |
| **Render handoff** | Simulation publishes tick/time-stamped complete frame packets through one shared slot; render owns two private history packets. | ADR-019 §3; shipped in #81 as a copied snapshot; a moved packet since ADR-028 §3 (S11-T4, #210) |
| **Main/simulation split** | Main owns events; simulation consumes ordered input and publishes complete render values. Lifecycle and overflow recovery are settled. | ADR-018 §1-3; shipped in #81 |
| **Module split** | `platform` owns the window and raw input and issues **no GL call ever**. `client` owns the context, glad2 and every GL call. The one exception is the editor's ImGui renderer, `imgui_impl_opengl3`, which issues GL on the render thread through `client`'s ImGui hook. | See *The seam*, 2026-08-30; [[Editor - Design]] § *The ImGui hook*, 2026-10-26 |
| **The native window handle** | `Window` and `Client` expose the `GLFWwindow*` to main, for `imgui_impl_glfw` only. Its header still only forward-declares the GLFW type. | [[Editor - Design]] § *The ImGui frame on main*, 2026-10-26 |
| **GLFW stays inside `platform`** | `client` never calls a `glfw*` function. Context and presentation operations are methods on `Window`. The one exception is the editor executable, which links ImGui's GLFW backend. | See *The seam*; ADR-027 §1 |
| **The editor's ImGui shares this window** | Main builds the ImGui frame and render draws it after the scene, through its own channel and an overlay seam in `client`. Multi-viewport is off in E1. | ADR-027 §1 |
| **glad2 lives in `client`** | Moved off `platform`'s dependency row. **This reverses ADR-006 §1** and is filed there as a dated `decision` amendment. | ADR-006 §1 amendment, 2026-08-30 |
| **glad2 is generated, committed, and never fetched** | GL 4.6 core with `GL_ARB_bindless_texture`, `--reproducible`. Committed under `external/glad/`, wrapped in `cmake/deps.cmake`. The one vendored dep. | ADR-008 §4 case 3; 4.6 and bindless since S11-T2 (#206) |
| **Context handoff** | Main creates the window and never makes the context current. The render thread claims it once and holds it until shutdown, through its GL device's `start` and `shutdown` since S12-T17 (#262). | See *Startup and shutdown order*; [[Renderer - Design]] § *The device* |
| **`gladLoadGL` runs on the render thread** | It needs a current context, so it cannot run at startup on main. | See *Startup and shutdown order* |
| **Frame handoff** | A single-slot `PacketMailbox` carries tick/time-stamped frame packets that move from a pool of four; render retains two private packets for interpolation. Newest complete wins. M4 used a copied `SnapshotMailbox` value. | ADR-019 §3; ADR-028 §3 (S11-T4, #210); see *The frame command buffer* for the historical baseline |
| **The packet's visual contents are R1's** | Instances with their meshes and materials, and the main camera ([[Renderer - Design]] § *The frame packet*). M4's clear colour and draw flag went with the snapshot. | ADR-028 §3; S11-T4 (#210) |
| **Framebuffer dimensions** | Main seeds pixel dimensions and publishes framebuffer callback updates; both writer and render-thread snapshot reader use the same mutex. | S5-T8, #77 |
| **GL resources** | `GlRenderDevice`, behind `IRenderDevice`, owns every GL object behind generational handles, with DSA; `FrameRenderer` issues no GL call of its own. Cleanup precedes context release. M4's private `Buffer` and `VertexArray` wrappers are gone. | S5-T8, #77; S11-T3 (#207), [[Renderer - Design]] § *The device* |
| **CI opens a real window** | Linux uses Xvfb, with zink over lavapipe on every leg but TSan. Windows uses pinned Mesa DLLs beside the binaries, but since Nov 14 no Windows leg runs a case tagged `[gpu]`, so it opens no OS window there. The null-platform cases carry no `[gpu]` and run on every leg. | See *How CI proves this*, verified 2026-09-06; [[ADR-008 - v2 build & testing baseline]]'s Nov 14 amendment, S11-D5 (#205); S12-T16 (#263) |
| **On Linux the context is created through EGL** | Always, not only on CI: zink creates no context over GLX, and it is the only software driver that meets the renderer's GL floor. `Window::initialize()` sets `GLFW_CONTEXT_CREATION_API` under `__linux__`, on `Native` only. | S11-D1's spike; S11-D5 (#205) |
| **A window with no context** | `Window::initialize` takes a `WindowPlatform`. `Native` opens the OS platform with the GL 4.6 core hints, as before. `Null` selects GLFW 3.4's null platform with `GLFW_NO_API`, so no context exists and no display is needed. The default is `Native`; `Client::start` passes the choice from its `RenderBackend` since S13-T6 (#286). GLFW keeps an init hint after `glfwTerminate`, so `initialize` sets the platform on every call. | S12-T16 (#263); [[Renderer - Design]] § *The null device* |
| **No `IWindow` interface** | One implementation, and no carded work needs a second. Same reasoning as [[File Access - Design]] § *Why there is no interface*. | 2026-08-30 |

## The seam

**Accepted Sep 7:** [[ADR-018 - Main and simulation threads, render-owned GL]] separates
main and simulation ownership. The mechanism was accepted Sep 8 in
[[Simulation Thread - Design]]: keep the value mailbox, move its producer to simulation,
and consume ordered input before fixed ticks. ADR-019 was Accepted Sep 10 and adds the
time model below. The remaining M4 API and lifecycle examples record the shipped baseline.

### Shipped threaded model (ADR-019)

The platform window seam exposes blocking event waiting and a wake operation alongside the
existing polling API. Main blocks on `glfwWaitEvents` and wakes only on OS events or
`glfwPostEmptyEvent` from another thread. Stop/completion/failure posts the wake while the
main thread is alive. After a stall, process delivered events in order and perform per-wake
work; never replay missed iterations. [[Game Loop - Frame Flow]] owns the wake-lifetime
details.

Render owns preparation, drawing and presentation, plus two private frame packets for
interpolation. Vsync can be disabled; changing it is applied on the context-owning thread.
Main publishes presentation input and framebuffer size independently of simulation ingress.
No main thread callback reads live simulation state or calls GL. Simulation publishes complete
tick/time-stamped packets through the single-slot mailbox after catch-up, after applied edits
and after the startup load.

The shared Clock and copied metrics are specified in [[Clock - Design]]. Render emits
Tracy's default frame marker after swap; main uses zones, as in [[Profiler - Design]].
These requirements shipped in #81; the later sections retain the earlier M4 baseline where
its history still explains the current seam.

ADR-006 §1 lists **window** and **input** under both `platform` and `client`, and lists glad2
under `platform`. That row cannot be followed as written, so this note resolves it.

| Concern | Owner | Why |
|---|---|---|
| GLFW init, window creation, `pollEvents`, destruction | `platform` | It is the OS seam. A dedicated server links `platform` for files and the timer and never creates a window. |
| Raw keyboard, mouse and gamepad events | `platform` | Same seam. Input is an OS fact before it is a presentation one, and ADR-007 §2 already turns it into command data a rung above. |
| The GL context, glad2, every `gl*` call | `client` | `client` **is** the presentation module and owns the GL 4.6 device seam (F22). |
| The render thread | `client` | `app` is the composition root and is explicitly presentation-agnostic (ADR-006 §1), so it cannot own a thread whose whole job is GL. |

## The `Window` surface

**`client` never calls a `glfw*` function.** The context operations it needs are methods on
`platform`'s `Window`, so GLFW's headers stay entirely inside one module:

```cpp
namespace TechEngine {
    class Window {                       // platform. Owns the GLFWwindow*.
    public:
        // --- main thread only (GLFW pins these) ---
        static std::error_code initialize(WindowPlatform platform = WindowPlatform::Native); // glfwInit; Native: the 4.6 core hints, EGL on Linux; Null: GLFW's null platform, no client API
        static void  terminate();        // after every window closes
        std::error_code open(int width, int height, std::string_view title);
        void         pollEvents();
        void         waitEvents();
        void         waitEvents(double timeoutSeconds);
        static void  postEmptyEvent();
        void         setInputBuffer(InputBuffer* input);
        void         setTitle(std::string_view title);
        void         close();

        bool         shouldClose() const;

        // --- callable from the render thread ---
        void         makeContextCurrent() const;
        void         releaseContext();
        void         swapBuffers();
        void         setVSync(bool vsync);
        FramebufferSize framebufferSize() const; // cached pixel dimensions, safe to copy
        GlProcLoader  processLoader() const;    // feeds gladLoadGL, never a GL call itself
    };
}
```

`processLoader()` returns `glfwGetProcAddress` behind a typedef. That is the one place the two
modules touch, and it moves a function pointer rather than a GL call.

## Why glad2 moved out of `platform`

ADR-006 §1 put it there because `platform` owns the window. But a loader is only useful to
whoever holds a current context, and ADR-015 §2 puts that on the render thread inside `client`.

Leaving it in `platform` would put a GL loader on the link line of a dedicated server that
links no GL at all (ADR-006 §2).

The amendment is filed on ADR-006 §1 rather than left implicit, because a reader following that
row would wire it the other way and only find out at link time, or not at all.

## glad2: generation and vendoring

Generated with the `glad2` **2.0.8** Python package and shipped **2026-09-06** at
`f71b128d` ([#74](https://github.com/techattackteam/TechEngine/pull/74)). The version and
command are recorded above the target in `cmake/deps.cmake`.

S11-T2 (#206, Nov 14) regenerated it for 4.6 with bindless textures. The header and the comment
in `cmake/deps.cmake:256` both record that command line (#223, Nov 21):

```bash
glad --api gl:core=4.6 --extensions=GL_ARB_bindless_texture --out-path external/glad --reproducible c
```

| Choice | Call | Why |
|---|---|---|
| Profile | `gl:core=4.6` | ADR-028 §2's floor, raised from ADR-005's 4.5 by S11-T2. DSA is core since 4.5, so the renderer never needs the ARB spelling. |
| Extensions | `GL_ARB_bindless_texture` only | The material buffer's texture handles need it ([[Renderer - Design]] § *The material buffer*). Everything else the renderer calls, DSA and `glDebugMessageCallback` included, is core. |
| `--reproducible` | on | Uses the generator's bundled specifications; keep the generator version pinned when regenerating the same output. |
| Output | committed | ADR-008 §4 case 3. It is not a fetchable CMake project, so it is the one vendored dep. |

The committed output is `external/glad/include/glad/gl.h`, `include/KHR/khrplatform.h`
under the same root, and `external/glad/src/gl.c`. `TechEngine::glad` aliases the static
`TechEngineGlad` target; `client` links it privately and `platform` does not link it
(ADR-006 §1 amendment). The root project enables C for `gl.c`.

**Two gotchas that will bite.** `gl.c` is third-party, so the target must **not** link
`te_warnings` and must declare its include directory `SYSTEM`. Otherwise `-Werror` fails the
build on code we do not own (ADR-008 §5). And the generator command belongs in a comment above
the target, because a vendored file with no recorded provenance cannot be regenerated when GL
4.6 or a new extension is wanted.

## Startup and shutdown order

**Shipped Sep 6, `a053486c` (#76):** `EditorApp` owns `Client`, whose private state owns
`Window` before `RenderThread`. Since S8-T19 (#151), `ClientApp`, which `RuntimeApp` and
`EditorApp` both derive from, owns `Client` instead ([[Simulation Thread - Design]] § *Lifecycle*). The temporary `ClientSession` type was folded into `Client`.
`start()` opens the window and waits for the worker's startup promise; failure joins before
returning. Since #124 (`bd5788cd`, Oct 9) `start()`, `Window::initialize()` and `open()`
return a `std::error_code` in the `ClientError` or `WindowError` category instead of `bool`. `stop()` requests cancellation and joins the `std::jthread`, then closes
the window and calls `Window::terminate()`. The current client owns one GLFW lifetime.

**S5-T8 shipped Sep 7, `681ddf6b` (#77):** startup also initializes triangle resources
before reporting success. The worker copies the latest command and framebuffer size, releases
both locks, draws and swaps until its stop token is requested. Window closure is handled on
main; the worker does not read GLFW's unsynchronized close flag. GL resources are deleted
on the worker before it releases the context.

At S5-T8, rendering continued while main was inside native move/resize processing but
simulation still paused. S5-D3 supplied the replacement design. S5-T14-T17 and T9 shipped
Sep 11 as `7d2546fc` (#81): main now waits on events, simulation runs independently, and
completed tick/time-stamped snapshots feed render (frame packets since S11-T4, #210). Miguel's native Windows Tracy demo showed
both independent streams progressing across `Main.WaitEvents`; see
[[2026-09-11 Threaded Engine Validation]].

This is the part that is easy to get backwards, because GLFW pins some calls to the main thread
and the context to exactly one thread, and those two rules point in opposite directions.

The sequence below is the historical S5-T8 baseline replaced by #81.

```mermaid
sequenceDiagram
    participant M as main thread (app)
    participant R as render thread (client)
    participant W as Window (platform)

    M->>W: initialize() + open()
    Note over M,W: context exists, current on NO thread
    M->>R: spawn, hand over Window&
    R->>W: makeContextCurrent()
    R->>R: gladLoadGL(window.processLoader())
    loop every frame
        M->>W: pollEvents()
        M->>M: FrameLoop: Input .. PostUpdate
        M->>R: publish(FrameCommand)
        R->>R: issue GL for newest command
        R->>W: swapBuffers()
    end
    M->>R: stop + join
    R->>W: releaseContext()
    M->>W: close()
```

## The rules that are easy to get backwards

| Rule | Consequence if broken |
|---|---|
| `glfwInit`, `open`, `pollEvents` and `close` are **main thread only**. | GLFW's own contract. Calling them elsewhere is undefined and fails differently per platform. |
| `open()` does **not** make the context current. GLFW does not do this for you. | The render thread would find the context owned by main, and `makeContextCurrent` on a second thread is an error while it is current on the first. |
| `gladLoadGL` runs **after** `makeContextCurrent`, on the render thread. | Every loaded pointer is null and the first GL call segfaults. |
| The render thread is **joined before** `close()`. | The window is destroyed under a thread still issuing GL against it. |
| `swapBuffers` runs on render; it may wait for vsync when enabled. | ADR-019 makes vsync optional. Presentation waiting must never pace simulation or main. |

**Input callbacks run on main**, including during event waiting and some other window
operations. They publish copied input and must never mutate render-owned data or issue GL.

## The frame command buffer

The producer and payload below describe the historical M4 baseline. ADR-019's accepted
target moves publication to simulation, adds tick/time metadata and keeps private render
history; the shared transfer remains one slot. See [[Game Loop - Frame Flow]].

ADR-015 §2 says the render thread "consumes the most recent complete list". At M4 that is a
single-slot frame command buffer rather than a queue, and the command is deliberately trivial:

```cpp
struct FrameCommand {
    std::array<float, 4> clearColor = {};
    bool                 drawTriangle = false;
    std::uint64_t        frameIndex = 0;
};
```

| Behaviour | Call | Why |
|---|---|---|
| Main publishes a command each frame. | Overwrites whatever is in the slot. | A slow render thread must never stall the sim. Dropping a frame of *presentation* is correct; blocking the sim is not. |
| The render thread takes the newest command. | If none is new, it re-draws the last one. | It must not block waiting for the sim either. |
| Synchronisation | A mutex around the slot at M4. | It is one small struct per frame. A lock-free triple buffer is a P-lane optimization with no measurement behind it, which CLAUDE.md § *Performance* rules out. |

`frameIndex` exists so the render thread can tell a re-consumed command from a new one, and so a
Tracy zone can be matched across the two threads.

**The command's contents are throwaway and its shape is not.** R1's renderer ADR replaces
`clearColor` and `drawTriangle` with a real command list. The frame command buffer, the newest-wins rule and
the ownership boundary all survive that, which is why M4 is worth building against them now.

## How CI proves this

**S5-T8 verification, Sep 7:** [PR #77](https://github.com/techattackteam/TechEngine/pull/77)
merged as `681ddf6b`. The final [CI run](https://github.com/techattackteam/TechEngine/actions/runs/34155066607)
at head `c5bb116c` passed all applicable checks, including Linux TSan and diff coverage.
The tests cover complete command snapshots, framebuffer publication, worker-owned clear and
indexed-triangle output, redraw with unchanged frame index, viewport changes and shader-failure retry.
Miguel confirmed the Tracy thread-ownership check and continued drawing during native resize
in session. No capture file was supplied; the demo evidence is his confirmation and the
triangle screenshot, not an agent-run launch.

**Independent-loop verification, Sep 11:** [PR #81](https://github.com/techattackteam/TechEngine/pull/81)
merged as `7d2546fc`. Its final CI passed Linux TSan and the real-window suites. Miguel
confirmed the native Windows move/resize demo while Tracy showed simulation and rendering
continuing across `Main.WaitEvents`; the focused delayed-input test passed. Full evidence is
in [[2026-09-11 Threaded Engine Validation]].

**Decided 2026-08-30: the Linux legs open a real window under `xvfb-run`.**

The alternative considered was compile-only verification with a demo capture on Windows, which
is what CLAUDE.md § *Testing* prescribes for rendering. It was rejected here for one reason:
**the required `diff coverage` gate**. No CI job runs the `runtime` exe, so a window and GL
diff is uncoverable by construction and would land near the same 55% that forced `App.cpp`'s
exclusion at S4-T7. Excluding all of `client` to get M4 merged would hollow out the gate on the
largest module still to be written.

Running the code is the option that keeps both the gate and the Linux window path honest.

| Piece | Change |
|---|---|
| Packages | Add `xvfb` and `libgl1-mesa-dri` to the existing Linux install step in `ci.yml`. `libgl1-mesa-dev` is already there but is headers plus `libGL`, not the llvmpipe driver. |
| Invocation | `xvfb-run -a ctest --preset <leg>` on the Linux legs only. Windows runners have a real desktop session. |
| Forcing software GL | `LIBGL_ALWAYS_SOFTWARE=1` in the test step's environment, so a runner never silently picks a different driver. |

**Verified Sep 6:** S5-P4 merged as `1482e927` (#75). Miguel changed the verification gate
to T7's real window tests, rather than a separate master run. The final
[PR #76 CI run](https://github.com/techattackteam/TechEngine/actions/runs/34063333725)
reports llvmpipe **GL 4.5 core**, 250 passing Linux tests and 94% diff coverage. Linux TSan
and UBSan and all Windows checks succeeded.

**Windows needed software GL too.** The initial run could not create the requested context;
the desktop-session assumption was insufficient. #76 deploys pinned, hash-verified Mesa
26.2.0 DLLs beside the binaries and selects llvmpipe. GLFW failures now log their description.
Tests have 60-second limits, test steps five minutes, and build jobs twenty minutes.
Workflow-only pushes are also filtered; manual dispatch remains available.

### Linux TSan and llvmpipe (S6-B1, Sep 24)

PR #93 (`742fed7e`) sets `LP_NUM_THREADS=0` only in the Linux TSan test step.
WSL stress runs reproduced the same two `lp_fence_destroy` warnings in 100/100
threaded client runs and none in 100/100 single-threaded llvmpipe runs. A standalone
GLFW/OpenGL program without TechEngine reproduced them in 20/20 threaded runs,
including rendering on main. That rules out TechEngine's render-thread scheduling
as a necessary cause; it does not settle whether Mesa races or TSan misses a Mesa
synchronization. See [[2026-09 Sprint 06 - Scene & Scheduling]] for the symbol and
upstream evidence.

The existing WSL TSan build passed 425/425 tests with that variable set.
`RenderThread.cpp` stayed instrumented, and a deliberate race still raised a TSan
warning. PR #93 received only docs-only stand-in checks; its hosted Linux TSan leg
remains unverified. `workflow_dispatch` skips the PR-only sanitizer job, so a
manual run on `master` cannot validate this change. [[Backlog]] tracks that gap.

## Open questions

- **Frame limiting and latency tuning.** Owner: **R1**. S5-T8 enables vsync; ADR-019 makes
  it configurable and leaves render in charge of pacing. A separate limiter remains future work.
- **Multiple windows.** No consumer. `Window` is a type rather than a singleton, so nothing
  here forbids a second one.
- **Gamepad and text input.** M4 carries keyboard and mouse only. Text input needs
  `glfwSetCharCallback` and an IME story that no consumer wants yet.
- **Does `Window` outlive a project reload?** Owner: M6, when the project can be swapped at
  runtime.

## References

- [[ADR-015 - Threading (sim on main, render thread owns GL)]] §1 (topology) · §2 (context
  ownership, and the clear-plus-triangle proof this note implements)
- [[ADR-006 - v2 core architecture & module layout]] §1 (the module rows, and the
  2026-08-30 amendment moving glad2) · §2 (why a dedicated server links no `client`)
- [[ADR-008 - v2 build & testing baseline]] §4 case 3 (glad2 is the one vendored dep) ·
  §5 (`te_warnings` never reaches third-party code)
- [[Concurrency - Design]] § *Current topology* (the thread picture this sits inside) ·
  § *Open questions* (the render-thread handoff detail is R1's)
- Shipped loader: `external/glad/` · `cmake/deps.cmake` · `engine/client/CMakeLists.txt`.
- Shipped window and render-thread lifecycle: `engine/platform/include/TechEngine/platform/window/` ·
  `engine/client/src/render/`.
- `engine/platform/CMakeLists.txt` links `glfw`; `.github/workflows/ci.yml` installs GLFW's
  Linux build dependencies and Xvfb. `.github/scripts/Setup-Mesa.ps1` supplies Windows software GL.
