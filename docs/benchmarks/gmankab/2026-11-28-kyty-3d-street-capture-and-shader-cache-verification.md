# November 28, 2026 · Kyty 3D street capture and shader cache verification

**Run by** [@gmankab](https://github.com/gmankab)

**3D workload** A second launch of Disroot Kyty `d054552d` with the same compressed mip fix and Xeon loader change used host RADV 26.2.6. Before the recorder started, it issued **328 guest flip requests in 80 seconds (4.10/s)** during the night street cinematic. In the corresponding 79.1-second sample, AMDGPU attributed **29.28%** graphics-engine activity to Kyty. The graphics command thread used **76.56%** of one CPU core. REA captured the calculation from the runtime and DRM counters. The four-frame recording ended after 189.6 seconds of recording overhead, with 20,359 call records. Those timings describe the recorder, whose per-call memory comparisons slow the title. The later skip reached black loading before the time cap. The story save watch saw no read in this run.

**Cache verification** The newer Disroot revision `ee39d796` switches the shader loop limit off by default. On this machine it retranslated **3,465 of 3,465 stored modules** from an older uncapped store in **123.9 seconds** and retained each module and all **1,719** stored pipeline records. Its shader-store fixture passed under REA in Fedora 45 Toolbox. [Default loop setting](https://git.disroot.org/flo/kyty/commit/f5281f6020f4b7b04d0305a91f6868a9a2d59958) · [Partial store carry-over](https://git.disroot.org/flo/kyty/commit/ee39d796f9e5e826e46eafdbda5062cb3e2d2ee4)

**3D replay** The cold baseline reached its 150-second limit during shader and pipeline compilation. A retry started with copies of the title run's shader and driver caches and reached its 115-second limit before completing a pass. REA captured both exits. These attempts yielded no comparison between the scan and index in 3D.

## November 29 CPU-only street replay

I built Flo’s `98dc4e47` in Fedora Linux 45 Toolbox. REA verified the archived capture’s 20,359 call records, including 20 submissions and 716 memory updates. The replay used Lavapipe 26.2.7 and a private headless Weston session with the Pixman renderer. The sandbox had no `/dev/dri` access. A synthetic capture completed two four-flip passes. [Flo’s CPU-only replay documentation](https://git.disroot.org/flo/kyty/src/commit/98dc4e472642aa67f385ecf8b6b445c9cc8ab7b0/docs/frame-capture.md)

The stock build stopped on Lavapipe’s 128 MiB storage descriptor limit. Local commit `6cf63346` keeps the full guest range in the buffer cache and caps the recorded Vulkan descriptor in CPU-only replay. The first patched attempt reached the memory guard during pipeline creation. Reusing its Mesa cache with a higher guard let both street passes finish, each processing **20 submissions and four flips**. The first pass took **338.7 seconds** with one pacing timeout. The warm pass took **3.003 seconds** with zero pacing timeouts and **1.466 seconds** of command-thread CPU time. Across both passes the replay watchdog fired twice, and the replay released 14 recorded register waits.

In the warm pass, the command thread spent **292.3 ms** in resource walks, **203.0 ms** in image-heap discovery, **176.1 ms** in descriptor work, and **140.7 ms** in texture-cache lookups. These are exclusive elapsed times on that thread. Replay memory writes occupied a separate **300.9 ms** thread phase. These results cover one warm replay of a scripted 3D sequence. Gameplay FPS and physical GPU utilization were outside this measurement.

The detailed CPU and operation counters were disabled during the street replay. REA confirmed that `KYTY_PERF_SUMMARY=1` enables them in a separate replay of the illustrated loading capture. Its warm pass recorded **60 operations** and **167.9 ms** of command-thread CPU time, matching the separate thread CPU clock. Resource walks, heap discovery and descriptor work are the first phases to compare on the street capture with the counters enabled.

## November 29 resource memo comparison

I built local revision `6e389a49` with counters for eligible lookups, plan skips, hits, stores and validation reads. REA confirmed the `perf_summary` and `materialization_memo` tests passed. A separate illustrated loading replay counted 216 plan skips and zero lookups. [Flo’s memo implementation](https://git.disroot.org/flo/kyty/commit/f652ace5)

Two separate Lavapipe processes replayed the same four street frames with the memo off and on. Each used a reflink copy of the same shader-store seed. An initial attempt regenerated the recipes because Kyty uses the executable timestamp as its default cache stamp. The profiling change only adds counters, so I reused the original timestamp through `KYTY_SHADER_CACHE_STAMP`. Both processes then loaded **1,057 shader modules and 927 pipeline records**. The restored first replay passes took **43.50 and 48.78 seconds**. Generating the seed took **349.83 seconds** in a separate run that overlapped a build.

Each setting had four measured warm passes. Every pass recorded four flips, 20 submissions, 2,104 draws, 3,957 dispatches and 204 readbacks, with zero new pipelines and zero pacing timeouts. Median command-thread CPU time excluding replay memory writes was **952.90 ms** with the memo off and **965.24 ms** with it on. REA counted **40,628 plan skips and zero memo lookups, hits or stores** across the enabled run, including warm-up. The current eligibility checks rule out every materialization in this capture. I kept the memo off for subsequent comparisons.

## November 29 PSVI scan and indirect dispatch validation

I built PSVI `02886f6a` with Fedora Linux 45 Toolbox Rust. REA captured conversion of the street recording to a **20.8 MiB** trace in **5.05 seconds**, with 46,488 walked packets and zero incomplete walks or read faults. The trace verified all 1,116 pages and 3,614 deltas. The available replay backend ran intake and scan. The resolve harness requires the separate Kyty shader translator bundle. [PSVI branch](https://git.disroot.org/flo/kyty/commit/02886f6a159b1418c6b4af0fdb46377b4e5a51ee)

The scan produced **2,116 draw and 4,168 dispatch records** over four frames. With the new counter in local commit `ca3e3f27`, all twelve runs produced matching counters and digests. Median CPU time for intake and scan was **7.45 ms** per four-frame pass. Of **1,823 indirect dispatch records**, **407** had `USE_THREAD_DIMENSIONS` set. The scan counts command records. The earlier Kyty replay counts operations that reached the renderer.

I cherry-picked Molier’s indirect thread-dimension change as `38779e9a`, preserving authorship. The focused shader configuration tests passed in both switch modes. Its guard compiled to Vulkan 1.3-valid SPIR-V. REA also captured a separate Lavapipe fixture issuing the actual guard and consuming its output through `vkCmdDispatchIndirect`. It checked rounded group counts, zero local size, empty dispatches, the per-axis limit, and the total group limit. All five cases passed with zero Vulkan validation errors. The fixture used synthetic inputs in a sandbox without GPU device access. [Molier’s indirect thread-dimension PR](https://git.disroot.org/flo/kyty/pulls/105)

The full Kyty runtime built on `test/flo-105-indirect-thread-dim`. With the switch enabled, its executable completed two CPU-only startup passes of a synthetic capture, each with four flips and no pacing timeouts.

## November 29 RX 6800 title run

I built Kyty `5303bb4c` with Molier’s fix and the Xeon `CLZERO` compatibility changes. The test used an RX 6800 with RADV 26.2.7, a Xeon E5-2670 v3, and Fedora Linux 45. I enabled `KYTY_GPU_INDIRECT_THREAD_DIM=1` and disabled the copy queue and recorder after an upstream report of queue timeouts. The title ran with a read-only package mount, a copied save, and headless Weston. Shader preparation translated **5,678 modules** and created **5,392 pipelines** in **242.0 seconds**, with zero reported translation or pipeline failures. [Upstream RX 7900 XTX report](https://git.disroot.org/flo/kyty/issues/96#issuecomment-386164)

The title passed Continue and reached the illustrated loading screen. In a 60-second window starting 200 seconds into the title, REA measured **84 completed guest flips (1.40/s)** with **733.45 ms** p95 spacing. AMDGPU attributed **0.317%** graphics-engine activity to Kyty, with no work charged to its separate compute or DMA counters. The process averaged **1.17 CPU core equivalents**. The runtime counted zero indirect dispatches through shutdown, so this run did not exercise the changed path in the title.

I stopped the test at about **280 seconds** into the title after a driver crash report. The kernel journal recorded no new AMDGPU timeout or reset during this run, and Niri kept its PID. The most recent recorded reset occurred at **03:33 local time**, during the earlier AnyKyty run. The test ended before reaching open-world gameplay. [Earlier reset and Niri recovery](2026-11-28-anykyty-intel-relinker.md)
