# Security Audit Report: ENS v2 Standalone HCA & Scoped Session Architecture

**Target**: Ethereum Name Service (ENS) v2 / Layer-2 Smart Accounts & Client Architecture  
**Repositories Reviewed**:
- `ensdomains/contracts-v2` (Branch `hca-audit` / PR #409)
- `immunefi-team/audit-comp-ens` (Branch `audit-comp-ready`)  
**Date**: November 6, 2026  
**Auditor**: Frederico Fernando Murino Nogueira (Independent Smart Contract Security Review)  

---

## 1. Executive Summary

The Ethereum Name Service (ENS) v2 architecture introduces Layer-2 name registration and management leveraging Hybrid Smart Accounts (HCA) powered by Rhinestone Nexus (ERC-7579 / ERC-4337) and scoped off-chain session intent execution. The smart account model delegates specific operations—such as multi-chain registration batches, reverse registrar configurations, and resolver record updates—to temporary session keys verified by `HCAOwnerAndSessionValidator`.

This security assessment conducted an in-depth invariant analysis and source-code review across the smart contracts and supporting client packages. The audit identified **five (5) significant security vulnerabilities**, including:
- **1 Critical Finding**: Complete takeover/overwriting of arbitrary resolver records across any name on the user's resolver due to missing `node` validation in `_checkResolverCall`.
- **1 High Severity Finding**: Economic fund drainage of smart account balances via unconstrained payment token approvals and unvalidated `register` duration/labels.
- **2 Medium Severity Findings**: Permanent DoS of EIP-2612 permit funding batches via front-running, and a delegatecall protection bypass in the ERC-4337 userOp validation pipeline.
- **1 Client-Side Medium Finding**: Unencrypted raw private key persistence in browser `localStorage`.

---

## 2. Target Scope & Architecture Overview

The audited system coordinates account-abstraction flows between:
1. **`StandaloneSingleOwnerHCA.sol`**: An immutable single-owner Nexus (ERC-7579) account that enforces non-delegatecall invariants and delegates signature validation to `HCAOwnerAndSessionValidator`.
2. **`HCAOwnerAndSessionValidator.sol`**: The core policy enforcement contract. It verifies owner ECDSA signatures, validates Permit2 cross-chain claims, tracks enabled sessions, and checks execution batches against a strict ENS operation policy.
3. **`PermissionedResolver.sol`**: An upgradeable resolver utilizing Enhanced Access Control (EAC). Upon deployment, the deploying HCA is granted root access (`ROOT_RESOURCE = 0x0`, `ALL_ROLES`).
4. **`ETHRegistrar.sol`**: The primary L2 `.eth` registrar executing two-step `commit` and `register` operations.
5. **`@ensdomains/smart-account` & `@ensdomains/transaction-manager`**: Client-side TypeScript SDKs orchestrating intent creation, session key generation, storage, and batch execution.

---

## 3. Invariants Evaluated

| Invariant ID | Description | Status |
| :--- | :--- | :--- |
| **INV-01 (Principle of Least Privilege)** | A session key authorized for registering name $N$ must never modify resolver records for name $M \neq N$. | **VIOLATED** (SEC-01) |
| **INV-02 (Economic Conservation)** | A session execution must not transfer or approve more tokens than authorized by the owner's explicit registration parameters. | **VIOLATED** (SEC-02) |
| **INV-03 (Liveness & Non-Griefability)** | A valid intent signed by the user must not be permanently invalidated by external mempool observation. | **VIOLATED** (SEC-03) |
| **INV-04 (Storage Safety)** | An account execution must never allow `DELEGATECALL` execution from untrusted or unverified contexts. | **VIOLATED** (SEC-04) |
| **INV-05 (Key Confidentiality)** | Cryptographic keys controlling account actions must never be stored in plaintext in unauthenticated web storage. | **VIOLATED** (SEC-05) |

---

## 4. Detailed Vulnerability Findings

### [SEC-01] Scoped Session Key Can Overwrite Arbitrary Resolver Records Across Any Domain
- **Severity**: **Critical**
- **Impact**: Domain Resolution Hijacking / Unauthorized Record Modification
- **Affected File**: `contracts/src/hca/HCAOwnerAndSessionValidator.sol` (Lines 1363–1372, 1806–1841)
- **Target Contract**: `HCAOwnerAndSessionValidator.sol` / `PermissionedResolver.sol`

#### Description
When an HCA deploys its dedicated `PermissionedResolver` via `VerifiableFactory.deployProxy`, the proxy is initialized with:
```solidity
PermissionedResolver.initialize(account, EACBaseRolesLib.ALL_ROLES, setters);
```
In `EnhancedAccessControl.sol`, granting `ALL_ROLES` to `account` (the HCA) on `ROOT_RESOURCE` (0x0) cascades root administrator privileges over **all resources and all namehashes (`node`)** managed by that resolver instance:
```solidity
function _effectiveRoles(uint256 resource, address account) private view returns (uint256) {
    return _getRoles(ROOT_RESOURCE, account) | _getRoles(resource, account);
}
```

When an operation batch is submitted by a session key, `_checkRegistrationExecutions` inspects calls targeting `policyResolver` using `_checkResolverCall`:
```solidity
function _checkResolverCall(bytes memory callData, address owner) internal pure returns (bool grantsOwnerResolverRoles) {
    bytes4 selector = _selector(callData);
    ...
    if (_isResolverRecordSelector(selector)) {
        return false;
    }
    revert ActionNotAllowed(address(0), selector);
}
```
Where `_isResolverRecordSelector` covers:
- `clearRecords(bytes32 node)`
- `setAddr(bytes32 node, address a)` / `setAddr(bytes32 node, uint256 coinType, bytes a)`
- `setContenthash(bytes32 node, bytes hash)`
- `setText(bytes32 node, string key, string value)`
- `setPubkey`, `setName`, `setInterface`, `setData`, `setABI`

Crucially, **`_checkResolverCall` never verifies the `bytes32 node` (namehash) argument**. It permits any of these record setters unconditionally for any node.

#### Scenario & Exploit Path
1. An owner registers their primary domain `vitalik.eth` using their HCA. The domain resolves via the owner's `PermissionedResolver` proxy, pointing to their cold wallet.
2. Later, the owner initiates a registration for a second name (`subname.eth`) or grants a scoped session key to a registration service or dApp.
3. The session key is enabled with `SessionConfig.resolver = ownerResolver`.
4. A malicious intent solver, a compromised session key, or an attacker exfiltrating the session key constructs an execution batch:
   - Call 1: `policyResolver.setAddr(namehash("vitalik.eth"), COIN_TYPE_ETH, attackerAddress)`
   - Call 2: `policyResolver.setContenthash(namehash("vitalik.eth"), ipfsPhishingPayload)`
5. `_checkResolverCall` evaluates the selectors (`setAddr`, `setContenthash`), identifies them as allowed record setters, and returns `false`.
6. If the batch does not contain `register`, `seenRegister == false`, so `state.grantsOwnerResolverRoles` is not checked. Even if `register` is present, appending `authorizeNameRoles(hex"00", ALL_ROLES, owner, true)` satisfies the policy check.
7. The batch executes onchain through the HCA. Because the HCA holds `ALL_ROLES` on `ROOT_RESOURCE`, the resolver permits the modification.
8. The records for `vitalik.eth` are hijacked without owner interaction.

#### Remediation
Enforce node binding in `_checkResolverCall`. The validator must decode `node = bytes32(callData[4:36])` for all record setters and strictly verify that:
$$\text{node} == \text{keccak256}(\text{labelHash}, \text{ETH\_NODE})$$
matching the specific name authorized in the commitment or session configuration. Disallow standalone resolver batches when no matching registration context exists.

---

### [SEC-02] Unbounded Payment Token Approval and Unchecked Registration Duration Enables Total Account Balance Drain
- **Severity**: **High**
- **Impact**: Direct Theft / Total Loss of Smart Account ERC-20 Balances
- **Affected File**: `contracts/src/hca/HCAOwnerAndSessionValidator.sol` (Lines 1545–1565, 1860–1872)
- **Target Contract**: `HCAOwnerAndSessionValidator.sol` / `ETHRegistrar.sol`

#### Description
The policy validator enforces special logic for payment token approvals:
```solidity
function _checkPaymentTokenApproval(
    address token,
    bytes memory callData,
    GasRefund memory gasRefund
) internal view {
    address spender = _readAddress(callData, 4);
    if (spender == ETH_REGISTRAR) {
        return; // <--- NO AMOUNT CHECK WHATSOEVER
    }
    if (
        spender != GAS_REFUND_PAYMASTER ||
        gasRefund.token != token ||
        _readUint(callData, 4 + 32) != gasRefund.overhead >> 128
    ) {
        revert PolicyRuleFailed();
    }
}
```
If `spender == ETH_REGISTRAR`, the function exits immediately. The session key can approve `type(uint256).max` of USDC to `ETH_REGISTRAR`.

Furthermore, when validating `ETHRegistrar.register(...)`, `_registerFields` only reads and validates two parameters:
```solidity
function _registerFields(bytes memory callData) internal pure returns (address registrant, address resolver) {
    registrant = _readAddress(callData, 4 + 32);
    resolver = _readAddress(callData, 4 + 128);
}
```
`_checkRegistrationExecutions` checks only:
1. `registrant == owner`
2. `resolver == allowedResolver`

The function **omits all checks on**:
- `duration`: The duration of registration in seconds.
- `paymentToken`: The token address submitted to the registrar.
- `label`: The name string being registered.
- `subregistry`: The child subregistry contract.

#### Scenario & Exploit Path
1. An HCA wallet holds 10,000 USDC. The user intends to register `alice.eth` for 1 year (~$5.00 USDC).
2. The user signs a session enablement for the registration workflow.
3. The session key crafts an operation batch:
   - Call 1: `USDC.approve(ETH_REGISTRAR, 10_000e6)` (Passes `_checkPaymentTokenApproval` because `spender == ETH_REGISTRAR`).
   - Call 2: `ETHRegistrar.commit(commitment)` (Passes selector check).
   - Call 3: `ETHRegistrar.register("alice", owner, secret, subregistry, resolver, 2000 years, USDC, 0)`:
     - `registrant` is `owner` (Passes).
     - `resolver` is `allowedResolver` (Passes).
4. `ETHRegistrar.register` computes:
   $$\text{cost} = \text{oracle.getRegisterPrice}(\text{"alice"}, \text{availablePeriod}, 2000 \text{ years}, \text{USDC}) = 10,000 \text{ USDC}$$
5. The registrar executes:
   ```solidity
   SafeERC20.safeTransferFrom(paymentToken, msg.sender, BENEFICIARY, base + premium);
   ```
6. 10,000 USDC is transferred from the HCA to `BENEFICIARY`. The user's account balance is completely drained.

#### Remediation
1. In `SessionConfig` / `SessionEnableProof`, bind a `maxRegistrationCost` and `maxDuration`.
2. In `_checkPaymentTokenApproval`, enforce that `_readUint(callData, 4 + 32) <= maxRegistrationCost`.
3. In `_registerFields`, decode `duration` and `paymentToken`, verifying `duration <= maxDuration` and `paymentToken == PAYMENT_TOKEN`.

---

### [SEC-03] Permanent Denial of Service on EIP-2612 Permit Funding Batches via Mempool Front-Running
- **Severity**: **Medium**
- **Impact**: Denial of Service / Griefing of Registration Intents
- **Affected File**: `contracts/src/hca/HCAOwnerAndSessionValidator.sol` (Lines 1314–1324, 1566–1628)

#### Description
In `_checkInitialRegistrationPolicy`, the validator supports funding the HCA from the owner's EOA in the same initial batch:
```solidity
(uint256 permitIndex, uint256 transferIndex) = _fundingCallIndexes(executions, account, owner, proof.refundToken);
```
Where `executions[permitIndex]` is:
```solidity
IERC20Permit(token).permit(owner, account, amount, deadline, v, r, s);
```
followed immediately by:
```solidity
IERC20(token).transferFrom(owner, account, amount);
```

In standard ERC-2612 implementations (such as OpenZeppelin ERC20Permit and USDC v2), `permit(...)` consumes the owner's non-decreasing nonce. If `permit(...)` is called a second time with the same signature, it reverts with `"ERC20Permit: invalid signature"` or `"USDC: invalid signature"`.

Because the UserOperation or intent execution submits the raw `permit` call as an unhandled step in an atomic ERC-7579 batch:
If `token.permit(...)` is observed in the public mempool by an MEV searcher or griefing bot, the observer can extract `(owner, account, amount, deadline, v, r, s)` and execute `token.permit(...)` directly on the token contract ahead of the intent.

When the HCA batch executes:
1. `token.permit(...)` is called by the HCA.
2. Because the nonce was consumed by the front-runner, the permit call **reverts**.
3. Because the HCA executes with `EXECTYPE_DEFAULT` (atomic revert on failure), the **entire batch reverts**.
4. The user's registration intent fails, the permit signature is spoiled, and the user must sign an entirely new session and intent.

#### Remediation
Never require an explicit bare `permit` execution in the user account's call batch. Instead:
- Require the executor/paymaster to submit `permit` to the token contract out-of-band prior to executing the intent, or
- Wrap the funding call in a helper contract that checks `if (token.allowance(owner, account) < amount) { token.permit(...); }` before calling `transferFrom`.

---

### [SEC-04] Delegatecall Protection Bypass in `StandaloneSingleOwnerHCA._isAllowedUserOpCallData`
- **Severity**: **Medium**
- **Impact**: Security Invariant Failure / Potential Storage Corruption via Delegatecall
- **Affected File**: `contracts/src/hca/StandaloneSingleOwnerHCA.sol` (Lines 334–358)

#### Description
`StandaloneSingleOwnerHCA` enforces strict restrictions against delegatecall to protect account invariants (Directive: no storage collision or selfdestruct).
In `validateUserOp`, it checks:
```solidity
function _isAllowedUserOpCallData(bytes calldata callData) internal pure returns (bool) {
    if (callData.length < 4) return true;

    bytes4 selector = bytes4(callData[:4]);
    if (selector == Nexus.executeUserOp.selector) {
        callData = callData[4:];
        if (callData.length < 4) return true;
        selector = bytes4(callData[:4]);
        if (selector == Nexus.executeUserOp.selector) return false;
    }
    if (selector != Nexus.execute.selector) return true;
    if (callData.length < 36) return false;

    return ExecutionMode.wrap(bytes32(callData[4:36])).getCallType() != CALLTYPE_DELEGATECALL;
}
```

In standard ERC-4337 ABI encoding, the function signature of `executeUserOp` is:
```solidity
executeUserOp(PackedUserOperation calldata userOp, bytes32 userOpHash)
```
The calldata layout is:
- Bytes 0..4: `executeUserOp.selector`
- Bytes 4..36: Head offset pointer to `userOp` struct (value: `0x0000000000000000000000000000000000000000000000000000000000000040`)
- Bytes 36..68: `userOpHash` (32 bytes)

When the code slices `callData = callData[4:]` and evaluates:
```solidity
selector = bytes4(callData[:4]);
```
`selector` does **not** evaluate to a nested function selector. It evaluates to `bytes4(0x00000000)` (the leading 4 zero-bytes of the uint256 offset).
Consequently:
- `selector == Nexus.executeUserOp.selector` is false.
- `selector != Nexus.execute.selector` is true.
- The function returns `true` immediately without ever inspecting `ExecutionMode` or checking for `CALLTYPE_DELEGATECALL`.

#### Remediation
Properly decode the `callData` field embedded inside the `PackedUserOperation` argument rather than treating the struct offset word as a nested selector.

---

### [SEC-05] Unencrypted Plaintext Private Key Storage in Browser LocalStorage
- **Severity**: **Medium**
- **Impact**: Credential Theft via Client-Side XSS or Malicious Browser Extensions
- **Affected File**: `packages/smart-account/src/providers/rhinestone/session-storage.ts` (Lines 80–120) & `types.ts`

#### Description
In the `@ensdomains/smart-account` package, the session manager generates and persists ECDSA session credentials:
```typescript
export interface BaseStoredSession {
  readonly permissionId: Hex
  readonly sessionPrivateKey: Hex
  readonly sessionPublicKey: Hex
  readonly sessionNonce: bigint
  ...
}
```
In `session-storage.ts`, these records are serialized via JSON and saved directly into browser `localStorage`:
```typescript
localStorage.setItem('ens-sessions-v9', JSON.stringify(sessions))
```
`window.localStorage` provides no cryptographic isolation or origin-private sandboxing. Any Cross-Site Scripting (XSS) vulnerability, injected advertising script, npm supply-chain compromise, or malicious browser extension with broad domain access can read `ens-sessions-v9` and exfiltrate `sessionPrivateKey`.

Coupled with **[SEC-01]** and **[SEC-02]**, an attacker obtaining `sessionPrivateKey` can immediately sign intents to hijack existing resolver records and drain HCA token balances.

#### Remediation
1. Store session private keys in memory only (session lifetime), or leverage the Web Cryptography API (`SubtleCrypto`) with non-extractable CryptoKeyPair stored in IndexedDB.
2. Ensure session keys are generated as non-extractable hardware/P-256 WebAuthn keys where possible.

---

## 5. Summary Table & Defect Categorization

| Issue ID | Title | Impacted Component | Severity | Likelihood |
| :--- | :--- | :--- | :--- | :--- |
| **SEC-01** | Arbitrary Resolver Record Hijacking via Scoped Session | `HCAOwnerAndSessionValidator.sol` | **Critical** | Medium |
| **SEC-02** | Unbounded Payment Token Approval & Duration Balance Drain | `HCAOwnerAndSessionValidator.sol` | **High** | Medium |
| **SEC-03** | EIP-2612 Permit Mempool Front-Running Revert DoS | `HCAOwnerAndSessionValidator.sol` | **Medium** | High |
| **SEC-04** | Delegatecall Check Bypass via ABI Offset Slicing Error | `StandaloneSingleOwnerHCA.sol` | **Medium** | Low |
| **SEC-05** | Plaintext Session Private Key in Browser LocalStorage | `packages/smart-account` | **Medium** | Medium |

---

*Report prepared and verified for the ENS v2 Smart Account Security Audit.*

