# [DIS] CKB Escrow — Public Testnet Validation and Production Readiness

## Summary

I am requesting community feedback on a proposed **USD 6,000, eight-week grant** to move CKB Escrow from a hardened testnet MVP to an independently reviewed public-testnet release candidate.

The proposed schedule is **11 January to 7 March 2027**. The work is divided into four evidence-gated milestones covering complete lifecycle acceptance, a scoped independent review, a moderated testnet pilot, and release documentation.

This discussion does **not** request approval for mainnet deployment. Mainnet remains explicitly out of scope.

**Applicant:** Ekene Nwobodo
**Requested amount:** USD 6,000, paid in CKB through defined tranches
**ETA:** 8 weeks
**Target schedule:** 11 January–7 March 2027
**CKB funding address:** To be added before the proposal proceeds to a formal vote

## What Is CKB Escrow?

CKB Escrow is a non-custodial escrow application for buyers, sellers, and arbitrators.

A buyer creates an escrow by locking CKB capacity in a cell controlled by the escrow lock script. The seller can mark delivery. The buyer can complete settlement or open a dispute. An arbitrator can resolve a disputed escrow to the buyer or seller. Cancellation and deadline-based refund provide additional contract-governed exits.

The contract controls funds and allowed transitions. The product and indexer provide wallet interaction, searchable history, dispute evidence, canonical transaction verification, and recovery across browsers and devices. No frontend or database state has authority to move escrow funds.

## Current Status

The current testnet implementation includes:

- a deployed escrow lock script
- buyer, seller, and arbitrator workflows
- contract-level recipient net-payout validation
- pre-sign and final wallet-adjusted transaction validation
- persistent signed authorization for dispute metadata
- finalized canonical event indexing
- atomic reorganization recovery
- orphaned dispute and resolution reconciliation
- PostgreSQL-backed history and authorization state
- wallet balance and spendable-capacity checks
- transaction hashes, explorer access, and stable indexer feedback

The create, deliver, and complete happy path has been exercised successfully with buyer and seller roles. The remaining lifecycle branches and recovery drill are intentionally part of the proposed acceptance milestone and will be published with transaction evidence.

The latest complete security gate recorded:

- 123 frontend and shared-package tests
- 26 contract unit tests
- 7 CKB-VM integration tests
- frontend and monorepo type checks
- Next.js production build
- reproducible contract build and checksum verification

Hosted testnet product: https://ckb-escrow-studio-frontend.vercel.app/

### Current Product Screens

![CKB Escrow testnet workspace](https://raw.githubusercontent.com/kayceeDev/ckbuilders-weekly-report/main/funding-proposal-2026/assets/product-home.png)

![Guided CKB escrow creation](https://raw.githubusercontent.com/kayceeDev/ckbuilders-weekly-report/main/funding-proposal-2026/assets/create-escrow.png)

![Participant escrow ledger](https://raw.githubusercontent.com/kayceeDev/ckbuilders-weekly-report/main/funding-proposal-2026/assets/escrow-ledger.png)

The screenshots show the public product without a connected wallet. Connected-role transaction evidence will remain in the acceptance record rather than being implied by static product images.

## Why This Phase?

The main gap is no longer basic implementation. It is public release evidence.

Before broader promotion, the project should prove that:

- every lifecycle branch works with real wallets
- submitted actions have reproducible explorer evidence
- buyer, seller, and arbitrator history survives fresh sessions
- deployed indexer recovery works under a forced checkpoint mismatch
- independent review does not identify an unresolved critical or high-severity issue
- users outside the implementation loop can complete and understand the workflow

In July 2026, CKBuilders coordinator Neon connected a wallet to the early hosted application and recommended preparing the escrow project for onward funding through the Community Fund DAO or Spark. I treat that as useful direction, not as endorsement or funding approval.

Since then, the project has added the backend, indexer, persistent authorization, recovery, and transaction-safety work that the early MVP lacked.

## Target Users

The initial user groups are:

- remote buyers and sellers using delivery-based settlement
- CKB contributors and small teams coordinating paid work
- ecosystem marketplaces needing a non-custodial settlement primitive
- arbitrators needing an evidence trail linked to canonical transactions

The proposed pilot is intended to test this product-market-fit hypothesis. I do not want to make unsupported adoption claims before participants outside the implementation loop have used the complete flow.

## Application Design

### On-Chain

CKB Cells and the escrow lock script control:

- escrow capacity
- participant lock identities
- allowed state transitions
- deadlines
- terminal recipient and net-payout requirements

### Off-Chain

CCC, the product frontend, and the PostgreSQL-backed indexer provide:

- wallet and signer interaction
- transaction construction and final validation
- active and terminal escrow discovery
- canonical timelines and receipts
- signed dispute evidence metadata
- transaction, indexer, and recovery status

Sensitive metadata operations fail closed when persistent storage is unavailable. A submitted transaction hash is not treated as canonical confirmation until the finalized scanner observes the matching escrow action.

The product and contract repositories will be released under the MIT License before the proposal proceeds to a formal vote.

## Proposed Milestones

| Milestone | Dates | Deliverables | Budget |
| --- | --- | --- | ---: |
| 1. Testnet acceptance and recovery evidence | 11–24 January | Five lifecycle scenarios, reconnect checks, explorer evidence, deployed recovery drill | USD 1,500 |
| 2. Independent review and remediation | 25 January–7 February | 20-hour scoped review, finding register, fixes, regression gate | USD 2,000 |
| 3. Moderated public-testnet pilot | 8–21 February | At least five external sessions, issue classification, UX fixes, pilot report | USD 1,500 |
| 4. Release candidate and handoff | 22 February–7 March | Reviewed deployment, user guide, operator runbook, release and funding reports | USD 1,000 |
| **Total** | **8 weeks** | | **USD 6,000** |

Pilot work will not begin while an accepted critical or high-severity review finding remains unresolved.

The independent review is a focused code and architecture review of the highest-risk boundaries. It is not presented as a comprehensive formal audit. If the reviewer recommends a broader audit, that will remain a separate mainnet gate.

## Budget Estimate

| Work | Estimate | Rate | Amount |
| --- | ---: | ---: | ---: |
| Engineering and remediation | 140 hours | USD 25/hour | USD 3,500 |
| Pilot and quality assurance | 30 hours | USD 25/hour | USD 750 |
| Documentation and reporting | 20 hours | USD 25/hour | USD 500 |
| Independent scoped reviewer | 20 hours | USD 50/hour | USD 1,000 |
| Testnet infrastructure | Fixed allowance | N/A | USD 250 |
| **Total** | **210 hours plus infrastructure** | | **USD 6,000** |

The applicant commitment is 190 hours, averaging approximately 24 hours per week.

## Requested Payment Schedule

To avoid ambiguity about prospective funding versus reimbursement, I propose:

| Trigger | Amount |
| --- | ---: |
| Approval and project commencement | USD 1,500 |
| Milestone 1 accepted | USD 2,000 |
| Milestone 2 accepted | USD 1,500 |
| Milestone 3 accepted | USD 500 |
| Milestone 4 accepted | USD 500 |
| **Total** | **USD 6,000** |

Each tranche would be paid in CKB using a conversion source and timestamp agreed with the funding program.

## Success Criteria

- 5 of 5 lifecycle scenarios have public testnet evidence
- all 3 participant roles pass fresh-session recovery checks
- the deployed indexer recovery drill succeeds
- the independent review is published or summarized publicly
- no accepted critical or high-severity finding remains unresolved
- at least 5 moderated external pilot sessions are recorded
- all release test and build gates pass
- the release candidate, user guide, operator runbook, and final report are public

## Sustainability and Maintenance

The current testnet product does not charge a protocol fee. During the pilot, I will test whether users prefer a transparent per-escrow application fee, a capped percentage fee, or hosted integration support. This grant does not include an unreviewed fee-bearing contract change.

The grant includes a three-month stabilization commitment after final delivery. During that period I will address critical and high-severity defects in the funded scope, review GitHub issues within five business days, and maintain compatibility with relevant patch releases where no architectural migration is required.

## Out of Scope

- mainnet launch
- stablecoin or multi-token escrow
- mobile-native applications
- marketplace governance
- unrelated visual redesign
- a comprehensive formal audit
- long-term operations beyond the stabilization period

## Main Risks

| Risk | Mitigation |
| --- | --- |
| External review delay | Schedule and identify the reviewer before final voting |
| High-severity finding | Pause the pilot, remediate, add regression tests, and rerun the release gate |
| RPC or testnet instability | Preserve evidence, distinguish infrastructure failures, and use configured fallbacks |
| Indexer lag | Retain the last confirmed UI state and require canonical indexed confirmation |
| Low pilot participation | Schedule moderated sessions before the pilot window |
| Scope expansion | Apply the explicit exclusions and defer new features |

## Questions for the Community

I would especially value feedback on:

1. Are the proposed target users and pilot scope appropriate for validating demand?
2. Is a USD 6,000 request proportionate to the evidence and remaining work?
3. Is the 20-hour independent-review scope sufficient for this testnet phase?
4. Are the milestone acceptance criteria clear enough for community verification?
5. Which sustainability model would be least disruptive for an escrow product?

## Links

- Demo: https://ckb-escrow-studio-frontend.vercel.app/
- Product, transaction builder, and indexer: https://github.com/kayceeDev/ckb-escrow-studio
- Contract: https://github.com/kayceeDev/ckb-escrow
- Testnet acceptance record: https://github.com/kayceeDev/ckb-escrow-studio/blob/main/docs/testnet-acceptance.md
- Review response: https://github.com/kayceeDev/ckb-escrow-studio/blob/main/docs/review-response.md
- Builder reports: https://github.com/kayceeDev/ckbuilders-weekly-report

Thank you for reviewing this discussion draft. I welcome criticism of the scope, evidence, budget, payment timing, and release gates before converting it into a formal funding request.
