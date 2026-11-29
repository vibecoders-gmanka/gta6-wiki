# November 29, 2026 · Flo Kyty resource-table branch union verification

**Run by** [@gmankab](https://github.com/gmankab)

**Setup** Flo-based Kyty `9f8d5758`, Fedora Linux 45, Xeon E5-2670 v3, Radeon RX 6800, and RADV 26.2.7. The warm-cache launch used the copied autosave, one Continue press, and a read-only package view. The copy queue and GPU forwarding were off. Once the stationary Prologue camera matched, the harness switched branch union off, into verification mode, and off again. Verification compares the alternate descriptor sets with the original walk and renders with the original walk's bindings. [Flo branch-union implementation](https://git.disroot.org/flo/kyty/commit/68cbb67f9343b538f6ec0a0911f1825d28ace97c)

| Mode | Title seconds | Guest flips | FPS | P95 flip interval | Graphics activity | Shader-data wait per summary flip |
|---|---:|---:|---:|---:|---:|---:|
| Off | 793.97–825.97 | 34 | 1.06 | 1,017.02 ms | 56.80% | 265.71 ms |
| Verify | 833.99–890.99 | 59 | 1.04 | 1,049.02 ms | 54.98% | 267.61 ms |
| Off again | 899.01–931.01 | 34 | 1.06 | 1,016.93 ms | 57.40% | 271.95 ms |

REA counted **66 descriptor comparisons, zero mismatches and zero fallbacks** in five complete verification reports. The same measured window recorded 5,904 walker reads in five complete readback reports. Eleven of the twelve camera samples matched the reference within a mean absolute RGB distance of 10 after cropping and resizing. One verification sample measured 10.22. No new pipelines were recorded in any phase. The FPS figures measure the verification mode and its control phases. Production branch-union performance remains open.

## Which reads account for the wait

In the two control windows of the earlier copy-queue run, REA matched the same four consuming compute programs to **87.49%** and **90.45%** of reported walker time. They accounted for **13.41 of 15.02 seconds** across five complete readback reports. Only **nine of their 213 reads** used the flush path. Flo's branch-union check applies to branch reads that would flush, so the data favors investigating the waits on other paths first. Caller wait time includes earlier queued GPU work. It gives no shader execution time for the consuming program. [Copy queue controls](2026-11-29-flo-prologue-copy-queue.md)

Local diagnostic commit `4e624f3f` records the consuming program, readback path, and tracked writer of the requested first page for waits of at least 1 ms when both diagnostic flags are enabled. A CPU fixture verified that the report uses the writer sampled before waiting, even when the later writer table differs.

I stopped the verification run after the final control window. The package view detached and the kernel journal recorded no AMDGPU faults, timeouts, or resets.
