# November 29, 2026 · Opening street with the prewarmed cache

**Run by** [@ergolyam](https://github.com/ergolyam)

The same `7d18981` diagnostics executable, Wine prefix and VKD3D-Proton
build ran on the RX 6600 with a copy of the offline warm-up caches.
It loaded a 499,832-byte pipeline library and 1,544 early keys.
The five-minute launch without early keys is the reference. Both runs
used `wine ./victory-typed-handle.exe run '<title executable>' --console series-s --execute`,
headless Weston GL at 1920×1080, `VICTORY_WINDOW_MAX=1920x1080`,
`VICTORY_CRASH_BREAKPOINTS=1`, Enter at 36 through 156 seconds in
10-second steps, and world-relative captures at 0, 3, 10 and 30.
FidelityFX initialized a 1280×720 maximum render size and a 1920×1080
upscaler output. The PNGs are 1920×1080. The initial D3D12 swapchain was
3840×2160, and per-dispatch internal sizes were unmeasured. The title
still used VIctory's incomplete Series S ray tracing path.
[Cache preparation](2026-11-29-victory-offline-shader-and-pipeline-warmup.md)

Approximately three minutes after the device initialized, frame 3,866
had 6,814 draws with zero drops and zero pending pipeline builds. That
capture was black. Frame 3,869 showed a dark vehicle close-up, and
frame 3,876 showed an outdoor street with a character, a vehicle and
buildings. The run used no movement or camera input, so the captures
establish visible in-engine rendering. Player control and Series S
visual parity remain unverified. Captures are retained locally.

The last cache checkpoint recorded 48 pipelines made, 1,590 loaded
and zero in-run shader translations. Fifteen reported intervals with
at least 1,000 draws per frame ranged from 2,238.3 to 12,526.8 ms/frame.
Later intervals still dropped work because dynamic descriptor slots
were exhausted, even with zero pending builds. One such interval
reported 3,256.4 ms preparation, 375.8 ms GPU time and 578.5 ms copy-back,
with 136 draw/dispatch drops and 374 indirect drops per frame. Both runs
reached the 300-second cap and returned status 124. The sampled scenes
and work counts differ, so these intervals do not establish a matched
FPS gain or a gameplay p95. No device removal or container OOM kill
was recorded in the warm run.

Across 294 samples, mean system CPU busy was 23.1%, peak GPU busy was
99%, minimum available RAM was 12.93 GiB, and peak VRAM was 6.15 GiB.
Peak CPU package and GPU junction were 60 °C and 48 °C. Median CPU mean
clock was 2.87 GHz and peak GPU clock was 2.60 GHz.
[Warm launch telemetry](../../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-opening-street-warm.csv)

A separate headless synthetic D3D12 probe ran with the same Wine and
VKD3D-Proton build on the RX 6600. `D3D12_FEATURE_D3D12_OPTIONS19` returned
1,000,000 shader-visible view slots. Creating a CBV/SRV/UAV heap of
exactly 1,000,000 succeeded. Requests for 1,310,720 and 2,097,152 failed
with `E_INVALIDARG`. VKD3D-Proton selected its small-BAR memory path.
At that cap, VIctory's fallback reserves 65,536 slots for transient
views and leaves 934,464 slots addressable directly by the title.
The probe establishes the host constraint. The effect of increasing
capacity in the street scene remains unmeasured.
[VKD3D-Proton descriptor limits](https://github.com/HansKristian-Work/vkd3d-proton/blob/71cae091b06571e51446cf2a937f0b04c237c04d/libs/vkd3d/device.c#L9220)
