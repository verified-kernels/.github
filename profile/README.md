# Verified Kernels

Hot-path optimization sprints for production codebases and kernels.

## Selected Optimizations

| Project | Speedup | Summary | Links |
|---|---:|---|---|
| **llama.cpp** | **10.9x** structured output | Eliminated per-token vocabulary decoding during JSON and tool-call generation, cutting overhead from 12.16 ms to 1.15 ms across 75 million checks. | [PR #35844](https://github.com/ggml-org/llama.cpp/pull/35844) |
| **Qdrant** | **21x–81x** query encoding | Replaced scalar bit-by-bit quantization loops with bit-exact SIMD and SWAR bit-plane encoding, cutting 3072-dim query encoding from 75 µs to under 1 µs. | [PR #12387](https://github.com/qdrant/qdrant/pull/12387) |
| **Hugging Face Tokenizers** | **3.6x–8.5x** streaming / **1,079x** worst-case | Made streaming detokenization incremental, removing duplicate per-token decodes and quadratic re-decoding on skipped or invalid byte runs. | [PR #2930](https://github.com/huggingface/tokenizers/pull/2930) |
| **DuckDB** | **93x–1,153x** Parquet reader | Replaced quadratic row-group offset summation and linear read-ahead buffer scans with O(1) prefix sums and binary-searched range lookups. | [PR #30844](https://github.com/duckdb/duckdb/pull/30844) |
| **Apache Arrow** | **32x–165x** Parquet & bitmaps | Accelerated bitmap index lookups (formally proved in Lean 4), bulk row-group index reads, and allocation-free delta byte-array skipping. | [#12901](https://github.com/apache/arrow-rs/pull/12901) · [#12908](https://github.com/apache/arrow-rs/pull/12908) · [#12909](https://github.com/apache/arrow-rs/pull/12909) · [Proof](https://github.com/verified-kernels/arrow-select64-swar) |
| **Turso / SQLite** | **4.7x** read / **4.1x** write | Rewrote variable-length integer decoding to process 8 bytes at once without per-byte branches, formally proved in Lean 4. | [PR #14272](https://github.com/tursodatabase/turso/pull/14272) · [Proof](https://github.com/verified-kernels/sqlite-varint-swar) |

**More verified PRs:** [uuid #940 (3x)](https://github.com/uuid-rs/uuid/pull/940) · [RoaringBitmap #418 (102x)](https://github.com/RoaringBitmap/roaring-rs/pull/418) · [FixedBitSet #155 (384x)](https://github.com/petgraph/fixedbitset/pull/155) · [Tantivy #3376 (3.3x)](https://github.com/quickwit-oss/tantivy/pull/3376) · [Paradigm nybbles #101 (7.1x)](https://github.com/alloy-rs/nybbles/pull/101) ([Lean 4 proof](https://github.com/verified-kernels/eth-nibbles-swar))

---

Part of **[Sage Umbrella LLC](https://sageumbrellallc.com/verified-kernels/)**. Reach out at [sageumbrellallc.com/contact](https://sageumbrellallc.com/contact).
