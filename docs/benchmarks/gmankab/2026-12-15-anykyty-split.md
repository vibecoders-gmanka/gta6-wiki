# December 15, 2026 · AnyKyty mirror offsets and split-buffer replays

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Linux 7.3.8, Xeon E5-2670 v3, 48 GiB DDR4, Radeon RX 6800 16 GiB and Toolbox RADV 26.2.8.

## Which fix does what

[Upstream AnyKyty](https://github.com/simnJS/AnyPS5/commit/92866dfb4fb7996ad1aa5e42505347da4f01523e) includes the [per-buffer bounds check](https://github.com/simnJS/AnyPS5/pull/1059). At the first byte of the second backing buffer the offset should start at zero. It still included the size of the first backing. Going from offset zero back to a guest address selected the wrong page.

I added a check to `kyty_shim_buffer_cache_pages` that failed on the base with “a buffer offset includes the preceding storage”. [PR #1265](https://github.com/simnJS/AnyPS5/pull/1265) corrects both conversions. The page, heap-budget, split-buffer and split-base-address fixtures passed on the base and again after the fix. The two revisions each logged three existing Vulkan buffer-size errors. **PR #1265 alone leaves the oversized default allocation in place.**

The [integrated test branch](https://github.com/gmankab/simnjs-anyps5/commit/4badc470875a6f22e2450471c253a6e7d6e7e8df) adds the remaining layout, shader, replay and fixture changes to #1265. I compared the same Linux native Release binaries with the switch unset and with `KYTY_LOCAL_SPLIT_MIRROR=1`. I used the system driver’s reported buffer limit to divide the 864 GiB virtual range into 217 buffers. The range consumes physical VRAM only as pages are bound.

## Replay results

| Split mirror | DMA-BUF requested | Passed | Vulkan size errors |
|---|---|---:|---:|
| Unset | No | 0/4 | 14 |
| On | No | 4/4 | 0 |
| On | Yes | 4/4 | 0 |

The depth-target test produced 11 errors with splitting disabled. The formatted-buffer, bounds and packed-format tests produced one each. [Linux native report on #736](https://github.com/simnJS/AnyPS5/issues/736#issuecomment-7719143091)

I checked the hashes of the four test executables, replay tool and graphics library before and after the comparison. Each configuration started 14 Vulkan processes. The numbers count the first line of each `VUID-VkBufferCreateInfo-size-06409` message once, excluding the repeated specification link. [Per-test results and layer counts](../../../data/benchmarks/gmankab/2026-12-15-anykyty-split.csv).

The [separate Arc A770 report](https://github.com/simnJS/AnyPS5/issues/736#issuecomment-7685735736) by @Alexofbulgaria used an earlier integration on Windows. Its numbers are excluded from this table.

## Memory checks and limitations

All 16 split memory fixtures passed with DMA-BUF requested. The two repeated window tests took 29.81 and 29.84 seconds with 8 GiB across three buffers. Both timed out at 60 seconds on the original base with the default range. This change reduces fixture setup work, so those times cannot establish a renderer speedup. Separate sparse import, heap budget, gap tracking and buffer-cache tests used the full logical size.

I ran verbose serial CTest without a display, with `ANYPS5_REQUIRE_VULKAN=1`, `ANYPS5_NO_SHADER_CACHE=1`, `KYTY_DISABLE_DEVICE_MEMORY_REPORT=1`, `VK_LAYER_KHRONOS_validation` 1.4.350, synchronization validation, and loader layer diagnostics. The CPU admission test needs no Vulkan layer. I saw no synchronization hazards or kernel GPU faults.

These tests exercise emulator fixtures. Enabling `KYTY_HOST_IMPORT_DMA_BUF` requests imports when the memory is eligible. The switch alone cannot show which pages a shader read. The older [RADV XMem experiment](2026-12-01-anykyty-radv-xmem.md) used a different renderer and driver. This test cannot establish its speed or an open-world FPS result.

## Can a shader see another CPU write to an imported page?

I tested this in [AnyPS5 #1267](https://github.com/simnJS/AnyPS5/pull/1267) on the same Linux native machine. The dedicated sparse-import test disables host-pointer import. A compute shader read three populated pages in a 4 GiB sparse range by device address. After each read finished, I inverted the same eight bytes on the CPU and had the shader read them again before any refresh or remap.

Both the upstream layout and the split mirror returned the updated values. In a separate split-mirror control I kept the first result by omitting the second dispatch. The new check failed as intended. Restoring that dispatch passed. [All five runs with validation and import counters](../../../data/benchmarks/gmankab/2026-12-15-anykyty-rewrite.csv)

Each passing run recorded five populated imports totaling 80 KiB, including two holes filled later. All five were released. The two unsplit runs each reported the existing buffer-size error in #736. The three split runs had no validation errors. This confirms visibility after a completed read in the fixture. It does not establish which path gameplay shaders use or how concurrent access performs.

## Does the split mirror preserve shader cache selection?

I built birdmarty’s [AnyPS5 #1224](https://github.com/simnJS/AnyPS5/pull/1224) on AnyKyty and ran the synthetic replay only on the [split mirror](https://github.com/gmankab/simnjs-anyps5/commit/4badc470875a6f22e2450471c253a6e7d6e7e8df) with the same three commits applied through [6e01476778c](https://github.com/simnJS/AnyPS5/commit/6e01476778c). I set `KYTY_LOCAL_SPLIT_MIRROR=1` and `KYTY_HOST_IMPORT_DMA_BUF=0` to isolate shader selection from host imports.

The cached exact pipeline matched the seed output and served zero generic draws. Both cache misses used the generic fallback and matched the exact control. The repeated miss recorded zero shader translations and zero compiles. All five replay processes loaded Vulkan validation with synchronization checks enabled. I found no validation errors, synchronization hazards or kernel GPU resets.

The full CTest took 52.83 seconds. It checks output and pipeline selection. Gameplay FPS remains unmeasured.
