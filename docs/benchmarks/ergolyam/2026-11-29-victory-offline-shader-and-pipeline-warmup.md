# November 29, 2026 · Offline shader and pipeline warm-up

**Run by** [@ergolyam](https://github.com/ergolyam)

The diagnostics build `7d18981fdd91a0c860efec899a8c01507c2f5a6a`
ran on Wine Staging 11.21 and VKD3D-Proton `71cae091b06571e`
with the same Radeon RX 6600 and RADV 26.2.7 as the five-minute
Series S launch. The offline tool reused that run's shader cache,
267,512-byte host pipeline library, driver cache and 1,544 early keys.
The launch account had read-only access to the original files.
[Previous title run](2026-11-29-victory-root-constant-binding-and-typed-images.md)

```sh
wine ./victory-typed-handle.exe translate --cache --pipelines --jobs 8 \
  '<dump>\shaders.rpf' '<dump>\game_scarlett_master.exe' \
  '<dump>\XboxBvhBuilder.dll' '<dump>\amd_fidelityfx_upscaler_xbox.dll'
```

The translation pass finished in 287.5 seconds. Of 25,985 distinct
containers, 1,781 hit the cache, 23,977 translated, and 227 were
refused. The shader cache occupied 1,332 MiB when that pass finished.
The tool then began preparing the shader pack's pipeline records,
prioritizing keys observed in the previous title launch. At the last
progress report, it had processed 2,640 of 27,160 remaining records.
The last persisted library checkpoint was 499,832 bytes and reported
1,210 pipelines made and 1,428 found in the library. The 420-second
command cap ended the process with status 124 during pipeline warm-up.
There was no device removal or container OOM kill in the recorded run.

Across 409 one-second samples, mean system CPU busy was 65.5%, peak GPU
busy was 0%, minimum available RAM was 22.74 GiB, and peak VRAM was
0.29 GiB. Peak CPU package and GPU junction were 67 °C and 39 °C.
Median CPU mean clock was 3.59 GHz and peak GPU clock was 0.80 GHz.
The offline tool did not present frames. RT, render resolution and
frame-time metrics do not apply to this workload.

[Offline warm-up telemetry](../../../data/benchmarks/ergolyam/2026-11-29-victory-shader-pipeline-warm.csv)
