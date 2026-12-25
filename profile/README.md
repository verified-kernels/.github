# Verified Kernels

Hot-path optimization sprints for production codebases and kernels.

## Recent Optimizations

| Project | Speedup | Summary | Links |
|---|---:|---|---|
| **llama.cpp** | **10.9x** structured output | Eliminated per-token vocabulary decoding during JSON and tool-call generation, cutting overhead from 12.16 ms to 1.15 ms with identical output across 75 million checks. | [PR #35844](https://github.com/ggml-org/llama.cpp/pull/35844) |
| **Qdrant** | **21x–81x** query encoding | Replaced scalar bit-by-bit quantization loops with bit-exact SIMD and SWAR bit-plane encoding, cutting 3072-dim query encoding from 75 µs to under 1 µs. | [PR #12387](https://github.com/qdrant/qdrant/pull/12387) |
| **Hugging Face Tokenizers** | **3.6x–8.5x** streaming / **1,079x** worst-case | Made streaming detokenization incremental, removing duplicate per-token decodes and quadratic re-decoding on skipped or invalid byte runs. | [PR #2930](https://github.com/huggingface/tokenizers/pull/2930) |
| **Apache Arrow** | **54.5x** count / **23.8x** lookup | Rewrote bitmap counting and index lookups to advance 64 bits at a time without branches, formally proved in Lean 4. | [PR #12901](https://github.com/apache/arrow-rs/pull/12901) · [Proof](https://github.com/verified-kernels/arrow-select64-swar) |
| **Turso / SQLite** | **4.7x** read / **4.1x** write | Rewrote variable-length integer decoding to process 8 bytes at once without per-byte branches, formally proved in Lean 4. | [PR #14272](https://github.com/tursodatabase/turso/pull/14272) · [Proof](https://github.com/verified-kernels/sqlite-varint-swar) |
| **uuid-rs / uuid** | **2.2x–3.0x** parsing | Removed an unnecessary intermediate copy during UUID parsing, cutting parse time up to 3x in fewer lines of code. | [PR #940](https://github.com/uuid-rs/uuid/pull/940) |
| **RoaringBitmap & FixedBitSet** | **102x–384x** lookups | Sped up indexed bitmap lookups by jumping full 64-bit words and selecting bits without branches. | [roaring-rs #418](https://github.com/RoaringBitmap/roaring-rs/pull/418) · [fixedbitset #155](https://github.com/petgraph/fixedbitset/pull/155) |
| **Tantivy** | **3.3x** intersect / **2.2x** iter | Added a dedicated word-level iterator and vectorizable intersection path for search filter bitsets. | [PR #3376](https://github.com/quickwit-oss/tantivy/pull/3376) |
| **Paradigm nybbles** | **7.1x** parse / **6.2x** unpack | Accelerated Ethereum trie hex parsing and packing by processing 8 bytes per register, formally proved in Lean 4. | [PR #101](https://github.com/alloy-rs/nybbles/pull/101) · [Proof](https://github.com/verified-kernels/eth-nibbles-swar) |

---

Part of **[Sage Umbrella LLC](https://sageumbrellallc.com/verified-kernels/)**. Reach out at [sageumbrellallc.com/contact](https://sageumbrellallc.com/contact).
