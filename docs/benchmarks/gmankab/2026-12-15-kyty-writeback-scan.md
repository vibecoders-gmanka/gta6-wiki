# December 15, 2026 · Kyty writeback comparisons

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Linux 7.3.8, Xeon E5-2670 v3, 48 GiB DDR4 and Radeon RX 6800 16 GiB with RADV 26.2.8.

**Decision** I kept the change local on `contrib/psvi-dense-writeback`. It ran slower when tested first. The timing probe stayed on `test/psvi-writeback-pair`.

## Why

Kyty compares GPU results with guest memory to decide which bytes to write back. Once the next difference is within 63 bytes, every byte in between will be included. Checking every intervening word costs CPU time on dense updates.

## Change

Check bytes 56 through 63 ahead of the last difference. If that word differs, move to its last changed byte. Otherwise use the existing forward scan. The short tail also takes the original path. A new test compares the runs with the byte loop across eight alignments, distances of 55 through 65 and truncated tails.

## Checks

On upstream cc30493d5 the psvi-ffi library tests passed (402 passed, five ignored), as did cargo check --workspace. A separate CPU test compared every one- and two-byte change through length 192 and 8,192 generated cases against the original implementation.

For the Linux native PS5 run I applied the same patch to the v1 renderer used for [the guard-order report](https://github.com/vibecoders-gmanka/gta6-wiki/blob/6464425bba4132b49eee623daaa06d980cced718/docs/benchmarks/gmankab/2026-12-15-kyty-guard-order.md), without the extra coverage and placement logs. I verified matching stable patch IDs. A local probe compared both outputs on every call, alternated order by call number, and returned the original runs. No mismatch was logged.

These are summed comparison times on pieces of at least 4 KiB after the first renderer report with at least 500 GPU-dependent operations. All timing lines parsed. The [aggregate data](../../../data/benchmarks/gmankab/2026-12-15-kyty-writeback-scan.csv) include five earlier calls.

| First scan | Pairs | Original | Candidate | Change in time |
| --- | ---: | ---: | ---: | ---: |
| baseline | 4,178 | 803.04 ms | 719.51 ms | -10.40% |
| candidate | 4,162 | 738.76 ms | 753.24 ms | +1.96% |

Across 8,340 matched calls (7.49 GiB of input per implementation), time changed from 1541.81 to 1472.74 ms (-4.48%). Cache state and scheduling affect timings. The probe runs both paths and excludes actual guest writes from these timings. This measures the comparison function only. Open-world FPS remains unmeasured.

## Frame requests and synthetic data

The run reached the 465-second cutoff. GPU and storage monitors stayed clear and the read-only package view detached. Complete renderer intervals from 234.3 to 435.0 seconds covered 8,136 pairs and 220 frame requests. The difference in summed comparison times was 68.33 ms, or 0.31 ms per request.

The [synthetic timings](../../../data/benchmarks/gmankab/2026-12-15-kyty-writeback-scan-synthetic.csv) used Rust 1.100.1 at optimization level 3 on logical CPU 4. I alternated order for 12 rounds and excluded the first two from medians. For a fully changed 16 MiB buffer the median fell from 6.89 to 3.44 ms. With one change per 4 KiB it rose from 2.94 to 3.06 ms.
