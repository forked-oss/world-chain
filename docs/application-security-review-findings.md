# Application Security Review Findings

**Scanned commit:** `38d53f3c6efe3a7c86e19c9fc2e7c21293af0865`
**Review date:** 2026-06-01 (scheduled automation)

Validated medium, high, and critical issues with end-to-end attack paths.

## PBH nullifier replay when builder nullifier-spend transaction fails

- **Severity:** high
- **Location:** `crates/builder/src/execution_context.rs`
- **Attacker:** User with valid PBH proof
- **Controlled input:** Resubmitted bundle same nullifier
- **Attack path:** Mempool skips on-chain check; spend failure continues build
- **Impact:** Repeated priority inclusion

