# Application Security Review — world-chain

**Scanned commit:** `38d53f3c6efe3a7c86e19c9fc2e7c21293af0865`
**Review date:** 2026-06-11 (PST)

Validated medium, high, and critical findings with end-to-end attack paths.

## [HIGH] PBH nullifier replay when spend transaction fails

- **Location:** `crates/builder/src/execution_context.rs`
- **Attacker:** User with valid PBH proof
- **Controlled input:** Resubmitted bundle with same nullifier
- **Attack path:** Mempool skips on-chain check; spend failure leaves nullifier unspent
- **Impact:** Repeated priority inclusion
