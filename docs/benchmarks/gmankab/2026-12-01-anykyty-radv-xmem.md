# December 1, 2026 · AnyKyty RADV shared memory

**Run by** [@gmankab](https://github.com/gmankab)

I applied the supplied experimental port to AnyKyty and rebased it from `e8b432e3b1` onto upstream `818895cd7e4`. AnyKyty combines the Kyty renderer with AnyPS5's memory manager. The port maps cached system RAM allocated through RADV into the guest and can bind eligible renderer buffers to the same allocation. The option is `KYTY_RADV_XMEM=1`. Allocations made before the Vulkan device is ready keep their existing backing. This version covers buffers and does not migrate pages to VRAM. [AnyKyty base](https://github.com/simnJS/AnyPS5/commit/818895cd7e4694a7afd4938e6d4e2e660549516c) · [VIctory-xmem reference](https://github.com/lobomfz/VIctory-xmem/blob/4cce312fc09d82804c19b0a490f1a4d08459dc69/patches/mesa.patch)

I built Mesa 26.3.1 with the pinned memory-only patch in Fedora Linux 45 Toolbox and selected its private ICD for the RX 6800 test. The stock system driver stayed in place. I reran the adapter and kernel mapping regressions against the rebased AnyKyty source, and both passed. The hardware smoke test also passed. It used a buffer bound at a nonzero offset. GPU writes were visible through both CPU mappings, CPU writes were visible through a GPU readback, and the surrounding sentinels stayed intact.

The full AnyKyty build at local revision `0423564045c4` produced 413 runtime libraries and passed all three integrated xmem tests. The title's dynamic loader resolved its dependencies against those libraries. A separate hardware test mapped across a production 256 MiB chunk boundary. CPU writes were visible through both views on either side of the boundary, and the provider declined a single buffer binding across the two Vulkan allocations. A buffer inside the second chunk passed GPU-to-CPU and CPU-to-GPU data checks.

The stock RADV probe skipped with status 77. Patched RADV also skipped with Khronos validation enabled. The layer reported `VUID-VkMemoryMapInfo-pNext-pNext` for the private alias structure. The passing hardware result used the patched driver without that layer.

## Title startup

I ran the same Linux native runtime and private RADV build with `KYTY_RADV_XMEM=1` and `KYTY_RADV_XMEM=0`. Each run used a copy of the same cache seed, a 120-second startup wait, and the same read-only package. The enabled setting installed the shared-memory provider in both attempts. Both exited with status 139 before a single completed VideoOut flip. REA matched the fault to the title's previously observed watchdog write to address zero. The kernel journal showed no AMDGPU fault, ring timeout or reset. [Earlier watchdog analysis](2026-11-28-later-ps5-branch-builds.md)

With xmem disabled, the title completed its first flip at **127.09 s** and completed **3,334 flips** by **241.59 s**, when I ended the startup comparison. The captured window still showed shader preparation. The comparison did not reach open-world gameplay or measure in-place renderer buffer use.

Local commit `780c6353496` removes a full alias-table copy on every map or unmap. It stages the new entries and any surviving fragments before calling the driver, so failed driver calls retain their existing rollback path. In two alternating CPU trials with a fake driver, creating 8,000 aliases fell from **2.77–3.00 s** to **0.51–0.55 s**. A batch of 8,000 unmaps outside those ranges fell from **4.74–4.75 s** to **0.57–0.63 ms**. Both versions passed the mapping lifecycle checks. These timings measure the adapter's CPU work.

The optimized build passed all three integrated tests and the 256 MiB hardware boundary test again. With xmem enabled, its first flip completed at **134.47 s**, and it recorded **1,044 completed flips** through the same **241.59 s** comparison cutoff. The renderer reported **one buffer served in place** during startup. The enabled and disabled runs compiled shaders during the sample. I ended the optimized run during shader preparation after **2,509 flips** at **394.28 s**, with no guest fatal signal or AMDGPU reset observed. Open-world performance remains unmeasured.

I added a diagnostic that reports live direct-memory bytes by backing type when xmem installs. The CPU fixture reported **16 KiB of legacy backing** at both installations and **48 KiB of driver backing** still live at the second. REA decompiled one bounded function from the relinked PS5 executable and confirmed it requests and maps **20 MiB** of direct memory at **64 KiB** alignment. The runtime capture below identified four larger allocations. It did not establish the order of the 20 MiB request.

## Early direct-memory capture

The Linux native runtime at `afabe77c231` allocated and mapped four physical regions totalling **5.31 GiB** before the RADV xmem provider installed. At installation, all **5,697,961,984 bytes** still used the legacy file backing and zero bytes used driver backing. The capture ended at the 25-second cap with no completed VideoOut flips or AMDGPU faults. The read-only package mount detached. This run measures allocation order during startup.

I also exported a nonzero offset from an existing sealed memory file through `/dev/udmabuf` and imported it with a Vulkan buffer device address. A **64 KiB** GPU write appeared in the corresponding range of both preexisting CPU mappings, with the surrounding sentinels intact. REA captured passing runs on the RX 6800 with stock RADV and the private xmem driver. The Vulkan loader enabled Khronos validation in both runs and neither log contained a VUID.

The local AnyKyty candidate `8d057b9644` can now import eligible ranges of sealed legacy direct memory and keep the imported allocation for the lifetime of the renderer buffer. The kernel fixture checks the borrowed file and physical offset for a legacy mapping and refusal for driver-backed and out-of-range requests. The DMA-BUF fixture also passed a round trip where the GPU copied bytes from a CPU-written region to another region visible through both CPU views.

I ran a 45-second startup comparison with the same candidate libraries, private RADV ICD, cache seed, `KYTY_DIRECT_MEMORY_PAGES=demand`, and `KYTY_STARTUP_WAIT_SECONDS=0`. Changing only `KYTY_RADV_XMEM` gave **20.01 s** to first flip and **329** completed flips with xmem enabled. The disabled run reached its first flip at **9.26 s** and completed **989** flips. Both stopped at the cap and the kernel logged no GPU reset. The enabled run confirmed the legacy DMA-BUF path was available but reported zero successful imports in its two logged intervals. The short comparison sampled startup while pipelines were compiling. It yielded no open-world result.

The enabled run had **5,718,933,504 bytes** on legacy backing at xmem installation. Its trace matched the **20 MiB** request from the REA analysis, including the requested address and **64 KiB** alignment, before xmem attached. Both runs made **11,648 allocations of 64 KiB**. In the enabled run those requests came after xmem attached, when each such request allocates its own Vulkan memory object. This is a startup cost to measure separately from the legacy buffer import.

## Small xmem allocation pools

Local AnyKyty `0a7c0d330a` groups small requests of the same size class into independent slots in Vulkan allocations of up to **16 MiB**. The kernel tests check alias bounds, clearing of reused slots, and fallback to a dedicated allocation when the pool cannot grow. On the RX 6800, the private RADV fixture bound the second slot at a nonzero offset, checked both directions of data transfer, and verified the neighboring slot stayed intact. The private alias fixture used the memory-patched driver with validation disabled.

REA replayed **11,648** allocations of **64 KiB** on the same RX 6800 and private RADV build. Each request also mapped a second CPU view. In two alternating trials of each implementation, driver allocations fell from **11,648 to 46** and elapsed allocation and mapping time fell from **1.97–2.06 s** to **0.36–0.37 s**. The timer excludes Vulkan device creation and cleanup. This is an allocation workload extracted from startup.

I ran four 45-second startups in baseline, pool, pool, baseline order. Both builds used xmem, the private RADV ICD, the same saved state and cache seed, `KYTY_DIRECT_MEMORY_PAGES=demand`, and `KYTY_STARTUP_WAIT_SECONDS=0`. Memory tracing was disabled. The shader store from the seed had an incompatible stamp in both builds. Both rebuilt shaders, and the sampled windows still showed the compiling-shaders screen.

| Allocator | First flip | Completed flips | Legacy DMA-BUF imports |
|---|---:|---:|---:|
| Dedicated Vulkan allocations, run 1 | 15.61 s | 356 | 0 |
| Pooled allocations, run 1 | 10.15 s | 996 | 219 |
| Pooled allocations, run 2 | 10.39 s | 999 | 219 |
| Dedicated Vulkan allocations, run 2 | 14.96 s | 367 | 0 |

All four runs ended at the time limit. The kernel logged no GPU reset, and the read-only mounts detached. The two pooled runs exercised the legacy DMA-BUF import in the title. These measurements cover the shader-compilation screen.

A separate 120-second pooled startup used a copy of the shader and Vulkan pipeline caches written by the second pooled run. Startup restored **1,345 shader modules**, queued **883 pipeline handles** for resolution, and loaded a **15.03 MB** Vulkan pipeline cache. The first flip completed at **8.19 s**, and the run recorded **3,312** completed flips. The last screenshot showed shader preparation at **694 of 1,795 (38%)**. The kernel logged no GPU reset, and the read-only mount detached. This run ended before the Continue prompt appeared.

## Loaded cache with manifest warmup disabled

I copied the shader and Vulkan pipeline caches from the 120-second run into a new run directory for each trial, along with the same save and settings. All trials used pooled build `0a7c0d330a`, the private RADV ICD, `KYTY_PIPELINE_MANIFEST=0`, `KYTY_STARTUP_WAIT_SECONDS=0`, and `KYTY_DIRECT_MEMORY_PAGES=demand`. The warmup restored **1,472 shader modules** and created **1,010 pipeline handles** in **4.19–4.69 s**. All passed Continue and displayed the illustrated loading sequence. The screenshots at their cutoffs showed pipelines compiling for the next scene.

| Xmem | Run limit and outcome | First flip | Flips through 115 s | Last flip | Legacy DMA-BUF imports |
|---|---|---:|---:|---:|---:|
| On | 180 s limit | 8.68 s | 3,085 | 170.36 s | 278 |
| Off | 300 s limit | 6.29 s | 3,206 | 119.87 s | 0 |
| On | 300 s scheduled, stopped by GPU guard | 8.83 s | 3,074 | 118.71 s | 3,195 |

The off run reported eight completed driver-pipeline waits that lasted 3.3–64.0 s. The second on run reported **2,854 imports in its final 13-second logging interval**. At 05:13:42 local time, AMDGPU logged three PCIe completion aborts near a graphics-ring timeout and then reported a successful ring reset. The guard stopped the run. The same Niri process stayed up, and all three read-only mounts detached. An earlier standalone Kyty run on the same RX 6800 also reported PCIe completion aborts and required a full GPU reset. The incidents establish when each run stopped. The cause of the PCIe errors remains unverified. [Earlier standalone Kyty incident](2026-12-01-flo-prologue-memory-and-psvi.md)

REA separately decompiled a bounded section of the PS5 title executable that calls `sceKernelMapDirectMemory2` in a loop. The guest selects each physical backing offset from a table, advances the virtual address in **64 KiB** steps, and checks each result. A contiguous guest range can therefore span separately selected backing offsets. The pool preserves those individual mappings. The startup trials produced no open-world FPS sample.

## Pooled backing with legacy imports disabled

Local commit `36466e91d2` adds `KYTY_RADV_XMEM_LEGACY_DMA_BUF=0` to disable imports from the old sealed backing. With `KYTY_RADV_XMEM=1`, new allocations still use the Vulkan-backed pool. The settings, allocator, and kernel memory tests passed on Fedora Linux 45. I replaced only the AGC driver library in the pooled runtime and copied the same save and cache seed as in the manifest-disabled trials.

The RX 6800 run completed its **240-second** window without a logged GPU reset. It passed Continue, recorded a first flip at **8.84 s**, and completed **3,244** flips through **120.31 s**. The renderer served **3,035** buffers in place, peaked at **808** live in-place buffers, and reported **zero** legacy imports. In-place counts include buffers created during loading and any renewed bindings. All three shader identities named in its long waits also appeared in the xmem-off run. The final image showed **88 of 89** pipelines compiled in the current batch. The run did not reach open-world gameplay. The earlier ring timeout remains unexplained.

I repeated the pooled-only test for **300 seconds** with the larger cache saved by the xmem-off run. Startup restored **1,932 shader modules** and created **1,363 pipeline handles** in **6.41 s**. REA validated the compressed shader records and counted **15 stored compute variants** for the three recurring shader identities, up from 12 in the earlier seed. None of the three appeared again as long waits. The new run recorded **19 completed pipeline waits** totaling **108.3 s**, with a longest wait of **8.2 s**. The last screenshot was at **152 of 155** pipelines in the current compilation batch. There were **3,074** in-place buffer uses, zero legacy imports, and no logged GPU reset. The last flip was at **103.14 s** during loading. This trial yielded a **117.67 MB** Vulkan pipeline cache and a **158.56 MB** shader store for reuse. Open-world FPS is still unmeasured.

A third pooled-only run used those saved caches. It restored **2,120 shader modules** and created **1,534 pipeline handles**. It passed Continue, recorded **3,978** flips through **149.87 s**, and served **2,871** buffers in place with zero legacy imports. The last screenshots showed the illustrated loading sequence fading to black. At **170 seconds** of wall time, `vkQueueSubmit` returned `ErrorDeviceLost` and the title exited with status 65. The AMDGPU journal recorded two PCIe completion aborts and a successful graphics-ring reset. Niri kept running and the read-only mount detached. This run establishes that the timeout can occur with legacy imports disabled. The cause remains unverified.

## GPU reset timeline

REA compared the kernel journal for the standalone Kyty incident and both AnyKyty incidents against the RX 6800's PCI resource map. The runs logged **four**, **three**, and **two** PCIe completion aborts respectively. Seven were logged during the AMDGPU IP-state dump and two immediately afterward. All nine transaction headers referenced the GPU's register aperture (BAR 5), and the logs shared two addresses across all three runs. Standalone Kyty needed a full GPU reset after its ring reset failed. Both AnyKyty incidents recovered the graphics ring.

The Linux 7.3 timeout handler calls the coredump code after the scheduler detects a timed-out job and before it prints the ring-timeout message. The log order places the recorded PCIe errors in that diagnostic path. The original cause of the timed-out jobs remains unverified. [AMDGPU timeout handler](https://github.com/torvalds/linux/blob/v7.3/drivers/gpu/drm/amd/amdgpu/amdgpu_job.c)

## Offline bindings for shader warmup

REA ran AnyKyty's ELF binding scanner against the local Linux native title executable and the code store used for the manifest-disabled trials. It found **577 validated bindings**, with 515 from tables and 62 from shader creation calls. Adding the bindings to the executable scan increased complete compute-program inputs from **88 to 621**, with **624 recipes** across those programs. In the sampled loading logs, the recovered program hashes matched none of the shaders named by the long waits. This expands the input inventory for offline preparation. The files with guest offsets and shader identities stayed local. [Binding scanner](https://github.com/simnJS/AnyPS5/blob/818895cd7e4694a7afd4938e6d4e2e660549516c/tools/kyty_elf_shader_bindings.py)

## Standalone Kyty

Flo Kyty already supports Vulkan-backed guest RAM on stock Linux RADV with `KYTY_VK_GUEST_BACKING=1`. It allocates the backing before the renderer starts and exports DMA-BUF file descriptors for the renderer to import. The earlier RX 6800 run used this path for four 1 GiB chunks and recorded successful renderer buffer promotions. The new AnyKyty test covers same-device allocations through the private RADV alias interface. A comparable gameplay measurement across the two implementations is still pending. [Standalone Kyty benchmark](2026-11-28-vulkan-guest-memory-on-the-rx-6800.md)

## Frame pacing

REA checked three call sites in the PS5 title for `sceVideoOutSetFlipRate`. Each converts a requested interval of two into rate one. AnyKyty schedules that rate two vertical blanks apart, which sets a ceiling of around **30 FPS at 60 Hz** when the title selects it. These call sites do not establish which interval the title uses in open world. [AnyKyty VideoOut pacing](https://github.com/simnJS/AnyPS5/blob/818895cd7e4694a7afd4938e6d4e2e660549516c/core/libs/prx/libSceVideoOut/src/VideoOutDriver.cpp#L734-L738)

## Preparing the compute pipelines offline

REA checked the loading logs for the three compute programs that each took at least three seconds to compile in both the xmem-off run and the first pooled-only run. It also found the same formatted-buffer selector error in a run that ended at its time limit and in the run that lost its Vulkan device. The logs do not establish the command that caused the ring timeout.

I picked **23 variants across seven compute programs** from the manifest using waits logged in the xmem-off and pooled-only runs. On Fedora Linux 45 with the RX 6800 and RADV **26.2.7**, I tested AnyKyty PR #540 on the local `arch/30fps` Linux helper build. Each cold test used the same copied recipes and an empty Vulkan pipeline cache. The test disabled the separate Mesa disk shader cache and enabled Khronos validation **1.4.350**. The game stayed closed. [AnyKyty PR #540](https://github.com/simnJS/AnyPS5/pull/540)

| Linux native helper | Vulkan cache lookups | Compute pipelines built from the manifest | Vulkan cache | Wall time |
|---|---:|---:|---:|---:|
| Before PR #540, rebuild mode | 0 | 30 | 15.76 MB saved | 98.7 s |
| With PR #540, rebuild mode | 0 | 30 | 15.76 MB saved | 87.4 s |
| With PR #540, normal mode, using the cache it saved | 30/30 | 0 | 15.76 MB loaded | 20.1 s |
| Before PR #540, normal mode, using the cache from PR #540 | 30/30 | 0 | 15.76 MB loaded | 19.2 s |

Across all four helper runs, all 23 modules translated and Khronos validation logged zero VUIDs. Each warm run still translated the modules and made one separate compute-pipeline creation call. The timing covers one trial per configuration. It measures offline preparation and cache reuse on this driver.

Both focused CTest fixtures passed on the RX 6800. The asynchronous fixture logged `VUID-VkGraphicsPipelineCreateInfo-topology-08773`. On llvmpipe the binary-cache fixture passed and the asynchronous fixture failed its cache lookup assertions. The title-derived sample also needed wave32 or wave64 subgroup semantics, which the software driver could not provide. The xmem title trials used a different branch and the private RADV **26.3.1** build. Their open-world FPS and use of a cache prepared by PR #540 remain unverified.

## Cache compatibility on the private RADV driver

I ran the PR #540 helper on the same private RADV **26.3.1** build used by the xmem runtime. It compiled the 23 variants and saved a **15.81 MB** Vulkan cache. A fresh copy of the input loaded that cache and hit **30 of 30** pipeline lookups. REA validated the cache payload checksums and confirmed that the stock RADV 26.2.7 and private 26.3.1 caches have different driver signatures.

The xmem branch's own helper needed ThinLTO and a link against its matching `libkernel.prx` to resolve the direct-memory provider query. Local commit `f1116a7df6` adds the missing library to the standalone build script. This helper accepted the new branch's **15.81 MB** file on the same driver. All **20** lookups missed. It compiled 15 of the 23 variants and rejected the remaining eight because it could not trace the source of their indirect image keys.

I then used a copy of the xmem runtime's original shader store and **126.84 MB** Vulkan cache. The matching helper hit **1,181 of 1,189** compute lookups, created the other eight pipelines, and saved a **128.10 MB** cache. It still rejected the same eight shader variants and returned status 124 after saving. Khronos validation logged zero VUIDs in the compiler trials. These results establish cache reuse for the older renderer's existing shader variants.

REA also decompiled one bounded PS5 memory cleanup routine and verified its calls against the Linux native executable's import stubs. The routine can process nine populated entries. It calls `sceKernelMunmap` and checks the result before calling `sceKernelReleaseDirectMemory` for each one. The runtime logs do not establish when the title enters that routine.

## Paired start with the prepared cache

I replaced only the Vulkan cache in a copy of the previous run's seed. The two launches used the same Linux native runtime, save, and private RADV **26.3.1** driver. Both loaded **128.10 MB** of Vulkan cache and restored **2,129 shader modules** and **1,555 pipelines**. The xmem-on run confirmed that pooled backing was enabled and legacy DMA-BUF imports were disabled.

| Xmem | First completed flip | Completed flips in 38 s | Flips from 15 to 35 s |
|---|---:|---:|---:|
| Off | 12.97 s | 720 | 574 |
| On | 14.59 s | 661 | 565 |

Both showed Continue without entering story loading. The launches ended at their time limit and the kernel logged no GPU reset. The read-only package views detached. These runs verify that both settings can start from the same prepared cache. Open-world performance remains unmeasured.

## Story loading with xmem disabled

I ran the same Linux native runtime, copied save and **128.10 MB** cache on the RX 6800 with private RADV **26.3.1**. The launch disabled xmem and manifest loading. One image-matched Continue press advanced to the illustrated loading sequence. REA counted **844 flips in 30 seconds** between title seconds 50 and 80, or **28.13 FPS** in that loading screen.

The last completed flip was **#4,817 at title second 178.11**. The last two screenshots showed loading art followed by black. After another **14.55 s**, AMDGPU reported a graphics-ring timeout and then reported a successful ring reset. RADV marked the title's context as responsible for the recovery. The title logged `ErrorDeviceLost` during queue submission and exited with status 65 after **194 s** of wall time. Niri kept running and the read-only package view detached.

The earlier pooled xmem run and this xmem-off run both logged reserved destination selectors while specializing the same compute program. Both hit a graphics-ring timeout. RADV described the title's context as innocent in the earlier pooled run. These observations establish that the timeout can occur with xmem disabled. The exact GPU command that stalled remains unverified.

I checked the separate offline shader errors with GDB. The failed image read selected a direct image source with a newer runtime image-bank marker. The older xmem compiler expected an indirect descriptor record for that source. All eight failed manifest rows used that marker. This story run had manifest loading disabled. [Newer image-bank handling](https://github.com/simnJS/AnyPS5/commit/85ef7bdd3c15a8e820ec5552e36afd785cd91851)

## Integrated Arch30 build

The newer `arch/30fps` revision `4fffbba1` failed to compile under Clang because the texture-retirement visitor required a lock the generic LRU iterator could not see. The caller already holds the lock for the entire walk. I changed the annotation on that visitor and compared the two versions of the texture-cache translation unit with `llvm-diff` after stripping debug information. LLVM reported no difference. The patched Fedora Linux 45 build produced **413** runtime libraries. The Linux native loader found the expected kernel and graphics libraries. [Linux build fix](https://github.com/simnJS/AnyPS5/pull/554)

On RADV 26.2.7, five of six selected Vulkan fixtures passed. The stale-texture fixture hit CTest's 25-second cap and printed its success marker when run directly. The direct run's wrapper was terminated before it recorded an exit status. The suite's validation log included `VUID-VkBufferCreateInfo-size-06409` and `VUID-vkDestroyDevice-device-05137`.

The integrated branch's offline compiler translated all **23** sampled variants on private RADV **26.3.1** and hit **30 of 30** pipeline lookups from the newer renderer's cache. Khronos validation logged zero VUIDs in that compiler run.

## Story loading on integrated Arch30

I ran Linux native build `32e933da25` on the RX 6800 with private RADV **26.3.1**, the copied story save and manifest warmup enabled. This run used Arch30's standard memory manager with xmem off. It loaded **15.81 MB** of Vulkan pipeline cache and restored **30 shader modules** and **30 pipeline handles** from the matching offline sample. The guest completed its first flip at **119.84 s** and passed Continue after one image-matched input.

The last screenshot still showed illustrated loading and shader compilation. VideoOut completed **2,871 flips** through title second **232.87**. The title exited with status **139** after **236 s** of wall time. REA matched the `int 0x41` assertion at offset `0xab7236` to the November 29 Arch30 run. The kernel logged no AMDGPU fault, ring timeout, or reset. Niri kept running and the read-only package view detached. [Earlier Arch30 assertion](2026-11-28-later-ps5-branch-builds.md#rx-6800-retest-with-background-startup-compilation)

The final host-view report counted **9,507 refused imports** and **zero successful imports**. The first refusal came from the driver's attempt to import guest host pages. The renderer continued through its sparse mirror path. The run saved **47.18 MB** of Vulkan pipeline cache for reuse. It yielded no open-world FPS sample.

## File-backed import check

I tested the renderer's Vulkan buffer usage on the RX 6800 with stock RADV **26.2.7** and the private RADV **26.3.1** driver. Both imported anonymous host allocations at **16 KiB, 64 KiB and 2 MiB**. Both returned `VK_ERROR_INVALID_EXTERNAL_HANDLE` when I passed a host pointer to the same-sized range in a sealed shared-memory file. Exporting that range from a nonzero file offset through `/dev/udmabuf` let both drivers import and bind it with a nonzero Vulkan device address in all six trials. Khronos validation logged zero VUIDs. This test stopped at buffer binding.

REA checked the two title crash records and the instructions leading to the repeated assertion. The guest loaded a nonzero value from an object and compared it with two address ranges. Neither range contained the value in either run. The two runs supplied different values, and the producer of those values remains unverified.

## DMA-BUF imports in Arch30

Local commits `6bd9c92d6e` and `0d31a9a71d` let the Arch30 renderer import populated ranges from Linux guest backing with `KYTY_HOST_IMPORT_DMA_BUF=1`. This uses the shared files that already back the guest. The standard sparse mirror still serves ranges that fail the import. The CPU fixture verified nonzero file offsets for both guest and direct backing. All four selected memory and settings tests passed on Fedora Linux 45.

The focused Vulkan fixture mapped a **4 GiB** sparse guest range. With DMA-BUF enabled, the RX 6800 imported **five** populated ranges on both stock RADV **26.2.7** and private RADV **26.3.1**. Bounded and unknown-range shader reads could see data written after mapping. Unwritten ranges stayed out of both the imported view and the mirror. With the option off, stock RADV imported zero ranges and the fixture skipped. All three invocations loaded Khronos validation and reported the same existing `VUID-VkBufferCreateInfo-size-06409` from the virtual mirror buffer. The broader mirror fixture also hit its 60-second timeout with the option disabled. These runs verified sparse memory behavior with the game closed.

I then ran the same **413-library** Linux native runtime on the RX 6800 with private RADV **26.3.1**. Both launches loaded copies of the same save and **47.18 MB** Vulkan cache. Manifest compilation was enabled and the startup wait was zero. Both passed Continue after one image-matched input and displayed the illustrated loading sequence.

| Arch30 DMA-BUF | Outcome | First completed flip | Last completed flip | Guest-view imports in last report | Refused |
|---|---|---:|---:|---:|---:|
| Off | Guest assertion at 94 s | 18.87 s | #2,045 at 91.20 s | 0 | 6,856 |
| On | Reached the 150 s test limit | 17.88 s | #2,416 at 149.89 s | 7,693 | 0 |

The off run hit `int 0x41` at `0xaafe90`. The earlier Arch30 run hit it at `0xab7236`. The enabled run's last report showed **3,145.9 MiB** of guest-view imports and zero recorded shader accesses through those imports. Neither run logged an AMDGPU fault, ring timeout, or reset. Both read-only package views detached. The last visible stage for both was illustrated loading, so this comparison yielded no open-world FPS sample.

## Warm-cache transition with DMA-BUF

I copied the shader and Vulkan caches saved by the enabled run and kept its Linux native runtime, save, private RADV **26.3.1** driver, and DMA-BUF setting. The longer test restored **2,791 shader modules** and **2,427 pipeline handles**. It passed Continue and reached the black transition after the illustrated sequence. Its last completed flip was **#2,760 at 222.41 s**. The renderer reported **11,286 guest-view imports** and zero refusals or recorded shader accesses through those imports.

The final unfinished frame profile covered **36.06 s** with no completed flips. It attributed **9.85 s** to GPU waits inside execute-thread readbacks and **6.29 s** to execute-thread compiler waits. The title exited with status **139** after **264 s**. REA matched the terminal instruction to the earlier watchdog callback that writes a marker to address zero. The kernel recorded no AMDGPU fault, ring timeout, or reset. The last screenshot was black with shader preparation still visible. [Earlier watchdog capture](2026-11-28-later-ps5-branch-builds.md#second-warm-run-with-graphics-recipe-capture)

REA also decompiled the separate guest assertion at `0xaafe90` from the preceding disabled run. Both it and the earlier assertion at `0xab7236` check the same range-table layout. They read their input from different fields. The producer of those values remains unverified.

## APR completion retest

I applied Rafael Mendes's single-store APR fix as `4e1b2d279c`. This addresses a guest completion that can be observed, cleared, and then written again before the consumer reuses it. With the same test executable, the original library rewrote the completion in **3 of 24** alternating trials. The patched library passed **24 of 24**. All **15** selected APR and AMPR tests passed after the change. The dependency that triggered the title watchdog remains unverified. [Upstream APR fix](https://github.com/boykopovar/AnyPS5/pull/24924)

For the title retest I changed only `libkernel.prx` and reused the exact save and cache seed from the preceding warm run. The last completed flip was **#2,677 at 197.97 s**. The final **130.22 s** unfinished frame profile recorded no further flips, **89.65 s** in execute-thread compiler waits and **6.89 s** in execute-thread GPU waits inside readbacks. The last screenshots stayed black while compute pipelines compiled. The observation ended at about **330 s**. The harness missed the title's exit status and left a disconnected package mount, which I detached. The log recorded no guest assertion or watchdog callback, and the kernel recorded no AMDGPU fault, ring timeout, or reset. This single retest yielded no 3D gameplay sample.

I also rebuilt the plain Arch30 branch at `4fffbba1` and the standalone backport at `007b94a6`. With the same fixture executable, the plain branch rewrote a cleared completion in **4 of 24** alternating trials and the backport passed **24 of 24**. The backport passed all **15** selected tests and merged into `arch/30fps`. [Arch30 backport PR](https://github.com/simnJS/AnyPS5/pull/559)

## Preparing the compute pipelines requested at the transition

I selected compute programs requested without a ready pipeline after the last completed flip in either warm run. The two saved manifests contained **123 recipes for all 27 programs**. Their code inputs matched byte for byte. On the RX 6800 with private RADV **26.3.1**, the offline helper built all 123 variants in **230.2 s** and expanded the Vulkan cache to **95.06 MB**.

A fresh replay of the same recipes loaded that cache and hit **123 of 123** compute pipeline lookups. The replay still translated the modules and made one separate compute-pipeline creation call. It finished in **64.2 s**. Both helper runs loaded Khronos validation and logged zero VUIDs. REA validated the stored driver signatures and payload checksums and verified the cache copied into the title seed.

I replaced only `PPSA38500.bin` in a reflinked copy of the preceding APR test seed. The same runtime loaded **95.06 MB** and passed Continue. Its final completed flip was **#2,860 at 238.42 s**. Across the two title runs, the compile log recorded **50** misses for the selected compute programs with the original cache and **zero** with the prepared cache. Other programs still missed, including the shader shown on the black transition capture.

| Title cache | First unfinished frame sample after 28 s | Completed flips in sample | Execute-thread compiler waits | Execute-thread GPU waits inside readbacks |
|---|---:|---:|---:|---:|
| Original | 28.05 s | 0 | 5.89 s | 6.40 s |
| Prepared | 28.06 s | 0 | 1.32 s | 9.40 s |

The prepared-cache run exited at the known watchdog callback with status **139** after **279 s**. The kernel logged no AMDGPU fault, ring timeout, or reset. The read-only package view detached, and the final captures showed a black frame with the shader overlay. Readbacks took longer than compiler waits in the matched-duration sample. The test did not reach gameplay.

## Readback trace and the RADV transfer queue

I repeated the prepared-cache launch with `KYTY_READBACK_TRACE=1`. The last flip was **#2,836 at 248.29 s**, and the title exited at the known watchdog after **288 s**. The kernel logged no AMDGPU fault, ring timeout, or reset. The launcher detached the read-only package view. This trace adds logging to the readback paths.

REA found **2,419** main-queue readbacks from guest write faults outside the command processor. **2,417** copied four bytes each. **2,416** of all 2,419 requests came from one protected page, and the fault address was on GPU-dirty bytes in only two requests. Main-queue timeline waits totalled **73.75 s**. These are cumulative timings across requests and may overlap. The **92** command-processor read faults that used the main queue recorded **2.6 ms** waiting for ordered execution and **5.43 s** waiting on the GPU timeline. A separate GPU-thread path read back **21.72 MB** across **159** read faults, of which **21.27 MB** was read-ahead.

REA also resolved two imports called by the watchdog's polling loop. The guest reads the timestamp counter and requests a **1,000,000 µs** sleep with `sceKernelUsleep`. It resets its countdown to **30** when the observed progress value changes. The trace did not identify which subsystem was responsible for advancing that value.

Private RADV **26.3.1** on the RX 6800 reported no dedicated transfer family by default. `RADV_EXPERIMENTAL=transfer_queue` exposed a family with two transfer queues. The mirror fixture passed its dedicated readback check with validation enabled. Its log reported the existing `VUID-VkBufferCreateInfo-size-06409` for the virtual mirror buffer, and the guest host-pointer import subcheck was unavailable on this driver.

I repeated the title launch with that RADV flag. Both runs loaded copies of the same save and **95.06 MB** Vulkan cache and used the same runtime and readback trace. With the transfer queue enabled, the title recorded **1,625** readbacks through the transfer queue and **1,269** through the main queue. Without it, the title recorded **2,674** through the main queue. The transfer-queue run's final flip was **#3,012 at 247.00 s**. It exited at the same watchdog with status **139** after **292 s**. Both final captures showed the black transition. The kernel logged no AMDGPU fault, ring timeout, or reset, and both package views detached.

| Dedicated transfer queue | Unfinished frame sample | Completed flips in sample | Execute-thread GPU waits inside readbacks | Execute-thread compiler waits |
|---|---:|---:|---:|---:|
| Off | 28.06 s | 0 | 9.65 s | 0.76 s |
| On | 28.05 s | 0 | 0.36 s | 7.84 s |

Across the full traces, guest write-fault readbacks outside the command processor took **84.19 s** in aggregate with the transfer queue off and **86.19 s** with it on. The four-byte copies still occurred. REA attributed **2,416** of those copies in the first run and **2,502** in the second to four bytes marked dirty by immediate GPU writes on the protected page. The CPU fault address was on other bytes of that page. The transfer queue changed the path and timing of the copies. The comparison yielded no gameplay FPS sample.

## Writer behind the four-byte copies

I repeated the Linux native launch with DMA-BUF import enabled, the default RADV queue configuration, and the same save and **95.06 MB** Vulkan cache. Only `libSceAgcDriver.prx` differed from the previous runtime. The diagnostic records the guest write instruction, the dirty address, and the renderer function that marked the range dirty.

The **100 s** trace recorded **1,545** four-byte readbacks from CPU writes to bytes outside the dirty range. Every sample in that group came from the same x86-64 instruction and one of three offsets on one protected page. Every copy read the same four-byte range, marked dirty by `WriteStreamLabel`. REA decoded the faulting instruction as a regular eight-byte store. All three eight-byte destinations are disjoint from the GPU label. The requests accumulated **15.63 s** of elapsed time, including **13.39 s** of GPU timeline waits. Concurrent requests can overlap.

The title advanced past Continue and completed **1,965 flips** before the time limit. The kernel logged no AMDGPU fault, ring timeout, or reset, and the read-only package view detached. This run verified the source of the readbacks during loading. The writer trace covers both potential callers of `WriteStreamLabel`, and the tested change adds diagnostic fields only.

## Publishing known GPU labels without a staging copy

The next Linux native build added an experimental `KYTY_STREAM_LABEL_READBACK=1` path. When an aligned 32-bit stream label is the only GPU-dirty word on the faulted page, the renderer can publish its known value after the GPU writes it. The patch retains the current ordering and readback path for unknown writes, mixed dirty ranges, and overlapping work. REA decoded the guest sequence as 18 eight-byte stores spaced 32 bytes apart. All 18 destination spans stay outside the label in the traced cases.

Both launches used the same runtime, RX 6800, private RADV **26.3.1**, DMA-BUF guest memory import, save, and **95.06 MB** Vulkan cache. The staging-copy switch was the only change. I sampled each trace at **120 s** of title runtime. `WriteGpuLabel`, used for GPU-ordered `RELEASE_MEM`, accounted for **1,713 of 1,724** samples in the baseline. The rest were `WriteWaitLabel`.

| Stream-label publication | Four-byte label faults | GPU staging copies for those faults | Cumulative GPU timeline wait | Median elapsed time per fault | Loading flips in 120 s |
|---|---:|---:|---:|---:|---:|
| Off | 1,724 | 1,724 | 21.98 s | 5.32 ms | 2,107 |
| On | 1,724 | 0 | 18.56 s | 3.80 ms | 2,160 |

The candidate published **294** of those values with no additional GPU timeline wait. Most of the other requests still waited one scheduler tick beyond the recorded writer. The GPU wait and fault timings can overlap across threads. The flip counts measure loading. All four existing Vulkan fixtures passed on both revisions with the same `VUID-VkBufferCreateInfo-size-06409` report for the virtual mirror buffer.

A focused fixture then checked a completed label at the start of the page and a pending label at its end. Both used the known value and skipped staging. A subsequent GPU overwrite invalidated the remembered value and used the normal four-byte readback. The fixture read the expected value in all three cases and confirmed the neighboring CPU word stayed intact.

I let the enabled run continue to the **315 s** cap. Its last completed flip was **#2,568 at 188.59 s**. The final **126.18 s** unfinished frame profile recorded **92.95 s** in compiler waits. The last captured scene was the black transition with shader compilation still displayed. The kernel logged no AMDGPU fault, ring timeout, or reset, and the read-only package view detached. The run saved a **98.20 MB** Vulkan cache and yielded no open-world sample.

## Retest with the cache saved by the label run

I replaced only the aggregate Vulkan cache in a copy of the preceding save and cache seed. The same Linux native runtime loaded **98.20 MB**, kept DMA-BUF import and stream-label publication enabled, and advanced past Continue. Its final completed flip was **#2,648 at 178.12 s**. The title exited after about **235 s** with status **139** at the same guest watchdog callback. There was no AMDGPU fault, ring timeout, or reset, and the read-only package view detached.

| Vulkan cache | First unfinished frame sample after 28 s | Execute-thread GPU waits inside readbacks | Execute-thread compiler waits |
|---|---:|---:|---:|
| 95.06 MB | 28.05 s | 8.20 s | 0.79 s |
| 98.20 MB | 28.06 s | 11.68 s | 1.82 s |

The longer run with the 95.06 MB cache recorded **111** compute pipeline misses through its cap. The warmer run recorded **80** by its earlier exit. Those totals cover different intervals. Both matched samples had zero completed flips. The warmer run's final profile covered **52.10 s** without a completed frame and recorded **18.50 s** in compiler waits.

REA resolved the watchdog's progress counter and confirmed timestamp writes from two separate routines in the title. One also updates thread-local graphics state. The other iterates a work list and refreshes the same counter between work stages. The last writer at runtime and the reason it stopped remain unverified.

## Combined cache and transfer queue retest

I copied the shader and pipeline caches from both label runs into a new copy of the original save seed. REA validated the file names, matching RADV device signature, and payload checksums of **418** individual driver pipeline binaries. The Linux native title loaded a **98.62 MB** aggregate Vulkan cache. This run also enabled the dedicated transfer queue. Both launches used the same runtime with DMA-BUF guest memory import and stream-label publication enabled.

| Configuration | First unfinished frame sample after 28 s | Execute-thread GPU waits inside readbacks | Execute-thread compiler waits | Command-processor label waits |
|---|---:|---:|---:|---:|
| Aggregate cache and default queue | 28.06 s | 11.68 s | 1.82 s | 7.87 s |
| Combined cache and dedicated transfer queue | 28.05 s | 0.71 s | 0.42 s | 18.18 s |

The combined run issued **222** readbacks through the transfer queue and handled **2,173** faults through stream-label publication. The matched sample recorded **113** GPU label-comparison submissions. The last completed flip was **#2,551 at 169.62 s**. The guest hit the same watchdog callback after about **206 s**, with no AMDGPU fault, ring timeout, or reset. Both matched samples had zero completed flips. The individual effect of each configuration change and the exact label preventing further progress remain unverified.

I also ported the label change to `arch/30fps` without the DMA-BUF import code. Four existing Vulkan fixtures passed on both versions, and the added page-boundary test confirmed exact publication and fallback on overlap. Both builds used the Clang texture-cache annotation and reported the same virtual-buffer-size VUID. [Label publication PR](https://github.com/simnJS/AnyPS5/pull/567) · [Clang annotation](https://github.com/simnJS/AnyPS5/pull/554)

## Tracing the blocked compute queues

I added a local diagnostic for the queue condition, tracked writers, probe outcomes and submitted and completed scheduler ticks. The first run used the same save, caches and transfer-queue settings as the combined retest. Only `libSceAgcDriver.prx` changed in the runtime.

Its last completed flip was **#2,739 at 185.09 s**. In the final **128.19 s** unfinished frame, the execution thread recorded **108.67 s** waiting on compilation. REA found five persistent compute queues waiting on 32-bit counters. In common samples, the probes were still pending and roughly 80–128 recorded operations awaited execution even though all submitted Vulkan work had completed. The title reached its **315 s** cap without an AMDGPU reset.

I ran the same traced build with a new copy of the seed containing the **105.50 MB** aggregate Vulkan cache from that run, the saved shader store, **463** individual driver binaries and **12** linked compute entries. The save and settings matched byte for byte. Its last completed flip was **#2,662 at 234.23 s**, and the guest watchdog fired after about **271 s**. The kernel logged no AMDGPU fault, ring timeout, or reset.

| Cache seed | Unfinished frame sample | Execute-thread compiler waits | Command-processor label waits |
|---|---:|---:|---:|
| Original combined cache | 28.04 s | 8.76 s | 14.23 s |
| Caches saved from the traced run | 28.04 s | 2.29 s | 10.96 s |

In the warmer run, REA found seven queues comparing counters below their target even when execution had caught up to the emitted operations. Three counters read zero and four were one increment short in those samples. A matching pending write appeared later for one counter. The trace establishes that the command processor can still block when there is no execution backlog. It leaves the dependency that delays the writes unresolved. Both sampled windows had zero flips.

The engine attributed **90** graphics waits to prepared stages whose Vulkan pipeline was still unavailable. All 90 pixel program hashes appeared in the existing manifest. Matching the logged vertex and pixel pairs selected **801** candidate recipes covering 89 programs. That match identifies a set of recorded recipes for offline testing. The exact runtime pipeline variant can also depend on its attachment and binding state.

I ran the Linux native offline compiler against **18** candidate recipes for the two longest graphics waits. It created **8** graphics pipelines, rejected three shader specializations and saved a **106.04 MB** Vulkan cache. Adding the shader store from the title expanded the second run to **2,829** pipeline handles. RADV created pipelines for both targeted vertex and pixel pairs. The run hit its compilation budget with the same three rejected specializations and saved a **130.25 MB** Vulkan cache.

I verified the larger cache's payload checksum and RADV device signature, then prepared another copy of the transition seed with only its aggregate Vulkan cache replaced. Neither traced launch produced an open-world FPS sample.

## Retesting the offline Vulkan cache in the title

I ran the same Linux native build, save, settings and transfer queue with the **130.25 MB** aggregate Vulkan cache. The existing queued recipe capture was enabled. The last completed flip was **#2,799 at 198.05 s**. The first unfinished profile after 28 seconds recorded **0.00 s** of execute-thread compiler waits, **16.36 s** of command-processor label waits and **10.98 s** in that thread's readback stage. The profile counted **65** GPU comparison submissions. The last 30.06-second profile still recorded zero execute-thread compiler wait while background compilation was active.

In the sampled stall, seven distinct compute queues appeared with the executor caught up to emitted operations. Sampled host counters were zero or one increment below the expected value. The capture produced zero queued graphics recipes and logged no runtime pipeline stall at the configured reporting threshold. It does not show which individual cache entries served the title. The guest hit the watchdog after **233 s**, and the kernel logged no AMDGPU fault, ring timeout, or reset.

I repeated the run from the same seed with a **240 s** startup wait and a longer harness cap. The title proceeded when its startup wait expired, with **6,853 of 9,531** manifest jobs finished. The startup worker reported idle at **322.13 s**, after completing **7,216** jobs and reporting a partial result. The first flip completed at **265.93 s**. The last was **#3,353 at 460.60 s**. Both launches showed the illustrated loading sequence and then a black transition. Both ended at the guest watchdog, with no AMDGPU fault, ring timeout, or reset.

| Startup wait | After the last flip | Execute-thread compiler waits | Command-processor label waits | Command-processor readback |
|---|---:|---:|---:|---:|
| 0 s | 28.06 s | 0.00 s | 16.36 s | 10.98 s |
| 240 s | 28.06 s | 0.00 s | 17.11 s | 9.60 s |

Both sampled windows had zero flips. The delayed run again showed seven distinct compute queues below their target in samples where execution had caught up. It also recorded a pending `RELEASE_MEM` write from the graphics queue overlapping one of the counters during the stalled frame. The trace lacked the value and publication timing for that specific write. The repeated stall after startup workers went idle rules out an active startup compiler queue as a necessary condition in this configuration. Open-world performance remains unmeasured.

REA decompiled bounded slices of the Linux native title containing graphics, compute, and APR submission call sites. Matching the ELF relocations identified the imports. The compute wrapper derives the submitted queue from a caller-selected index, using IDs spaced eight apart. This gives a candidate source for the recurring queue pattern. The runtime evidence does not yet identify which call submitted a particular wait or which code produced its counter.

## Following graphics-queue label writes

The next Linux native launch used the original **130.25 MB** seed and kept startup compilation in the background. Only the graphics library changed. The new trace records the wait packet, graphics queue depth and sampled writes to labels that another queue is waiting for. Five label and readback fixtures passed with Khronos validation active. The fixtures reported the existing virtual-buffer-size VUID.

The last completed flip was **#2,764 at 217.92 s**. In the first unfinished profile after 28 seconds, the command processor recorded **11.47 s** of label waits and **14.75 s** of readbacks. Execute recorded **1.82 s** of compiler waits. The title hit the watchdog after **256 s** with no AMDGPU fault, ring timeout, or reset.

All **19** idle snapshots after the last flip showed three queued graphics submissions. REA counted **seven** sampled `RELEASE_MEM` producers from the graphics queue writing to addresses awaited by compute queues. At six of those addresses the idle samples contained both a wait for the written value and a wait for the next increment. The snapshots did not identify the packet stopping the head of the graphics queue.

Cross-referencing two more imports confirmed that the guest compute wrapper patches an end-of-pipe label's address and data before submitting the command buffer. The runtime trace observed separate label writes from the graphics queue. Their relation to specific guest submissions remains unresolved.

The queued recipe collector recovered **one** complete graphics recipe with both shader inputs. Its pixel program also appeared in a **445 ms** graphics wait. The RX 6800 offline helper created four pipelines from that recipe, finished successfully and saved a **130.53 MB** Vulkan cache. This is an offline result.

## Graphics queue head and overlapping readbacks

I ran the Linux native graphics-head diagnostic with the original **130.25 MB** seed, the same saved state, private RADV **26.3.1** and the transfer queue. The last flip was **#3,035 at 232.51 s**. The guest watchdog fired after **268 s**. The kernel logged no AMDGPU fault, ring timeout, or reset.

All **17** graphics-head samples after the last flip showed the `REWIND` opcode. The packet address changed in the first seven samples. In the last ten samples the same packet remained at the head with three submissions queued. At those ten sample times, the trace logged no graphics-queue wait on the packet's control word. The command processor checks prior label ordering before dispatching `REWIND` and only records a control-word wait inside the packet handler. This points to the label-ordering check. The required sequence, dependency tick and priority callback remain unverified.

REA confirmed the title's call to mark a graphics `REWIND` packet ready, including the argument that sets its ready bit. The static result identifies one publisher path. It leaves the runtime value of the last packet's control word unresolved.

I tested the overlapping-readback change from AnyPS5 PR #568. The runtime checksum comparison changed only `libSceAgcDriver.prx`. Both runs loaded the same **130.25 MB** Vulkan cache and restored **3,847** shader modules and **2,829** pipeline handles. The readback-publication, cross-queue CPU-kick and stream-label readback fixtures passed on both builds with Khronos validation active. Both fixture logs contained the same virtual-buffer-size VUID counts. [AnyPS5 PR #568](https://github.com/simnJS/AnyPS5/pull/568)

| Build | Last flip | Unfinished frame sample | Command-processor readback | Command-processor label wait | Execute-thread compiler wait |
|---|---:|---:|---:|---:|---:|
| Baseline | #3,035 at 232.51 s | 28.05 s | 13.72 s | 11.07 s | 0.00 s |
| Overlapping readbacks | #2,715 at 170.11 s | 28.39 s | 3.83 s | 23.92 s | 7.54 s |

The patched run logged **three** in-flight readback joins and **two** copy-slot joins. The five joined requests were guest read faults on other threads and submitted zero additional copy bytes. The last **144.55 s** unfinished profile recorded **104.76 s** of Execute compiler waits. Two `REWIND` packet addresses accounted for **124 of 143** graphics-head samples after the last flip. The launch reached its **315 s** cap without a guest fatal signal or an AMDGPU fault, ring timeout, or reset. Neither run yielded an open-world sample. The launches performed different amounts of shader work, so the pair does not establish a performance effect from the change.

## What held the graphics queue during the transition

I added a diagnostic to the baseline runtime that distinguishes an outstanding label record, a Vulkan timeline wait and a pending priority callback before the command processor executes a `REWIND` packet. The cross-queue CPU-kick and guest CPU-read fixtures passed with Khronos validation active. I ran the diagnostic using the same save and **130.25 MB** Vulkan cache.

The last completed flip was **#3,300 at 247.24 s**. REA counted **50** sampled `REWIND` waits for an outstanding label record and **eight** for the timeline after that flip. It also found **27** graphics-head samples on `SET_CONTEXT_REG_INDIRECT`. In each of those samples, the command processor was waiting for a register read whose sequence had yet to retire. The gap was **1–106 operations**, with a median of **18**. The graphics command stream continued to advance between waits.

The last **66.10 s** unfinished profile recorded **29.93 s** of command-processor readbacks and **38.49 s** of Execute compiler waits. These stages can overlap. The launch reached the **315 s** cap with a black transition screen and no AMDGPU fault, ring timeout, or reset. It yielded no open-world sample.

The queued recipe collector recovered **19** complete graphics recipes and **33** shader inputs. The Linux native offline helper used those inputs to create **72** graphics pipelines on the RX 6800 and saved a **137.36 MB** Vulkan cache. I checked the payload checksum and device signature and replaced only the aggregate Vulkan cache in a copy of the transition seed.

## Graphics cache scheduling and offline pipeline preparation

I tested the scheduling change in AnyPS5 PR #570 with the original **130.25 MB** cache. Only `libSceAgcDriver.prx` differed from the baseline runtime. Both builds passed the two focused manifest startup and asynchronous pipeline wait tests with Khronos validation active. The asynchronous fixture reported the same `VUID-VkGraphicsPipelineCreateInfo-topology-08773` counts in both builds. The title restored **3,847 shader modules** and **2,829 pipeline handles** in both runs. [Graphics cache scheduling PR](https://github.com/simnJS/AnyPS5/pull/570)

The scheduling run reached Continue and completed its last flip at **174.71 s**. It exited at the guest watchdog with status **139** after **210 s** of wall time. It logged zero runtime graphics pipeline stalls. In the first unfinished profile after **28 s**, it recorded **0.00 s** of Execute compiler waits, down from **13.38 s** in the baseline. Command-processor readbacks still took **12.22 s** and label waits took **15.04 s**. These profiles cover the unfinished frame after each run's own last flip. The two runs reached the transition at different times and performed different amounts of background work.

The final five `REWIND` samples waited for the same label operation. In four samples the Vulkan timeline had completed every submitted tick while the Execute thread was still working through earlier operations. The last graphics-head trace showed Execute **79 operations** short of the target. The last capture showed a black screen with the shader overlay, and the kernel logged no AMDGPU fault, ring timeout, or reset.

I then ran the original runtime with the **137.36 MB** Vulkan cache. The seed checksums showed that the aggregate cache was the only changed file. This run restored the same module and handle counts, passed Continue, and reached its last flip at **174.98 s**. It reached the **315 s** cap at the black transition with no AMDGPU fault, ring timeout, or reset. It logged **115** graphics pipeline stalls. All 115 named a mismatch between the expected and live shader image counts.

| Run | First unfinished frame sample after 28 s | Command-processor readbacks | Command-processor label waits | Execute compiler waits |
|---|---:|---:|---:|---:|
| Original runtime and cache | 28.06 s | 20.17 s | 7.07 s | 13.38 s |
| PR #570 with original cache | 28.05 s | 12.22 s | 15.04 s | 0.00 s |
| Original runtime with prepared cache | 28.04 s | 0.02 s | 23.30 s | 5.89 s |

The last unfinished profile with the prepared cache reached **138.17 s**. It accumulated **76.99 s** of Execute compiler waits and **132.32 s** of command-processor label waits. Those stages overlap. The `REWIND` trace again reached a pending label operation after every submitted Vulkan tick had completed. REA separately decompiled one guest call site that emits `RELEASE_MEM`, emits a `REWIND` packet initialized to zero, saves the packet pointer, and emits a jump in the same command buffer. The runtime samples do not establish which guest call site produced the final blocked packet.

All three runs used Arch30 guest-memory DMA-BUF imports on the same RX 6800 and private RADV **26.3.1** driver. All package views detached. The comparison covers loading and yields no open-world FPS sample for either memory mode.

## Combined cache changes and submission-time translation

I ran the PR #570 runtime with the **137.36 MB** prepared cache, then added PR #576 on top. The save, cache checksums, and other runtime libraries matched between the two launches. Three focused CTest fixtures passed on both builds with Khronos validation active. Both logs contained the same validation errors for virtual buffer size and pipeline topology. [Submission-time specialization PR](https://github.com/simnJS/AnyPS5/pull/576)

| Runtime with the prepared cache | Last completed flip | Title exit | Command-processor readbacks | Command-processor label waits | Execute compiler waits |
|---|---:|---|---:|---:|---:|
| PR #570 | #2,391 at 189.19 s | Watchdog after 226 s | 18.67 s | 7.63 s | 0.97 s |
| PR #570 and PR #576 | #2,432 at 161.64 s | Watchdog after 200 s | 13.97 s | 13.19 s | 3.73 s |

Wait times come from the first unfinished profile after **28 s** following each run's last flip. Both reached the black transition. The logged graphics stalls fell from **eight** to **five**, and the final compiler waits increased from **1.42 s** to **3.73 s**. The workloads varied between runs. Neither result establishes a speed gain or playable 3D. Neither run logged an AMDGPU fault, ring timeout, or reset, and both package views detached.

The final submission scanner report with PR #576 counted **2,388 submissions** and ended **2,387** scans on `REWIND`. The translation worker requested **one compute specialization**, which it dropped before completion, and requested no graphics translations. That scanner stops at every `REWIND`. I also recovered **115 more graphics recipes** from the earlier prepared-cache trace and verified all **116** shader code inputs were available locally.

## Scanning past ready rewind packets

I built local commit `1d216a9b2a` on top of PR #576. Its scanner checks the packet's ready bit with acquire ordering and continues only when the guest has published a supported `REWIND`. The focused submit-ahead fixture crossed a ready packet inside a chained buffer and stopped at the next unready packet. All three selected tests passed on Fedora Linux 45 with Khronos validation and the same VUID counts as the baseline. REA verified a separate guest function that patches a jump target before publishing the rewind. The trace does not identify the producer of each packet the scanner encountered.

The Linux native launch used the same save, **137.36 MB** seed, private RADV **26.3.1**, and RX 6800. Only `libSceAgcDriver.prx` differed from the preceding PR #576 run. At the final scanner report, **4,807 of 4,809 scans** stopped at `REWIND` and **zero** crossed a ready packet. The last completed flip was **#4,807 at 232.96 s**. The game hit the same watchdog after **271 s** of wall time. The final capture showed the black transition with the shader overlay. The kernel logged no AMDGPU fault, ring timeout, or reset, and the package view detached.

The matched **28.05 s** unfinished profile recorded **13.75 s** of command-processor readbacks, **9.28 s** of command-processor label waits, and **3.04 s** of Execute compiler waits. Loading lasted longer on this launch. The ready-packet path was unused and the run yielded no open-world FPS sample.

## Batching urgent readback commands

I added PR #563 to the PR #570 runtime and reused the baseline's save and **137.36 MB** cache. Only `libSceAgcDriver.prx` changed within the runtime. Both builds passed the four focused readback and cross-queue fixtures with Khronos validation active. Each run of the fixtures logged three instances of `VUID-VkBufferCreateInfo-size-06409` for the virtual mirror buffer. [Urgent-command batching PR](https://github.com/simnJS/AnyPS5/pull/563)

The baseline stopped at the black transition. With batching, the title presented **one 3D exterior frame** after a **135.28 s** gap between completed VideoOut flips, then hit the game watchdog at **311 s**. The final capture showed a dark skyline and incomplete rendering. The completed frame's profile recorded **546 draws** and **3,585 dispatches**. The kernel logged no AMDGPU fault, ring timeout, or reset, and the package view detached.

At **28.05 s** into the frame that eventually completed, the command processor had spent **10.83 s** on readbacks and **16.43 s** on label waits. Execute compiler waits took **9.05 s**. By the time the frame completed, Execute compiler waits had accumulated to **109.48 s**. These stages can overlap. In the baseline's corresponding **28.04 s** unfinished sample the figures were **18.67 s**, **7.63 s**, and **0.97 s**.

Across the whole run, the detailed command-processor logs recorded **263** readbacks and **5.96 s** of time queued for handoff or release. The baseline recorded **404** and **8.76 s**. These totals cover different workloads from separate launches. The exterior frame establishes rendering progress. Reproducible performance and player control remain unverified.

I repeated the batching build with the `_PipelineCache` directory saved by that run. The save and other seed inputs kept the same checksums. It loaded **142.91 MB** of Vulkan cache and restored **3,925 shader modules** and **2,961 pipeline handles**, up from 3,847 and 2,829. The repeat hit the watchdog at **212 s** during the black transition, before any visible exterior frame. The kernel logged no AMDGPU fault, ring timeout, or reset, and the package view detached.

The repeat's **28.04 s** unfinished profile recorded **10.64 s** of command-processor readbacks and **15.35 s** of label waits, with **zero** Execute compiler waits. In the last `REWIND` sample, the Vulkan timeline had completed every submitted tick while the target label operation was still outstanding. Loading remains the limiting stage for an open-world xmem comparison.

## Tracing pending rewind labels through the CPU stages

I built local diagnostic commit `4f645b31ec` on top of the batching runtime. The trace records the label's source and the latest Resolve and Execute sequence numbers. Four focused readback and cross-queue fixtures passed with Khronos validation active. The baseline and diagnostic both logged three instances of the existing mirror-buffer size VUID.

The default-pipeline run loaded the **142.91 MB** seed, passed Continue, and reached the watchdog at **206 s** during the black transition. It recorded **92** pending-label samples after its final flip. All 92 involved the callback that preserves ordering for a wait evaluated from a known write. In **53** samples the target sequence was still ahead of the last operation forwarded by Resolve. In **54** samples all submitted Vulkan work had completed, and **35** of those targets were still ahead of Resolve.

One label stayed pending across **four samples over 3.00 s**. In the first sample the label was still ahead of Resolve. In the next three the label had reached the Execute queue, which was holding on an earlier indirect draw. The Vulkan timeline was caught up in all four samples. Operation counts are sampled positions on separate CPU threads and can change while the trace is read.

I repeated the traced runtime twice with `KYTY_GPU_PIPELINE=3`. This keeps command processing and recording enabled and bypasses the separate Resolve stage. Both launches used the same save, **142.91 MB** cache and RX 6800. Both passed Continue and hit the same guest `int 0x41` assertion earlier in loading. The last completed flip was **#1,179 at 64.06 s** and **#688 at 46.75 s** respectively. The harness lost both guest exit statuses. I stopped the remaining test scopes and detached the disconnected package views. The AMDGPU journal recorded no fault, ring timeout, or reset in any of the three launches.

REA matched the repeated assertion to a guest helper returning a null object pointer. Its code includes both an allocation failure path and a later cleanup path that returns null. The traces establish the failed return check. The runtime reason for the null result remains unverified. I retained the default three-stage configuration for subsequent testing. Open-world FPS and player control remain unmeasured for this configuration.

## Generic graphics image tables at the first 3D transition

I added PR #585 to the three-stage diagnostic build. It reserves more slots when an exact graphics recipe uses a heap-backed indirect image root and lets a generic graphics shader bind an inactive image table through a single null entry. The same three focused fixtures passed on the RX 6800 for both builds with Khronos validation active. Both logged four instances of the existing `VUID-VkGraphicsPipelineCreateInfo-topology-08773`. Runtime checksums showed one changed file, `libSceAgcDriver.prx`, out of 413. [Generic image-table PR](https://github.com/simnJS/AnyPS5/pull/585)

Both Linux native launches used the same copied save, the same **137.36 MB** Vulkan pipeline cache, private RADV **26.3.1**, and DMA-BUF guest memory imports. The patch changes a source file included in the shader-store stamp. The baseline restored **2,949** shader modules and the patched build restored **zero**. Both received a single image-matched Continue press.

| Build | Last completed flip | End of run | Command-processor readbacks in the unfinished frame | Command-processor label waits | Execute compiler waits |
|---|---:|---|---:|---:|---:|
| Baseline | #2,565 at 190.30 s | Guest watchdog at 225 s | 12.55 s | 13.16 s | 0.00 s |
| PR #585 | #2,464 at 147.94 s | Harness time limit at 315 s | 0.04 s | 24.21 s | 6.21 s |

REA read the profile at about **28 seconds** into each unfinished frame. The stages can overlap. By the final patched sample, Execute had accumulated **106.52 s** of compiler waits. The detailed log attributed **60 graphics waits** and **27 compute waits** to missing generic recipes. The individual wait lines have a logging threshold. Both final captures showed the black transition with the shader overlay. Both package views detached, and the kernel logged no AMDGPU fault, ring timeout, or reset. This measures starting both builds from the same files. The shader-store rebuild leaves the patch’s warm-cache impact and open-world performance unverified.

## Warm-cache comparison with DMA-BUF on and off

I ran the PR #585 runtime again on Fedora Linux 45 with the RX 6800 and private RADV **26.3.1**. Both launches used the same runtime and reflinked copies of the same save and cache. I verified the seed checksums after both runs. Each loaded the **152.60 MB** Vulkan cache, restored **3,283 shader modules and 2,741 pipeline handles**, and advanced Continue once after an image match. The option that changed was `KYTY_HOST_IMPORT_DMA_BUF`.

| DMA-BUF | Last completed flip | Command-processor readbacks | Command-processor label waits | Execute compiler waits |
|---|---|---:|---:|---:|
| Off | #3,953 at 204.58 s | 10.90 s | 16.68 s | 23.32 s |
| On | #3,886 at 199.19 s | 0.02 s | 27.10 s | 16.56 s |

Wait times come from the first profile at about **28 s** into each unfinished frame. These stages can overlap. The imports-on run's last memory report recorded **7,422 imports**, **3,023.6 MiB** mapped, zero refusals, and zero recorded shader accesses through the imports. The imports-off run logged zero imports and **14,488** refusals from the host-pointer fallback.

REA counted **113** logged graphics pipeline stalls with imports on, all reported as missing pipelines. A label remained pending across **105 samples over 104 s** while Execute worked through prior indirect draws. With imports off, the log recorded **18 graphics and seven compute stalls**. The longest sample span for one pending label covered **53 s** of earlier indirect dispatches. Both launch windows ended black with the shader compilation overlay at the **315 s** test limit. Both package views detached and the kernel logged no AMDGPU fault, ring timeout, or reset. The runs processed different 3D commands and yielded no open-world FPS sample.

## December 2 retest on current Arch30

I rebased the two Linux shared-backing commits onto AnyKyty `6e43a499`. The resulting Linux native candidate `440a4d33` passed `kyty_shim_guest_host_dma_buf_sparse` on the RX 6800 with stock RADV **26.2.7**. GPU reads matched the pages written before and after mapping a **4 GiB** sparse range. Unwritten pages stayed outside the imported view. The test also verified that unmapping removed the outstanding holes. REA confirmed that the guest and direct-memory files were visible through aliases at their nonzero offsets. All three selected CPU tests passed with core dumps disabled. [DMA-BUF PR](https://github.com/simnJS/AnyPS5/pull/644)

With DMA-BUF off, the wider mirror test ended with `PageManager fatal: destroyed with live page state` at both the upstream and patched revisions. The wide test and the passing focused test reported the existing Vulkan `VUID-VkBufferCreateInfo-size-06409` for the large sparse mirror. The kernel recorded no GPU fault, ring timeout, or reset. This run covered fixtures with the game closed.

### Matched title startup on host RADV

I ran the PR #644 revision with all 413 libraries and host RADV **26.2.6** on the RX 6800. Both launches used the same Linux native executable, a read-only package view, and reflinked copies of the same save and cache. The launch option that changed was `KYTY_HOST_IMPORT_DMA_BUF`.

| DMA-BUF | Outcome | Completed frame profiles | Latest guest-view import report |
|---|---|---:|---:|
| Off | SIGSEGV at 18 s during a RADV host-pointer allocation | 0 | No completed imports reported |
| On | Passed Continue and hit the 230 s limit on the illustrated loading screen | 4,374 | 6,301 imports covering 2,899.8 MiB, zero refusals |

The off trace points to `vkAllocateMemory` from `GuestHostView::ImportPiece`. The fault was in `libvulkan_radeon.so` at address `0x20`. The reason the driver dereferenced that address remains unverified. With imports on, the first completed profile was at **18.59 s** and the last at **229.67 s**. The final capture still showed shader compilation. Both package views detached, the shared seed and runtime checksums matched afterward, and the host logged no GPU fault, ring timeout, or reset. This comparison measures startup progress. Open-world FPS remains unmeasured. [Exact candidate](https://github.com/gmankab/simnjs-anyps5/commit/440a4d333b90a814ec3fa1dc9dc14e5f32c9c236)

### Warm-cache transition and the RADV callback workaround

The matched startup pair restored zero shader modules. I copied the enabled run's updated state into a new warm seed. The next Linux native launch restored **3,341 modules**, **2,189 pipeline handles**, and a **25.94 MB** Vulkan cache. It advanced Continue and completed frame profile **#2,595 at 176.27 s**. The final capture showed the black transition and shader compilation. The unfinished frame had zero flips in **60.13 s**, with **28.69 s** of execute-thread pipeline compilation waits and **29.08 s** of guest label waits. The waits can overlap. The title exited at **241 s**. REA confirmed the terminal guest callback writes to address zero, matching the watchdog seen in earlier tests. [Earlier watchdog capture](2026-11-28-later-ps5-branch-builds.md#second-warm-run-with-graphics-recipe-capture)

The Fedora debug symbols matched the exact host RADV build ID. They mapped the 18-second fault from the disabled run to `radv_device_memory_emit_report`, where the failed-allocation report dereferenced a null `mem->bo`. I extended AnyKyty's existing `KYTY_DISABLE_DEVICE_MEMORY_REPORT=1` switch to Linux. With DMA-BUF off, the patched driver call returned the refusal and the renderer continued through the sparse mirror. [Mesa source](https://gitlab.freedesktop.org/mesa/mesa/-/blob/mesa-26.2.6/src/amd/vulkan/radv_device_memory.c#L22-41)

The first retest changed only `libSceAgcDriver.prx` from the 413-library DMA-BUF candidate. It passed Continue and reached the **80 s** limit. I then rebuilt all 413 libraries from the exact standalone PR branch, with the same Linux native executable, original seed and host RADV. It also passed Continue and produced **1,329 completed frame profiles** before the **65 s** limit. Both read-only mounts detached and the kernel logged no GPU fault, ring timeout, or reset. This verifies the startup workaround. An open-world FPS comparison is still pending. [Standalone callback PR](https://github.com/simnJS/AnyPS5/pull/645)

### Matched warm-up and Continue prompt

With the Vulkan memory-report callback disabled, I ran both DMA-BUF settings with the same 413 libraries, host RADV **26.2.6**, and reflinked copies of the updated 3D-transition cache. Each launch used a **180-second** pipeline startup wait and a **540-second** run limit. Both restored **3,742** shader modules and **2,564** pipeline handles. The completed frame profile counts were **10,340** with DMA-BUF on and **10,292** with it off. They cover startup and the Continue screen.

The input watcher stopped after **210 seconds**. I replayed its image matcher against the saved screenshots. It first matched Continue at **216 seconds** with DMA-BUF on and **217 seconds** with it off. The title stayed at the prompt through both time limits. The enabled arm logged **277 imports covering 1,577.4 MiB** with zero refusals. The disabled arm logged **573 refusals** and zero imports.

I extended the watcher to the run's duration and repeated both settings. Both titles exited with the same guest resource assertion before any completed frame. A control with the earlier cache and zero startup wait reached the same assertion. REA located the helper that compares two resource counts. The debugger observed **13 and 14**, with one resource callback returning false in the helper. The host recorded no GPU fault, ring timeout, or reset in these runs.

The DMA-BUF follow-up in PR #644 passed `kyty_shim_guest_host_dma_buf_sparse` on the RX 6800 using stock Toolbox RADV **26.2.7**, with `VK_EXT_external_memory_host` omitted from the Vulkan device. The existing sparse-mirror size warning appeared during validation. This verifies the import path without a host-pointer extension. Open-world FPS remains unmeasured. [AnyKyty update](https://github.com/simnJS/AnyPS5/pull/644) · [Related AnyPS5 change](https://github.com/boykopovar/AnyPS5/pull/16474)

### Storage failure during startup

The failing callback tried to open the stream for `data.rpf`. A syscall trace showed that the file opened successfully and the first **8,191-byte** read returned `EIO`. The read-only package view reported a matching I/O error from its backing package, and the host logged sector read errors on the source SSD. Earlier USB resets and read timeouts had taken the disk offline and forced Btrfs read-only. The USB path and the SSD remain possible sources of the transport failure.

After reconnecting through the same cable and port, the disk returned online. The same read and a second sample at **1 MiB** succeeded through a fresh read-only package view. A **75-second** control with the earlier seed, zero startup wait, DMA-BUF off and the memory-report callback disabled passed the previous assertion and advanced Continue. It reached the planned time limit. The package view detached and Btrfs recorded zero errors during the control. This verified startup recovery for that run.

### DMA-BUF comparison after reconnecting the SSD

I repeated both DMA-BUF settings on the Linux native runtime with PR #644 at `440a4d33`, the memory-report callback workaround, stock RADV **26.2.6**, and the RX 6800. Each launch restored **3,742 shader modules**, **2,564 pipeline handles**, and a **28.09 MB** Vulkan cache from a reflinked copy of the same seed. The startup wait was **180 s** and the run limit was **540 s**. The shared seed checksums matched after the runs.

| DMA-BUF | Continue input since launch | Last completed flip | End of run | Command-processor readbacks | Command-processor label waits | Execute compiler waits |
|---|---:|---:|---|---:|---:|---:|
| On | 257.53 s | #4,997 at 444.35 s | Guest watchdog at 483 s | 11.90 s | 14.04 s | 2.24 s |
| Off | 217.54 s | #3,193 at 346.45 s | Harness limit at 540 s | 7.48 s | 19.36 s | 22.48 s |

The input watcher in the enabled run timed out early because its extended timeout was missing inside Toolbox. I restarted it and it matched Continue. The first disabled attempt lost its test controller and later hit a different startup assertion before any presentation. REA confirmed the assertion checked a zero resource field. The reason that field was zero remains unverified. I repeated the disabled run in a separate scope with both host guards and the corrected watcher.

The wait columns use the first unfinished-frame profile about **28 s** after each run's last flip. The stages can overlap. The enabled sample recorded **439 draws and 4,536 dispatches**, and the disabled sample recorded **3,020 draws and 13,866 dispatches**. Over the corresponding **27 s** DRM samples, the graphics engine was active **2.25%** with imports enabled and **1.84%** with imports disabled. The two launch timelines and command workloads differed.

With DMA-BUF on, the last report counted **9,796 imports covering 3,300.0 MiB**, zero refusals, and zero shader accesses counted through the imported-page fallback. With it off, the report counted zero imports and **14,459** refusals. In the disabled run's final **192.25 s** unfinished frame, Execute accumulated **149.72 s** of compiler waits. The longest stalls included compute variants needing more image bindings than the prepared variants and a prepared module that still needed a driver pipeline.

Both final captures showed the black transition with the shader overlay. Both package views detached, the host logged no GPU fault or USB reset, and the Btrfs error counters stayed at zero. Open-world FPS and the effect of DMA-BUF on gameplay remain unmeasured. [DMA-BUF PR](https://github.com/simnJS/AnyPS5/pull/644) · [Memory-report callback workaround](https://github.com/simnJS/AnyPS5/pull/645)

### Reusing the pipeline cache saved at the transition

I repeated the DMA-BUF-off launch with its saved emulator pipeline cache. The Linux native executable, RX 6800, stock RADV **26.2.6**, save, Mesa disk cache, **180 s** startup wait, and **540 s** title limit stayed the same. REA verified the loaded RADV library's build ID. The copied cache contained **510 additional compute pipeline binaries**. All 510 passed their file-key and payload checksum checks. The repeat restored **4,048 shader modules**, **2,831 pipeline handles**, and a **29.92 MB** Vulkan cache.

| Emulator pipeline cache | Continue input since launch | Last completed flip | Compute stalls logged after last flip | Graphics stalls logged after last flip | Final unfinished frame | Execute compiler waits in that frame |
|---|---:|---:|---:|---:|---:|---:|
| Earlier seed | 217.54 s | #3,193 at 346.45 s | 35 (134.25 s) | 11 (16.78 s) | 192.25 s | 149.72 s |
| Saved at the transition | 218.37 s | #3,633 at 341.28 s | 0 reported | 175 (187.41 s) | 198.28 s | 186.94 s |

The stall log has a duration threshold and can include overlapping waits. At about **28 s** into the unfinished frame, the earlier run recorded **7.48 s** of command-processor readbacks and **19.36 s** of label waits. The saved-cache run recorded **1.43 s** of readbacks and **25.61 s** of label waits. All **175** logged graphics stalls in that repeat named a missing pipeline. Both launches reached the time limit with black output and the shader overlay. The kernel and Btrfs reported zero faults during the repeat, the seed checksums were unchanged, and its read-only package view detached. Open-world FPS remains unmeasured.

### Graphics pipeline binary round trip

I matched **174 of the 175** graphics stalls above to nearby compiler records using the fragment program identity. In those records, the manifest identifies the paired stages as vertex and fragment. The five longest waits lasted **6.97–8.35 s**. Their nearby Vulkan compile calls lasted **0.64–1.31 s**. The association uses program identities and log proximity. The timing outside those calls remains unattributed.

I built AnyKyty PR #638 as local revision `d610c561` on top of the transition runtime. On the RX 6800 with Fedora Linux 45 Toolbox RADV **26.2.7** and Khronos validation **1.4.350**, both the baseline and the patch passed the cache-off fallback and cache-enabled binary tests. The patch's fixture captured a **52,894-word** vertex and fragment graphics pipeline in **18.9 ms** and restored the same pipeline binary successfully. The four fixture runs logged zero Vulkan validation errors and zero host GPU faults. This verifies an eligible synthetic pipeline. The title transition and gameplay performance with the patch are pending. [Graphics pipeline binary PR](https://github.com/simnJS/AnyPS5/pull/638)

### Live graphics cache test and descriptor-pool stop

I ran the PR #638 build with the cache saved by the previous graphics-stalled launch. The RX 6800 used stock host RADV **26.2.6**, DMA-BUF off, the memory-report workaround and the same save. I changed the runtime and emulator cache together and set a **720 s** cap. Only `libSceAgcDriver.prx` differed across the 413 runtime files. It loaded **77.82 MB** of Vulkan cache and restored **4,094 modules** and **3,484 pipeline handles**. Startup released the guest after **66.81 s** with a partial manifest. The last completed flip was **#3,814 at 261.25 s**.

The run saved **381 graphics pipeline binaries**. The queued-recipe collector recovered **eight** complete graphics recipes and reported **one** with a missing stage. Of **695** unresolved startup modules, **688** failed the resource specialization check. The earlier saved-cache run's **175** stalled fragment program identities each matched at least one of those failed specializations. This matches programs across the two runs. It leaves the exact specialization of each stalled draw unverified.

The final capture showed the black transition with the shader overlay. In the **12.03 s** unfinished frame, the Execute thread spent **5.17 s** waiting for compilation, and the renderer recorded **1,266 draws and 920 dispatches**. The game exited with status **65** at **278 s** after a transient `vkCreateDescriptorPool` failure. The original assertion omitted the Vulkan return code and pool sizes. The package view detached, the seed checksums matched, the Btrfs counters stayed at zero, and the host recorded no GPU fault. I prepared a repeat that logs the failed pool request. Open-world FPS remains unmeasured. [Graphics binary PR](https://github.com/simnJS/AnyPS5/pull/638) · [Descriptor pool issue](https://github.com/simnJS/AnyPS5/issues/340) · [Pool-reuse PR](https://github.com/simnJS/AnyPS5/pull/675)

### Descriptor pool allocation reproduced

I repeated the launch from the same seed with diagnostic revision `addcae086b`. It adds logging to the transient pool creation failure path. The RX 6800, stock host RADV **26.2.6**, save, launch options, and **720 s** cap stayed the same. The title presented one incomplete exterior frame with the shader compilation overlay. The gap between completed flips **#4,368** and **#4,369** was **257.24 s** on the host monotonic clock. The run ended at **577 s**, before I could verify player control or measure open-world FPS.

`vkCreateDescriptorPool` returned **`VK_ERROR_OUT_OF_DEVICE_MEMORY`** for a pool with `maxSets=1024` and `flags=0`. It requested **262,144 sampled images**, **8,192 storage buffers**, **4,096 uniform buffers**, **1,024 storage images**, and **1,024 samplers**. The runtime held **464 persistent pools** and **14 retired transient pools**. The result identifies the failed Vulkan call. The underlying resource limit remains unverified. The title exited with status **65**. The read-only package view detached, the seed checksums matched, and the storage and GPU guards recorded zero new faults. [Descriptor pool issue](https://github.com/simnJS/AnyPS5/issues/340)

### Pool reuse at the 3D transition

I tested PR #675 as local revision `67599ea8` against the diagnostic build. Both revisions passed **eight** descriptor and runtime-table tests on the RX 6800 with Toolbox RADV **26.2.7** and Khronos validation **1.4.350**. Both logs confirmed the validation layer loaded and contained zero Vulkan validation errors. In the live launch, only `libSceAgcDriver.prx` differed across the 413 runtime files. The launch used the same save, shader seed, and stock RADV **26.2.6** as the diagnostic run. [Pool reuse PR](https://github.com/simnJS/AnyPS5/pull/675)

The patched run passed Continue. The last completed flip was **#4,126** and the last screenshot showed a black frame with the shader-compilation overlay. In the final **328.53 s** unfinished frame, the Execute thread accumulated **263.95 s** of pipeline waits. Over the run, **24** synchronous compute pipeline waits of at least three seconds totaled **254.98 s**. The renderer logged one persistent-pool creation failure for **131,072 sampled images** with **444 live sets**. It then logged the retry of an exact transient allocation after reclaiming **40** pools.

At **593 s**, the GPU guard ended the run after AMDGPU reported a graphics-ring timeout while the title's `kytyGpuRecord` thread was active. The kernel reported PCIe completion errors during the same incident and a successful graphics-ring reset. Niri stayed running. The package view detached, the seed matched its checksums, and Btrfs recorded zero new errors. Open-world performance and the initiating GPU fault remain unverified.

I prepared a separate seed using the cache saved by the diagnostic run. It preserves the original save and host Mesa cache. Its **423** additional pipeline binaries passed filename-key and payload checks, including **34** saved compute entries that took over three seconds to build in the diagnostic run. Runtime reuse from this seed is pending.

### Unified AnyKyty build and retirement fixture

I built unified `AnyKyty` at `a79cd8d8` with the three DMA-BUF commits and the Linux memory-report callback workaround. The Toolbox build reproduced the missing bundled Vulkan header in `RunReport.cpp`. Applying the upstream include-scope patch produced **413** runtime libraries. REA confirmed that the relinked executable resolved `libc.prx`, `libkernel.prx` and `libSceAgcDriver.prx` from that runtime. [Unified source](https://github.com/simnJS/AnyPS5/commit/a79cd8d8d3079fc8eb6b5d0a660467d2bd543bc9) · [Linux build result](https://github.com/simnJS/AnyPS5/pull/673#issuecomment-7352561877)

The DMA-BUF sparse-import, buffer-cache, tracker, descriptor-budget and three run-report fixtures passed. The two sparse-mirror tests emitted the known `VUID-VkBufferCreateInfo-size-06409`. The oversized descriptor-pool fixture timed out at **30.04 s** on both the upstream control and the DMA-BUF build. The mock never signalled a submitted retirement after the renderer changed to wait through timeouts.

I made the fixture return one timeout and then signal the requested tick. On the RX 6800 with RADV **26.2.7** and Khronos validation **1.4.350**, the oversized-pool and budget fixtures both passed in **0.33 s**. The log showed reclamation of one pool after the submitted tick completed and contained zero VUIDs. The change is confined to the test. [Retirement fixture PR](https://github.com/simnJS/AnyPS5/pull/710)

The first guarded title launch with the unified runtime enabled DMA-BUF on host RADV **26.2.6**. It restored zero modules and zero pipeline handles from the previous shader store because the build stamp changed. The launch is used to populate a store compatible with this runtime before comparing DMA-BUF on and off.

The cache-building run passed Continue at **217.08 s**. Its last completed flip was **#3,558 at 417.93 s**. At about 28 seconds into the unfinished frame, the profile recorded **9.65 s** of command-processor readbacks, **16.11 s** of guest label waits, and **3.89 s** of execute-thread compiler waits. These timings can overlap. The last DMA-BUF report counted **11,738 imports covering 3,787.5 MiB** and zero refusals.

It exited with status **139** at **483 s**. REA decompiled the faulting guest callback at `0x8fd3a40` and confirmed that its first instruction writes to address zero, matching the earlier watchdog signature. The last window capture showed a black transition. Both host guards were clear, Btrfs recorded zero new errors, and the read-only package view detached.

I copied the **199.94 MB** rebuilt shader store, the runtime and Mesa caches, and the original save into a checksum-verified seed for both DMA-BUF settings. The first warm launch loaded the new store and restored **1,592 modules** and **1,347 pipeline handles**. The cache-building run provides startup and transition measurements. Open-world performance remains unmeasured.

### Warm DMA-BUF-off transition and ring recovery

The first arm used DMA-BUF off. It passed Continue at **139.67 s**, completed its last flip **#4,272 at 295.56 s**, and stopped at **372 s** after the GPU guard observed an AMDGPU graphics-ring timeout. The kernel named the title's `kytyGpuRecord` thread and reported a successful ring reset. Niri kept the same process. The package view detached, and Btrfs reported zero errors before and after the run.

The first unfinished-frame profile covered **28.04 s** with zero flips. It recorded **4.59 s** of command-processor readbacks, **22.09 s** of guest label waits, and **15.09 s** of execute-thread compiler waits. These timings can overlap. The last profile covered **74.11 s** without a completed frame. The final screenshots showed a black transition.

The two PCIe request addresses in the kernel log fall inside the RX 6800's register BAR. The kernel logged those requests after it began dumping GPU state. The initiating cause of the ring timeout remains undetermined. The DMA-BUF-on arm from the matched seed is pending.

### Offline validation of the last three costly compute modules

I extracted three compute modules from the warm run's appended shader-store records and matched their guest shader and module IDs to the pipeline log. The runtime logged successful pipeline creations of **6.53 s**, **8.41 s** and **8.70 s**. The modules contained **434,011 to 464,490 SPIR-V words** and **88 to 94 structured loops** each. These are compilation timings. The journal leaves the precise GPU work that initiated the ring timeout unresolved.

All three modules passed offline SPIR-V validation with the uniform buffer standard layout feature enabled. AnyKyty already requires the feature to create the Vulkan device. I reproduced the optional debug validator's false rejection using both the three saved modules and a synthetic 32-bit uniform array. The validator change `463c11f7ea` accepted all four and still rejected an invalid two-byte array stride. The test invoked the production C++ validator with the same SPIRV-Tools library on both sides. In the paired software Vulkan test, the patched validator let lavapipe **26.2.7** create the synthetic module. Both test logs showed Khronos validation **1.4.350** active and zero VUIDs. [AnyKyty pull request](https://github.com/simnJS/AnyPS5/pull/711)

On the **454,344-word** module, the full `spirv-opt -O` pipeline took **8.06 s** and produced an invalid narrow integer constant. Four individual passes left the module size unchanged. I kept the original shader modules in the run's cache.

For the earlier DMA-BUF-on cache-building run, I matched a **112-byte** slice around the logged return address against the local ELF. REA decoded an indirect call at `0x887c558` whose next instruction is the return address `0x887c55a`. The slice loads a callback pointer from the title's memory. The fault stack identifies which callee ran in that instance.

### Watchdog heartbeat condition

I used the local ELF unwind table to recover the entire **1,177-byte** function around that call and decompiled it with REA. The executable's PLT relocations and the runtime's export table identify the clock imports as `sceKernelReadTsc`, `sceKernelGetTscFrequency`, and `sceKernelUsleep`. The function sleeps for one second per check. One path counts **30** checks while the heartbeat timestamp stays unchanged. A separate path checks individual wait timestamps against **300 guest seconds**. Both paths reach the same fatal callback.

The `R13` and `R15` registers in the DMA-BUF-on failure were both **zero** at callback entry. The countdown path decrements `R13` to zero and clears `R15` immediately before entering the shared block. The individual-wait path carries the live countdown value into the block. The saved values therefore point to the heartbeat countdown. The routine can also reset the countdown when a sleep interval measures more than **two guest seconds**. Outside the watchdog itself, I verified six direct stores to the heartbeat timestamp in two functions. REA showed that each of those stores uses a fresh `sceKernelReadTsc` result. Which renderer dependency prevented the heartbeat from advancing remains unresolved.

I matched the first heartbeat writer's imports to the Linux native runtime's AGC export aliases and checked the three procedure bodies with REA. This writer refreshes the timestamp before a path that calls `sceAgcCbReleaseMem`, `sceAgcDcbEventWrite`, and `sceAgcDcbSetCxRegisterDirect`. This identifies a command-recording path that advances the heartbeat. The failure log leaves the thread's exact stall point unverified.

I recovered the complete callback at the faulting instruction from the title ELF's unwind table. REA and the decoded instruction both show an explicit store to address zero as its first action. This explains the saved `SIGSEGV` in that run as the title's watchdog termination. The renderer dependency behind the timeout remains open.
