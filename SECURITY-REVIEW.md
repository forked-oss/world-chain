# World Chain Security Review

Commit: `38d53f3c6efe3a7c86e19c9fc2e7c21293af0865`

## New findings (2026-07-01)

### High: PBH nullifier permanently spent when bundled UserOp execution fails

- **Location:** `crates/builder/src/execution_context.rs`
- **Attacker:** Any PBH bundle submitter whose transaction is selected for block building
- **Controlled input:** PBH bundle that passes mempool validation but fails during block execution (nonce conflict, inner UserOp revert, gas limits)
- **Attack path:** `spent_nullifier_hashes.insert()` runs before `execute_transaction()`. On execution failure the loop `continue`s without removing inserted nullifiers. `spend_nullifiers_tx()` then marks them spent on-chain even though the UserOp never succeeded.
- **Impact:** Permanent consumption of a monthly PBH nullifier slot without successful UserOp execution. Distinct from the known replay-when-spend-tx-fails issue.
- **Remediation:** Only add nullifiers to the spend set after successful UserOp execution, or roll back on failure.

### Medium: Unbounded callData on simulate_unsignedUserOp enables RPC memory DoS

- **Location:** `crates/rpc/src/simulate.rs`
- **Attacker:** Any unauthenticated RPC client
- **Controlled input:** Multi-megabyte `callData` on `simulate_unsignedUserOp` (only `callGasLimit` is capped)
- **Attack path:** Request clones `call_data` into `TxEnv` and acquires a `BlockingTaskGuard` permit. Rayon worker holds the permit until simulation completes while allocating EVM memory proportional to input size.
- **Impact:** Memory amplification and blocking-pool exhaustion affecting RPC availability.
- **Remediation:** Enforce a maximum `callData` byte length before spawning blocking work.

## Previously reported findings

| Severity | Title |
|----------|-------|
| High | PBH nullifier replay when builder nullifier-spend transaction fails |
| Medium | Pre-authentication memory-amplification DoS in Flashblocks P2P |
| Medium | PBH bundle eviction amplification |
| High | Unbounded PBH ZK proof validation DoS with no sender penalty |
