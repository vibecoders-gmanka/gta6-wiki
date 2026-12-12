# December 12, 2026 · Can Kyty reuse a readback decision across launches?

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Linux 7.3.3, Xeon E5-2670 v3, 48 GiB DDR4, Radeon RX 6800 16 GiB and RADV 26.2.8.

**Result** I kept the default. Loading one previously learned shader ID worked, but Kyty completed 33 frames in 98.2 seconds with the entry and 37 in 97.5 seconds without it. Both runs showed parts of the opening cinematic with incomplete scenery. I could not verify control of the character or measure open-world FPS.

## What changed

In [the previous comparison](2026-12-12-kyty-readback.md), reading every eligible indirect dispatch produced very few complete frames. I tried a narrower change. Kyty normally learns during a run which modules need the GPU to report their dispatch dimensions. This takes time and can cost a frame on first use. I started a second run with one learned module already on the list.

- J used [the baseline renderer](https://git.disroot.org/gmanka/kyty/commit/d21b8593e6f8471eb1befe073757b4887c44903f) with an empty list.
- K used [the experimental renderer](https://git.disroot.org/gmanka/kyty/commit/6752438843c8880c0444472c4e71323b60d8826e). I set `PSVI_RENDER_INDIRECT_READBACK_SEED` to the one looping module identified in J’s detailed allowance reports. J eventually learned two modules. The reports did not name the second before the cutoff. K reported one module before its first dispatch. The renderer still obtains fresh dimensions and checks eligibility on every use.

I kept `PSVI_RENDER_INDIRECT_READBACK=learn` in both. Both ran the same Linux native Kyty executable, PS5 title PPSA38500, 1280 × 720 on Wayland, world profile, submit wait of 3, guest mirror off and unchanged GPU work limits and 700 ms abort timer. I restored the same save and warm PSVI and Mesa caches each time. Both loaded 5,051 modules, prebuilt 1,712 pipelines and selected Continue once. Each stopped at the scheduled 465 seconds. Host monitors reported no GPU or storage errors.

I used the [same diagnostic settings as H](2026-12-12-kyty-readback.md) plus `PSVI_DIAG_GUARD_ALLOW=1` on both runs. The extra diagnostics and variable time spent loading limit comparisons with earlier tests.

## First 100 seconds after loading activity changed

| After the transition | J, empty list | K, one entry |
| --- | ---: | ---: |
| PSVI time | 109.2–206.7 s | 208.1–306.3 s |
| Elapsed | 97.5 s | 98.2 s |
| Frame requests | 96 | 90 |
| Window presentations | 92 | 88 |
| Presentations per second | 0.944 | 0.896 |
| Complete frames | 37 | 33 |
| Complete frames per second | 0.379 | 0.336 |
| Operations released | 213,730 | 236,263 |
| Operations lowered | 106,213 | 114,921 |
| Operations refused | 107,517 | 121,342 |
| Scan thread CPU per request | 440.87 ms | 455.20 ms |
| Time waiting for submission units per request | 184.74 ms | 146.22 ms |
| Cumulative indirect readbacks | 38 | 52 |
| Cumulative splits | 38 | 38 |

I used the first renderer report with at least 500 GPU-dependent operations as the transition marker. I excluded that mixed interval and kept subsequent reports ending within 100 seconds. The [interval data](../../../data/benchmarks/gmankab/2026-12-12-kyty-readback-seed-frames.csv) mark these rows `first100`. J had 21 reports and K had 22. This aligns the start of heavy rendering approximately. The two runs showed different shots and processed different amounts of work.

I calculated complete frames by subtracting stale, incomplete, unrendered and unknown-buffer outcomes from requests. I divided each count by elapsed renderer seconds. For timings, I multiplied each interval average by `max(flips, 1)`, summed the products and divided by all requests. This includes work in intervals with zero requests. The last two rows are cumulative through the end of each sample, including earlier work.

There were no compilation skips in either comparison window. Three later reports in J recorded 146 operations skipped for pending pipelines and 1,903 dependent reads skipped. I kept those columns separate from refusals so the full operation totals reconcile. K had no reported skips after its marker. J had about 101 seconds more rendering time after the marker, so the late totals cover different content.

## CPU time while preparing rendering commands

Kyty measures [CPU time on the scan thread](https://git.disroot.org/gmanka/kyty/src/commit/d21b8593e6f8471eb1befe073757b4887c44903f/crates/psvi-ffi/src/cputime.rs#L5) using the Linux thread CPU clock. The `cpu_lower` column measures CPU time [inside the command preparation loop](https://git.disroot.org/gmanka/kyty/src/commit/d21b8593e6f8471eb1befe073757b4887c44903f/crates/psvi-ffi/src/live.rs). It excludes time the thread spent asleep.

| Per request in the same windows | J | K |
| --- | ---: | ---: |
| Command preparation CPU | 358.90 ms | 370.96 ms |
| Share of scan thread CPU | 81.4% | 81.5% |

At 30 FPS, the time between frames is 33.3 ms. Command preparation alone used more than ten times that much CPU time per request on one thread in this instrumented scene. Optimizing the game’s CPU instructions alone would leave this emulator work. The [Xbyak page comparison](2026-12-12-xbyak-pages.md) measured a different operation and gives no estimate of a frame rate gain here.

## First 200 eligible display requests

| Display writer diagnostics | J, empty list | K, one entry |
| --- | ---: | ---: |
| Traced requests | 200 | 200 |
| Successful | 39 | 40 |
| Missing display writer | 116 | 157 |
| Stale | 45 | 3 |

The [display trace](../../../data/benchmarks/gmankab/2026-12-12-kyty-readback-seed-writers.csv) covers requests with at least 600 recorded operations. Success means Kyty accepted the display target. It does not establish that the picture was correct. This trace and the time window above cover different requests.

Seven missing writers in J and 12 in K traced back to a dispatch over the loop budget. Another 86 failures in J and 90 in K traced to zeroed records without a more specific label. An empty `earlier_origin` means the trace named no earlier cause. The [earlier default run H](2026-12-12-kyty-readback.md) had 78 successes out of 200. One extra success in K compared with J gives little evidence of a repeatable improvement.

## Why the renderer refused work

| Original refusals / downstream refusals | J, empty list | K, one entry |
| --- | ---: | ---: |
| Over loop budget | 2 / 18,667 | 2 / 42,292 |
| Draw size reduced | 1 / 8,816 | 0 / 0 |
| Other zeroed records | 273 / 729,916 | 230 / 669,887 |
| Descriptor write | 2 / 29,881 | 0 / 0 |
| Descriptor read | 0 / 0 | 1 / 32,347 |
| Loop cap reached | 35 / 0 | 31 / 0 |
| Read unavailable | 0 / 0 | 2 / 13 |

The [last cumulative reports](../../../data/benchmarks/gmankab/2026-12-12-kyty-readback-seed-origins.csv) covered 294 diagnostic frames in J and 282 in K. I used [the updated parser](https://git.disroot.org/flo/kyty/pulls/727) and counted downstream effects in the same, next and later frames. The totals balance at 313 original refusals and 787,280 downstream refusals in J, and 266 and 744,539 in K. These counts measure how far errors propagated. They cannot tell us how much time fixing them would save.

The largest category in both reports is a zeroed record with no specific allowance label. The next useful trace is the operation that wrote the record. I kept module IDs, logs, saves and captures private.
