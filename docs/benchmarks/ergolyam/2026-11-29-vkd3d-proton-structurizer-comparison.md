# November 29, 2026 · VKD3D-Proton structurizer comparison on RX 6600

**Run by** [@ergolyam](https://github.com/ergolyam)

VIctory `6c6e1f8` ran with freshly built x64 D3D12 DLLs from upstream
VKD3D-Proton `71cae091`, including DXIL-SPIRV `b540c8a`. The build
used the upstream Meson Windows cross file, release build type and
`ninja -j 4` in Fedora 45. Wine Staging 11.21, DXVK DXGI and RADV
26.2.7 remained the same. All 12 cases of `pipeline::library::tests::`
passed on the RX 6600. The earlier GE-Proton run without the early-use
list provided the application baseline. The new driver used a
separate driver cache, and the new D3D12 runtime rejected the old
application library with `0x887e0002`.
[VKD3D-Proton revision](https://github.com/HansKristian-Work/vkd3d-proton/commit/71cae091b06571e51446cf2a937f0b04c237c04d) ·
[DXIL-SPIRV revision](https://github.com/HansKristian-Work/dxil-spirv/commit/b540c8a2484eecc7c2155994c806bbd8a8706f41)

The runs used the same Series S command, 220-second cap, input and
capture schedule. With the 1,508-key early list, one run reached
frame 128. It created the 1280×720 FidelityFX context for 1920×1080
output, then ended with exit code 3 and the C++ termination message.
A repeat with `WINEDEBUG=-all,+seh,+module` reproduced exit code 3.
Neither run recorded the earlier worker stack overflow. The C++
termination call site remains unresolved.

A third run copied the new-driver caches and library into a separate
directory without its early-use list. It opened the 440-byte
library and reported zero early keys. The first heavy submission
was frame 3,584 with 592 draws. The captures from frames 3,584 and
3,587 showed a black frame and a blank letterboxed frame. The process
ran to the 220-second cap and exited with status 124, without a
logged stack overflow, device removal or container OOM kill. Its last
checkpoint counted 1,390 host pipelines compiled and 93 loaded.
One heavy interval reported 3,567.2 ms per frame, 2,581.6 ms preparing,
355.0 ms on the GPU and 607.2 ms copying back. It reported 1,839
drops without host pipelines and 275 indirect drops per frame.
The game had reached intro rendering, with no confirmed controllable
gameplay or gameplay frame-time percentiles.

The normal FidelityFX context and incomplete RT path were unchanged.
The D3D12 depth converter still failed in Wine's HLSL compiler because
it read an unordered byte-address buffer with `Load`.

| Launch | Samples | Mean CPU busy | Peak GPU busy | Minimum available RAM | Peak VRAM | Peak CPU / GPU junction |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Early list | 15 | 34.9% | 7% | 22.09 GiB | 0.70 GiB | 59 / 39 °C |
| Early list, SEH trace | 8 | 22.9% | 9% | 23.20 GiB | 0.70 GiB | 50 / 38 °C |
| Without early list | 217 | 30.6% | 99% | 11.90 GiB | 6.25 GiB | 58 / 45 °C |

Median sampled CPU mean clocks were 2.73, 2.54 and 2.90 GHz
respectively. Peak GPU core clocks were 0.96, 0.70 and 2.60 GHz.
The runs used changing cache contents and different diagnostics.
They support a stability comparison through the intro and leave
performance improvement unmeasured.

[Early-list telemetry](../../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-vkd3d-current-story.csv) ·
[SEH telemetry](../../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-vkd3d-current-seh.csv) ·
[Telemetry without the early list](../../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-vkd3d-current-no-early.csv)
