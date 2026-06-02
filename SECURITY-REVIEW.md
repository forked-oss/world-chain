# Application Security Review — world-chain

**Scanned commit:** `38d53f3c6efe3a7c86e19c9fc2e7c21293af0865`
**Review date:** 2026-06-02

## Summary

**1** validated finding(s) at medium severity or above.

### 1. [HIGH] PBH nullifier replay when builder nullifier-spend transaction fails

**Location:** `crates/builder/src/execution_context.rs`

**Attacker:** User with previously valid PBH proof

**Controlled input:** Resubmitted PBH bundle with same nullifier hash

**Attack path:** Mempool skips on-chain nullifier check; spendNullifierHashes failure continues build leaving nullifier unspent

**Impact:** Repeated PBH priority inclusion from single World ID proof

**Remediation:** Apply input validation and authorization at the trust boundary; use parameterized APIs and post-resolution permission checks where applicable.
