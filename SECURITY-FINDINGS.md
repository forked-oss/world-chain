# Application Security Review — world-chain

**Scan commit:** `38d53f3c6efe3a7c86e19c9fc2e7c21293af0865`  
**Review date:** 2026-07-03 (PST)

No new findings this scan.

## Active findings inventory

| Severity | Location | Title |
|----------|----------|-------|
| high | crates/builder/src/execution_context.rs | PBH nullifier replay when builder nullifier-spend transaction fails |
| medium | crates/p2p/src/protocol/connection.rs | Pre-authentication memory-amplification DoS in Flashblocks P2P: messages are fully RLP-decoded before signature verification |
| medium | crates/builder/src/execution_context.rs | PBH bundle eviction amplification: replaying one userOp nullifier permanently evicts an entire victim bundle from the mempool |
| high | crates/pool/src/tx.rs | Unbounded PBH ZK proof validation DoS with no sender penalty |
| high | crates/builder/src/execution_context.rs | PBH nullifier permanently spent when bundled UserOp execution fails |
| medium | crates/rpc/src/simulate.rs | Unbounded callData on simulate_unsignedUserOp enables RPC memory DoS |

Findings tracked in automation memory (`world-chain---flagged-vulnerabilities.json`).
