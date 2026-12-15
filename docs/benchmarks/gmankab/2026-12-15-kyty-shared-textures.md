# December 15, 2026 · Kyty shared texture memory and failed buffer reads

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45 Silverblue, Linux 7.3.8, Xeon E5-2670 v3, 48 GiB DDR4 and RX 6800 16 GiB. I used Linux native RADV and Lavapipe from Toolbox Mesa 26.2.8 with Vulkan synchronization validation enabled.

## Can the texture shader read a shared Linux memory bank?

[Earlier tests](2026-12-12-kyty-memfd-read.md) used a compute checksum. In [Kyty #828](https://git.disroot.org/flo/kyty/pulls/828) I pointed the v2 bank table at a coherent DMA-BUF exported from a Linux memfd. I ran the ordinary upload control and the new import case on [the same revision](https://git.disroot.org/gmanka/kyty/commit/9439d7f72acea43770cd49f705ef493de4163707). The test waits for the GPU to finish before each CPU rewrite.

| Bank path | Extra bytes in Kyty’s Vulkan suballocator | Direct texture | Second texture after promotion | Samples after CPU rewrite |
| --- | ---: | ---: | ---: | ---: |
| Lavapipe upload | 1,114,112 | 6/6 | 4/4 | 10/10 |
| RX 6800 upload | 1,114,112 | 6/6 | 4/4 | 10/10 |
| RX 6800 imported memfd | 0 | 6/6 | 4/4 | 10/10 |

I subtracted the live byte count immediately before bank creation from the count immediately afterwards. The imported mapping still occupies 1,114,112 bytes of shared system memory. The ordinary and imported paths also allocate texture images. Both produced zero for all four samples of the old placeholder. The first texture kept its descriptor element after the rewrite.

This establishes direct reads from one shared bank in the synthetic fixture. It does not establish how much of the [3.53 GiB of guest backing](2026-12-15-kyty-heap.md) can be shared during gameplay. The fixture does not exercise concurrent CPU writes, sparse holes or ownership changes while commands are in flight.

## What happens when a copy back to guest memory fails?

I withheld a bank mapping during a read and restored it for the retry. In the initial [upstream build](https://git.disroot.org/flo/kyty/commit/27d5fcde8823a316f67cd1c93034f3643454f222) the target was already marked clean. On Lavapipe 8 of 20 color and depth checks failed. Two of 11 sampling checks failed. Comparing the bank to the CPU reference mattered because the shader still matched all five samples from the stale bank.

[The fix in #829](https://git.disroot.org/flo/kyty/pulls/829) marks a copy complete only after recording it. Deferred heap reads retry by guest range so they can resolve the current image. I added a separate check that a direct read following a successful retry causes no duplicate copy.

[The patched revision](https://git.disroot.org/gmanka/kyty/commit/840fdcdca6de5fec86bb3633805d9fdddeae0799) passed 20/20 color and depth checks and 12/12 sampling checks on each backend. The CPU test also confirmed that a failure on the second of three copies leaves only the last two pending. I found no validation errors or synchronization hazards. The pull requests include the commands and environment settings.

These are correctness tests. Open-world FPS with and without shared memory remains unmeasured.
