# November 28, 2026 · Frozzy AnyVI command-chunk snapshots

**Run by** [@gmankab](https://github.com/gmankab)

I built Frozzy `40db628a` with the same seven Intel loader and Vulkan guest-memory compatibility commits used in the older AnyVI comparison. The local tip was `ec08e476`. I built it with Clang, Ninja and Kache in Fedora Linux 45 Toolbox. REA captured passing tests for async planning, batched and direct readback waits, buffer probing, and fault statistics. A separate host test using the branch's headers checked the exact title and version gate, the disable switch, and the pool bounds. [Frozzy revision](https://git.disroot.org/Frozzy/kyty/commit/40db628a840ffc38f4f1b895252d68755b3c0d83) · [Earlier AnyVI run](2026-11-28-frozzy-anyvi-outdoor-cinematic.md)

I ran the PS5 build with stock RADV on the RX 6800, 1080p output, the default software ray-query path, and the read-only package mount. I enabled the snapshot counters, AMD GPU breadcrumbs and address diagnostics. The runtime detected **216 command chunks of 128 KiB** and initialized GPU breadcrumbs. In the early startup samples it copied every reported eligible input from that pool. The per-chunk tracker reported **zero waits**. The run was still in startup during those samples.

The archive contained **3,203 shader variants to retranslate**. REA captured **93 compute pipeline creations** over 24 seconds with **229.83 seconds** of summed caller self time. Those calls overlapped across workers. The longest lasted **16.13 seconds**. The initial compile burst logged **6,093 completions after 432.4 seconds**.

| Title seconds | Screen content | Completed flips | FPS | 95th-percentile gap | Graphics engine | Process CPU |
|---|---|---:|---:|---:|---:|---:|
| 15–65 | Startup and shader compilation | 1,287 | 25.74 | 36.82 ms | 1.18% | 20.76 cores |
| 440–500 | Black startup screen with overlay | 1,800 | 30.00 | 33.47 ms | 1.30% | 1.21 cores |
| 550–610 | Same screen, Vulkan recorder switched off | 1,800 | 30.00 | 33.47 ms | 1.41% | 1.20 cores |

The recorder switch changed the submission path and the display remained black. A single Cross press then advanced into the rendered startup logos. The controller check confirms that the title responded at startup. Open-world performance is still unmeasured in this run.
