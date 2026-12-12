# December 12, 2026 · Kyty frame writeback in the opening cinematic

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Linux 7.3.3, Xeon E5-2670 v3, 48 GiB DDR4, Radeon RX 6800 16 GiB and RADV 26.2.8.

**Result** Batching reduced frame writeback calls from 216.93 to 3.45 per frame request. The measured time for this work rose from 40.66 to 54.52 ms, with substantially more data requested in the second run. Different amounts of work reached the renderer, so this pair does not establish a speedup or a regression. I kept the default setting outside this experiment.

The camera did not show a repeatable response to my inputs. I could not confirm player control or record open-world FPS.

Both trials hit the planned 465-second timeout. Their GPU and storage monitors recorded no incident, and device error counters did not change. The outer shell for O ended with status 143. Its title, host and run logs all recorded the planned timeout (124). Q returned 124 through the outer shell too.

## What I ran

For both runs I used the same Linux native Kyty [executable revision](https://git.disroot.org/flo/kyty/commit/7608d0a8964d4dc8aa6ac66ea346eab04fd989a2) with the renderer from [Kyty #729](https://git.disroot.org/flo/kyty/pulls/729) at [246b2831](https://git.disroot.org/gmanka/kyty/commit/246b2831a9c0e3bec5d5bcd9819e00d6a99e2eb0). I verified the executable and renderer hashes matched between runs. REA confirmed the renderer SHA-256 from the [compiler benchmark](2026-12-12-kyty-masked-use.md). Both runs used that patch, so this comparison cannot measure the effect of the compiler change.

I used the same PS5 title, save, initial PSVI shader store, Mesa cache and 1280 × 720 Wayland window. I selected Continue and sent the virtual controller a four-second look right followed by a four-second look left, 11 seconds apart. The images showed a dark character silhouette and incomplete scenery. The image changed over time, but the camera did not reliably turn with the stick.

Both runs used `PSVI_PROFILE=world`, `PSVI_RENDER_SUBMIT_WAIT=3`, `KYTY_VK_GUEST_BACKING=0` and diagnostics for indirect writes, dependency chains, GPU-dependent operations and missing display writers. The guest mirror was off in both. See the [separate mirror experiment](2026-12-12-kyty-guest-mirror.md) for that comparison.

- **O** used the default frame writeback path.
- **Q** used the [existing batching option](https://git.disroot.org/flo/kyty/commit/8dfe3a55f6c1ac10cd5d16268e84522c529029ad) with `PSVI_RENDER_FRAME_WB_BATCH=1`. I made no other renderer configuration changes.
- **P** was an earlier attempt with batching. The process monitoring GPU and drive health stopped reporting during loading, and Kyty stopped after the watchdog timeout. The journal and drive counters showed no new GPU reset or drive error. I excluded P.

## First 100 seconds after the transition

I took the first renderer report with at least 500 GPU-dependent operations as the transition. I excluded that mixed report and took every following report ending within 100 seconds of the transition. This aligns [24 reports per run](../../../data/benchmarks/gmankab/2026-12-12-kyty-masked-use-live.csv) by workload onset. It does not align individual game frames. The timestamps have 0.1-second precision, so consecutive reports can have the same displayed time.

| Measure | O · default | Q · batched |
| --- | ---: | ---: |
| Renderer clock in seconds | 291.9–390.2 | 157.2–255.3 |
| Measured seconds | 98.3 | 98.1 |
| Frame requests | 77 | 62 |
| Complete by renderer counters | 12 | 42 |
| Incomplete | 57 | 12 |
| Stale | 8 | 8 |
| Images presented by the window | 68 | 54 |
| Complete requests per second | 0.122 | 0.428 |
| Window presentations per second | 0.692 | 0.550 |
| Operations released | 249,277 | 133,135 |
| Operations refused | 144,687 | 35,766 |
| Operations lowered | 104,590 | 97,369 |
| Indirect records zeroed | 180 | 139 |

I subtracted stale, incomplete, unrendered and unknown-buffer requests from all requests. Neither window contained an unrendered or unknown-buffer request. A complete request can still have missing scenery. The window can show partial results. I took differences of its cumulative presentation counter.

## Work per frame request

| Measurement | O · default | Q · batched |
| --- | ---: | ---: |
| Frame writeback calls | 216.93 | 3.45 |
| Frame writeback requested, KiB | 41,727.39 | 67,980.30 |
| Frame writeback total, ms | 40.66 | 54.52 |
| Writeback copy submission through fence, ms | 23.38 | 10.49 |
| CPU copy out and return, ms | 14.45 | 43.86 |
| Deferred reads after submitting work, ms | 148.23 | 199.86 |
| Of which waiting for the submission thread, ms | 53.49 | 74.16 |
| Of which waiting for preceding GPU work, ms | 88.97 | 120.66 |
| Of which the read’s own copy, ms | 4.18 | 3.29 |
| Scan thread CPU time spent lowering, ms | 502.99 | 575.10 |

For each per-request counter I multiplied each report by its request count, using one when the count was zero to undo the renderer’s normalization. I then divided the sum by the actual number of requests. Timings are rounded in the log and can overlap. Requested bytes and copied bytes differ.

In both runs the deferred reads spent more time waiting for previous work than copying data. Reducing the number of times the CPU has to wait for GPU results deserves a separate test. The [Xbyak CPU samples](2026-12-12-kyty-xbyak.md) measure a different part of the workload.

## Why later frames matter

These [cumulative counts](../../../data/benchmarks/gmankab/2026-12-12-kyty-masked-use-roots.csv) use the last `DIAG-ROOTS total` report in each full run. I used [Kyty #727](https://git.disroot.org/flo/kyty/pulls/727) at [6324006b](https://git.disroot.org/gmanka/kyty/commit/6324006b38b35156adc0c9940722e68ce9ee7765) to check the sum of refusals attributed to each reason. The renderer’s weight includes the same frame and the next. The chained count also includes subsequent frames.

| Run | Frames in report | Original refusals | Chained refusals | Largest group by chained count |
| --- | ---: | ---: | ---: | --- |
| O | 124 | 72 | 219,322 | Three indirect dispatches over the loop budget accounted for 151,918 |
| Q | 182 | 161 | 332,722 | Thirteen failed reads of earlier data accounted for 296,736 |

In O the descriptor check ranked first by weight with 9,810, ahead of the over-budget dispatches with 6,417. Including later frames reversed the order. The descriptor check accounted for 65,246 chained refusals.

In Q the renderer reported the 13 failed reads at 351.6 seconds, after the comparison window. Of their 296,736 dependent refusals, 288,877 came after the next frame. The [readback code](https://git.disroot.org/gmanka/kyty/src/commit/246b2831a9c0e3bec5d5bcd9819e00d6a99e2eb0/crates/psvi-ffi/src/live/deferral.rs#L530-L556) assigns this reason when a range classified as written earlier has no live GPU allocation covering any byte and the guest-memory read fails. The [guest reader](https://git.disroot.org/gmanka/kyty/src/commit/246b2831a9c0e3bec5d5bcd9819e00d6a99e2eb0/crates/psvi-ffi/src/live.rs#L157-L159) reports only success or failure here. This trace cannot tell us why the range was unreadable, whether batching caused the failure or how many operations would render if those reads succeeded.
