# November 29, 2026 · Root constant binding and typed image compiler failure

**Run by** [@ergolyam](https://github.com/ergolyam)

VIctory `1641ef075917533707a822a053de677a861c63b8` corrects a command
binding bug. Dword 4 selects the synthetic view offset only on a
root descriptor. The same index in root constants remains a constant.
Its focused regression test passed under Wine.

The title was launched as `wine victory-root-offset.exe run <title>
--console series-s --execute` using VKD3D-Proton `71cae091`, the same
Wine, DXGI and RADV stack, and a 300-second cap. It used the same
input and capture schedule, a copied shader/driver cache and a
440-byte pipeline library with zero early keys. FidelityFX reported
1280×720 for render and 1920×1080 for output. The incomplete RT implementation
remained the same.

The first heavy submission was frame 3,903 with 5,046 draws. The first
capture showed the opening title card and frame 3,906 was nearly
black. The earlier run logged 41 aggregated drop reports for the
root-view offset check. There were zero such reports in this launch,
and there was no reported depth conversion compile error. A heavy
report showed 5,829 ms/frame, 3,948 ms preparing, 235 ms on the GPU
and 1,532 ms copying back. Pipelines still in creation and indirect
commands without a host pipeline accounted for logged drops. Exit
code 3 followed the C++ termination message after about 207 seconds.
Controllable gameplay and gameplay frame-time percentiles remained
unverified.

Two diagnostic repeats used the same title executable and the
1,508-key early-use list. A local VKD3D-Proton build installed a
C++ termination handler that recorded module-relative return
addresses. A second diagnostic build also logged the active DXIL
shader hash and typed-load operand metadata, with shader dumps
retained privately. Both runs reached startup presentation and
exited with status 3. REA resolved the driver stack through
`emit_texture_load_instruction` and `fixup_load_type_typed` to
`LLVMBC::Type::getIntegerBitWidth`. The latter received a float
type while the UAV component metadata was U64. The driver logged
an invalid type cast after starting shader `6f949fa69504e169`.
[Compiler type fixup](https://github.com/HansKristian-Work/dxil-spirv/blob/b540c8a2484eecc7c2155994c806bbd8a8706f41/dxil_converter.cpp#L6272)

| Launch | Samples | Mean CPU busy | Peak GPU busy | Minimum available RAM | Peak VRAM | Peak CPU / GPU junction |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| No early keys | 202 | 27.3% | 92% | 12.29 GiB | 4.30 GiB | 57 / 44 °C |
| Early list with stack trace | 12 | 49.7% | 12% | 21.30 GiB | 0.98 GiB | 56 / 40 °C |
| Early list with shader trace | 18 | 34.9% | 6% | 20.56 GiB | 1.49 GiB | 53 / 39 °C |

Median sampled CPU mean clocks were 2.90, 3.46 and 3.19 GHz
respectively. Peak sampled GPU clocks were 1.85, 0.70 and 0.80 GHz.
No container OOM kill was reported. These runs used different
diagnostics and cache states and do not establish an FPS gain.

[Root binding launch](../../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-root-offset-story.csv) ·
[Stack trace launch](../../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-vkd3d-termination-story.csv) ·
[Shader trace launch](../../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-vkd3d-termination-hash-story.csv)

VIctory `7d18981fdd91a0c860efec899a8c01507c2f5a6a` now keys cached
DXIL handles by both resource annotation words. A float texture load
and a 64-bit image atomic could otherwise share a handle carrying
the integer annotation. The focused mixed-annotation lowering
test passed under Wine. The separate 64-bit image atomic fixture
passed on the RX 6600, as did the MSVC diagnostics build and asset
policy checks.

The first launch of `wine victory-typed-handle.exe run <title>
--console series-s --execute` stopped when headless Weston faulted,
before the first presented frame. The retry changed the Wayland
socket name, reused the 1,508 early keys and copied driver cache,
and started with an empty VIctory translation cache for this build.
The RX 6600 run reached frame 256 without the typed-load termination
seen on the previous build. Its last recorded library checkpoint
reported 346 newly made pipelines, 8 loads, 1,222 early starts and
363 shader translations. The preceding checkpoint showed both
lane-mask shader refusals. FidelityFX still reported 1280×720 render
and 1920×1080 output with the incomplete RT path.

The command ended with status 137 after about 28 seconds, before its
300-second cap. The container reported no OOM kill. The cause of the
early stop remains unresolved. This sample covers startup only.
The 28 samples showed 46.2% mean machine-wide CPU busy, 61% peak GPU
busy, 20.39 GiB minimum available RAM and 2.98 GiB peak VRAM.
Peak CPU package and GPU junction were 56 and 38 °C. Median sampled CPU
mean clock was 3.43 GHz and peak GPU core clock was 2.55 GHz.

[Compositor failure telemetry](../../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-typed-handle-story.csv) ·
[Startup retry telemetry](../../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-typed-handle-retry.csv)

The next launch used the same `7d18981` executable and command,
with a separate copy of the shader and driver caches and the
66,488-byte pipeline library from the retry. It started with
zero early keys. The input and capture schedule, output and
internal render size, and incomplete RT path were unchanged.
It reached the first heavy presentation at frame 3,612 with
2,677 draws. The capture showed the opening title card.
Frames 3,615 and 3,622 were black.

The previous application build terminated during intro rendering
with a typed-load compiler error. This launch ran to the
300-second cap and exited with status 124. It logged no compiler
termination, device removal or container OOM kill. A late
intro report showed 5,908.9 ms/frame, including 3,378.3 ms
preparing, 297.2 ms on the GPU and 1,894.6 ms copying back.
It logged 87 dropped operations without a host pipeline and
250 indirect drops per frame, with 44 pipelines still being
made. Earlier reports also logged exhausted dynamic table slots.
The final library checkpoint reported 1,047 newly created
pipelines and 413 loads. No scene geometry or player control
was confirmed. These samples do not measure gameplay FPS or
a gameplay frame-time percentile.

Across 295 samples, mean system-wide CPU busy was 34.8% and peak GPU
busy was 95%. Minimum available RAM was 12.37 GiB and peak VRAM
was 5.38 GiB. CPU package and GPU junction peaked at 58 °C and
42 °C. Median sampled CPU mean clock was 3.08 GHz and peak sampled
GPU core clock was 2.60 GHz.

[Five-minute intro launch telemetry](../../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-typed-handle-no-early.csv)
