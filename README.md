Open-source engineering behind **[Kets (|KET⟩)](https://kets.gg)** ([@quantum_ket](https://x.com/quantum_ket)), a browser 2.5D AI-ARPG on Ink. Building fast, zero-dependency pixel engines, post-quantum cryptographic verifiers (BIP-360 / BIP-363 / EVM), and MCP tooling.

### Featured: Kets & Pixel Tooling

- **[`kets.gg`](https://kets.gg)**: Ketvale, a browser 2.5D AI-ARPG on Ink with real-time browser action combat, free remote MCP for Claude / Cursor / Codex, and 2,100 Post-Quantum Genesis Cats ([Claim Game Code](https://discord.com/invite/Ur3hADPw82) | [Genesis Quest](https://discord.com/invite/m53HU5CcxC) | [Pilot Guide](https://kets.gg/guide/) | [AI Spec](https://kets.gg/llms.txt))
- **[`kets-mcp`](https://github.com/quantumkets385/kets-mcp)**: Remote MCP client configs (Claude Desktop, Cursor, Codex, OpenClaw), `SKILL.md` Agent Skill, and 3-tool JSON schema for connecting AI agents to [kets.gg](https://kets.gg)
- **[`spex`](https://github.com/quantumkets385/spex)**: `468.1 KiB` zero-dependency pixel-art and 2D asset engine with `SKILL.md` for any AI coding agent (`-O3` verified backend, up to `114x` faster than Python, `29x` less RAM than ImageMagick, `0-diff` vs Pillow, MIT)
- **[`rattle-sha256sum`](https://github.com/quantumkets385/rattle-sha256sum)**: Formally verified, zero-`unsafe`, static-PIE FIPS 180-4 `sha256sum` in Anthropic Rattle (`-O3`, `113.3 KiB`, `264 KiB` peak RSS, `1.11 ms` cold start, `247.4 MiB/s` pure scalar)

### Post-Quantum Research: BIP-363 Upstream Adoption & EVM Exposure

![BIP-363 adoption proof](assets/bip363-adoption-proof-s5.png)

Verify directly on GitHub: [Review comment (`bitcoin/bips#2407`)](https://github.com/bitcoin/bips/pull/2407#issuecomment-7758476423) | [Adopted PR (`SHRINCS/shrincs-bip#198`, Merged)](https://github.com/SHRINCS/shrincs-bip/pull/198) | [BIP-363 commit (`748eae4`)](https://github.com/bitcoin/bips/commit/748eae4683bc2962d95e247d6a00efa6bb502784)

### Security Repositories & Upstream Contributions

- **[`eth-pq-exposure`](https://github.com/quantumkets385/eth-pq-exposure)**: Ethereum mainnet ECDSA public-key exposure measurements and zero-dependency Go offline verifier
- **[`btc-pq-antt`](https://github.com/quantumkets385/btc-pq-antt)**: Executable AnTT formal models of BIP-363 SHRINCS multi-key state binding and Apple Silicon build script
- **[`btc-pq-exposure`](https://github.com/quantumkets385/btc-pq-exposure)**: Bitcoin mainnet secp256k1 public-key exposure measurements and zero-dependency Go offline classifier
- **[`btc-p2mr-vectors`](https://github.com/quantumkets385/btc-p2mr-vectors)**: Zero-dependency Go verifier and test vectors for Bitcoin BIP-360 (`P2MR` v0.13.0)
- **Upstream Merged PRs**: [`davynaut/mcp-compat#1`](https://github.com/davynaut/mcp-compat/pull/1) (MCP HTTP SSE & discovery), [`SHRINCS/shrincs-bip#228`](https://github.com/SHRINCS/shrincs-bip/pull/228), [`Beiwatch/shrincs-custody-kit#2`](https://github.com/Beiwatch/shrincs-custody-kit/pull/2), and Tier 2 contributor on [shrincs.review](https://shrincs.review)

Live world, Game Codes, and updates: [kets.gg](https://kets.gg) | [Discord](https://discord.com/invite/nGrTYEK9HH) | [@quantum_ket](https://x.com/quantum_ket).
