# December 3, 2026 · AnyKyty split mirror and DMA-BUF

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45 with a Radeon RX 6800, Xeon E5-2670 v3 and host RADV 26.2.6. I ran the Linux native PS5 title twice for 480 seconds each with the same warm shader cache seed, sparse mirror layout and runtime libraries. The only launch setting changed was `KYTY_HOST_IMPORT_DMA_BUF`. The local build `b40b5734a3bd` starts from AnyKyty `05bf39b7`, includes the split-mirror review changes and local activation follow-ups, and applies the relative-VGPR shader change. Standard Khronos validation was active. Synchronization validation was disabled for these title runs. [AnyKyty base](https://github.com/simnJS/AnyPS5/commit/05bf39b7ac16cc02241359b829ca81f340912fca) · [Split mirror PR](https://github.com/simnJS/AnyPS5/pull/756) · [Relative-VGPR PR](https://github.com/simnJS/AnyPS5/pull/771)

| Measurement | DMA-BUF off | DMA-BUF on |
| --- | ---: | ---: |
| Completed flips, matched illustrated loading at 150–230 s | 102 | 101 |
| Flips per second, same 80 s | 1.275 | 1.2625 |
| P95 time between flips, same 80 s | 801.71 ms | 830.68 ms |
| Completed flips, entire run | 3,350 | 2,101 |
| Last completed flip, seconds from process start | 479.731 | 475.406 |
| Successful DMA-BUF allocations, last periodic report | 0 | 8,696 |
| Cumulative DMA-BUF bytes accepted, last periodic report | 0 MiB | 3,256.1 MiB |
| Peak process RSS sampled in the frame log | 7,922 MiB | 6,303 MiB |
| Peak VRAM sampled in the frame log | 4,005 MiB | 933 MiB |

The matched scene showed the green-and-gold illustration and eagle loading art in both runs. The profiled thread was idle 98.94% of the time with DMA-BUF off and 99.61% with it on. The profiler recorded zero pipeline compilations and zero flip-wait time in that interval. All sampled command-processor label waits were recorded as satisfied. The comparison covers illustrated loading. Controllable 3D and open-world gameplay remain unverified in this build.

Both runs advanced past Continue. The off run was still showing character art at the cutoff. The on run changed to black and recorded four additional background pipeline compilations totaling 1.91 seconds of driver time in the last sample. Its unfinished frame had 34 submissions. The two runs reached different late workloads, so whole-run flip counts and memory peaks do not establish an effect of DMA-BUF on the same scene. The on run confirmed import admission. The renderer's specific counter for shader buffer-device-address access through imported memory stayed zero in all 45 reports.

Both title logs had zero Vulkan VUIDs. Host GPU and storage guard logs were empty, and the read-only game mounts detached. The unmodified runtime on the same driver previously logged `VUID-VkBufferCreateInfo-size-06409` when it tried to create a single 864 GiB logical mirror buffer. The separate split-mirror fixture covered 217 buffers with Khronos synchronization validation enabled. [Split-mirror fixture and original driver limit](2026-12-03-anykyty-radv-validation.md#current-stock-linux-native-title-startup) · [AnyKyty test report](https://github.com/simnJS/AnyPS5/pull/756#issuecomment-7385455430)

REA identified a VideoOut timing routine in the Linux native executable. It waits for one event for up to 60 ms. A successful event is followed by a flip-status query and a timestamp calculation using the flip argument, process counter and CPU counter offset. This is static evidence. The matched title runs did not establish whether the routine executed during illustrated loading. [AnyKyty flip-status fields](https://github.com/simnJS/AnyPS5/blob/05bf39b7ac16cc02241359b829ca81f340912fca/core/libs/SceTypes.hpp#L2326-L2338)

## Manual Prologue reload

I kept the same AnyKyty runtime and DMA-BUF setting and repeated startup with an isolated copy of the Kyty Prologue slot. AnyKyty returned success on three reads from slot 0. Automatic Continue reached **Couldn't load**. Choosing **Load Game** showed **(Autosave) Prologue (1%)**. Selecting it exited with status **65** in the renderer. The thin path tried to find a view with `VK_FORMAT_UNDEFINED` for an `R8_UNORM` image. GPU and storage guard logs stayed clear and the read-only game view detached. [Earlier Kyty Prologue run](2026-12-03-kyty-native-memfd-xmem.md)

In the 150–230 s interval of the earlier matched pair, the title's AMDGPU graphics client accrued **0.430 s** of engine time in **79.007 s** with DMA-BUF off and **0.281 s** in **79.008 s** with DMA-BUF on. The separate Prologue run had one title thread at **98.0% of a CPU core** over an eight-second sample in the same illustrated loading phase. The earlier thread profile on this Xeon found cache-writeback emulation among the sampled costs. [Previous AnyKyty CPU profile](2026-12-03-anykyty-radv-validation.md#cache-write-back-during-linux-native-loading)

I rebuilt the relinker on `05bf39b7` with the existing cache-flush conversion. Both bundled modules were byte-identical and the main executable differed by **44 bytes** at ten `CLWB` sites and one `CLFLUSH` site. On the same warm checkpoint, the **Couldn't load** dialogue was visible by **104 s** with the rebuild and **471 s** in the original run. These times come from periodic screenshots with a roughly 13-second capture interval. The faster run repeated the same renderer error when I selected the Prologue autosave. These are startup and save-load results. Open-world performance remains unmeasured. [Cache-flush conversion PR](https://github.com/boykopovar/AnyPS5/pull/26606)

### Retaining texture descriptors during partial rebinding

I replaced only `libSceAgcDriver.prx` in the 413-library runtime used for the faster checkpoint run. The patch copies the descriptors for still-held views before discarding the draw template during a partial rebind. The same autosave selection reached **Load Saved Game?** and accepted confirmation. The run continued for about **4 minutes 26 seconds** after confirmation with black frames and brief shader-compilation overlays. It then exited **139** in the same guest null-write callback that REA identified in an earlier run. The patched run recorded zero Vulkan VUIDs, no GPU or storage guard events, unchanged Btrfs error counters, and a detached read-only game view. This verifies progress past the original missing-format error. Player control remains unverified. [Prior guest callback analysis](2026-12-01-anykyty-radv-xmem.md)

I submitted the renderer change to AnyKyty. The exact upstream base `f3297fad0` and the submitted head `52ba8ee3` each passed the thin execution, promoted R8 view and table texture format fixtures. Both Vulkan fixtures loaded Khronos validation 1.4.350 with synchronization validation enabled on Toolbox RADV 26.2.7. Each revision logged one existing `VUID-VkBufferCreateInfo-size-06409` for the table fixture's 864 GiB sparse buffer and zero synchronization hazards. The title test used the earlier local split-mirror integration. [AnyKyty PR #778](https://github.com/simnJS/AnyPS5/pull/778)

The patched title log contained 221 `reserved dst_sel` messages for the same shader and no corresponding skipped draw or dispatch messages. The maintainer describes this rejection as part of selecting the GPU descriptor decoder for shifted table candidates. The log provides no evidence that those messages caused the later guest callback. [AnyKyty maintainer's explanation](https://github.com/simnJS/AnyPS5/issues/317#issuecomment-7186496450)

The kernel also recorded a read fault in a second title thread 48 microseconds before it logged the watchdog's null write. I decompiled the polling routine in the exact Linux native executable with REA. It reads a 64-bit progress value from a table slot and calls `scePthreadYield` while it waits. The journal gives the faulting address. The table entry's mapping history and its relationship to the watchdog remain unknown.
