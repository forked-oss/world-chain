# Application Security Review Findings

**Repository:** world-chain
**Commit:** `38d53f3c6efe3a7c86e19c9fc2e7c21293af0865`
**Branch:** `cursor/application-security-review-df00`
**Scan date:** 2026-06-03 (scheduled review)

Validated medium-or-higher findings with end-to-end attack paths.

## 1. [High] PBH nullifier replay when builder nullifier-spend transaction fails

- **Location:** `crates/builder/src/execution_context.rs`
- **Attacker:** User with previously valid PBH proof
- **Controlled input:** Resubmitted PBH bundle with same nullifier hash
- **Attack path:** Mempool skips on-chain nullifier check; `spendNullifierHashes` failure continues build leaving nullifier unspent.
- **Impact:** Repeated PBH priority inclusion from single World ID proof.
- **Remediation:** Abort bundle build when nullifier spend transaction fails; verify on-chain spend before inclusion.
