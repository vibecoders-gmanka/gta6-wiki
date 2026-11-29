# November 29, 2026 · Flo Kyty Prologue copy queue comparison

**Run by** [@gmankab](https://github.com/gmankab)

**Setup** Flo-based Kyty `9f8d5758` on Fedora Linux 45, Xeon E5-2670 v3, Radeon RX 6800, and RADV 26.2.7. The run used a warmed Mesa cache, the copied autosave, and a single Continue press. The emulator provisioned a second Vulkan queue at startup. Resource-table forwarding stayed off. After two screenshots matched the stationary Prologue room, the harness switched the readback queue off, on, and off again. Each phase settled for eight seconds before its 32-second measurement window.

| Copy queue | Title seconds | Guest flips | FPS | P95 flip interval | Graphics engine activity | Compute engine activity | CPU core equivalents | Buffer wait per summary flip |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Off | 706.59–738.59 | 34 | 1.06 | 1,033.27 ms | 54.65% | 0.00% | 2.97 | 284.35 ms |
| On | 746.61–778.61 | 33 | 1.03 | 1,066.27 ms | 50.46% | 1.01% | 3.08 | 314.38 ms |
| Off again | 786.62–818.62 | 34 | 1.06 | 1,033.60 ms | 53.16% | 0.00% | 3.13 | 296.90 ms |

The emulator recorded **4,223 readbacks on the copy queue** in the on window. The two off windows recorded **4,381** and **4,320** readbacks on the fused graphics path. All three windows also recorded between 761 and 789 readbacks on the flush path. DMA engine activity was 0.00% in all three windows.

REA confirmed the scene match in eight of nine samples by a mean absolute RGB distance below 10 after cropping and resizing. One sample from the on window measured 10.40. The second queue was exercised and the comparison showed no frame-rate gain at this camera. I restored the off setting and stopped the run. The read-only package view detached, and the kernel journal recorded no AMDGPU faults, timeouts, or resets during the run.

[Earlier 1080p copy-queue run](2026-11-28-kyty-1080p-presentation-retest.md) · [Resource-table forwarding comparison](2026-11-29-flo-srt-gpu-forwarding-performance.md)
