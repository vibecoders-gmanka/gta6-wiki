# Benchmarks

Each tester has a benchmark page or report index and an evidence directory. The benchmarks document the hardware, runtime, and stage measured.

| Ran by | Test machine | Results | Evidence |
|---|---|---|---|
| [@ergolyam](https://github.com/ergolyam) | Fedora Linux 45 (rootless Podman), Radeon RX 6600 8 GiB, Xeon E5-2643 v3, 32 GiB DDR4 | [Benchmarks](benchmarks/ergolyam/README.md) | [Data](../data/benchmarks/ergolyam/) |
| [@gmankab](https://github.com/gmankab) | Fedora Linux 45, Radeon RX 6800 16 GiB, Xeon E5-2670 v3, 48 GiB DDR4 | [Benchmarks](benchmarks/gmankab/README.md) | [Data](../data/benchmarks/gmankab/) |
| [@sillynocodecat](https://github.com/sillynocodecat) | Windows, Radeon RX 7800 XT, Ryzen 5 5600, 32 GiB DDR4 | [Benchmarks](benchmarks/sillynocodecat.md) | [Data](../data/benchmarks/sillynocodecat/) |

FPS belongs to the stage and renderer measured. Loading screens and repeated presents can report high FPS while story progress is stalled. The open-world target is sustained player control with correct rendering and frame times near 33.33 ms.

- [Published results from other projects](benchmarks/external.md)
- [How to contribute a benchmark](../CONTRIBUTING.md)
