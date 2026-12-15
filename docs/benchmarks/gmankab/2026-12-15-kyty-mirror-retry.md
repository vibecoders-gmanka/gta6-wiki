# December 15, 2026 · Retrying a partial guest mirror write

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Linux 7.3.8, Xeon E5-2670 v3 and 48 GiB DDR4. CPU-only Linux native tests. The DMA-BUF export stayed open without a Vulkan import.

The [December 12 retry test](2026-12-12-kyty-mirror-readback.md#recovering-from-a-failed-write) showed that a failed write could leave stale bytes. Kyty now also reports whether those bytes are ready for a reader. On [upstream](https://git.disroot.org/flo/kyty/commit/cc30493d5bd46942f0da94cc418c7bcfe1abe700), an identical retry left the second page stale but marked both pages resident. The [fix](https://git.disroot.org/flo/kyty/pulls/800) discards the hashes for every page in a failed write. A new report of those pages is still required.

## Comparison

I registered a 128 KiB memfd mapping with the asynchronous userfaultfd tracker and repeated the test with a separate DMA-BUF export of the same kind of mapping. The tracker reported the first two pages on every pass, including writes of unchanged data. I used the same host store and diff mode for [the patched build](https://git.disroot.org/gmanka/kyty/commit/9a63a41c67a7fdf0cac73400c03537101b63f490) and upstream. Both backings gave the same results.

| Report | Upstream complete write bytes | Patched complete write bytes | Upstream contents / resident | Patched contents / resident |
| --- | ---: | ---: | --- | --- |
| Initial fill | 8,192 | 8,192 | Correct / yes | Correct / yes |
| New data, write interrupted after page one | 0 | 0 | Stale / no | Stale / no |
| Same data again | 0 | 8,192 | Stale / yes | Correct / yes |
| Same data once more | 0 | 0 | Stale / yes | Correct / yes |

On the interrupted step the test store copied the first 4,096 bytes and returned an error. The completed write counter excludes the partial copy. I compared all 8,192 bytes against the current guest values after each step. [All 16 reports](../../../data/benchmarks/gmankab/2026-12-15-kyty-mirror-retry.csv)

The repository regression test separately checks that a successful block stays cached when another write fails. All 179 library tests passed with `cargo test --locked --offline -p psvi-record --lib -- --test-threads=1`. This experimental mirror does not supply the live renderer's bindings. These tests give no gameplay rate or estimate of xmem performance.
