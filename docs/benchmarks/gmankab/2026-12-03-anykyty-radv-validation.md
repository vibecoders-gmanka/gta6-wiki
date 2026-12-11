# December 3, 2026 · AnyKyty RX 6800 validation

I ran the game-free AnyKyty test suite for the AMD contribution call on a Radeon RX 6800 16 GiB (Navi 21), Xeon E5-2670 v3, and 48 GiB DDR4. The system was Fedora Linux 45, kernel `7.3.3-300.fc45.x86_64`, with Toolbox RADV 26.2.7. Vulkan reported device API 1.4.354 and loader instance 1.4.350. The exact upstream revision was `93e87416313851d2601d98a7d1948a158d196c1b`. [AnyKyty source](https://github.com/simnJS/AnyPS5/commit/93e87416313851d2601d98a7d1948a158d196c1b) · [AMD contribution call](https://github.com/simnJS/AnyPS5/issues/705)

## CTest results

| Suite | Total | Passed | Skipped | Failed | Timed out | Exception | Not run |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Full | 5,133 | 4,935 | 56 | 33 | 36 | 9 | 64 |
| Focused, Khronos validation enabled | 300 | 230 | 49 | 12 | 9 | 0 | 0 |

The full wrapper reached its first time limit. I resumed from CTest ID 1,892 and reconciled the result by ID across both logs. The 64 `Not Run` cases depended on the failed `public_headers` fixture. The second full leg and the focused invocation both returned CTest status 8. I checked the focused log against the JUnit file by name and count. The kernel journal recorded zero AMDGPU ring timeouts or resets in these runs.

The focused invocation selected `kyty_shim_.*`, `guest_gpu_fault`, `guest_host_write_filter`, and `agc_kyty_shaders`, with Khronos validation 1.4.350. The loader logged 112 layer insertions. These represent process starts and are distinct from the number of CTest cases. I observed 124 validation error entries, across eight VUIDs.

| VUID | Entries |
| --- | ---: |
| `VUID-VkBufferCreateInfo-size-06409` | 109 |
| `VUID-VkDescriptorSetLayoutCreateInfo-flags-parameter` | 4 |
| `VUID-VkDescriptorSetLayoutCreateInfo-flags-10354` | 4 |
| `VUID-VkImageMemoryBarrier2-oldLayout-01197` | 2 |
| `VUID-vkCmdBindDescriptorSets-layout-parameter` | 2 |
| `VUID-vkDestroyDevice-device-05137` | 1 |
| `VUID-VkWriteDescriptorSet-dstSet-00320` | 1 |
| `VUID-vkCmdDraw-None-09600` | 1 |

The buffer size entries refer to the large virtual mirror. The descriptor layout flags appeared in `kyty_shim_gpl_generated_module_lifetime_draw`. The image layout, bind and write diagnostics appeared in `kyty_shim_runtime_image_table_incremental`, with a second layout finding in `kyty_shim_image_write_back_alias`. The destroy-device finding appeared in `kyty_shim_vram_budget`.

### Focused failures and timeouts

| Test | Outcome and first relevant line |
| --- | --- |
| `kyty_shim_exact_nonfault_readback` | Failed. The mirror reported missing sparse binding or sparse buffer residency in the fixture's Vulkan device. |
| `kyty_shim_mirror_windows`, `kyty_shim_mirror_windows_checked` | Failed. `PageManager fatal: destroyed with live page state`. |
| `kyty_shim_buffer_budget_preflight` | Failed. The budget preflight retried the main allocator without its limit. |
| `kyty_shim_compute_runtime_format_stores` | Failed. Runtime format store 13 with one component differed on byte 16, lane 1. |
| `kyty_shim_prepared_variant_first_use`, `kyty_shim_rt_stats_cache_isolation`, `kyty_shim_warmup_release`, `kyty_shim_compute_heap_images`, `kyty_shim_compute_heap_forms`, `kyty_shim_call_program_replay`, `kyty_shim_known_pipeline_first_use` | Failed. Each replay process reported a guest SIGSEGV before the expected completion. |
| `kyty_shim_memory_sparse_reads_switch` | Timed out at 20.04 s. |
| `kyty_shim_renderer_shutdown` | Timed out at 25.10 s. |
| `kyty_shim_image_heap_budget` | Timed out at 61.80 s. |
| `kyty_shim_stale_texture_binding` | Timed out at 25.81 s. |
| `kyty_shim_image_heap_exhaustion` | Timed out at 26.59 s. |
| `kyty_shim_frame_capture_round_trip` | Timed out at 30.07 s. |
| `kyty_shim_formatted_buffer_norm` | Timed out at 30.07 s. |
| `kyty_shim_buffer_bounds_replay`, `kyty_shim_packed_buffer_format` | Timed out at 30.06 s each. |

I reran the exact non-fault readback fixture after the suite. The stock fixture exited 65 at sparse-mirror setup. The test-only variant that enabled sparse support got further and exited 1 because the explicit readback still waited behind an unrelated adjacent DMA write. That variant logged the virtual-buffer-size validation message. [Exact readback issue](https://github.com/simnJS/AnyPS5/issues/721)

Other full-suite findings had separate reports for the PR readiness check, the patched-library TLS setup, and trace tools tests. The missing A/B CSV import was addressed in a separate pull request. [PR readiness](https://github.com/simnJS/AnyPS5/issues/716) · [Patched-library TLS](https://github.com/simnJS/AnyPS5/issues/718) · [Trace tools](https://github.com/simnJS/AnyPS5/issues/722) · [A/B CSV fix](https://github.com/simnJS/AnyPS5/pull/717)

## DMA-BUF and sparse memory

The game-free `vkGetDeviceBufferMemoryRequirements` query found `memoryTypeBits = 0x7ad` and 64 KiB alignment for a 32 MiB buffer description with sparse binding and sparse residency flags. Two allowed types were both host-visible and device-local on the card's 256 MiB BAR heap. The probe queried requirements without creating or binding the buffer and logged no Vulkan validation errors. The full AnyKyty mirror still needs a binding test. [Vulkan reference](https://docs.vulkan.org/refpages/latest/refpages/source/vkGetDeviceBufferMemoryRequirements.html)

A follow-up created the 32 MiB buffer. The RX 6800 allocated, bound, and unbound one **64 KiB** block from each allowed BAR type (**3** and **9**). Both fence waits completed for each type. The first attempt logged `VUID-vkAllocateMemory-deviceCoherentMemory-02790` for type 9. After enabling the device-coherent memory feature, the repeat produced zero VUIDs and the kernel guard stayed clear. This verifies binding one block at a time. CPU/GPU data visibility and full mirror scale remain unmeasured. [AnyKyty memory report](https://github.com/simnJS/AnyPS5/issues/715#issuecomment-7360933247)

I compared host DMA-BUF and staging with a fixed seed, five alternating paired rounds, and 48 measured samples per arm per round after eight warm-ups. Every copied word matched its expected value, including when the input was reused after GPU completion. The separate validation run repeated all 1,920 measured samples and logged no VUIDs. These figures are for copying small buffers, with no game running.

| Input per read | Reads per submit | Median CPU submit-to-fence, DMA-BUF | Median CPU submit-to-fence, staged |
| ---: | ---: | ---: | ---: |
| 4 KiB | 1 | 43.28 µs | 44.01 µs |
| 4 KiB | 8 | 45.43 µs | 44.53 µs |
| 64 KiB | 1 | 47.97 µs | 49.41 µs |
| 64 KiB | 8 | 61.19 µs | 53.53 µs |

The largest sample in this test finished about 7.7 µs sooner with staging. The timing measures submission and a fence wait. This test covered steady-state reuse of small ranges. [DMA-BUF measurements and GPU timestamps](https://github.com/simnJS/AnyPS5/issues/715#issuecomment-7360933247)

## DMA-BUF versus VRAM staging size sweep

On the RX 6800 with stock **RADV 26.2.7**, Fedora Linux 45 and a **256 MiB BAR**, I ran five paired rounds using ranges from **64 KiB to 320 MiB**. Each arm filled the CPU-visible source with the same deterministic pattern, waited for completion, and verified the result in a separate readback. The timed and validated runs each verified **160** outcomes in under seven seconds, including Toolbox startup. The validated run confirmed Khronos layer insertion and reported zero VUIDs. The timed pass measured **110** samples after excluding the warm-up rows. [AnyKyty benchmark PR and full table](https://github.com/simnJS/AnyPS5/pull/732)

At **320 MiB**, median submit-to-fence times were **24.55 ms** for DMA-BUF and **25.86 ms** for staging. Adding CPU preparation gave **63.65 ms** and **56.45 ms**, respectively. The single recorded setup measured **103.26 ms** for creating, exporting and mapping the memfd, **0.24 ms** for importing and binding it in Vulkan, and **1.43 ms** for setting up the staged pair. The fixture checks one GPU copy per CPU update with ordered reuse. It provides no measurements of overlapping rewrites, the full sparse mirror or game FPS. [Unified memory discussion](https://github.com/simnJS/AnyPS5/issues/715)

The maintainer noticed that the original benchmark reused seed values across the two paths while sharing destination buffers. I changed the benchmark to advance the seed for every sample. The Vulkan synchronization validation and timed reruns each verified **160 outputs**, and the validation log had zero VUIDs or synchronization hazards. A local variant that omitted one copy failed the readback check. At **320 MiB**, the corrected run measured **25.85 ms** for DMA-BUF and **27.14 ms** for staging from submit to fence. With CPU preparation, the medians were **66.67 ms** and **60.52 ms**, respectively. These are ordered, game-free transfer tests. [AnyKyty review and corrected measurements](https://github.com/simnJS/AnyPS5/pull/732#issuecomment-7382734968)

### Cold setup breakdown and recorded read reuse

On the same host, a second 320 MiB setup measured **83 µs** preparing the sealed memfd, **100.22 ms** opening the exporter and exporting a DMA-BUF, **23 µs** duplicating and mapping the fd, and **206 µs** for Vulkan import and binding. The read reuse test exercised **64 KiB** and **8 MiB** on the same host. Waiting on the submitted read preserved the original pattern in **40/40** cases at each size. Median CPU wait was **39.57 µs** and **989.54 µs**, respectively. A separate arm rewrote the source after recording and before submission. It read the replacement pattern in **40/40** cases at each size.

The validated pass verified all **160** outputs with no synchronization hazards or VUIDs. The first Vulkan-mapped attempt hit a CPU `SIGBUS`. The successful runs used the DMA-BUF exporter's CPU mapping and cache handoff. The ordered arm measures how long the CPU waited for the submitted read. The early-rewrite arm models work pending submission. [Setup timing PR](https://github.com/simnJS/AnyPS5/pull/732) · [Read reuse branch](https://github.com/gmankab/simnjs-anyps5/tree/contrib/anykyty-dmabuf-reuse-benchmark)

A disjoint-range test used two ranges of a single DMA-BUF export. Every submitted read fence was pending immediately before the CPU started rewriting the second range, and all had signaled when it finished. The median time in `DMA_BUF_SYNC_START` was **35.32 µs** at **64 KiB** and **972.28 µs** at **8 MiB**, close to the same-range fence waits of **38.62 µs** and **976.67 µs**. The residual waits were **1.42 µs** and **1.90 µs**. Both versions matched in every disjoint trial. All **240** timed and **240** synchronization-validated samples passed. The results show waiting at the CPU handoff for this single export. I also used REA and the saved process state to place the earlier `SIGBUS` at the first store to a successful Vulkan DMA-BUF mapping. The memory type was **5**, flags **0xe**. [Read reuse branch](https://github.com/gmankab/simnjs-anyps5/tree/contrib/anykyty-dmabuf-reuse-benchmark)

I added a second DMA-BUF export for a disjoint region of the same memfd. At **8 MiB**, the median CPU handoff took **984.68 µs** with both exports imported and buffer device address enabled, **957.43 µs** with transfer-only imports and the feature disabled, and **1.56 µs** while the second export was CPU-mapped only. In the CPU-only control, the first read remained pending after the rewrite in **18/40** timed trials. All **320** timed and **320** synchronization-validated trials passed per configuration. The observed wait follows Vulkan import of the separate range on this driver. [AnyKyty report and RADV source links](https://github.com/simnJS/AnyPS5/issues/715#issuecomment-7367824593)

### Pending dependencies and delayed import

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, RX 6800 and Toolbox RADV 26.2.7. Two DMA-BUFs cover disjoint ranges of one memfd. The first copy references only the first export. While that queue fence was pending, I exported implicit dependencies separately from each DMA-BUF with `DMA_BUF_IOCTL_EXPORT_SYNC_FILE`.

At 8 MiB, the first export had a pending dependency in all 40 observations in each arm. The untouched second export had a pending dependency in **40/40** observations with both imported, **0/40** with the second CPU-mapped only, and **0/40** when the second import happened after filling it. The 64 KiB observations showed the same direction. The timings below include the second CPU write, its DMA-BUF handoff, any delayed Vulkan import, and completion of the prior fence. They stop before the second GPU copy.

| Range | Both imported up front | Import second after CPU fill |
| --- | ---: | ---: |
| 64 KiB | 39.99 µs | 56.28 µs |
| 8 MiB | 1,861.55 µs | 1,104.96 µs |

The deferred import itself took **45.00 µs** at 64 KiB and **73.96 µs** at 8 MiB. Both arms read back and checked the two patterns on the GPU. Each passed **320 timed** and **320 synchronization-validated** trials without validation or kernel GPU errors. This supports trying delayed import for larger hot ranges on this driver. It increased handoff time for the small range. The kernel observation establishes a pending dependency on the second handle. The exact attachment path inside RADV and the kernel remains unverified. [Results posted to AnyKyty #715](https://github.com/simnJS/AnyPS5/issues/715#issuecomment-7368527096)

A second sweep repeated the handoff test at seven sizes from 64 KiB through 8 MiB. Delaying import increased the 256 KiB median from **87.79 to 91.07 µs** and reduced the 512 KiB median from **181.57 to 114.62 µs**. The 1 MiB medians were **354.18 µs** with both imported up front and **188.83 µs** with delayed import. Each configuration passed **1,120 timed** and **1,120 synchronization-validated** trials. The two smaller intermediate points bracket the crossover under this workload and driver. [AnyKyty size sweep follow-up](https://github.com/simnJS/AnyPS5/issues/715#issuecomment-7368527096)

The table shows the median and interquartile range in µs for 40 timed samples per arm and size. The intervals overlap at 256 KiB and separate at 512 KiB. The result applies to the disjoint-export workload on this RX 6800 and RADV version. [Spread reported to AnyKyty](https://github.com/simnJS/AnyPS5/issues/715#issuecomment-7372458884)

| Range | Both imported up front | Import second after CPU fill |
| --- | ---: | ---: |
| 64 KiB | 37.52 (37.41–38.01) | 61.62 (59.93–64.65) |
| 256 KiB | 87.79 (86.43–94.27) | 91.07 (88.51–112.05) |
| 512 KiB | 181.57 (156.49–190.57) | 114.62 (112.14–122.74) |
| 1 MiB | 354.18 (335.16–362.29) | 188.83 (181.60–297.90) |
| 2 MiB | 584.81 (578.63–596.91) | 337.40 (329.22–377.36) |
| 4 MiB | 1,044.98 (1,028.55–1,066.03) | 620.23 (609.01–641.36) |
| 8 MiB | 2,107.39 (2,019.87–2,304.50) | 1,409.29 (1,347.60–1,509.88) |

### Single-buffer limit and title startup

**Run by** [@gmankab](https://github.com/gmankab) on a Radeon RX 6800 16 GiB, Xeon E5-2670 v3 and Fedora Linux 45. On Toolbox RADV 26.2.7, `vulkaninfo` reported `maxBufferSize = 0xfffffffc` and a 128 TiB sparse address space. I tested a local AnyKyty patch that capped the sparse mirror and its headroom probe at the per-buffer limit. The existing window table admitted 255 slots of 16 MiB, or 4,080 MiB. [AnyKyty base revision](https://github.com/simnJS/AnyPS5/commit/db7808f91d0812fe559831b496c2ca3abd4e0821)

| Check | Outcome |
| --- | --- |
| `kyty_shim_buffer_cache_pages` | Passed with Khronos validation 1.4.350 and zero VUIDs. |
| `kyty_shim_guest_host_dma_buf_sparse` | The fixed-size 4 GiB fixture skipped. With the test range sized to the admitted mirror, all sparse import checks passed with validation and zero VUIDs. |
| Linux native title startup, host RADV 26.2.6, DMA-BUF enabled | Exited 134 before the first frame. Startup requested one 5,434 MiB guest range spanning 340 windows, which the 255-slot mirror refused. The host GPU and storage guards remained clear. |

The two validation checks used Toolbox RADV 26.2.7. The startup check used the local capped production runtime and the Linux executable produced by the unmodified base relinker with Intel instruction conversion. REA inspected its ELF dependencies, and the sandboxed dynamic loader resolved them before the trial. A split mirror needs to handle a guest range that spans several Vulkan buffers. This remains a local experiment. [Result posted to AnyKyty](https://github.com/simnJS/AnyPS5/issues/736#issuecomment-7369299433)

### Split sparse-buffer transfer fixture

**Run by** [@gmankab](https://github.com/gmankab) on the RX 6800 with Fedora Linux 45 and Toolbox RADV 26.2.7. A game-free fixture reserved **6,120 MiB** of logical window space across two **4,080 MiB** sparse buffers. The existing window allocator handled the full reservation. The fixture bound blocks on either side of the boundary, copied a distinct pattern through both buffers and verified every returned byte. It also verified a bound block at the end of the reservation. Khronos validation 1.4.350 recorded zero VUIDs and zero synchronization hazards. [Result posted to AnyKyty #705](https://github.com/simnJS/AnyPS5/issues/705#issuecomment-7359398730)

This establishes capacity and transfer behavior across two buffers. The fixture uses separate mirror instances and leaves the current Linux native renderer's single-buffer addressing unchanged. Shader addresses, views and transfer scheduling still need a shared chunk layout before the title can use it.

### Split backing in a single GuestMirror

**Run by** [@gmankab](https://github.com/gmankab) on the RX 6800 with Fedora Linux 45 and Toolbox RADV 26.2.7. A local build put both storage buffers under one `GuestMirror`, with one guest window table and one sparse-bind timeline. The fixture mapped a **6,120 MiB** guest range across **4,080 MiB** and **2,048 MiB** Vulkan buffers. One sparse-bind request covered both sides of the boundary and the last block in the range. [AnyKyty base revision](https://github.com/simnJS/AnyPS5/commit/db7808f91d0812fe559831b496c2ca3abd4e0821)

Each selected device address matched the corresponding Vulkan buffer base plus its local offset. Copies preserved every byte across the boundary, including after releasing and rebinding both sides. Teardown removed all three bound blocks. The initial four-test run also exposed a fixture that expected a 4 GiB backing buffer. After adapting that assertion to the advertised limit, all four mirror tests passed with Khronos validation 1.4.350 and synchronization validation enabled. The logs recorded zero VUIDs, zero synchronization hazards and no GPU reset. [Result and integration discussion](https://github.com/simnJS/AnyPS5/issues/736#issuecomment-7373251412)

This test covered sparse backing and device address selection on the host. REA verified that the local Linux native executable declares `libkernel.prx`, `libSceAgc.prx` and `libSceAgcDriver.prx` as direct ELF dependencies. The fixture ran without a title.

I retested the backing-only contribution on AnyKyty `4aac7b2de4` using the same RX 6800 and Khronos synchronization validation. Its dedicated split test passed with zero VUIDs and zero synchronization hazards. The fixture explicitly requested the split layout. The title path needs buffer-local views, transfers and shader addresses before it can select that layout. [Exact backing-only PR](https://github.com/simnJS/AnyPS5/pull/756)

### Buffer-local mirror transfers

**Run by** [@gmankab](https://github.com/gmankab) on the RX 6800 with Fedora Linux 45 and Toolbox RADV 26.2.7. The local mirror transfer patch maps logical copy offsets to the backing Vulkan buffer for staged uploads, ordered uploads and readbacks. Buffer barriers use the selected handle and local offsets. A scatter job uses the device address of its destination buffer. A batch with a boundary-crossing copy uses transfer commands.

The **6,120 MiB** fixture interleaved ranges from the **4,080 MiB** and **2,048 MiB** buffers. It verified routed uploads with explicit physical reads, then verified routed downloads with explicit physical writes. The four mirror tests, `kyty_shim_buffer_cache_pages` and `kyty_shim_upload_batch_flush` passed with Khronos validation 1.4.350 and synchronization validation. The logs showed zero VUIDs, zero synchronization hazards and no GPU reset. [Transfer results posted to AnyKyty](https://github.com/simnJS/AnyPS5/issues/736#issuecomment-7373739646)

Separately, REA matched the title's direct-memory imports to the runtime exports. In one bounded call sequence, the Linux native executable allocated and mapped a **20 MiB** direct-memory range with **64 KiB** alignment. The larger **5,434 MiB** range came from the renderer's startup log. The title path still needs buffer views and shader addresses that can select the correct backing buffer.

### Three-buffer transfer validation

**Run by** [@gmankab](https://github.com/gmankab) on the RX 6800 with Fedora Linux 45 and Toolbox RADV 26.2.7. The follow-up used three **16 MiB** sparse buffers. One logical transfer covered the final block of the first buffer, the entire middle buffer and the first block of the third. Explicit per-buffer reads and writes independently verified every byte in each transfer direction. Teardown unbound the full test range.

All six focused tests passed with Khronos synchronization validation 1.4.350. The logs showed zero VUIDs, synchronization hazards or GPU resets. These were game-free tests of the local split-transfer branch. Open-world frame rate is still unmeasured. [AnyKyty test report](https://github.com/simnJS/AnyPS5/issues/736#issuecomment-7374094675)

### Buffer views at a split boundary

**Run by** [@gmankab](https://github.com/gmankab) on the RX 6800 with Fedora Linux 45 and Toolbox RADV 26.2.7. I rebased the transfer patch onto the branch from PR #756 and reran the two- and three-buffer transfer fixture. The view follow-up gives each physical backing buffer a wrapper with local offsets. Texture readback and cached draw arguments use the same range limits. Vulkan accepted an `R32_UINT` view on each side of the split. The renderer's selector refused a single view spanning both buffers. [AnyKyty view test report](https://github.com/simnJS/AnyPS5/issues/736#issuecomment-7375029828) · [Vulkan buffer view rules](https://docs.vulkan.org/refpages/latest/refpages/source/VkBufferViewCreateInfo.html)

The standalone split fixture, `kyty_shim_buffer_cache_pages` and `kyty_shim_upload_batch_flush` passed with Khronos synchronization validation 1.4.350. Both cache tests used a temporary fixture limit to select a **3 GiB** single buffer and legal probe headroom. The split fixture used the advertised buffer size limit. The logs recorded zero VUIDs, synchronization hazards and GPU resets. Title workloads still require shader-side lookup before they can use split backing.

REA also examined a second direct-memory routine from the Linux native executable. The code passes a caller-supplied length to virtual reservation, direct allocation and mapping, with **64 KiB** alignment for reservation. The runtime trace supplies the length for any particular invocation.

### Shader address lookup across split storage

**Run by** [@gmankab](https://github.com/gmankab) on the RX 6800 with Fedora Linux 45 and Toolbox RADV 26.2.7. The GPU fixture used a **48 MiB** logical mirror backed by **32 MiB** and **16 MiB** sparse buffers. The emitted shader returned addresses for a span crossing two windows of the first buffer and for a dword in each backing buffer. An independent GPU copy read the expected bytes. The emitted shader returned a null pointer for a single range spanning both buffers and for an inactive access.

The corrected fixture passes its SPIR-V through the validator before creating a Vulkan shader module. Five tests passed, including both sparse mirror fixtures, the BDA code-shape test and two shader-store checks. Khronos synchronization validation 1.4.350 reported zero VUIDs and synchronization hazards in the successful run. The fixture runs without a title.

I extended the shader probe to call the renderer's object reader with an eight-byte range split evenly across two Vulkan buffers. The direct pointer probe returned null for that range. The object reader took its per-dword path and returned the expected word from each buffer. Five focused tests passed on the RX 6800 with Toolbox RADV 26.2.7 and Khronos synchronization validation enabled. The log contained zero VUIDs and synchronization hazards. [Published boundary check](https://github.com/simnJS/AnyPS5/issues/736#issuecomment-7376699719) · [Vulkan device address bounds](https://docs.vulkan.org/refpages/latest/refpages/source/VkDeviceAddress.html)

#### The four validation replays from issue #736

**Run by** [@gmankab](https://github.com/gmankab) with Toolbox RADV 26.2.7 and Khronos synchronization validation 1.4.350. I enabled split backing in the same build for both attempts. With the Vulkan memory-report callback enabled, the depth-target control replay stopped during a userspace RADV allocation and the other three tests timed out. I then reran the four tests with `KYTY_DISABLE_DEVICE_MEMORY_REPORT=1`. [Published replay results](https://github.com/simnJS/AnyPS5/issues/736#issuecomment-7376699719)

| Test | Result with memory reporting disabled |
| --- | ---: |
| `kyty_shim_depth_target_alias` | Passed in 52.90 s |
| `kyty_shim_formatted_buffer_norm` | Passed in 4.96 s |
| `kyty_shim_buffer_bounds_replay` | Passed in 4.82 s |
| `kyty_shim_packed_buffer_format` | Passed in 4.80 s |

The successful replays logged 14 insertions of the Khronos validation layer. Their logs showed zero VUIDs, synchronization hazards and GPU resets. The pass applies to the callback-disabled configuration. AnyKyty's independent CI comparison for the underlying split-backing PR still shows two ASan cases that passed in the exact base run and failed in the PR run. [PR CI comparison](https://github.com/simnJS/AnyPS5/pull/756#issuecomment-7376221241)

A follow-up ran the formatted-buffer replay on the same GPU and Toolbox driver with a **2 GiB mirror backed by one Vulkan buffer**. The callback-enabled arm stopped at the same userspace RADV allocation site as the original **217-buffer** arm. With the callback disabled, the one-buffer replay passed in **1.54 seconds** with Khronos synchronization validation and zero VUIDs or synchronization hazards. The retained child logs from the three original CTest timeouts also report that allocation failure. Reducing the buffer count did not change the callback-enabled outcome. [Single-buffer control](https://github.com/simnJS/AnyPS5/issues/736#issuecomment-7377008310) · [Earlier Linux callback change](https://github.com/simnJS/AnyPS5/pull/645)

### Linux native startup with split storage and DMA-BUF

**Run by** [@gmankab](https://github.com/gmankab) on the RX 6800 with Fedora Linux 45 and host RADV 26.2.6. I ran two four-minute cold starts from the same saved state and runtime build, with the shader cache disabled. A local opt-in enabled split storage in both runs. The only runtime setting I changed between the runs was `KYTY_HOST_IMPORT_DMA_BUF`. Both created an **864 GiB** virtual mirror across **217** sparse Vulkan buffers, passed the earlier **5,434 MiB** reservation failure, advanced through Continue, and reached the animated loading screen. [AnyKyty startup report](https://github.com/simnJS/AnyPS5/issues/736#issuecomment-7375902731)

| Measurement | DMA-BUF off | DMA-BUF on |
| --- | ---: | ---: |
| First draw after guest entry | 10.70 s | 9.94 s |
| Completed VideoOut flips, seconds 90–210 after guest entry | 153 (1.275/s) | 149 (1.242/s) |
| Median device-local memory, frame-profile seconds 90–210 | 2,814 MiB | 830 MiB |
| Median process RSS, same interval | 5,227 MiB | 3,239 MiB |
| Bound sparse memory in the last report | 2,012.2 MiB | 28.4 MiB |
| Guest memory imports in the last report | 0 (0 MiB) | 795 (1,966.0 MiB) |
| Median renderer execute-thread idle time per frame, seconds 90–210 | 775.4 ms | 797.0 ms |

Both processes reached the time limit with loading artwork still on screen. Khronos validation 1.4.350 reported zero VUIDs, and the host logs showed no GPU or storage incidents. Synchronization validation was disabled for these title runs. The two results establish a reduction in memory use during loading. Open-world gameplay and frame rate remain unmeasured on this build.

#### Nine-minute DMA-BUF startup trace

**Run by** [@gmankab](https://github.com/gmankab) using the same local runtime, seed, host driver and validation settings as the DMA-BUF-on run above. I increased the limit to 540 seconds and sampled the title process's per-thread CPU counters every five seconds. The run reached the limit on the animated loading screen. Both host guards stayed clear, the package view detached, and Khronos validation logged zero VUIDs.

| Seconds after guest entry | Completed VideoOut flips per second | Median execute-thread idle fraction | Median draw calls per profiled frame |
| --- | ---: | ---: | ---: |
| 90–210 | 1.28 | 99.63% | 7 |
| 210–360 | 1.27 | 99.62% | 7 |
| 395–425 | 25.83 | 81.85% | 12 |
| 465–520 | 6.45 | 81.95% | 12 |

One thread with the host name `title-linux` used 98.1–98.5% of a CPU core in the first two intervals. The frame profiler recorded zero new pipeline compilations in those intervals. Process-wide read counters increased by 3.1 MiB during 115 seconds of early sampling and 499.1 MiB during 25 seconds of later sampling. These counters include cached reads and other file descriptors. The host sampling identifies the hot thread by ID. Its function and reason for using a core remain unverified.

A later run intended to resolve the hot thread's instruction samples was interrupted. The game scope outlived the profiler and the watchdog processes. I stopped the game scope, detached the read-only package view, and verified unchanged Btrfs device error counters. The incomplete profile has no usable samples.

#### Cache write-back during Linux native loading

**Run by** [@gmankab](https://github.com/gmankab) on the same RX 6800, Xeon E5-2670 v3, Fedora Linux 45 and host RADV 26.2.6. A shorter profile completed and recorded 2,102 userspace samples from the hot thread during seconds 65–160. The thread used about 97% of one CPU core. Its samples clustered in the runtime signal handler, its host memory reads, and three cache write-back loops in the converted title. This Xeon lacks CLWB, so the runtime handles those instructions in software. REA opened the converted ELF. Its instruction query timed out, and I confirmed the sampled sites against the ELF load mapping locally. [Runtime emulation change](https://github.com/simnJS/AnyPS5/pull/688)

I rebuilt the relinker at the tested AnyKyty base with the four commits from the merged upstream cache-flush PR. The two title executables differed by 44 bytes in eleven four-byte instruction sites. The converted modules were byte-identical. Both runs used the same runtime libraries, DMA-BUF setting, starting state, and cold shader configuration. The candidate also enabled the runtime CLWB diagnostic and logged zero events from it. [Upstream cache-flush conversion](https://github.com/boykopovar/AnyPS5/pull/26606)

| Loading measurement | Original conversion | Updated conversion |
| --- | ---: | ---: |
| First draw after guest entry | 10.91 s | 9.92 s |
| Completed VideoOut flips, seconds 65–150 after guest entry | 108 | 1,601 |
| Average completed flips per second over that interval | 1.27 | 18.84 |

The updated run progressed through later loading artwork and into first-scene shader preparation. It then exited with status 65 at the renderer's missing split-storage-offset check. The original run ended at its 170-second limit. Validation reported zero VUIDs, both host guards stayed clear, and the read-only package views detached. The presentation figures describe startup progress. Player control and open-world performance remain unverified.

#### Image heap and occlusion clients with split storage

**Run by** [@gmankab](https://github.com/gmankab) on the Radeon RX 6800 with Fedora Linux 45. I rebuilt the graphics runtime with the image-heap and occlusion range-address changes on the local split-mirror stack at `eec0d4eb70`. The title test used host RADV 26.2.6, DMA-BUF on, the same cache-flush conversion and cold starting state, and the Vulkan memory-report callback disabled. Only the graphics driver library changed in the staged runtime. REA verified the candidate library's identity and unchanged shared-library name and runpath.

The title passed the earlier mirror-address check. The trace recorded **16 image-heap fills** through the first heap statistics report that included scene work and a peak of **6,589 dispatches** in one profiler frame. It exited with status **139** after **308 seconds**. The last compositor capture was black. REA decoded the faulting instruction as a direct write to address zero. The caller also contains a deliberate fault path, which makes a fatal guest check plausible. The condition that triggered it is still unverified. Khronos validation 1.4.350 recorded zero VUIDs with synchronization validation disabled. Both host guards stayed clear, and the read-only package view detached.

I followed the caller in REA and matched its PLT calls against the ELF relocations and Kyty's exported symbol names. The path reads the cycle counter around a one-second `sceKernelUsleep` and decrements a retry counter when the monitored value stays unchanged. That supports the watchdog interpretation. This static check leaves the monitored work and the reason it stopped progressing unverified.

Seven focused CTest cases passed in each layout with Toolbox RADV 26.2.7, Khronos synchronization validation 1.4.350, and the memory-report callback disabled. The split-layout logs contained zero VUIDs and zero synchronization hazards. The single-buffer run logged **12** size-limit VUIDs because its logical **864 GiB** backing exceeded the reported per-buffer limit. These fixtures and the title trace do not establish controllable gameplay or open-world frame rate. [AnyKyty report](https://github.com/simnJS/AnyPS5/issues/736#issuecomment-7378332113)

#### Warm pipeline cache and GPU recovery

**Run by** [@gmankab](https://github.com/gmankab) with the same graphics runtime, game state, host driver and DMA-BUF setting. I combined the complete recipes captured during the two preceding runs and precooked them on the RX 6800. The precooker built **364 modules**, **117 graphics pipelines** and **161 compute pipelines** without reported failures. At launch, AnyKyty reported **113** graphics and **136** compute pipelines already known to the driver cache.

The first profiler frame with over 250 dispatches appeared at **129.818 seconds** after guest entry, compared with **247.700 seconds** in the cold trial. The warm trial's last completed flip was at **118.856 seconds** after guest entry. The hardware guard stopped the run after **190 seconds** when AMDGPU logged a graphics memory permission fault and a graphics-ring timeout. The kernel reset that ring successfully, Niri remained running, and the read-only package view detached. Storage error counters were unchanged. The userspace run logged zero VUIDs with synchronization validation disabled. It yielded no open-world FPS sample. [AnyKyty report](https://github.com/simnJS/AnyPS5/issues/736#issuecomment-7378332113)

#### Matching the headless shader cache to the split layout

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, the RX 6800, and host RADV 26.2.6. The warm run above restored **zero** translated shader modules from the precooked store. Its launch log selected a separate store because the precooker and renderer used different shader profiles. The serialized headers differed only in the split-mirror flag. The renderer still recorded driver-cache hits during startup.

I rebased the local split-mirror stack onto the AnyKyty revision with PR #763 and applied the local split setting in the headless precompiler at `87b6d8049d`. With the setting off and on, two headless runs built **364 modules**, **117 graphics pipelines** and **161 compute pipelines** each. Khronos synchronization validation 1.4.350 recorded zero VUIDs and synchronization hazards. The new split store's header matched the title's split store byte for byte. [Upstream base](https://github.com/simnJS/AnyPS5/commit/60fc9b4fcae5c7ba387afabaa0d94b8501987069)

A guarded **45-second boot check** restored **358 modules and 272 pipeline handles in 49 ms** from the prepared store's index. The manifest reported **363 cached modules**, **117 known graphics pipelines** and **162 cached compute pipelines**, with zero startup builds. Both host guards stayed clear, and the read-only package view detached after the time limit. The boot check was limited to validating cache reuse before scene loading.

#### Scene preparation with DMA-BUF disabled

**Run by** [@gmankab](https://github.com/gmankab) on the same RX 6800, Fedora Linux 45 and host RADV 26.2.6. I used the rebased graphics runtime, the matching precooked split store, DMA-BUF off and GPU markers enabled. The last completed flip was at **154.839 seconds** after guest entry. The first profile record with over 250 dispatches was at **165.509 seconds**. The kernel logged a graphics memory permission fault in the title process at **194.110 seconds** after guest entry, and the host guard stopped the test. The kernel reset the graphics ring successfully, Niri stayed active, and the package view detached with unchanged storage error counters. The title log recorded zero VUIDs with synchronization validation disabled.

Both the earlier DMA-BUF-on warm run and this DMA-BUF-off run encountered a graphics memory permission fault during scene preparation. Their runtime revisions, cache contents and diagnostics differ. They establish that disabling DMA-BUF alone was insufficient to reach gameplay in this setup. Neither run provided an open-world FPS sample. [AnyKyty report](https://github.com/simnJS/AnyPS5/issues/736#issuecomment-7378332113)

#### Complete layout probe and allocation fallback

**Run by** [@gmankab](https://github.com/gmankab) on the RX 6800 with Fedora Linux 45, Toolbox RADV 26.2.7 and Khronos synchronization validation 1.4.350. AnyKyty PR #756 now probes each buffer in the candidate layout, chooses a memory type shared by all buffers, and binds their final blocks. It tries the next logical size if the real renderer device cannot create the candidate. The single-buffer update guard checks its buffer handle atomically. [Updated AnyKyty PR](https://github.com/simnJS/AnyPS5/pull/756#issuecomment-7380583567)

The single-buffer and split-buffer CTest cases passed in **1.15 s** and **0.31 s** respectively, with zero VUIDs and synchronization hazards. The split fixture reserved **6,120 MiB** across buffers of **4,080 MiB** and **2,048 MiB**. It injected a failure on the second buffer and verified that a smaller layout using the same per-buffer cap worked. The single-buffer case verified that the guard forwards an update targeting a regular Vulkan buffer.

I also applied both fixes to the local runtime and repeated the **45-second warm title startup** on the same RX 6800 with Vulkan validation loaded. Only the AGC driver library changed. The full **864 GiB virtual layout** passed the probe with all **217** storage buffers. The new probe took **4.15 s** in this run. The earlier probe checked the first buffer in **32.5 ms**. The title restored **358 modules** and queued **272 pipeline handles** in **54 ms**. It stopped at the planned time limit before the Continue prompt, reported zero VUIDs, and left both the GPU and storage guards clear. This run measures startup only. [Layout probe changes](https://github.com/simnJS/AnyPS5/pull/756/commits/f8e4a759b7)

I dispatched the same Linux ASan workflow on the original PR head and its exact base, before the two review fixes. The original head had **20 failures out of 266 tests**. The base had **22 failures out of 265**. The 20 head failures match by name. The two additional base failures were ASan faults in `kyty_shim_compute_runtime_image_tables` and `kyty_shim_compute_runtime_image_table_wide`. Both tests passed on the original-head rerun and had failed on an earlier run of that head. The source of the intermittent failures remains unresolved. [Original head ASan](https://github.com/gmankab/simnjs-anyps5/actions/runs/47119861558/job/144300778279) · [Exact base ASan](https://github.com/gmankab/simnjs-anyps5/actions/runs/47119854859/job/144300765353) · [Maintainer follow-up](https://github.com/simnJS/AnyPS5/pull/756#issuecomment-7380583567)

### Exact non-fault readback with a valid mirror

**Run by** [@gmankab](https://github.com/gmankab) on the RX 6800 with Fedora Linux 45 and Toolbox RADV 26.2.7. I reran `kyty_shim_exact_nonfault_readback` with sparse support enabled in the fixture and a local mirror capped at 4,080 MiB. The test used the same capped runtime setup for the baseline and the cherry-picked readback PR. [Base source](https://github.com/simnJS/AnyPS5/commit/db7808f91d0812fe559831b496c2ca3abd4e0821) · [Upstream readback PR](https://github.com/simnJS/AnyPS5/pull/657)

| Build | Vulkan layers | Exit | First assertion |
| --- | --- | ---: | --- |
| Capped baseline | Khronos validation 1.4.350 with synchronization validation | 1 | The explicit non-fault ordered readback stalled behind an unrelated adjacent DMA write. |
| Capped baseline | Driver default | 1 | Same assertion. |
| Capped baseline plus PR #657 | Khronos validation 1.4.350 with synchronization validation | 1 | Same assertion. |

Both validated arms had zero VUIDs and zero synchronization hazards. Three host guards stayed clear. A separate CPU build ran during the baseline checks. The result covers this CP readback case. [Report on AnyKyty #721](https://github.com/simnJS/AnyPS5/issues/721#issuecomment-7370207315)

### Command-buffer readback and the fixture's host callback

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3, Radeon RX 6800 and Toolbox RADV 26.2.7. I tested local commit `91c087fa77`, which attempts priority readback for an ordered dirty indirect buffer and records tracked DMA destinations. The capped baseline and candidate both exited **1** at the adjacent-DMA assertion. Khronos synchronization validation recorded zero VUIDs and zero synchronization hazards in both arms. REA checked the fixture executable's shared-library dependencies. The runs used the unpatched test libraries that export the fixture entry point. [AnyKyty report](https://github.com/simnJS/AnyPS5/issues/721#issuecomment-7370207315)

At the fetch, the debugger recorded PFP sequence **2**, executed sequence **3**, and a last operation with unknown guest-memory effects at sequence **4**. The indirect buffer was GPU-dirty, with zero pending exact-range scheduler writes and a clean texture range. The test posts its gate through `GuestGpu::SendCommand`, which classifies the callback's memory effects as unknown. The candidate waited on that execution dependency and the fixture stopped before its later overlap and remap cases. [Host callback implementation](https://github.com/simnJS/AnyPS5/blob/db7808f91d0812fe559831b496c2ca3abd4e0821/core/kyty/graphics/guest_gpu/graphicsRun.cpp#L1164)

### Current stock Linux native title startup

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45 with a Radeon RX 6800, Xeon E5-2670 v3 and host RADV 26.2.6. I built the relinker and all 413 runtime libraries from AnyKyty `05bf39b7ac16`. The fresh offline precook prepared **364** shader modules and **278** pipelines. The guarded title run used that copied seed with DMA-BUF off. It loaded the cache index with **358** modules and **272** pipeline handles, accepted Continue, and showed the illustrated loading screen. [Exact AnyKyty source](https://github.com/simnJS/AnyPS5/commit/05bf39b7ac16cc02241359b829ca81f340912fca)

Khronos validation reported `VUID-VkBufferCreateInfo-size-06409` when the runtime requested one **864 GiB** virtual sparse buffer. The driver advertised a maximum of **4,294,967,292 bytes**. I stopped the title after **122 s** to keep this configuration out of the gameplay benchmark. Both host guards stayed clear, Btrfs counters matched and the read-only view detached. This repeats the single-buffer validation finding on the current branch. [Split-mirror PR](https://github.com/simnJS/AnyPS5/pull/756)

### Rebased split mirror and relative VGPR fixtures

I rebased the local split-mirror integration onto `05bf39b7ac16` and applied the measured relative VGPR patch. The resulting local build, `b40b5734a3`, passed four focused tests on the RX 6800 through Toolbox RADV 26.2.7. CTest initially reported four passes even though the sparse-import test logged the same oversized-buffer VUID with split mode off. I repeated all four with `KYTY_LOCAL_SPLIT_MIRROR=1`. The sparse-import fixture probed **217 storage buffers** for the **864 GiB** virtual mirror. The four tests passed with Khronos synchronization validation active, zero VUIDs and no host GPU guard events. These checks cover split shader addresses, sparse DMA-BUF import, virtual buffer layout and relative VGPR lowering. [Split-mirror source](https://github.com/simnJS/AnyPS5/pull/756) · [Relative VGPR source](https://github.com/simnJS/AnyPS5/pull/771)

### December 4 merged mirror fixtures

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800 with Toolbox RADV 26.2.7. I built both mirror-shadow fixtures directly from `8bac3604ab`, after the split-mirror and template descriptor PRs landed. CTest passed both in **1.56 s** total with the Khronos layer loaded, zero VUIDs and zero reported synchronization hazards. The split fixture reported a **6,120 MiB** reservation across two buffers. This was a Vulkan fixture test. It supplied no title FPS or matched DMA-BUF measurement. [Exact AnyKyty revision](https://github.com/simnJS/AnyPS5/commit/8bac3604ab83d7cf7f938a943312af059112eabd) · [Split-mirror PR](https://github.com/simnJS/AnyPS5/pull/756) · [Template descriptor PR](https://github.com/simnJS/AnyPS5/pull/778)

### December 4 allocator budget preflight

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45 with a Radeon RX 6800 and Toolbox RADV 26.2.7. The unpatched `8bac3604ab` build failed `kyty_shim_buffer_budget_preflight` after retrying the main allocator without the budget flag. The same revision with PR #785 applied passed the fixture in **8.60 s**. The loader inserted Khronos validation 1.4.350 in both runs with synchronization validation enabled. Each run logged `VUID-VkBufferCreateInfo-size-06409` during setup of the **864 GiB** sparse mirror. The GPU guards stayed clear. [Baseline revision](https://github.com/simnJS/AnyPS5/commit/8bac3604ab83d7cf7f938a943312af059112eabd) · [RX 6800 result on the allocator PR](https://github.com/simnJS/AnyPS5/pull/785#issuecomment-7396034065)

### December 4 split-mirror transfer routing

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45 with a Radeon RX 6800 and Toolbox RADV 26.2.7. The split-transfer branch `67a489106e` on AnyKyty `8bac3604ab` passed both mirror-shadow fixtures. The extended test compared per-buffer reference copies against logical transfers in both directions, across two and three backing buffers. One range covered the full middle buffer. Khronos synchronization validation 1.4.350 was active and logged zero VUIDs and zero synchronization hazards on both revisions. The tests establish transfer routing in the fixture. Using split backing for the title still requires renderer buffer-local views and addresses. [AnyKyty transfer PR](https://github.com/simnJS/AnyPS5/pull/791) · [RADV mirror issue](https://github.com/simnJS/AnyPS5/issues/736)

### December 4 physical buffer views

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45 with Radeon RX 6800 and Toolbox RADV 26.2.7. The local view branch `33807f1c1e` uses a distinct Vulkan buffer wrapper for each backing and checks the range and offset at the buffer boundary. Its typed view test checked both buffers and refused one view that spanned the boundary. All **four** selected CTest cases passed on both the transfer baseline `67a489106e` and the candidate, with Khronos synchronization validation active. Both builds logged the existing `VUID-VkBufferCreateInfo-size-06409` once in the page-cache test and once in the upload-batch test. Both mirror-shadow tests logged zero VUIDs and all four tests logged zero synchronization hazards. The comparison covers the renderer's view selection. The title still needs shader address integration before it can use split backing. [Transfer dependency](https://github.com/simnJS/AnyPS5/pull/791) · [RADV buffer-size issue](https://github.com/simnJS/AnyPS5/issues/736)

### December 4 current AnyKyty split-mirror integration

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45 with Radeon RX 6800, Toolbox RADV 26.2.7 and Khronos validation 1.4.350. The local revision `61d7fc870a` applies split transfers, physical buffer views and shader address translation on AnyKyty `19bac5e1b`. With `KYTY_LOCAL_SPLIT_MIRROR=1`, all **four** tests passed in **18.20 s**. They cover shader addresses across a backing boundary, sparse DMA-BUF import, split-buffer transfers and default mirror sizing. The DMA-BUF test reserved **864 GiB** of virtual space across **217** Vulkan buffers. Synchronization validation was enabled with zero VUIDs and zero synchronization hazards, and the host GPU guard stayed clear. This was a standalone hardware fixture run. Open-world rendering and the xmem FPS comparison remain unverified. [AnyKyty base](https://github.com/simnJS/AnyPS5/commit/19bac5e1b7ab01963ef12fc212e1ae37f478fa96) · [Transfer dependency](https://github.com/simnJS/AnyPS5/pull/791)

### December 4 integrated Linux native DMA-BUF title runs

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800 with host RADV 26.2.6. Both runs used the **413** runtime libraries built from local revision `61d7fc870a`, the same relinked executable and save/cache seed, a read-only package view, and split sparse backing. The launcher changed `KYTY_HOST_IMPORT_DMA_BUF` between runs. Khronos validation loaded in both runs with synchronization validation disabled. No Vulkan VUIDs were logged. [AnyKyty base](https://github.com/simnJS/AnyPS5/commit/19bac5e1b7ab01963ef12fc212e1ae37f478fa96) · [Split transfer PR](https://github.com/simnJS/AnyPS5/pull/791)

| Diagnostic | DMA-BUF off | DMA-BUF on |
| --- | ---: | ---: |
| Observed title runtime | 256 s, stopped by guard | 275 s, reached timeout |
| Last guest-host import counter | 0 successful | 15,726 successful |
| Peak reported process VRAM | 8.89 GiB | 4.88 GiB |
| Last visible output | Black after illustrated loading | Black after illustrated loading |

Both runs accepted Continue. The off run logged a graphics page fault, and the kernel logged a graphics ring timeout shortly afterward. The on run produced no GPU or storage guard events. It started because the launcher check failed to stop the pair after the off fault. I corrected the check and verified that it rejects another launch with the saved fault record before starting the title. Both package views detached.

These are individual startup observations. The arms did not reach a matched controllable scene, so the memory counter difference cannot establish an xmem saving at equal gameplay progress. Neither run supplies open-world FPS.

### December 4 sparse DMA-BUF fixtures after the transfer merge

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800 with Toolbox RADV 26.2.7 and Khronos Vulkan validation with synchronization validation enabled. I rebased the local split-mirror integration onto AnyKyty `4d4c33aba6` after the split-backing transfer merge. [AnyKyty transfer PR](https://github.com/simnJS/AnyPS5/pull/791)

The initial revision `b89082a2bb` passed five checks. The upload-batch fixture stopped on an invalid copy range because it read from the first backing buffer regardless of which backing contained its guest address. The fixture revision `a3141b6eda` resolves the appropriate readback buffer and uses mirror-wide offsets to construct the staged uploads.

The repeat passed all six cases. The sparse import fixture enabled DMA-BUF and the other five ran with the import option disabled. CTest reported zero skips and failures. The logs contained no Vulkan validation findings or GPU guard events.

| Fixture | Time |
| --- | ---: |
| Split shader addressing | 0.66 s |
| Sparse guest-host DMA-BUF import | 8.68 s |
| Buffer-cache pages | 8.39 s |
| Upload-batch staging flush | 8.32 s |
| Split mirror buffers | 0.57 s |
| Default mirror sizes | 8.03 s |

The timings describe fixture duration. Open-world FPS and the in-game DMA-BUF comparison still require a matched controllable scene.

### December 4 Linux native DMA-BUF-enabled startup

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800. I built the relinker and all **413** runtime libraries from local revision `a3141b6eda`, used a copy of the earlier cache seed, and ran with the split mirror and DMA-BUF enabled. Khronos validation was enabled with synchronization validation disabled for the title. The game package view was read-only.

The run accepted Continue and reached the **275 s** test limit. The sampled and final compositor captures showed the illustrated loading sequence. Between **220.201 s** and **259.923 s** the frame profile recorded **53** presentations, or **1.31 presentations per second** over the 52 intervals, with a median interval of **760.6 ms**. The profile classified a median **752.8 ms** in its other bucket, which leaves the wait's cause unresolved.

The final import summary counted **791** successful guest-memory imports totaling **1,970.3 MiB**, with **zero** refused. Peak reported process VRAM was **0.827 GiB**. The GPU and storage guards stayed clear, the device counters matched, and the package view detached after the run. This startup is at a different stage from the earlier runs, so the VRAM values cannot establish a DMA-BUF saving at equal gameplay progress. Player control and open-world FPS remain unmeasured.

### December 4 cache-flush conversion backport

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800. REA found the same **56** load-time dependencies and **737** dynamic imports in the earlier cache-flush executable and the newer conversion used in the previous startup. The executables differed by **44 bytes** at eleven sites in executable segments. Both bundled modules were byte-identical.

I backported the four upstream relinker commits to AnyKyty `d86e35b5d3d` and kept their original authors. The baseline and candidate each passed **1,133 of 1,134** checks. Both failed the same Windows quoted response-file test under the Toolbox Clang. A focused candidate repeat passed all five conversion, instruction matcher, and trampoline checks. The candidate recorded ten `CLWB` substitutions and one `CLFLUSH` substitution and produced the same main executable and bundled modules as the earlier cache-flush build. [Upstream conversion](https://github.com/boykopovar/AnyPS5/pull/26606) · [AnyKyty backport](https://github.com/simnJS/AnyPS5/pull/809)

### December 4 extended DMA-BUF startup with the cache-flush conversion

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800. I reused the **413** runtime libraries from `a3141b6eda`, the previous cache seed and the DMA-BUF-enabled settings. I used the cache-flush executable from the tested backport at `3fe267b505d` and set a **780 s** limit. [Relinker backport](https://github.com/simnJS/AnyPS5/pull/809)

The game accepted Continue. Its frame profile recorded **126** illustrated loading-screen presentations during the **220–260 s** interval, or **3.25 presentations per second**. The final import summary counted **11,832** successful guest-memory imports totaling **3,841.9 MiB**, with **zero** refused. Peak reported process VRAM was **5.493 GiB**. The final compositor capture showed a shader compilation notice. The last compute pipeline creation in the log completed in **11.61 s**. The log gives no causal link between that pipeline and the fault that followed.

The guard stopped the title at about **309 s** after AMDGPU reported a graphics page fault. The kernel later reported a graphics ring timeout and successful ring reset. Niri was responsive. The disk counters matched, and I detached the disconnected read-only FUSE view and verified its absence in the mount table. The local launcher now checks the mount table directly when cleaning up. This run supplied neither a controllable scene nor a matched DMA-BUF comparison.

### December 4 compute and DMA-BUF fixtures on the newer renderer

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800 with Toolbox RADV and Khronos validation. I rebased the split-mirror integration onto AnyKyty `d86e35b5d3d`, which includes changes to deferred resource-table reads during compute pipeline preparation. The tested local revision was `1c78bf8eff0`.

All nine game-free fixtures passed, covering split shader addressing, sparse DMA-BUF import, buffer-cache pages, upload-batch staging, both mirror sizing cases, compute dispatch modes, compute call programs, and generic compute variants. The sparse import fixture enabled DMA-BUF. The loader selected the RX 6800 and loaded Khronos validation with synchronization validation enabled. No fixture was skipped, and no Vulkan validation findings or GPU guard events were logged. The graphics page fault from the title run remains unresolved.

### December 4 allocation history and title timeout

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800. The runtime used all **413** libraries from local revision `1c78bf8eff0`, based on AnyKyty `d86e35b5d3d`, and the tested cache-flush conversion. DMA-BUF and the split mirror were enabled. The title used host RADV 26.2.6. I kept RADV's allocation history on the SSD and verified in a separate sparse DMA-BUF fixture that Mesa's address lookup found a known mapping at the corresponding timestamp. The compute fixture also passed with allocation logging on both host and Toolbox RADV. [RADV allocation diagnostics](https://docs.mesa3d.org/drivers/amd/hang-debugging.html)

The first launcher attempt ended before starting the title because the nested compositor socket path exceeded the Unix socket limit. With a shorter SSD scratch path, the game accepted Continue, showed the illustrated loading sequence and exited on a CPU null write after **261 s**. REA matched the return address to a callback invoked when the title's progress timestamp stops advancing. A similar stop has been reported in the console address layout. The callback identifies how the title stopped. Its trigger remains unresolved. [KytyPS5 startup report](https://github.com/KytyPS5/KytyPS5/issues/2600)

The final unfinished frame had been in flight for **54.1 s** at collection time. The guest thread accumulated **30.7 s** of label waits and **13.2 s** of readback. The render execution thread accumulated **13.8 s** of pipeline compilation waits. The threads overlap. The earlier cache seed restored **zero** shader modules, and **364** were built during startup.

The run recorded **12,599** successful DMA-BUF imports totaling **4,013.0 MiB**, zero refused imports and **25,545** driver allocation-history records. It logged no AMDGPU page fault or reset and no storage guard event. The two earlier GPU faults reported the same permission status at distinct GPU addresses, and neither run retained allocation history. The game did not reach player control, so this test yields no open-world FPS or matched DMA-BUF comparison.

### December 4 repeat with a seed from the same runtime

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800 with host RADV 26.2.6. I used the same executable, runtime, save files and DMA-BUF setting. The seed came from the preceding run's shader, pipeline and driver caches. The loader restored **408** shader modules and built **45** during startup, compared with **zero** restored and **364** built in the preceding run. The last completed presentation moved from **199.0 s** to **221.6 s** after guest entry. These are loading-stage timings.

The GPU guard stopped the title at **259 s** after the kernel reported another graphics permission fault. The final partial frame accumulated **27.5 s** of guest label waits and **17.0 s** of render-thread pipeline compilation waits. A compute pipeline with **284,657** SPIR-V words completed creation in **11.9 s** shortly before the fault. I compared its saved cache file with the corresponding file from the earlier extended DMA-BUF run. The files were byte-identical, and the earlier run logged the same variant taking **11.6 s** to compile before a fault at a different GPU page. The runtime logs do not identify the submission responsible for either fault. The kernel reported a successful ring reset. Niri responded after the run, the storage counters matched, and the read-only package view detached.

The **20,022** RADV history records contain no allocation or virtual mapping for the kernel's reported page. The lookup returned the same result at both recorded monotonic cutoffs. One virtual reservation overlaps the page after masking addresses to 40 bits. The reservations cover **84.4%** of that reduced address space, and no backing was logged at that offset. The overlap gives little evidence for an address-width bug. The source of the access remains unknown. The latest sampled import summary recorded **10,368** successful imports and zero refused. This run supplied no player-controlled open-world sample. [RADV allocation diagnostics](https://docs.mesa3d.org/drivers/amd/hang-debugging.html)

### December 4 split-mirror replay fixtures after the LOD merge

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800 with Toolbox RADV 26.2.7. I rebased the local split-mirror stack onto AnyKyty `7e5c614194`. The first build failed because the newly merged replay batching path still accessed a single backing buffer. Local revision `2d6d6bd1651` uses the guest mirror to resolve offsets and breaks staged writes into contiguous spans for the existing copy path. [Replayed-write batching](https://github.com/simnJS/AnyPS5/pull/806) · [LOD fix](https://github.com/simnJS/AnyPS5/pull/808)

All **11** fixtures passed with Khronos synchronization validation enabled. The sparse import case enabled DMA-BUF. None of the fixtures was skipped, and there were no validation findings or GPU guard events. The two runtime image-table cases passed on this RX 6800 setup. They also appear in the upstream lavapipe failure report, which uses a different driver and build. [Upstream lavapipe job](https://github.com/simnJS/AnyPS5/actions/runs/47342089188/job/145072768308)

| Fixture | Time |
| --- | ---: |
| Split mirror address | 0.62 s |
| Sparse guest-host DMA-BUF import | 11.36 s |
| Buffer cache pages and replayed writes | 11.61 s |
| Upload-batch staging flush | 11.11 s |
| Compute dispatch modes | 0.07 s |
| Compute call program | 0.06 s |
| Runtime image tables | 0.07 s |
| Wide runtime image table | 0.13 s |
| Split mirror buffers | 0.63 s |
| Default mirror sizes | 10.93 s |
| Generic compute variants | 0.06 s |

These are game-free fixture times. The rebased build has no in-game result in this report.

### December 4 timeout caller and guest clock checks

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800. I followed the earlier startup stop through another stack frame with REA. It reaches a generic guest thread entry wrapper whose cleanup obtains the current thread handle. I resolved the timeout routine's imports against the runtime to confirm that it reads the guest TSC, gets its frequency, and sleeps through the kernel API. The stack identifies the thread wrapper and timeout path. The work that stopped advancing remains unidentified.

I built all **413** runtime libraries from local AnyKyty `2d6d6bd1651` and ran the **10** existing guest process-time cases. The process clock, counters, TSC and native `RDTSC` cases passed, including the scaled and delayed variants. These fixtures verify the timing interfaces in isolation. [Guest process-time fixtures](https://github.com/simnJS/AnyPS5/blob/7e5c614194/core/libs/tests/GuestProcessTime.cpp)

### December 4 guarded DMA-BUF startup on the replay batching fix

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800 with host RADV 26.2.6. I used local runtime `2d6d6bd1651`, the tested cache-flush conversion, the same save files and a copy of the preceding run's shader and driver caches. This build rejected the translated shader store because its stamp differed. Startup rebuilt **456** modules. It recognized **222** graphics pipelines and reused **212** compute pipelines.

The game accepted Continue. The last completed presentation was at **198.4 s** after guest entry. At the final recorded sample the next frame was still incomplete after **26.0 s**. During that frame the guest thread accumulated **17.5 s** of label waits and **6.8 s** of readback time. The render execution thread recorded **2.1 ms** of pipeline compilation waits. The compute program that took over 11 s to compile late in two earlier runs had a different variant on this build and compiled during startup. The stall snapshot setting produced no snapshot before the guard stopped the game.

AMDGPU reported a graphics permission fault. The GPU guard stopped the run at **228 s**, the kernel reported a successful ring reset and Niri responded afterward. Storage counters matched and the read-only package view detached. The latest sampled DMA-BUF summary recorded **11,842** successful imports totaling **3,841.1 MiB**, with zero refused. The run supplied no player-controlled scene.

The **22,032** RADV history records contain no allocation or mapping at the reported fault page. I compared the kernel addresses from this and the two earlier DMA-BUF-enabled graphics faults. The three pages span **23.25 MiB** and each is **32 KiB** into its respective **64 KiB** block. Both recorded allocation histories place their lowest buffer well above the reported pages. The matching offset narrows the comparison, but the logs still leave the source of the GPU addresses unresolved. [RADV allocation diagnostics](https://docs.mesa3d.org/drivers/amd/hang-debugging.html)

### December 4 game-free address fixture follow-up

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800 with Toolbox RADV 26.2.7. The buffer device address shader-shape check passed in **0.27 s**. The synthetic load-forms replay stopped in RADV on the CPU while the runtime was importing host memory. The kernel GPU guard stayed clear. I stopped the remaining replay cases after the failure. The CPU stack identifies the allocation path for this fixture. The cause of the title's GPU page fault remains unresolved.
