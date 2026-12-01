# November 29, 2026 · Pipeline library creation and reuse under Wine

**Run by** [@ergolyam](https://github.com/ergolyam)

On the same Fedora/Wine/RADV stack, a third offline pass on `d6df981`
used the previous four inputs with `translate --cache --pipelines --jobs 8`
and a 250-second cap. It reached all 25,985 distinct shader containers
in 22.9 seconds with 23,967 prior cache hits, 2,004 new translations
and 14 new refusals. The pipeline pack had 25,471 graphics and 2,693
compute records. The build could not create an empty application
pipeline library. At its last progress report it had compiled 1,052
pipelines and loaded zero from that library.
[Earlier warm-up inputs](2026-11-29-victory-series-s-intro-profiling.md)

The generated D3D12 binding supplied a non-null pointer for an empty
blob. The VKD3D-Proton revision used in the run rejects this combination
with `E_INVALIDARG`. VIctory `6c6e1f88d6626affab4a46dedc3d530dc1842868`
passes a null pointer with zero length and logs errors from empty
library creation. The MSVC diagnostics build, asset policy, and 12
selected library tests reported success. The new RX 6600 fixture
created an empty library, serialized it and verified that the same
blob could be opened again.
[VKD3D-Proton source](https://github.com/HansKristian-Work/vkd3d-proton/blob/cae8353ed7959c448ac976342052de1ec2b81715/libs/vkd3d/cache.c#L2534) ·
[D3D12 library contract](https://learn.microsoft.com/en-us/windows/win32/api/d3d12/nf-d3d12-id3d12device1-createpipelinelibrary)

The same prebuild command with `--jobs 4` and a 120-second cap on the
fixed build found all 25,985 shader containers in the cache in 12.8
seconds. The first checkpoint wrote a 440-byte application library
after creating five pipelines. A new title launch of the same build
opened that file, then saved the startup pipeline it created.
Both offline processes ended with exit code 3 and `terminate called
without an active exception` before their time limits, with no
container OOM kill. The reason for termination is unresolved. This
establishes library persistence between commands. The offline passes
used different concurrency and warm-cache states, and no FPS comparison
is based on them.

| Offline pass | Last telemetry second | Mean CPU busy | Peak GPU busy | Minimum available RAM | Peak VRAM | Peak CPU / GPU junction |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Earlier build, 8 workers | 136 | 62.3% | 8% | 23.32 GiB | 118 MiB | 64 / 38 °C |
| Fixed build, 4 workers | 20 | 25.7% | 1% | 24.46 GiB | 197 MiB | 51 / 37 °C |

Median sampled CPU clocks were 3.59 and 2.78 GHz respectively, with a
peak sampled GPU clock of 800 MHz in both passes. Offline PSO creation
has no rendered scene, RT state or render resolution.

[Earlier prebuild telemetry](../../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-prebuild-no-library.csv) ·
[Fixed prebuild telemetry](../../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-prebuild-library-fixed.csv)

The `6c6e1f8` title run used the same 220-second command cap, Series S
launch, input schedule, diagnostics and render configuration as the
partial-warm-up run. It began with the fully scanned shader cache and
the small library written by the interrupted offline build.
It reached its first heavy submission at frame 3,499 with 6,688 draws.
The 1,920×1,080 capture at frame 3,502 showed the title card. Frame
3,499 was black and frame 3,509 was nearly black, with no visible
scene geometry. The FSR internal size was configured at 1,280×720.
The incomplete RT path was unchanged.

Before the cap, VIctory saved a 208,376-byte library and an early-use
list of 1,508 title pipeline keys. It counted 1,084 host pipelines
created, 60 loads from its library and 1,327 shader-cache hits with
zero new shader translations. The load counter includes any reuse
within the process. Root view offset failures and dropped indirect
operations persisted. The last complete intro interval reported
2,022.5 ms/frame, with 982.9 ms of preparation and 811.4 ms of copy-back.
These counters do not cover controllable gameplay. The sample starts
from a different shader and pipeline cache state than the earlier
title run.

The command exited at the cap with status 124. The 218 samples showed
28.6% mean system-wide CPU busy, 69% peak GPU busy, 13.59 GiB minimum
available RAM and 4.56 GiB peak VRAM. Peak CPU package and GPU junction
temperatures were 56 °C and 42 °C. Median sampled CPU mean clock
was 3.01 GHz and peak sampled GPU core clock was 1.55 GHz. The run
logged no device removal or container OOM kill.

[Intro telemetry with the library fix](../../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-pipeline-library-intro.csv)

Two subsequent starts reused the 1,508-key early-use list and library.
The first logged stack overflows in `victory-pipelines` workers and
exited with status 3 after frame 32. A second launch with
`RUST_MIN_STACK=16777216` loaded the library and logged nine loads in
its first checkpoint, then hit the same worker failure around frame
32. Both used the same executable, Series S configuration, and
display/audio setup. The second inherited files saved by the first,
so the cache contents were not held fixed. The test establishes a
failure on warm startup and leaves the faulting call chain and its
relationship to the offline abort unverified.

A follow-up kept the same VIctory `6c6e1f8` executable and GE-Proton
VKD3D-Proton `cae8353ed` libraries. It set `VICTORY_CACHE_DIR` to a
separate copy of the image cache, shader cache and 208,568-byte host
pipeline library, with no early-use list at launch. The run otherwise
kept the Series S settings, 220-second command cap, input schedule
and capture settings above. VIctory reported zero early keys and
loaded the copied library. The host FidelityFX context reported
1280×720 for render and 1920×1080 for output. The incomplete RT path
was unchanged.

The process survived startup and reached its first heavy submission
at frame 3,697 with 807 draws. The capture was black. Worker stack
overflows recurred around this transition and the command ended with
status 3 after about 185 seconds. The last library checkpoint counted
1,141 loads and 125 newly created host pipelines. The 181 telemetry
samples showed 26.7% mean machine-wide CPU busy, 34% peak GPU busy,
14.35 GiB minimum available RAM, 4.15 GiB peak VRAM, 54 °C peak CPU
package and 42 °C peak GPU junction. Median sampled CPU mean clock
was 2.91 GHz and peak sampled GPU core clock was 1.42 GHz. The
container reported no OOM kill. Removing the early-use list delayed
the failure until the intro rendering workload requested more pipelines.
Game-world FPS and frame-time percentiles were unverified.

Wine SEH diagnostics from a separate warm start placed the same
exception in three worker threads at `d3d12core.dll+0x28c2fb`. REA
mapped the site to a register save in the prologue of a function with
recursive calls and control flow matching the pinned DXIL-SPIRV
version's common-dominator traversal. The shipped DLL is stripped,
so the source match is an inference. Upstream VKD3D-Proton subsequently
removed the legacy structurizer.
[Follow-up telemetry](../../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-library-without-early-list.csv) ·
[Pinned DXIL-SPIRV implementation](https://github.com/HansKristian-Work/dxil-spirv/blob/34f0ff845eb7f1ca76ca8df5d1593d6913f19e9c/node.cpp#L389) ·
[Upstream structurizer change](https://github.com/HansKristian-Work/vkd3d-proton/commit/71cae091b06571e51446cf2a937f0b04c237c04d)
