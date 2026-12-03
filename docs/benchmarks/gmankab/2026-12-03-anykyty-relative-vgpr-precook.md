# December 3, 2026 · AnyKyty relative VGPR shader compilation

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45 Toolbox with a Radeon RX 6800, Xeon E5-2670 v3, 48 GiB of DDR4 and RADV 26.2.7.

I built the exact AnyKyty PR #771 head `a59943598b02` and its parent `05bf39b7ac16`. The patch lets the shader translator reuse array values across control-flow merges when compiling M0-relative VGPR accesses. In earlier Linux runs the same PS5 title module took about 744–802 ms to compile. [AnyKyty PR and test results](https://github.com/simnJS/AnyPS5/pull/771#issuecomment-7384316436)

## Driver compilation

Each of six pairs ran AnyKyty's offline precook tool with the same two recorded PPSA38500 compute recipes, one worker and one driver job. Each arm started in a fresh process and cache directory. I alternated the order within each pair. The driver disk shader cache was disabled. None of the twelve processes restored a pipeline binary or reported an application pipeline-cache hit for either module. [Per-run measurements](../../../data/benchmarks/gmankab/2026-12-03-anykyty-relative-vgpr-precook.csv)

| Compute module | SPIR-V words, parent → PR | Median driver compile time, parent → PR | Median paired ratio (min–max) |
| --- | ---: | ---: | ---: |
| `ef21131753d5b2f4` | 101,671 → 57,500 | **657.1 → 124.1 ms** | 0.193 (0.185–0.197) |
| `34b46d9ba1a7f4a0` | 28,987 → 28,987 | 328.5 → 327.6 ms | 1.010 (0.931–1.058) |

## GPU replay and validation

Both revisions passed their relative VGPR stage fixture. The PR's same wave replay fixture passed all **12 cases** on both libraries. That includes the new case that reads the same relative register window in two loops and checks every lane. Khronos validation loaded for every replay and precook process. There were zero VUIDs, synchronization hazards or host GPU guard events. The shader-store stamps differ, so a title run with each build needs its own freshly prepared store. This offline run measured the driver compile calls for two shaders. Startup time and controllable open-world FPS remain unmeasured for the patch. [Upstream test report](https://github.com/simnJS/AnyPS5/pull/771#issuecomment-7384316436)
