# November 29, 2026 · Wine depth converter and interrupted title launch

**Run by** [@ergolyam](https://github.com/ergolyam)

VIctory `6f1fe9b0fb097a7a11f02e11442318db9267b324` uses a structured UAV
for the depth twin converter and serializes the converter's root
signature separately from its shader. The three `twin::tests::`
cases passed with the RX 6600 and VKD3D-Proton `71cae091`. The GPU
roundtrip test verified 16-bit UNORM and float conversion in both
directions across odd-width rows and preserved the padding outside
the written words.

The title run used `wine victory-depth-converter.exe run <title>
--console series-s --execute`, with the same input, capture, Wine,
DXGI and RADV configuration as the previous comparison. It copied the
440-byte application library and warm shader and driver caches into
a separate directory with zero early keys. The host FidelityFX
context reported 1280×720 render and 1920×1080 output. The incomplete
RT path remained the same.

The command ended with status 137 after about 155 seconds,
before its 300-second cap. The last numbered capture was frame 3,200.
The log did not reach the first heavy scene, leaving validation of
the depth fix in the title pending. It reported no device removal
and the container reported no OOM kill. The reason for the external
termination was unresolved. Across 151 samples, mean machine-wide
CPU busy was 24.5%, peak GPU busy 33%, minimum available RAM
14.99 GiB and peak VRAM 3.02 GiB. CPU package peaked at 54 °C and
GPU junction at 43 °C. Median sampled CPU mean clock was 2.89 GHz
and the peak sampled GPU core clock was 1.27 GHz.

[Launch telemetry](../../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-depth-converter-launch.csv)
