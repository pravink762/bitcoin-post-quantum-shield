# Initial GitHub Issues

Create these as the first project issues. Suggested priority labels are included.

1. **[P0] Inventory cryptographic dependencies and candidate implementations** — Identify maintained, audited upstream libraries for SLH-DSA, ML-DSA and SHRINCS; record licensing, platform support and security review status.
2. **[P0] Define a common post-quantum signature API** — Specify key generation, signing, verification, serialization, errors and algorithm identifiers without assuming one candidate.
3. **[P0] Establish a known-answer test-vector framework** — Add deterministic test-vector ingestion, validation and negative test cases.
4. **[P1] Build a reproducible benchmark harness** — Measure key generation, signing, verification, memory and serialized sizes across candidates.
5. **[P1] Model Bitcoin transaction weight impact** — Estimate witness and transaction weight for candidate signature schemes and document assumptions.
6. **[P1] Evaluate SHRINCS and upstream integration options** — Review primary specifications and upstream code; assess state, performance, licensing and integration constraints.
7. **[P1] Implement an SLH-DSA research adapter** — Integrate a vetted implementation behind the common API; include test vectors and explicit prototype warnings.
8. **[P1] Implement an ML-DSA research adapter** — Integrate a vetted implementation behind the common API; include test vectors and explicit prototype warnings.
9. **[P1] Test stateful signature backup and recovery hazards** — Cover state rollback, concurrent signing, backup restore and duplicate-state failure scenarios.
10. **[P2] Draft Bitcoin post-quantum migration research** — Document exposed-key risk, migration paths, script/witness implications, UTXO ownership and BIP/community process.
