`quantumkets385` is the GitHub account behind [@quantum_ket](https://x.com/quantum_ket) on X. I work on hash-based post-quantum cryptography, on-chain public-key exposure measurements, and formal specification testing for Bitcoin and Ethereum.

### BIP-363 (SHRINCS) Upstream Adoption

![BIP-363 adoption proof](assets/bip363-adoption-proof.png)

Verify directly on GitHub: [Review comment (`bitcoin/bips#2407`)](https://github.com/bitcoin/bips/pull/2407#issuecomment-7758476423) | [Adopted PR (`SHRINCS/shrincs-bip#198`, Merged)](https://github.com/SHRINCS/shrincs-bip/pull/198) | [BIP-363 commit (`748eae4`)](https://github.com/bitcoin/bips/commit/748eae4683bc2962d95e247d6a00efa6bb502784)

### Focus Areas

- Stateful and hybrid hash-based signatures (WOTS+C, XMSS, BIP-363 SHRINCS)
- Zero-dependency offline verifiers, wire formats, and deterministic test vectors (BIP-360 P2MR, secp256k1 exposure)
- Formal specification models and differential testing for post-quantum wallet state machines

### Public Repositories

- [`spex`](https://github.com/quantumkets385/spex) - Zero-dependency pixel art and sprite engine for AI coding agents (`468.1 KiB` static-PIE Linux ELF built with Anthropic Rattle `-O3`, proved `#![total]` zlib)
- [`rattle-sha256sum`](https://github.com/quantumkets385/rattle-sha256sum) - Formally verified, zero-`unsafe`, static-PIE FIPS 180-4 `sha256sum` in Anthropic Rattle (`-O3`, `113.3 KiB`, `264 KiB` RSS)
- [`btc-pq-antt`](https://github.com/quantumkets385/btc-pq-antt) - Executable AnTT formal models of BIP-363 SHRINCS multi-key state binding and macOS Apple Silicon build script
- [`btc-pq-exposure`](https://github.com/quantumkets385/btc-pq-exposure) - Bitcoin mainnet secp256k1 public-key exposure measurements and zero-dependency Go offline classifier
- [`btc-p2mr-vectors`](https://github.com/quantumkets385/btc-p2mr-vectors) - Zero-dependency Go verifier and test vectors for Bitcoin BIP-360 (`P2MR` v0.13.0)
- [`eth-pq-exposure`](https://github.com/quantumkets385/eth-pq-exposure) - Ethereum mainnet ECDSA public-key exposure measurements and zero-dependency Go offline `ecrecover` CLI

### Upstream Standards & Reviews

- **BIP-363 (SHRINCS)**: Multi-key state binding review on [`bitcoin/bips#2407`](https://github.com/bitcoin/bips/pull/2407) adopted in [`SHRINCS/shrincs-bip#198`](https://github.com/SHRINCS/shrincs-bip/pull/198) (commit `748eae4`)
- **SHRINCS Review**: Tier 2 contributor on [shrincs.review](https://shrincs.review)

Follow ongoing benchmarks, proofs, and protocol notes on X: [@quantum_ket](https://x.com/quantum_ket).
