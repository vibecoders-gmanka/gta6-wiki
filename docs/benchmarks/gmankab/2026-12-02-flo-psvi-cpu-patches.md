# PSVI CPU patches through the first 3D transition

**Tester** [@gmankab](https://github.com/gmankab). **Hardware** Radeon RX 6800 16 GB, Xeon E5-2670 v3, 48 GB DDR4. **Runtime** Linux native on Fedora Linux 45 with stock RADV 26.2.7. I ran PS5 build 01.002.001 from a read-only package view and a fresh copy of the same 1,242-module shader store in both runs.

Both runs used PSVI `56b6d323` (upstream `2602aa02` plus the queue teardown fix), Kyty `6a8dc213`, the image heap, deferred readback, and polling queue completion. The repeat enabled Kyty's existing `--amd-cpu` option after a Toolbox refresh. I restored the missing Pillow dependency and restarted the image matcher while the title was showing Continue. The option changes several instruction families. [Upstream renderer](https://git.disroot.org/flo/kyty/commit/2602aa02f1e46bbd927412efd494ca3ba7c32a96) · [Merged shutdown fix](https://git.disroot.org/flo/kyty/pulls/270) · [Earlier CPU flag test](ps5-kytyps5-startup.md)

The stock run logged a `CLWB` trap on the Xeon. REA disassembly and the loader log identified the guest's cache-line writeback loop. I resolved the hottest native sample address through the linker map to Kyty's host exception handler. The stock eight-second profile recorded 269 samples at three guest loop addresses. The repeat reported 10 native `CLWB` replacements and an eight-second sample found zero at those same addresses. The captures occurred at different times after Continue, about 30 and 60 seconds respectively. The repeat also showed the illustrated loading screen at about **30 presentations per second** across the full reports from 95 to 150 seconds.

| Measurement | CPU patches off | CPU patches on |
| --- | ---: | ---: |
| First heavy 3D report since launch | 400.5 s | 239.7 s |
| Subsequent sampled span | 59.6 s | 55.4 s |
| Reported flips in that span | 31 | 41 |
| Flips per second | 0.52 | 0.74 |
| Refused operations / released operations | 122,846 / 131,042 (93.75%) | 156,346 / 163,215 (95.79%) |

I used the first report with at least 10,000 released and 5,000 refused operations as the transition marker. The totals exclude that partial transition report and use the subsequent complete reports through the first minute. Refusals and lowering counters can include work carried across interval boundaries. Both windows were black after the transition and at the 900-second cap. Neither run logged an AMDGPU fault, ring timeout, or reset. Both read-only package views detached. The CPU-patched run recorded 979 flips after the transition marker through the final report at 895.1 seconds, with 2,486,705 refused operations out of 2,679,711 released.

The flag reduced time to the first heavy 3D report by **160.8 seconds**. Black presentations and cascades from page-table writers that failed to render still blocked visible gameplay. These runs did not produce an open-world FPS measurement.

Both runs left linked call programs disabled. At 610.7 seconds in the CPU-patched run, PSVI continued to report refused call programs and page-table writers. Its later root diagnostic attributed 1,985 same-frame dependent refusals in one frame to a call program that could not supply a module. The remaining suspected causes include writer refusals and dependency limits even when the call-program option is enabled.

## Version 6 with linked call programs

I built PSVI `bff39d02` with Kyty `25c524a8` and our Linux PIC allocator fix. The renderer reused the ABI 1.8 translator archive after I verified its source was identical in the two Kyty trees. The Linux native build passed **151 Rust tests** and left two opt-in tests ignored. The RX 6800 four-frame replay with Vulkan validation and the supplemental capture pages lowered 54 of 58 released operations on its final pass. Async compilation skipped the other four. That replay logged zero validation errors. [Renderer changes](https://git.disroot.org/flo/kyty/pulls/332) · [Guest-clock interface](https://git.disroot.org/flo/kyty/pulls/314)

The first launch invalidated the copied shader store when the translator stamp changed. I stopped that launch and retranslated the old store into a fresh copy. Kyty verified **all 1,242 modules** and their plans in **17.9 seconds**. The next run read that verified store, enabled `--amd-cpu` and `PSVI_RENDER_CALL_PROGRAMS=1`, and kept async shader compilation. Continue matched at **35.2 seconds**.

The first heavy 3D report arrived at **155.0 seconds**. In the next **60.1 seconds** the guest reported **147 flips**, PSVI refused **182,632 of 206,343 operations (88.51%)**, and **7,630** additional operations were skipped while pipelines compiled. The window went black. At 220 seconds PSVI had compiled and persisted **20** linked programs. Its root census attributed **178,477** later dependency hits to a writer that had no compiled module. The renderer, emulator, and linked-call setting changed together between the version 5 and version 6 runs. [Upstream synchronous resolve work](https://git.disroot.org/flo/kyty/pulls/324)

At **04:00:43 local time**, RADV reported `VK_ERROR_DEVICE_LOST`. The host logged a graphics-ring timeout for `kyty_emulator` and two uncorrectable non-fatal PCIe error reports, then reported a successful ring reset. The process exited with status 3 and the package view detached. Niri stayed running. This incident identifies the affected run and the recovery outcome. The trigger within the submitted GPU work remains unknown.

The new Toolbox journal query had missed the host entries. I moved the kernel guard into a host-side test launcher and verified that it detects all three historical matches and permits a benign scope to exit normally. The synchronous live trial remains pending. The compile-service fixtures for synchronous request prioritization and for waiting on an urgent build passed.

## Synchronous compilation in the four-frame replay

After the host reported the ring reset and the kernel log remained clear, I ran only the existing bounded replay on the RX 6800. I used identical copies of the verified shader store, the same supplemental capture pages, and the host journal guard for each run. In the matching final reports, async compilation lowered **54 of 58** operations and skipped **four** while waiting for pipelines. Sync lowered **all 58** with zero pipeline skips. Both exited normally, with zero Vulkan validation errors and zero host guard matches. This measures four captured frames. The synchronous live game remains untested. [Upstream synchronous resolve](https://git.disroot.org/flo/kyty/pulls/324)

## One DMA-BUF import for multiple guest buffers

I added range binding to PSVI's DMA-BUF wrapper so buffers can share the Vulkan allocation from the first import. The test used two logical devices on the RX 6800 with stock RADV 26.2.7. Two 4 KiB ranges shared one Vulkan import, both carried device addresses, and each returned both coherent CPU writes. After dropping both Rust buffer owners and collecting deferred garbage, the last recorded GPU copy still wrote the expected bytes to the second CPU-mapped range. The test rejected a misaligned sibling and reported zero Khronos validation errors. The Vulkan library suite passed **37 tests**, and the real-translator FFI suite passed **115 tests**. Live PSVI still needs Kyty to supply the exported backing and order GPU access to it. [Kyty pull request](https://git.disroot.org/flo/kyty/pulls/338) · [Existing Kyty renderer implementation](https://git.disroot.org/flo/kyty/commit/fe9b11f3602f3ea6f424d1ee9f6d4342141166ab)

## Replay after the DMA-BUF merge

Kyty merged the shared DMA-BUF import in PR #338. I built PSVI `901ca8c9` with the same C++ ABI 1.8 translator archive from the comparison above, then replayed the same four-frame capture on the RX 6800 with stock RADV **26.2.7** and Vulkan validation. Async and sync each lowered **58 of 58** released operations, with **eight submits** and zero pipeline skips. The older async run lowered **54 of 58**. The current two runs recorded zero flips, Vulkan validation errors, and host GPU faults. These counts measure offline renderer progress. [Kyty PR](https://git.disroot.org/flo/kyty/pulls/338) · [Pinned PSVI revision](https://git.disroot.org/flo/kyty/commit/901ca8c900980f30a9b2a123e6fd4858959ec882)

## Linux native validate-mode transition

I built PSVI `c55eb69e` and its pinned Kyty `9a9c8ddc` with the Linux PIC allocator fix. REA confirmed eager loading of the interface v6 plugin on the host with optional glibc static TLS set to zero. The linked translator reported ABI **1.8** and both Rust binding tests passed. I ran the title on the RX 6800 with host RADV **26.2.6** and the 1280×720 Wayland window. The run used PSVI validate mode, the Rust walker, asynchronous shader compilation and GPU timing. Vulkan guest backing was off. The revision reset the copied shader store, and the renderer translated shaders from cold. [PSVI revision](https://git.disroot.org/flo/kyty/commit/c55eb69e3313ea90f1d979925d2bdfdb9cf689c9) · [Pinned Kyty source](https://git.disroot.org/flo/kyty/commit/9a9c8ddc234546f71d8ac9def6e61487860d813b)

The build passed Continue and presented the illustrated loading sequence at about **30 FPS**. After the 3D transition, five reports ending at title seconds **228.7–269.5** contained five guest flips and zero window presentations. PSVI lowered **1,001 of 26,568** released operations, about **3.8%**, and reported **25,502** refusals. In the sample ending at **269.5 s**, the frame took **9.59 s**, with **8.81 s** in resolve, **25.08 ms** in unit waits and **20.90 ms** of measured graphics-engine work. It rendered zero draws. The captured window remained black.

REA sampled the running process for **8.02 s** during the transition. It used **70.2 CPU-seconds**. Its four shader compilation threads used **31.37 CPU-seconds** in total and the scan thread used **4.73 CPU-seconds**. In a separate 15-second sample, the source SSD read **182.4 MiB** and had requests outstanding for about **33%** of the interval. These samples cover different intervals of the same launch. Playable open-world performance remains unmeasured.

The cold launch reached its **900 s** limit. The last report with window presentations ended at **219.2 s**, bringing the window counter to **9,397**. From that report through the last report at **895.0 s**, PSVI processed **653** more guest flips and presented zero new window images. It lowered **158,594 of 1,870,700** released operations, about **8.5%**, and logged **4,242** skips while waiting for pipelines or shader readers. The kernel and storage guards recorded zero faults. The package view detached and the original seed checksums matched.

I copied the completed pipeline cache into a new seed with the same save and host shader cache. REA verified that the copied **349.82 MB** shader store opened with **3,331 modules**. The warm replay uses the same binaries and enables diagnostics for refused operations, page-table writers and the first eight eligible display-buffer flips. [Upstream refusal diagnostics](https://git.disroot.org/flo/kyty/src/commit/c55eb69e3313ea90f1d979925d2bdfdb9cf689c9/docs/tasks/M2-world-frame-refusals.md)
