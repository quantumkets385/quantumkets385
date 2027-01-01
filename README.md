Open-source engineering behind **[Kets (|KET⟩)](https://kets.gg)** ([@quantum_ket](https://x.com/quantum_ket)), a multiplayer 2.5D pixel AI-ARPG on Ethereum. Building zero-dependency post-quantum verifiers (BIP-360 / BIP-363 / EVM), pixel engines, and MCP tooling.

### Featured: Kets, Ethereum Post-Quantum & Pixel Tooling

- **[`kets.gg`](https://kets.gg)**: Ketvale, a multiplayer 2.5D pixel AI-ARPG on Ethereum where local AI squads battle 5v5 and adventure across Ketvale, anchored by 2,100 Post-Quantum Genesis Cats
- **[`eth-pq-exposure`](https://github.com/quantumkets385/eth-pq-exposure)**: Ethereum mainnet secp256k1 public-key exposure measurements at block `26,594,305` (`123.3M` active exposed EOAs) and a zero-dependency Go offline `ecrecover` verifier (MIT)
- **[`kets-snapshot`](https://github.com/quantumkets385/kets-snapshot)**: Deterministic Merkle specification, test vectors, and Rust / JS / Solidity verifiers for the `2,971,724` exposed Ethereum address snapshot (`0xde0234...6dbc0`, MIT)
- **[`keccak-xmss`](https://github.com/quantumkets385/keccak-xmss)**: Zero-dependency Keccak-256 WOTS+ and height-6 deterministic XMSS inline Yul EVM verifier (`79.4k` gas `recoverRoot`, `2,431 B` wallet) and offline Rust signer (MIT)
- **[`kets-mcp`](https://github.com/quantumkets385/kets-mcp)**: Remote MCP client configs (Claude, Cursor, Codex, Gemini) and `SKILL.md` Agent Skill for connecting AI agents to [kets.gg](https://kets.gg)
- **[`spex`](https://github.com/quantumkets385/spex)**: `468.1 KiB` zero-dependency pixel-art and 2D sprite engine with `SKILL.md` for AI coding agents (`-O3` verified backend, up to `114x` faster than Python, `29x` less RAM than ImageMagick, `0-diff` vs Pillow, MIT)
- **[`rattle-sha256sum`](https://github.com/quantumkets385/rattle-sha256sum)**: Formally verified, zero-`unsafe`, static-PIE FIPS 180-4 `sha256sum` in Anthropic Rattle (`-O3`, `113.3 KiB`, `264 KiB` peak RSS, `1.11 ms` cold start, `247.4 MiB/s` pure scalar)

### Post-Quantum Research: BIP-363 Upstream Adoption

![BIP-363 adoption proof](assets/bip363-adoption-proof-s5.png)

Verify directly on GitHub: [Review comment (`bitcoin/bips#2407`)](https://github.com/bitcoin/bips/pull/2407#issuecomment-7758476423) | [Adopted PR (`SHRINCS/shrincs-bip#198`, Merged)](https://github.com/SHRINCS/shrincs-bip/pull/198) | [BIP-363 commit (`748eae4`)](https://github.com/bitcoin/bips/commit/748eae4683bc2962d95e247d6a00efa6bb502784)

### Bitcoin Security Repositories & Upstream Contributions

- **[`btc-pq-antt`](https://github.com/quantumkets385/btc-pq-antt)**: Executable AnTT formal models of BIP-363 SHRINCS multi-key state binding and Apple Silicon build script
- **[`btc-pq-exposure`](https://github.com/quantumkets385/btc-pq-exposure)**: Bitcoin mainnet secp256k1 public-key exposure measurements and zero-dependency Go offline classifier
- **[`btc-p2mr-vectors`](https://github.com/quantumkets385/btc-p2mr-vectors)**: Zero-dependency Go verifier and test vectors for Bitcoin BIP-360 (`P2MR` v0.13.0)
- **Upstream Merged PRs**: [`davynaut/mcp-compat#1`](https://github.com/davynaut/mcp-compat/pull/1) (MCP HTTP SSE & discovery), [`SHRINCS/shrincs-bip#228`](https://github.com/SHRINCS/shrincs-bip/pull/228), [`Beiwatch/shrincs-custody-kit#2`](https://github.com/Beiwatch/shrincs-custody-kit/pull/2), and Tier 2 contributor on [shrincs.review](https://shrincs.review)

Live updates and post-quantum benchmarks: [kets.gg](https://kets.gg) | [Discord](https://discord.com/invite/nGrTYEK9HH) | [@quantum_ket](https://x.com/quantum_ket).
