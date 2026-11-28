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
