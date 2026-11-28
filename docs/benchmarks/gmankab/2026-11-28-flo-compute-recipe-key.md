# November 28, 2026 · Flo compute shader recipe compatibility

**Run by** [@gmankab](https://github.com/gmankab)

The stock Flo revision added an LDS storage field to its compute shader cache key. Its offline replay still used the shorter key from older recipes. REA compared the warm seed, the completed title log, and the recipes created by that run. All **925 logged misses involving a key size difference** matched an archived compute program whose 14 words agreed with the first 14 words of the current 15-word key. See the [stock title report](2026-11-28-flo-stock-ray-tracing-radv.md). [LDS key change](https://git.disroot.org/flo/kyty/pulls/85)

Local commit `51dcf252` uses the current key builder when an older recipe's prefix matches exactly. The added word comes from the recipe's recorded choice of workgroup or storage-buffer memory. The cache can recompile that recipe even when a module exists under its older key, and it preserves the old ID for pipeline references. The shader-store tests passed on Fedora Linux 45. They cover the legacy match, the unchanged current key, and a legacy key with an unrelated prefix.

REA inspected three offscreen passes on the RX 6800 with standard RADV. The fixture selected eight recipes whose programs had missed in the stock title run. Each pass used a private cache and the same explicit shader-store stamp. The second and third passes inherited the previous pass's cache.

| Pass | 14-word recipes | 15-word recipes | Modules translated | New IDs |
|---|---:|---:|---:|---:|
| Stock Flo `d4215b16` | 8 | 0 | 8 | 0 |
| Patched build opening the stock cache | 8 | 8 | 8 | 8 |
| Patched build reopening its own cache | 8 | 8 | 0 | 0 |

All passes exited with status 0 and zero reported pipeline failures. This verifies replay and reuse for the sample, including when the stock build had already cached a module under the older key. Live startup time and gameplay performance with the cache fix remain unmeasured.
