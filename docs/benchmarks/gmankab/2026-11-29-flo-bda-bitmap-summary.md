# November 29, 2026 · Flo Kyty BDA bitmap summary

**Run by** [@gmankab](https://github.com/gmankab)

**Setup** Flo-based Kyty `48482ddb` on Fedora Linux 45, Xeon E5-2670 v3, Radeon RX 6800, and RADV 26.2.7. I adapted the upstream fault-summary patch to Flo's separate read-fault and write bitmaps. Each summary bit represents 64 bitmap words. The scanner examines marked groups and keeps any records that exceed the output capacity for the next pass. [Upstream patch](https://github.com/KytyPS5/KytyPS5/pull/1294)

REA captured a successful run of four page-table and scanner fixtures and three translated-load cases. These checked partial and sparse groups, overflow across scans, and summary marks from individual and concurrent loads. The fixtures ran on RADV with Khronos validation 1.4.350 and the harness setting for four-byte buffer bounds.

## Prologue comparison

The cache check retranslated 7,325 stored shader modules and kept the 4,271 that produced identical SPIR-V. A separate preparation pass rebuilt the other 3,054 modules and saved the cache after creating 4,670 pipelines. The title then loaded all 7,325 modules and 7,049 pipeline records. It compiled the remaining pipelines in the background.

The warmed run used the same copied autosave, 1080p output setting, and one Continue press as the control. The copy queue and shader resource-table forwarding were off. After two screenshots matched the control's stationary Prologue room, the harness waited eight seconds and measured a 32-second window. All three screenshots in that window matched the room with mean absolute RGB distances of 2.02–5.51 after cropping and resizing. [Control comparison](2026-11-29-flo-prologue-copy-queue.md)

| Build | Title seconds | Guest flips | FPS | P95 flip interval | Graphics activity | CPU core equivalents | Shader wait per summary flip | New pipelines |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Control `9f8d5758`, first off window | 706.59–738.59 | 34 | 1.06 | 1,033.27 ms | 54.65% | 2.97 | 264.72 ms | 2 |
| Control `9f8d5758`, second off window | 786.62–818.62 | 34 | 1.06 | 1,033.60 ms | 53.16% | 3.13 | 276.54 ms | 0 |
| Bitmap summary `48482ddb` | 771.91–803.91 | 33 | 1.03 | 1,033.39 ms | 53.02% | 3.21 | 283.82 ms | 0 |

The candidate completed one fewer flip than either control window and had similar frame spacing. This comparison across separate launches found no frame-rate improvement. It measured the whole room workload and provides no GPU timestamp for the bitmap pass itself. The candidate remains on the local test branch `test/flo-bda-scan-summary`.

The illustrated loading screen ran at 30.00 FPS from title seconds 294–324 with 1.79% graphics activity and 17.04 CPU core equivalents. The early 3D window at seconds 420–450 ran at 2.67 FPS with 22.84% graphics activity and 2.91 CPU core equivalents. These windows cover different workloads from the stationary room.

I stopped the run after the comparison. The read-only package view detached, and the kernel journal recorded no AMDGPU faults, timeouts, or resets during the warmed run.
