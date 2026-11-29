# November 29, 2026 · Kyty RADV pipeline compiler statistics

**Run by** [@gmankab](https://github.com/gmankab)

**Setup** Flo-based Kyty build `b3902e32`, Radeon RX 6800, Xeon E5-2670 v3, Fedora Linux 45, and RADV 26.2.7. REA confirmed the driver's Vulkan pipeline executable statistics support. Kyty ran with `KYTY_PIPELINE_STATS=1 --precompile-shaders --precompile-threads 12` and reused the shader cache from the Prologue comparison. [Kyty pipeline statistics implementation](https://git.disroot.org/flo/kyty/commit/6149d212d8f91ded3142caf0c82f346773201a39) · [Prologue comparison](2026-11-28-kyty-3d-street-capture-and-shader-cache-verification.md#november-29-matched-radv-2627-prologue-run)

**Compile result** Kyty loaded **7,311** cached shader modules and compiled all **7,036** pipeline records in **513.1 seconds**, with zero translation or pipeline failures. The cache held 2,530 graphics pipelines and 4,506 compute pipelines. The guest executable stayed idle throughout compilation. Kyty logged zero draws, dispatches, and flips. The launch exited successfully, released the read-only package mount, and recorded zero AMDGPU timeout, reset, or fault messages in the kernel journal.

REA verified **10,387** reported executables across **3,852** pipeline and executable name pairs. Within those names, **1,499** groups shared stage flags and subgroup size while containing distinct driver hashes. In ten such groups, the largest reported instruction count was at least double the smallest. The report's previous label-based indexing combined variants. Its numeric conversion also rounded **10,366** of the recorded hashes. Commits `e92f6f00` and `d97cb596` on the local Flo branch `test/flo-pipeline-stat-variants` preserve the variants and exact integer values.

| Vulkan stage | Executables | Median instructions | P95 instructions | Maximum instructions | VGPR spills | SGPR spills |
|---|---:|---:|---:|---:|---:|---:|
| Compute | 4,506 | 7,821 | 61,727 | 70,651 | 33 | 1,676 |
| Fragment | 2,418 | 6,930 | 14,608 | 25,558 | 15 | 789 |
| Mesh | 1,041 | 2,940 | 13,548 | 19,727 | 17 | 72 |
| Vertex | 556 | 223 | 3,748 | 10,548 | 0 | 61 |
| Vertex and tessellation control | 933 | 300 | 301 | 377 | 0 | 0 |
| Tessellation evaluation | 933 | 219 | 223 | 248 | 0 | 0 |

The spill columns count executables with a positive spill value. RADV reported four or five subgroups per SIMD for **1,419 compute** and **793 fragment** executables. These are unweighted compiler statistics. Runtime shader frequency, wave occupancy, and GPU time require a gameplay measurement.

In the earlier fixed-camera Prologue sample on RADV 26.2.7, Kyty delivered **1.09 FPS** at **56.50%** graphics activity and recorded **259 ms** of shader-data wait per flip. The same emulator already includes Flo's optional producer census, which attributes synchronous buffer readbacks to the tracked writer of the first copied page. That gives a way to compare the compiler ranking with readback costs. [Prologue measurements](2026-11-28-kyty-3d-street-capture-and-shader-cache-verification.md#november-29-matched-radv-2627-prologue-run) · [Producer census implementation](https://git.disroot.org/flo/kyty/commit/11bf57507105a578784cfa81fdcadaf150a600bd)

### CPU validation of readback attribution

A synthetic C++ fixture exercised overlapping write ranges against Flo `98dc4e47`. REA captured **three stale attributions in ten checks**. The page table returned an older short write after a newer large write covered the page. The diagnostic fix compares the order of records from the page table and large-range history. All ten checks then passed, including both write orders, exclusive range ends, and history wraparound. The fix is on local Flo branch `test/flo-writer-attribution` at `98bcde62` and local Prologue branch `test/flo-prologue-writer-attribution` at `bd9a44ce`. The fixture ran on the Xeon in Fedora Linux 45 Toolbox and measured the diagnostic lookup only.
