# Application Security Review Findings

Scanned commit: `38d53f3c6efe3a7c86e19c9fc2e7c21293af0865`

## High: PBH nullifier replay when builder nullifier-spend transaction fails

- **Location:** `crates/builder/src/execution_context.rs`
- **Attacker:** User with previously valid PBH proof
- **Controlled input:** Resubmitted PBH bundle with same nullifier hash
- **Attack path:** Mempool skips on-chain nullifier check; spendNullifierHashes failure continues build leaving nullifier unspent
- **Impact:** Repeated PBH priority inclusion from single World ID proof
- **Remediation:** Reject bundles when nullifier spend transaction fails; verify on-chain nullifier state before inclusion

## Medium: Pre-authentication memory-amplification DoS in Flashblocks P2P: messages are fully RLP-decoded before signature verification

- **Location:** `crates/p2p/src/protocol/connection.rs`
- **Attacker:** Any remote peer able to open the flblk RLPx sub-protocol connection without valid authorizer keys
- **Controlled input:** Raw bytes of a FlashblocksP2PMsg::Authorized frame with unbounded nested Vec decodes
- **Attack path:** FlashblocksConnection::poll_next decodes FlashblocksP2PMsg before authorized.verify; forged frames fail verify and continue loop enabling repeated large allocations up to MAX_FRAME 16 MiB per message
- **Impact:** Remote pre-authentication memory and CPU denial of service against builder and flashblock-consuming nodes
- **Remediation:** Verify signatures or enforce decode size limits before full RLP expansion; close connection on verify failure

## Medium: PBH bundle eviction amplification: replaying one userOp nullifier permanently evicts an entire victim bundle from the mempool

- **Location:** `crates/builder/src/execution_context.rs`
- **Attacker:** Any user who can submit transactions to the sequencer RPC and observe the public mempool
- **Controlled input:** PBH bundle reusing a single userOp and PBHPayload pair copied from a victim pending bundle with higher coinbase tip
- **Attack path:** validate_pbh_bundle binds proofs only to userOp content not submitter; attacker higher-tip copy orders first; duplicate nullifier marks entire victim bundle invalid and pool.remove_transactions evicts it permanently
- **Impact:** Cheap repeatable denial of service against PBH bundlers causing entire aggregated bundles to be dropped from mempool
- **Remediation:** Bind PBH proofs to bundle submitter; evict only conflicting transactions not entire bundles
