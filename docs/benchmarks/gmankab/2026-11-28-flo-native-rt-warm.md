# November 28, 2026 · Flo native ray tracing with a warmed cache

**Run by** [@gmankab](https://github.com/gmankab)

I built local Flo revision `16d1a8e2` in Fedora Linux 45 Toolbox with Clang, Ninja, and Kache. The RX 6800 used RADV. The title ran at 1080p with `--native-rt` and `KYTY_LOOKAHEAD=1`. It read the game through the [read-only package view](2026-11-28-anyvi-package-liveness.md). The [ray-query fixture report](2026-11-28-flo-ray-query-recognition.md) describes the compiler change in this revision.

A cache seed from the earlier Flo run supplied the recipe archive. The existing Vulkan cache signature could not be restamped for this profile. The offline fallback translated **2,967 shader modules** and built **2,655 pipelines** in **116.6 seconds** with zero reported failures. The game reached the first sustained 3D scene about **575 seconds after the launch scope started**, including offline preparation. The earlier cold run used a different renderer profile, so its startup time cannot establish a warm-cache speedup.

| Seconds since title launch | Completed flips | Flips/s | 95th-percentile gap | Graphics engine | Compute engine | Process CPU |
|---|---:|---:|---:|---:|---:|---:|
| 455.56–479.66, first sustained 3D | 25 | 1.04 | 2,317 ms | 20.02% | 0.97% | 4.22 cores |
| 1080–1140, later in the same run | 81 | 1.35 | 1,517 ms | 35.04% | 1.84% | 4.09 cores |

The first interval includes a low-priority CPU build of the newer Flo shader-checking tool. REA examined the Tracy capture and counted completed guest flips. `CommandProcessor::Process` covered 23.45 seconds, with overlapping work in `DrawAuto`, `CpOpDispatchIndirect`, `Rebind`, and `CpOpDrawIndirect`. The table shows engine time from the emulator's AMDGPU process counters. Package reads were still passing after the second sample, and player control remained unverified. The rates describe the opening cinematic sequence and do not establish open-world performance.
