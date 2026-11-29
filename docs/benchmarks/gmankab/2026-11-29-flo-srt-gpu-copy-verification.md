# November 29, 2026 · Flo Kyty shader resource-table GPU copy verification

**Run by** [@gmankab](https://github.com/gmankab)

**Setup** Flo-based Kyty `9f8d5758`, Fedora Linux 45, Xeon E5-2670 v3, Radeon RX 6800, and RADV 26.2.7. I reused the warmed Mesa cache and copied autosave from the earlier comparison. The controller pressed Continue once. REA verified that all eight host-visible memory types advertised by this driver were host-coherent. [Earlier Prologue comparison](2026-11-29-flo-prologue-early-submission.md)

**Check** With `KYTY_SRT_GPU_FORWARD=verify`, Kyty rendered using the regular CPU readback values. It also recorded GPU copies of eligible resource-table words and compared the completed copies with those CPU values. Early submission and branch union were disabled. The AnyKyty Linux build ran concurrently on the CPU. This pass measured copy correctness. [Forwarding implementation](https://git.disroot.org/flo/kyty/commit/9360f7824773fdaf5e14d9107315606f2b90a6f8)

| Report coverage | Resource-table walks | GPU words checked | Mismatches |
|---|---:|---:|---:|
| Entire run, 78 complete reports | 1,666,488 | 10,082 | 0 |
| Matched room, four reports ending at title seconds 733.22–763.23 | 186,526 | 561 | 0 |

REA matched the fixed camera in the Prologue from title second **730.66**. Seven screenshots through second **796.60** were within a mean absolute RGB difference of 10 from the previous room view after cropping and resizing. I stopped the run after the sample. The read-only package view detached, and the kernel journal recorded zero AMDGPU timeout, reset, or fault messages. The result covers the checked copies and the observed scene.
