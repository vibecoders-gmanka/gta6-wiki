# December 12, 2026 · When to read indirect dispatch sizes in Kyty

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Linux 7.3.3, Xeon E5-2670 v3, 48 GiB DDR4, Radeon RX 6800 16 GiB and RADV 26.2.8.

**Result** I kept Kyty’s default. In two samples of about 97 seconds, the default produced 74 frames counted complete and the alternative produced two. The second run presented more incomplete images. Both reached the opening cinematic with missing scenery and lighting. I could not verify player control or open-world FPS.

## Why compare the two modes?

The [repeat launch](2026-12-12-kyty-warm.md) still showed missing frames when pipeline compile skips were zero. Kyty can read the dimensions of an eligible GPU-generated compute dispatch and split it into smaller pieces. The [world profile](https://git.disroot.org/gmanka/kyty/src/commit/d21b8593e6f8471eb1befe073757b4887c44903f/crates/psvi-profile/src/lib.rs) normally learns when to do this. A missed first dispatch can leave other operations without data for several frames. Reading every eligible record trades CPU and GPU waits against those missing results.

H used the default `PSVI_RENDER_INDIRECT_READBACK=learn`. I set it to `all` in run I. In [this revision](https://git.disroot.org/gmanka/kyty/src/commit/d21b8593e6f8471eb1befe073757b4887c44903f/crates/psvi-backend/src/render/policy.rs) only the literal value `learn` enables selective readback. The startup banner lists preset values. I checked the override in the process and verified that the conditional `learn modules` counters were present only in H.

Both used the same Linux native emulator and renderer hashes, PS5 title PPSA38500, save, PSVI and Mesa caches as run G, 1280 × 720 Wayland, world profile, submit wait of 3 and the guest mirror off. Both loaded 5,051 modules and prebuilt 1,712 pipelines. Both selected Continue once and had a 465-second cutoff. The GPU work limits and abort timer were unchanged.

I enabled `PSVI_DIAG_ROOTS=1`, `PSVI_DIAG_GPUDEP_WHY=1`, `PSVI_DIAG_FLIP_WRITERS=200` and `PSVI_DIAG_FLIP_WRITERS_MIN_OPS=600` for both. These traces add work. I kept them separate from the earlier timing runs.

## Display results

| Display writer diagnostics | H, learn | I, read all eligible |
| --- | ---: | ---: |
| Traced requests | 200 | 200 |
| Successful | 78 | 3 |
| Missing display writer | 121 | 197 |
| Stale | 1 | 0 |

The [writer trace](../../../data/benchmarks/gmankab/2026-12-12-kyty-readback-writers.csv) covers the first 200 eligible requests in each run. Each had at least 600 recorded operations. Both traces reached the limit. Success means Kyty accepted the display target. A frame can still have incorrect shading or missing objects. A blank `earlier_origin` means the trace did not name an earlier cause.

Of the missing writers in H, 73 traced back to a dispatch over the loop budget and six to a reduced draw. In I, eight traced back to a dispatch over global limits and 157 to other records that Kyty zeroed. The remaining traces did not identify an earlier cause.

## Matched time windows

The timing marker was the first renderer report with at least 500 GPU-dependent operations. That mixed interval still contained loading frames, so I started at its end. The table uses subsequent reports ending in the next 100 seconds, 22 reports for each run. The marker and time limit align rendering activity, but the shots and workloads differ.

| After the transition | H, learn | I, read all eligible |
| --- | ---: | ---: |
| PSVI time | 163.3–260.1 s | 203.8–300.3 s |
| Elapsed | 96.8 s | 96.5 s |
| Frame requests | 94 | 178 |
| Window presentations | 94 | 178 |
| Presentations per second | 0.971 | 1.845 |
| Complete frames | 74 | 2 |
| Complete frames per second | 0.764 | 0.021 |
| Operations released | 132,801 | 274,011 |
| Operations lowered | 113,201 | 110,909 |
| Operations refused | 19,600 | 163,102 |
| Scan thread CPU per request | 421.37 ms | 258.72 ms |
| Time waiting for submission units per request | 204.92 ms | 51.58 ms |
| Cumulative indirect readbacks | 76 | 3,251 |
| Cumulative splits | 76 | 50 |

The [intervals](../../../data/benchmarks/gmankab/2026-12-12-kyty-readback-frames.csv) marked `first100` give the table. For rates, I divided the count by elapsed renderer seconds. For per-request timings, I weighted each reported average by `max(flips, 1)`, summed the products and divided by total requests. A zero-request interval can contain work. The last two rows show the cumulative counters at the end of each sample.

Run I requested more frames and lowered almost the same number of operations. Lower CPU time per request went along with much less completed work per request. These two runs cannot establish a CPU speedup. A disk usage scan also overlapped part of I.

## What blocked rendering

| Original refusals / downstream refusals | H, learn | I, read all eligible |
| --- | ---: | ---: |
| Over loop budget | 2 / 174,758 | 0 / 0 |
| Module previously ran too long | 222 / 233,343 | 0 / 0 |
| Draw size reduced | 1 / 9,755 | 0 / 0 |
| Over global limits | 0 / 0 | 19 / 12,505 |
| Other zeroed records | 78 / 2,539 | 130 / 191,557 |
| Invalid descriptor | 1 / 177 | 0 / 0 |
| Loop cap reached | 25 / 438 | 3 / 0 |
| Read unavailable | 1 / 7 | 0 / 0 |

The [last cumulative summaries](../../../data/benchmarks/gmankab/2026-12-12-kyty-readback-origins.csv) cover different spans. H covered 276 diagnostic frames and I covered 217. They explain failures within each run. The counts do not measure GPU time. I added same-frame, next-frame and later consequences for each reason. Kyty’s `weight` counter alone omits the later frames.

In H, Kyty stopped a shader after it ran past 700 ms. Later requests for that module accounted for 233,343 downstream refusals. Two over-budget dispatches accounted for another 174,758. Together these account for 96.9% of 421,017 downstream refusals. The shader stopped in [G](2026-12-12-kyty-warm.md) had a different identifier. The wait-related refusals began after the matched window in H.

I used [the updated parser](https://git.disroot.org/flo/kyty/pulls/727). The original parser cut off reasons inside bracketed dimensions and omitted late examples. In H the fix preserved seven distinct categories and recovered all 11 examples. I verified the totals against the renderer log.

## Early stop

H ran for 465 seconds. In I the host supervisor exited with status 143. The watchdog stopped the emulator when the host heartbeat expired, 349 seconds after launch. I could not identify who or what sent the termination signal. The kernel journal showed no GPU reset or storage error. Btrfs device error counters stayed at zero. Both 100-second samples and both 200-request traces were already recorded. The missing end of I prevents a full-duration comparison. I kept the raw logs, caches and captures private.
