# December 1, 2026 · Flo Kyty Prologue memory changes and linked PSVI

**Run by** [@gmankab](https://github.com/gmankab)

## Graphics translation with ABI 1.7

I built Linux native Kyty `f4504505` and PSVI `476d1dde` on Fedora Linux 45. The C++ graphics-input test, Rust ABI test, live walk-cache test, and store lookup test all ran successfully. The PSVI shared library links both new graphics input builders. I built the mesh task with Fedora's signed `glslc` 2026.2 in Toolbox and validated the 1,180-byte SPIR-V module for Vulkan 1.3. [Kyty translator revision](https://git.disroot.org/flo/kyty/commit/f45045052bb09198abc137ea6eb217552da42ae9) · [PSVI revision](https://git.disroot.org/flo/kyty/commit/476d1dde6d3ed2f4d677378b48aa4d65b1f31d20)

The original saved shader store contained zero modules readable by this tool. I rebuilt a separate sample store from the locally recorded recipes. It contained **36 graphics modules**, 12 each from vertex, pixel, and mesh stages. Every module passed SPIR-V validation, kept its recorded ID, and matched byte for byte when compiled from the reconstructed input structures and from the recorded inputs. This test checks the new input builders against the recorded data. It used the same translator for both builds of each module.

The upstream PSVI revision still pins its bundled Kyty checkout at ABI 1.6. Local candidate `1a5412e` updates that pin to the tested ABI 1.7 checkout. I verified the submodule checkout and used an identical source revision for the emulator, translator, and PSVI build. These checks ran offline.

## Captured-frame translation and software Vulkan

I ran PSVI's live graphics test with an empty store and a limit of **850 operations** from the first frame of an existing four-frame title capture. The CPU replay resolved **525 live program keys** and emitted **558 modules** in **96.6 s**, with zero reported translation or emission failures. Five emitted modules overlapped the rebuilt sample store, three vertex and two pixel. All five matched byte for byte. The replay emitted mesh and compute modules as well, and those had no matching entries in the sample store. This is a cold offline translation measurement.

I supplied `glslc` to `psvi-vk` so the tests could compile their shaders, then ran all seven Vulkan fixtures on llvmpipe with AMDGPU device nodes unavailable to the test process. All seven passed. They exercise compute-written indirect draw arguments, ordered secondary command buffers, buffer mirroring, and command-buffer lifetime.

## Linux native PSVI startup on llvmpipe

I ran the title on Fedora Linux 45 using Kyty's llvmpipe renderer and PSVI interface v5 in observer mode. All three trials used a read-only package and separate copies of the same save and shader store. The sandbox had no access to the RX 6800. The regular launch reached the title's plugin loader, where glibc rejected the original library with `cannot allocate memory in static TLS block`. Preloading the same library let the observer attach and record **20,578 events** in its logged intervals over a **120-second** trial.

I traced the static TLS requirement to Tracy's bundled rpmalloc. Local Kyty commit `868e9095` uses Tracy's C library allocator hooks in the Linux PIC shader bundle. The rebuilt plugin no longer carries the ELF static-TLS flag. With glibc's optional static TLS set to zero, the standalone loader probe failed on the original library and loaded interface v5 from the fixed one.

With the fix, the title loaded PSVI normally and reached Continue while shaders were still compiling. Over **95 seconds** Kyty logged **303 completed flips**, and PSVI reported **20,202 events** across its logged intervals. The run ended at its time limit. This verifies plugin attachment to a live command stream. The trial used Kyty's software renderer, with PSVI rendering disabled. RX 6800 gameplay and PSVI rendering performance remain unmeasured.

## Linux native Prologue run

I tested local Kyty `506a4313` on Fedora Linux 45, Xeon E5-2670 v3, Radeon RX 6800 16 GiB, and RADV 26.2.7. The build combines the earlier Flo `gta6-bringup` test branch with Flo's command-chunk refresh and shader memory-walk guard. I selected the 262,144-iteration guard, deferred buffer destruction through `KYTY_BDA_GUARD=2`, and 1080p guest output. The first launch's read-only package mount disconnected. The repeat used a reflinked copy of the prior save and the guarded shader store from that launch. It loaded **6,045 modules and 5,787 pipelines**. [Command-chunk refresh](https://git.disroot.org/flo/kyty/pulls/121) · [Shader memory-walk guard](https://git.disroot.org/flo/kyty/pulls/133)

REA counted **49 completed flips in 30 seconds** of the Prologue courtyard at title seconds **930–960**, or **1.63 FPS**, with **700.10 ms** p95 flip spacing. The AMDGPU graphics counter averaged **34.53%**. That is about **211 ms of aggregate graphics-engine activity per flip** at the measured rate. The renderer reported **129,534 draws**, **181,584 dispatches**, **9,245 buffer readbacks**, and **5.06 s** of shader-data readback waits. It created one pipeline in the covered reporting intervals. The scene was still in Prologue and the footage in this sample provides no proof of open-world control.

REA also checked two direct call sites for the title's controller-state import. Both check the return status before using the output. One tests a returned state byte before dispatching a callback. This is static evidence of how the title reads controller state. A deliberate input and matching camera or character response are still needed to verify player control in a scene.

The repeat reached the Prologue bunkroom. A Start press opened the pause screen, and I requested resume. The earlier opposite stick inputs did not produce an unambiguous reversal of the camera shift, and the post-resume capture timed out. The last completed flip was **#17,144 at 1,184.47 s**.

At **03:29:44 Almaty time**, **3.197 s** after the last flip, AMDGPU reported a graphics-ring timeout and identified a Niri command-submission thread. Ring recovery failed and a full GPU reset succeeded **1.319 s** after the timeout. Niri aborted and systemd restarted it at **03:29:50**. Kyty recorded `ErrorDeviceLost` during queue submission and semaphore polling, then exited. Its last package health check passed and the read-only mount detached.

REA aligned the kernel and title logs. The recorded PCIe completion-abort traffic began after the kernel started dumping GPU state, and all four recorded request addresses fall inside the GPU register BAR. Kyty's in-flight draw was the last completed draw in three earlier ring-timeout runs. The compositor context attribution and draw breadcrumbs establish what was active when the reset occurred. The initiating fault remains unverified. I held the next hardware replay after the desktop reset. [Earlier matched stops](2026-11-30-flo-indirect-mesh-prologue.md#end-of-the-run)

During CPU-only work later that morning, Niri logged a `DP-1` disconnect at **04:00:02** and reconnected it **5.18 seconds** later. The same Niri and Codex processes remained active. The kernel journal had no entries during the interruption, and the crash log showed no new core dump. The reason for the connector change is unknown.

## PSVI translator and offline command replay

I built PSVI `2efc4b5a` with the PIC shader translator from its pinned Kyty submodule `a73479a9`, using Fedora Linux 45 Toolbox, Clang and Cargo 1.100. The real translator reported ABI 1.6. Its C++ error, resource walk and store writer checks passed, as did both Rust binding tests. The Rust build-script fix follows a configured archive through creation and removal, so a build which began with the stub picks up the translator when it becomes available. I also ran the binding tests with the fix applied to PSVI `f505c8b2`. [Pinned translator](https://git.disroot.org/flo/kyty/commit/a73479a98ea4a20f59c8b1d0230341a00d56e412) · [PSVI build fix](https://git.disroot.org/flo/kyty/pulls/231)

I converted a four-frame local graphics capture into a PSVI trace with 19,643 events and no incomplete command walks. In three passes with rendering disabled, the linked PSVI FFI processed all four frames at about 1,571 draw or dispatch operations per frame. Replay wall times were **63.9, 44.1 and 44.4 ms** across all four frames. That measures offline command scanning and completion with a host that discards guest effects. The translator opened the archived shader store header and its 3,345 recipe variants but reported zero readable stored shader modules. Actual rendering needs live translation from those recipes or a matching store.

## Offline BVH shader comparison

I tested the optional inline ray-query lowering in PSVI `967ca45c` with the linked ABI 1.6 translator. The recipe scan decoded **2,371 programs**, found BVH intersections in **14**, and recognized all **95** intersection instructions inside walk loops. A broader emission run hit its four-minute timeout before writing a summary. Flo integrated an assertion from our regression test that checks the lowered loop emits exactly one SPIR-V loop merge. [PSVI revision](https://git.disroot.org/flo/kyty/commit/967ca45c937a2ef1e1c84363364008fff76f37e9) · [Upstream test follow-up](https://git.disroot.org/flo/kyty/pulls/234#issuecomment-387372)

The C++ translator regenerated **17 reference modules** from the exact recipes and the saved host profile. All 17 passed `spirv-val` for Vulkan 1.3, retained their recorded module IDs, and loaded from the rebuilt store. I wrote that store to a reflinked copy and verified the original SHA-256. The original store contained no readable modules for a byte comparison.

The Rust compiler's v0 layout produced valid SPIR-V in both configurations. Neither configuration produced an eligible replacement. Nine variants declared a descriptor array larger than the reference allowed, three used an incompatible descriptor type, and five still reported incomplete shader lowering. The override reports matched byte for byte with inline ray queries enabled and disabled. This run used the CPU only. It yielded no in-game performance measurement.

On PSVI `da646955`, I checked the same 17 variants using the saved resource plan. All initially failed at a BVH intersection because the Rust matcher expected a descriptor record the C++ translator never writes. The fix skips BVH and BVH8 in the matcher and passed 47 CPU tests. Eight variants then reached a disagreement in the flattened shader resource table and nine reached a later flat-store mismatch. With independent resource discovery, the compiler lowered inline queries in six variants. None became eligible for an override. Flo integrated the fix into PSVI `39268fef` and confirmed the Linux tests passed. [Reference plan fix](https://git.disroot.org/flo/kyty/pulls/238) · [Maintainer verification](https://git.disroot.org/flo/kyty/pulls/238#issuecomment-387392)

## Linux host-memory imports

I extended PSVI `ec685751`'s Vulkan host-import probe to test a Linux anonymous mapping and a shared view of a sealed memory file at a nonzero offset. The Fedora Linux 45 build ran on the RX 6800 with stock RADV **26.2.7** and private RADV **26.3.1**. Both drivers reported **4 KiB** host-import alignment. On each driver the anonymous mapping returned a nonzero device address and GPU readback verified two successive CPU writes. Each driver refused the sealed-file pointer with `VK_ERROR_INVALID_EXTERNAL_HANDLE`. Khronos validation was active and emitted no VUIDs. This measurement covers the probe. The game stayed closed. [PSVI host-import implementation](https://git.disroot.org/flo/kyty/commit/ec685751fd7d6cb9301c3f04bbaa57117e3331d3) · [Kyty pull request](https://git.disroot.org/flo/kyty/pulls/249) · [Linux probe on GitHub](https://github.com/gmankab/KytyPS5/commit/7725e80e1bd14f99d7d18ec29303247a8ba92799)

The earlier Arch30 test imported the same kind of file-backed Linux guest memory by exporting a DMA-BUF, and verified the shader could read bytes written after mapping. [RX 6800 DMA-BUF results](2026-12-01-anykyty-radv-xmem.md#dma-buf-imports-in-arch30)

Flo merged the Linux probe into the PSVI branch at `157c43fe`. [Merged probe](https://git.disroot.org/flo/kyty/commit/157c43fed10438e0511c3b85980e2dfdc0e51115)

## Live PSVI rendering on the RX 6800

I built PSVI `d63ea91f` with the local Kyty ABI 1.7 bundle and allocator fix `868e9095`. Fedora Linux 45 Toolbox built the renderer offline. The Linux native plugin loaded interface v5 in the standalone probe with glibc’s optional static TLS set to zero. Both title launches used the RX 6800, stock RADV **26.2.6**, the same copied inputs, and `PSVI_RENDER_HEAP=0`. The renderer started with zero indexed shader modules in both runs.

The first launch used the host’s existing executable search path. Through the 120-second report, PSVI refused **190,733 operations** and made **zero Vulkan submissions**. The six SPIR-V files written during that run all passed Vulkan 1.3 validation when checked with Toolbox’s SPIRV-Tools **2026.2**.

I made that validator available to the second launch without installing anything on the host. PSVI took **GPU-rendered captures of Continue and the illustrated loading screen** after one confirmed Continue input. In its first 120 seconds of reports it lowered **29,053 operations**, recorded **3,155 Vulkan submissions**, and wrote **11 complete screenshots**. The Weston game window remained black and recorded zero PSVI window presentations. This launch did not enable the optional `KYTY_PSVI_WINDOW` handoff.

Both launches reached their **125-second** limit. The kernel logged no AMDGPU fault, ring timeout, or reset, and both read-only package views detached. The renderer’s 3D gameplay and open-world frame rate remain unverified. [PSVI revision](https://git.disroot.org/flo/kyty/commit/d63ea91fe7d50867d0a5107f2eaba6e244222053) · [Validator documentation PR](https://git.disroot.org/flo/kyty/pulls/255)
