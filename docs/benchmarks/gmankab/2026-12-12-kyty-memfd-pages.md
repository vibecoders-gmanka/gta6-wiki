# December 12, 2026 · Kyty GPU reads through the PSVI guest page table

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Linux 7.3.3, Xeon E5-2670 v3, 48 GiB DDR4, Radeon RX 6800 16 GiB and RADV 26.2.8.

**Result** A shader reading one 32-byte record every 4 KiB took 194.92 µs directly from shared memory. Copying all 16 MiB and then reading the same records took 1,270.08 µs. Reading the copy again took 11.76 µs. The direct path made sense for this sparse, one-time read. The dense case gave little reason to prefer either first read.

This Linux native test uses synthetic data. The live renderer stayed unchanged. No game or open-world frame rate can be inferred from these times.

## What changed

The [earlier test](2026-12-12-kyty-memfd-read.md) used a linear descriptor. I added a [paged mode](https://git.disroot.org/gmanka/kyty/commit/b6a18cd66b0ac5fb737b0db159fc66b9a57b3374) to [Kyty #725](https://git.disroot.org/flo/kyty/pulls/725) to measure the cost of resolving guest addresses in the shader. I reran both modes from that commit.

In paged mode the shader uses buffer device addresses and PSVI’s two-level page table. The same SPIR-V pass used by PSVI rewrites its lookup. Each table maps 1,024 pages of 16 KiB across two leaves. I swapped the two halves so a shader accidentally reading the allocation in physical order would return the wrong checksums. Linear mode reads the same data in physical order. This comparison includes both the addressing change and the change in read order.

## Median GPU time in microseconds

Each invocation reads a 32-byte record and returns a tagged checksum. **Direct** reads an imported Linux memfd. **Staged** copies 16 MiB into GPU memory, waits for the transfer and runs the same shader. **Resident** reads the staged copy again, which may still be in GPU caches.

| Mode | Stride | Bytes consumed | Direct | Staged | Resident |
| --- | ---: | ---: | ---: | ---: | ---: |
| Linear | 32 B | 16 MiB | 1,249.42 | 1,267.76 | 15.68 |
| Linear | 256 B | 2 MiB | 698.80 | 1,264.68 | 8.36 |
| Linear | 4 KiB | 128 KiB | 190.78 | 1,272.80 | 9.88 |
| Paged | 32 B | 16 MiB | 1,248.84 | 1,270.32 | 19.78 |
| Paged | 256 B | 2 MiB | 701.16 | 1,266.76 | 10.00 |
| Paged | 4 KiB | 128 KiB | 194.92 | 1,270.08 | 11.76 |

The [864 measured dispatches](../../../data/benchmarks/gmankab/2026-12-12-kyty-memfd-pages.csv) give 48 observations per cell. The eight processes ran in order P, L, L, P, L, P, P, L. Each used one warm-up and twelve measured rounds per stride. I changed the data every round and alternated which path read the export first. GPU timestamps exclude table construction, CPU preparation, submission, result readback and verification.

Across the four paged processes the direct 4 KiB medians ranged from 191.88 to 202.16 µs. Copying the whole span took 1,259.22 to 1,308.24 µs including the read. At that stride only 128 KiB of records were consumed. A renderer could pack those records, reuse a prior copy or encounter a different access pattern. The test does not measure any of those alternatives or the cost of tracking CPU writes.

## Reproduction and checks

I used Linux with `/dev/udmabuf`, Vulkan DMA-BUF import, buffer device addresses, shaderInt64, timestamp queries and a Khronos validation layer. I set `VK_ADD_LAYER_PATH` to the layer directory. The following commands run one process per mode in the source checkout with dependencies cached.

```sh
export PSVI_ALLOW_REAL_GPU=1 GLSLC=/usr/bin/glslc
export VK_DRIVER_FILES=/usr/share/vulkan/icd.d/radeon_icd.x86_64.json
export VK_LAYER_VALIDATE_SYNC=1 VK_LOADER_DEBUG=layer
cargo run --offline --locked --release -p psvi-coherence --example memfd_read
cargo run --offline --locked --release -p psvi-coherence --example memfd_read -- --paged
```

- RADV imported host-visible, coherent and cached memory type 5 in all eight runs. The loader confirmed validation was active. I saw no validation or synchronization errors.
- Including warm-ups, all 185,303,040 output words from 936 dispatches matched the CPU reference. In a separate run I added one to every shader sum. The checker caught the error at the first record, before accepting any timing.
- The example declined to run without hardware opt-in and on Lavapipe. Both example tests passed, including validation of the translated shader with `spirv-val` for Vulkan 1.3.
- The release tests for `psvi-coherence`, `psvi-pagetable`, `psvi-vk` and `psvi-xtask` passed 128 tests with two ignored under Lavapipe. Clippy reported no warnings in the example. Treating all warnings as errors still fails on six existing findings in the coherence library.
