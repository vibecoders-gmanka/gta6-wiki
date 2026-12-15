# December 15, 2026 · Kyty shader resource table compilation

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3, 48 GiB DDR4 and Radeon RX 6800 16 GiB. Linux 7.3.3 on December 12 and 7.3.8 on December 15. I used RADV 26.2.8 for the Linux native title. The compiler timings and store comparisons used the CPU only.

**Result** Pooling temporary node storage reduced time in the four-worker compiler pass in all six new pairs. The median reduction was 4.42%. Whole-stage elapsed time improved in three pairs, and process peak memory rose in all six. There is no demonstrated gameplay speedup.

## Where Xbyak fits

[Kyty uses Xbyak to generate code that reads shader resource tables](2026-12-12-kyty-xbyak.md). The compiler holds references to existing nodes as it adds new ones. A deque keeps these references valid. The [tested change](https://git.disroot.org/flo/kyty/pulls/796) gives the deque its own monotonic allocator, so blocks can be freed together after the last node is destroyed. The change leaves the generated instructions, Xbyak allocation policy and the vectors within each node alone.

## Measurements

For each pair, I ran the same frozen 24-module sample with the original and updated compiler, varying which went first. Each process ran one worker and then four. I pinned the December 15 trials to CPUs 0–7 and set `PSVI_STATE_FROZEN=1` and `KYTY_SHADER_WALK_LIMIT=262144`. I measured elapsed time in a wrapper around `CompileSrtWalker`. Each stage made 48 calls. Several calls can run concurrently, so the sum can exceed stage wall time. Peak RSS is shared by both stages of one process.

| December 15, six pairs | Stock median | Pool median | Median paired change | Pairs lower |
|---|---:|---:|---:|---:|
| One worker, summed calls | 778.94 ms | 747.88 ms | −0.84% | 3/6 |
| One worker, whole stage | 4.165 s | 4.275 s | +4.55% | 2/6 |
| Four workers, summed calls | 908.28 ms | 821.55 ms | −4.42% | 6/6 |
| Four workers, whole stage | 1.675 s | 1.615 s | −0.55% | 3/6 |
| Process peak RSS | 771,962 KiB | 794,938 KiB | +3.08% | 0/6 |

The change column is the median of the six percentages calculated within pairs. The two median time columns are calculated separately. [December 15 paired timings](../../../data/benchmarks/gmankab/2026-12-15-kyty-walker.csv).

On December 12, other CPU activity varied substantially. I compared the stock deque, a pool that also included the operand vectors, and a pool for the deque alone in all six orders. With four workers the deque-only pool reduced summed call time in all six groups, with a median reduction of 7.62%. Peak RSS rose 3.04%. I kept the vectors separate because pooling them raised peak memory further. Four more pairs using the selected implementation gave a median four-worker reduction of 9.99% in the pass, a 1.22% decrease in stage wall time and a 2.01% increase in peak RSS. [December 12 pilot and comparison data](../../../data/benchmarks/gmankab/2026-12-12-kyty-srt-walker.csv).

## Correctness checks

I checked the plans and shader outputs of 120 modules at one and four workers. Both matched. Eight resource tests with `KYTY_VERIFY_WALKER_MEMO=1` and six shader C API checks passed. The unchanged [C++ build](https://git.disroot.org/flo/kyty/commit/7608d0a8964d4dc8aa6ac66ea346eab04fd989a2) and the [Rust renderer baseline](https://git.disroot.org/flo/kyty/commit/75b66b48b7de7e44144e768136ef79bf34318eef) used the same source for this compiler pass. Only the C++ walker object changed in the linked shader library.

I compared all 3,347 rows of the offline `shc-meter` output, using four workers on the same store. The two reports were byte-identical. In each, 3,346 modules compiled and passed `spirv-val`. One compute module could not compile. The checks compared the meter’s classifications and diagnostic fields, without a byte comparison of all generated shaders. The compiler rejected a gather from a 3D image. This offline failure is distinct from a live translation still pending at its deadline. I have no evidence linking the two.
