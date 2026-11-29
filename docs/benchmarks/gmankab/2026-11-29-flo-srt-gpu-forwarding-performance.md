# November 29, 2026 · Flo Kyty resource-table forwarding performance

**Run by** [@gmankab](https://github.com/gmankab)

**Setup** Flo-based Kyty `9f8d5758`, Fedora Linux 45, Xeon E5-2670 v3, Radeon RX 6800, and RADV 26.2.7. I reused the warmed Mesa cache and copied autosave from the verification run. The read-only launch pressed Continue once. Early submission and branch union were off. Once two screenshots matched the fixed Prologue camera, the harness switched `srt_gpu_forward` off, on, and off again with eight settling seconds before each 32-second window. [Prior copy verification](2026-11-29-flo-srt-gpu-copy-verification.md)

| Forwarding | Title seconds | Flips | FPS | P95 spacing | Radeon graphics activity | Shader readback wait per summary flip | New pipelines |
|---|---:|---:|---:|---:|---:|---:|---:|
| Off | 659.71–691.71 | 33 | 1.03 | 1,049.79 ms | 56.41% | 271.68 ms | 3 |
| On | 699.73–731.73 | 30 | 0.94 | 1,117.76 ms | 50.45% | 379.79 ms | 2 |
| Off again | 739.75–771.75 | 34 | 1.06 | 1,033.51 ms | 56.98% | 273.83 ms | 0 |

REA confirmed that all nine screenshots across the three measured windows matched the earlier room view within a mean absolute RGB difference of 10 after cropping and resizing. The two complete counters in the on window recorded **2,142 GPU word copies** and zero CPU fallbacks. Forwarding stayed off after the test.

The on phase recorded **4,390** readback submissions, compared with **5,060** and **5,110** in the off phases. The fused readback path combined the readback and open command buffer in one submission. Its average reported wait per call rose from **1.91 ms** off to **2.64 ms** on, then returned to **1.98 ms** off. Most of the increase in reported readback wait per flip was in that path. These counters show the difference in waiting behavior. They provide no timing attribution for individual Vulkan barriers or shader operations.

I stopped the run after the comparison. The read-only package view detached, and the kernel journal recorded zero AMDGPU timeout, reset, or fault messages. This test covers the stationary Prologue room.
