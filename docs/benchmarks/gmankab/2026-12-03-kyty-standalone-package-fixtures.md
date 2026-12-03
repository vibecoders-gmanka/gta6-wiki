# Kyty standalone package overlay fixtures

**Tester** [@gmankab](https://github.com/gmankab). Fedora Linux 45 Toolbox, Clang 23.1.6, Intel Xeon E5-2670 v3. I built three standalone C++20 fixtures from the package-streaming revision and ran them against their generated files in a private temporary directory. The tests linked the production archive reader and overlay modules with the repository's file-backend test doubles. [Package-streaming revision](https://github.com/kleinergoo7/KytyPS5-standalone/commit/2e55f14bcd8b4b542f84c4862799de25a5315c00)

| Fixture | Verified behaviour | Result |
| --- | --- | --- |
| [PkgOverlaySyntheticTests](https://github.com/kleinergoo7/KytyPS5-standalone/blob/2e55f14bcd8b4b542f84c4862799de25a5315c00/tests/PkgOverlaySyntheticTests.cpp) | Update entries win on conflict, base-only and update-only files stay visible, merged listings deduplicate, and cache keys distinguish the sources. | Passed |
| [PkgSyntheticBootTests](https://github.com/kleinergoo7/KytyPS5-standalone/blob/2e55f14bcd8b4b542f84c4862799de25a5315c00/tests/PkgSyntheticBootTests.cpp) | The virtual mount resolves the update's synthetic boot-file bytes and reports a read error on the deliberately unsupported test entry. | Passed |
| [KrakenUnitTests](https://github.com/kleinergoo7/KytyPS5-standalone/blob/2e55f14bcd8b4b542f84c4862799de25a5315c00/tests/KrakenUnitTests.cpp) | Bit reading, Huffman decoding, and stored entropy arrays. | Passed |

The results cover CPU-side overlay reads, boot-file selection, and decoder primitives from synthetic input. Title loading time, decompression throughput, and gameplay performance remain unmeasured for this fork.

## December 4 direct and existing read-only package views

**Run by** [@gmankab](https://github.com/gmankab) on the Xeon E5-2670 v3 in Fedora Linux 45 Toolbox. I linked a local read-only FUSE test with the production `PkgImageReader` at `2e55f14b`. The direct reader opened the title's package and returned the complete **195,555,354-byte** executable stream. A byte-for-byte check against the existing package bridge matched the entire stream and **6,553,600** additional sampled bytes across five large data files. The package size and modification time were unchanged, and both views detached. The separate synthetic package generated for the earlier bridge failed the standalone reader's container validation because a content entry extended past the container. [Production package reader](https://github.com/kleinergoo7/KytyPS5-standalone/blob/2e55f14bcd8b4b542f84c4862799de25a5315c00/src/common/pkg/pkgImageReader.cpp)

I repeated reads against freshly mounted read-only views with the host kernel build finished. Both readers handled the same **128** requests of **64 KiB** in each row, with their order alternating across four batches. All buffers matched.

| Reader threads | Direct reader time | Existing bridge time |
| --- | ---: | ---: |
| 1 | 1,798.4 ms | 887.0 ms |
| 4 | 862.9 ms | 701.7 ms |

Each value sums the elapsed time for its reader's four batches. The process uses the same backing filesystem cache for both views. These are sampled file-read timings. The direct reader's title loading and gameplay FPS remain unmeasured.
