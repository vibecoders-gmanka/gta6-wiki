# December 15, 2026 · Where Kyty v2 spends time resolving commands

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45 Silverblue, Linux 7.3.8, Xeon E5-2670 v3 (12 cores, 24 threads), 48 GiB DDR4. Linux native Kyty used a saved RX 6800 profile with device access disabled.

I split the resolver timer to see whether repeated walks accounted for most of the [earlier CPU cost](2026-12-15-kyty-indirect.md). The initial walk and memory preparation took most of the time. Repeating a walk accounted for a median 2.04 ms of renderer thread CPU in the default run.

## Live command recording

I used the v2 null backend with [indirect checks](https://git.disroot.org/flo/kyty/pulls/805), [grouped pointer walks](https://git.disroot.org/flo/kyty/pulls/806), a local shader resource table probe and separate CPU and wall timers. Each 255-second run used the same shader cache, zero compilation wait and a Continue input after flip 7,193. The backend records commands without drawing. These runs cannot identify a scene or measure gameplay FPS.

The runs completed 270, 258 and 244 flips respectively with at least 600 operations. To narrow workload differences I also compared flips with 1,800–2,400 operations and 50–65 segments. The table gives medians for that subset. Each row comes from a different live command stream.

| Trial | Resolver / scan threads | Flips in subset | Memory setup elapsed (ms) | Initial walk elapsed (ms) | Total renderer thread CPU (ms) |
|---|---:|---:|---:|---:|---:|
| split-1 | 4 / 12 | 156 | 43.323 | 50.835 | 83.858 |
| split86-1 | 8 / 6 | 80 | 47.620 | 42.315 | 104.234 |
| drain-1 | 4 / 12 with modified scan pool | 81 | 36.720 | 49.726 | 86.395 |

[All medians and subset counts](../../../data/benchmarks/gmankab/2026-12-15-kyty-resolve.csv). Memory setup includes CPU write tracking, read setup and segment bookkeeping. Elapsed time includes waits. CPU time covers the renderer thread alone. The medians cannot be added to reconstruct frame time.

## Linux write tracker checks

The experimental pool stopped waiting for workers that had yet to join after the caller exhausted the queue. I compared it with [Kyty cc30493d5](https://git.disroot.org/flo/kyty/commit/cc30493d5bd46942f0da94cc418c7bcfe1abe700). Debug and release each passed 26 Linux write tests. The release collection benchmark rotated ranges in an 8 GiB mapping over 400 rounds per process. Both versions returned the same range counts and digests at each size.

| Extents | Processes at once | Runs per version | Baseline median (µs) | Modified median (µs) | Baseline p90 (µs) | Modified p90 (µs) |
|---:|---:|---:|---:|---:|---:|---:|
| 80 | 1 | 4 | 228.1 | 227.3 | 285.4 | 284.1 |
| 1,200 | 1 | 4 | 420.5 | 425.4 | 544.3 | 556.7 |
| 5,000 | 1 | 4 | 820.0 | 800.8 | 1239.6 | 1230.7 |
| 1,200 | 2 | 8 | 439.9 | 438.7 | 560.8 | 568.4 |

Each column summarizes the per-process statistic by its median. A separate live-range test with 375 MiB armed across 1,200 islands reported all 1,200 written pages in every shadow comparison. Across eight runs per version, median collection cost was 165.5 µs before and 165.8 µs after.

I kept the pool change local. The shorter memory setup in one live run did not translate into a repeatable improvement under controlled loads.

## Follow-up on shader preparation

I compared the [grouped dependency walk](https://git.disroot.org/gmanka/kyty/commit/c104545e004e012e387394a0e814ccecadfdc30c) with [Fx hashing for shader IDs](https://git.disroot.org/gmanka/kyty/commit/f33d5af5cb7649b321c15bbf6d3e61daee9bd5c2) from [Kyty #806](https://git.disroot.org/flo/kyty/pulls/806). The grouped input words and the set of words feeding stores matched exactly for all 5,051 module records from the split-1 shader cache.

The Linux native CPU harness loaded the SPIR-V into memory before timing. For each group, it ran the original, modified, modified and original scans in order on one thread using an optimized Rust build. Each cell lists elapsed seconds for the two passes. Other compilation and test work overlapped part of the benchmark, so treat small differences cautiously.

| Pointer conversions per module | Modules | Original (s) | Fx (s) |
|---|---:|---:|---:|
| 0 | 2,767 | 1.798, 1.798 | 1.488, 1.480 |
| 1 | 86 | 0.241, 0.241 | 0.184, 0.182 |
| 2 or more | 2,198 | 39.318, 33.815 | 24.890, 24.937 |

Modules with at least two conversions dominate the scan cost. Skipping analysis for every module without a conversion could save at most the first row’s time in this test. It would leave most of the work in place.

### Live null recording with Fx hashing

The hash-1 run kept the split-1 settings and used the original scan pool. The first heavy flip (10,908) had 24,074 operations and took 26.50 seconds of renderer CPU, including 22.86 seconds preparing recipes. The recorder resumed and completed 147 heavy flips before the 255-second timeout. Of 335,092 operations, it recorded 244,981 and refused 90,111. All 95 indirect consumers with missing producer writes were refused.

> **Correction.** The original breakdown could omit the pixel shader because it used the wrong module slot. The total refusal counts still apply. See the [corrected image-table analysis](2026-12-15-kyty-heap.md) before interpreting the categories below.

The largest remaining category was 89,187 operations reading pointers from flattened shader resource tables. Of those, 44,023 had no identifiable constant adjacent word pair, 35,792 had other values, 9,239 had zero pairs and 133 had slot placeholders. These are diagnostic categories. They cannot establish that an address is valid for GPU execution.

Median renderer CPU was 81.75 ms. Only three flips met the earlier size filter, compared with 156 in split-1. The live streams differ too much to infer a speedup. The GPU and storage monitors logged no incidents. We have no rendered gameplay FPS from this run.

Separately, [Kyty #807](https://git.disroot.org/flo/kyty/pulls/807) addresses a panic when a live shader becomes available after an earlier cache miss. I reproduced the panic with the lookup method and simulated sources. The patched method cached the result and reused it. All 180 library tests on the upstream base with this fix passed. The live recording did not reproduce that panic.
