# November 28, 2026 · Later PS5 branch builds

**Run by** [@gmankab](https://github.com/gmankab)

- Disroot Kyty `af5e20d8` built as `1455a3d0` with the existing Intel loader and guest-memory compatibility commits. REA captured passes for the readback-wait, readback-batch, materialization-memo, memory-tracker, and recorder fixtures. [Disroot source](https://git.disroot.org/flo/kyty/commit/af5e20d8ecc8b67544d98dc31a41ceb94d97691f)
- AnyKyty's `arch/30fps` revision `3636f61ddf70` built with the same cache-flush PR. All three focused relinker tests passed. REA captured a successful conversion of the title and both bundled modules, followed by a Linux loader check with the 58 launch libraries. These checks cover build and launch preparation. [Performance branch](https://github.com/simnJS/AnyPS5/commit/3636f61ddf70) · [Cache-flush PR](https://github.com/boykopovar/AnyPS5/pull/26606)

**Disroot title run** Local revision `1455a3d0` reached the first exterior cinematic with shader compilation still in progress. The comparison of the writer-wait setting stopped before all four measurement windows completed. After **681 seconds**, the guest read through an invalid resource index. REA compared this run with the earlier recorder runs at **468** and **744 seconds** and reconstructed the same missing-entry value in all three. The reason for the missing resource is still unknown. The kernel logged no GPU reset in the latest run. [Disroot readback change](https://git.disroot.org/flo/kyty/commit/7db618b9)

**AnyKyty title startup** The same performance-branch build stopped during Vulkan startup on host RADV 26.2.6 in both a launch using the preceding build's cache and a cold-cache launch. REA matched both stacks to the driver reporting a failed Vulkan allocation during guest host-memory import. Both crashes occurred before the Continue screen. [Performance branch](https://github.com/simnJS/AnyPS5/commit/3636f61ddf70) · [Host-memory import change](https://github.com/simnJS/AnyPS5/commit/20249ba6caa)

**AnyKyty callback workaround** I rebuilt with a local switch to disable Vulkan memory-report callbacks. A cold run passed Continue and showed the illustrated loading screens. RADV still refused host-memory imports, and the existing sparse mirror supplied those reads. In a 45-second loading window, REA counted **1,003 completed presentations (22.29/s)**, **61.11 ms** p95 between completions, and **3.84%** graphics-engine activity for the title. In a later 125-second shader compilation window it measured **2.17%** graphics-engine activity and **3.31 CPU core equivalents**. This run used an empty shader cache. [Linux native test report](https://github.com/simnJS/AnyPS5/issues/168#issuecomment-7236154260)

The cold run reached its **25-minute** limit during first-scene pipeline compilation. Its last completed flip was at about **306 seconds**. The renderer reported **676** pipeline wait events totaling **822.64 seconds** and saved **226** Vulkan compute pipeline binaries. Across a continuous 549-second sample late in the run, the title averaged **0.44%** graphics-engine activity and **2.10 CPU core equivalents**. The kernel logged no graphics ring timeout.

The same build's warm run seeded the cache from that cold run. Its startup manifest reported **509** cached compute pipelines and **13** newly created ones before releasing the guest after **22.93 seconds** of preparation. In a separate 45-second illustrated loading window it completed **1,063 presentations (23.62/s)** with **62.27 ms** p95 and **6.58%** graphics-engine activity. These windows measure loading throughout different portions of the animation.

The warm run stopped after **299 seconds**. REA verified that the reported failure came from a guest software assertion. The kernel logged no graphics-ring timeout or reset in this run.

## Updated AnyKyty ray-query fixture

I built AnyKyty `arch/30fps` at `d470bac6ca` as local revision `7f69246264` with the same Intel cache-flush conversion and RADV memory-report workaround. REA captured a successful `kyty_shim_rt_oracle` CTest run. The fixture covers multi-tree and computed-header recognition, per-lane entry conditions, and SPIR-V emission. These checks exercise the compiler on synthetic inputs. Title coverage and the effect on frame times remain unverified for this revision. [AnyKyty revision](https://github.com/simnJS/AnyPS5/commit/d470bac6ca194860f74a466372ec3394dd6448ca) · [BVH recognition changes](https://github.com/simnJS/AnyPS5/pull/350)

## November 29 · AnyKyty arch/30fps Linux rebuild

I built `8b9920f2c55` with the Intel cache-flush relinker changes and RADV memory-report toggle on local branch `test/anykyty-8b9920f2-linux` at `2dd1ecbe8de`. Fedora Linux 45 Toolbox built the Kyty graphics core, runtime libraries, and relinker. REA captured passes for `kyty_shim_rt_oracle`, `relinker_conversion`, `amd64_only_converter`, and `to_intel_linux_stubs` in a sandbox without physical GPU access. The fixtures cover compiler and conversion behavior on this revision. [AnyKyty revision](https://github.com/simnJS/AnyPS5/commit/8b9920f2c5577f60bc7e795baf9426dfd12490cb)

The rebuilt source tree is identical to local revision `88c99079fac7`. The earlier hardware run of that tree reached the loading artwork and ended after a Radeon graphics-ring timeout. [Earlier hardware run](2026-11-28-anykyty-intel-relinker.md#warm-retest-with-restored-shader-layout)

## November 29 · AnyKyty generic graphics table heaps

I built gurtgg’s graphics table-heap patch on that Linux branch as `bec63422b53`. The change lets eligible sampled image tables use the image heap in generic graphics pipelines. REA captured passes for `kyty_shim_shader_store_encode`, `kyty_shim_variant_key_coverage`, and `kyty_shim_heap_read_emission` in Fedora Linux 45 Toolbox without physical GPU access. The shader-store test covers binding the heap view, preserving an adjacent direct image, and rejecting mismatched layouts.

I archived the 58 patched runtime libraries and the relinker. REA confirmed that the packaged graphics library’s dependencies resolve in Toolbox and that the relinker exposes the Intel Linux conversion option. These checks cover the package and shader fixtures. [AnyKyty PR #425](https://github.com/simnJS/AnyPS5/pull/425)

## November 29 · AnyKyty fallback and profiler fixtures

I built AnyKyty `arch/30fps` revision `c3380779557` as local revision `69c3a6806ba` with the same Intel cache-flush conversion and RADV memory-report toggle. This branch adds frame profiling and keeps the command thread from waiting on a shared compile when its fallback is still pending. REA recorded passes for the bench self-test, the variant-key fixture, and all eight frame-profiler tests in Fedora Linux 45 Toolbox without physical GPU access. [AnyKyty revision](https://github.com/simnJS/AnyPS5/commit/c3380779557036e29681c33882c6562731409c52) · [Fallback wait change](https://github.com/simnJS/AnyPS5/commit/4935c5b2ee8e1ed170f108426690f06645792eeb) · [GPU segment profiling](https://github.com/simnJS/AnyPS5/commit/e6d76b895891ed350b89fc98eb9cc082408c7475)

I replayed the same saved compute shader recipe set with fixed and runtime-sized image tables. The offline tool loaded **2,432 module records** and reproduced **one of four** recorded recipes for the selected shader. Both modes classified that held-out recipe as requiring a wait with no fallback. Each counted **182 waits among 198 realized synthetic variants**, plus one unrealized case. Fixed tables rebuilt a fallback once. Runtime-sized tables avoided that rebuild and served two synthetic cases at **81,925 descriptor writes each**.

The replay exercised the recipe matcher and simulated binding choices on the CPU. It measured neither runtime compile latency nor GPU execution. Both modes still left the same held-out recipe waiting.

### RX 6800 title run with frame profiling

I packaged all 58 runtime libraries from `69c3a6806ba`. REA captured a pass for each of the three relinker fixtures and checked 67 Linux loader mappings with the game package mounted read-only. The converted executable and two bundled modules were byte-identical to the preceding Linux native conversion.

The run used Fedora Linux 45, a Xeon E5-2670 v3, an RX 6800, host RADV 26.2.6, and a copy of the prior pipeline cache and autosave. The memory-report callback was disabled. The profiler recorded CPU-side stages with GPU timestamps disabled. GPU activity came from the emulator process's AMDGPU counters. In the successful launch the runtime built **2,398** shader modules during startup, and the manifest went idle after **151.1 s**. The first guest flip completed at title second **163.16**. One image-matched Continue press advanced the run.

| Window | Title seconds | Guest flips | FPS | P95 gap | Radeon graphics activity | CPU core equivalents |
|---|---:|---:|---:|---:|---:|---:|
| Manifest compilation | 40–130 | 0 | 0 | — | 0.18% | 11.83 |
| Illustrated loading screen | 267–297 | 878 | 29.27 | 33.60 ms | 11.12% | 5.24 |
| First exterior cinematic | 372–422 | 8 | 0.16 | 10,915.11 ms | 27.69% | 7.51 |

The first exterior flip completed at **372.13 s** after a **15.04 s** gap. Between title seconds 357 and 430, the log recorded **11** synchronous graphics compile waits totaling **5.06 s** and **5** synchronous compute compile waits totaling **3.81 s**. The runtime emitted zero descriptor resource-budget warnings.

The profiler recorded the guest command processor in `wait_label` in all **21** partial samples in the exterior window. In this revision that stage covers the wait for work when no queue entry is runnable. Across seven complete exterior frame intervals (**47.21 s**), that stage accounted for **46.04 s** of command-processor time. The execute thread recorded **5.03 s** of compilation waits and **9.32 s** in image-heap work. Timings from different threads can overlap. The dependency holding up command-processor work is still unresolved. [Profiler call site](https://github.com/simnJS/AnyPS5/blob/c3380779557036e29681c33882c6562731409c52/core/kyty/graphics/guest_gpu/graphicsRun.cpp#L1698-L1725) · [Upstream test report](https://github.com/simnJS/AnyPS5/issues/349#issuecomment-7252745909)

REA counted **4,076 scheduler submissions** across those seven frame intervals, including **3,343** recorded in the label stage. The final two intervals took **6.09 s** and **5.78 s**, with zero execute-thread compile wait. Those two intervals recorded **937 label-stage submissions out of 1,124**. The separate RELEASE_MEM counters reported three full drains totaling **0.7 ms** over five reporting periods. The profiler tags a submission with the active stage, so the label-stage count and the RELEASE_MEM drain count measure different events.

The corrected run ended at its **430 s** harness limit after 4,926 completed guest flips. It reached the cinematic, with controllable gameplay still unverified. The read-only package view detached. The kernel journal recorded zero AMDGPU faults, timeouts, or resets during the run. The first launch had stopped before its first flip because I supplied an invalid flip-timing argument. [Earlier RX 6800 run](2026-11-28-anykyty-intel-relinker.md#warm-retest-with-restored-shader-layout)

### RX 6800 retest with background startup compilation

I rebuilt `arch/30fps` revision `0de00e6bb1f` as local revision `fac2ac539ff` with the same Intel cache-flush conversion and RADV memory-report toggle. REA recorded five focused tests and the variant-bench self-test passing. The 58-library package resolved 67 loader mappings with the same Linux native executable and both bundled modules. [AnyKyty revision](https://github.com/simnJS/AnyPS5/commit/0de00e6bb1f71d034f7f02a343bf80e77da8fb1c)

The runtime used the cache and autosave from the preceding exterior trial, Fedora Linux 45, RX 6800, and host RADV 26.2.6. With `KYTY_STARTUP_WAIT_SECONDS=0`, the guest was released **0.13 s** after the startup queue began. The first guest flip presented at title second **13.35**, and one image-matched Continue press advanced the title. The preceding run used a different startup setting, revision, and cache.

| Window | Title seconds | Guest flips | FPS | P95 gap | Radeon graphics activity | CPU core equivalents |
|---|---:|---:|---:|---:|---:|---:|
| Illustrated loading screen | 102–132 | 818 | 27.27 | 46.53 ms | 10.39% | 11.92 |
| Late illustrated loading | 234–264 | 301 | 10.03 | 130.79 ms | 8.66% | 13.19 |

The last flip was #5,287 at title second **268.59**. The title exited with status **139** after **272 s**, during illustrated loading. REA matched guest assertion `int 0x41` at title offset `0xab7236` to an earlier run. The renderer logged zero synchronous graphics or compute compile waits before the exit, while background shader work was still unfinished. The kernel journal recorded zero AMDGPU faults, timeouts, or resets, and the read-only package view detached. [Earlier assertion and APR retest](2026-11-28-anykyty-intel-relinker.md#rx-6800-run-with-the-heap-to-table-corrections)

### Single-store APR completion retest

I applied Rafael Mendes's APR fix as `50f184d8d94`. Only `libkernel.prx` changed in the runtime package. REA verified all 15 APR and AMPR tests and the 67 loader mappings. With the same test executable and the baseline library, **6 of 24** repeated completion-store tests detected a completion written again after the consumer cleared it. The patched library passed **24 of 24**. [APR PR](https://github.com/boykopovar/AnyPS5/pull/24924)

I reused the same warm-cache seed, background-startup setting, and single image-matched Continue press as in the baseline. The patched run reached the harness limit at **540 s**, **500.19 s** after Continue. The baseline exited on the guest assertion **219.64 s** after Continue. The patched run recorded zero guest fatal signals and zero AMDGPU faults, timeouts, or resets. It remained in first-scene preparation through the time limit.

The last completed flip was #3,239 at title second **172.65**. During title seconds 200–245 the process delivered **zero flips**, with **6.50%** Radeon graphics activity and **8.99 CPU core equivalents**. The longest reported compute-pipeline wait was **71.24 s** for a prepared shader module without a driver pipeline. In the overlapping 286–356 s sample, graphics activity was **0.38%**, with **8.25 CPU core equivalents**. The final log summary counted **114 waits totaling 323.47 s** and saved **134 new shader modules and 16 graphics pipeline records**. The different loading progress leaves the assertion's cause and the effect on gameplay unresolved.

### Warm-cache APR retest

I reused the patched runtime and copied the cache it had saved. Startup restored **2,650 manifest shader modules** and released the guest after the **120 s** startup wait expired, with **4,697 of 5,909** jobs finished. VideoOut recorded its first completed flip at title second **134.55**. The prior run's **71.24 s** compute wait included a **6.02 s** Vulkan pipeline creation. REA verified that its binary was carried into the warm retry with an identical SHA-256 hash. Whether the title reached that pipeline in this retry remains unverified.

The last completed flip was #5,035 at title second **379.92**. During seconds **380–402**, as the renderer began first-scene work, it completed zero flips and averaged **19.63%** Radeon graphics activity and **3.82 CPU core equivalents**. The last pipeline summary counted **11 waits totaling 16.34 s**. Its longest reported wait was **7.35 s**.

At title second **403.92** the kernel reported a graphics ring timeout on the Radeon RX 6800, followed by a compute ring timeout **11 ms** later. Both records named the title's record thread. The kernel reported both ring resets succeeded and Niri stayed running. The title exited with status **65**. I stopped its scope and verified that the read-only package view detached. The run used host RADV 26.2.6 and ended during the transition into the first 3D scene.

### Descriptor-table validation on the RX 6800

I built `arch/30fps` revision `2bf2fd07406` as `1e7d7bca37` with the existing Linux native relinker, memory-report toggle and APR fix. The upstream changes reuse examined texture metadata backing and preserve the image-heap reserve for indirect views. [Settled descriptor metadata](https://github.com/simnJS/AnyPS5/pull/414) · [Image-heap reserve](https://github.com/simnJS/AnyPS5/pull/413) · [Follow-up heap reclamation](https://github.com/simnJS/AnyPS5/commit/2bf2fd074066aaaa7b104496bcef1cff3d8c20ca)

REA recorded seven focused tests passing under Mesa 26.2.7 Lavapipe. On the RX 6800 with Toolbox RADV 26.2.7, all four Vulkan fixtures passed for heap layout limits, incremental runtime image-table bindings, checked heap discovery, and heap exhaustion. The Khronos validation layer was inserted for each hardware fixture. The logs contained zero VUID messages and the kernel reported zero GPU faults, timeouts, or resets during the tests.

The read-only title loader resolved **67 mappings** with the new runtime. REA verified that the isolated RADV 26.2.7 driver had the same SHA-256 hash as the Toolbox driver used for the fixtures and enumerated the same RX 6800. These results cover the runtime package and the focused descriptor operations.

### RADV 26.2.7 title run and offline pipeline replay

I ran the descriptor-table build with isolated RADV 26.2.7, the APR fix and a **120 s** startup wait. The seed held the existing shader store, manifest and autosave. The Vulkan driver caches started empty. REA measured **19.00 FPS** and **10.95%** graphics-engine activity during title seconds 221–251. Two of the three screenshots in that loading window matched the earlier loading artwork within the chosen RGB threshold.

The last completed flip was #2,858 at title second **270.36**. During first-scene preparation at seconds **272–380**, REA measured zero flips and **2.59%** graphics-engine activity. The final pipeline summary counted **72 waits totaling 230.12 s**. The run reached the **540 s** limit with zero guest fatal signals and zero GPU faults, timeouts or resets in the kernel journal. It saved **64 new shader modules** and **four graphics pipeline records** while preparing the scene.

I used the upstream compute-pipeline replay tool to load the stored module associated with the run's **13.62 s** wait and create its pipeline on the RX 6800. REA measured **3,326.53 ms** for cold Vulkan pipeline creation and **1.45 ms** with the saved pipeline binary. Each invocation used a separate empty Mesa cache directory. The replay produced a binary with the same cache key and identical bytes as the one saved by the title run. The replay timing covers pipeline creation outside the title. [Compute pipeline replay documentation](https://github.com/simnJS/AnyPS5/blob/2bf2fd074066aaaa7b104496bcef1cff3d8c20ca/docs/dev/BUILD.md)

#### Warm RADV 26.2.7 title run

I reran the same Linux native build on the RX 6800 with a copy of the first run's caches, the same **120 s** startup wait and one image-matched Continue press. REA verified that the title loaded the saved pipeline for the exact compute module associated with the cold run's **13.62 s** wait. The warm run logged **493** cached-pipeline readiness events across the run.

During title seconds **210–240**, about 50–80 s after Continue, the title completed **531 flips (17.70 FPS)** with **76.14 ms** p95 frame time and **10.79%** graphics-engine activity. The comparable cold loading window was **19.00 FPS** with **10.95%** graphics-engine activity. Two of three sampled warm screenshots matched the reference artwork within the chosen RGB threshold. These measurements cover the illustrated loading screen.

The warm run completed its last flip at title second **252.06** and reached the **540 s** limit. During first-scene preparation at seconds **460–530**, it completed zero flips and averaged **0.39%** graphics-engine activity while using the equivalent of **4.49 CPU cores**. The final periodic pipeline summary counted **139 waits totaling 235.26 s**. The runtime logged **763 graphics pipeline creations** with explicit pipeline binaries disabled and saved **58 new shader modules** and **four graphics pipeline records**. Zero guest fatal signals, GPU faults, timeouts or resets were observed. Open-world frame rate remains unmeasured.

#### Second warm run with graphics recipe capture

I copied the previous run's updated cache and enabled queued graphics recipe capture on the same Linux native runtime. The guest was released after **70.72 s** once all **6,172** startup jobs were ready. The first completed flip was at title second **85.35**. After one image-matched Continue press, REA measured **840 completed flips (28.00 FPS)** during the artwork at title seconds **167–197**, with **38.16 ms** p95 spacing and **11.34%** Radeon graphics-engine activity. Nineteen of the 30 one-second buckets contained at least 30 flips, and the longest frame gap in the sample was **1.41 s**. The sampled images show different points of the loading animation across the two runs.

The last completed flip was #5,038 at title second **306.75**. During scene preparation at seconds **310–350**, the process averaged **57.89%** Radeon graphics-engine activity and **2.38 CPU cores** with zero completed flips. At title second **347.61**, the unfinished frame profile showed **19.16 s** of GPU waits inside execute-thread readbacks and **9.09 s** of execute-thread waits for pipeline compilation. The renderer's timing zones can overlap across threads.

The title exited with status **139** just under six minutes into the test. REA matched the fault and its caller to two earlier runs. The guest callback deliberately writes a marker to address zero. Its caller repeatedly checks for a changed timestamp before calling it, which is consistent with a title watchdog detecting a lack of progress. The exact thread or dependency it was waiting for remains unverified. The kernel journal recorded no Radeon fault, timeout or reset. No 3D frame or player control was observed. [Earlier occurrence](2026-11-28-anykyty-intel-relinker.md#expanded-shader-preparation-on-the-newer-runtime)

The graphics collector accepted **23 complete recipes** with zero missing dependencies or incomplete records. Merging them with the final title manifest added **two unique graphics records**. Shader and pipeline data stayed local. [Graphics recipe collection documentation](https://github.com/simnJS/AnyPS5/blob/2bf2fd074066aaaa7b104496bcef1cff3d8c20ca/docs/dev/THIRD_PARTY_KYTY.md)

#### Offline runtime image tables

The stock headless preparation helper constructed its pipeline cache with the runtime image-table limit set to zero. I reused the live renderer's descriptor-heap setup so the helper can load runtime-table variants on supported devices.

REA captured two serial trials on RADV 26.2.7 with separate copies of the same merged manifest and cache. Both reached the **24 s** preparation cap. The stock helper restored **1,397 modules** and logged **140** image or stage resource budget warnings. The patched helper restored **2,829 modules** and logged **zero** such warnings. Both loaded the Khronos validation layer and reported zero validation errors. These measurements cover offline pipeline preparation. [AnyPS5 PR #438](https://github.com/simnJS/AnyPS5/pull/438)

#### Instrumented Vulkan wait run

I ran the Linux native runtime with Vulkan wait failure logging and Khronos validation on the RX 6800 with RADV 26.2.7. The guest was released after **83.32 s** of preparation, advanced past Continue, and completed **3,706 flips**. The last flip was at title second **264.30**. The test exited with a guest watchdog signal during first-scene preparation. The title logged zero failed `vkWaitSemaphores` calls. The kernel logged zero AMDGPU timeouts or resets from the run, so the return code from the earlier RADV 26.2.6 incident remains unknown. [Test result](https://github.com/simnJS/AnyPS5/issues/439#issuecomment-7254317327) · [Logging patch](https://github.com/simnJS/AnyPS5/pull/440)

Validation reported seven indirect dispatches with a color-format image view used for depth-comparison sampling. The first validation warning was a fragment output without a matching color attachment. The effect of either finding on the guest watchdog remains unverified. REA decompiled the watchdog routine from a bounded section of the local binary. One path samples the progress timestamp after each one-second sleep and counts down from 30 when the timestamp stays fixed. A separate path checks the age of active timestamp entries. Both can invoke the same terminal callback, so the fault location alone cannot identify the stalled worker.

### November 30 · AnyKyty 7e4f63c on the RX 6800

I built all 58 Linux native runtime libraries from local revision `945e223664`, based on `arch/30fps` revision `7e4f63cda8` with the APR single-store change, local memory-report toggle and Clang lock-analysis fix. The title used Fedora Linux 45, RX 6800, isolated RADV 26.2.7 and the copied autosave. Khronos validation was disabled for this run. The shader store was rebuilt after its build stamp changed. The Vulkan pipeline cache loaded **110.18 MB** from the seed. [AnyKyty revision](https://github.com/simnJS/AnyPS5/commit/7e4f63cda85bd3f0865aa0363d91e7c52c336773) · [Clang fix](https://github.com/simnJS/AnyPS5/pull/517)

The guest was released after **123.95 s** with **2,719 of 5,277** startup jobs complete. Its first flip was at title second **138.86**. One image-matched Continue press advanced the title. In the illustrated loading window at seconds **229–259**, REA measured **836 completed flips (27.87 FPS)** with **33.94 ms** p95 frame spacing and **9.89%** Radeon graphics-engine activity.

The last flip was #5,231 at title second **354.19**. During seconds **529.58–584.58** the title completed zero flips and averaged **1.47%** Radeon graphics-engine activity and **3.35 CPU core equivalents**. During seconds **590.58–634.58** it again completed zero flips and averaged **1.36%** graphics activity and **3.31 CPU core equivalents**. These windows cover the available per-process measurements during scene preparation.

At title second **439.91** the unfinished frame profile recorded **55.49 s** in execute-thread pipeline waits and **2.09 s** in execute-thread GPU waits. Later read-only runtime samples at seconds **717.27–755.79** all showed a paused guest clock and an unchanged watchdog heartbeat. The clock had already accumulated **339.40 s** in completed pauses. The last periodic renderer summary counted **45 pipeline stalls totaling 559.51 s**, with a maximum of **43.17 s**. Several compute waits involved modules already prepared without a corresponding driver pipeline. The final manifest saved **70 new shader modules** and **eight new pipeline records**.

The harness stopped the title at **960 s** with exit status **124**. The AMDGPU kernel journal contained zero matching faults, timeouts or resets, and the title recorded zero failed Vulkan semaphore waits. The read-only package view detached. No 3D presentation or controllable gameplay was observed in this run.

#### Offline pipeline preparation with the matching shader store

The standalone Linux preparation helper initially failed to link because driver cache setup called a frame-replay function absent from that executable. I tested a local two-file change with a reflink copy of the previous run's cache. On RADV 26.2.7, the helper restored **3,822 shader-store modules**, reported the manifest idle at **246.5 s**, and exited successfully after **253.6 s**. The Vulkan cache grew from **122.44 MB** to **126.23 MB**. Khronos validation 1.4.350 loaded and logged zero VUIDs. AnyPS5 PR #486 now addresses the same linker error with a runtime parameter, so I closed the local patch's PR in its favor. [Current linker fix](https://github.com/simnJS/AnyPS5/pull/486) · [Local patch and RX 6800 test](https://github.com/simnJS/AnyPS5/pull/521)

#### Instrumented Vulkan wait run on RADV 26.2.6

I repeated the earlier instrumented run with the same Linux native runtime, copied cache seed and Khronos validation layer, switching to host RADV **26.2.6** on the RX 6800. It exited with status **139** after **30 s** during pipeline startup. The faulting instruction was inside the userspace RADV library. The validation layer loaded and logged zero validation warnings or errors. The title presented no frames and logged zero failed Vulkan semaphore waits. The AMDGPU kernel journal recorded no corresponding timeout or reset, and the read-only package detached. The exact Vulkan result from the original status-65 incident remains unknown. [Upstream test report](https://github.com/simnJS/AnyPS5/issues/439#issuecomment-7287855385)

REA symbolized the startup stack in the matching renderer binary. The host fault occurred in `vkAllocateMemory` during `GuestHostView::ImportRun`. RADV 26.2.6 started with an empty driver-specific Vulkan pipeline cache even though the separate shader store loaded from the seed. Successful background pipeline creation messages preceded the fault. [Backtrace and cache details](https://github.com/simnJS/AnyPS5/issues/439#issuecomment-7287973264)

#### Warm-cache retest with RADV 26.2.7

I kept the Linux native runtime and driver from the first 7e4f63c run. The copied offline-prepared cache loaded **126.23 MB** of Vulkan data and **3,822 shader-store modules**. I enabled queued recipe capture and shader variant logs for the retest. All **6,475** startup jobs were ready at **20.22 s**, compared with **123.95 s** to guest release in the first run. The first flip completed at **36.23 s**, compared with **138.86 s** previously.

In a comparable 30-second window about 50–80 seconds after Continue, the title completed **893 flips (29.77 FPS)** at **33.72 ms** p95 frame spacing and **11.31%** Radeon graphics-engine activity. The preceding loading sample was **27.87 FPS**. The displayed frames were illustrated loading artwork.

The last completed flip was #4,184 at title second **191.13**. At about **202 s**, the kernel reported an AMDGPU graphics-ring timeout and a successful ring reset. Two uncorrectable nonfatal PCIe AER messages preceded it. RADV reported a lost context, and the title exited with status **65** before a 3D frame was verified. The fatal assertion was in `MasterSemaphore::Refresh` at line 271, after `vkGetSemaphoreCounterValue`. The earlier report involved `vkWaitSemaphores`. This run printed no numeric Vulkan return code. The read-only package view detached. [Renderer source](https://github.com/simnJS/AnyPS5/blob/7e4f63cda85bd3f0865aa0363d91e7c52c336773/core/kyty/graphics/host_gpu/renderer/masterSemaphore.cpp#L264-L278) · [Upstream report](https://github.com/simnJS/AnyPS5/issues/439#issuecomment-7287973264)
