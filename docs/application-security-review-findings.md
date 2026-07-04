# Application Security Review Findings

Repository: [world-chain](https://github.com/forked-oss/world-chain)

Total active findings: 6

## PBH nullifier replay when builder nullifier-spend transaction fails

**Severity:** high

**Location:** crates/builder/src/execution_context.rs

**Attacker:** User with previously valid PBH proof

**Controlled input:** Resubmitted PBH bundle with same nullifier hash

**Attack path:** Mempool skips on-chain nullifier check; spendNullifierHashes failure continues build leaving nullifier unspent

**Impact:** Repeated PBH priority inclusion from single World ID proof

## Pre-authentication memory-amplification DoS in Flashblocks P2P: messages are fully RLP-decoded before signature verification

**Severity:** medium

**Location:** crates/p2p/src/protocol/connection.rs

**Attacker:** Any remote peer able to open the flblk RLPx sub-protocol connection without valid authorizer keys

**Controlled input:** Raw bytes of a FlashblocksP2PMsg::Authorized frame with unbounded nested Vec decodes

**Attack path:** FlashblocksConnection::poll_next decodes FlashblocksP2PMsg before authorized.verify; forged frames fail verify and continue loop enabling repeated large allocations up to MAX_FRAME 16 MiB per message

**Impact:** Remote pre-authentication memory and CPU denial of service against builder and flashblock-consuming nodes

## PBH bundle eviction amplification: replaying one userOp nullifier permanently evicts an entire victim bundle from the mempool

**Severity:** medium

**Location:** crates/builder/src/execution_context.rs

**Attacker:** Any user who can submit transactions to the sequencer RPC and observe the public mempool

**Controlled input:** PBH bundle reusing a single userOp and PBHPayload pair copied from a victim pending bundle with higher coinbase tip

**Attack path:** validate_pbh_bundle binds proofs only to userOp content not submitter; attacker higher-tip copy orders first; duplicate nullifier marks entire victim bundle invalid and pool.remove_transactions evicts it permanently

**Impact:** Cheap repeatable denial of service against PBH bundlers causing entire aggregated bundles to be dropped from mempool

## Unbounded PBH ZK proof validation DoS with no sender penalty

**Severity:** high

**Location:** crates/pool/src/tx.rs

**Attacker:** Any actor submitting transactions via eth_sendRawTransaction with knowledge of a valid World ID Merkle root

**Controlled input:** handleAggregatedOps bundles with valid roots and external nullifiers but cryptographically invalid proofs

**Attack path:** validate_pbh_bundle runs all proof validations in parallel with no early exit; is_bad_transaction always returns false so senders are never penalized and can resubmit indefinitely

**Impact:** Sustained CPU exhaustion of transaction pool validator starving legitimate validation

## PBH nullifier permanently spent when bundled UserOp execution fails

**Severity:** high

**Location:** crates/builder/src/execution_context.rs

**Attacker:** Any PBH bundle submitter whose transaction is selected for block building

**Controlled input:** PBH bundle passing mempool validation but failing during block execution

**Attack path:** spent_nullifier_hashes.insert runs before execute_transaction; failures continue without rollback then spend_nullifiers_tx marks nullifiers spent on-chain

**Impact:** Permanent PBH nullifier consumption without successful UserOp execution

## Unbounded callData on simulate_unsignedUserOp enables RPC memory DoS

**Severity:** medium

**Location:** crates/rpc/src/simulate.rs

**Attacker:** Any unauthenticated RPC client

**Controlled input:** Multi-megabyte callData on simulate_unsignedUserOp with only callGasLimit capped

**Attack path:** simulate_blocking clones call_data into TxEnv and holds BlockingTaskGuard until EVM simulation completes with no input size cap

**Impact:** Memory amplification and blocking-pool exhaustion affecting RPC availability
