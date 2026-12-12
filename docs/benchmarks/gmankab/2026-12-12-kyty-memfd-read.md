# December 12, 2026 · Reading shared Linux pages from a Kyty compute shader

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Linux 7.3.3, Xeon E5-2670 v3, 48 GiB DDR4, Radeon RX 6800 16 GiB and RADV 26.2.8.

**Result** On this RX 6800, a single sparse read was faster directly from shared pages than after copying the entire allocation. A dense read took about 1.26 ms either way. Reading the device-local copy again was far cheaper. This Linux native test uses synthetic data and measures GPU work only. It gives no gameplay frame rate.

## Why this test

[The earlier Vulkan import test](https://git.disroot.org/flo/kyty/pulls/717) checked whether CPU updates reached the GPU. I wanted to know when eliminating a copy would help. In [Kyty #725](https://git.disroot.org/flo/kyty/pulls/725) I added a [standalone example](https://git.disroot.org/gmanka/kyty/src/commit/8fc750a7afde9ed7aa1bbb87c10c59f03e2572f6/crates/psvi-coherence/examples/memfd_read) that uses the same import path. It leaves the live renderer alone.

Each thread adds eight 32-bit words and writes a tagged checksum. The shader reads one 32-byte record at each stride across a 16 MiB span. **Direct** reads the imported Linux memfd pages. **Staged** copies all 16 MiB into device-local memory before the same dispatch. **Resident** repeats the dispatch on that local copy, which can still be in GPU caches. Every round starts with new CPU data.

| Stride | Records | Bytes consumed | Direct | Staged | Resident |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 32 B | 524,288 | 16 MiB | 1,257.38 µs | 1,255.16 µs | 15.72 µs |
| 256 B | 65,536 | 2 MiB | 691.26 µs | 1,244.30 µs | 8.38 µs |
| 4 KiB | 4,096 | 128 KiB | 191.90 µs | 1,266.56 µs | 9.90 µs |

The [timings in nanoseconds](../../../data/benchmarks/gmankab/2026-12-12-kyty-memfd-read.csv) cover three processes. I discarded one warm-up per stride per process and took the median of 36 observations per cell. The order alternated between direct first and staged first. Resident always followed staged. GPU timestamps cover the dispatch and, for staged, the copy and its barrier. They exclude CPU preparation, queue submission, result readback and verification.

At 4 KiB spacing, copying 16 MiB to consume 128 KiB is expensive. A renderer could pack just those records or keep unchanged data on the GPU. Neither case is measured by the staged column. Real use also depends on when the CPU can reuse the pages.

## Reproduction and checks

Use the linked revision on Linux with a Khronos validation layer, `glslc`, `/dev/udmabuf` and Vulkan DMA-BUF import. On Fedora I set `VK_ADD_LAYER_PATH` to the directory containing the layer manifest.

```sh
PSVI_ALLOW_REAL_GPU=1 GLSLC=/usr/bin/glslc \
  VK_DRIVER_FILES=/usr/share/vulkan/icd.d/radeon_icd.x86_64.json \
  VK_LAYER_VALIDATE_SYNC=1 VK_LOADER_DEBUG=layer \
  cargo run --offline --locked --release -p psvi-coherence --example memfd_read
```

RADV imported memory type 5, host visible, coherent and cached. The loader confirmed the validation layer was active. Across 351 dispatches including warm-ups, every output matched the CPU reference. No validation or sync errors appeared. In a separate check I added one to every shader sum. The verifier caught the first wrong result in warm-up. The example declined to run on Lavapipe and without GPU opt-in. The `psvi-coherence`, `psvi-vk` and `psvi-xtask` release test suites on Lavapipe passed 117 tests with two ignored.
