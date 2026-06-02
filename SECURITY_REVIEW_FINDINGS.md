# Application Security Review Findings

Commit scanned: `38d53f3c6efe3a7c86e19c9fc2e7c21293af0865`

## 1. High: PBH nullifier replay when builder nullifier-spend transaction fails

- Severity: High
- Primary location: `crates/builder/src/execution_context.rs`
- Attacker: User with previously valid PBH proof.
- Controlled input: Resubmitted PBH bundle with same nullifier hash.
- Attack path: Mempool skips on-chain nullifier check; `spendNullifierHashes` failure continues build leaving nullifier unspent.
- Impact: Repeated PBH priority inclusion from single World ID proof.
- Remediation: Reject or re-queue bundles when nullifier-spend transaction fails; enforce on-chain nullifier check before mempool acceptance.
