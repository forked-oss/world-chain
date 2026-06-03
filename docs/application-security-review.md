# Application Security Review — world-chain

**Scan date:** 2026-06-02 (Pacific)
**Commit:** `38d53f3c6efe3a7c86e19c9fc2e7c21293af0865`
**Branch:** `cursor/application-security-review-126f`

Validated medium, high, and critical findings with end-to-end attack paths.
This document is for maintainer tracking; follow each project's security disclosure process before public discussion.

## 1. [HIGH] PBH nullifier replay when builder nullifier-spend transaction fails

- **Location:** `crates/builder/src/execution_context.rs`
- **Impact:** Repeated PBH priority inclusion from single World ID proof

## Remediation priorities

Address high-severity items first. Each finding should be verified on the scanned commit before patch design.
