# Verified Kernels

Hot-path optimization sprints for production codebases and kernels.

## Recent Optimizations

| Project | Speedup | Change | Links |
|---|---:|---|---|
| **llama.cpp** | **10.9x** structured output | Cached the 152K-token vocab table once instead of re-decoding every token (12.16 ms to 1.15 ms, 0/75M mismatches). | [PR #35844](https://github.com/ggml-org/llama.cpp/pull/35844) |
| **Apache Arrow** | **54.5x** count / **23.8x** lookup | Replaced bit-by-bit bitmap scans with 64-bit word jumps and branchless bit selection. Proved equivalent in Lean 4. | [PR #12901](https://github.com/apache/arrow-rs/pull/12901) · [Proof](https://github.com/verified-kernels/arrow-select64-swar) |
| **Turso / SQLite** | **4.7x** read / **4.1x** write | Decoded 8 varint bytes per CPU register instead of branching byte-by-byte. Proved equivalent in Lean 4. | [PR #14272](https://github.com/tursodatabase/turso/pull/14272) · [Proof](https://github.com/verified-kernels/sqlite-varint-swar) |
| **uuid-rs / uuid** | **2.2x–3.0x** parsing | Read UUID characters directly from input instead of copying through a temp buffer (-7 lines). | [PR #940](https://github.com/uuid-rs/uuid/pull/940) |
| **RoaringBitmap & FixedBitSet** | **102x–384x** lookups | Replaced one-bit-at-a-time Nth lookups with 64-bit word jumps and branchless bit selection. | [roaring-rs #418](https://github.com/RoaringBitmap/roaring-rs/pull/418) · [fixedbitset #155](https://github.com/petgraph/fixedbitset/pull/155) |
| **Tantivy** | **3.3x** intersect / **2.2x** iter | Replaced generic per-bit filter loops with tight word-level iteration and vectorizable intersections. | [PR #3376](https://github.com/quickwit-oss/tantivy/pull/3376) |
| **Paradigm nybbles** | **7.1x** parse / **6.2x** unpack | Validated and packed 8 Ethereum hex bytes at once instead of one byte at a time. Proved equivalent in Lean 4. | [PR #101](https://github.com/alloy-rs/nybbles/pull/101) · [Proof](https://github.com/verified-kernels/eth-nibbles-swar) |

---

Part of **[Sage Umbrella LLC](https://sageumbrellallc.com/verified-kernels/)**. Reach out at [sageumbrellallc.com/contact](https://sageumbrellallc.com/contact).
