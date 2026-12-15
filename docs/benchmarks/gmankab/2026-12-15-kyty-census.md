# December 15, 2026 · Kyty memory map CPU costs

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and 48 GiB DDR4. CPU only, Rust 1.100.1, Linux native Toolbox.

The [interrupted run](2026-12-15-kyty-writer-inputs.md) logged 24 direct-memory censuses, the largest with 59,777 ranges. The [host](https://git.disroot.org/flo/kyty/src/commit/cc30493d5bd46942f0da94cc418c7bcfe1abe700/kyty/src/graphics/psvi.cpp#L941) sends the list at suspend points 1, 30 and every 600. The renderer checks it at every suspend point. Even an unchanged list cost a 1,912,864-byte copy at that largest size.

[Kyty #804](https://git.disroot.org/flo/kyty/pulls/804) checks the generation while holding the lock and only clones a new census. For a fresh census it sorts the three numeric fields of each mapping and hashes the flattened integers. The old code sorted the records and formatted them all as debug text before hashing.

## Median time per call

| Mappings | Unchanged before | Unchanged after | Fresh key before | Fresh key after |
|---:|---:|---:|---:|---:|
| 8 | 38 ns | 22 ns | 1.64 µs | 92 ns |
| 54,275 | 123 µs | 30 ns | 9.01 ms | 0.271 ms |
| 59,777 | 137 µs | 22 ns | 9.83 ms | 0.281 ms |

These are isolated CPU costs. Only the unchanged check runs between census updates. The fresh key measurement excludes rebuilding the alias map. Neither includes GPU work or measures gameplay FPS.

## Method and controls

I extracted the census check and key construction from the base and patched Rust sources. I compiled with `rustc --edition=2024 -O` and pinned the process to logical CPU 4. Each synthetic mapping started at 4 GiB plus its index times 64 KiB, with length 64 KiB and physical offset equal to the index modulo 10,932 times 64 KiB. The mapping counts came from logs. The addresses and contents were synthetic.

Each size had a warm-up pair followed by 12 pairs in alternating order. Divide the [raw batch times](../../../data/benchmarks/gmankab/2026-12-15-kyty-census.csv) by calls per side before taking medians. The table uses `unchanged` and `key_flat`. An intermediate `key_derived` test hashed the mapping structs field by field and took 1.38 ms at 59,777 entries.

I compared both checks at generation zero with a stubbed Linux fallback, repeated and advancing generations, and an empty census. Both key algorithms ignored reversed input order and detected duplicate entries and changes to each field at the start, middle and end. The final psvi-ffi library suite passed 401 tests with five ignored.

A separate [texture cache regression](https://git.disroot.org/flo/kyty/pulls/803) showed why the host census serial and a newly built alias map's generation are different. Two independently built maps both had generation 1 even though a texture's canonical address moved. Comparing their alias tables retired the affected image and preserved it when only an unrelated mapping changed. The archived log lacks the individual mappings needed to determine whether this happened during the reset.
