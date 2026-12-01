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

### Wayland presentation and the first 3D submissions

I enabled `KYTY_PSVI_WINDOW=1` for the same Linux native build and used a copy of the save with the PSVI shader and Vulkan caches from the successful validator run. PSVI attached a **1280×720** Wayland swapchain on the RX 6800. The first run presented **3,046 images** without a reported drop or error through its final 255-second report. The loading sequence averaged **1.82 presented FPS** from seconds 130 to 250. It reached a Rockstar logo before the 260-second limit.

The longer run used the same copied inputs and advanced Continue once after an image match. It passed the logo and presented **1,350 frames in 45 seconds (30.0 FPS)** of illustrated story loading. The first report with substantial 3D work ended at **370 s**. The last verified capture from the display buffer at **365.8 s** still showed illustrated artwork. An internal render-target capture at **379.7 s** was a solid color. The reports after 370 s counted **248 guest flips and zero window presentations** through the end of the 660-second trial.

Kyty logged **3,332** shader recipe translations in the startup burst, despite the PSVI plugin driving the renderer. Compilation took **117.9 s** in the short run and **109.7 s** in the long run. One six-second CPU sample during the short run's burst used about **13 cores**. A five-second sample after it ended used **1.14 cores**. The slow part of the loading sequence persisted after compilation.

A separate eight-second CPU-clock profile at about **334–343 s** attributed **2,666 of 2,938 samples** to the guest image. I matched sample addresses to executable ranges and unwind entries from the local PS5 binary. REA analyzed two bounded routines. One hot site was inside a loop scanning entries, and another routine looked up a packed index and conditionally appended it to a bounded list. The routines’ names and roles in illustrated story loading remain unresolved.

### Deferred resolve during the 3D transition

I repeated the 660-second run with `PSVI_RENDER_GPU_DEPENDENT=defer`. Both arms used the same PSVI and Kyty builds, Wayland handoff, seed, RX 6800 and stock RADV **26.2.6**. Both advanced Continue once, about 29 seconds after launch. The optional PSVI image heap and live call-program compilation were disabled in both arms.

| Resolve mode | First report with substantial 3D work | Subsequent guest flips through the last report | Subsequent window presentations | Subsequent operations refused / released |
|---|---:|---:|---:|---:|
| Default | 370.0 s | 248 | 0 | 803,712 / 856,278 |
| Deferred | 366.0 s | 412 | 0 | 1,186,513 / 1,279,242 |

REA aggregated the log intervals after each arm's first 3D report. In the deferred arm, the renderer attempted **822,769** deferred operations and recovered **5,861**. It refused **721,789** because a page-table writer had not rendered, about **88%** of deferred refusals. The diagnostic groups downstream refusals under a missing writer when the renderer cannot bound its writes. These counters do not identify why the first writer failed. The deferred run captured internal targets after presentations stopped, with no complete 3D frame on screen.

Both runs ended at the 660-second harness limit. The kernel logged no AMDGPU fault, ring timeout, or reset, and both read-only package views detached. The guest-flip totals reflect different workloads and give no gameplay FPS comparison. [Deferred resolve implementation](https://git.disroot.org/flo/kyty/src/commit/d63ea91fe7d50867d0a5107f2eaba6e244222053/crates/psvi-ffi/src/defer_deps.rs) · [Linked-program write bounds](https://git.disroot.org/flo/kyty/commit/f7d0092e)

### Linked shader programs

I repeated the deferred configuration with `PSVI_RENDER_CALL_PROGRAMS=1` and `PSVI_DIAG_PTW=1`. The plugin enabled its linked-program store with zero entries. The copied inputs and renderer were unchanged. Continue matched about **39 seconds** into the run, about 10 seconds later than in the preceding pair.

The run passed the Rockstar logo, then presented black frames. It recorded **2,100 window presentations in 70 seconds** from seconds 580 to 650, with four draws and one dispatch per frame. The final **655-second** report showed zero linked-program requests and zero linked-program emissions. The page-table writer diagnostic had no records, and a save watcher attached after startup recorded no events. This launch did not reach the 3D workload needed to test the linked-program path. The harness missed the process exit status. I removed the leftover scope and detached the package view. The kernel logged no AMDGPU fault, ring timeout, or reset.

### Skipping Kyty recipe replay when PSVI drives rendering

I tested the existing null-renderer warm-up condition around the recipe replay call in Kyty. It leaves the explicit offline precompile and restamp modes eligible. The Linux native patch was tested on local Kyty `868e9095` with PSVI `d63ea91f`, Fedora Linux 45 Toolbox, stock RADV **26.2.7**, and the RX 6800.

Both 65-second launches used the same copied inputs and PSVI plugin. The baseline queued **3,332** recipe translations. The patched launch queued **zero** and PSVI still presented startup output through Wayland. The 60-second reports recorded **3,846** presentations on the baseline and **5,936** on the patch. The patched build indexed **zero** stored shader modules and the baseline indexed **16** from the same input directory. Continue was untouched, and this comparison does not isolate a speedup or measure gameplay. Both runs ended at the time limit, both package views detached, and the kernel logged no AMDGPU fault, ring timeout, or reset. [Kyty recipe replay PR](https://git.disroot.org/flo/kyty/pulls/264)

Flo merged the recipe replay fix as `30d32148`. [Merged revision](https://git.disroot.org/flo/kyty/commit/30d32148dddc06c495805101c6f664e4658ee4e1)

## DMA-BUF imports on the RX 6800

I tested the optional Linux DMA-BUF importer on local PSVI `a9e5dd69`, based on Flo PSVI `9ab1aafa`. One Vulkan device allocated and exported **128 KiB** of host-coherent system RAM. I mapped it through Linux as Kyty does. A second device on the same RX 6800 bound a **4 KiB** buffer at offset **64 KiB** and obtained a nonzero device address.

Both stock RADV **26.2.7** and private RADV **26.3.1** read back two successive CPU writes through the second device. A GPU write through the imported buffer appeared in the CPU mapping. The fixture also checked rejection of misaligned and out-of-bounds ranges. Khronos and synchronization validation were enabled and emitted no errors on either driver. The ordinary Vulkan library suite had **36 passes** and left the opt-in GPU fixture out. The linked FFI check passed in Fedora Linux 45 Toolbox. REA captured the test outputs and successful exits. The game stayed closed for these checks. PSVI still needs to receive Kyty's exported allocations and order its use of them with guest access. [DMA-BUF import PR](https://git.disroot.org/flo/kyty/pulls/265)

Flo merged the importer into the `psvi` branch at `d113844f` and reported that all tests build and pass on Linux. The imported Vulkan code matches the tested commit. [Maintainer verification](https://git.disroot.org/flo/kyty/pulls/265#issuecomment-387583) · [Merged revision](https://git.disroot.org/flo/kyty/commit/d113844f0ab30973c96363cd67a7f8dc797d2654)

## First 3D transition with the two-level page table

I tested the Linux native PSVI `a9e5dd69` plugin with Kyty `1383da18`, stock Toolbox RADV **26.2.7**, and the RX 6800. The optional DMA-BUF importer was inactive. The launch used the same copied save and cache seed as the earlier deferred run, `PSVI_RENDER_HEAP=0`, and one image-matched Continue press. The translator stamp changed and PSVI indexed zero stored shader modules at startup. The first page-table report showed **940 entries** in a **320 KiB** table image. The report's single slot used **2,368 KiB**. [Upstream page-table change](https://git.disroot.org/flo/kyty/commit/9ab1aafa9db33f03da66daec9424382788a05c49)

The illustrated loading sequence presented **1,349 frames in 45 seconds**. The report ending at **380.9 s** was the last with window presentations. The first refused page-table writer in the diagnostic was a 3D draw in frame **6,902**. The resolver reported `NoProgram` and had no vertex module for it. The same reason is used for unavailable and pending shaders, so this trace does not identify which condition applied to that draw.

After the heavy 3D report at **390.2 s**, the renderer completed **298 guest flips and zero window presentations**. It attempted **590,788** deferred operations and rendered **4,195**. Of the **586,593** deferred refusals, **517,785**, about **88%**, were attributed to a page-table writer that had yet to render. The final Wayland capture was black. The launch ended at the **660-second** limit, with no AMDGPU fault, ring timeout, or reset in the journal. The read-only package view detached.

REA captured an eight-second CPU sample during loading at title second **331**. The PS5 executable accounted for **1,102 of 1,351** samples. Four hot instructions in one bounded routine accounted for **109** samples. Decompilation and disassembly found atomic retries and a scan over records with a fixed stride. The sample does not establish the routine's role in loading or connect it to the later shader refusal.

The run wrote a **273.63 MB** shader store, a walk cache, a pipeline cache, and a registration key file. I verified a warm seed using those `_PipelineCache` files with the original save and host shader cache. Open-world movement and a matched xmem comparison remain unmeasured.

### Warm repeat

I repeated the Linux native run on the same RX 6800 with the same binaries, RADV 26.2.7, save, and host shader cache. Only the title's `_PipelineCache` came from the completed run. PSVI loaded **2,525 modules** and **3,371 programs with plans**. The registration log showed **54** queued shader keys and later reported all 54 prewarmed. The run matched Continue once at **36.5 s** and presented **1,350 illustrated frames in 45 seconds**.

The report ending at **441.2 s** was the last with window presentations. The first page-table refusal was in frame **8,848**. The draw with an unresolved mesh module was refused because an earlier producer had not rendered. Three preceding compute pipeline waits logged timeouts. By the second, the renderer had exhausted the **10 s** frame budget. The third waited less than **0.1 ms**. Those lines reported **657–701** entries at the same or higher queue priority. The trace did not record the exact resource edge from one of those dispatches to the draw.

After the 441.2-second report, PSVI logged **16 guest flips and zero window presentations**. It rendered **463 of 90,148** deferred operations. The two most common deferred refusals were **58,516** for an earlier page-table writer and **30,908** for an earlier producer. The final Wayland screenshot was entirely black. The launch ended at the **660-second** limit, the read-only package view detached, and the kernel journal showed no AMDGPU fault, ring timeout, or reset. Open-world gameplay remains unverified.

### Prioritizing the pipeline the renderer waits on

I tested the priority change in local PSVI `ce6c0984` on the same RX 6800, RADV 26.2.7, save, and warm `_PipelineCache`. Both runs loaded **2,525 modules**. The new priority is used only when the renderer is about to wait within its existing deadline. The service test held its worker on one request, queued two frame pipelines, then showed that the later request moved ahead when the caller waited for it. It compiled once and kept its original result handle.

| Compute module | Baseline first wait | Patched first wait |
|---|---:|---:|
| `e6af2828d4b52280` | Timed out at 5,000.1 ms | Ready after 102.9 ms |
| `bf1ae401bdd0babe` | Timed out at 4,891.8 ms | Ready after 25.8 ms |
| `5a009ad8587eb380` | Frame budget exhausted | Ready after 96.6 ms |

The patched run still had **651–658** frame entries queued in those three reports. It logged zero pipeline wait timeouts, compared with 17 logged by the baseline. Both runs presented zero window frames after their first heavy 3D report. The patched run's first page-table refusal again cited a producer that had yet to render. Frame counts and workloads differed between runs. This comparison measures the three matching pipeline waits and does not establish a gameplay FPS gain. The patched run reached its time limit and the kernel logged no AMDGPU fault, ring timeout, or reset. The submitted revision also passed **22** compile service and **89** FFI library tests. [Pipeline priority PR](https://git.disroot.org/flo/kyty/pulls/268)

### Refusal diagnostics with a revised prewarm list

I repeated the Linux native priority build on the RX 6800 with PSVI refusal diagnostics and a revised prewarm list. It loaded **2,806** shader modules and queued **577** prewarm entries. REA captured two early refusals in one frame. A translated module was still being checked by `spirv-val`, and another operation needed an image-heap slot. The diagnostic attributed no downstream operations to either refusal in that frame. A separate local Rust compilation overlapped the test.

The last capture at title second **654.6** still showed character artwork. PSVI presented **2,057 window frames** in the 70-second interval ending at second 650. The test stopped at the **660-second** limit before it recorded the heavy 3D workload from the earlier runs. The read-only package view detached, and the kernel logged no AMDGPU fault, ring timeout, or reset. The cause of the earlier page-table dependency chain remains unverified. Flo integrated the priority change at `31dae194`. [Maintainer verification](https://git.disroot.org/flo/kyty/pulls/268#issuecomment-387596)

REA also verified that all eight compute modules named in the baseline's timeout lines are present in its saved shader store. Four were missing from its selected pipeline list. I verified a separate cache seed that requests those eight first. The priority test used the original seed.

## ABI 1.8 and polling queue completion

I built upstream PSVI `5fdafb20` with its pinned Kyty `30d32148` translator plus our Linux PIC allocator fix. All **five** C API tests and **114** Rust tests passed. Two opt-in Rust tests were ignored. REA loaded interface v5 from the shared library with glibc's optional static TLS set to zero.

On the RX 6800 with stock RADV **26.2.7**, I replayed an existing four-frame capture with an identical starting shader store and Vulkan validation enabled in both submission modes. The matching final reports each lowered **58 operations** through **eight submissions**. Blocking mode waited on all eight and recorded **4.65 ms** of unit wait time. Polling mode blocked on zero and recorded **0.02 ms** of wait bookkeeping. The earlier passes lowered different operations. Both launch modes reported two `VUID-vkDestroyDevice-device-05137` errors during teardown and completed without a logged GPU fault or reset. [Polling implementation](https://git.disroot.org/flo/kyty/commit/c2cc1b499b6217df14371b5d6871eeeae5dc1433)

The shutdown regression fixture left a pipeline-device reference pinned to the final queue submission. The original code reported a leaked wrapper on llvmpipe. Local fix `b8cfcd42` releases the completed pins after waiting for the queue. The fixture then passed with Vulkan synchronization validation. In the RX 6800 polling replay, REA counted **zero validation errors** after the fix. Its matching final report still lowered 58 operations in eight submissions. [Shutdown fix PR](https://git.disroot.org/flo/kyty/pulls/270)

In the live test with polling and the image heap enabled, ABI 1.8 reset the shader store. Continue matched at **36.7 s**. The launch reached its **900 s** time limit with the Rockstar logo still visible and **3,269** Wayland presentations in the last report. A separate local build and disk cleanup overlapped the run. The kernel logged no AMDGPU fault, ring timeout, or reset. The read-only package view detached, and the renderer submitted no heavy 3D workload in this sample.

I ran Kyty's offline shader-store verification against a reflinked copy of the earlier **2,806-module** store. ABI 1.8 retranslated and kept **1,242** modules in **17.3 s**, with zero differences in the compared modules or their plans. The other **1,564** modules lacked recipes and were dropped from the copy. REA confirmed the original checksum. This prepares a warm-cache title test with the new emulator.
