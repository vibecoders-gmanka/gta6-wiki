# November 29, 2026 · Synthetic BVH intersection check on RX 6600

**Run by** [@ergolyam](https://github.com/ergolyam)

On the same `d6df981` revision and Wine/RADV stack, built
`cargo test --target x86_64-pc-windows-msvc -p victory-shader --features host --no-run -j 4`
and ran the resulting shader test executable with
`emit::bvh_tests:: --nocapture --test-threads=1` under Wine, with the
RX 6600 selected and a 90-second cap. All 14 selected cases passed in
2.99 seconds of harness time. The three GPU tests compared translated
intersection output with the CPU reference, including 64-bit node
addresses and reads through the title-memory page table. Standalone
DXIL validation was skipped because `dxil.dll` was unavailable. DXGI
returned the same hardware adapter for the WARP request, so this was
one tested GPU backend.
[Runtime setup](2026-11-29-victory-series-s-intro-profiling.md)

REA's import-table inspection of the title's 68 DLL descriptors found
seven imports from the shipped BVH builder, including the batch
build, prebuild information, copy and rehydrate interfaces. GDKX
10.0.26100.9661's BVH builder and extended batch descriptor references
describe a batched path with Xbox-specific build options. The fixture
covers node intersection. Runtime builder dispatch, writes into title
memory, rehydration and final RT output still require title validation.
