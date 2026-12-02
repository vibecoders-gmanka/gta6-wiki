# Kyty standalone package overlay fixtures

**Tester** [@gmankab](https://github.com/gmankab). Fedora Linux 45 Toolbox, Clang 23.1.6, Intel Xeon E5-2670 v3. I built three standalone C++20 fixtures from the package-streaming revision and ran them against their generated files in a private temporary directory. The tests linked the production archive reader and overlay modules with the repository's file-backend test doubles. [Package-streaming revision](https://github.com/kleinergoo7/KytyPS5-standalone/commit/2e55f14bcd8b4b542f84c4862799de25a5315c00)

| Fixture | Verified behaviour | Result |
| --- | --- | --- |
| [PkgOverlaySyntheticTests](https://github.com/kleinergoo7/KytyPS5-standalone/blob/2e55f14bcd8b4b542f84c4862799de25a5315c00/tests/PkgOverlaySyntheticTests.cpp) | Update entries win on conflict, base-only and update-only files stay visible, merged listings deduplicate, and cache keys distinguish the sources. | Passed |
| [PkgSyntheticBootTests](https://github.com/kleinergoo7/KytyPS5-standalone/blob/2e55f14bcd8b4b542f84c4862799de25a5315c00/tests/PkgSyntheticBootTests.cpp) | The virtual mount resolves the update's synthetic boot-file bytes and reports a read error on the deliberately unsupported test entry. | Passed |
| [KrakenUnitTests](https://github.com/kleinergoo7/KytyPS5-standalone/blob/2e55f14bcd8b4b542f84c4862799de25a5315c00/tests/KrakenUnitTests.cpp) | Bit reading, Huffman decoding, and stored entropy arrays. | Passed |

The results cover CPU-side overlay reads, boot-file selection, and decoder primitives from synthetic input. Title loading time, decompression throughput, and gameplay performance remain unmeasured for this fork.
