# December 12, 2026 · Kyty PSVI guest mirror feed during the opening cinematic

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Linux 7.3.3, Xeon E5-2670 v3, 48 GiB DDR4, Radeon RX 6800 16 GiB, RADV 26.2.8. Both runs used one Linux native Release build. I verified that the executable and renderer hashes matched.

**Result** I could not confirm player control in either 660-second run. The window presented about half an image per second in the last ten reports before the eight-minute checkpoint. Faces, scenery and lighting were incomplete. This gives no open-world FPS figure.

## What changed

I combined [Flo’s main branch](https://git.disroot.org/flo/kyty/commit/fad828e11d3192ad2bce68c3a599dcfff5be9b03) with the [experimental mirror feed](https://git.disroot.org/flo/kyty/commit/8f8859115272540641a21ee47ba62bbc11a99e95) in [the tested branch](https://git.disroot.org/gmanka/kyty/commit/d21b8593e6f8471eb1befe073757b4887c44903f). I kept both report types in the offline parser where the branches overlapped. The emulator and shader bundle were unchanged from [the previous comparison](2026-12-12-kyty-psvi-world.md).

The renderer posts CPU-written ranges to a worker. The worker reads the pages, hashes them and writes changed pages into sparse buffers. **The shaders still use the existing rendering path.** This experiment measures the expense of maintaining a second copy. It cannot measure the savings from replacing existing uploads with direct GPU reads.

Both runs used the same save, Mesa cache and 157.9 MiB Vulkan pipeline cache from run B, copied independently before launch. I selected Continue once after the screen matched. The view of the package was read-only. A brief search for cached shader files also ran on the SSD during C, so storage activity was not identical.

```sh
PSVI_ALLOW_REAL_GPU=1
PSVI_RENDER=1
PSVI_PROFILE=world
PSVI_RENDER_SUBMIT_WAIT=3
KYTY_VK_GUEST_BACKING=0
GLIBC_TUNABLES=glibc.rtld.optional_static_tls=4096
```

C left the mirror off. D added these settings.

```sh
PSVI_RENDER_GUEST_MIRROR=diff
PSVI_RENDER_GUEST_MIRROR_PLACE=gtt
PSVI_RENDER_GUEST_MIRROR_MIB=2048
```

The plain shader store supplied 3,499 modules and 3,603 program plans. The translator expected the `-sw40` variant, so PSVI read the existing store and declined to append its new translations. Both runs prewarmed 2,200 pipelines. The previous run took 105.7 s after its driver rejected a cache header. The change in renderer revision prevents attributing the entire startup difference to the cache.

## Eight-minute checkpoint

| Measurement | C, feed off | D, diff feed in system RAM |
| --- | ---: | ---: |
| Pipeline prewarm | 11.5 s | 9.2 s |
| Cumulative guest clock hold for compilation | 158.3 s | 150.1 s |
| PSVI time of last ten reports, including the preceding endpoint | 395.1–446.7 s | 406.8–455.0 s |
| Elapsed time | 51.6 s | 48.2 s |
| Frame requests | 28 | 28 |
| Stale / incomplete / complete | 2 / 20 / 6 | 4 / 15 / 9 |
| Window presentations | 25 | 24 |
| Window presentations per second | 0.48 | 0.50 |
| Scan thread CPU per request | 547.8 ms | 555.7 ms |
| Of which, lowering operations | 433.8 ms | 447.4 ms |

The two shots differed. The baseline showed two characters by a car and D showed a character against a bright background. With one run per condition there is no evidence of a repeatable speedup. Even the time the scan thread spent translating operations alone was over ten times the 33.3 ms budget for 30 FPS.

## Where the scan thread spent time

I matched the same ten reports to the `PSVI-STEPS` timings in each log. C translated 29,041 of 87,426 released operations (33.2%). D translated 40,110 of 84,594 (47.4%). Refused operations can cost time before the renderer decides to skip them.

| Time per frame request, ms | C, 33.2% translated | D, 47.4% translated |
| --- | ---: | ---: |
| Total elapsed time in lowering | 928.83 | 1,236.36 |
| Checking deferred inputs and resolving them again when needed | 289.55 | 348.96 |
| Submitting work during lowering | 135.34 | 297.39 |
| Changing frames | 121.64 | 100.06 |
| Reserving memory | 117.88 | 99.76 |
| Processing individual operations | 243.83 | 373.80 |
| Of which, preparing buffer bindings and shader data | 7.06 | 10.93 |

These [step timers](https://git.disroot.org/gmanka/kyty/src/commit/d21b8593e6f8471eb1befe073757b4887c44903f/docs/CPU-COST.md) include waits. The last row is part of processing individual operations. The rows cover selected costs and should not be summed. The CSV columns prefixed with `step_` give the original elapsed times per request.

Preparing buffer bindings alone took under 11 ms per request. The larger opportunity for a resident mirror is to avoid rereading intermediate results on the CPU when the GPU could consume them directly. The deferred input check includes several kinds of work, so its full duration cannot be counted as savings. The earlier resolve stage by itself used 35.85 ms of scan-thread CPU per request in C and 33.10 ms in D. That is already around the entire 33.3 ms frame budget.

## Why small readbacks stalled the renderer

I checked [the readback counters](../../../data/benchmarks/gmankab/2026-12-12-kyty-readback-waits.csv) for the same ten reports. When a draw needed a result still being produced on the GPU, the renderer sometimes [submitted its pending work](https://git.disroot.org/gmanka/kyty/src/commit/d21b8593e6f8471eb1befe073757b4887c44903f/crates/psvi-ffi/src/live/deferral.rs#L454) to get that result back. The table covers only these `defer_submit` calls. All values are per frame request.

| Measurement | C, 33.2% translated | D, 47.4% translated |
| --- | ---: | ---: |
| Readback calls | 15.76 | 15.54 |
| Calls that found earlier GPU work unfinished | 15.68 | 15.47 |
| Data returned, KiB | 8.63 | 11.54 |
| Total elapsed time, ms | 145.26 | 206.41 |
| Waiting for the recording thread to reach the request, ms | 48.53 | 56.48 |
| Waiting for previous GPU submissions, ms | 92.95 | 146.08 |
| Submitting and waiting for the copy itself, ms | 2.52 | 2.70 |
| Remaining work, ms | 1.26 | 1.16 |

The first two waits accounted for **97.4% in C and 98.1% in D**. The [copy timer](https://git.disroot.org/gmanka/kyty/src/commit/d21b8593e6f8471eb1befe073757b4887c44903f/crates/psvi-backend/src/render/device.rs#L4126) starts after recording the copy commands and ends when the submitted copy finishes. These waits already contribute to the elapsed times above. Reducing the bytes copied would leave most of this delay in place. The next question is which results can stay on the GPU until the CPU actually needs them.

The CSV keeps all [readback classes](https://git.disroot.org/gmanka/kyty/src/commit/d21b8593e6f8471eb1befe073757b4887c44903f/crates/psvi-backend/src/render/rb_census.rs) in the two ten-report samples, `at8` and `end`. Each row reports one class in one reporting interval. `flips` counts frame requests in that interval and repeats across its classes. Filter to one class before weighting by frame requests. The counters are rounded, so the parts can differ slightly from the total.

## First three minutes after the transition

I identified the first report with refusals and at least 500 released operations. It still contained loading frames, so I kept it in the CSV as `transition` and excluded it from these totals. I then took all complete reporting intervals ending within 180 seconds of that boundary. The intervals include black frames and shader waits.

| Measurement | C | D |
| --- | ---: | ---: |
| Excluded transition report, requests / window presentations | 54 / 53 | 138 / 137 |
| PSVI time covered | 184.2–360.1 s | 273.3–451.4 s |
| Elapsed time | 175.9 s | 178.1 s |
| Frame requests | 110 | 68 |
| Stale / incomplete / complete | 13 / 89 / 8 | 13 / 42 / 13 |
| Window presentations | 97 | 54 |
| Lowered / released operations | 79,184 / 297,170 | 95,056 / 261,390 |
| Refused operations | 217,932 | 164,659 |
| Skipped for compilation or a skipped input | 54 | 1,675 |

## Mirror cost

During the ten-report sample, D read **36.49 MiB** and wrote **32.25 MiB** per request. The mirror worker used 56.97 ms of CPU and was busy for 59.58 ms per request, including 44.74 ms of wall time committing blocks. Posting the work took 0.025 ms. These costs overlap the renderer and cannot be added to its frame time.

The first report at the 2,048 MiB cap ended at PSVI time 505.5 s. Across that report and the following 25, the mirror reported about 2,880 MiB of updates, read 1,912 MiB and wrote 1,597 MiB. It dropped approximately **248,000 page updates** under the cap. The same page can appear more than once. The counters showed no unreadable pages, store errors or device-local allocation for the mirror. After the initial capped report, the worker used 9.35 ms of CPU per request while dropping part of the workload.

## End of each run

The guest clock was held for a cumulative 200.5 s in C and 240.3 s in D while queues waited for compiles. Both runs continued to release rendering operations, but missing inputs kept later work from rendering. In the final ten reports C presented 72 images in 51.6 s and D presented 12 in 49.5 s. **Neither interval had a complete buffer.** No logged GPU reset or storage error occurred. Both scopes exited and both read-only views unmounted.

## Follow-up on the memory cap

I found that a write spanning a resident block and a hole could leave the resident block stale. In a [host test](https://git.disroot.org/gmanka/kyty/commit/bdb50fe4250c4938d931ef18c88307fdb13d1948) with a 128 KiB cap the original code dropped all 50 reported pages. After the change, both feed modes updated the 32 pages that already had memory and dropped the remaining 18. The live counters above cannot tell how many drops shared a run with resident pages.

The [combined test branch](https://git.disroot.org/gmanka/kyty/commit/250b2f14a5857f6fdc293a8f21d3b0e04aa27ef4) passed 171 library tests. I ran its opt-in test three times separately on the RX 6800. A second update extended one page beyond the cap. All 24 Vulkan readbacks returned the expected bytes, with synchronization validation enabled and no validation errors. This synthetic test checks the binding and the updated bytes. I did not use the changes for the timed runs.

## How to read the data

[The per-report CSV](../../../data/benchmarks/gmankab/2026-12-12-kyty-guest-mirror.csv) contains the mixed transition, intervals up to the eight-minute checkpoint and the remaining intervals. Each row ends at `t` in PSVI seconds. `window_delta` is the change in the window’s cumulative `images_presented` counter. It counts presentations and does not establish that the image was complete or unique. Complete buffers equal frame requests less stale, incomplete, unrendered and unknown-buffer outcomes.

I paired each stream of reports by order and checked its printed time. I kept consecutive timestamps that rounded to the same tenth of a second. To aggregate the per-request timings and amounts, I multiplied each reported value by `max(flips, 1)`, summed those products and divided by total requests. A report with zero flips can still include work. Memory sizes and interval maxima are point readings. The `feed_` columns are blank for C. The counters are rounded at the source.

[The independent GPU readback tests](2026-12-12-kyty-mirror-readback.md) used synthetic pages. No local correctness patches from those tests were present in these two live runs.
