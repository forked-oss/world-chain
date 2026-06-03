# Application Security Review

Commit: `38d53f3c6efe3a7c86e19c9fc2e7c21293af0865`  
Branch: `cursor/application-security-review-7b43`

## Findings

### 1. [High] PBH nullifier replay when builder nullifier-spend transaction fails

- **Location:** `crates/builder/src/execution_context.rs`
- **Attacker:** User with previously valid PBH proof
- **Controlled input:** Resubmitted PBH bundle with same nullifier hash
- **Attack path:** Mempool skips on-chain check; spendNullifierHashes failure continues build
- **Impact:** Repeated PBH priority from one proof
- **Remediation:** Abort build or mark nullifier spent on failure
