# December 3, 2026 · Kyty Linux native DMA-BUF

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45 with a Radeon RX 6800, Xeon E5-2670 v3, 48 GiB of DDR4, and kernel 7.3.3.

## Vulkan fixture

The Linux native build at `c30554d4` ran the same guest buffer fixture with and without memfd imports. The published `a6ea278d` has an identical source tree and records the test in the commit message. Both fixture arms used Toolbox RADV **26.2.7** with Khronos validation active. Both passed the CPU-to-GPU and GPU-to-guest checks, including a CPU write after a guest remap. The control reported VRAM backing. The memfd arm logged two successful DMA-BUF imports and reported DMA-BUF backing. The validation and host kernel checks were clear. [Kyty pull request](https://git.disroot.org/flo/kyty/pulls/406) · [Tested source tree](https://git.disroot.org/gmanka/kyty/commit/a6ea278df5ecdc5bf136689f8f1656d9fd755d51)

## Title setup

The PS5 build runs through Kyty's Vulkan renderer on host RADV **26.2.6**. It registers two 1920 × 1080 guest output buffers. The compositor runs in a separate 1280 × 720 Weston session. The comparison uses the same executable and read-only package view for both settings. Each arm starts with a separate reflink copy of the same checksummed Prologue save, shader store, RADV cache, and runtime settings. The control sets `KYTY_ZERO_COPY=0` and `KYTY_ZERO_COPY_MEMFD=0`. The candidate sets both to `1`. Both leave `KYTY_VK_GUEST_BACKING=0`.

The offline restamp retranslated **7,311** cached modules, kept **5,668**, and rejected **1,643** whose SPIR-V differed. Precompilation translated all **1,643** and reported **5,823 of 7,036** pipelines ready before the preparation timeout. Both arms use the same retained checkpoint. The first emulator launch loaded **7,311 modules** and **7,036 known pipelines**, with Vulkan pipeline creation continuing in the background. These counts describe startup cache state.

## Prologue bunkroom

The camera stayed fixed after the movement tutorial appeared. The measurement counts distinct, completed guest presentations on the main video output for 24 seconds. Captures at roughly seven-second intervals confirm the same window view and movement prompt throughout. I calibrated the image check from this build's captures because it rendered the character differently from the older reference. The same calibrated check applies to both arms. The spacing statistic uses host observation times.

| Xmem | Completed presentations | Presentations per second | P95 spacing |
| --- | ---: | ---: | ---: |
| Off | 22 | **0.92** | 1,133 ms |
| Requested, VRAM fallback | 19 | **0.79** | 1,333 ms |

The control accepted Continue at about **86.5 s**. It reported **108** completed presentations in a 30-second stretch of the parking-lot cinematic, or **3.60 per second**. The lighting and character animation were visibly incomplete. That interval recorded **11,859** buffer readbacks and zero new pipelines. The control reached its **1,020 s** time limit. The kernel and storage guards stayed clear, and the read-only package view detached.

The requested-on arm accepted Continue at about **155 s** after I restarted its screenshot observer. The observer had read a PNG while Weston was still writing it. The same input prompt and camera were confirmed later in this arm. The runtime logged **4,755** VRAM fallback events and **zero** DMA-BUF admissions. The scene observer stopped the run after the sample. The GPU and storage guards stayed clear, and the package view detached. The two rows measure the two VRAM runs. Open-world FPS and the effect of successful DMA-BUF import remain unmeasured.

Kyty's normal window setup selected the external-memory fd and DMA-BUF extensions only for Vulkan guest backing. The memfd importer uses ordinary backing and requires both extensions. The compute fixture enabled those extensions directly, which explains why it passed before the title exposed the missing setup. [Kyty pull request](https://git.disroot.org/flo/kyty/pulls/406)

## Vulkan device setup fix

I tested the fix through Kyty's normal Wayland window setup using a synthetic title ID and an empty shader store. The old build with memfd requested and both settings on the patched build completed on host RADV **26.2.6** with Khronos validation active and zero validation errors. Only the patched, enabled arm reported both required Vulkan device extensions enabled. Both buffer-transfer fixture arms also passed again under RADV **26.2.7**. The published commit has the same source tree as the tested binary. [Kyty device setup fix](https://git.disroot.org/gmanka/kyty/commit/a22a9e44d86708716f554787851474f050cef9a4)

### Live imports after the device setup fix

The first patched launch lost its benchmark supervisor before the 3D sequence. I stopped its title scope, checked the host journal and the SSD, and restarted with a separate transient supervisor scope. The retry reported a save-load error. I selected New Game in the private copy of the profile and used the remaining time to check the live import path. The original save and game package were kept read-only during the run.

The first live import succeeded at about **655 s** from launch and covered a **174 MiB** buffer. The log recorded **64** successful memfd DMA-BUF imports in its initial sample, with zero fallback messages. The logging samples successful imports after the first 64. The nighttime opening cinematic completed **107** presentations over **30 s**, or **3.57 per second**, with visible rendering faults. This launch followed a different route into the cinematic, so the earlier VRAM runs provide context only. Open-world FPS remains unmeasured. [Kyty DMA-BUF PR](https://git.disroot.org/flo/kyty/pulls/406)

The emulator exited with status **65** after a guest memory read fault at about **986 s**. The host journal showed no AMDGPU reset or Vulkan device loss. Storage checks passed and the read-only package view detached. The guest fault's cause remains unresolved.

## Matched new-game comparison

Both arms ran the same patched Linux native executable on host RADV **26.2.6**. Each started from the same checksummed cache and a separate copy of the same profile with the imported story slot omitted. Both accepted the same Continue input and reached the movement tutorial. I matched the upper window and the on-screen movement prompt in the retained captures, then counted distinct main-output presentations for **24 s** after the second matching capture. The camera stayed fixed.

| Xmem | Completed presentations | Presentations per second | P95 spacing |
| --- | ---: | ---: | ---: |
| Off | 20 | **0.83** | 1,201 ms |
| On, DMA-BUF imports verified | 28 | **1.17** | 867 ms |

The retained-capture comparison counts **40% more** presentations with DMA-BUF in this one sample per setting. The live observer's independently timed window counted 29 instead of 28 in the enabled arm. The table uses the retained-capture timing for both. The enabled arm logged **64** successful imports and zero fallback messages. Both title processes exited normally, the GPU and storage checks stayed clear, and both read-only package views detached.

Nine complete two-second renderer reports inside each sample counted **2,831 → 271** buffer readbacks and **2.69 s → 0.56 s** in the readback handler. Summed GPU timeline wait time went from **0.21 s to 15.36 s**. The DMA-BUF arm recorded **15,153** waits for GPU reads before CPU writes, including **13,404** encounters with a still-open submission. These counters can cover overlapping work across threads. The measurement covers the fixed-camera Prologue tutorial. Controllable open-world FPS remains unmeasured. [Merged Kyty DMA-BUF change](https://git.disroot.org/flo/kyty/pulls/406)

### Per-buffer fallback trial

I repeated the same setup and retained-capture measurement with `KYTY_ZERO_COPY_WAIT_RATIO=4` and `KYTY_ZERO_COPY_WAIT_MIN=8`. Kyty returned eight busy ranges to VRAM under its existing policy. The log also recorded **64** successful DMA-BUF imports and zero import refusals. The capture counted **19** presentations over **24 s**, or **0.79 FPS**, with **1,234 ms** P95 spacing. The title exited normally and the host guards stayed clear.

In nine complete two-second reports from this sample, the policy reduced zero-copy read waits from **15,153 to 89** and increased buffer readbacks from **271 to 1,251** compared with unrestricted DMA-BUF. The readback handler took **2.23 s** and summed renderer timeline waits took **1.62 s**. Unrestricted DMA-BUF gave the highest presentation rate in these three runs. The fallback setting was local to this test.

### DMA-BUF retirement check

I ran a synthetic regression that queues a GPU read and then returns the imported range to VRAM. On the RX 6800, the stock DMA-BUF arm reached the retirement assertion with a pending GPU read and failed. The patched DMA-BUF arm passed, including verification of the original value after the CPU rewrote the guest alias. The stock and patched VRAM controls also passed. Every arm used RADV 26.2.7 and Khronos validation 1.4.350. All four logs had zero VUIDs and the host GPU guard stayed clear. REA found the pending-read check and wait in the candidate executable. This test measures memory ordering. [Kyty retirement fix](https://git.disroot.org/flo/kyty/pulls/434)

The standalone memory tracker test also failed to link because it references the title metadata lookup. I added a no-title response to the test fixture. The target then linked and its CTest passed in **2.69 s** on the Xeon E5-2670 v3 in Fedora Linux 45 Toolbox. [Kyty test fix](https://git.disroot.org/flo/kyty/pulls/431)

## Renderer used for the comparison

The matched runs exercised Kyty's native renderer. Its buffer cache reads `KYTY_ZERO_COPY`, and the Linux guest memory importer reads `KYTY_ZERO_COPY_MEMFD`. PSVI drive mode delegates rendering to PSVI. The pinned PSVI revision has a DMA-BUF import fixture. An xmem comparison in drive mode needs live import evidence from that renderer. [Kyty buffer cache](https://git.disroot.org/flo/kyty/src/commit/15738438542009f45bad5434fa5fd3fdea378aa7/src/graphics/host_gpu/renderer/cache/bufferCache.cpp) · [Kyty drive mode](https://git.disroot.org/flo/kyty/src/commit/15738438542009f45bad5434fa5fd3fdea378aa7/src/common/nullBackend.h) · [PSVI import fixture](https://git.disroot.org/flo/kyty/src/commit/dc557e09579a97751921b0e06efd0758b5419fb8/crates/psvi-vk/src/dma_buf.rs)

## Controller ABI check

REA matched two calls in the local title to `scePadReadState`. One caller runs its input callback only after the read succeeds and the returned controller is marked connected. A compilation check against AnyKyty's public `PadData` declaration confirmed that `connected` is at byte offset `0x4c`. Future player-control samples can check for a successful, connected read before using image changes to verify movement. [Public pad struct](https://github.com/simnJS/AnyPS5/blob/31dfb8e962f9cdfc00e31a788f43ec932f128671/core/libs/SceTypes.hpp#L1178-L1210)

## Merged Kyty playthrough

**Run by** [@gmankab](https://github.com/gmankab) on the RX 6800 with Fedora Linux 45, host RADV 26.2.6, and kernel 7.3.3. I built Kyty main at `4ec06e53`, including the DMA-BUF retirement fix. The guarded Linux native run used the same copied Prologue seed, a read-only package, and the memfd-enabled settings above. The runtime logged **64 sampled successful DMA-BUF imports**. The memory tracker and two targeted compute tests passed. The larger buffer-cache fixture reproduced the same sampled-depth failure on this build and on the earlier control build. [Merged Kyty source](https://git.disroot.org/flo/kyty/commit/4ec06e53f4dd3cca7f9f632a5c84acf5ac3768da)

| Scene | Window | Completed presentations | Presentations per second | P95 spacing |
| --- | ---: | ---: | ---: | ---: |
| Parking-lot cinematic | 30 s | 102 | **3.40** | 350 ms |
| Stationary Prologue bunkroom with the movement prompt | 24 s | 28 | **1.17** | 1,033 ms |

The parking-lot sample recorded 23,734 zero-copy read waits, including 16,245 encounters with an open submission. The 11 complete two-second reports in the bunkroom sample recorded 18,300 zero-copy read waits, including 15,533 encounters with an open submission. Their summed wait time was **27.55 s** across threads, and they recorded 401 buffer readbacks. The command-chunk reports put zero of the measured read waits inside the command-chunk pool during those samples.

After the bunkroom measurement, opposing controller inputs moved the right window edge from **814 → 765 → 797 px** in the 1280-pixel captures. Backward movement input dismissed the tutorial prompt, and the view progressed from the window to the bunkroom door. This verifies camera control in the Prologue.

Later in the run, AMDGPU logged a graphics-ring timeout attributed to the emulator and recovered the ring. Kyty reported Vulkan device loss. PCIe errors appeared during kernel state capture, before the logged timeout line. The initiating fault remains unverified. The guard stopped the run, the read-only view detached, and Niri stayed active. No fresh save appeared. This run used xmem throughout. A matched merged-build control and a controllable open-world measurement remain pending.

### Offline check of the shared draw sequence

I checked 146 archived emulator log tails. Nine contained end-of-run GPU breadcrumbs. Seven, including the xmem-enabled run above, stopped in the same sequence of three pixel shaders. The latest run stopped at the earlier of two observed boundaries in that sequence. It had no buffer-destruction warning for the guest range named in five of the older logs. The markers identify nearby work. They leave the initiating GPU fault unverified.

The merged Kyty shader checker emitted the archived vertex program and all three pixel programs on the CPU. The default memory-walk limit and the explicit no-limit check produced byte-identical output for those four programs. The three pixel programs contained 13–14 loops in their guest control-flow graphs. A separate diagnostic limit targeted the first two pixel programs in the shared sequence and changed only those two modules. All outputs passed Vulkan 1.3 SPIR-V validation. This check measured translation and byte identity. It left the diagnostic limit's gameplay effect unmeasured. [Kyty shader sources](https://git.disroot.org/flo/kyty/commit/4ec06e53f4dd3cca7f9f632a5c84acf5ac3768da)

### Matched xmem-off control on the merged build

**Run by** [@gmankab](https://github.com/gmankab) on the same RX 6800 and host RADV 26.2.6. The two runs used the same `4ec06e53` executable, checksummed save and cache seed, and read-only package. Continue landed within **0.70 s** of the other launch's time. Each measurement covers **24 seconds** of the same fixed bunkroom camera and movement prompt, confirmed in five captures per setting. The control had no DMA-BUF admissions. A low-priority AnyKyty build was running alongside the control.

| Xmem | Completed presentations | Presentations per second | P95 spacing | Buffer readbacks |
| --- | ---: | ---: | ---: | ---: |
| Off | 19 | **0.79** | 1,700 ms | 3,149 |
| On | 28 | **1.17** | 1,033 ms | 401 |

The readback counts cover 11 complete two-second reports per setting. Their summed readback handler time fell from **2.76 s to 0.64 s**. The enabled sample recorded **18,300** zero-copy read waits with **27.55 s** summed across threads. The control stopped immediately after the stationary sample, exited normally, and detached the package. The kernel and storage checks were clear. This is one measurement per setting in the Prologue. Controllable open-world FPS remains unmeasured.

### Presentation accounting

REA resolved two direct VideoOut submissions in a function from the local PS5 title's Linux native ELF. Both passed the blank buffer index. The function then checked the pending flip count and slept for a millisecond between checks. Kyty implements that index as a blank frame. I joined the presentation IDs from both 24-second bunkroom samples to the raw main-output trace. All **28** xmem-on and **19** xmem-off presentations had a nonnegative image buffer index. [Kyty VideoOut implementation](https://git.disroot.org/flo/kyty/src/commit/4ec06e53f4dd3cca7f9f632a5c84acf5ac3768da/src/graphics/presentation/videoOut.cpp)

### Higher xmem promotion threshold

I repeated the xmem-on launch with the merged `4ec06e53` executable and the same copied save and cache, raising `KYTY_ZERO_COPY_THRESHOLD` from 16 to 64 to delay promoting buffers to DMA-BUF backing. Continue reported a load error. Selecting **Autosave Prologue (1%)** through Load Game in the isolated profile resumed the scripted sequence. The log captured **63 sampled successful imports**. [Merged Kyty source](https://git.disroot.org/flo/kyty/commit/4ec06e53f4dd3cca7f9f632a5c84acf5ac3768da)

Captures bracketed the parking-lot cinematic at title elapsed **926–956 s**. The raw trace recorded **101** image-backed main-output presentations in 30 seconds (**3.37/s**, **333 ms** P95 spacing), with zero blank presentations. Fifteen two-second renderer reports recorded **1,706** buffer readbacks, **22,700** zero-copy read waits, and **15,967** encounters with an open submission. The earlier setting recorded **3.40/s** in the cinematic under a different load route and at a different elapsed time. These runs leave the threshold's performance effect unresolved. The title reached the **1,020 s** time limit with clear GPU and storage checks, and the read-only view detached. The run ended before a matched bunkroom sample or controllable open-world gameplay. The threshold setting was local to this test.

### December 4 playthrough at promotion threshold 64

**Run by** [@gmankab](https://github.com/gmankab) on the same Radeon RX 6800, Xeon E5-2670 v3, Fedora Linux 45, host RADV 26.2.6, and `4ec06e53` Linux native Kyty executable. I kept the original checksummed save and warm cache seed, left DMA-BUF and the promotion threshold of 64 enabled, and extended the run limit to 1,500 seconds. Continue was accepted at **73.57 s**. This launch proceeded through the scripted sequence directly. The log recorded **64** sampled DMA-BUF imports. [Merged Kyty source](https://git.disroot.org/flo/kyty/commit/4ec06e53f4dd3cca7f9f632a5c84acf5ac3768da)

| Scene | Window from title start | Image-backed presentations | Presentations per second | P95 spacing |
| --- | ---: | ---: | ---: | ---: |
| Parking-lot cinematic | 420–450 s | 95 | **3.17** | 383 ms |
| Stationary bunkroom after the movement prompt | 859.82–883.82 s | 29 | **1.21** | 883 ms |

Both samples had zero blank presentations. The bunkroom camera and prompt matched across five captures. Its 11 complete two-second reports recorded **420** readbacks, **18,244** zero-copy read waits, and **15,270** encounters with an open submission. The zero-copy waits summed to **25.01 s** across threads, with **zero** pipeline creations in the window. The earlier threshold-16 measurement in the same room recorded **1.17/s**. These are single samples from separate launches.

Backward and lateral input dismissed the movement prompt and moved the character into the bunkroom aisle. Separate camera input brought the bunks and doorway into view. The final capture showed the character near the door with a shader compilation overlay. The last image-backed presentation was **#11,044 at 1,053.25 s**. AMDGPU reported a graphics-ring timeout, successfully reset the ring, and Kyty logged Vulkan device loss. The host guard ended the run. Niri retained its original process, the read-only package view detached, Btrfs error counters stayed at zero, and the copied save files remained unchanged. No passage through the door or controllable open-world scene was captured.

The last completed draw and all three in-flight draws matched the earlier threshold-16 incident by guest vertex and pixel shader hash. I checked **169** archived Kyty log tails. Five older runs place the same three pixel shaders around the last completed or in-flight draw markers. The four source revisions that produced those five runs precede the Linux memfd DMA-BUF importer. This establishes that the shared draw sequence also appears in failures without that importer. The markers do not establish which GPU operation caused the timeout. [Linux memfd import change](https://git.disroot.org/flo/kyty/pulls/406)

I compared the shader stores from the threshold-16 and threshold-64 runs. Each store had one variant apiece for the shared vertex shader and four pixel shaders. The five module IDs, their SPIR-V payloads, and the four matching graphics pipeline keys were identical across the two stores. All five cached modules passed offline Vulkan 1.3 SPIR-V validation with uniform buffer standard layout enabled. Live resource bindings and the failing GPU access remain unverified. [Kyty shader-store format](https://git.disroot.org/flo/kyty/src/commit/4ec06e53f4dd3cca7f9f632a5c84acf5ac3768da/src/graphics/host_gpu/renderer/pipeline/shaderStoreFormat.h)

### Attachment and shader access check

All four cached pipeline keys use a single sample, triangle lists, no vertex bindings, `B10G11R11_UFLOAT_PACK32` and `R32_UINT` color attachments, and a `D16_UNORM` depth attachment. The vertex shader has no device-address loads. Each pixel shader contains **42–62** device-address loads, **133** sampled-image instructions, and **13–15** structured loops, including the shader from the last completed draw. These are static instruction counts. The captures did not record which addresses, image slots or loop paths were used in the failing submission. [Kyty graphics pipeline key](https://git.disroot.org/flo/kyty/src/commit/4ec06e53f4dd3cca7f9f632a5c84acf5ac3768da/src/graphics/host_gpu/renderer/pipeline/pipelineCache.h#L118)

The source review found that Kyty inherited color-attachment usage when creating compatible sampled views. A standalone Lavapipe fixture produced `VUID-VkImageViewCreateInfo-usage-08931` for a packed-float view of a mutable RGBA8 image. Linking the production format filter into the same fixture gave zero validation errors. The native packed-float alias and sRGB tests also passed on the RX 6800 with Toolbox RADV 26.2.7 and Khronos validation 1.4.350. RADV advertises color-attachment support for that alias. These fixtures establish the view-creation fix. The Prologue timeout and its live resource bindings remain under investigation. [Kyty pull request](https://git.disroot.org/flo/kyty/pulls/472) · [Related AnyKyty change](https://github.com/simnJS/AnyPS5/pull/772)
