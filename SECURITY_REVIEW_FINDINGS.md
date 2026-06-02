# Application Security Review Findings

Commit scanned: `38d53f3c6efe3a7c86e19c9fc2e7c21293af0865`

## 1. High: PBH nullifier replay when builder nullifier-spend transaction fails

- Severity: High
- Primary location: `crates/builder/src/execution_context.rs`
- Attacker: User with a previously valid PBH proof.
- Controlled input: Resubmitted PBH bundle with the same nullifier hash.
- Attack path: Mempool skips on-chain nullifier check; `spendNullifierHashes` failure continues build leaving nullifier unspent.
- Impact: Repeated PBH priority inclusion from a single World ID proof.
- Remediation: Treat nullifier-spend failure as a hard build error and do not re-offer the same nullifier in the mempool.
