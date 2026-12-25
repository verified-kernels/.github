# Verified Kernels

Hot-path optimization sprints for production codebases and kernels.

## Recent Optimizations

| Project | Speedup | What Was Slow & What Changed | Links |
|---|---:|---|---|
| **llama.cpp** | **10.9x** structured output | JSON/tool-call generation re-decoded the entire 152K-token vocab on every token. Cached the table once and pre-filtered ASCII tokens (12.16 ms to 1.15 ms/tok, 0 mismatches across 75.17M checks). | [PR #35844](https://github.com/ggml-org/llama.cpp/pull/35844) |
| **Apache Arrow** | **54.5x** count / **23.8x** lookup | Filter bitmap lookups scanned one set bit at a time. Skip 64 bits at once and pick the target bit without branches. Proved identical for all inputs in Lean 4 (27/27 CI). | [PR #12901](https://github.com/apache/arrow-rs/pull/12901) · [Proof](https://github.com/verified-kernels/arrow-select64-swar) |
| **Turso / SQLite** | **4.7x** read / **4.1x** write | Integer decoding branched on every byte. Inspect 8 bytes together in one register without branches. Proved identical for all inputs in Lean 4 (257/257 CI). | [PR #14272](https://github.com/tursodatabase/turso/pull/14272) · [Proof](https://github.com/verified-kernels/sqlite-varint-swar) |
| **uuid-rs / uuid** | **2.2x–3.0x** parsing | UUID parsing wrote bytes to a temp buffer and read them straight back, stalling the CPU. Read directly from input in 7 fewer lines of code (Miri green). | [PR #940](https://github.com/uuid-rs/uuid/pull/940) |
| **RoaringBitmap & FixedBitSet** | **102x–384x** lookups | Nth-element lookups walked set bits one by one. Jump 64-bit words and select branchlessly (property tests & Miri green). | [roaring-rs #418](https://github.com/RoaringBitmap/roaring-rs/pull/418) · [fixedbitset #155](https://github.com/petgraph/fixedbitset/pull/155) |
| **Tantivy** | **3.3x** intersect / **2.2x** iter | Search filter intersections ran generic per-bit loops. Added a dedicated word-level iterator and vectorizable intersection loop. | [PR #3376](https://github.com/quickwit-oss/tantivy/pull/3376) |
| **Paradigm nybbles** | **7.1x** parse / **6.2x** unpack | Ethereum state-trie hex parsing processed one byte at a time. Process 8 bytes in parallel per register. Proved identical for all inputs in Lean 4 (Miri green). | [PR #101](https://github.com/alloy-rs/nybbles/pull/101) · [Proof](https://github.com/verified-kernels/eth-nibbles-swar) |

---

Part of **[Sage Umbrella LLC](https://sageumbrellallc.com/verified-kernels/)**. Reach out at [sageumbrellallc.com/contact](https://sageumbrellallc.com/contact).
