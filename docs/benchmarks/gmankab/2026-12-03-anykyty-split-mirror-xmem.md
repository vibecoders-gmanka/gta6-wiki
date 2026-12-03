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
