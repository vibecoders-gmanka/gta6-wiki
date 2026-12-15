# December 15, 2026 · Which operation could have written the dispatch counts?

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Linux 7.3.8, Xeon E5-2670 v3, 48 GiB DDR4 and Radeon RX 6800 16 GiB with RADV 26.2.8.

In the [shader wait comparison](2026-12-15-kyty-hold.md), Kyty named one compute module in 157 of 161 logged zeroed dispatches in A and 194 of the first 200 in B. I chose that module before analyzing this repeat.

The [diagnostic change](https://git.disroot.org/flo/kyty/pulls/797) distinguishes why Kyty selected a writer. It keeps the lookup order unchanged and saves the reason before the list can change.

- **Overlap** means at least one explicitly tracked byte range intersects the indirect argument record.
- **Wildcard** means the operation can write anywhere and no explicit range intersects the record.
- **None** means the retained history did not identify a candidate.

## Repeat on Linux native

The repeat logged 16 zeroed dispatch examples. The module identified in the earlier comparison appeared in 15 of them. All 15 had explicit range overlaps. The X field exceeded 2²² in 15 of those records.

[Counts by writer and match type](../../../data/benchmarks/gmankab/2026-12-15-kyty-writer-match.csv). Each row counts distinct writer operations and record addresses within that category. The log stops at 200 examples. Even an explicit overlap does not show which bytes the shader actually stored. A range can be conservative or cover only a portion of the argument record.

The run used the [v1 renderer from #796](https://git.disroot.org/flo/kyty/pulls/796) with only the diagnostic patch, applied locally as `b9e447ae5497`. I kept the same save, cache seed, 1280 × 720 headless Wayland window and eight-second wait setting as A. The GPU limits were unchanged. The CPU-only shader comparison that overlapped A had finished. This repeat tests the diagnostic, so I excluded it from the comparison of wait settings.

## Build checks

I discarded my first diagnostic run. I had supplied `KYTY_SHADER_LIB_DIR` without `KYTY_SHADER_INCLUDE_DIR`, so the bindings omitted the graphics input and store writer entry points. The renderer still started, and it successfully retranslated four cached modules. It then reported no store writer and unsupported inputs for live translation. This is why a clean startup sample alone is insufficient.

I rebuilt with the matching `kyty/src/graphics/shader_capi/kyty_shader.h` header. The shader build script enabled the ABI 1.5 through 1.9 entry points just as in the two timed runs. All six startup samples matched and the two earlier error messages were absent in the repeat. The read-only package view detached and no GPU or storage incident was recorded.

I checked that the patch tested on the v1 build and the one on [upstream cc30493d5](https://git.disroot.org/flo/kyty/commit/cc30493d5bd46942f0da94cc418c7bcfe1abe700) had the same stable Git patch ID. On the latter, the workspace passed `cargo check` and the render backend passed 481 tests with four ignored. The synthetic test also covered missing marks, a newer wildcard taking precedence over an older overlapping range and a mark removed before reporting.
