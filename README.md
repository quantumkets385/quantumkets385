Open-source engineering behind [@quantum_ket](https://x.com/quantum_ket). Building fast, zero-dependency tools and pixel engines in [Anthropic's Rattle](https://github.com/anthropics/rattle), alongside Bitcoin post-quantum engineering (BIP-360 / BIP-363).

### Featured: Rattle & Pixel Tooling

- **[`spex`](https://github.com/quantumkets385/spex)**: `468.1 KiB` zero-dependency pixel-art and 2D asset engine with `SKILL.md` for any AI coding agent (`-O3` verified backend, up to `114x` faster than Python, `29x` less RAM than ImageMagick, `0-diff` vs Pillow, MIT)
- **[`rattle-sha256sum`](https://github.com/quantumkets385/rattle-sha256sum)**: Formally verified, zero-`unsafe`, static-PIE FIPS 180-4 `sha256sum` in Anthropic's Rattle (`-O3`, `113.3 KiB`, `264 KiB` peak RSS, `1.11 ms` cold start, `247.4 MiB/s` pure scalar)

### Bitcoin Post-Quantum: BIP-363 Upstream Adoption

![BIP-363 adoption proof](assets/bip363-adoption-proof-s5.png)

Verify directly on GitHub: [Review comment (`bitcoin/bips#2407`)](https://github.com/bitcoin/bips/pull/2407#issuecomment-7758476423) | [Adopted PR (`SHRINCS/shrincs-bip#198`, Merged)](https://github.com/SHRINCS/shrincs-bip/pull/198) | [BIP-363 commit (`748eae4`)](https://github.com/bitcoin/bips/commit/748eae4683bc2962d95e247d6a00efa6bb502784)

### Bitcoin Security Repositories & Reviews

- **[`btc-pq-antt`](https://github.com/quantumkets385/btc-pq-antt)**: Executable AnTT formal models of BIP-363 SHRINCS multi-key state binding and Apple Silicon build script
- **[`btc-pq-exposure`](https://github.com/quantumkets385/btc-pq-exposure)**: Bitcoin mainnet secp256k1 public-key exposure measurements and zero-dependency Go offline classifier
- **[`btc-p2mr-vectors`](https://github.com/quantumkets385/btc-p2mr-vectors)**: Zero-dependency Go verifier and test vectors for Bitcoin BIP-360 (`P2MR` v0.13.0)
- **SHRINCS Review**: Tier 2 contributor on [shrincs.review](https://shrincs.review)

Live demos, benchmarks, and Bitcoin post-quantum notes drop first on X: [@quantum_ket](https://x.com/quantum_ket).
