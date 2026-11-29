# November 29, 2026 · Flo Kyty Prologue early submission comparison

**Run by** [@gmankab](https://github.com/gmankab)

**Setup** Local Flo Kyty `9f8d5758` on Fedora Linux 45, Xeon E5-2670 v3, Radeon RX 6800, and RADV 26.2.7. I reused the original copied save and the Mesa shader cache from the completed census run. The read-only launch enabled the producer census and `KYTY_SRTGPU_STATS=1`. The controller pressed Continue once. After REA matched the fixed-camera room, I changed only `srt_early_submit` and allowed the on phase 22 seconds to learn producers before measurement. The off phases each had a seven-second settling period. [Prior census run](2026-11-29-flo-prologue-readback-writer-profile.md) · [Flo early submission change](https://git.disroot.org/flo/kyty/pulls/99)

| Early submission | Title seconds | Flips | FPS | P95 spacing | Radeon graphics activity | Shader readback wait per summary flip | New pipelines |
|---|---:|---:|---:|---:|---:|---:|---:|
| Off | 651.42–681.42 | 33 | 1.10 | 966.66 ms | 54.01% | 241.09 ms | 0 |
| On | 703.43–733.43 | 32 | 1.07 | 1,033.31 ms | 52.85% | 240.78 ms | 2 |
| Off again | 740.45–770.45 | 32 | 1.07 | 1,000.67 ms | 53.29% | 263.81 ms | 0 |

REA measured all three windows and compared eight screenshots with the earlier room. Their largest mean absolute RGB differences per phase were **7.98**, **10.43**, and **8.59** on a 0–255 scale after cropping and resizing. Each phase contained at least two screenshots below a difference of 10.

The on phase recorded **36 early submits** and **two newly learned producers** in the two complete counter intervals inside the measurement window. The off phases recorded zero early submits. The 30-second on phase completed one fewer flip than the first off phase and the same number as the final off phase. Early submission stayed off after the comparison.

The six complete shader readback reporting intervals across the three phases recorded **6,359** GPU-dirty reads. The resource-table walker issued all of them. The requested bytes changed on **472** of those reads, and the instrumented calls took **16.36 seconds** combined. In three earlier complete reporting intervals within title seconds 260–330, the walker issued **5,485** reads taking **3.99 seconds**. For the reported top programs in those intervals, cached stages identified **2.65 seconds** for compute and **0.18 seconds** for graphics, with **0.47 seconds** assigned to programs whose stages were unresolved.

The first matched room screenshot appeared at about **630 seconds**, compared with about **845 seconds** in the previous census run. The cache state and instrumentation differed between the launches. I stopped the test after the last sample and confirmed the read-only view detached. The kernel journal contained zero AMDGPU timeout, reset, or fault messages during the test.
