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

### Shader resource table forwarding in CPU-only street replay

I used the same street capture, `6e389a49` executable, and byte-identical shader-cache seeds to compare shader resource table forwarding. Both runs used Lavapipe in a sandbox without GPU device nodes. Kyty's CPU replay recorded command buffers and supplied captured guest memory for readbacks. It left command execution out of the measurement.

Each mode completed five measured warm passes with four guest flips, 20 submissions, 2,104 draws, 3,957 dispatches, and zero new pipelines, stalls, or pacing timeouts per pass.

| Forwarding | Readbacks per pass | Median command-thread work | Median readback recording time |
|---|---:|---:|---:|
| Off | 204 | 933.78 ms | 8.49 ms |
| On | 190 | 931.26 ms | 8.35 ms |

REA counted **2,372 recorded forwarded-word copies** across the emitted reports, including warm-up. The path reduced readback calls by **6.9%** in this replay. Command-thread time differed by **2.52 ms**, within the variation between passes. GPU synchronization cost and gameplay performance still need a physical comparison.

## November 29 PSVI scan and indirect dispatch validation

I built PSVI `02886f6a` with Fedora Linux 45 Toolbox Rust. REA captured conversion of the street recording to a **20.8 MiB** trace in **5.05 seconds**, with 46,488 walked packets and zero incomplete walks or read faults. The trace verified all 1,116 pages and 3,614 deltas. The available replay backend ran intake and scan. The resolve harness requires the separate Kyty shader translator bundle. [PSVI branch](https://git.disroot.org/flo/kyty/commit/02886f6a159b1418c6b4af0fdb46377b4e5a51ee)

The scan produced **2,116 draw and 4,168 dispatch records** over four frames. With the new counter in local commit `ca3e3f27`, all twelve runs produced matching counters and digests. Median CPU time for intake and scan was **7.45 ms** per four-frame pass. Of **1,823 indirect dispatch records**, **407** had `USE_THREAD_DIMENSIONS` set. The scan counts command records. The earlier Kyty replay counts operations that reached the renderer.

I cherry-picked Molier’s indirect thread-dimension change as `38779e9a`, preserving authorship. The focused shader configuration tests passed in both switch modes. Its guard compiled to Vulkan 1.3-valid SPIR-V. REA also captured a separate Lavapipe fixture issuing the actual guard and consuming its output through `vkCmdDispatchIndirect`. It checked rounded group counts, zero local size, empty dispatches, the per-axis limit, and the total group limit. All five cases passed with zero Vulkan validation errors. The fixture used synthetic inputs in a sandbox without GPU device access. [Molier’s indirect thread-dimension PR](https://git.disroot.org/flo/kyty/pulls/105)

The full Kyty runtime built on `test/flo-105-indirect-thread-dim`. With the switch enabled, its executable completed two CPU-only startup passes of a synthetic capture, each with four flips and no pacing timeouts.

### PSVI title sync-point planner

I built Flo's `955cef93` with Fedora Linux 45 Toolbox Rust 1.100.0 and Kache 2.3.1. All **30 selected CPU tests** passed across the planner, shader decoder, IR, translator, and SPIR-V emitter. The planner tests checked buffer hazards within a title epoch, dependency preservation across a drain, and image layout transitions. [PSVI revision](https://git.disroot.org/flo/kyty/commit/955cef93b7cdbc1f5027e88c585ad972c8fe2934)

REA measured the same synthetic **2,048-dispatch** input under both ordering models. Its 128 epochs each contained 15 overlapping writes and one read, with an explicit drain between epochs. I alternated 11 measurements per setting after two warm-up plans and validated both plans with the matching dependency checker.

| Planner ordering | Dispatch groups | Barrier commands | Median CPU plan time |
|---|---:|---:|---:|
| Always infer dependencies | 2,048 | 2,048 | 0.478 ms |
| Use title sync points | 128 | 127 | 0.349 ms |

The test measured CPU planning with GPU device nodes absent. The real-frame planner needs the reference shader translator bundle. The upstream Rust translator reports zero matching stored-module interfaces at this revision. [Compiler status at the tested revision](https://git.disroot.org/flo/kyty/src/commit/955cef93b7cdbc1f5027e88c585ad972c8fe2934/crates/psvi-shc/README.md)

## November 29 RX 6800 title run

I built Kyty `5303bb4c` with Molier’s fix and the Xeon `CLZERO` compatibility changes. The test used an RX 6800 with RADV 26.2.7, a Xeon E5-2670 v3, and Fedora Linux 45. I enabled `KYTY_GPU_INDIRECT_THREAD_DIM=1` and disabled the copy queue and recorder after an upstream report of queue timeouts. The title ran with a read-only package mount, a copied save, and headless Weston. Shader preparation translated **5,678 modules** and created **5,392 pipelines** in **242.0 seconds**, with zero reported translation or pipeline failures. [Upstream RX 7900 XTX report](https://git.disroot.org/flo/kyty/issues/96#issuecomment-386164)

The title passed Continue and reached the illustrated loading screen. In a 60-second window starting 200 seconds into the title, REA measured **84 completed guest flips (1.40/s)** with **733.45 ms** p95 spacing. AMDGPU attributed **0.317%** graphics-engine activity to Kyty, with no work charged to its separate compute or DMA counters. The process averaged **1.17 CPU core equivalents**. The runtime counted zero indirect dispatches through shutdown, so this run did not exercise the changed path in the title.

I stopped the test at about **280 seconds** into the title after a driver crash report. The kernel journal recorded no new AMDGPU timeout or reset during this run, and Niri kept its PID. The most recent recorded reset occurred at **03:33 local time**, during the earlier AnyKyty run. The test ended before reaching open-world gameplay. [Earlier reset and Niri recovery](2026-11-28-anykyty-intel-relinker.md)

## November 29 graphics submission timing

REA matched each main-output flip to its request in the previous run. Before Continue, both median intervals were **33.33 ms**. During illustrated loading they were **711.81 ms** between requests and **716.63 ms** between completions. The presentation queue emptied after every measured flip. An older run cleared its presentation queue the same way at **1.67 flips/s**. The delay was already present when the graphics command processor requested each flip.

Local commit `149e856b` reports accepted graphics lists and time spent scanning PM4, waiting for the previous graphics suspend point, and waiting for work on an empty queue. The reporter tests passed. REA captured two software replays of the loading scene through Lavapipe 26.2.7, each with four submissions and four flips. The counters observed eight graphics lists and 1.21 ms in prescan across both passes. The replay had no access to the physical GPU.

The RX 6800 run reused the shader cache from `5303bb4c` because the timing changes leave shader translation and cache formats intact. It loaded **5,682 modules** and **5,396 pipeline records** in **2.39 seconds**. In the 60 seconds from title second 80 through 140, Kyty accepted **86 graphics lists** and completed **86 flips (1.43/s)**. The command thread waited with an empty queue for **59.90 seconds**. Prescan took **10.45 ms** and suspend-point waits registered **0 µs**. AMDGPU attributed **0.41%** graphics-engine activity to Kyty.

In a separate 20.20-second sample from the same phase, one guest thread used **96.45%** of a CPU core. It spent **9.57 seconds** in the kernel and **9.91 seconds** in user space. The command thread used **0.59%** of a core. The Tracy capture recorded emulator instrumentation but no CPU instruction samples, so the cause of the hot guest thread remains unknown.

The title later returned to the illustrated loading cards at **29.98 FPS**. REA counted **1,799 completed flips** from title seconds 368 through 428, at **33.66 ms** p95 spacing. AMDGPU attributed **2.08%** graphics-engine activity to Kyty in this window. The command thread spent **52.09 seconds** with its work queue empty while the title and its worker threads averaged **3.50 CPU core equivalents**.

The first heavy indirect work began around title second 552. In the next measured 30 seconds, from seconds 560 through 590, the renderer processed **165 indirect dispatches** while the title completed zero flips. The command thread used **28.59 seconds** of CPU time and had work available throughout. Radeon graphics activity was **0.31%**. A later 24-second Tracy capture assigned **23.52 seconds** of exclusive command-thread time to the indirect-dispatch handler. In the overlapping window from seconds 620 through 642, the shader log recorded **67 compute variants**, with **5.67 seconds** of inline translation and **16.36 seconds** of SPIR-V emission. These timings locate the long transition in cold shader compilation.

The title rendered the scripted nighttime sequence. From seconds 720 through 780, it completed **25 flips (0.42/s)** at **10.78%** graphics-engine activity. From seconds 910 through 970, it completed **133 flips (2.22/s)** at **31.23%** graphics-engine activity and **666.98 ms** p95 spacing. In the later minute the command thread used **50.89 seconds** of CPU time, processed **85,503 indirect dispatches**, and reported **1.58 seconds** waiting on the GPU. The earlier loading bottleneck had given way to a busy command thread feeding the renderer. These are scripted sequence measurements.

A held Cross input left the same shot visible after release. Eight-second holds of the right stick in opposite directions gave no matching camera response while the dialogue shots continued. A 24-second Tracy capture later in the sequence put **5.13 seconds** of command-thread self time in buffer rebinding, **5.09 seconds** in the indirect-dispatch handler, **4.01 seconds** in scheduler waits, and **3.12 seconds** in batched buffer readback. These elapsed times include waits. Buffer rebinding is on the path addressed by the proposed chunk-pool upload deduplication. [Upstream pool-upload PR](https://git.disroot.org/flo/kyty/pulls/107)

From seconds 1110 through 1170 the later shots averaged **1.18 FPS** with **39.60%** graphics-engine activity. The command thread used **43.02 seconds** of CPU time and reported **7.51 seconds** waiting on the GPU. Peak process VRAM was **7.95 GiB** in this window.

The sequence then showed the character standing among vehicles and palm trees with most terrain missing. From seconds 1218 through 1278, REA counted **221 completed flips (3.68/s)** with **316.32 ms** p95 spacing and **20.60%** Radeon graphics activity. Right and left camera inputs and forward and backward movement inputs left the same view and pose visible. This run yielded no confirmed player control.

The 22-minute limit ended the run while it was still presenting. The final image showed a dawn exterior with a large green artifact. The kernel recorded no AMDGPU timeout or reset, and Niri kept the same PID. The run’s shader store grew from **717.6 MB** to **911.5 MB** and was retained privately for a warm comparison.

## November 29 chunk-pool upload deduplication

I ran local revision `1608ed23` with pool upload deduplication and pool GPU-clean handling enabled on the RX 6800. This launch reused the prior run’s warm cache and loaded **6,853 shader modules** and **6,568 pipeline records** in **3.01 seconds**. The earlier run used a smaller cache, so the two startup and FPS results describe their respective runs. [Upstream pool-upload PR](https://git.disroot.org/flo/kyty/pulls/107)

During the opening sequence, one guest thread again used about **97%** of a CPU core. In a 14-second profile, three Zydis decoding functions accounted for **62.11%** of **2,259** user-mode instruction samples from that thread. REA found samples in the `CLWB` fallback’s address calculation and verified that the compiled fallback calls the full Zydis decoder. The existing `--amd-cpu` setting is a candidate for a repeat on this build. [Earlier CPU-patch comparison](ps5-kytyps5-startup.md)

From title seconds 590 through 650, the night sequence delivered **149 flips (2.48/s)** with **834.38 ms** p95 spacing and **17.82%** Radeon graphics activity. The command thread used **54.73 seconds** of CPU time. Six complete nearby upload reports recorded **100,494 MiB** of pool bytes skipped and **326 MiB** uploaded. Deduplication skipped **99.68%** of those bytes. A 14-second render-thread profile during the early night sequence attributed **37.35%** of **9,669** user-mode instruction samples to XXH3. The build already used AVX2 for that hash.

I compared hashing a copied page, comparing against a byte mirror, and hashing a contiguous backing view first. The three modes produced identical upload signatures. On the 27 MiB synthetic workload, median times from seven alternating trials were **143.33 ms**, **165.11 ms**, and **67.92 ms** respectively. Local commit `b3902e32` hashes the backing in place to identify unchanged pages and still hashes the exact staged bytes for pages it uploads. The renderer object compiled and an extracted-loop fixture passed six cases, including an absent backing view and a remap during verification. The synthetic timings measure the page scan.

The first Cross hold displayed the Skip prompt during the credits. A second hold from the driving shot advanced to black loading and then a daylight cutscene. From title seconds 1060 through 1120, REA measured **172 completed flips (2.87/s)**, **383.81 ms** p95 spacing and **19.73%** graphics activity. The command thread used **54.48 seconds** of CPU time. A Start press and another Cross hold during the daylight scene left the cutscene visible. The second scene displayed the Skip prompt while Cross was held.

In the last minute with a confirmed package read, title seconds 1348 through 1408 averaged **1.18 FPS** with **26.30%** graphics activity and **9.57 GiB** peak process VRAM. The read-only view last passed its health check at title second **1416.9**. The launcher exited with status **143**, and the package reader was gone when the mount returned `ENOTCONN`. The title was still presenting in its scope. I stopped that scope and released the detached mount. The kernel logged no GPU reset and Niri kept its PID. The process that initiated the termination remains unidentified. The save watch logged only its startup events, and player control remains unverified.

## November 29 CPU instruction patches and direct backing hashes

I launched `b3902e32` with `--amd-cpu`, in-place pool hashing and the same shader-cache and save seed as `1608ed23`. The loader reported native replacements at **10 CLWB** and **2,278 CLZERO** sites. Its CPU extension fixtures passed. I started the launch in a separate process session. After the tool’s observation handle exited, the title scope stayed active and the package reader continued to pass read-only health checks.

REA measured 30-second windows beginning four seconds after the image-matched Continue press in both runs. The new build completed **900 flips at 30.0 FPS**, with **33.55 ms** p95 spacing and **3.01%** Radeon graphics activity. The prior run completed **50 flips at 1.67 FPS**, with **650.12 ms** p95 spacing and **0.43%** graphics activity. These samples cover the opening artwork. The updated build and CPU flag changed together.

The first frame with at least 500 draws arrived between title seconds **228 and 230**, about **290 seconds** earlier than in the previous warm run. In seconds 236 through 296, REA counted **217 completed flips (3.62/s)** with **416.53 ms** p95 spacing and **18.83%** Radeon graphics activity. The command thread used **53.95 seconds** of CPU time. Six nearby reports recorded **95,568 MiB** skipped and **312 MiB** uploaded, or **99.67%** of the eligible pool traffic skipped.

The newer night-sequence render-thread profile recorded **7,833 user-mode instruction samples**. XXH3 accounted for **32.87%** and the libc memory-move function for **1.80%**. The earlier profile measured **37.35%** and **14.10%** respectively. The profiles cover different moments in the sequence. The retained CPU load gives a baseline for comparing the backing-hash change under matched conditions. Player control and stable 30 FPS in 3D remain unverified.

The same run advanced from the night sequence to daylight credits. REA captured eight-second holds in each camera direction and eight-second holds in each movement direction. The credit card, camera and character position stayed fixed through the probe. Holding Cross brought up Skip. The credits later advanced to another shot, and the save watch still showed only the startup events.

| Title seconds | Completed flips | FPS | P95 spacing | Radeon graphics activity | New pipelines | Shader-data readback waits |
|---|---:|---:|---:|---:|---:|---:|
| 540–600 | 87 | 1.45 | 1,150 ms | 35.69% | 79 | 12.89 s |
| 880–940 | 129 | 2.15 | 667 ms | 62.20% | 2 | 22.09 s |
| 940–1000 | 134 | 2.23 | 500 ms | 65.61% | 0 | 25.60 s |

The last sample recorded **13,012 readback submissions** and **7,691 proactive flushes**. AMDGPU attributed about **284 ms of graphics-engine activity per completed flip** to Kyty from the process counter. This is aggregate engine time divided by completed flips. It quantifies the rendering work alongside the readback waits, which can overlap. The three samples cover scripted scenes. At the last recorded check the read-only package remained healthy and the kernel journal had no new GPU reset.

The read-only mount stayed healthy past the earlier failure point. The run later showed a waterfront shot after the credit text cleared. A second REA-captured input probe held both camera directions and both movement directions for eight seconds each. The camera and character stayed fixed relative to the pier. During title seconds **1444–1484**, the emulator completed **134 flips (3.35 FPS)** at **350.12 ms** p95 spacing and **15.59%** graphics activity. This window created zero pipelines. Shader-data readback waits totaled **2.48 seconds**, and the renderer recorded **7,827 proactive flushes**. The story save watcher remained active and recorded only the initial open and read before the Continue press.

A nearby 14-second profile recorded **6,481** user-mode instruction samples on the render thread. The XXH3 function accounted for **21.09%** of them. On the sampled title main thread, the exception handler and instruction emulator together accounted for **152 of 846** samples. The profile and waterfront metrics show where costs remain after the day credits. They do not establish a player-controlled scene.

## November 29 player-controlled Prologue camera

The same read-only run displayed the Prologue title card about 31 minutes and 37 seconds after startup. In the prison bunkroom, a three-second Start press opened the pause menu. A D-pad press moved the selection from Map to Game, and a second Start press returned to the room. The Game tab displayed Retry Checkpoint and Restart Mission. REA confirmed the menu selection change from the two highlight rows.

The resumed scene displayed the cellmate interaction tutorial. The ceiling-light position stayed within one pixel during the idle comparison, moved **172 pixels left** after a right-stick hold, then moved **202 pixels right** after the opposite hold. REA measured the positions in captures from the same room and verified that the camera responded in both directions. The run reached the in-mission tutorial, with further mission progress and open-world movement still unverified.

| Phase | Title seconds | Completed flips | FPS | P95 spacing | Radeon graphics activity |
|---|---:|---:|---:|---:|---:|
| Prologue pause menu | 2140–2180 | 900 | 22.50 | 50.42 ms | 50.83% |
| Bunkroom after resuming | 2240–2300 | 57 | 0.95 | 1,149.94 ms | 40.62% |
| Verified camera control | 2340–2374 | 33 | 0.97 | 1,133.70 ms | 39.86% |

The camera-control window spent **6.98 seconds** in shader-data readback waits. In a nearby **24.1-second** Tracy capture, REA identified **4.64 seconds** of summed self time in `DrawAuto`, **4.37 seconds** in `BufferCache::DownloadWindowBatch`, and **4.07 seconds** in the buffer readback caller. Elapsed zone times can overlap across threads. The title ended at the scheduled **42-minute** limit, with a healthy read-only mount at its last periodic check and no new kernel GPU reset. I retained the grown shader cache and save state privately for the readback comparison.

## November 29 matched Prologue readback comparison

I reused the same `b3902e32` binary with the finished run’s shader cache and copied save state. Kyty loaded **7,311 modules** and **7,036 pipeline records**. The repeat showed the Prologue courtyard at **9 min 45 s** after launch. The corresponding shot in the earlier run appeared at **32 min 52 s**, about **23 minutes later**. The cache and copied save state both changed, and the new controller log records two Continue requests 0.64 seconds apart. The comparison measures time to the scene for each launch.

The first on/off/on comparison crossed different opening shots. Turning `rb_tick_wait` off removed the proactive flushes and raised shader-data wait time per draw or dispatch from **17.27** to **23.02 µs**. The restored interval measured **16.99 µs**. REA found large image differences between the windows, so I repeated the comparison at the Prologue window with a fixed camera and the copy queue disabled.

| Title seconds | Tick wait / mirror | FPS | P95 spacing | Radeon graphics activity | Proactive flushes | Shader-data wait per flip |
|---|---|---:|---:|---:|---:|---:|
| 742–764 | On / off | 1.09 | 1,017 ms | 57.69% | 1,853 | 254 ms |
| 772–794 | Off / off | 0.86 | 1,183 ms | 47.35% | 0 | 407 ms |
| 862–884 | On / off | 1.05 | 1,017 ms | 56.78% | 1,838 | 282 ms |
| 916–938 | On / off | 1.05 | 1,017 ms | 56.32% | 1,833 | 278 ms |
| 946–968 | On / on | 1.09 | 1,017 ms | 56.86% | 1,955 | 228 ms |
| 976–998 | On / off | 1.00 | 1,050 ms | 55.43% | 1,888 | 314 ms |

The first three windows had zero new pipelines and **9,126–9,393 draws and dispatches per completed flip**. The collector stopped partway through the off phase. I recovered the complete off window from the existing frame and performance logs and restored the setting in the same emulator process. The measured off window had longer shader-data waits and less graphics activity than either on window.

The mirror handled **73,298 reads** in its enabled window. Readback submissions fell to **2,458**, compared with **3,756** and **3,681** in the adjacent mirror-off windows. The throughput difference was one or two completed flips over 22 seconds. Radeon graphics-engine activity still amounted to roughly **498–515 ms per completed flip**, calculated from the process engine counter over each sample. I restored the baseline configuration before trying to move away from the window.

The run later stopped after an AMDGPU graphics-ring timeout at **02:19:14 UTC**, **3.24 seconds** after its last completed flip. The ring recovered and Niri kept its PID. The read-only package last passed its health check about nine seconds before the timeout. REA found the same last completed draw, the same two in-flight draws in order, and a lifetime warning for the same guest buffer in two earlier Prologue stops. One of those runs used deferred buffer destruction. The shared diagnostics identify a repeatable failure point, with the cause still unverified. The test scope ended and I released its disconnected FUSE mount. [Earlier Prologue fault analysis](2026-11-28-frozzy-command-chunk-snapshot.md#repeated-graphics-timeout-and-exec-mask-candidate)

### Offline shader check after the repeat timeout

The kernel logged four PCIe error messages during the AMDGPU state dump. REA correlated both recorded request headers with the GPU’s register BAR and found no PCIe error before the dump began in the captured window.

I applied ew-sudo’s two EXEC-mask commits to `b3902e32`, preserving their authorship on local branch `test/flo-107-prologue-exec-normalization` at `acbf1b0c`. I built both shader checkers and the patched emulator in Toolbox with Kache. The baseline and patched checkers each emitted all four archived variants corresponding to the recorded draws. All eight modules passed Vulkan 1.3 SPIR-V validation. The vertex output matched byte for byte, and the three fragment outputs changed as expected for the shader patch. [Kyty shader PR](https://github.com/KytyPS5/KytyPS5/pull/1918)

REA captured four passing host test suites and two synthetic Lavapipe replay passes, each with four flips and zero pacing timeouts. The offline replay used CPU rendering.

### Shader candidate startup on the RX 6800

I launched `acbf1b0c` with Fedora Linux 45, RADV 26.2.6, 1080p output, GPU breadcrumbs, and deferred buffer destruction (`KYTY_BDA_GUARD=2`). The comparison build `b3902e32` used the same package and autosave bytes. The compiler and buffer-destruction setting both changed for this run.

Under the new compiler, Kyty retranslated **7,326** modules in **295.6 s**. It retained **3,421** unchanged modules and regenerated **3,905** modules with different SPIR-V. Precompilation took **341.9 s** and created **7,051** pipelines, with zero translation or pipeline failures. The title then loaded the rebuilt cache in **1.76 s**.

Continue returned to the **Couldn't Load** screen. In title seconds **90–150**, that screen produced **1,800 completed flips** at **30.00 FPS**, **33.56 ms** p95 spacing, and **1.79%** Radeon graphics activity. The Load Game menu listed the copied **Prologue (1%)** autosave. Selecting the slot and confirming the load entered the illustrated loading screen.

The transition into 3D ended with `VK_ERROR_DEVICE_LOST` at title time **595.19 s**, about **199 s** after confirming the autosave. REA measured **4.59 s** between the last completed flip and the AMDGPU graphics-ring timeout. The final two-second performance report counted **554 draws**, **7,700 dispatches**, and **zero completed flips**. REA found seven in-flight draws with a different signature from the two in-flight draws in the earlier Prologue stop.

The kernel reported a successful graphics-ring reset and Niri kept its PID. The read-only package last passed its health check **6.01 s** before the timeout. The watchdog ended the test, and I detached the disconnected mount. This run ended before the matched Prologue scene, leaving that scene's stability with the compiler candidate unverified.

### CPU-only validation of both complete shader stores

I used REA to capture an offline check of the `b3902e32` baseline store and the `acbf1b0c` store after the aborted RX 6800 run. Both archives passed record checksums and used the same Vulkan device profile. SPIRV-Tools 2026.2 validated in memory for Vulkan 1.3 with the archive's maintenance8 texture-offset option. The environment exposed no GPU device nodes.

| Stage | Matched modules | Byte-identical | Changed and valid | Candidate-only and valid |
|---|---:|---:|---:|---:|
| Compute | 4,509 | 2,080 | 2,429 | 0 |
| Fragment | 1,949 | 572 | 1,377 | 7 |
| Mesh | 654 | 570 | 84 | 0 |
| Vertex | 214 | 199 | 15 | 6 |

All **7,326 baseline** and **7,339 candidate** module records passed, including the 13 modules written after the candidate launched. The check ran **6,500 distinct SPIR-V validations** in **151.61 s**, reusing results for byte-identical modules. Shader behavior and Radeon execution during the 3D transition remain open.

### Synthetic Vulkan marker timing

I measured the diagnostic marker pattern used by Kyty `acbf1b0c` on the Radeon RX 6800 with Fedora Linux 45, Linux 7.3.3, and RADV 26.2.6. The fixture recorded 1,024 empty indirect compute dispatches per batch on a graphics-capable queue. It alternated between zero marker writes and a top-of-pipe and bottom-of-pipe marker per dispatch. REA captured four measured batches per setting after two warm-up batches. Shader-cache preparation ran concurrently on the CPU before the title started. [Vulkan marker reference](https://docs.vulkan.org/refpages/latest/refpages/source/vkCmdWriteBufferMarkerAMD.html)

| Marker writes per batch | Median GPU timestamp interval | Median CPU recording time |
|---|---:|---:|
| 0 | 28.00 µs | 47.16 µs |
| 2,048 | 173.36 µs | 105.27 µs |

The GPU interval increased by **145.36 µs per synthetic batch**. The fixture used an empty shader and a single queue. The cost on a gameplay frame depends on its draws, dispatches, and synchronization.

## November 29 matched RADV 26.2.7 Prologue run

I ran the same `b3902e32` emulator, copied autosave, and shader-cache seed used for the RADV 26.2.6 readback comparison. The test selected the Fedora Linux 45 Toolbox Mesa 26.2.7 RADV library through a private Vulkan ICD manifest. The host loader, kernel, and dependencies stayed in use. REA verified the driver version, and the loaded library appeared in the emulator's process mappings. The package was mounted read-only.

The emulator loaded **7,311 modules** and **7,036 pipeline records**. RADV rebuilt the driver-native pipelines. During the first 35-second 3D sample, title seconds **520–555**, the emulator used **14.07 CPU core equivalents** and completed **11 flips (0.31 FPS)** at **4.09%** graphics activity. A later **48-second cinematic** sample completed **159 flips (3.31 FPS)** at **40.44%** graphics activity with two newly created pipelines.

REA matched the bunkroom window view to the earlier sample and recorded these 22-second windows before applying movement input. Each created zero new pipelines.

| RADV | Title seconds | Flips | FPS | P95 spacing | Radeon graphics activity | Shader-data wait per flip |
|---|---:|---:|---:|---:|---:|---:|
| 26.2.6 | 742–764 | 24 | 1.09 | 1,016.95 ms | 57.69% | 254 ms |
| 26.2.7 | 888–910 | 24 | 1.09 | 982.81 ms | 56.50% | 259 ms |

The samples recorded **219,035** and **217,774** draws and dispatches, respectively. Both completed the same number of frames. After the timing window, a left camera hold shifted the window framing and the game displayed the movement and camera tutorial.

Player movement later turned the character away from the window and brought the cellmate and door into view. The test stopped before the cellmate interaction. At title time **1,269.31 s**, AMDGPU logged a graphics-ring timeout **2.93 s** after the last completed flip. REA matched the last completed draw and the two in-flight draws to the earlier RADV 26.2.6 stop. Both logs also reported a buffer-lifetime warning before device loss. The shared failure point leaves the underlying cause unverified.

AMDGPU reported a successful ring reset and Niri kept its PID. The watchdog stopped the test scope and the read-only package view was detached. The last package health check succeeded **7.12 s** before the timeout.

### Renderer lifetime tests on software Vulkan

REA confirmed the two RADV logs reported the same guest buffer range at the shared stop. Each warning's possible last reader was three breadcrumbs beyond the last completed draw. The two runs used different host buffer addresses. The warning tracks a possible outstanding reference and leaves the actual GPU access unverified.

I made the renderer utility test modes opt out of the shared harness's fragment barycentrics requirement. On Flo branch `test/flo-lavapipe-resource-tests` at `0a7964fd`, the scheduler, stream ring, dirty buffer collection, and detached readback modes all passed on Lavapipe 26.2.7 with zero Khronos validation errors. The three modes present on current Kyty main also passed with the same setup. REA confirmed the validation layer loaded for all three upstream tests. [Kyty PR](https://github.com/KytyPS5/KytyPS5/pull/2616)
