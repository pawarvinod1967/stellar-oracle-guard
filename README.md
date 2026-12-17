# Stellar SAC Dual-Oracle Guarded Settlement (Protocol 30 Testnet)

A DeFi settlement guard for Stellar Asset Contracts (SAC) that verifies live dual-oracle feeds (Coinbase + Kraken) for median price, spread divergence, and <30s freshness before executing on-chain Soroban SAC transfers.

## Verified Testnet Proof
- **Native XLM SAC**: CDLZFC3SYJYDZT7K67VZ75HPJVIEUVNIXF47ZG2FB2RMQQVU2HHGCYSC
- **Tx #1 (Ledger #6296974)**: a2d7c8a7ca3e35c23d2c0ec489815533d768f62a34643ff841e7ca4eacc40445
- **Tx #2 (Ledger #6296977)**: b185cd4940716c3eaa1b7bc1cabc217bf73f2c1e4b057d1efe94b14bdf200bd2

## How to Run
1. Run: `python -m http.server 8000`
2. Open: `http://localhost:8000/index.html`
