# Application Security Review

**Branch:** `cursor/application-security-review-8f44`  
**Commit:** `38d53f3c6efe3a7c86e19c9fc2e7c21293af0865`  
**Reviewed:** 2026-06-01

## Findings

### [HIGH] PBH nullifier replay when builder nullifier-spend transaction fails

| Field | Detail |
|-------|--------|
| **Location** | `crates/builder/src/execution_context.rs` |
| **Attacker** | User who previously obtained a valid PBH proof for a given identity and external nullifier |
| **Controlled input** | Previously used PBH bundle resubmitted via `eth_sendRawTransaction` |
| **Attack path** | Mempool validates the semaphore proof cryptographically but does not read on-chain `nullifierHashes`. Builder includes the bundle; if `spendNullifierHashes` fails (e.g. builder EOA lacks gas), execution continues and the nullifier remains unspent on-chain. Attacker resubmits the identical bundle and gains repeated PBH priority inclusion. |
| **Impact** | Breaks PBH anti-replay; users multiply priority benefits from a single World ID proof. |
| **Remediation** | Make nullifier consumption atomic with verification in `handleAggregatedOps`; fail block build when spend fails; add mempool checks against on-chain `nullifierHashes`. |
