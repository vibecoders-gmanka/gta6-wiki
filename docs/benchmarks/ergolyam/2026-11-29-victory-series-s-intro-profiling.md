# November 29, 2026 · Partial shader warm-up and Series S intro profiling

**Run by** [@ergolyam](https://github.com/ergolyam)

**Build and setup** VIctory `d6df981b046130153e572652c28458ac8409f095`
on Fedora 45 rootless Podman with Wine Staging 11.21, VKD3D-Proton
`cae8353ed7959c4` and RADV 26.2.7. DXGI identified the RX 6600
(NAVI23). The Series S test retained the build's incomplete RT path.
Headless Weston and the FSR output ran at 1920×1080. FidelityFX reported
a configured internal render size of 1280×720. Per-frame dynamic scale
and retail RT parity were unverified.

**Cache preparation** Two sequential runs of
`wine victory-indirect.exe translate --cache --pipelines --jobs 4`
used `shaders.rpf`, `game_scarlett_master.exe`, `XboxBvhBuilder.dll`
and `amd_fidelityfx_upscaler_xbox.dll` as input, starting from the
existing Wine profile cache. Each stopped at its 190-second limit.
The last progress report of the second pass had reached entry
24,406 of 26,503 in `shaders.rpf` with 22,430 cache hits, 1,350 new
translations and 14 new refusals in that pass. The entry count includes
duplicates. Both passes were still in shader translation at their
last report, before offline pipeline creation.

**Workload** Reused the same prefix, its approved first-run profile,
and the working 48 kHz null sink. Ran
`wine victory-indirect.exe run <title> --console series-s --execute`
with a 220-second cap, scripted Enter every 10 seconds between
36 and 156 seconds, capture at the first heavy 3D submission and
offsets 3, 10 and 30, and `victory_gpu::copystat=info` in
`VICTORY_LOG`. The offline shader cache was partially warm and the
in-run pipeline cache was retained from earlier testing.

**Result** The first heavy submission had 1,589 draws at frame 3,666.
Captured frames 3,666 and 3,676 were black. Frame 3,669 showed the
opening title card. The command stopped with status 124 at the
scheduled cap. There was no logged device removal or container OOM
kill. The run verified the title-card transition only. The renderer's
aggregated intro counters cannot establish gameplay FPS or p95 frame
time, and the added diagnostics and uncontrolled pipeline cache state
prevent a direct speed comparison with the previous intro run.

| Intro interval | Mean frame time | Preparation | Buffer copies within preparation | GPU | Copy-back |
| --- | ---: | ---: | ---: | ---: | ---: |
| First heavy report | 12,134.9 ms | 10,607.9 ms | 2,974.7 ms | 354.0 ms | 1,053.8 ms |
| Last complete report | 2,371.3 ms | 1,500.3 ms | 1,250.0 ms | 162.0 ms | 675.6 ms |

The last report counted 8,206 requested shadow refreshes per frame and
about 6,009 MB checked by the watch path, with about 5,781 MB unchanged.
Time charged to watch checks was 890.8 ms/frame. The report counted
1,093 operations dropped without a host pipeline or usable binding,
760 host pipelines in progress and 1,062 dropped indirect operations
per frame. The root view offset failures persisted, including compute
shader `3b90165a77d95cdf`. Counters from nested or concurrent work
overlap and requested bytes can count the same range repeatedly.

Whole-run telemetry contained 217 samples. Mean machine-wide CPU busy
was 32.4%, median GPU busy was 2%, and the GPU peaked at 99% busy.
Minimum available RAM was 13.18 GiB and VRAM peaked at 4.46 GiB.
Peak CPU package and GPU junction temperatures were 57 °C and 45 °C.
Median sampled CPU mean clock was 2.98 GHz and the observed peak GPU
core clock was 2.60 GHz.

[Shader warm-up telemetry](../../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-shader-warmup.csv) ·
[Resumed shader warm-up telemetry](../../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-shader-warmup-resume.csv) ·
[Intro telemetry](../../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-prewarmed-intro.csv)
