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
