# Verified Kernels

**Formally verified hot-path optimizations for Rust and C++ infrastructure.**

Aggressive SWAR, SIMD, and bit-level rewrites are hard to trust in databases, compilers, storage engines, and trading systems—one missed edge case silently corrupts data. Every kernel we ship pairs **reproducible 2x–59x benchmarks** with a **machine-checked Lean 4 equivalence proof** (zero `sorryAx`) over the full input domain.

## Published Receipts

| Kernel | Domain | Peak Speedup | Formal Proof |
|---|---|---:|---|
| [`arrow-bitmap-swar`](https://github.com/verified-kernels/arrow-bitmap-swar) | Apache Arrow / Parquet bitmap pack, unpack & `WHERE` filter indices | **59.40x** pack / **56.70x** filter / **18.78x** unpack | 7 Lean 4 theorems over $2^{64}$ / `u8` inputs, 0 `sorryAx` |
| [`eth-nibbles-swar`](https://github.com/verified-kernels/eth-nibbles-swar) | Ethereum MPT nibble pack, unpack & hex parse ([alloy-rs/nybbles #101](https://github.com/alloy-rs/nybbles/pull/101)) | **23.13x** pack / **11.38x** hex (**7.07x** upstream `from_str`) | 7 Lean 4 theorems over $2^{64}$ / $2^{32}$ inputs, 0 `sorryAx` |
| [`sqlite-varint-swar`](https://github.com/verified-kernels/sqlite-varint-swar) | SQLite / Turso varint decode, encode & length ([PR #14272](https://github.com/tursodatabase/turso/pull/14272)) | **4.73x** read / **4.07x** write (2.54x safe Rust) | 8 Lean 4 theorems over $2^{64}$ / $2^{72}$ inputs, 0 `sorryAx` |

## Work With Us

Verified Kernels is the systems-optimization arm of **[Sage Umbrella LLC](https://sageumbrellallc.com/verified-kernels/)**.

We run **1-week formally-verified hot-path optimization sprints** for Rust and C++ teams (databases, data engines, compilers, ZK/crypto VMs, observability, and low-latency trading):
- Fixed-fee or performance-gated pricing (pay only when benchmarks hit the target speedup).
- Deliverables: drop-in PR, reproducible benchmark suite, and a CI-checked Lean 4 equivalence proof.

Reach out at **[sageumbrellallc.com/verified-kernels/](https://sageumbrellallc.com/verified-kernels/)**.
