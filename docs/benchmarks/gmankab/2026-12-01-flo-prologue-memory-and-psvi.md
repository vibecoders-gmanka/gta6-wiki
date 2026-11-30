# December 1, 2026 · Flo Kyty Prologue memory changes and linked PSVI

**Run by** [@gmankab](https://github.com/gmankab)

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

On PSVI `da646955`, I checked the same 17 variants using the saved resource plan. All initially failed at a BVH intersection because the Rust matcher expected a descriptor record the C++ translator never writes. The fix skips BVH and BVH8 in the matcher and passed 47 CPU tests. Eight variants then reached a flattened shader-resource-table disagreement and nine reached a later flat-store mismatch. With independent resource discovery, the compiler lowered inline queries in six variants. None became eligible for an override. [Reference plan fix](https://git.disroot.org/flo/kyty/pulls/238)
