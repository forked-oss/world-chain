# Application Security Review

Commit: `38d53f3c6efe3a7c86e19c9fc2e7c21293af0865`

## New Finding (2026-06-27)

### Unbounded PBH ZK proof validation DoS with no sender penalty (High)

- **Location:** `crates/pool/src/tx.rs`
- **Attacker:** Any actor submitting transactions via `eth_sendRawTransaction` with knowledge of a valid World ID Merkle root
- **Controlled input:** `handleAggregatedOps` bundles containing many UserOps with valid roots and external nullifiers but cryptographically invalid 256-byte proofs
- **Attack path:** `validate_pbh_bundle` validates all proofs in parallel via Rayon with no early exit. Invalid proofs still run full BN254 pairing work. `WorldChainPoolTransactionError::is_bad_transaction()` always returns `false`, so senders are never penalized and can resubmit indefinitely.
- **Impact:** Sustained CPU exhaustion of the transaction pool validator, starving legitimate transaction validation
- **Remediation:** Return `true` from `is_bad_transaction()` for proof validation failures and add per-sender rate limits or early-exit on invalid proof batches
