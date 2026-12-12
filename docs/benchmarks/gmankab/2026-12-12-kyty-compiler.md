# December 12, 2026 · Rebuilding Kyty’s shader store for the active compiler

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Linux 7.3.3, Xeon E5-2670 v3, 48 GiB DDR4, Radeon RX 6800 16 GiB and RADV 26.2.8.

**Result** PSVI could save new translations with the matching shader store. I measured no improvement in the eight-minute sample and could not verify open-world gameplay. The window was almost black in the captures I checked near that checkpoint.

## Offline compiler

In [the CPU profile](2026-12-12-kyty-queued-copies.md) shader translation and validation were active during the opening cinematic. The baseline used an explicit shader store that PSVI could read but could not extend under the current code-generation settings. I used [Kyty’s Linux native Release build](https://git.disroot.org/gmanka/kyty/commit/d21b8593e6f8471eb1befe073757b4887c44903f) and its offline shader precompiler with eight workers on a private copy of the PS5 cache recipes. This step ran without starting the title.

All 3,347 modules finished translation by the 132-second report. The last progress report at 268 seconds showed 1,184 of 3,047 pipelines ready before the 270-second time limit. I then opened the output through Kyty’s read-only shader store API. It checked all 379,314,942 bytes and indexed 3,347 modules, 1,610 pipeline records and zero failure records. Stored records and pipelines ready for execution count different things.

## Live test

I used [run C](2026-12-12-kyty-guest-mirror.md) as the baseline. F used the same binary hashes and separate copies of the same save, Mesa cache and PSVI files. Both selected Continue once, used the world profile with a submit wait of 3 and left the guest mirror off. F added the rebuilt `-sw40` store, selected it explicitly and left the plain file intact.

| Startup | C, plain store | F, rebuilt store |
| --- | ---: | ---: |
| Modules read | 3,499 | 3,347 |
| Programs with plans | 3,603 | 2,378 |
| Pipelines queued for PSVI prewarm | 2,200 | 0 |
| Live shader writes enabled | No | Yes |

PSVI translated a sample of four modules again and all four matched. The new store changed the key used for cached pipelines. F started with a cold PSVI pipeline cache despite the warm files from C. The content, cache coverage and timing of the shots all differed. This run cannot isolate the speed of the translator.

| Last ten reports before eight minutes | C | F |
| --- | ---: | ---: |
| PSVI time | 395.1–446.7 s | 420.6–465.1 s |
| Elapsed | 51.6 s | 44.5 s |
| Frame requests | 28 | 31 |
| Stale / incomplete / complete | 2 / 20 / 6 | 10 / 21 / 0 |
| Window presentations | 25 | 21 |
| Presentations per second | 0.484 | 0.472 |
| Operations lowered / released | 29,041 / 87,426 | 31,047 / 113,884 |

| Cumulative at the same checkpoint | C | F |
| --- | ---: | ---: |
| Last reported guest clock hold for compilation | 158.3 s | 156.7 s |
| Live translations | 816 | 949 |
| Modules emitted | 1,316 | 1,447 |
| Translation work | 236.605 s | 285.380 s |
| Emission work | 358.987 s | 415.258 s |
| Lookup waits that timed out | 4,030 | 4,853 |

Translation, emission and lookup waits accumulate across parallel workers. Adding them would overstate elapsed time. The guest clock counter is reported periodically, so its last value can lag the checkpoint.

## By the 660-second cutoff

The opening cinematic was visible by 593 seconds in F. Scenery and lighting were incomplete. Two SPIR-V emissions failed on a reserved buffer descriptor selector. I saw neither failure in C. The difference in scene timing and cache coverage prevents attributing those failures to the rebuild.

| Last ten reports | C | F |
| --- | ---: | ---: |
| Elapsed | 51.6 s | 51.3 s |
| Window presentations | 72 | 44 |
| Presentations per second | 1.395 | 0.858 |
| Complete / requested frames | 0 / 75 | 13 / 44 |
| Cumulative guest clock hold for compilation | 200.5 s | 192.7 s |

The post-run store contained 5,051 modules. All 569,758,339 bytes passed the reader’s integrity check. This confirms that the new cache accepted writes. A successful integrity check cannot establish correct rendering. The [repeat launch](2026-12-12-kyty-warm.md) reused those modules and the pipeline caches.

The [frame intervals](../../../data/benchmarks/gmankab/2026-12-12-kyty-compiler-frames.csv) retain the last ten reports before eight minutes and at shutdown. I divided the change in the window’s presentation counter by elapsed PSVI seconds. The [translator counters](../../../data/benchmarks/gmankab/2026-12-12-kyty-compiler-xlate.csv) are cumulative at the same checkpoints. I kept the caches and captures private.
