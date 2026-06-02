# Application Security Review — world-chain

Scanned commit: `38d53f3c6efe3a7c86e19c9fc2e7c21293af0865`
Detected: 2026-06-02T05:08:41-07:00

Validated medium, high, and critical findings with end-to-end attack paths.

## 1. [HIGH] PBH nullifier replay when builder nullifier-spend transaction fails

**Location:** `crates/builder/src/execution_context.rs`

**Attacker:** User with previously valid PBH proof

**Controlled input:** Resubmitted PBH bundle with same nullifier hash

**Attack path:** Mempool skips on-chain nullifier check; spendNullifierHashes failure continues build leaving nullifier unspent

**Impact:** Repeated PBH priority inclusion from single World ID proof
