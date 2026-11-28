# November 28, 2026 · Frozzy AnyVI command-chunk snapshots

**Run by** [@gmankab](https://github.com/gmankab)

I built Frozzy `40db628a` with the same seven Intel loader and Vulkan guest-memory compatibility commits used in the older AnyVI comparison. The local tip was `ec08e476`. I built it with Clang, Ninja and Kache in Fedora Linux 45 Toolbox. REA captured passing tests for async planning, batched and direct readback waits, buffer probing, and fault statistics. A separate host test using the branch's headers checked the exact title and version gate, the disable switch, and the pool bounds. [Frozzy revision](https://git.disroot.org/Frozzy/kyty/commit/40db628a840ffc38f4f1b895252d68755b3c0d83) · [Earlier AnyVI run](2026-11-28-frozzy-anyvi-outdoor-cinematic.md)

I ran the PS5 build with stock RADV on the RX 6800, 1080p output, the default software ray-query path, and the read-only package mount. I enabled the snapshot counters, AMD GPU breadcrumbs and address diagnostics. The runtime detected **216 command chunks of 128 KiB** and initialized GPU breadcrumbs. In the early startup samples it copied every reported eligible input from that pool. The per-chunk tracker reported **zero waits**. The run was still in startup during those samples.

The archive contained **3,203 shader variants to retranslate**. REA captured **93 compute pipeline creations** over 24 seconds with **229.83 seconds** of summed caller self time. Those calls overlapped across workers. The longest lasted **16.13 seconds**. The initial compile burst logged **6,093 completions after 432.4 seconds**.

| Title seconds | Screen content | Completed flips | FPS | 95th-percentile gap | Graphics engine | Process CPU |
|---|---|---:|---:|---:|---:|---:|
| 15–65 | Startup and shader compilation | 1,287 | 25.74 | 36.82 ms | 1.18% | 20.76 cores |
| 440–500 | Black startup screen with overlay | 1,800 | 30.00 | 33.47 ms | 1.30% | 1.21 cores |
| 550–610 | Same screen, Vulkan recorder switched off | 1,800 | 30.00 | 33.47 ms | 1.41% | 1.20 cores |

The recorder switch changed the submission path and the display remained black. A single Cross press then advanced into the startup logos and illustrated loading screen. The controller check confirms that the title responded at startup.

The first run reached a rendered nighttime scene. REA counted **197 flips in 60 seconds** at title seconds 1080–1140, or **3.28 FPS**, with a **366.78 ms** p95 interval. The title averaged **21.78%** graphics-engine activity, **2.67%** compute-engine activity and **4.13 CPU cores**. In a nearby 24-second trace, REA measured **9.40 seconds** of summed self time in 8,536 buffer-readback calls, **3.20 seconds** in indirect-dispatch handling and **2.87 seconds** in download-window batches. Instrumented zones can overlap across threads.

The final counter samples reported roughly **33,000–37,000** streamed bindings per 10 seconds and **1–2 ms** of summed command-chunk fence waits per report. These runs use the default guest-buffer policy, with zero-copy imports disabled. The zero-copy wait counters therefore cannot quantify the snapshot's effect on the wait reduced in Flo's comparison. [Flo's matched comparison](https://git.disroot.org/flo/kyty/pulls/98)

The 19-minute 20-second cap ended the first run while it was still presenting. The package health check passed within three seconds of the end. The kernel logged no graphics-ring timeout or reset in the run window. The nighttime captures do not establish player control.

**Warm repeat.** I copied the completed run's shader cache and save into a new test directory and used the same binary with the Vulkan recorder off from launch. The runtime found all **3,210** recipe variants in its store and reported zero to retranslate. Background pipeline creation finished in **2.02 seconds**, and the module decode burst finished in **7.4 seconds**, down from the first run's 432.4-second initial compile burst. Another Cross press was sent once the cached startup screen stabilized.

The repeat reached the first sustained 3D reports at about title second 485. REA counted **57 flips in 30 seconds** at seconds 480–510, or **1.90 FPS** with **816.40 ms** p95 spacing. The process used **24.81%** of the graphics engine, **2.11%** of the compute engine and **3.74 CPU cores**. A low-priority host fixture build overlapped part of the window. A nearby 24-second trace contained **9,082 buffer-readback calls** with **6.08 seconds** of summed self time, **4.68 seconds** in indirect-dispatch handling and **3.70 seconds** in buffer rebinding. Camera and movement input landed during cinematic cuts and did not establish player control.

**Resource-lookahead regression.** In the first run's nighttime sample at seconds 1080–1140, the lookahead counters recorded **281,608 drops out of 281,626 jobs**, with **five hits** across more than 300,000 lookups. A host fixture reproduced one way this can happen. When the table filled with results for the previous program, misses for a new program left the worker waiting for a result to be consumed and subsequent work stopped. The local fix in `test/anyvi-lookahead-pressure` lets a miss at capacity give the worker room for new work. REA captured the original fixture failure and three successful runs after the change. The patched runtime's effect on frame rate remains unmeasured. [Original lookahead implementation](https://git.disroot.org/flo/kyty/commit/98255f84ea1c0c1b3241019005c4fda2b17e6497)

The same loss of lookahead progress appeared in the live warm run. In the three reporting windows ending at seconds 680–690, REA counted **74,834 jobs**, all dropped, with zero hits. I switched lookahead off once and re-enabled it eight seconds later. In the first completed window after re-enabling it, the worker resolved **19,088 jobs** and the command thread used **8,827** results. That test confirms recovery after clearing the worker's state. The scene changed during the switch, so frame-rate effect remains unmeasured.

The repeat reached the opening credits. A 45-second sample at title seconds 820–865 averaged **2.93 FPS**, **21.36%** graphics-engine activity and **2.79%** compute-engine activity. A low-priority build overlapped this sample. The emulator later exited about **30.6 seconds** after its last completed flip with the same guest watchdog signature seen in the stock ray-tracing run. The terminal REA trace recorded almost no scheduler wait time. The package was still readable four seconds before exit, and the kernel logged no graphics reset in this repeat. [Stock ray-tracing run](2026-11-28-flo-stock-ray-tracing-radv.md)

## Lookahead capacity fix in 3D

I ran `97d69ed1` with the same save and cache seed as the warm repeat. The changed renderer has its own shader-store key. Before the timed title run, validation retained **3,204 of 3,217** stored modules and precompilation created **2,871** pipelines with zero shader translation failures. Runtime startup found all **3,210** recipes and had zero to retranslate. I used the same RX 6800, RADV, software ray-query path and 1080p output, with the Vulkan recorder off. A low-priority build overlapped the first 3D samples.

The patched run reached the first sustained 3D reports around title second 440. I aligned the comparison by this phase because the Cross press and startup sequence occurred earlier. The captures show similar opening scenes with differences in camera position and rendering workload.

| Build and scene | Title seconds | Completed flips | FPS | 95th-percentile gap | Graphics engine | Compute engine |
|---|---:|---:|---:|---:|---:|---:|
| Warm repeat, opening 3D | 485–515 | 61 | 2.03 | 600.33 ms | 24.44% | 2.19% |
| Lookahead fix, opening 3D | 445–475 | 44 | 1.47 | 950.22 ms | 24.99% | 2.14% |
| Warm repeat, later opening scene | 675–690 | 15 | 1.00 | 1,233.39 ms | 57.92% | 2.97% |
| Lookahead fix, later opening scene | 635–650 | 17 | 1.13 | 1,049.81 ms | 51.06% | 3.33% |

The warm repeat resolved none of the **74,834** jobs in the later 15-second sample. The patched worker resolved **34,468** jobs and supplied **238** hits to the command thread in its corresponding sample. Each of the following twelve five-second reports at title seconds 690–750 also had successful resolutions and hits. The combined drop counter includes evicted results as well as dropped jobs. This verifies that the worker kept making progress under pressure. The different scene workloads and measured frame rates leave an FPS benefit unverified.

In a nearby 24-second patched opening trace, REA counted **9,730** `CommandScheduler::Wait` calls with **2.22 seconds** of summed self time, and **4,569** submissions with **1.06 seconds** of summed self time. The controller probe delivered look and movement input during the opening sequence, and the captures show camera cuts. Player-controlled movement remains unverified.

Late in the opening credits, the patched run hit another wave of pipeline compilation. Title seconds 825–865 had **25 flips**, **8.82%** graphics-engine activity and **5.19 CPU cores**. The longest completed flip interval was **18.30 seconds**. The renderer reported 89 shaders compiled over 30.1 seconds and 30.3 seconds of guest clock holds while waiting for compiles. REA measured **64.32 seconds** of summed caller self time across 17 Vulkan compute pipeline creations in the nearby 24-second trace. Those calls overlapped across workers. Rendering resumed after the burst, and the read-only package health checks continued to pass. The subsequent nighttime exterior at title seconds 950–980 averaged **2.83 FPS**, **18.62%** graphics-engine activity and **2.79%** compute-engine activity. The scene looked like a third-person camera, but the next input probe showed the opening credits continuing across camera cuts. The run continued presenting past the warm repeat’s exit time.

I built the same lookahead change and the compatibility commits on Flo's `c73c0ea7` base to prepare a separate shader-resource readback comparison. REA captured successful exits from the resource-materialization, resource-tracking, readback-batch and readback-wait host tests. The GPU forwarding, early submission and branch-union paths still need measurement on this RX 6800. [Flo's merged readback changes](https://git.disroot.org/flo/kyty/pulls/99)

Flo subsequently opened a lookahead experiment that also makes room at capacity. It adds multiple helpers and image-heap lookahead. The author reports higher hit rates on an RX 7800 XT alongside an increase in command-thread time. I kept the narrower local patch for the comparison and prepared the next build on `eac32bd9`, which fixes stale reads from cached command chunks on RADV. [Flo’s lookahead experiment](https://git.disroot.org/flo/kyty/pulls/102) · [RADV command-chunk fix](https://git.disroot.org/flo/kyty/commit/eac32bd9a596169c2b9e69eb3e2a9c55a5e79bf6)

### Lookahead switch during the credits

I switched `lookahead` on, off and on within the same run. REA used the inner 25 seconds of each 35-second phase to avoid sampling the transitions. The switch disabled all lookahead jobs and then restored the default. The scene continued to change and the phases created different numbers of new pipelines, so these samples measure the worker’s activity and observed frame rate during the switch. They leave its effect on FPS unverified.

| Lookahead | Title seconds | FPS | Graphics engine | Process CPU | New pipelines | Summed lookahead resolve time |
|---|---:|---:|---:|---:|---:|---:|
| On | 1540–1565 | 2.56 | 22.53% | 4.73 cores | 10 | 12.08 s |
| Off | 1575–1600 | 2.20 | 20.90% | 3.75 cores | 17 | 0 s |
| On | 1610–1635 | 2.64 | 18.22% | 4.48 cores | 0 | 11.25 s |

## Imported save and Prologue

The AnyVI run opened and read the imported Prologue autosave at title second **1,940.5**. The read-only package continued to pass health checks. The game later displayed the **Prologue** title card. I confirmed that a Start press opened the pause menu and a second press returned to the rendered scene. The opening and Prologue stick probes showed camera cuts and did not establish player-controlled movement.

| Scene | Title seconds | Completed flips | FPS | Graphics engine | Compute engine |
|---|---:|---:|---:|---:|---:|
| Interior around the save read | 1920–1950 | 18 | 0.60 | 46.05% | 1.20% |
| Rendered transition after the save read | 2010–2055 | 67 | 1.49 | 39.92% | 2.61% |
| Prologue title card and opening sequence | 2140–2170 | 31 | 1.03 | 33.09% | 2.24% |
| Prologue pause menu | 2290–2350 | 570 | 9.50 | 16.49% | 0.19% |
| Prologue after resume | 2380–2400 | 11 | 0.55 | 39.24% | 1.36% |

In a 24-second trace after the save read, REA counted **9,909** visits to the buffer readback caller with **8.38 seconds** of summed self time. It measured **8,601** download batches with **4.82 seconds** of summed self time and **12,014** scheduler waits with **2.16 seconds** of summed self time. The run’s separate per-origin counters attributed most readback wait time in that stretch to shader reads. Threaded work and nested timings can overlap.

In the 45-second post-save sample with zero new pipelines, REA attributed about **262 ms of graphics-engine activity per completed flip** to the emulator. This sample also averaged about **2,234 dispatches** and **237 readback batches** per completed flip. The graphics-engine time uses the sampled counter delta divided by completed flips, so it describes this scene rather than an individual frame. Reaching a 33.3 ms frame budget calls for reducing GPU work per frame as well as shortening readback waits.

After resume, the emulator reported Vulkan device loss. The kernel logged a graphics-ring timeout **8.25 seconds** after the last completed flip and reported that the ring reset succeeded. Niri stayed running, and the package check passed around the exit. The buffer-address guard reported a buffer destruction with outstanding GPU work immediately before the device-loss report. REA located the PCIe errors within the driver’s diagnostic dump. The timing identifies a buffer-lifetime hypothesis and leaves the cause of the timeout unverified.

For the next comparison, I used the newer Flo build’s existing mode that defers destruction until recorded GPU work completes. Its first startup accepted no shader recipes from the copied AnyVI `recipes2` store. I ended that cold startup and switched to a cache generated by an earlier Flo run, whose `recipes` format this build expects, while preserving the same imported save. The next title test starts with the readback optimizations off and the counters enabled.

## Guarded Flo startup and early producer submission

I ran local revision `ad299834` with deferred destruction of addressable buffers, the read-only package view, the same imported save, and the GPU readback statistics enabled. The compatible Flo cache supplied **4,196 shader recipes**. Offline preparation created **3,914 Vulkan pipelines** in 605.4 seconds with zero shader or pipeline failures reported. The title startup found the same recipe variants and had zero to retranslate. Its first 3D scene still encountered new pipelines.

REA counted **two completed flips** at title seconds 445–475 and measured **0.89% graphics-engine activity**. The nearby 24-second trace attributed **22.96 seconds** of summed self time to the indirect-dispatch command handler during that period. The log also reported guest clock holds while waiting for compilation. The scene resumed rendering. At title seconds 545–565 it averaged **3.00 FPS**, **21.78%** graphics-engine activity and **549.88 ms** p95 presentation spacing.

I toggled only the SRT early producer submission setting off, on and off. REA scored complete five-second reports inside each phase. The enabled interval logged **195 early submissions**. The three windows had different command counts and pipeline creation rates. The measured waits and FPS therefore describe each window, with the performance effect still unverified.

| Early producer submission | Title seconds | FPS | Graphics engine | New pipelines | Shader readback wait per call | Flush wait per call |
|---|---:|---:|---:|---:|---:|---:|
| Off | 695–720 | 0.16 | 5.31% | 46 | 0.435 ms | 1.764 ms |
| On | 730–770 | 0.70 | 46.28% | 41 | 1.945 ms | 6.424 ms |
| Off | 780–805 | 0.48 | 36.01% | 16 | 1.821 ms | 6.269 ms |

The script restored the starting settings. The title continued into the credits with the package health checks passing. [Flo's readback changes](https://git.disroot.org/flo/kyty/pulls/99)

A Cross hold during the nighttime credits displayed **Skip**, then the title switched to a loading screen and later drew a daylight exterior. REA recorded **23 flips in 30 seconds** at title seconds 1030–1060, or **0.77 FPS**, with **38.32%** graphics-engine activity. The follow-up movement and camera probe captured scripted cuts and a fixed camera. The imported save file had no recorded opens or reads by the end of that probe.

I then enabled the existing SRT GPU forwarding verification mode for 45 seconds while keeping the other SRT settings off. REA counted **273 GPU word checks and zero mismatches** across four mode reports. In this mode the renderer uses its regular load to obtain the expected value and records a GPU-side copy for comparison. The sample validates the observed words. Frame pacing with forwarding enabled for normal rendering remains unmeasured. The test restored the starting settings.

### Repeated graphics timeout and EXEC-mask candidate

The guarded Flo run reached the Prologue window scene. A 15-second sample at title seconds 1395–1410 recorded **10 flips**, or **0.67 FPS**, at **52.34% graphics-engine activity**. The controller probe left the camera on the same view. The file watcher had only its ready marker for the imported save.

The emulator later exited with Vulkan device loss. The kernel reset the graphics ring successfully and Niri remained running. The read-only package check passed about 12 seconds before the timeout. REA confirmed that both Prologue failures had the same last completed draw and the same pair of in-flight draws, even with deferred destruction enabled on the Flo run. Both also reported a lifetime warning for the same guest buffer. The warning and the breadcrumbs identify where to investigate, and the timeout's cause remains unverified.

I extracted the four recorded shader variants for those draws and checked them offline. All four emitted Vulkan 1.3-valid SPIR-V with the earlier Flo shader checker. Each fragment shader used EXEC save operations and EXEC-dependent branches. REA found one `S_ORN2_SAVEEXEC_B32` in each of the three fragment shaders. That opcode is among the writes covered by an existing Kyty change that masks stored EXEC words to present lanes. I preserved the two original commits on `test/flo-0aab-exec-mask` for validation with the newer compiler. [Kyty EXEC-mask PR](https://github.com/KytyPS5/KytyPS5/pull/1918)

Flo's newer source also keeps indirect mesh records on the GPU by default on AMD. Its author reports eliminating the mesh argument copy-back waits in a matched world sample. I rebased the local compatibility changes onto that revision and started a separate build. The repeated timeout's breadcrumbs identify vertex and fragment shaders in the recorded draws. [Flo's indirect mesh change](https://git.disroot.org/flo/kyty/commit/0aab9749ba3d3ff987a16adfe559f867607ceb41)

The updated compiler at local revision `15273fc2` emitted Vulkan 1.3-valid SPIR-V for all four recorded variants. The three fragment modules gained the expected lane-mask operations, and the vertex module remained byte-identical. REA also captured passing resource-materialization and readback-batch host tests. In a separate offline mesh check, the seven archived variants emitted in their recorded configuration. Forcing the test tool's new indirect lowering on those variants hit a resource-tracking check. I started the guarded EXEC-mask title comparison with GPU indirect mesh preparation disabled and the same save seed. This tests the shader change before adding the mesh path to the live comparison.

### Guarded EXEC-mask run stopped at the first 3D transition

Offline preparation retained 2,625 modules and retranslated 3,051. The pipeline precompile completed in 728.4 seconds. It reported 2,389 graphics and 3,001 compute pipelines and zero translation or pipeline failures. The title then started at 18:52 UTC on November 28 and accepted the image-matched Continue input.

REA recorded **900 completed flips in 30 seconds** during the loading art at title seconds 330–360, with 33.57 ms p95 spacing and 2.05% graphics-engine activity. At the first 3D transition, title seconds 420–426 contained **58 flips** and **four full seconds with zero flips**. During that window the process used 42.32% of the graphics engine, 0.32% of the compute engine and 3.42 CPU cores. The sample spans loading and the onset of the stall. It cannot establish a 3D frame rate.

The kernel logged a graphics-ring timeout 4.59 seconds after the last completed flip. The reset succeeded and Niri kept running. The read-only package was still readable just before the timeout. The last completed and in-flight draws had eight distinct shader pairs, with zero matches to the earlier Prologue draw pairs. This run ended before it could retest the Prologue stop.

REA found 32 recorded variants for the first-transition shaders. Both compilers emitted Vulkan 1.3-valid SPIR-V for all 32. The patch changed all 30 fragment outputs, and both vertex outputs stayed byte-identical. Shader validation leaves the cause of the earlier stop unresolved. The runtime still had buffer retirement warnings with deferred destruction enabled.

The two archived Flo recipe stores also contain 617 and 576 mesh variants respectively. All were recorded with the CPU-prepared layout. This explains why the forced-offset check could not cover the device-address version used by the new AMD compute prepass. The host test successfully checked the task shader's declared workgroup size. Coverage of GPU-prepared records requires a separate fixture.

The focused synthetic fixture at local revision `03a82ec4` passed on the RX 6800 with AMD's compute prepass enabled and with its CPU fallback selected. The prepass case left the CPU argument backing zeroed and drew from GPU-side records. REA captured the device-address mesh specialization and passing checks for visible pixels, indexed bounds, instance and vertex offsets, and primitive IDs. The CPU control supplied the same records to the direct draw fallback. This verifies the synthetic paths before a title comparison.
