# Application Security Review

**Commit:** `38d53f3c6efe3a7c86e19c9fc2e7c21293af0865`  
**Scan date:** 2026-06-10 (PST)

## Findings

### 1. [HIGH] PBH nullifier replay when builder nullifier-spend transaction fails

**Location:** `crates/builder/src/execution_context.rs`

| Field | Detail |
|-------|--------|
| Attacker | User with previously valid PBH proof |
| Controlled input | Resubmitted PBH bundle with same nullifier hash |
| Attack path | Mempool skips on-chain nullifier check; `spendNullifierHashes` failure continues build leaving nullifier unspent |
| Impact | Repeated PBH priority inclusion from single World ID proof |

**Remediation:** Treat nullifier-spend transaction failure as fatal; do not include the bundle when on-chain nullifier spend fails.
