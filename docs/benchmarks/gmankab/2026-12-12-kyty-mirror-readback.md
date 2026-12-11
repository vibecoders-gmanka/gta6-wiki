# December 12, 2026 · Kyty sparse guest mirror readback

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Linux 7.3.3, Xeon E5-2670 v3, 48 GiB DDR4, Radeon RX 6800 16 GiB, RADV 26.2.8. I used Linux native Release builds.

**Result** The RX 6800 returned all 12,288 expected bytes on each of **24 Vulkan readbacks**. A separate host test exposed a stale-page bug after a failed write. The fix passed all 170 library tests. These synthetic tests measure correctness. Gameplay performance remains unmeasured here.

## What the GPU saw

[Flo’s experimental feed](https://git.disroot.org/flo/kyty/commit/8f8859115272540641a21ee47ba62bbc11a99e95) copies CPU-written pages to sparse buffers at fixed guest offsets. The live renderer does not consume those buffers yet. Reading through the original CPU mapping alone could miss a wrong GPU binding.

I ran the [Vulkan readback test](https://git.disroot.org/gmanka/kyty/commit/b62a64ec7c699b834bc990290d1c7ceb5791bdcf) three times. Each case put one page at the end of a 2 GiB buffer and two pages at the start of the next. I changed one byte in the middle page for the second report. After **each** report a transfer copied both sides into one host-readable buffer and compared all three pages with the expected bytes.

| Pool on this card | Feed | Bytes written over two reports | Passed readbacks | Committed | Reserved | Device-local |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| System RAM | Whole | 24,576 | 6/6 | 128 KiB | 2 MiB | 0 |
| System RAM | Diff | 16,384 | 6/6 | 128 KiB | 2 MiB | 0 |
| Default | Whole | 24,576 | 6/6 | 128 KiB | 2 MiB | 2 MiB |
| Default | Diff | 16,384 | 6/6 | 128 KiB | 2 MiB | 2 MiB |

All three runs loaded the Khronos validation layer with synchronization validation enabled. The logs contained no validation errors, synchronization hazards or GPU resets. The test opts into hardware explicitly. A skip on an unsupported device supplies no readback evidence.

```sh
PSVI_ALLOW_REAL_GPU=1 cargo test --locked --release -p psvi-record --lib -- mirror::tests::sparse_feed_gpu_readback --ignored --exact --nocapture
```

## Recovering from a failed write

The [retry test and fix](https://git.disroot.org/gmanka/kyty/commit/159ca84875ee2f1688cde1ed0b03cf81495c5e27) use a separate branch based on the same feed revision. I made a two-page host write fail for one report while a second block accepted its update. The original diff logic recorded the hashes before writing. When the same bytes were reported again, it skipped the failed pages and wrote **0 bytes**. Invalidating the failed run’s hashes caused the retry to write **8,192 bytes**, leaving the successful block alone. A retry still requires another report of those pages.

```sh
cargo test --locked --release -p psvi-record --lib
```

**Evidence** [Readback results by run and memory pool](../../../data/benchmarks/gmankab/2026-12-12-kyty-mirror-readback.csv) and the linked test sources. [The DMA-BUF experiment](2026-12-12-kyty-memfd-export.md) checks a different memory path that shares the original backing.
