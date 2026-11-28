# November 28, 2026 · Flo with half-scale TAA2U

**Run by** [@gmankab](https://github.com/gmankab)

I reused stock Flo `d4215b16`, standard RADV, and the RX 6800. This launch seeded its cache from the [completed stock run](2026-11-28-flo-stock-ray-tracing-radv.md). It loaded **4,565 shader modules and 4,249 pipeline records** in about two seconds and continued creating pipelines in the background. The same 1080p output, `--native-rt`, and resource lookahead settings applied.

The emulator verified the patch's original bytes and reported applying the **0.5 TAA2U scale** in memory. The game registered two **1920×1080** output buffers. The texture cache logged **960×540**, **960×544**, and **960×536** allocations. The game files stayed on the read-only package view. [Published source](https://github.com/ZiZc3/VI-Patch/blob/5d3a128cacc9bbd4c5991434a594332a4b8749ee/src/PPSA38500.xml)

| Opening 3D sample | Completed flips | Flips/s | 95th-percentile gap | Graphics engine | Compute engine | Process CPU |
|---|---:|---:|---:|---:|---:|---:|
| Original scale, title seconds 520–550 | 60 | 2.00 | 434 ms | 8.25% | 1.32% | 4.03 cores |
| Half scale, title seconds 485–515 | 57 | 1.90 | 817 ms | 14.65% | 2.23% | 4.63 cores |

The half-scale sample contained three full seconds without a flip. A runtime report during the opening 3D sequence counted **231 hardware-traced dispatches and 189 guest BVH dispatches**. REA measured about **10.67 s** summed self time in buffer readback callers, **8.36 s** in indirect dispatch, and **5.08 s** in scheduler flushes in the 24-second trace around first ray-query execution. Some measured events include waits or overlap across threads.

The scene work and available cache differed between runs, so these windows do not isolate the effect of resolution. The half-scale run remained far below 30 FPS during early 3D.

I held each right-stick direction and then held movement forward and back. The first three captures retained the cinematic camera behind the car. The later captures changed with scene cuts, and a Start press did not show a pause menu in the captured window. The run continued, with player control still unverified.

REA measured these later windows from guest output completions and the process's AMDGPU counters. A low-priority Toolbox build overlapped the first two windows.

| Title window | Completed flips | Flips/s | 95th-percentile gap | Graphics engine | Compute engine | Process CPU |
|---|---:|---:|---:|---:|---:|---:|
| Beginning of credits, seconds 780–840 | 172 | 2.87 | 500 ms | 14.58% | 3.00% | 4.47 cores |
| Later credits, seconds 1075–1135 | 107 | 1.78 | 800 ms | 63.08% | 1.97% | 3.03 cores |
| Transition after the credits, seconds 1660–1720 | 71 | 1.18 | 1,000 ms | 21.19% | 2.19% | 3.45 cores |

In a 24-second Tracy capture during the credits, REA measured **11.21 s** of summed self time in indirect dispatch and **5.22 s** in buffer-readback callers. Some events include waits and overlap across threads. The later credits window reached 63% graphics-engine activity at 1.78 flips per second. The transition window included an 18.38-second gap between flips.

I repeated the stick and movement tests during the later credits and again after the scene advanced into a new interior. The second probe captured the same camera during the first stick direction, then cuts to a different scene and a white transition. Neither probe established player control. At the last check the run was still presenting frames, and the selected save file had recorded only startup reads.

The run later showed the **Prologue** title card and a view behind the character. In the following minute at title seconds 2080–2140, REA counted **62 flips**, averaging **1.03 FPS** with a **1,400 ms** p95 gap. The process used **43.48%** of the graphics engine, **2.72%** of the compute engine and **3.22 CPU core equivalents**. A third controller probe held opposite stick directions and forward and backward movement. The captures retained the same over-the-shoulder framing and did not establish player control.

The run ended at **37 minutes 31 seconds** with `VK_ERROR_DEVICE_LOST`. The kernel logged an AMDGPU graphics-ring timeout about **7.2 seconds** after the last completed flip, then reported a successful ring reset. The read-only package probe still passed after the final flip, and Niri kept running. In the 35-second sample immediately before the failure, REA counted **31 flips** at **0.89 FPS** and **46.97%** graphics-engine activity. I held the planned occlusion-query run after this failure.

REA checked the journal against the RX 6800's PCI resources. Both logged PCIe memory-read addresses fell inside BAR 5 during the GPU state dump. AMDGPU's Linux 7.3 timeout handler collects the dump after a job times out and before it logs the ring timeout message. The journal window had no earlier PCIe bus error, and the original cause of the stall remains unresolved. [Linux 7.3 AMDGPU timeout handler](https://github.com/torvalds/linux/blob/v7.3/drivers/gpu/drm/amd/amdgpu/amdgpu_job.c)
