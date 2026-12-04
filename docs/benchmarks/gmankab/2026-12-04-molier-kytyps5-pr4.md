# Molier KytyPS5 PR #4 on the RX 6800

**Run by** [@gmankab](https://github.com/gmankab) on December 4, 2026, with Fedora Linux 45, Toolbox RADV 26.2.7, a Radeon RX 6800 and a Xeon E5-2670 v3.

I built the exact PR head `ac1fb2b6c7c9` in Toolbox. Its author reported walking and camera control at about **0.5–1 FPS** on an RX 7900 XTX. The RX 6800 test used a copied save, a cold Molier cache, a private 1280×720 Wayland session and a read-only package view. It used the author's shader warm-up, asynchronous compute wait, stalled-pipeline deferral, automatic Cross, runtime table mark and catch-up settings. I also enabled the emulator's AMD instruction handling for the Intel host. [PR #4 and author settings](https://github.com/Molier/KytyPS5/pull/4) · [RX 7900 XTX report](https://git.disroot.org/flo/kyty/issues/96)

The illustrated loading screen displayed around **30 FPS** before the first 3D work. At frame **5,020**, the game went more than **30 seconds** without a new frame. The last timed report listed **459** pending shader jobs. The run exited at **241 seconds** with a guest write to address zero at the same instruction as the November 28 attempt. Kyty issue #2604 identifies this instruction as one of the title's watchdog exits. The local capture establishes a render stall before that exit. Player movement, camera control and open-world FPS remain unverified. [Earlier RX 6800 run](2026-11-28-molier-kyty-3d-startup.md) · [Kyty watchdog report](https://github.com/KytyPS5/KytyPS5/issues/2604)

The compositor window title continued counting some presentations during the black screen because the emulator could present its performance overlay. I used the screenshots and the emulator's no-frame reports to determine whether the game itself produced frames. Both host monitors stayed clear, the Btrfs counters matched before and after, and the read-only package view detached. [Molier presentation counter](https://github.com/Molier/KytyPS5/blob/ac1fb2b6c7c9e7bfc0ae58cd9053ac155b60602f/src/graphics/presentation/window/swapchain.cpp#L1092-L1114)

## Warm-cache repeat

I kept the same executable, copied save and launch settings, and seeded the shader, pipeline and driver caches from the cold run. The emulator restored **474 programs**, **506 shader modules** and **456 pipelines** in **2.41 seconds**. At the 3D transition, it reported a **15-second** stall on frame **2,980**, then advanced one game frame. Frame **2,981** stalled for more than **30 seconds**, with **236** shader jobs still pending in the last timed report. The game exited at **190 seconds** via the same guest watchdog instruction. The frame numbers include loading and start at different points in the two runs. Neither capture verified player control.

REA inspected a local executable slice of the watchdog caller. It reads the guest clock around a one-second sleep. Instruction decoding also showed a 30-iteration countdown while the tracked progress timestamp stays unchanged. This matches the stall duration and leaves the source of the renderer's lost progress unresolved. The warm run's GPU and storage monitors stayed clear, Btrfs counters matched, and the read-only mount detached. The run saved a **102.6 MB** shader store, up from **14.6 MB** after the cold run. [Related watchdog report](https://github.com/KytyPS5/KytyPS5/issues/2604)

## Expanded-cache repeat

I reused the executable and the original copied save, and changed only the cache seed to the one saved by the warm trial. The emulator restored **835 programs**, **903 modules** and **672 of 762 pipelines** before starting the guest. The remaining pipelines loaded in the background. The game resumed after a stall of at least **25 seconds** on frame **4,453**, then stalled on frame **4,454** while preparing draw shaders. It exited at **328 seconds** at the same watchdog instruction. The last capture still showed a black game view.

Ten logged graphics pipeline jobs each spent more than **10 seconds** in the worker queue before compilation. Thirteen logged pipeline builds shared the same first-stage shader hash and summed to **23.91 seconds** of worker build time. The cache keys use the graphics pipeline state and all stages, and those timings can overlap. Both host monitors stayed clear, Btrfs counters matched, and the read-only mount detached. Player control and open-world FPS remain unverified. [Graphics pipeline queue and timing code](https://github.com/Molier/KytyPS5/blob/ac1fb2b6c7c9e7bfc0ae58cd9053ac155b60602f/src/graphics/host_gpu/renderer/pipeline/pipelineAsync.cpp#L1037-L1104)

## Eight live shader workers

I repeated the expanded-cache run with the same executable, save and cache seed, adding only `--async-workers 8`. The logs confirmed **20** and **8** live shader workers. Both arms used **24** threads for startup cache restoration and initially loaded the same **903 modules** and **672 pipelines**.

| Whole-run observation | 20 live workers | 8 live workers |
| --- | ---: | ---: |
| Longest graphics pipeline queue wait | 10.44 s | 22.29 s |
| Graphics pipeline jobs with queue waits over 10 s | 10 of 166 | 7 of 138 |
| Longest compute pipeline queue wait | 22.74 s | 28.16 s |
| Compute pipeline jobs with queue waits over 10 s | 18 of 798 | 33 of 707 |
| Pending shader jobs at the final 30 s stall report | 40 | 346 |
| Exit at the guest watchdog | 328 s | 269 s |

These are queue entries across two runs that reached different guest frames. The eight-worker run completed two frame transitions after its first 3D stall, then returned to a black view and hit the same watchdog. The longer worst-case waits and the remaining shader backlog give no evidence that eight workers clear the startup stall. Both host monitors stayed clear, Btrfs counters matched and the read-only mount detached.
