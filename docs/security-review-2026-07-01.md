# Security Review — 2026-07-01

Commit scanned: `38d53f3c6efe3a7c86e19c9fc2e7c21293af0865`

**Findings:** 4 (no new findings in this scan)

## All tracked findings

- **High:** PBH nullifier replay when builder nullifier-spend transaction fails
- **Medium:** Pre-authentication memory-amplification DoS in Flashblocks P2P: messages are fully RLP-decoded before signature verification
- **High:** PBH bundle eviction amplification: replaying one userOp nullifier permanently evicts an entire victim bundle from the mempool
- **High:** Unbounded PBH ZK proof validation DoS with no sender penalty
