# Nervos Builder Track — Monthly Report (November 2026)

**Name:** Ekene Nwobodo
**Focus:** Testnet Security Closure, Wallet-Aware Funding, and Escrow Lifecycle UX
**Reporting Period:** 01-11-2026 to 26-11-2026

---

## Overview

November focused on turning the hardened escrow MVP into a product that can complete and communicate a real testnet lifecycle reliably.

The first part of the month closed two remaining security gaps from the project review: dispute metadata is now bound to the exact canonical escrow action, and the transaction is validated again after wallet fee completion. The second part moved into real-wallet product testing and addressed the issues found there, including wallet capacity visibility, insufficient-funding checks, wallet authentication persistence, state continuity during indexer lag, transaction evidence, and stable background synchronization.

The create, deliver, and complete happy path has now been exercised successfully with the buyer and seller roles. The remaining work is to record its transaction evidence in the acceptance document and complete the cancellation, refund, dispute, and resolution paths.

---

## Repositories

- Escrow Frontend / Product Shell
  https://github.com/kayceeDev/ckb-escrow-studio

- Escrow Contract (Rust / CKB Script)
  https://github.com/kayceeDev/ckb-escrow

---

## Commit Grouping

### Frontend, Indexer, and Transaction Builder Repository

| Commit | Date | Milestone |
| --- | --- | --- |
| `14ba6e1` | 24-11-2026 | Bind dispute metadata to finalized canonical escrow actions |
| `25a38c2` | 24-11-2026 | Validate the final fee-completed escrow transaction before signing |
| `2f6a3a6` | 24-11-2026 | Record reviewed testnet hardening and remaining release gates |
| `15f06ff` | 25-11-2026 | Show wallet balance and validate escrow terms |
| `f54181f` | 25-11-2026 | Validate spendable funding capacity before escrow creation |
| `c21a0de` | 25-11-2026 | Preserve escrow lifecycle continuity across polling and refreshes |
| `61c6009` | 25-11-2026 | Stabilize transaction and indexer feedback without replacing the page |

### Contract Repository

No new contract code was required during this reporting period.

The deployed testnet contract remains based on the previously reviewed payout fix and reproducible build:

- `bbace18` validates the recipient's net capacity gain during terminal settlement.
- `d5cfee1` records the reproducible release and debug binary checksums.

---

## What I Built

### 1. Canonical Dispute and Resolution Verification

Dispute metadata can no longer become confirmed only because a submitted transaction exists or appears committed.

The indexer and dispute coordinator now require the finalized canonical event to match:

- the expected escrow input
- the action witness at that exact input index
- the submitted transaction hash
- the expected dispute or resolution action

Pending metadata is promoted only after the finalized scanner observes the matching canonical action. If a reorganization removes that action, the metadata becomes orphaned while participant evidence remains available.

This closes the gap where an unrelated witness or non-final transaction could be used to support dispute metadata.

---

### 2. Final Transaction Validation Before Signing

The escrow transaction builder already performed preflight checks before fee completion. November added a second validation pass over the final transaction produced after wallet fee completion.

The final validation checks:

- the required deployment CellDep
- the exact live escrow input
- the action witness at the escrow input index
- the intended recipient lock
- the recipient's net capacity gain
- the expected escrow transition

This matters because wallet fee completion can add inputs and outputs. The application now validates the transaction the user will actually sign, rather than relying only on the earlier transaction shape.

---

### 3. Wallet Balance and Escrow-Term Validation

The connected-wallet interface now exposes the CKB balance in desktop and mobile navigation.

The create flow also shows available capacity and validates the proposed escrow terms before submission. It checks:

- escrow amount
- duration and deadline
- buyer, seller, and arbitrator identities
- available wallet capacity
- estimated occupied capacity and transaction fee reserve

Submission is blocked with a clear explanation when the wallet cannot safely fund the escrow.

The balance refreshes with wallet and network changes and after transaction activity. It is queried from the selected CKB network rather than stored in PostgreSQL.

---

### 4. Spendable Capacity Checks

CKB capacity is held in cells, so a displayed wallet total is not automatically equal to the amount available for a new escrow.

The funding check now accounts for the capacity required by:

- the escrow amount
- the occupied escrow cell
- change output capacity
- an estimated transaction fee reserve

This prevents a user from reaching wallet signing with terms that the available cells cannot fund.

---

### 5. Escrow Lifecycle Continuity

Real-wallet testing exposed an intermittent state gap after the seller marked an escrow delivered. The old live cell disappeared before the indexer published the replacement state, causing the detail page to temporarily show an escrow-not-found message.

The detail flow now preserves the last confirmed escrow view while synchronization continues. It also:

- recognizes replacement outpoints during polling
- retains transaction evidence and explorer links
- restores wallet authorization state after a browser refresh
- disables actions when the displayed state is ahead of the canonical indexed state
- redirects to an indexed receipt only after terminal settlement is confirmed

This removes the misleading disappearance of an escrow during a valid state transition.

---

### 6. Stable Background Transaction Feedback

Indexer verification no longer replaces the escrow page with a loading or not-found screen.

The page remains mounted and shows a persistent transaction status banner with these stages:

1. awaiting wallet signature
2. submitted to CKB
3. committed on CKB
4. being verified by the indexer
5. confirmed or failed

The banner includes the full transaction hash and an explorer link. A completion notification appears when the indexed state matches the submitted transaction.

The lifecycle reducer is monotonic, so late polling results cannot move a confirmed transaction back into a pending or failed state. A submitted chain transaction also remains identified as submitted if a later metadata request fails.

---

## Verification

The 24 November security-hardening gate completed:

- 123 frontend and shared-package tests
- frontend monorepo type checks
- Next.js production build
- 26 contract unit tests
- 7 CKB-VM integration tests
- reproducible Docker build and checksum verification

The final 25 November product-feedback milestone completed:

- 85 focused frontend tests across 14 test files
- frontend TypeScript validation
- Next.js optimized production build
- transaction lifecycle regression coverage
- polling, continuity, wallet workspace, and transaction-evidence coverage

The different test totals represent different suite scopes rather than a reduction in coverage: the earlier gate covered the complete monorepo and contract, while the later run targeted the frontend workspace changed by the product milestone.

Manual testnet progress:

- create, deliver, and complete happy path passed for buyer and seller
- state transitions no longer require a manual page refresh
- indexer verification retains the escrow detail interface
- submitted transaction hashes and explorer access are visible in the interface

The transaction hashes from the manual happy path still need to be copied into the public acceptance record.

---

## Key Learnings

### 1. A Live-Cell Gap Is Not an Escrow Failure

During a state transition, the consumed cell can disappear before its replacement is indexed. The interface must preserve the last trustworthy state and communicate synchronization instead of claiming the escrow is missing.

### 2. Wallet Balance Needs Product Context

A raw CKB balance is useful but insufficient. The create flow must explain how much capacity remains after occupied-cell requirements, change capacity, and fees.

### 3. Validation Must Cover the Transaction That Is Signed

Preflight checks before fee completion are necessary, but the final wallet-adjusted transaction is the actual security boundary.

### 4. Transaction Feedback Should Be Event-Like, Not Page-Level

Background chain and indexer work should update a stable interface. Persistent status, explorer evidence, and a completion notification are clearer than repeatedly replacing the page.

### 5. Manual Success Still Needs Recorded Evidence

A passed wallet flow is important progress, but a public release gate also needs transaction hashes, explorer links, wallet roles, and repeatable acceptance notes.

---

## Current State

The escrow MVP now has:

- contract-level net payout validation
- finalized canonical dispute and resolution verification
- final fee-completed transaction validation
- persistent signed dispute authorization
- reorganization-safe indexed history and evidence reconciliation
- production PostgreSQL fail-closed behavior
- wallet balance and spendable-capacity guidance
- wallet authentication continuity across refreshes
- stable transaction and indexer feedback
- a successfully exercised create, deliver, and complete testnet path

Still pending before public testnet promotion:

- record the completed happy-path transaction hashes in the acceptance document
- execute and record cancellation and refund flows
- execute and record dispute resolution to both buyer and seller
- verify reconnect and history behavior for all three roles in fresh browser sessions
- run a deployed checkpoint-mismatch recovery drill
- obtain independent review of the latest hardening commits

Mainnet remains disabled.

---

## Next Steps

- finish the remaining real-wallet acceptance matrix
- record transaction hashes, wallet types, and explorer links
- run the deployed indexer recovery drill and capture its result
- request an external review of the November security commits
- invite a small public testnet pilot after the release gate passes
- use these results as the baseline for the next CKB funding proposal

---

## Reflection

November moved the project from infrastructure hardening into observable product reliability.

The most important improvement was not another escrow action. It was making every action honest and understandable across the wallet, CKB transaction pool, canonical chain, indexer, and user interface.

The happy path now works as a continuous product journey. The next phase is to prove the remaining branches, collect review evidence, and prepare the escrow for a limited public testnet pilot.
