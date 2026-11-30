# December 1, 2026 · AnyKyty RADV shared memory

**Run by** [@gmankab](https://github.com/gmankab)

I applied the supplied experimental port to AnyKyty and rebased it from `e8b432e3b1` onto upstream `818895cd7e4`. AnyKyty combines the Kyty renderer with AnyPS5's memory manager. The port maps cached system RAM allocated through RADV into the guest and can bind eligible renderer buffers to the same allocation. The option is `KYTY_RADV_XMEM=1`. Allocations made before the Vulkan device is ready keep their existing backing. This version covers buffers and does not migrate pages to VRAM. [AnyKyty base](https://github.com/simnJS/AnyPS5/commit/818895cd7e4694a7afd4938e6d4e2e660549516c) · [VIctory-xmem reference](https://github.com/lobomfz/VIctory-xmem/blob/4cce312fc09d82804c19b0a490f1a4d08459dc69/patches/mesa.patch)

I built Mesa 26.3.1 with the pinned memory-only patch in Fedora Linux 45 Toolbox and selected its private ICD for the RX 6800 test. The stock system driver stayed in place. I reran the adapter and kernel mapping regressions against the rebased AnyKyty source, and both passed. The hardware smoke test also passed. It used a buffer bound at a nonzero offset. GPU writes were visible through both CPU mappings, CPU writes were visible through a GPU readback, and the surrounding sentinels stayed intact.

The stock RADV probe skipped with status 77. Patched RADV also skipped with Khronos validation enabled. The layer reported `VUID-VkMemoryMapInfo-pNext-pNext` for the private alias structure. The passing hardware result used the patched driver without that layer.

These are focused memory-sharing tests. They establish the private driver contract on the RX 6800. The number of title buffers using the direct path, rendering correctness in a title, and open-world FPS are still unmeasured.

## Standalone Kyty

Flo Kyty already supports Vulkan-backed guest RAM on stock Linux RADV with `KYTY_VK_GUEST_BACKING=1`. It allocates the backing before the renderer starts and exports DMA-BUF file descriptors for the renderer to import. The earlier RX 6800 run used this path for four 1 GiB chunks and recorded successful renderer buffer promotions. The new AnyKyty test covers same-device allocations through the private RADV alias interface. A comparable gameplay measurement across the two implementations is still pending. [Standalone Kyty benchmark](2026-11-28-vulkan-guest-memory-on-the-rx-6800.md)
