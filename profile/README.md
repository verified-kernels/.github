# Verified Kernels

**High-impact Rust and C++ hot-path optimizations—backed by Lean 4 equivalence proofs for bit-level kernels and exhaustive bit-exact verification for runtime and memory-layout rewrites.**

Aggressive SWAR, SIMD, and bit-level rewrites are hard to trust in databases, AI inference engines, ad bidders, and trading systems—one missed edge case silently corrupts data. Below are our live upstream PRs split cleanly by verification method.

## Lean 4 Verified Bit-Level Kernels (0 `sorryAx`)

| Kernel | Upstream Production PR | Peak Speedup | Formal Proof |
|---|---|---:|---|
| [`arrow-select64-swar`](https://github.com/verified-kernels/arrow-select64-swar) | Apache Arrow `BitIndexIterator::nth` / `count` ([apache/arrow-rs #12901](https://github.com/apache/arrow-rs/pull/12901), 27/27 CI) | **54.5x** `count` / **23.8x** `nth` (**51.6x** BMI2) | 6 Lean 4 theorems over $2^{64} \times 64$ inputs, 0 `sorryAx` |
| [`eth-nibbles-swar`](https://github.com/verified-kernels/eth-nibbles-swar) | Paradigm Ethereum MPT nibbles ([alloy-rs/nybbles #101](https://github.com/alloy-rs/nybbles/pull/101)) | **7.07x** `from_str` / **6.18x** `to_vec` (**23.1x** standalone pack) | 7 Lean 4 theorems over $2^{64}$ / $2^{32}$ inputs, 0 `sorryAx` |
| [`sqlite-varint-swar`](https://github.com/verified-kernels/sqlite-varint-swar) | Turso / SQLite varint decode, encode & length ([tursodatabase/turso #14272](https://github.com/tursodatabase/turso/pull/14272), 257/257 CI) | **4.73x** read / **4.07x** write (**2.54x** safe Rust) | 8 Lean 4 theorems over $2^{64}$ / $2^{72}$ inputs, 0 `sorryAx` |

## Bit-Exact Runtime & Memory-Layout PRs (Differential Testing & Miri)

| Repository | Optimization | Measured Speedup | Verification |
|---|---|---:|---|
| [ggml-org/llama.cpp#35844](https://github.com/ggml-org/llama.cpp/pull/35844) | Flat UTF-32 cache + 128-bit ASCII mask grammar rejection | **10.93x** tool-calling / **9.21x** JSON (`12.16 → 1.15 ms/tok`) | 0 mismatches across 75.17M candidate decisions (32K–262K vocabs) |
| [uuid-rs/uuid#940](https://github.com/uuid-rs/uuid/pull/940) | Zero-stall hyphenated/braced/URN UUID parsing (-7 lines `const fn`) | **2.23x–2.99x** faster | Exhaustive 256×36 tests, Miri & MSRV 1.90 |
| [RoaringBitmap/roaring-rs#418](https://github.com/RoaringBitmap/roaring-rs/pull/418) | Branchless SWAR/BMI2 `select64` + bidirectional SIMD `select` / `nth` | **7.8x** `select` / **102x** `nth` / **511x** `nth_back` | Proptests, `no_std`, MSRV 1.90 |
| [petgraph/fixedbitset#155](https://github.com/petgraph/fixedbitset/pull/155) | Word-skipping `nth` / `nth_back` / `count` / `last` + `select64`/`select32` | **9.8x–384x** `nth`/`count` / **>150,000x** `last` | Miri, WASM, ARM64, 32-bit checked |
| [quickwit-oss/tantivy#3376](https://github.com/quickwit-oss/tantivy/pull/3376) | Dedicated `ReadOnlyBitSet::iter` + vectorized `intersect_bitsets` | **2.21x** `iter` / **3.29x** `intersect_bitsets` | `tantivy-common` + `tantivy-columnar` green |

## Work With Us

Verified Kernels is the systems-optimization arm of **[Sage Umbrella LLC](https://sageumbrellallc.com/verified-kernels/)**.

We run **1–2 week formally-verified hot-path optimization sprints** for Rust and C++ teams (AI inference clouds, AdTech & observability, databases, crypto/ZK/trading infrastructure, and logistics/scheduling solvers):
- Deliverables: drop-in PR, reproducible benchmark suite, and a CI-checked Lean 4 or bit-exact differential proof.

Reach out at **[sageumbrellallc.com/verified-kernels/](https://sageumbrellallc.com/verified-kernels/)**.
