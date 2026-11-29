# November 29, 2026 · Flo Kyty readback dependencies and batching

**Run by** [@gmankab](https://github.com/gmankab)

**Setup** Flo-based Kyty `4e624f3f` on Fedora Linux 45, Xeon E5-2670 v3, Radeon RX 6800, and RADV 26.2.7. The launch used the warmed shader cache, copied autosave, 1080p output, and one Continue press. The diagnostic recorded the reader and the writer tracked on its requested first page before every shader-data download lasting at least 1 ms. Both diagnostic flags were enabled for every window.

## Prologue wait attribution

At title seconds **745.96–777.96**, the stationary room ran at **1.06 FPS** with **56.92%** process graphics-engine activity. All three sampled frames matched the reference camera. REA counted **198** slow reads and **8.04 s** total elapsed time for records fully inside the window. The fused path accounted for **6.53 s** and the flush path for **1.51 s**.

The shadow-clear compute reader paired with a tracked GPU copy accounted for **4.60 s across 32 reads**. A lighting-cluster reader paired with an instance-packing dispatch accounted for **1.64 s**. In the earlier 390–420 s window, the shadow-clear and copy pairing also had the largest combined wait, at **452 ms** across its fused and flush reads.

The tracked writer identifies the last recorded writer of the requested first page. The elapsed time includes waiting behind work already on the queue. These measurements leave the copy command's own execution time unresolved. [Previous walker wait concentration](2026-11-29-flo-srt-branch-union-verification.md#which-reads-account-for-the-wait)

## Batching comparison

After the attribution window, I switched batching on, off, and back on in the same process. Off selected separate detached submissions and omitted the cross-buffer batch. Each phase settled for eight seconds before measurement.

| Batching | Title seconds | Guest flips | FPS | P95 gap | Process graphics activity | Wait per summary flip | Fused readbacks | Detached readbacks |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| On | 789.32–821.32 | 33 | 1.03 | 1,033.32 ms | 55.38% | 286.41 ms | 4,516 | 0 |
| Off | 829.34–861.34 | 33 | 1.03 | 1,032.72 ms | 56.48% | 290.59 ms | 0 | 4,622 |
| On again | 869.36–901.36 | 34 | 1.06 | 984.09 ms | 56.98% | 280.58 ms | 4,549 | 0 |

Eight of nine screenshots fell within a mean absolute RGB distance of 10 from the reference. The remaining sample measured 10.22 in the first batched window. All phases recorded zero new pipelines. Device-wide median reported graphics clocks were **1,376**, **1,146**, and **1,310 MHz** respectively. The per-process graphics activity in the table tracks the emulator independently of the device-wide clock samples.

The unbatched window completed the same number of flips as the first batched window. I restored batching and stopped the test. The read-only package view detached, and the kernel journal recorded no AMDGPU faults, timeouts, or resets.
