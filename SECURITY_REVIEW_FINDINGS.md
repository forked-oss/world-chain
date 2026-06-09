# Application Security Review Findings

Scanned commit: `38d53f3c6efe3a7c86e19c9fc2e7c21293af0865`

## High: PBH nullifier replay when builder nullifier-spend transaction fails

- **Location:** `crates/builder/src/execution_context.rs`
- **Attacker:** User with a previously valid PBH proof
- **Controlled input:** Resubmitted PBH bundle with the same nullifier hash
- **Attack path:** Mempool skips on-chain nullifier check; `spendNullifierHashes` failure continues build leaving nullifier unspent
- **Impact:** Repeated PBH priority inclusion from a single World ID proof
- **Remediation:** Reject bundles when nullifier spend transaction fails; verify on-chain nullifier state before inclusion
