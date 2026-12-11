# December 12, 2026 · Kyty CPU write tracking during DMA-BUF export

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, kernel `7.3.3-300.fc45.x86_64`, Xeon E5-2670 v3, 48 GiB DDR4. I used the Linux native Release build of [Kyty PSVI](https://git.disroot.org/gmanka/kyty/src/commit/18ffdc99785a4e129ef614657292233c00790ff8) with Fedora Rust 1.100.1.

**Result** A CPU mapping of the original memfd kept asynchronous write tracking while a DMA-BUF export of the same pages stayed open. All **806,624** tracked stores across 16 measured trials were accounted for. The timing ranges overlap. These measurements establish CPU tracking compatibility. Open-world FPS, export setup time and GPU synchronization remain unmeasured by this benchmark.

## Which mapping gets tracked?

In the 1 MiB registry fixture the direct DMA-BUF mapping used `mprotect` for the whole range. An explicit `userfaultfd` registration of a direct DMA-BUF mapping returned `EINVAL`. Keeping the CPU on the memfd and exporting the pages separately let `userfaultfd` track the entire 1 MiB. Both registry cases reported a same-value write to exactly the touched 4 KiB page. The next collection was empty. The coherence suite passed 29 tests.

## Repeated synthetic workload

Each batch ran one 0.5 s warmup per configuration followed by eight 3 s trials in ABBA then BAAB order. A used `memfd` and B used `memfd-export`. Each trial processed 90 scheduled ticks and 50,414 stores. The 30 Hz clock paces the synthetic writers. The benchmark renders no frames and loads no game data or shader cache.

| Batch | CPU mapping | Median collection CPU time | Range of trial medians | Missed stores |
| --- | --- | ---: | ---: | ---: |
| Initial | memfd | 1,249 µs | 1,219–1,261 µs | 0 |
| Initial | memfd with export | 1,243 µs | 1,212–1,268 µs | 0 |
| Repeat | memfd | 1,237 µs | 1,217–1,274 µs | 0 |
| Repeat | memfd with export | 1,231.5 µs | 1,184–1,258 µs | 0 |

Each row summarizes four trial medians. The first shell wrapper exited with a stray here-document terminator after writing all eight completed trial logs. I verified the logs and repeated the batch with the same binary. [Kyty PR #716](https://git.disroot.org/flo/kyty/pulls/716) reports the repeat.

```sh
cargo build --locked --release -p psvi-coherence --bin psvi-coherence-bench
for backing in memfd memfd-export memfd-export memfd memfd-export memfd memfd memfd-export
do
  "${CARGO_TARGET_DIR:-target}/release/psvi-coherence-bench" \
    --mech uffd --backing "$backing" --writers 4 --total-gib 0.25 \
    --registered-mib 144 --ranges 512 --hz 30 --seconds 3 \
    --seed 7 --cold 300 --hot 256 --unreg-mib 16
done
```

## Separate Vulkan transfer check

On the RX 6800 with Mesa RADV 26.2.8, the existing [PSVI Vulkan test](https://git.disroot.org/flo/kyty/src/commit/9a95edfd211d2613cfa148a8b982daea9ab6c9e5/crates/psvi-vk/src/dma_buf.rs) shared one Vulkan allocation between two logical devices. Two 4 KiB buffers at offsets 65,536 and 69,632 shared one import. Four CPU writes reached the GPU and one GPU write reached the CPU. Both instances loaded Khronos validation 1.4.350. This case logged no validation errors or synchronization hazards. It exercised a Vulkan allocation. The memfd benchmark above exercised CPU tracking only.

## Vulkan import of the tracked memfd

[Kyty merged the CPU benchmark](https://git.disroot.org/flo/kyty/commit/7608d0a8964d4dc8aa6ac66ea346eab04fd989a2). I then tested GPU access to those pages on the RX 6800 with the same driver and validation layer.

A local readback probe imported two disjoint 4 KiB pages. Across four submissions, all 32 KiB returned by the GPU matched the CPU reference, including a same-value write. This probe used the [benchmark revision](https://git.disroot.org/gmanka/kyty/src/commit/18ffdc99785a4e129ef614657292233c00790ff8) and temporary test code.

The [round-trip test](https://git.disroot.org/gmanka/kyty/src/commit/bb7f65b3bdd9ed1b52bef967d2a0b8d3c0f0e106/crates/psvi-vk/tests/gpu.rs) imports two adjacent 4 KiB pages starting at offset 64 KiB. The CPU fills one page, Vulkan copies it to the other, and the test waits for completion before reading the destination or writing again. Each CPU write reported exactly one page. GPU copies produced no CPU write events. The next same-value CPU store was still detected.

| Check | Result |
| --- | --- |
| Correct import | 3/3 runs passed, four verified copies per run |
| Local control importing from offset zero | Failed the destination-byte check on the first copy |
| GPU validation and host kernel log | No VUIDs, synchronization hazards or GPU faults in the three successful runs |
| CPU and Lavapipe suite | 101 passed, two hardware-only tests ignored |

## Retest after review

The [review of PR #717](https://git.disroot.org/flo/kyty/pulls/717#issuecomment-393804) identified a test dependency cycle. I moved the [hardware case to psvi-coherence](https://git.disroot.org/gmanka/kyty/src/commit/723f5b2a6584c35d08966fc23b20b3c6884cbd2e/crates/psvi-coherence/tests/memfd_gpu.rs) and checked that Vulkan selected host-coherent memory before the CPU touched the import. At `723f5b2a`, the following command replaces the original one in the PR description. I set `validation_dir` to the directory containing the Khronos layer manifest.

```sh
PSVI_ALLOW_REAL_GPU=1 GLSLC=/usr/bin/glslc CARGO_BUILD_JOBS=4 \
VK_DRIVER_FILES=/usr/share/vulkan/icd.d/radeon_icd.x86_64.json \
VK_ADD_LAYER_PATH="$validation_dir" VK_LOADER_DEBUG=layer \
VK_INSTANCE_LAYERS=VK_LAYER_KHRONOS_validation VK_LAYER_VALIDATE_SYNC=1 \
cargo test --offline --locked --release -p psvi-coherence --test memfd_gpu -- \
  tracked_memfd_gpu_round_trip --ignored --exact --nocapture
```

On the same RX 6800, three further runs each printed `verified four 4 KiB copies`. I checked for the device and success line because an explicit skip can also return a successful exit status. The Khronos layer loaded each time. No validation error, synchronization hazard or kernel GPU fault appeared. I also observed the expected skips with no opt-in, with only Lavapipe available and with `/dev/udmabuf` absent.

With Lavapipe selected and hardware opt-in unset, the release suites for `psvi-vk`, `psvi-coherence` and `psvi-xtask` passed 117 tests, including `workspace_has_no_dev_dependency_cycles`. Two hardware cases were ignored. The transfers were ordered. Concurrent writes, replacing a backing page while it is in use, and open-world gameplay remain untested here.

**Evidence** [All 16 trials](../../../data/benchmarks/gmankab/2026-12-12-kyty-memfd-export.csv) · [Earlier CPU and renderer tests](2026-12-02-flo-psvi-cpu-patches.md#memfd-guest-view-with-a-separate-dma-buf-export)
