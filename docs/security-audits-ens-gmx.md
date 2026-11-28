# Security Auditing & Formal Verification Portfolio

**Auditor & Researcher:** Frederico Fernando Murino Nogueira  
**Scope:** Independent smart contract vulnerability research, invariant verification, Rust fuzzing Proofs of Concept, and formal cryptographic proofs (`Rust`, `Solidity`, `Lean 4`).

---

## 1. ENS v2 Hybrid Smart Accounts Security Review (`November 2026`)

- **Targets Reviewed:** `ensdomains/contracts-v2` (Branch `hca-audit` / PR `#409`) · `immunefi-team/audit-comp-ens`
- **Architecture:** ERC-7579 / ERC-4337 Hybrid Smart Accounts (`StandaloneSingleOwnerHCA.sol`, `HCAOwnerAndSessionValidator.sol`, `PermissionedResolver.sol`) and TypeScript client SDK.
- **5 Confirmed Findings Formalized:**
  - **SEC-01 (Critical):** Arbitrary resolver record hijacking via scoped session keys caused by missing `node` binding checks inside `_checkResolverCall` when an HCA holds `ROOT_RESOURCE` roles.
  - **SEC-02 (High):** Unconstrained payment token approval allowing balance drainage beyond authorized registration fees.
  - **SEC-03 (Medium):** Atomic `ERC-7579` batch Denial-of-Service via mempool front-running of bare `ERC20Permit` nonces.
  - **SEC-04 (Medium):** ABI decoding offset bug inside `_isAllowedUserOpCallData` bypassing the `CALLTYPE_DELEGATECALL` guard on `Nexus.executeUserOp`.
  - **SEC-05 (Medium — Client SDK):** Unencrypted persistence of scoped `sessionPrivateKey` material in browser `localStorage` (`session-storage.ts`).

---

## 2. GMX Solana Vulnerability Research (`November 2026`)

- **Target:** `gmsol-labs/gmx-solana` (Rust / Anchor Solana programs)
- **Verification Artifact:** Automated Rust Proof-of-Concept test (`vuln-research/model-fuzz/tests/props.rs`: `collateral_processor_unpaid_fee_shortfall_inflates_pool_and_gt_credit`)
- **Finding (`GMX-1`) Summary:**
  1. **Silent Fee Shortfall Truncation (`collateral_processor.rs:171–213`):** Floor integer conversion from 6-decimal USD collateral to 9-decimal PnL tokens rounds small shortfalls down to `secondary_output_amount = 0` while still clearing `*cost = 0`.
  2. **Phantom Pool & GT Credit (`collateral_processor.rs:538–564`):** `Context::pay_for_fees_excluding_funding` credits uncollected fee shortfalls to `liquidity_pool` / `claimable_fee_pool` and mints undeserved `GT` rewards.
  3. **Disjoint Reserve Validation (`market/utils.rs:31–102`):** `validate_market_balance_for_the_given_token` checks `balance >= min_token_balance` and `balance >= collateral_amount` independently rather than checking their sum, enabling accounting drift until final LP withdrawals revert with `InvalidTokenBalance`.

---

## 3. Additional Invariant & Formal Verification Work

- Security invariant reviews across cryptographic and DeFi protocols (`Enzyme Onyx`, `SP1 zkVM`, `SparkLend`, `SSV Network`, `Origin Dollar`, `Paxos`).
- Formal correctness modules in **Lean 4** and **Rust** cryptographic verification components (`ECDSAVerifier`, `MerkleTree`, ZK/FHE/PQ primitives).

---

## 4. Security Research Workbench & Automation Architecture

**Repository:** `github.com/delusion-labs/vuln-research` *(maintained private for responsible disclosure)*

1. **Mathematical & Pre-Submission Verification Doctrine (`METHOD.md`, `MATHEMATICAL_SUBMISSION_STANDARD.md`, `PRE_SUBMIT_CHECKLIST.md`):**
   - Strict separation between accounting dilution and direct asset extraction/frozen principal.
   - Conservation-of-value ledger identities verified across multi-step state transitions, requiring observable underlying/debt token deltas and reproducible fork PoCs before any triage submission.
   - Mandatory prior-audit and duplicate-commit sweeps before deep exploit engineering.
2. **Automated Surface & Churn Analysis (`tools/`):**
   - `churn.py`, `scan_surface.py`, `run_checks.py`, `contest_board.py`: Automated post-audit commit window tracking and attack-surface diffing across audited Solidity and Rust codebases.
3. **Reusable Fuzzing & Fork Harnesses (`bounty-harness/`, `model-fuzz/`, `origin-v3-harness/`):**
   - **Solidity Invariant & Fork Runner (`bounty-harness/run_foundry.sh`, `origin-v3-harness/`):** Parameterized Foundry harness executing stateful invariant suites (`SuperbridgeConservation.t.sol`, `SuperbridgeInvariant.t.sol`) against local EVM forks.
   - **Rust Property-Based State-Machine Fuzzer (`model-fuzz/`):** `proptest`-driven Rust modeling suite simulating fixed-point fee rounding, liquidity pool accounting, and withdrawal solvency invariants.

