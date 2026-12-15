# December 15, 2026 · Kyty shared texture memory and failed buffer reads

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45 Silverblue, Linux 7.3.8, Xeon E5-2670 v3, 48 GiB DDR4 and RX 6800 16 GiB. I used Linux native RADV and Lavapipe from Toolbox Mesa 26.2.8 with Vulkan synchronization validation enabled.

## Can the texture shader read a shared Linux memory bank?

[Earlier tests](2026-12-12-kyty-memfd-read.md) used a compute checksum. In [Kyty #828](https://git.disroot.org/flo/kyty/pulls/828) I pointed the v2 bank table at a coherent DMA-BUF exported from a Linux memfd. I ran the ordinary upload control and the new import case on [the same revision](https://git.disroot.org/gmanka/kyty/commit/9439d7f72acea43770cd49f705ef493de4163707). The test waits for the GPU to finish before each CPU rewrite.

| Bank path | Extra bytes in Kyty’s Vulkan suballocator | Direct texture | Second texture after promotion | Samples after CPU rewrite |
| --- | ---: | ---: | ---: | ---: |
| Lavapipe upload | 1,114,112 | 6/6 | 4/4 | 10/10 |
| RX 6800 upload | 1,114,112 | 6/6 | 4/4 | 10/10 |
| RX 6800 imported memfd | 0 | 6/6 | 4/4 | 10/10 |

I subtracted the live byte count immediately before bank creation from the count immediately afterwards. The imported mapping still occupies 1,114,112 bytes of shared system memory. The ordinary and imported paths also allocate texture images. Both produced zero for all four samples of the old placeholder. The first texture kept its descriptor element after the rewrite.

This establishes direct reads from one shared bank in the synthetic fixture. It does not establish how much of the [3.53 GiB of guest backing](2026-12-15-kyty-heap.md) can be shared during gameplay. The fixture does not exercise concurrent CPU writes, sparse holes or ownership changes while commands are in flight.

## What happens when a copy back to guest memory fails?

I withheld a bank mapping during a read and restored it for the retry. In the initial [upstream build](https://git.disroot.org/flo/kyty/commit/27d5fcde8823a316f67cd1c93034f3643454f222) the target was already marked clean. On Lavapipe 8 of 20 color and depth checks failed. Two of 11 sampling checks failed. Comparing the bank to the CPU reference mattered because the shader still matched all five samples from the stale bank.

[The fix in #829](https://git.disroot.org/flo/kyty/pulls/829) marks a copy complete only after recording it. Deferred heap reads retry by guest range so they can resolve the current image. I added a separate check that a direct read following a successful retry causes no duplicate copy.

[The patched revision](https://git.disroot.org/gmanka/kyty/commit/840fdcdca6de5fec86bb3633805d9fdddeae0799) passed 20/20 color and depth checks and 12/12 sampling checks on each backend. The CPU test also confirmed that a failure on the second of three copies leaves only the last two pending. I found no validation errors or synchronization hazards. The pull requests include the commands and environment settings.

These are correctness tests. Open-world FPS with and without shared memory remains unmeasured.

## How much upload traffic comes from contiguous guest memory?

Kyty [landed the shared-bank fixture](https://git.disroot.org/flo/kyty/commit/5dcda2697). For a separate experiment I used local revision `d8d153452` on the same Linux native machine. I counted the bytes requested by the guest upload reader and classified each entire request using the emulator’s page table. I left the ordinary copy path in place. The release renderer SHA-256 was `e0601d114c3f54e5f4fdb12483315aaf4e46267c77bdcbf67c56a6bd8cd06a9f` for all three trials.

I used a 6 GiB managed allocation limit, a 128 MiB idle texture target, a 32 MiB tile-back reserve, pool release and descriptor snapshot reuse. Each run used the same warm cache seed and one Cross input after flip 7,193. The renderer discarded submissions in dry mode. I counted a flip as heavy at 600 operations or more.

- With `KYTY_PSVI_SEAM` unset, the renderer lacked a page table for every recorded upload. This says nothing about physical fragmentation.
- With `KYTY_PSVI_SEAM=pages`, the host granted the requested page table. The first attempt ended with the recurring null-address fault before any heavy flips. The mapping generation changed during walks covering 2,211,840 bytes.
- An identical retry reached the 255-second limit. All 9,631 reported upload totals matched the sums of their classes. There were 9,633 discarded submissions and 81 heavy flips. Neither host guard fired. Device-wide VRAM peaked at 3,076 MiB.

| Whole-request classification in the retry’s heavy flips | Traffic | Share |
| --- | ---: | ---: |
| Contiguous with guest address, backing offset and length aligned to 64 KiB | 1,552.69 MiB | 20.08% |
| Contiguous with at least one alignment mismatch | 4,280.98 MiB | 55.38% |
| Fully backed across multiple runs | 1,893.45 MiB | 24.49% |
| Missing or out-of-bounds page | 3.53 MiB | 0.05% |

[Byte counts by run and phase](../../../data/benchmarks/gmankab/2026-12-15-kyty-backing.csv) include repeat reads. They measure traffic, not unique pages or recoverable memory. Alignment here is a screening criterion for Kyty’s 64 KiB blocks. Smaller portions of other requests may qualify. A stable generation during a walk cannot guarantee that the CPU will leave the pages unchanged until GPU completion. No guest data was imported in these dry runs.

## Can one shared allocation receive writes across a guest bank boundary?

For [Kyty #831](https://git.disroot.org/flo/kyty/pulls/831), I ran [the render-target fixture](https://git.disroot.org/gmanka/kyty/commit/632a672517763f7d0247e295f4172da7eec328ae) on the same Linux native setup. A 320×180 target starts 128 KiB before a 2 GiB guest bank boundary. I placed the two views in reverse order in one DMA-BUF, separated by a 64 KiB gap filled with `0x5a`. This layout makes an incorrect assumption about adjacent addresses visible in the readback.

| Bank path | Checks passed | Extra bytes in Kyty’s Vulkan suballocator per pair |
| --- | ---: | ---: |
| Lavapipe ordinary buffers | 20/20 | 6,291,456 |
| RX 6800 ordinary buffers | 20/20 | 6,291,456 |
| RX 6800 shared allocation | 22/22 | 0 |

Both RGBA8 color and D32 depth matched the CPU reference. The two extra checks confirmed that the gap remained intact in each case. Vulkan validation reported no errors or synchronization hazards. The shared case still required 6,356,992 bytes of external memory including the gap. CPU access and GPU execution were serialized. These checks cover write placement and leave concurrent access and open-world FPS unmeasured.

## How many complete blocks fit inside larger uploads?

I repeated the warm-cache Linux native dry run twice with the page table enabled and local diagnostic revision `ec29713dd535bf8451f8232225ce9a93ec190501`. The settings and Cross input matched the whole-request experiment above. Within each contiguous run of backing memory I counted complete blocks aligned at both the guest and backing addresses. I excluded requests whose mapping generation changed during the walk. The denominator includes all upload traffic, including repeats.

| Attempt | Discarded submissions | Whole requests aligned to 64 KiB | Complete 64 KiB blocks | Complete 4 KiB pages |
| --- | ---: | ---: | ---: | ---: |
| 1 | 11,155 | 25.97% | 95.82% | 99.97% |
| 2 | 10,661 | 25.10% | 95.64% | 100.00% |

Both attempts ended at the same null-address fault before any flip reached 600 operations. Neither host guard fired. [The CSV](../../../data/benchmarks/gmankab/2026-12-15-kyty-runs.csv) counts rows with upload traffic or heavy operations, so it omits two zero-traffic flips in attempt 2. All traffic columns are bytes except `block_runs`, which counts contiguous runs containing at least one complete 64 KiB block. The block and page columns overlap.

These figures only cover startup. They show how much traffic meets the alignment condition. They cannot establish how long a page stays valid, how many bytes could safely skip a copy, or what happens to gameplay FPS.

## Does a deferred read wait for the current writer?

I tested [Kyty #832](https://git.disroot.org/flo/kyty/pulls/832) with two simulated timeline cases. On [the base revision](https://git.disroot.org/flo/kyty/commit/b36f00091456e1cdb60682da5696c12ad1c09904), a deferred request read the bank once before a replacement writer completed. A second test entered the flush hook after the resolver dropped the page. Refreshing the current request before the flush prevented both operations. The focused suite went from 8/10 to 10/10. The sync and FFI suites passed 476 tests with seven ignored.

I ran the existing single-writer GPU fault test separately on Linux native RX 6800 RADV with synchronization validation. All 13 checks passed. The CPU read waited behind a closed gate, deferred once and completed once. It saw the GPU-written half and the untouched CPU half. In this one trial the fetch took 1,074 µs from gate opening to service, including 361 µs spent copying. The hardware test still copies the page. It does not cover the replacement-writer case or establish a link to the startup fault.

## Does loading binding information in parallel reach heavier rendering?

I kept the same Linux native renderer and 255-second limit as the two interrupted startup attempts. I first switched to caches saved by an earlier run that had reached heavy rendering. Kyty loaded 114.9 MiB of driver cache and listed 1,690 pipelines, up from 93.0 MiB and 1,547. It still reached the same null-address fault. The scan thread consumed about one CPU core while flips stopped, and compile workers continued running.

I restored the original caches and enabled [Kyty’s parallel loading of shader binding information](https://git.disroot.org/flo/kyty/commit/447add334b978bbf588cfdc65a42d69ccf1b8353) with `PSVI_V2_FACTS_PREFETCH=1`. I checked the running process for that flag, `PSVI_V2_REC_DRY=1` and `KYTY_PSVI_SEAM=pages`. The run reached the planned timeout with both host guards clear. It recorded 47 heavy flips from 10,487 through 10,533. Across 94,955 operations, Kyty recorded 87,523 and refused 7,432.

| Heavy-flip upload traffic | MiB | Share |
| --- | ---: | ---: |
| All requests | 3,967.39 | 100% |
| Whole requests aligned to 64 KiB | 902.63 | 22.75% |
| Complete 64 KiB blocks within runs | 3,755.81 | 94.67% |
| Complete 4 KiB pages within runs | 3,966.20 | 99.97% |

The 64 KiB figure includes 1,000.44 MiB from fragmented requests. The rows overlap. [Per-flip counters](../../../data/benchmarks/gmankab/2026-12-15-kyty-heavy-prefetch.csv) include the renderer timestamp in seconds and the gap from the preceding report. For the first heavy flip, the gap was 9.1 seconds and the core thread reported 5.19 seconds of CPU time. Its recipe timer excludes time spent waiting for workers. This local build predates the [upstream prefetch wall timer](https://git.disroot.org/flo/kyty/commit/b36f00091456e1cdb60682da5696c12ad1c09904).

Earlier runs also sometimes passed this transition without prefetch. One success cannot establish that the switch prevents the fault. Dry recording discarded the submissions. I could not verify player control or measure open-world FPS from these logs.

## Cost of scanning shader pointer dependencies

For [Kyty #833](https://git.disroot.org/flo/kyty/pulls/833) I compared [upstream](https://git.disroot.org/flo/kyty/commit/4e3f767ad21818933fae41d7553a37684e72a843) with [the scanner change](https://git.disroot.org/gmanka/kyty/commit/ccf903700431726923920f17f319fd2d71272096) in one optimized Linux native CPU harness. I loaded 2,332 cached modules before timing. For each group I ran the base, patched, patched and base versions of `pointer_word_groups` in that order. The patch skips building a dependency graph when there are no integer-to-pointer conversions.

| Conversions per module | Modules | Base passes in ms | Patched passes in ms |
| --- | ---: | ---: | ---: |
| None | 1,328 | 620.261, 616.997 | 16.364, 15.667 |
| One | 34 | 66.854, 67.181 | 68.998, 69.124 |
| Multiple | 970 | 11,422.897, 11,519.433 | 11,544.845, 11,467.389 |

The summed mean time fell from 12.157 to 11.591 seconds, a 4.65% reduction. The two groups with conversions were slightly slower on average. Ordered pointer groups and write sets matched for all modules. Five scanner outputs also matched on 3,280 generated sample variants. The four-crate suite passed 631 tests with five ignored. This CPU measurement is separate from the dry runs above. The scanner change was absent from those runs.

## When should the GPU read shared bytes directly?

I tested the 47 heavy-flip byte counts above on the RX 6800 with Linux native RADV and Vulkan synchronization validation. The input to each pass was 3,755.81 MiB of **synthetic** data. I used the `blocks64` column to size the transfers and packed each flip into contiguous windows of at most 64 MiB. That produced 94 windows per pass. The test reproduces byte volume only. It does not reproduce the original addresses, fragmentation, access order or shader workload.

The [three-way fixture](https://git.disroot.org/gmanka/kyty/src/commit/b0186a3a3a5b75af7324bc7907ae5fbe9b4d610e/crates/psvi-v2-img/tests/bank_traffic.rs) used a coherent memfd exported as a DMA-BUF. The CPU changed a generation marker in every 4 KiB page before handing it to the GPU. Each destination was a separate region in device memory. I waited for completion before changing the source. The GPU-staged case used a transfer barrier between the bank copy and subsequent reads.

| Path | One read, mean ms | Four reads, mean ms |
| --- | ---: | ---: |
| CPU writes the sparse VRAM bank, GPU reads the bank | 560.72 | 802.85 |
| GPU reads the shared source directly | **327.35** | 1,189.36 |
| GPU copies the shared source to the sparse VRAM bank once, then reads the bank | 408.82 | **639.86** |

Each cell is the mean of two whole passes. I warmed up each path, then ran CPU, direct, staged, staged, direct, CPU. The timer covers the optional CPU upload, command recording, submission and wait. It excludes creation, sparse commitment, input generation and verification. I compared every output byte after timing. All comparisons passed with no reported validation errors or synchronization hazards.

An [earlier two-way run](https://git.disroot.org/gmanka/kyty/commit/624ba8d0449051a50bd6f044143d7d6d7f23a5b1) had the same ordering. CPU and direct respectively took 569.06 and 328.29 ms with one read, then 794.71 and 1,188.25 ms with four. [Two-way CSV](../../../data/benchmarks/gmankab/2026-12-15-kyty-transfer.csv) · [Three-way CSV](../../../data/benchmarks/gmankab/2026-12-15-kyty-stage.csv)

To repeat the three-way experiment from the test checkout with the wiki root in `WIKI`, use an idle RX 6800 with access to /dev/udmabuf. My Toolbox had glslc and the Khronos validation layer available.

```bash
export BLOCK_COUNTS=$(awk -F, 'NR>1{print $10/65536}' "$WIKI/data/benchmarks/gmankab/2026-12-15-kyty-heavy-prefetch.csv" | paste -sd,)
export VK_DRIVER_FILES=/usr/share/vulkan/icd.d/radeon_icd.x86_64.json
export PSVI_ALLOW_REAL_GPU=1 VK_INSTANCE_LAYERS=VK_LAYER_KHRONOS_validation VK_LAYER_VALIDATE_SYNC=1
export CARGO_PROFILE_TEST_DEBUG=0 CARGO_PROFILE_DEV_DEBUG=0 CARGO_INCREMENTAL=0 GLSLC=/usr/bin/glslc
flock -n "$HOME/.psvi-gpu.lock" timeout 300s cargo test --offline --locked -p psvi-v2-img --test bank_traffic -- --ignored --nocapture --test-threads=1
```

The results favor direct reads for single-use data and GPU staging for repeated reads on this setup. The benchmark branch is test-only. A live path would have to keep CPU writes and remaps away from queued reads until completion. The measurements do not establish an FPS gain or a safe live import policy.

## Does staging still help when the CPU must take a snapshot?

I added an opt-in path to Kyty’s serial bank uploader on [the experimental branch](https://git.disroot.org/gmanka/kyty/src/branch/test/psvi-staged-banks). With `PSVI_V2_STAGE_BANKS=1`, the CPU reads guest bytes directly into a reusable 64 MiB system-memory buffer. The GPU transfers them into a committed sparse bank. The uploader waits before reusing the snapshot. This removes the need for the GPU to read mutable guest pages. It still costs one CPU copy and one GPU transfer. The ordinary path reads into a vector, then the CPU writes the bank.

I ran Kyty’s actual `upload_banks` function with a synthetic reader on Linux native RADV. Each pass used 3,755.81 MiB across 47 heavy-flip sizes. I first packed the data into 94 windows. I then divided each flip’s blocks as evenly as possible across the recorded number of contiguous backing runs, giving 3,041 windows. Their individual sizes and the actual number of guest upload requests are unknown from these aggregates.

| Minimum staged size | Distribution | Ordinary ms | Opt-in ms | MiB staged per pass |
| --- | --- | ---: | ---: | ---: |
| [1 MiB](https://git.disroot.org/gmanka/kyty/commit/07c017764b1bdd1e148b5806756dcac859566470) | Packed | 888.94 | 729.70 | 3,755.00 |
| 1 MiB | Even | 758.78 | 943.61 | 3,243.50 |
| [8 MiB](https://git.disroot.org/gmanka/kyty/commit/7508ccde4eace231317c7bef41e827afd23c3d09) | Packed | 909.13 | 737.38 | 3,655.94 |
| 8 MiB | Even | 751.69 | 753.79 | 0 |

The 1 MiB cutoff made the even distribution 24% slower. I raised the minimum to 8 MiB, which kept all small transfers in that distribution on the ordinary path. The packed workload still took 19% less time. That result depends on the distribution. I kept the experiment off by default.

[Per-flip counters](../../../data/benchmarks/gmankab/2026-12-15-kyty-bank-feed.csv) use pass order ordinary, opt-in, opt-in, ordinary. The table averages two complete passes per cell. The timer includes collecting dirty pages, reading the synthetic source, writing the bank and waiting for staged transfers. It excludes setup and verification. I stopped an initial attempt because direct CPU verification of VRAM was too slow. For every completed run I copied each result to cached system memory after timing and compared all bytes. I also checked read cancellation, zero-fill, retry without another CPU write, and unchanged neighboring bytes. No Vulkan validation errors were reported.

To run the ignored fixture with the same driver and validation environment as the previous section, set `WIKI` to the wiki checkout and run from the test branch.

```bash
sizes="$WIKI/data/benchmarks/gmankab/2026-12-15-kyty-heavy-prefetch.csv"
export BLOCK_COUNTS=$(awk -F, 'NR>1{print $10/65536}' "$sizes" | paste -sd,)
unset BLOCK_RUNS
flock -n "$HOME/.psvi-gpu.lock" timeout 300s cargo test --offline -p psvi-core-v2 --lib --locked staged_bank_feed -- --ignored --nocapture --test-threads=1
export BLOCK_RUNS=$(awk -F, 'NR>1{print $12}' "$sizes" | paste -sd,)
flock -n "$HOME/.psvi-gpu.lock" timeout 300s cargo test --offline -p psvi-core-v2 --lib --locked staged_bank_feed -- --ignored --nocapture --test-threads=1
```

The fixture selects each path programmatically. It does not test the launch switch in a running title or measure gameplay FPS.

## How often did title uploads use the staging path?

I applied the [8 MiB staging experiment](https://git.disroot.org/gmanka/kyty/commit/7508ccde4eace231317c7bef41e827afd23c3d09) to my local diagnostic build at `ef6788f6b492e5c2e31f70c547b5e803fd8f2b5d`. REA and sha256sum both identified the Linux native renderer as `39eb94da2d6c2fe67a5a0fcfe6c631b1ff0d2dc63a03d2cf970120477c3b8826`. I ran staging on first and off second. I verified the running processes had the intended `PSVI_V2_STAGE_BANKS` values, parallel facts loading enabled, the page table enabled and the same 6 GiB managed allocation cap. Both loaded 93.0 MiB of driver cache and listed 1,547 pipelines. I sent one Cross input after flip 7,193 in each.

The bank uploader executed real transfers. The renderer discarded game command submissions with `PSVI_V2_REC_DRY=1`. Both runs reached the 255-second limit. Neither host guard fired and the uploader reported zero failures.

| Heavy frames only, at least 600 operations | Staging on | Staging off |
| --- | ---: | ---: |
| First heavy flip | 9,643 | 10,623 |
| Heavy flips | 62 | 12 |
| Operations | 122,331 | 76,961 |
| Refused operations | 14,397 | 19,041 |
| Upload MiB | 4,276.41 | 3,745.23 |
| Staged MiB | 1,998.36 | 0 |
| Flips using staging | 13 | 0 |

[All heavy flips](../../../data/benchmarks/gmankab/2026-12-15-kyty-bank-heavy.csv) show that staging handled 46.73% of upload bytes in the enabled run. The first heavy flip had 4,543 operations with staging and 20,844 without it. The workloads diverged. No heavy pair met the matching criteria below. The allocation cap rejected a 33,177,600-byte screenshot buffer on flip 9,704 with staging enabled. The counts cannot establish a heavy-frame speedup, gameplay FPS or player control.

For [33 pairs of startup flips](../../../data/benchmarks/gmankab/2026-12-15-kyty-bank-startup.csv), I matched total, recorded and refused operations, upload bytes, copy count and all ten backing counters. I paired repeated occurrences in order and included only pairs where the enabled run staged bytes. The rows alternate enabled (`bank1`) and disabled (`bank0`). The operation digest includes relocated addresses and did not match across runs. Equal counts cannot establish identical contents.

Those pairs covered 1,614.84 MiB per run. The enabled run staged 1,562.03 MiB. Summed bank write time fell from 357.0 to 193.8 ms, with lower times in 32 of 33 pairs. Guest reads also differed, at 640.2 and 470.6 ms respectively. These are wall timers rounded to 0.1 ms per flip. The separate `us.upload` field measures core-thread CPU time. Run order and the absence of a repeated control limit the comparison.
