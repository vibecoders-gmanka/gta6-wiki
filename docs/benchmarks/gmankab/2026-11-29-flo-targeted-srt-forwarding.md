# November 29, 2026 · Flo Kyty targeted resource-table forwarding

**Run by** [@gmankab](https://github.com/gmankab)

I tested local Kyty revision `4f1b7fc8e765` on Fedora Linux 45 with a Xeon E5-2670 v3, Radeon RX 6800, and RADV 26.2.7. The 1080p run used the same autosave and warmed shader cache as the previous test, with one Continue press. The forwarding filter selected the shadow-clear compute reader. REA found that its reads paired with a tracked GPU copy accounted for **2.04 s out of 3.74 s** of recorded slow-read time during title seconds 420–460. [Readback attribution](2026-11-29-flo-readback-dependencies-and-batching.md#prologue-wait-attribution)

I switched forwarding off, on, and off in the same process. Each switch had eight seconds to settle before measurement.

| Forwarding | Title seconds | Guest flips | FPS | P95 gap | Process graphics activity | CPU core equivalents | Shader wait per summary flip |
|---|---:|---:|---:|---:|---:|---:|---:|
| Off | 708.79–740.79 | 32 | 1.00 | 1,099.69 ms | 54.55% | 3.21 | 274.23 ms |
| On | 748.81–805.81 | 58 | 1.02 | 1,300.04 ms | 55.49% | 3.16 | 272.99 ms |
| Off again | 813.83–845.83 | 33 | 1.03 | 1,016.75 ms | 57.03% | 3.09 | 271.57 ms |

During the on window the counters recorded **41 selected resource walks, zero deferred words, and zero GPU copies** across four complete reporting intervals. The selected reader made **57 slow reads totaling 8.25 s** in that window. The first off window recorded **31 slow reads totaling 4.48 s**. The reads continued through the existing CPU download path, so this comparison does not measure the speed of successfully forwarding those reads.

The first two windows matched the stationary Prologue reference in all three and five screenshots, respectively, using a mean absolute RGB difference of 10. Only one of three screenshots in the final off window met that threshold. A low-priority four-job AnyKyty compile overlapped the comparison. The run ended with a deliberate stop, the read-only package view detached, and the kernel journal recorded no AMDGPU faults, timeouts, or resets.
