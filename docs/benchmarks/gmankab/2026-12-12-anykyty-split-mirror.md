# December 12, 2026 · AnyKyty split mirror on the RX 6800

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, kernel `7.3.3-300.fc45.x86_64`, Xeon E5-2670 v3, 48 GiB RAM, Radeon RX 6800 16 GiB, Toolbox Mesa RADV 26.2.8.

**Result** All four replays passed with the mirror split across buffers. With a single 864 GiB buffer, all four failed and logged 14 reports of `VUID-VkBufferCreateInfo-size-06409`. The driver reports a 4 GiB limit per buffer. These are synthetic tests. They give no gameplay FPS measurement.

## Matched replay runs

I used [e52726e8](https://github.com/gmankab/simnjs-anyps5/commit/e52726e8d5f14f9a85d56d438e083f8b168e462c), based on [the revision used for the Arc A770 comparison](https://github.com/simnJS/AnyPS5/commit/7e5c6141942b2491dfd4ea209ff3475a789c2392). Both Linux native runs used the same Release binaries, no AnyPS5 shader cache, Khronos validation 1.4.350 with synchronization validation, `KYTY_DISABLE_DEVICE_MEMORY_REPORT=1` and `KYTY_HOST_IMPORT_DMA_BUF=0`. I varied only `KYTY_LOCAL_SPLIT_MIRROR`. I ran each fixture once per layout in serial order.

| Fixture | Single buffer (0) | Size errors | Split buffers (1) | Size errors |
|---|---|---:|---|---:|
| `kyty_shim_depth_target_alias` | Failed | 11 | Passed | 0 |
| `kyty_shim_formatted_buffer_norm` | Failed | 1 | Passed | 0 |
| `kyty_shim_buffer_bounds_replay` | Failed | 1 | Passed | 0 |
| `kyty_shim_packed_buffer_format` | Failed | 1 | Passed | 0 |

The loader logged 14 insertions of the validation layer in each run. I counted only the numbered child-process output to avoid counting CTest’s failure summaries twice. Neither run logged a synchronization hazard. The split run logged zero Vulkan validation errors.

## Additional Linux native memory tests

With the split enabled, I enabled DMA-BUF and ran ten more cases. All ten passed, including the two guest-page misses, three buffer device address cases, two split-buffer cases, sparse import, upload batching and buffer-cache pages. Five of the ten logs showed the loader inserting the validation layer. The remaining five results record fixture outcomes only. The kernel monitor recorded no GPU fault in any of the three runs.

**Evidence** [Per-fixture results and settings](../../../data/benchmarks/gmankab/2026-12-12-anykyty-split-mirror.csv) and [comparison instructions in AnyPS5 #736](https://github.com/simnJS/AnyPS5/issues/736#issuecomment-7635993894). The CSV lists elapsed test time in seconds. Failed runs are unsuitable for speed comparisons.
