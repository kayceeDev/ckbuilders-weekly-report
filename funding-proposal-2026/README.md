# [DIS] CKB Escrow — Public Testnet Validation and Production Readiness

**Applicant:** Ekene Nwobodo
**Project:** CKB Escrow
**Funding Program:** CKB Community Fund DAO
**Requested Funding:** USD 6,000
**ETA to Completion:** 8 weeks
**Proposed Schedule:** 11 January 2027 to 7 March 2027
**CKB Funding Address:** To be supplied before submission
**Status:** Draft for review

---

## Summary

CKB Escrow is a non-custodial escrow application built on Nervos CKB. Funds and state transitions are controlled by a CKB lock script, while the product layer provides wallet interaction, indexed history, dispute evidence, and role-aware workflows for buyers, sellers, and arbitrators.

The MVP has completed its core implementation and security-hardening phase. The contract validates terminal payouts using recipient net capacity gain. The application validates the final wallet-adjusted transaction before signing, uses persistent signed authorization for dispute metadata, reconstructs canonical escrow history, and preserves user context while CKB and the indexer synchronize.

The create, deliver, and complete testnet path has been exercised successfully. The next responsible step is not a mainnet launch or a large feature expansion. It is a focused public-testnet readiness phase that completes every lifecycle branch, obtains independent review, validates operational recovery, and runs a limited pilot with recorded evidence.

This proposal requests **USD 6,000 over 8 weeks** to deliver that phase through four independently verifiable milestones.

---

## Project Introduction

### Problem

An escrow application cannot be considered ready because its happy path works once.

Users need confidence that:

- funds can only move according to the contract rules
- buyer, seller, and arbitrator actions are authorized correctly
- completed and disputed escrows remain discoverable across browsers and devices
- wallet fee completion cannot alter the intended settlement unnoticed
- temporary indexer lag does not make an escrow appear lost
- chain reorganizations do not leave false dispute or resolution records
- every submitted action has a transaction hash, explorer link, and recoverable receipt

The project has implemented the mechanisms required to address these concerns. The remaining gap is release evidence: complete lifecycle validation, external review, deployed recovery proof, and structured use by participants outside the implementation loop.

### Target Users and Product-Market Fit

The initial target users are:

- remote buyers and sellers who need milestone or delivery-based settlement
- CKB community contributors and small teams coordinating paid work
- ecosystem marketplaces that need a non-custodial settlement primitive
- arbitrators who need an evidence trail tied to canonical on-chain actions

The immediate product question is not whether escrow is theoretically useful. It is whether a CKB-native escrow can make funding, delivery, dispute, and receipt states understandable enough for real participants to complete them safely.

The moderated pilot in this proposal will test that demand and workflow directly. It will collect completion rates, failure points, and participant feedback before any mainnet or broader-market claim is made.

### Why Now

CKBuilders support is fixed-term and is intended to help builders reach onward ecosystem funding. In July 2026, after connecting a wallet to the early hosted application, CKBuilders coordinator Neon recommended preparing CKB Escrow for onward funding through the Community Fund DAO or Spark and gathering broader community feedback.

That guidance is useful context, not a funding approval or technical endorsement. Since then, the project has added the backend, indexer, authorization, recovery, and transaction-safety work that the early MVP still lacked.

The project is now at the point where another feature-heavy build phase would be premature. The highest-value work is to complete release evidence, independent review, and structured public-testnet validation while the implementation and review history are current.

---

## Team and Roles

### Ekene Nwobodo — Lead Developer and Product Owner

Responsibilities for this phase:

- contract integration and transaction safety
- frontend and wallet workflows
- indexer and PostgreSQL operations
- acceptance testing and remediation
- pilot coordination, documentation, and reporting

Ekene has taken CKB Escrow from Cell Model and script experiments through contract implementation, CCC wallet integration, indexed history, persistent dispute authorization, reorganization recovery, reproducible deployment, and real-wallet product testing. The work is documented through public source commits and CKBuilders reports.

Before submission, this section will be expanded with a concise professional biography, relevant prior engineering experience, GitHub profile, and preferred contact details.

### Independent Reviewer — To Be Named

An independent reviewer with CKB or UTXO transaction experience will assess the contract integration, transaction construction, authorization boundary, and indexer recovery. The reviewer will not approve their own remediation work.

---

## Current Status

CKB Escrow exercises several parts of the Nervos application stack together:

- CKB lock-script validation
- the Cell Model and live-cell transitions
- CCC wallet and signer integration
- fee-completed transaction verification
- canonical event indexing
- PostgreSQL-backed serverless persistence
- cross-role transaction workflows

A completed testnet release will provide a concrete reference for building stateful CKB products whose user experience must remain consistent across wallet signing, chain confirmation, indexing, and recovery.

The current implementation includes:

- a deployed CKB testnet escrow contract
- contract-level net payout validation
- reproducible release and debug binaries
- buyer, seller, and arbitrator transaction flows
- persistent nonce-based dispute authorization
- CKB, EVM, and BTC signer identity verification for supported metadata actions
- finalized canonical indexer checkpoints
- atomic reorganization recovery
- orphaned dispute and resolution reconciliation
- PostgreSQL-backed production persistence with fail-closed behavior
- pre-sign and final transaction validation
- wallet balance and spendable-capacity checks
- stable background transaction and indexer feedback
- automated contract, CKB-VM, indexer, API, and frontend tests

Current evidence and development history:

- hosted product: https://ckb-escrow-studio-frontend.vercel.app/
- Neon connected a wallet to the early hosted version in July 2026 and advised requesting technical review
- the project was developed through CKBuilders and was also submitted during the 2026 hackathon period
- the core payout vulnerability identified in technical review was fixed with regression coverage
- the create, deliver, and complete testnet happy path has been exercised by the buyer and seller roles
- 123 frontend and shared-package tests, 26 contract unit tests, and 7 CKB-VM integration tests passed at the latest complete security gate
- the hosted demo was verified reachable on 26 November 2026

The coordinator conversation demonstrates that onward-funding preparation was encouraged. It is not represented as formal endorsement, approval, or evidence that the current release has been independently reviewed.

Public repositories:

- Product, transaction builder, and indexer: https://github.com/kayceeDev/ckb-escrow-studio
- Contract: https://github.com/kayceeDev/ckb-escrow
- Builder reports: https://github.com/kayceeDev/ckbuilders-weekly-report

### Current Product Screens

Hosted testnet workspace and role-aware navigation:

![CKB Escrow testnet workspace](./assets/product-home.png)

Guided escrow creation and funding checklist:

![CKB Escrow creation flow](./assets/create-escrow.png)

Participant-scoped active and historical ledger:

![CKB Escrow participant ledger](./assets/escrow-ledger.png)

These screenshots show the publicly reachable product without a connected wallet. Transaction hashes and connected-role evidence are recorded separately in the acceptance matrix.

---

## Application Design

### Functional Overview

1. A buyer connects a wallet and creates an escrow with seller, arbitrator, amount, and deadline terms.
2. CKB capacity is locked in an escrow cell controlled by the deployed lock script.
3. The seller marks delivery, producing the next escrow state on-chain.
4. The buyer either completes settlement or opens a dispute.
5. When disputed, authorized participants attach evidence metadata to the canonical dispute transaction.
6. The arbitrator resolves the escrow to the buyer or seller according to the contract transition rules.
7. The indexer preserves active and terminal history so each role can recover receipts across browsers and devices.

Cancellation before delivery and refund after the deadline provide additional contract-governed exits.

### On-Chain and Off-Chain Responsibilities

On-chain CKB scripts control:

- escrow capacity
- participant lock identities
- allowed state transitions
- deadlines
- terminal recipient and net payout requirements

The off-chain product and indexer provide:

- wallet interaction and transaction construction
- final transaction validation after fee completion
- active and terminal escrow discovery
- canonical event timelines
- dispute evidence and authorization metadata
- user-facing transaction, indexer, and recovery status

No database or frontend state has authority to move escrow funds.

### Architecture and CKB Technologies

The application uses:

- CKB Cells for escrow state and capacity
- a custom CKB lock script for lifecycle validation
- CCC for wallet, signer, address, and transaction interaction
- finalized CKB RPC data for canonical transaction verification
- PostgreSQL for persistent indexed history, nonce state, and dispute metadata
- Next.js and Vercel for the product and server routes
- reproducible CKB contract builds and CKB-VM integration tests

### Design Rationale and Trade-Offs

The contract remains intentionally focused on funds and transition validity. Searchable history and rich evidence are kept off-chain because they need querying, larger metadata, and recovery behavior that do not belong in the lock script.

This creates an availability dependency on the product backend for convenient history and evidence access, but not for custody. PostgreSQL failures stop sensitive metadata operations instead of falling back to weaker process memory. Canonical event checks prevent the backend from treating a submitted hash as final chain truth.

### Fee Model and Sustainability

The current public-testnet product does not charge a protocol fee. This proposal will not add a fee-bearing contract change before acceptance and independent review are complete.

During the pilot, the project will test whether users prefer a transparent per-escrow application fee, a percentage fee with a cap, or hosted integration support for marketplaces. Any future fee must be shown before signing, remain separate from miner fees and occupied capacity, and be implemented through a separately reviewed contract and product milestone.

Near-term infrastructure costs are included in this grant. Long-term maintenance, mainnet operations, and a fee-model implementation are future funding or sustainability decisions, not hidden deliverables in this request.

---

## Key Benefits for CKB

This phase is expected to provide:

- a working CKB-native escrow release candidate with complete lifecycle evidence
- additional testnet transactions across creation, delivery, settlement, cancellation, refund, dispute, and resolution
- a public reference for validating wallet-adjusted CKB transactions before signing
- documented patterns for preserving consumed-cell history and reconciling off-chain metadata with canonical events
- an independently reviewed security and reliability record
- structured feedback from users outside the implementation loop
- reusable acceptance and operational guidance for other stateful CKB applications

The proposal does not predict large adoption from an eight-week validation grant. Its concrete ecosystem payoff is a reviewed, evidence-backed product baseline and a clearer answer about whether broader escrow investment is justified.

---

## Objectives

By the end of the 8-week phase, the project will:

1. complete and publish evidence for every testnet escrow lifecycle
2. prove deployed indexer recovery and cross-device history behavior
3. obtain independent security and reliability review
4. resolve all in-scope critical and high-severity findings
5. conduct a limited, moderated public-testnet pilot
6. publish a release candidate, operator runbook, and final funding report

---

## Scope

### Included

- create, deliver, complete, cancel, refund, dispute, and both resolution outcomes
- buyer, seller, and arbitrator reconnect and history recovery
- transaction-hash and explorer evidence
- deployed checkpoint-mismatch recovery drill
- independent review of the contract integration, transaction builder, dispute authorization, and indexer recovery
- fixes and regression tests for in-scope review findings
- operational status and failure reporting improvements discovered during testing
- limited public-testnet pilot and structured feedback
- release, user, and operator documentation

### Out-of-Scope and Future Funding Needs

- mainnet launch
- fiat payments or stablecoin support
- multi-token escrow
- DAO or marketplace governance
- mobile-native applications
- unrelated visual redesign
- new contract features that are not required to fix an accepted security finding

Any mainnet proposal should follow this phase and use its evidence as the release baseline.

---

## Milestone 1 — Complete Testnet Acceptance and Recovery Evidence

**Schedule:** 11–24 January 2027
**Budget:** USD 1,500

### Deliverables

- execute the five acceptance scenarios:
  - create, deliver, and complete
  - create and cancel
  - create and refund after deadline
  - deliver, dispute, and resolve to buyer
  - deliver, dispute, and resolve to seller
- record wallet roles, transaction hashes, explorer links, and results
- verify buyer, seller, and arbitrator reconnect behavior in fresh browser sessions
- verify terminal receipts after browser storage is cleared
- run a deployed checkpoint-hash mismatch drill
- record indexer recovery time, rebuilt checkpoint, storage mode, and final health status
- update the public testnet acceptance document

### Acceptance Criteria

- every lifecycle row contains reproducible transaction evidence
- all submitted hashes resolve on the CKB testnet explorer
- all three roles recover the correct active and historical records
- the deployed recovery drill completes without partial or missing canonical history
- automated type checks, tests, production build, contract tests, and CKB-VM tests pass
- any failure is documented and fixed before the milestone is marked complete

### Evidence

- updated acceptance matrix
- linked explorer transactions
- automated test output
- deployed indexer status before and after the recovery drill
- milestone report with known limitations

---

## Milestone 2 — Independent Review and Remediation

**Schedule:** 25 January–7 February 2027
**Budget:** USD 2,000

### Deliverables

- engage an independent reviewer for a 20-hour scoped review of the highest-risk boundaries
- review the deployed contract integration and reproducible artifact mapping
- review transaction construction, fee completion, final validation, and recipient payout checks
- review dispute authentication, replay protection, canonical action binding, and role enforcement
- review indexer finality, atomic recovery, and orphan reconciliation
- publish a finding register with severity, affected component, and resolution status
- implement in-scope remediation and regression tests

### Acceptance Criteria

- an independent review report is delivered
- every finding has a severity and disposition
- no accepted critical or high-severity issue remains unresolved
- fixes include regression coverage and pass the complete automated release gate
- unresolved medium or low findings have documented impact and follow-up ownership

### Evidence

- reviewer report or public review summary
- finding-to-commit remediation table
- test and build results
- updated threat and release notes

If a critical or high-severity issue cannot be resolved within the milestone, public pilot work pauses and the milestone remains incomplete rather than treating disclosure as completion.

This is a scoped independent code and architecture review, not a claim of a comprehensive formal security audit. Any need for a broader audit will be documented as a future mainnet gate.

---

## Milestone 3 — Limited Public-Testnet Pilot and UX Hardening

**Schedule:** 8–21 February 2027
**Budget:** USD 1,500

### Deliverables

- conduct at least five moderated testnet sessions with participants outside the implementation loop
- cover buyer, seller, and arbitrator perspectives across the sessions
- collect structured feedback on wallet connection, funding requirements, action status, explorer evidence, history, and recovery
- classify observed failures by wallet, RPC, chain, indexer, database, or product layer
- fix in-scope blockers and high-impact usability defects
- add focused regression tests for every corrected defect
- publish an anonymized pilot summary

### Acceptance Criteria

- at least five moderated sessions are recorded in the pilot log
- every session has a result, observed issue list, and disposition
- no unresolved issue blocks the core lifecycle flows
- failures identify the responsible system layer and provide a recovery path
- the automated release gate remains green after pilot fixes

### Evidence

- anonymized pilot matrix
- issue and resolution log
- linked fix commits and regression tests
- updated user-facing recovery guidance where required

If participant availability becomes limited, scheduled moderated sessions may use repeated role assignments, but the proposal will still require participants who were not involved in implementation.

---

## Milestone 4 — Public Testnet Release Candidate and Handoff

**Schedule:** 22 February–7 March 2027
**Budget:** USD 1,000

### Deliverables

- deploy the reviewed public-testnet release candidate
- publish a concise buyer, seller, and arbitrator walkthrough
- publish an operator runbook covering deployment configuration, PostgreSQL, scheduled indexing, recovery, and incident checks
- publish final deployment metadata and reproducible artifact verification
- publish known limitations and mainnet release gates
- publish the final funding report with milestone evidence and budget use

### Acceptance Criteria

- the public-testnet release candidate is reachable and uses the reviewed deployment metadata
- the complete automated release gate passes against the release commit
- the operator runbook contains recovery and fail-closed procedures
- all milestone evidence is linked from the final report
- mainnet remains disabled and is not implied to be approved by testnet completion

### Evidence

- release commit and deployment link
- final acceptance document
- user walkthrough and operator runbook
- reproducible build verification
- final funding report

---

## Timeline

| Dates | Primary Work | Completion Gate |
| --- | --- | --- |
| 11–17 January | Remaining lifecycle tests and evidence capture | Scenario transactions recorded |
| 18–24 January | Reconnect checks and deployed recovery drill | Milestone 1 evidence accepted |
| 25–31 January | Independent technical review | Findings classified |
| 1–7 February | Remediation and full regression gate | Milestone 2 evidence accepted |
| 8–14 February | Moderated pilot sessions | Pilot observations recorded |
| 15–21 February | UX fixes and regression coverage | Milestone 3 evidence accepted |
| 22–28 February | Release candidate and documentation | Release gate passes |
| 1–7 March | Handoff, final evidence, and report | Milestone 4 evidence accepted |

The milestones are sequential. Pilot work does not begin while an accepted critical or high-severity review finding remains open.

---

## Budget

### By Milestone

| Milestone | Amount |
| --- | ---: |
| Testnet acceptance and recovery evidence | USD 1,500 |
| Independent review and remediation | USD 2,000 |
| Limited pilot and UX hardening | USD 1,500 |
| Release candidate and handoff | USD 1,000 |
| **Total** | **USD 6,000** |

### By Cost Area

| Cost Area | Amount | Purpose |
| --- | ---: | --- |
| Engineering and remediation | USD 3,500 | Testing, fixes, regression coverage, and release work |
| Independent reviewer | USD 1,000 | External security and reliability review |
| Pilot and quality assurance | USD 750 | Moderated sessions, test coordination, and evidence capture |
| Documentation and reporting | USD 500 | User guide, operator runbook, and final report |
| Testnet infrastructure | USD 250 | Database, deployment, RPC, and operational test costs |
| **Total** | **USD 6,000** | |

### Bottom-Up Estimate

| Work | Estimate | Rate | Amount |
| --- | ---: | ---: | ---: |
| Applicant engineering and remediation | 140 hours | USD 25/hour | USD 3,500 |
| Applicant pilot and quality assurance | 30 hours | USD 25/hour | USD 750 |
| Applicant documentation and reporting | 20 hours | USD 25/hour | USD 500 |
| Independent scoped reviewer | 20 hours | USD 50/hour | USD 1,000 |
| Testnet infrastructure | Fixed allowance | N/A | USD 250 |
| **Total** | **210 hours plus infrastructure** | | **USD 6,000** |

The applicant commitment is 190 hours, averaging approximately 24 hours per week over the eight-week schedule. The reviewer allocation covers 20 focused hours and will be supported by a named reviewer or quotation before the proposal proceeds to a final vote.

### Requested Disbursement Schedule

To avoid ambiguity about whether milestone funding is prospective or reimbursed:

| Trigger | Amount | Purpose |
| --- | ---: | --- |
| Proposal approval and project commencement | USD 1,500 | Execute Milestone 1 and reserve the reviewer window |
| Milestone 1 accepted | USD 2,000 | Begin independent review and remediation |
| Milestone 2 accepted | USD 1,500 | Begin moderated pilot and UX hardening |
| Milestone 3 accepted | USD 500 | Begin release and handoff work |
| Milestone 4 accepted | USD 500 | Final delivery holdback |
| **Total** | **USD 6,000** | |

If payment is made in CKB rather than USD, the program and applicant should agree on the conversion source and timestamp before each tranche.

---

## Success Metrics

The phase succeeds when:

- 5 of 5 lifecycle scenarios have recorded testnet evidence
- 3 of 3 participant roles pass fresh-session reconnect checks
- 1 deployed indexer recovery drill completes successfully
- 1 independent review is completed
- 0 accepted critical or high-severity findings remain unresolved
- at least 5 moderated external pilot sessions are completed
- 100% of pilot-blocking defects are resolved or have an explicit release-blocking disposition
- the final contract, CKB-VM, indexer, API, and frontend release gates pass
- the release candidate, runbook, and final report are public

---

## Technical Approach

The contract remains the source of truth for escrow funds and allowed transitions.

The product layer will continue to use:

- CCC for wallet and CKB transaction interaction
- final transaction validation after wallet fee completion
- canonical finalized events for indexed state
- PostgreSQL for persistent indexer, nonce, and dispute metadata
- atomic snapshot replacement for reorganization recovery
- explicit pending and orphaned states for metadata linked to chain actions
- stable transaction lifecycle feedback while confirmation and indexing proceed

No database or frontend state will be treated as authority for moving escrow funds.

---

## Risks and Mitigations

| Risk | Mitigation |
| --- | --- |
| External review starts late | Select and schedule the reviewer during Week 1; do not pass Milestone 2 without independent output |
| A high-severity issue is found | Pause the pilot, remediate, add regression coverage, and rerun the complete release gate |
| Testnet or RPC instability interrupts a scenario | Record the external failure, preserve transaction evidence, retry through a configured fallback, and distinguish infrastructure errors from product defects |
| Indexer lag creates inconsistent UI state | Retain the last confirmed view, show transaction status, and require canonical indexed confirmation |
| Pilot recruitment is slower than expected | Schedule moderated sessions in advance and allow participants to test multiple roles without using implementation contributors |
| Feature requests expand the phase | Apply the explicit exclusions and defer unrelated requests to a future roadmap |
| Work stops between milestones | Keep each milestone independently documented and deployable so another maintainer can resume from its evidence and runbook |

---

## Reporting and Transparency

Each milestone report will include:

- delivered scope
- acceptance-criteria status
- relevant commits
- automated verification results
- manual test evidence
- discovered issues and dispositions
- budget used for that milestone
- remaining risks

Progress will be reported through the public builder-report repository and linked source repositories. Security-sensitive details may be withheld temporarily until a fix is available, then disclosed through the remediation record.

---

## Sustainability After Funding

This phase is designed to leave the project in a maintainable state even if a later phase does not begin immediately.

The project will have:

- a complete testnet acceptance baseline
- a reviewed finding and remediation record
- repeatable release checks
- an operational recovery runbook
- documented deployment requirements
- structured pilot feedback for prioritizing future work

The next proposal, if justified by this evidence, can evaluate mainnet readiness, broader wallet compatibility, and additional asset support as separate decisions rather than silently expanding this grant.

The grant includes a three-month stabilization commitment after Milestone 4. During that period, the applicant will:

- address critical or high-severity defects in the funded release scope
- keep the documented testnet deployment operational within the stated infrastructure allowance where dependencies remain available
- review new GitHub issues within five business days
- maintain compatibility with relevant CCC, CKB node, and CKB SDK patch releases where no architectural migration is required
- publish any material incident and remediation status

New features, mainnet operations, major dependency migrations, and support beyond the three-month stabilization period are not included.

---

## Closing and Call to Action

Approve **USD 6,000 for an 8-week CKB Escrow Public Testnet Validation and Production Readiness phase**, paid against the four milestone evidence packages defined above.

This funding will not be represented as approval for mainnet deployment. Its purpose is to produce the technical, operational, and independent evidence needed to make that later decision responsibly.

Community feedback is particularly welcome on the target users, sustainability options, independent-review scope, and whether the proposed evidence is sufficient for a later mainnet-readiness discussion.

---

## Supporting Links

- Hosted testnet product: https://ckb-escrow-studio-frontend.vercel.app/
- Product, transaction builder, and indexer: https://github.com/kayceeDev/ckb-escrow-studio
- Contract: https://github.com/kayceeDev/ckb-escrow
- Testnet acceptance record: https://github.com/kayceeDev/ckb-escrow-studio/blob/main/docs/testnet-acceptance.md
- Technical review response: https://github.com/kayceeDev/ckb-escrow-studio/blob/main/docs/review-response.md
- Builder reports: https://github.com/kayceeDev/ckbuilders-weekly-report
- November 2026 report: https://github.com/kayceeDev/ckbuilders-weekly-report/tree/main/november-2026

---

## Submission Details to Complete

Before submission, add:

- funding program name and application link
- applicant biography, GitHub profile, and contact details
- CKB funding address and preferred payment method
- proposed start date
- named independent reviewer or reviewer-selection evidence
- screenshots or a short current-product walkthrough
- completed happy-path transaction hashes and explorer links
- Nervos Talk discussion link, after the draft is posted for feedback
- Chinese translation after the initial English proposal, as requested by the DAO template
- any program-specific legal, tax, or identity declarations
