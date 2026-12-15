# December 15, 2026 · Kyty v2 shader preparation and indirect commands

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Linux 7.3.8, Xeon E5-2670 v3, 48 GiB DDR4. Linux native Kyty with a saved Radeon RX 6800 device profile.

The [previous GPU run](2026-12-15-kyty-writer-inputs.md) ended in a desktop reset. I wanted to find out how often [Kyty #805](https://git.disroot.org/flo/kyty/pulls/805) would reject an indirect command because the renderer had refused an earlier command that should have written its arguments. The local street traces lacked the accompanying memory snapshot, so I tested live input instead.

## What the test measures

The v2 null backend records commands without executing them. The emulator had no access to the Radeon. There is no rendered image to identify the scene, and the flip counters cannot measure gameplay FPS. I sent Continue after flip 7,193, using the timing of an earlier visual run. I counted a completed flip with at least 600 operations as heavy. The threshold separates lightweight loading work from larger command batches and cannot establish that the player has control.

The [renderer](https://git.disroot.org/flo/kyty/pulls/805) was built at `2ae487255` in release mode. All runs used `PSVI_CORE=v2`, `PSVI_RENDER_DEVICE=null`, the same device facts, `PSVI_V2_RECORD=1` and `PSVI_V2_REFUSED_READS=1`. The check column corresponds to `PSVI_V2_INDIRECT_TAINT`.

| Host and store | Check | Completed flips | Most ops in a completed flip | Elapsed | Outcome |
|---|---|---:|---:|---:|---|
| Earlier host, frozen default directory | Off | 11,999 | 69 | 204 s | Exit 65 |
| Earlier host, fresh v2 cache | Off | 10,596 | 69 | 184 s | Exit 65 |
| Rebuilt host, prebuilt plans | Off | 9,897 | 33 | 270 s | Timed out |
| Rebuilt host, prebuilt plans | On | 9,879 | 70 | 179 s | Exit 65 |

The first two runs used [host 7608d0a89](https://git.disroot.org/flo/kyty/src/commit/7608d0a8964d4dc8aa6ac66ea346eab04fd989a2). The host set aside the 569,758,339-byte shader file because it came from a different build. The renderer reported 2,378 programs. A fresh v2 cache started building plans on demand. It was still incomplete when the run stopped. A C++ build ran concurrently with the fresh-cache trial, so elapsed times cannot isolate the cache cost.

For the last two runs I rebuilt the host with the Linux mapping changes from [upstream](https://git.disroot.org/flo/kyty/src/commit/cc30493d5bd46942f0da94cc418c7bcfe1abe700) and put the seeded store in a separate directory. The offline walk-cache builder lowered all 3,368 plans in 28.2 seconds on six threads. Both runs loaded 3,368 programs and 92 cached call programs. The two runs used identical host, renderer and walk-cache hashes.

## Where progress stopped

In all four trials the last completed flip contained a single recorded operation. None of the completed flips reported an indirect read from a refused producer. The three exit-65 reports share the fault location described in [Kyty #141](https://git.disroot.org/flo/kyty/issues/141). Groups of threads had waited 30.8 to 32.2 seconds. That is consistent with a watchdog timeout, but the logs do not establish which work held up the next flip. The timed-out run also stopped advancing. No GPU or storage guard fired.

These trials cannot establish whether #805 prevents a GPU timeout. The check needs a frame with affected indirect commands. The comparison also says nothing about XMem performance.

## Heavy flips with live shader translation disabled

I kept the rebuilt host and the prebuilt plans and set `PSVI_RESOLVE_LIVE_TRANSLATE=0`. Both 245-second trials advanced into heavy work. The [counts](../../../data/benchmarks/gmankab/2026-12-15-kyty-indirect.csv) cover only completed heavy flips. Each row is a separate live run. Differences in frame content and count prevent a direct speed comparison.

| Check | Heavy flips | Ops recorded / total | Missing module refusals | Affected indirect ops | Of those, recorded | Rejected by #805 |
|---|---:|---:|---:|---:|---:|---:|
| Off | 232 | 68,674 / 426,849 | 306,981 | 115,045 | 3,680 | 0 |
| On | 301 | 61,442 / 555,275 | 406,818 | 155,417 | 0 | 14,925 |

An affected operation reads indirect arguments from a guest range whose last writer in that frame was refused. Many affected operations already fail for another reason. The check rejected 14,925 operations explicitly and the diagnostic counted zero affected operations recorded with it on. This is evidence for the recorder check under heavy shader loss. It does not show that all argument buffers are valid, especially when a recorded writer consumed stale inputs.

Median CPU time reported by `PSVI-V2-FLIP us.total` was 51.01 ms off and 49.56 ms on. The 95th percentiles were 78.32 and 85.09 ms, respectively. These timings exclude actual GPU execution and presentation. Missing modules alone accounted for more than 70% of operations in each run.

I then restored live translation with the check on, setting both `PSVI_RESOLVE_PROGRAM_WAIT_MS` and `PSVI_RESOLVE_LIVE_INLINE_MS` to zero. The 255-second trial stopped advancing after flip 10,208. The largest completed flip contained 159 operations. Removing those waits did not reproduce the progress seen with translation disabled. No GPU or storage guard fired in these three trials.

## Live translation after sharing shader dependency walks

**Run by** [@gmankab](https://github.com/gmankab) on the same Linux native CPU setup. These follow-up runs kept live translation enabled and both wait budgets at zero. The recorder still ran on the null backend. [Kyty #806](https://git.disroot.org/flo/kyty/pulls/806) changes how the renderer finds the shader resource table (SRT) words that feed device addresses.

In the profiled run before the change, the last completed flip was 9,913. The busy renderer thread repeatedly walked shader dependencies and hashed node IDs. A first attempt kept the old walk for modules that filled the eight-word list. It completed five heavy flips, with 56.14 seconds in recipe preparation on the first. Sharing the walks in both directions preserves first use and duplicate overflow even for those large modules. I checked the result against the original per-pointer algorithm on 2,500 generated graphs, including 1,877 with overflow.

| 255-second live trial | Heavy flips | Recorded / total ops | First heavy recipe time | Median CPU time | 95th percentile |
|---|---:|---:|---:|---:|---:|
| #806 first commit, without #805 | 274 | 414,031 / 622,594 | 8.02 s | 77.28 ms | 558.42 ms |
| #806 both commits, with #805 | 186 | 309,323 / 471,898 | 7.75 s | 79.70 ms | 584.89 ms |

The [counts](../../../data/benchmarks/gmankab/2026-12-15-kyty-srt.csv) cover completed flips with at least 600 operations. The two trials saw different command streams and used different revisions. Their timing difference cannot isolate the cost of #805. Neither trial triggered a GPU or storage guard.

With #805, the recorder accepted zero of the 8,350 indirect consumers with refused producers. The check itself rejected 3,522. Other checks already rejected the rest. Without #805, 4,888 of 11,690 affected consumers reached the recorder.

The main remaining refusal was `v2-lower-srt-pointer`, accounting for 158,596 of 162,575 refusals in the combined run. Only 47 were `no-module` and 392 were `v2-pipe-no-module`. The median CPU time alone exceeded the 33.3 ms budget for 30 FPS. These trials do not establish visual correctness, open-world controls, GPU stability or gameplay FPS.

## How many refused pointers use the page-table helper?

**Run by** [@gmankab](https://github.com/gmankab) on the same Fedora Linux 45 host and Linux native null recorder. Both 255-second trials used #805 and #806, live translation and the prebuilt plans. The two local probes on `test/psvi-srt-helper` cannot change Vulkan recording. I used [upstream's page-table classification](https://git.disroot.org/flo/kyty/commit/bae9a21e0b0683bb281c96a232ed3b41eea2216e) as a starting point. A page-table read anywhere in the dependency graph could also occur alongside a raw pointer. I looked specifically for a direct call returning zero on a miss or a page entry plus a masked offset.

- **helper** required all conversions in the module to consume a recognized helper result.
- **helper2** allowed other conversions only when their dependency graph did not reach the flattened SRT and the helper group did. Both probes kept the refusal for pointers flagged as written through.

> **Correction.** The original breakdown could omit the pixel shader because it used the wrong module slot. The total refusal counts still apply. See the [corrected image-table analysis](2026-12-15-kyty-heap.md) before interpreting the categories below.

| Heavy-flip results | helper | helper2 |
|---|---:|---:|
| Completed heavy flips | 212 | 236 |
| Checks passing the helper rule | 22,246 | 22,725 |
| SRT refusals remaining | 107,489 | 124,280 |
| Slot placeholders | 55 | 140 |
| Zero address pairs | 12,349 | 10,747 |
| Other address pairs | 49,391 | 45,234 |
| No constant adjacent pair identified | 45,694 | 68,159 |
| Median CPU time | 71.31 ms | 74.02 ms |
| 95th percentile CPU time | 218.59 ms | 423.85 ms |

The four categories partition the remaining SRT refusals. All were classified as loads. Checks include revalidation and may still fail at a later stage. The [operation counts](../../../data/benchmarks/gmankab/2026-12-15-kyty-helper.csv) show no affected indirect consumers recorded. Different command streams prevent a speed comparison. Neither probe establishes that device addresses, descriptor contents or GPU execution are correct.

In **helper2**, the median `us.resolve` was 40.48 ms, including initial resolution and revalidation work. Recording took 13.95 ms and recipe preparation took 5.21 ms at the median. The stage medians are independent. Resolution alone exceeded 33.3 ms on this workload, before GPU execution. The next profiling question is how much of that time goes to repeated resolution.
