# December 12, 2026 · Kyty queued copies and cinematic CPU profile

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Linux 7.3.3, Xeon E5-2670 v3, 48 GiB DDR4, Radeon RX 6800 16 GiB and RADV 26.2.8.

**Result** Both samples reached the opening cinematic. Each handed the window 25 images in roughly 52 seconds. I could not confirm player control or measure open-world FPS. The CPU profile during the cinematic points to shader translation and validation as places to investigate.

## Queued copy test

I reused [run C](2026-12-12-kyty-guest-mirror.md) as the baseline. C and E used the [same Linux native Release build](https://git.disroot.org/gmanka/kyty/commit/d21b8593e6f8471eb1befe073757b4887c44903f) for the PS5 version and matching executable and renderer hashes. Each run started with an independent copy of the same save, Mesa cache, shader store and 157.9 MiB Vulkan pipeline cache. Both used the world profile, a submit wait of 3, and the guest mirror feed off. Both selected Continue once and ran to the 660-second limit.

E added `PSVI_RENDER_KEEP_UNIT_PRECISE_COPIES=1`. With this option the renderer checks whether a pending copy writes into the range it needs to read. It can keep unrelated copies queued. An overlap or uncertain range still forces a submission.

| Last ten reports before eight minutes | C, default | E, check copy destinations |
| --- | ---: | ---: |
| PSVI time | 395.1–446.7 s | 395.4–448.0 s |
| Elapsed | 51.6 s | 52.6 s |
| Requested frames | 28 | 27 |
| Stale / incomplete / complete | 2 / 20 / 6 | 2 / 16 / 9 |
| Window presentations | 25 | 25 |
| Presentations per second | 0.484 | 0.475 |
| Operations lowered / released | 29,041 / 87,426 | 28,655 / 74,066 |
| Scan thread CPU per request | 547.85 ms | 463.96 ms |
| CPU spent lowering per request | 433.76 ms | 356.97 ms |
| Forced deferred submissions per request | 15.76 | 16.60 |
| Time in those submissions per request | 145.26 ms | 153.42 ms |
| Cumulative guest clock hold for compilation | 158.3 s | 162.1 s |

The images, operation counts and background activity differed. I collected CPU samples in E and staged profiling tools during the run. The difference in the presentation rate is too small to establish an improvement. The last ten reports at the end show 72 presentations in 51.6 s for C and 50 in 51.4 s for E, with **zero complete frames in both**. Faster presentation of incomplete images would still be a rendering problem.

The [interval data](../../../data/benchmarks/gmankab/2026-12-12-kyty-queued-copies.csv) includes the two windows per run. Each row ends at PSVI time `t`. The window rate is total `handoffs` divided by total `delta_s`. For per-request metrics, I multiplied each printed value by `max(flips, 1)`, summed the products and divided by total requests. An interval with zero requests can still contain work.

## Where the CPU spent time

I sampled the user-space CPU clock across the threads of the Kyty process in E. I used the executable segment mapped by the loader to distinguish game code from other anonymous mappings. The [aggregate sample counts](../../../data/benchmarks/gmankab/2026-12-12-kyty-cpu-samples.csv) separate the PSVI library, which includes the shader translator, from SPIRV-Tools.

| Phase | Duration | Samples | Game executable | PSVI | SPIRV-Tools |
| --- | ---: | ---: | ---: | ---: | ---: |
| Loading spot check | 3 s | 518 | 82.43% | 0.77% | 0.00% |
| Transition into the cinematic | 60 s | 8,787 | 40.26% | 15.75% | 6.44% |
| Visible cinematic | 55 s | 11,584 | 7.43% | 46.04% | 18.84% |

The first capture targeted 39 Hz and the other two targeted 49 Hz. The transition capture's wrapper exited with signal status 143. The decoded samples still span 59.92 seconds. The short loading check should only be read as a snapshot.

In the cinematic, the shader compiler's constant propagation pass accounted for 736 samples. Dead code elimination accounted for 406 and masked-use lookup for 405. The game executable accounted for 861 samples in total. These are shares of CPU samples across threads. They do not measure time blocked on the GPU or the effect on frame latency. The relative costs can change once gameplay starts.

A local compiler experiment produced a relocatable object from one isolated routine. The linker still needed an external helper. No rebuilt game code ran in these benchmarks. I kept the game files, intermediate code, raw profiles and captures out of the wiki.
