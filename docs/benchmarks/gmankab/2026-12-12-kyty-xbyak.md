# December 12, 2026 · Xbyak and Kyty’s shader resource tables

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Linux 7.3.3, Xeon E5-2670 v3, 48 GiB DDR4, Radeon RX 6800 16 GiB and RADV 26.2.8.

**Finding** In the opening cinematic, 72 of 11,584 CPU samples (0.62%) landed in functions whose demangled names contained `Xbyak::`. Counting those and functions mentioning Kyty’s `WalkerCompiler::` together gave 388 distinct samples (3.35%). Most of the samples in this group were in Kyty’s compiler.

[Herumi’s Xbyak](https://github.com/herumi/xbyak) lets C++ programs emit x86 instructions at runtime. The Linux native renderer already uses it to generate code that walks shader resource tables. The counts give a reason to profile how Kyty builds those walks before changing the assembly it emits.

## CPU samples by phase

I reanalyzed two captures from [run E](2026-12-12-kyty-queued-copies.md) with the [same renderer build](https://git.disroot.org/gmanka/kyty/commit/d21b8593e6f8471eb1befe073757b4887c44903f). Both sampled the user CPU clock across Kyty threads at a target of 49 Hz. This run predates the [masked-use compiler changes](2026-12-12-kyty-masked-use.md).

| Phase | Seconds | All samples | Game executable | Renderer | Xbyak | WalkerCompiler | Either, counted once |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Transition | 60 | 8,787 | 3,538 | 1,384 | 0 | 0 | 0 |
| Opening cinematic | 55 | 11,584 | 861 | 5,333 | 72 | 319 | 388 |

Three samples matched both name filters. The renderer includes both groups. Among the 319 samples matching `WalkerCompiler::`, 198 matched `WalkerCompiler::Compile(` and 82 matched `WalkerCompiler::Evaluate(`. The cinematic also had 2,183 samples in SPIRV-Tools. The game executable’s share changed from 40.26% during the transition to 7.43% in the cinematic. The workload matters when choosing what to optimize.

## How I checked the counts

I matched the ELF build IDs of the executable and renderer to both recordings. I used each executable mapping and its ELF code segment to translate sampled instruction pointers, then matched them against the renderer’s symbol ranges and the executable’s link map. I counted a sampled instruction once per group even where multiple symbol ranges overlapped. See the [aggregate counts](../../../data/benchmarks/gmankab/2026-12-12-kyty-xbyak.csv) and [original sample totals](../../../data/benchmarks/gmankab/2026-12-12-kyty-cpu-samples.csv).

In the cinematic, 5,328 of the 5,333 renderer samples and 458 of the 460 core samples matched named ranges. All Xbyak and WalkerCompiler matches came from the renderer. A symbol can mention Xbyak in its argument types. Inlined work can also fall under another name. I could not assign the 26 samples in other anonymous executable mappings to individual code generators.

These are samples of CPU work across threads. They cannot establish the cost of running the emitted code, time spent waiting on the GPU, an expected FPS gain or an open-world frame rate. I ran no modified game code in this experiment.
