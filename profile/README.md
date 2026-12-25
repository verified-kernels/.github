# Verified Kernels

Hot-path optimization sprints for production codebases in any typed language, plus Python and GPU kernels.

## Lean 4 Verified Kernels (0 `sorryAx`)

| Proof Repo | Upstream PR | Peak Speedup | Formal Proof |
|---|---|---:|---|
| [`arrow-select64-swar`](https://github.com/verified-kernels/arrow-select64-swar) | [apache/arrow-rs#12901](https://github.com/apache/arrow-rs/pull/12901) (27/27 CI) | **54.5x** `count` / **23.8x** `nth` | 6 Lean 4 theorems ($2^{64} \times 64$ inputs) |
| [`sqlite-varint-swar`](https://github.com/verified-kernels/sqlite-varint-swar) | [tursodatabase/turso#14272](https://github.com/tursodatabase/turso/pull/14272) (257/257 CI) | **4.7x** read / **4.1x** write | 8 Lean 4 theorems ($2^{64}$ / $2^{72}$ inputs) |
| [`eth-nibbles-swar`](https://github.com/verified-kernels/eth-nibbles-swar) | [alloy-rs/nybbles#101](https://github.com/alloy-rs/nybbles/pull/101) | **7.1x** `from_str` / **6.2x** `to_vec` | 7 Lean 4 theorems ($2^{64}$ / $2^{32}$ inputs) |

## Bit-Exact Performance PRs

| Upstream PR | Summary | Measured Speedup |
|---|---|---:|
| [ggml-org/llama.cpp#35844](https://github.com/ggml-org/llama.cpp/pull/35844) | Cached UTF-32 vocab + 128-bit ASCII mask grammar filter (0/75.17M mismatches) | **10.9x** tool-call / **9.2x** JSON |
| [uuid-rs/uuid#940](https://github.com/uuid-rs/uuid/pull/940) | Zero-stall hyphenated/braced/URN UUID parsing (-7 lines, Miri green) | **2.2x–3.0x** |
| [RoaringBitmap/roaring-rs#418](https://github.com/RoaringBitmap/roaring-rs/pull/418) | Branchless `select64` + SIMD `select` / `nth` / `nth_back` | **7.8x** `select` / **102x** `nth` |
| [petgraph/fixedbitset#155](https://github.com/petgraph/fixedbitset/pull/155) | Word-skipping `nth` / `nth_back` / `count` / `last` (Miri green) | **9.8x–384x** |
| [quickwit-oss/tantivy#3376](https://github.com/quickwit-oss/tantivy/pull/3376) | Dedicated `ReadOnlyBitSet::iter` + vectorized `intersect_bitsets` | **3.3x** `intersect` / **2.2x** `iter` |

---

Part of **[Sage Umbrella LLC](https://sageumbrellallc.com/verified-kernels/)**. Reach out at [sageumbrellallc.com/contact](https://sageumbrellallc.com/contact).
