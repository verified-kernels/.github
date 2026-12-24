# Verified Kernels

**Formally verified hot-path optimizations for Rust and C++ infrastructure.**

Aggressive SWAR, SIMD, and bit-level rewrites are hard to trust in databases, compilers, storage engines, and trading systems—one missed edge case silently corrupts data. Every kernel we ship pairs **reproducible 2x–23x benchmarks** with a **machine-checked Lean 4 equivalence proof** (zero `sorryAx`) over the full input domain.

## Published Receipts

| Kernel | Domain | Peak Speedup | Formal Proof |
|---|---|---:|---|
| [`eth-nibbles-swar`](https://github.com/verified-kernels/eth-nibbles-swar) | Ethereum MPT nibble pack, unpack & hex parse (`nybbles` / `alloy-trie`) | **23.13x** pack / **11.38x** hex (22.67x safe Rust) | 7 Lean 4 theorems over $2^{64}$ / $2^{32}$ inputs, 0 `sorryAx` |
| [`sqlite-varint-swar`](https://github.com/verified-kernels/sqlite-varint-swar) | SQLite / Turso varint decode, encode & length ([PR #14272](https://github.com/tursodatabase/turso/pull/14272)) | **4.73x** read / **4.07x** write (2.54x safe Rust) | 8 Lean 4 theorems over $2^{64}$ / $2^{72}$ inputs, 0 `sorryAx` |

## Work With Us

Verified Kernels is the systems-optimization arm of **[Sage Umbrella LLC](https://sageumbrellallc.com)**.

We run **1-week formally-verified hot-path optimization sprints** for Rust and C++ teams (databases, data engines, compilers, ZK/crypto VMs, observability, and low-latency trading):
- Fixed-fee or performance-gated pricing (pay only when benchmarks hit the target speedup).
- Deliverables: drop-in PR, reproducible benchmark suite, and a CI-checked Lean 4 equivalence proof.

Reach out at **[sageumbrellallc.com](https://sageumbrellallc.com)**.
