# November 29, 2026 · SCC on the exit from a waterfall loop

**Run by** [@ergolyam](https://github.com/ergolyam)

The two compute programs refused in the preceding launches have
container hashes `90a0692af4320129` and `82a2ad6d07417d36`. Their
local metadata identifies pedestrian skinning for the BVH path.
Both programs consume a waterfall step's SCC after an EXEC branch
and a subsequent EXEC restore. The predecessor tests the same SSA
EXEC value written by the instruction that set SCC. The restore
changes EXEC and leaves SCC intact. In the original translation,
the mask select depended on an unresolved scalar condition.
[AMD RDNA 2 instruction set architecture](https://www.amd.com/content/dam/amd/en/documents/radeon-tech-docs/instruction-set-architectures/rdna2-shader-instruction-set-architecture.pdf) · [Earlier cinematic run](2026-11-29-victory-opening-cinematic-internal-resolution.md)

VIctory `d37e2cc28ef29035c8b620a548d1371147974a44` preserves the
branch's proven SCC value at a single-predecessor successor. The
synthetic regression checks both outcomes with an EXEC restore.
The Linux shader suite ran 173 active tests successfully, with two
ignored. The Windows diagnostics build and the asset policy also passed.

```sh
wine ./victory-typed-handle.exe translate --validate --pipelines --list --jobs 2 \
  '<local-work>\90a0692af4320129.dxbc' '<local-work>\82a2ad6d07417d36.dxbc'
```

The two original containers were selected locally by hash and kept
outside Git. This headless test used Wine Staging 11.21, the experimental
VKD3D-Proton `71cae091b06571e`, RADV 26.2.7, RX 6600,
`VKD3D_TEST_LARGE_RESOURCE_HEAP=1`, `VKD3D_SHADER_CACHE_PATH=0` and
Microsoft's DXIL validator from DXC `v1.9.2609`. Both compute shaders
translated, validated and created host pipelines. This exercised
pipeline compilation. In-title execution, visual parity and retail RT
remain unverified. The test presented no frames.
[DXC v1.9.2609](https://github.com/microsoft/DirectXShaderCompiler/releases/tag/v1.9.2609)
