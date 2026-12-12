# December 12, 2026 · What wrote the oversized dispatch counts in Kyty?

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Linux 7.3.3, Xeon E5-2670 v3, 48 GiB DDR4, Radeon RX 6800 16 GiB and RADV 26.2.8.

**Finding** One compute shader was the most recent candidate writer for 199 of the first 200 indirect dispatches that Kyty zeroed. Two different shaders read those 199 records. The match is based on overlapping memory ranges. The trace cannot show whether the candidate actually wrote the bytes that the GPU read.

## Workload

Run L used [Kyty at the baseline revision](https://git.disroot.org/gmanka/kyty/commit/d21b8593e6f8471eb1befe073757b4887c44903f) and the same Linux native executable, renderer, save, warm PSVI and Mesa cache seeds and diagnostic settings as [run J](2026-12-12-kyty-readback-seed.md). I added `PSVI_DIAG_INDIRECT_WRITERS=1`. The readback list started empty. PS5 title PPSA38500 ran on Wayland at 1280 × 720 with the world profile, submit wait of 3, guest mirror off and unchanged GPU limits. Kyty loaded 5,051 modules and prebuilt 1,712 pipelines. I selected Continue once.

The run stopped at the planned 465 seconds. Both host monitors stayed clear and Btrfs device error counters were unchanged. The opening cinematic showed an outdoor scene with missing lighting. I did not verify player control or reach a measurable open-world segment.

## Where the counts came from

Kyty reads three numbers from memory to decide how much compute work to launch. When the requested work is unsafe to run, Kyty can replace the request with zero work. I grouped the first 200 detailed `INDIRECT-ZEROED` lines by the reader, candidate writer and operation that produced the candidate write.

| Reader and writer pair | Zeroed records | Candidate operations | Records with X at least 2²⁴ |
| --- | ---: | ---: | ---: |
| 1 | 1 | 1 | 0 |
| 2 | 121 | 13 | 121 |
| 3 | 78 | 13 | 78 |

Pairs 2 and 3 share one candidate writer. Y and Z were both 1 across all 200 records. Within the 26 groups for pairs 2 and 3, I found 147 successive entries one operation and 64 bytes apart. Another 26 were two operations and 128 bytes apart. The [group counts](../../../data/benchmarks/gmankab/2026-12-12-kyty-writer-groups.csv) contain only sequence statistics. Each row describes one group shape and how often it occurred. A single entry has no spacing to measure. The trace stops printing details after 200 records, which can cut a group short.

The [writer diagnostic](https://git.disroot.org/gmanka/kyty/src/commit/d21b8593e6f8471eb1befe073757b4887c44903f/crates/psvi-backend/src/render/guard_ledger.rs#L444) searches the newest 32,768 retained write marks. Either a range overlap or a write with unknown extent can match. The [last cumulative report](../../../data/benchmarks/gmankab/2026-12-12-kyty-writer-activity.csv) named a candidate in 108,196 of 108,207 queries across all command types. Of 306 zeroed dispatches, 304 named the candidate shared by pairs 2 and 3. Those totals extend past the detailed trace.

[Kyty PR #697](https://git.disroot.org/flo/kyty/pulls/697) added a way to interpret a raw buffer descriptor’s length as bytes. The [switch](https://git.disroot.org/gmanka/kyty/src/commit/d21b8593e6f8471eb1befe073757b4887c44903f/crates/psvi-resolve/src/resolve.rs#L133) was off in this run. The observed spacing alone cannot establish the descriptor type or size. Before changing the rendering path, I would compare which candidate ranges cover each record with both size calculations.

## Offline check of the writer selection

I built a [synthetic test](https://git.disroot.org/gmanka/kyty/commit/62410901ad0f40d8cb72b7c5f16760645af0cad5) of Kyty’s resolver and writer ledger on the same CPU with Fedora Rust 1.100.1. An earlier operation owns three dispatch records spaced 64 bytes apart. The next operation declares a buffer immediately before the table, with a length field of 256 and a stride of 64. I passed both size calculations explicitly to the resolver. This test ran on the CPU, with no title or graphics device.

| Buffer type | Default calculation | Raw byte calculation |
| --- | --- | --- |
| Raw, stride 64 | 16,384 bytes, newer operation | 256 bytes, original writer |
| Raw, stride 0 | 256 bytes, original writer | 256 bytes, original writer |
| Structured, stride 64 | 16,384 bytes, newer operation | 16,384 bytes, newer operation |

In all six configurations, a record inside the buffer and one crossing its end still matched the newer operation. A record beginning just beyond the widest buffer had no writer. The release tests of `psvi-backend` and `psvi-resolve` passed 648 tests and ignored seven. The synthetic case shows how a false match can occur. Run L did not record the candidate buffer’s descriptor, so its type is unknown.

## What the player could see

The [display trace](../../../data/benchmarks/gmankab/2026-12-12-kyty-writer-display.csv) covers a separate sample of 200 requests with at least 600 recorded operations. Kyty accepted 34 targets, reported 160 missing writers and marked six stale. Of the missing writers, 78 traced to zeroed records without an allowance label and 34 to a dispatch over the loop budget. The remaining 48 had no earlier cause in the trace.

I used the same [timing method as run J](2026-12-12-kyty-readback-seed.md). In the [98.9 seconds from 232.0 to 330.9 seconds](../../../data/benchmarks/gmankab/2026-12-12-kyty-writer-frames.csv), Kyty received 73 requests, presented 71 images and counted 28 complete frames. The 0.283 complete frames per second include diagnostic overhead. A complete frame can still have visual defects.

The [cumulative cause summary](../../../data/benchmarks/gmankab/2026-12-12-kyty-writer-origins.csv) covers 230 diagnostic frames. It recorded 316 initial refusals and 379,469 downstream effects. Two dispatches over their loop allowance accounted for 141,721 downstream effects. The 304 other zeroed records accounted for 237,739. A host staging limit accounted for nine. The nine loop-cap events recorded no downstream effects. Matching totals across reports do not establish a one-to-one match for every record.

I kept the raw logs, module identifiers, addresses, game data and screenshots private.
