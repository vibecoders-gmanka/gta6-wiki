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

The first replay reset its copied shader store. I had copied the emulator without preserving its modification time. Kyty uses that time in the store stamp, and the stamp difference matched the executable timestamps exactly. I stopped that replay and copied the executable again with `cp -a --reflink=always`. The corrected launch indexed all **3,331** modules and loaded **1,185** earlier live keys. The original seed files passed their checksum checks before each launch. [Kyty store stamp implementation](https://git.disroot.org/flo/kyty/src/commit/9a9c8ddc234546f71d8ac9def6e61487860d813b/src/graphics/host_gpu/renderer/pipeline/pipelineSerialization.cpp)

In the corrected replay, PSVI rejected all eight traced 3D flips. Five reported `refused-writer` and three reported `stale`. Each frame had two draws that wrote the display buffer. The same draw, using pixel module `9e0f4e87f92be32b` and vertex module `17aac12cb2ca80b1`, was refused in all eight frames. PSVI classified the draw's own shader walk as GPU-dependent in five frames. In two other frames, the logged dependency chain led back two operations to compute module `b86dc18437d6e09c`, which had been refused because its shader walk depended on GPU-written memory.

REA opened all three modules from the restored store. The compute module maps to guest shader code hash `27eed256d4d993c7`. The warm run reached its **900 s** limit. Between the last report with a window presentation at **155.6 s** and the final report at **890.6 s**, the guest issued **1,576** flips and the window counter stayed at **5,398**. PSVI lowered **365,546 of 4,273,543** released operations, about **8.6%**, and logged **345** pipeline and shader-reader skips. Both host guards stayed clear, the package view detached, and the seed checksums still matched. Open-world FPS remains unmeasured.

I replayed four earlier 3D frames through `psvi-gpudep` using a copy of the restored shader store. Each captured frame resolved the same compute module and the same pair of display-draw modules. The compute walk read **118** addresses in ranges marked as previously written by the GPU per frame. The pixel walk read **16** and the vertex walk read zero. The tool tested up to eight reads per stage for sensitivity. The saved SPIR-V entry points confirmed which module was the pixel shader and which was the vertex shader.

## GPU descriptor variants in the four-frame capture

I added a shader-hash filter to the offline analyzer and compared the same four frames at the same eight-load cap. The unfiltered pass took **69 s** and the filtered pass took **43 s** on the Xeon E5-2670 v3. All **16** selected stage and trace rows matched exactly. At a cap of 128, the filtered pass analyzed all of the selected reads and generated GPU descriptor variants in **38 s**.

The first filtered attempt could only translate the pixel variant. REA verified that the compute recipe in the store had the same shader code hash and a different static-state key. I changed the offline tool to use the exact stage input from the capture when a matching recipe is absent, using the same input builder as the live resolver.

The pixel variant reduced reads from GPU-written ranges from **16 to 8** per frame. Its walk and module both stayed the same when the tool replayed late values in the **three** frames where those values had changed for the original shader. The compute variant reduced those reads from **118 to 115**. In the first frame the analyzer could identify producers for **eight** of the original compute reads. Four came from an earlier compute dispatch and four from command-processor copies. The captured end values did not change for those compute reads, so the analyzer emitted no compute entry in the live variant table. The offline replay made no gameplay FPS measurement.

I repeated the analysis on the PR branch based on PSVI `f5dadbf4`. All **five** replay reports matched the pinned build byte for byte, **91** library tests passed, and the renderer's decision snapshots matched. [Analyzer pull request](https://git.disroot.org/flo/kyty/pulls/392)

### RX 6800 offline renderer checks

I built stock PSVI `f5dadbf4` with the same Kyty executable and tested the verified four-frame trace with Khronos Vulkan validation on. Each row used synchronous compilation, validate mode, two recording threads, and up to three pending submissions. The replay uses captured pages for missing trace data. The table shows the final pass of each run.

| Shader store | PSVI `c55eb69e` | PSVI `f5dadbf4` |
| --- | ---: | ---: |
| 1,242-module archive | 58 / 58 lowered | 58 / 58 lowered |
| 3,331-module warm store | 1 / 58 lowered | 1 / 58 lowered |

Both revisions reported the same missing compute module before 56 dependent operations were refused with the warm store. Loading the pixel variant table on `f5dadbf4` left that result unchanged. Each replay exited normally with zero Vulkan validation errors and zero host GPU faults. REA also verified that the Linux native plugin loaded with eager binding and exported interface version 6. [Latest tested renderer](https://git.disroot.org/flo/kyty/commit/f5dadbf4dd20016507b7859a3403ebbe41ea19c0)

The two `.recipes` files had identical checksums. The warm store already holds two module records under the exact program key that the replay logs for the missing dispatch. The archive holds no module under that key and still completes the dispatch. The first refusal concerns which module the renderer can supply for the captured state.

### First 3D flips on PSVI f5dadbf4

The guarded Linux native run used the same warm seed, executable and validate-mode settings as the earlier live run, with xmem disabled and the variant table unset. It restored all **3,331** modules. After the last presentation report at **188.2 s**, the guest issued **1,148** more flips through the last report at **730.0 s**. The window counter stayed at **10,885**. PSVI lowered **297,618 of 2,979,360** released operations in that interval.

The emulator exited with status **65** before its 900-second cap. The crash report mapped the fault to a write to address zero in the guest executable. I matched all 96 surrounding bytes against the local ELF and REA decoded the explicit zero-address store followed by an interrupt. The condition that reaches the store remains unresolved. Both host guards recorded zero hardware faults, the Btrfs error counters stayed at zero, and the read-only package view detached.

The first eight traced 3D flips reported one skipped writer and seven refused writers. Three of the refused display draws trace back to a GPU-dependent dispatch with module `6767dfe4a33157f9`. Three more trace back to a GPU-dependent draw with modules `ef40cbda86f61b43` and `1a1a0c72ce9140ad`. REA matched those modules to guest shader hashes in the saved store. The display writer still uses the pixel and vertex modules in the previous test.

I used the four-frame capture to test descriptor variants for those roots and for the dispatch named by the other refusal chain. The latter dispatch dropped from **60 to 56** reads in GPU-written ranges. The draw's pixel stage went from **182 to 111** and its vertex stage from **3 to 2**. The analyzer capped pixel-stage sensitivity checks at 128 reads. It produced no matching analyzed stage for the recurring dispatch `6767dfe4a33157f9`. The resulting variant table had zero eligible entries.

## Warm shader store waits with inline translation

I compared the exact compiled module and serialized plan shared by the archive and warm stores. The rejected dispatch selected the same specialization and module ID in both. On the affected pass, PSVI was still loading the warm store's module facts. Its wait setting discarded the configured budget when the background translator was off, even though the independent two-thread facts loader was active. On `f5dadbf4`, changing only the facts loader to inline lowered all **58** operations from the warm store. The C walker control refused all **58** at the resolver's safe lane.

I tested a fix on PSVI `f34c2c47` that preserves the configured wait budget with inline translation. The RX 6800 ran synchronous compilation in deterministic validate mode, with two first-sight loading threads and fresh copies of each store.

| Shader store | Stock PSVI | PSVI with wait fix |
| --- | ---: | ---: |
| 3,331-module warm store | 17 / 58 lowered in the final pass | 58 / 58 in all three passes |
| 1,242-module archive | 58 / 58 in all three passes | 58 / 58 in all three passes |

The stock warm run refused one dispatch with pending module facts and then refused 40 dependent operations in the final pass. All four runs exited normally with zero Khronos validation errors and zero host GPU faults. **248** library tests passed, including the new regression test and the decision snapshots. **Three** were ignored. The workspace check and test compilation passed. [Wait fix](https://git.disroot.org/flo/kyty/pulls/395) · [PSVI validation rewalk change](https://git.disroot.org/flo/kyty/pulls/394)

### Live validation rewalks

I ran PSVI `f34c2c47` with the wait fix and the same warm seed, executable and live validate-mode settings. The title restored **3,331** shader modules and reached the **900 s** time limit. In the final report at **895.3 s**, PSVI counted **5,609** operations that rendered after rewalking their shader bindings. The guest issued **993** flips after the last window presentation report at **299.3 s**. The window counter stayed at **10,517**. After that report, PSVI lowered **277,938** of **2,941,851** released operations and reported **2,681,590** refusals. The GPU and storage guards recorded zero events during the run.

REA matched a dispatch recurring in the refused display-writer chains to guest code hash `27eed256d4d993c7`, which also appeared in the earlier replay under a different compiled module ID. The two other dispatch roots matched shader hashes `d18adac417c5bda2` and `e8d5b1631ed917e6` in the four-frame capture.

The offline descriptor-variant run analyzed all selected reads in **46 s**. The `e8d5b1631ed917e6` variant reduced reads in GPU-written ranges from **177 to 102**. Its walk and module were independent of the late values in all **three** affected captured frames. The `d18adac417c5bda2` variant kept all **seven** reads and still depended on late values in **ten** captured dispatches. These results measure captured shader walks. The game run above used the standard shaders. Both the standard and alternate `e8d5b1631ed917e6` modules passed SPIR-V validation for Vulkan 1.3 before the matched variant run.

### Live descriptor variant

I repeated the run with the same binaries, seed, save and settings, enabling only the `e8d5b1631ed917e6` variant. PSVI counted **291** stage selections of the variant by the final report at **300.1 s**. The window counter stayed at **9,549** after **165.4 s**, through **291** additional guest flips. The renderer lowered **73,522** of **596,238** released operations after the last presentation report. Open-world frame rate remains unmeasured.

A submission ran for **723 ms** against the configured **700 ms** threshold, and the launch guard stopped the run. REA mapped the loop-capped compute dispatch to guest shader `cfc1bfc6538b0b05`. The display-writer traces also repeatedly showed a refused draw with guest shader hashes `f9de442fc66ab571` and `6f5930b89c5526a2` waiting for GPU-written data. The host logged zero GPU resets or storage errors, and the read-only package view detached.

### CPU-only check of the dispatch time bound

I checked PSVI `f5c64334` with the first-sight wait fix against a copy of the shader store from the earlier run. The loop estimator recognized **28 of 1,254** compute modules containing loops. The dispatch that exceeded the threshold used a **128 × 64 × 1** grid with **8 × 8 × 1** local groups. Its SPIR-V contained nine nested loop pairs, which fall outside the estimator's supported patterns. It retained the conservative cap. [Loop estimator pull request](https://git.disroot.org/flo/kyty/pulls/398) · [First-sight wait fix](https://git.disroot.org/flo/kyty/pulls/395)

I built a local test revision, `7b3b1e46`, that lets PSVI split submissions while keeping GPU abort enabled. For a synthetic fixture with that grid, the default planner issued one dispatch. The forced time bound planned **1,664 submissions** covering the same workgroups. On Fedora Linux 45, **375** CPU tests passed, three were ignored, and the decision snapshots matched. The Linux native build completed. This checks the plan shape. GPU timing and rendered FPS remain unmeasured.

### CPU write tracking on DMA-BUF-backed memory

On Fedora Linux 45 with kernel `7.3.3`, I mapped a **64 KiB** DMA-BUF through `/dev/udmabuf`, let PSVI read the range, wrote into it from the CPU and collected the write list. Unmodified PSVI `f5c64334` reported **zero bytes**. Linux skips `VM_PFNMAP` in both the dirty-page scan and the scan for unregistered ranges. [Linux kernel page scanner](https://linux.googlesource.com/linux/kernel/git/torvalds/linux/+/e34881c84c255bc300f24d9fe685324be20da3d1/fs/proc/task_mmu.c#2593)

The local test revision `0a3c11c2` explicitly checks registration coverage with Vulkan guest backing enabled. It reported the **64 KiB** skipped range. After replacing the mapping with anonymous memory at the same address, the next CPU store reported only its **4 KiB** page, and the following collect returned empty. **169** CPU tests passed and two were ignored. The test uses no GPU submissions. The fallback remains local because rereading every skipped page could replace valid GPU data with the guest's older contents. Shared guest backing in the PSVI renderer needs a source that distinguishes actual CPU writes from missing scan coverage.

### Protection faults on DMA-BUF-backed memory

I added DMA-BUF backing to the existing coherence benchmark. The registry fixture tracked **1 MiB** through `mprotect`. Asynchronous userfaultfd refused the mapping. A store that wrote the same value still reported exactly one **4 KiB** page, and the following collect reported no pages. All **28** coherence tests passed on Fedora Linux 45 with kernel `7.3.3`. [Kyty benchmark PR](https://git.disroot.org/flo/kyty/pulls/401)

I measured three 3-second trials per combination at 30 Hz, using four writer threads and **141.42 MiB** actually registered across 512 ranges. Each trial logged **50,414** tracked stores and zero misses. Each table cell is the median of the three per-run medians.

| Tracker | Backing | Collect CPU time | CPU store latency |
| --- | --- | ---: | ---: |
| userfaultfd | memfd | 1.273 ms | 1.592 µs |
| `mprotect` | memfd | 1.991 ms | 22.024 µs |
| `mprotect` | DMA-BUF | 1.023 ms | 11.919 µs |
| Content hash | DMA-BUF | 30.972 ms | 0.134 µs |

In a separate probe, a kernel read into a write-protected DMA-BUF guest mapping returned `EFAULT`. Reading into a writable alias of the same DMA-BUF succeeded and the guest view saw the byte. Kyty's file reader already retries protected destinations through a bounce buffer, and its APR reader already stages before copying into guest memory. The benchmark exercises CPU writes to `/dev/udmabuf`. Live PSVI write tracking and Vulkan synchronization still need integration.

### Build with GPU-dependent refusal diagnostics

I built PSVI `272bfdf9` plus the first-sight wait fix as local revision `e31b52b8`. The Linux native plugin loaded at interface v6 with eager symbol binding and glibc optional static TLS set to zero. **172** CPU tests passed, including the decision snapshots and the new GPU-dependent refusal fixture. Two tests were ignored. The diagnostic distinguishes missing checks, refused writers and placement failures. Its live counts and open-world frame rate remain unmeasured. [Diagnostics change](https://git.disroot.org/flo/kyty/pulls/399) · [First-sight wait fix](https://git.disroot.org/flo/kyty/pulls/395)

### Retry context for world producer shaders

Kyty's world-rendering tracker reports `no_segment_run` as a major source of refused producers. I verified one path to it in PSVI. The planner evaluated whether to keep the retry context before an in-segment walk could supply the segment's first valid check list. PR #402 makes that decision after the in-segment walk. The regression fixture preserves the original resolve context once that walk supplies a check. The Linux native PSVI suite passed **173** CPU tests with two ignored, including the decision snapshots. The number of additional operations rendered in a live run remains unmeasured. [World-rendering tracker](https://git.disroot.org/flo/kyty/issues/400) · [Retry-context fix](https://git.disroot.org/flo/kyty/pulls/402)

### File reads into Linux DMA-BUF guest memory

I compiled the existing Kyty file-read wrapper with a test observer and read a three-byte file into a real `/dev/udmabuf` mapping. The base delivered all three bytes and produced zero streamed-write events. PR #403 reported one event for just those three bytes. The separate alias saw the data in both arms. EOF, an empty `EFAULT`, the default Linux backing, and non-drive mode produced zero events. The Linux native emulator build and the existing file-read CTest passed. Direct CPU store tracking and the shared Vulkan allocation handoff remain separate work. [File-read notification fix](https://git.disroot.org/flo/kyty/pulls/403)

### Memfd guest view with a separate DMA-BUF export

I tested the layout used by AnyKyty's DMA-BUF importer with a two-page scratch memfd on Fedora Linux 45, kernel `7.3.3`. The guest view stayed mapped from the memfd while a separate view mapped the DMA-BUF export. The existing asynchronous userfaultfd and `PAGEMAP_SCAN` workflow reported exactly one **4 KiB** page for a same-value guest store, then reported no pages on the next collect. Stores through either view were visible in the other view. A store through the export left the guest write tracker clean.

Punching a hole in the scratch memfd then made the guest view read zero, while the old DMA-BUF still read the retired page's last value, **73**. A renderer using this layout needs to tie imports to backing lifetime and retire them when physical backing changes. This fixture exercised CPU mappings and submitted no Vulkan work. [AnyKyty memfd export](https://github.com/simnJS/AnyPS5/pull/644)

### Linux native renderer import of guest memfd pages

Kyty's Linux native zero-copy cache now has an opt-in DMA-BUF path on branch `contrib/kyty-memfd-dma-buf`, revision `ba76ae6d`. The guest keeps its memfd mapping. The cache owns the Vulkan import through its buffer and uses its existing GPU fences and deferred release. The host exports only a contiguous range and returns its mapping generation. An import that races a mapping change is discarded. [Kyty PR](https://git.disroot.org/flo/kyty/pulls/406)

I ran two processes from the same build on an RX 6800 with RADV **26.2.7**, Fedora Linux 45, and kernel **7.3.3**. They shared `KYTY_ZERO_COPY=1` and `KYTY_VK_GUEST_BACKING=0`. I set `KYTY_ZERO_COPY_MEMFD=0` for the VRAM control and `1` for the DMA-BUF arm. In both arms, the GPU read both CPU values before remapping, read the replacement page after remapping, and delivered one completed GPU write to guest memory. Both loaded Khronos validation **1.4.350** and logged zero validation errors or new kernel GPU resets. The backing-transfer suite passed **14** tests and skipped the separate Vulkan-allocated guest backing mode.

This was a synthetic transfer test of the existing Linux native renderer. The PSVI renderer hookup, live cache behavior, and matched open-world frame rate remain unmeasured. [Merged AnyKyty counterpart](https://github.com/simnJS/AnyPS5/pull/644)
