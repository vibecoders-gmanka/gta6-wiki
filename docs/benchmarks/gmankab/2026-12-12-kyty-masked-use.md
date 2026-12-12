# December 12, 2026 · Kyty shader compiler time and memory use

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Linux 7.3.3, Xeon E5-2670 v3, 48 GiB DDR4, Radeon RX 6800 16 GiB and RADV 26.2.8. I ran these Linux native tests offline with Clang 23.1.6. The shader store came from the PS5 renderer. The timed runs use only the CPU.

**Result** The combined patch cut median paired elapsed time by 9.17% with one worker and 6.80% with four in a 40-module test. It produced the same SPIR-V and resource plans. Median peak process memory went from 711.5 to 713.9 MiB. I submitted [Kyty #729](https://git.disroot.org/flo/kyty/pulls/729). I have no in-game FPS measurement for this change.

## Why this pass

In the [cinematic CPU profile](2026-12-12-kyty-queued-copies.md), 405 samples fell in masked-use lookup. Earlier [CPU tuning and profile-guided optimization](2026-12-12-kyty-pgo.md) had no consistent benefit. I changed how Kyty stores its answers when checking which shader lanes can observe a value. The game executable stayed unchanged.

- [Baseline](https://git.disroot.org/flo/kyty/commit/75b66b48b7de7e44144e768136ef79bf34318eef) hashes the instruction and condition again when the analysis finishes a step.
- [Reuse](https://git.disroot.org/gmanka/kyty/commit/8dc70ec7442fa93680aa66f69c5da60500aba8db) saves a reference to the answer when entering that step. The map never erases elements during the analysis.
- [Both](https://git.disroot.org/gmanka/kyty/commit/246b2831a9c0e3bec5d5bcd9819e00d6a99e2eb0) also allocates the map entries together and releases their memory at the end of each analysis round. Old bucket arrays can remain allocated until the round ends.

## Six groups of three runs

Every group contains one process per build. I used all six possible build orders and kept all groups. I warmed each build once before measurement. Times below are medians. Each percentage is the median of the changes from baseline within individual groups. A negative value means less time.

| Workers | Build | Time inside pass, ms | Paired change | Elapsed, s | Paired change |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | Baseline | 1001.210 | | 4.095 | |
| 1 | Reuse | 989.157 | -3.86% | 4.160 | +0.32% |
| 1 | Both | 697.933 | -30.94% | 3.755 | -9.17% |
| 4 | Baseline | 1604.395 | | 1.705 | |
| 4 | Reuse | 1547.670 | -3.53% | 1.705 | +1.20% |
| 4 | Both | 1105.526 | -30.68% | 1.570 | -6.80% |

Both patches together improved elapsed time in 6 of 6 serial runs and 5 of 6 parallel runs. The slowest relative parallel result was 4.12% slower. Disk writeback from the build was settling during the first group. Omitting that group changes the median paired elapsed-time differences to -8.40% and -6.98% respectively.

Median peak RSS for baseline, reuse and both was 711.5, 712.2 and 713.9 MiB. I measured peak RSS for the entire process with GNU time. This includes the shader store and both worker configurations. It cannot establish the worst-case memory cost on larger shaders.

The [measurements](../../../data/benchmarks/gmankab/2026-12-12-kyty-masked-use.csv) also include an earlier four-pair comparison of baseline and reuse. Median paired pass time changed by -3.55% with one worker and -4.19% with four. Those rows have group `pair` and no RSS reading. The table uses group `trio` only. Each pair of serial and parallel rows shares a process and its peak RSS.

## Method

I rebuilt `ExecSelectElimination.cpp` with the release flags from Ninja, including `-O3 -march=x86-64-v3`. The rebuilt baseline object was byte-identical to the library input. I checked the link maps for the selected object. A test-only timer measured each call to `EliminateExecSelects` with a steady clock. I summed the intervals over workers. Elapsed time comes from the store test and includes the rest of the compilation and comparisons.

I used the [same offline store](2026-12-12-kyty-compiler.md) with 3,347 candidates and shader variant `sw40`. Each process selected 40 modules starting at index zero with stride 83. It ran serially first, then used four workers. The parallel stage repeats emission for every fourth module, giving 50 calls. Compare builds within the same worker count. The underlying store test was run with the following settings.

```sh
KYTY_SHADER_WALK_LIMIT=262144 PSVI_STATE_FROZEN=1 \
  taskset -c 0-7 ./kyty_shader_capi_test store "$CACHE_DIR" 40 4
```

## Correctness

All 2,340 measured calls across the preliminary and three-build comparisons agreed on nested folds, masked uses and bitcast round trips for the same work. For the parallel stage I compared the set of counter triples with multiplicities because completion order varies. Every tested module and plan matched its stored counterpart.

I ran a separate 120-module sample once per build without the timer. All three builds matched 120 of 120 modules and plans, with one and four workers. All six shader C API checks passed. The workspace check and test build passed. Seven renderer decision snapshot checks passed with the existing shader bundle. The C API tests and the offline store comparisons directly exercised the patched C++ object.

## Linux native renderer build

I rebuilt the release `psvi-ffi` library with [both commits](https://git.disroot.org/gmanka/kyty/commit/246b2831a9c0e3bec5d5bcd9819e00d6a99e2eb0). Among the 152 static archive members, only `ExecSelectElimination.cpp.o` changed. I compared it byte for byte with the tested object. REA confirmed the linked renderer imports the C++ monotonic memory resource and uses the same five shared libraries as the previous local build.

The new `libpsvi_ffi.so` has SHA-256 `09ea84e287152f13e8bc48b1dce317e28ae334fd109e0b31f4885d15eeaa8389`. Both libraries reported ABI 8 and exported the same 31 `psvi_ffi_` functions. With an empty synthetic host, each observer processed eight flip events, dropped none and shut down with an empty queue. There were no draw commands and zero rendered frames. This verifies loading and event handling only. The game was not launched with this build.
