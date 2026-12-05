# Bitcoin Quantum Shield (BQS)

Research and prototype project exploring post-quantum cryptography for Bitcoin wallets and future protocol migration.

> **Status:** Early research scaffold. This project is not a Bitcoin consensus proposal, does not provide quantum-proof security, and must not be used to protect real funds.

## Goals
1. Compare post-quantum signature candidates.
2. Build a test-only wallet and transaction research harness.
3. Develop evidence-backed Bitcoin migration and protocol research.

## Research candidates
- SLH-DSA (NIST FIPS 205)
- ML-DSA (NIST FIPS 204)
- SHRINCS and related hash-based research
- Hybrid signature constructions, with explicit security-policy analysis

## Repository layout
- `crates/`: Rust workspace crates
- `docs/`: architecture, threat model, research and roadmap
- `python/research/`: analysis helpers
- `tests/vectors/`: placeholder test-vector data
- `scripts/`: developer utilities

## Safety
Use test keys and regtest/signet only. Do not use this scaffold with real Bitcoin funds. Stateful signature schemes require careful state persistence, backup, concurrency and rollback handling.

## Getting started
Install a current stable Rust toolchain, then run:

```sh
cargo test --workspace
```

The current adapters are placeholders, not cryptographic implementations.
