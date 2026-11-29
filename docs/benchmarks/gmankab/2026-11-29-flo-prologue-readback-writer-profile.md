# November 29, 2026 · Flo Kyty Prologue readback writer profile

**Run by** [@gmankab](https://github.com/gmankab)

**Setup** Flo-based Kyty `bd9a44ce` from local branch `test/flo-prologue-writer-attribution`, Fedora Linux 45, Xeon E5-2670 v3, Radeon RX 6800, and RADV 26.2.7. I reused the copied autosave and shader cache from the earlier `b3902e32` run. Both launches used the same video, copy queue and readback settings. This launch enabled `KYTY_PRODUCER_CENSUS=1` with the writer-order fix. The launch used the read-only package mount and a private Weston session. Its only controller input was Continue. [Readback attribution fixture](2026-11-29-kyty-radv-pipeline-compiler-statistics.md#cpu-validation-of-readback-attribution) · [Flo producer census](https://git.disroot.org/flo/kyty/commit/11bf57507105a578784cfa81fdcadaf150a600bd)

## Frame pacing and graphics activity

| Stage | Title seconds | Flips | FPS | P95 spacing | Radeon graphics activity | Emulator CPU core equivalents |
|---|---:|---:|---:|---:|---:|---:|
| Illustrated loading and pipeline preparation | 294–324 | 823 | 27.43 | 34.75 ms | 2.55% | 16.30 |
| Early 3D rendering | 443–505 | 4 | 0.06 | 8,350.52 ms | 1.74% | 13.28 |
| Cinematic | 570–650 | 193 | 2.41 | 766.45 ms | 28.33% | 10.32 |
| Earlier RADV 26.2.7 Prologue window | 888–910 | 24 | 1.09 | 982.81 ms | 56.50% | 3.18 |
| Prologue window with census | 844–870 | 27 | 1.04 | 1,066.97 ms | 54.85% | 3.10 |

REA measured completed guest flips and per-process AMDGPU engine counters. Three candidate screenshots from the Prologue window matched the earlier view with a mean absolute RGB difference of **6.67–9.94** on the 0–255 scale after cropping and resizing. Both Prologue windows created zero new pipelines. The shader-data readback counters averaged **258.78 ms** per summary flip on the earlier run and **289.51 ms** with the census enabled. These windows were captured on separate launches, with the census running in one of them. [Earlier matched Prologue run](2026-11-28-kyty-3d-street-capture-and-shader-cache-verification.md#november-29-matched-radv-2627-prologue-run)

## Tracked writers

During title seconds **443.20–464.20**, synchronous downloads took **11.515 s**. One compute writer accounted for **5.349 s**. Its three compiled variants in the RADV profile each had **1,327 instructions**.

During the Prologue window, title seconds **843.32–863.32**, the census counted **3,508 downloads** and **7.090 s** of synchronous download time. Reported rows account for at least **6.796 s**. The largest individual entries were a copy operation at **1.638 s** and a compute writer at **1.574 s**. The compute writer’s three recorded variants each had **17,918 instructions**. Shader-data requests accounted for **5.887 s** among the rows with exact deltas.

Census timing covers the reader's synchronous download. Attribution uses the tracked writer of the first copied page. The counts therefore estimate where readback costs collect. GPU execution time for an individual shader requires GPU timestamps. This sample covers the stationary Prologue room. [RADV compiler counts](2026-11-29-kyty-radv-pipeline-compiler-statistics.md)

The launch stopped at the scheduled 960-second limit. The read-only view detached, and the kernel journal contained zero AMDGPU timeout, reset, or fault messages during the run.
