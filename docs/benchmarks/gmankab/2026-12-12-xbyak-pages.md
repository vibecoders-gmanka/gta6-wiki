# December 12, 2026 · Xbyak and 4 KiB page comparisons on a Xeon

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Linux 7.3.3, Xeon E5-2670 v3, 48 GiB DDR4. This was a Linux native CPU microbenchmark. It used no game code or GPU work.

**Result** I found no consistent reason to replace `memcmp` with the AVX2 implementation I tried. The handwritten routine was slower in all six smaller tests. On the larger working set the median difference ranged from 3.3% faster to 2.3% slower. This says nothing about frame rate or whether a particular shader resource lookup can benefit from generating code at runtime.

## Why test this?

[Kyty](https://git.disroot.org/gmanka/kyty/src/commit/d21b8593e6f8471eb1befe073757b4887c44903f/kyty/src/graphics/shader/recompiler/ir/passes/SrtWalker.cpp) and [AnyPS5](https://github.com/simnJS/AnyPS5/blob/37c9239f7e0a7cb94278ae897f4c5322ef74d57f/core/kyty/graphics/shader/recompiler/ir/passes/SrtWalker.cpp) already use [Xbyak](https://github.com/herumi/xbyak) to generate CPU code for looking up shader resources. [AnyPS5 #965](https://github.com/simnJS/AnyPS5/pull/965) also pools the space used by that code. I used their Xbyak revision `44a72f369268f7d552650891b296693e91db86bb` to compare three implementations of a small, well-defined operation.

A 4 KiB page is the CPU unit in the [mirror experiment](2026-12-12-kyty-guest-mirror.md). This test compares two copies directly. The actual mirror keeps hashes and has different memory requirements.

## Median nanoseconds per page

Each working set has two arrays of the size shown. Lower values are faster.

| Clang target | Per array | Difference | `memcmp` | C++ reduction | Xbyak AVX2 |
| --- | ---: | --- | ---: | ---: | ---: |
| x86-64-v3 | 256 KiB | None | 251.5 | 262.7 | 262.8 |
| x86-64-v3 | 256 KiB | Random byte | 148.9 | 264.1 | 169.1 |
| x86-64-v3 | 256 KiB | Last byte | 256.2 | 267.4 | 275.3 |
| x86-64-v3 | 32 MiB | None | 724.3 | 716.4 | 711.9 |
| x86-64-v3 | 32 MiB | Random byte | 459.7 | 702.0 | 462.3 |
| x86-64-v3 | 32 MiB | Last byte | 707.1 | 691.1 | 707.6 |
| Haswell | 256 KiB | None | 255.6 | 264.6 | 268.1 |
| Haswell | 256 KiB | Random byte | 145.2 | 258.7 | 162.8 |
| Haswell | 256 KiB | Last byte | 256.5 | 259.9 | 267.2 |
| Haswell | 32 MiB | None | 755.1 | 744.6 | 730.4 |
| Haswell | 32 MiB | Random byte | 475.6 | 715.7 | 471.7 |
| Haswell | 32 MiB | Last byte | 751.6 | 735.1 | 769.1 |

## Method

I built the same C++20 harness with Clang 23.1.6 at `-O3` for each target. The Xbyak function compared 128 bytes per iteration in four AVX2 vectors and stopped on the first differing group. The C++ reduction accumulated all differences over the whole page. The emitted AVX2 routine was the same for both compiler targets.

The first harness exited before producing any timings because I used the wrong initialization method for a fixed buffer. I corrected the harness, then checked identical pages and a one-bit difference in each possible byte position at four starting offsets. All three functions passed all 16,388 cases in every measured process.

I pinned each process to logical CPU 2 and ran four processes per target, one at a time. I used a fixed random seed, shuffled page order and shuffled the order of the three functions within each trial. Each trial made 8,192 comparisons. I discarded one warm-up per case, leaving 15 trials per process and **60 observations per cell**. Code generation was timed separately. The [measurements](../../../data/benchmarks/gmankab/2026-12-12-xbyak-pages.csv) repeat the process’s initialization time in `init_ns` for each row.
