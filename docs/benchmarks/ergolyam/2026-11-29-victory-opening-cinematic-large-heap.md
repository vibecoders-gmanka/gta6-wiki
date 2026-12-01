# November 29, 2026 · Opening cinematic with the larger resource heap

**Run by** [@ergolyam](https://github.com/ergolyam)

The same `7d18981` title executable ran with the experimental
`71cae091b06571e` VKD3D-Proton build and
`VKD3D_TEST_LARGE_RESOURCE_HEAP=1`. It started from another copy of
the input probe's starting cache, including its 509,048-byte pipeline
library and 1,622 early keys. It used the same command, Series S
profile, scripted keys, capture offsets, Weston output and 420-second
cap as the input probe. The test driver also included local compiler
diagnostics. The FidelityFX maximum render size was 1280×720 and
captures were 1920×1080. The actual per-dispatch internal size was
unmeasured, and the Series S RT path remained incomplete.
[Earlier input probe](2026-11-29-victory-opening-cinematic-input-and-descriptors.md)

The original input run logged 240 per-cause lines reporting exhausted
dynamic views or tables. The larger heap run logged zero such lines
through the entire 420 seconds. Both runs still reported two compute
shader translation refusals when a shader read a lane mask as data.
The experimental run reached later shots of the opening cinematic,
including the scene around the car and the dawn transition in frame
3,733. Camera and character control were unverified. The run ended
at the cap with status 124. No device removal or container OOM kill
was recorded.

Across 26 interval reports with at least 1,000 draws per frame, mean
frame times per interval ranged from 1,333.7 to 9,333.9 ms. The
1,333.7 ms interval included 825.9 ms of CPU preparation, 275.6 ms on
the GPU and 225.8 ms of copy-back, with one pipeline-related drop and
zero indirect drops per frame. The final cache checkpoint recorded 180
pipelines made, 1,711 loaded and zero shader translations. The differing
scenes, draw counts and launch durations limit this comparison to the
observed descriptor failures and rendering milestones. Gameplay FPS
and frame-time percentiles remain unmeasured.

Across 411 samples, mean system CPU busy was 23.9%, peak GPU busy was
99%, minimum available RAM was 11.66 GiB and peak VRAM was 6.85 GiB.
CPU package and GPU junction reached 56 °C and 48 °C. The median CPU
mean clock was 2.83 GHz, and the peak GPU clock was 2.60 GHz.
[Large heap launch telemetry](../../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-large-heap-cinematic.csv)
