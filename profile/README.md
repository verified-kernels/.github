# Verified Kernels

**Formally verified hot-path optimizations for Rust and C++ infrastructure.**

Aggressive SWAR, SIMD, and bit-level rewrites are hard to trust in databases, compilers, storage engines, and trading systems—one missed edge case silently corrupts data. Every kernel we ship backs a real upstream optimization with **reproducible 2x–54x benchmarks** and a **machine-checked Lean 4 equivalence proof** (zero `sorryAx`) over the full input domain.

## Published Receipts

| Kernel | Upstream Production PR | Peak Speedup | Formal Proof |
|---|---|---:|---|
| [`arrow-select64-swar`](https://github.com/verified-kernels/arrow-select64-swar) | Apache Arrow `BitIndexIterator::nth` / `count` ([apache/arrow-rs #12901](https://github.com/apache/arrow-rs/pull/12901)) | **54.5x** `count` / **23.8x** `find_nth_set_bit` (**51.6x** BMI2) | 6 Lean 4 theorems over $2^{64} \times 64$ inputs, 0 `sorryAx` |
| [`eth-nibbles-swar`](https://github.com/verified-kernels/eth-nibbles-swar) | Paradigm Ethereum MPT nibbles ([alloy-rs/nybbles #101](https://github.com/alloy-rs/nybbles/pull/101)) | **7.07x** `from_str` / **6.18x** `to_vec` (**23.1x** standalone pack) | 7 Lean 4 theorems over $2^{64}$ / $2^{32}$ inputs, 0 `sorryAx` |
| [`sqlite-varint-swar`](https://github.com/verified-kernels/sqlite-varint-swar) | Turso / SQLite varint decode, encode & length ([tursodatabase/turso #14272](https://github.com/tursodatabase/turso/pull/14272)) | **4.73x** read / **4.07x** write (**2.54x** safe Rust, 257/257 CI) | 8 Lean 4 theorems over $2^{64}$ / $2^{72}$ inputs, 0 `sorryAx` |

## Work With Us

Verified Kernels is the systems-optimization arm of **[Sage Umbrella LLC](https://sageumbrellallc.com/verified-kernels/)**.

We run **1-week formally-verified hot-path optimization sprints** for Rust and C++ teams (databases, data engines, compilers, ZK/crypto VMs, observability, and low-latency trading):
- Fixed-fee or performance-gated pricing (pay only when benchmarks hit the target speedup).
- Deliverables: drop-in PR, reproducible benchmark suite, and a CI-checked Lean 4 equivalence proof.

Reach out at **[sageumbrellallc.com/verified-kernels/](https://sageumbrellallc.com/verified-kernels/)**.
