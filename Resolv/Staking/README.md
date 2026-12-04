# Resolv Staking Security Audit Report

###### tags: `Resolv`

## 1. INTRODUCTION

### 1.1 Disclaimer
The audit makes no statements or warranties regarding the utility, safety, or security of the code, the suitability of the business model, investment advice, endorsement of the platform or its products, the regulatory regime for the business model, or any other claims about the fitness of the contracts for a particular purpose or their bug-free status. 
    
### 1.2 Executive Summary

Resolv Staking allows users to stake RESOLV tokens and earn rewards over time. The protocol features a weighted average holding period (WAHP) mechanism that provides additional staking incentives based on the duration of staking, along with a withdrawal cooldown system to prevent rapid liquidity outflows.

The audit was conducted by 3 auditors over a period of 3 days, employing automatic and manual code review methods.

Key focus areas during the audit included effective balance calculation, reward distribution mechanics, withdrawal processes, and general access control. The scope excluded external dependencies and focused on the core staking and airdrop functionality. The latest re-audit iteration additionally covers the blacklist functionality added to the RESOLV token.

The code is secure; a previously discovered vulnerability affecting withdrawals has been promptly fixed.

Key notes and recommendations:
- **No reward token removal**. The `ResolvStaking` contract allows adding reward tokens but lacks functionality to remove or disable them.
- **Incentivization of frequent user interaction with the protocol**. The boost is based on WAHP (Weighted Average Holding Period) and updates only when the user interacts with the protocol. If the user is inactive, the boost stays the same. This is a deliberate design choice to encourage regular engagement.
- The `withdraw(claim, receiver)` function reverts when `claim==true` and the global `claimEnabled==false`, due to a check in `checkpoint()`; while not a vulnerability, this may lead to unexpected behavior in integrations that always pass `claim = true`, unless they account for the paused state — one option to improve robustness is to skip the reward claim instead of reverting when `claimEnabled` is `false`.
- **Centralization: blacklist with burn/seize powers (added at commit `b5697a1`)**. `BLACKLISTER_ROLE` can freeze any address, and `DEFAULT_ADMIN_ROLE` can burn (`burnFromBlacklist()`) or seize (`seizeFromBlacklist()`) the entire balance of a blacklisted address. Note that the blacklist does not extend to staked positions. Burning is irreversible: if an address is blacklisted by mistake, the user's funds cannot be restored. We recommend preferring `seizeFromBlacklist()` to a dedicated escrow address over `burnFromBlacklist()`, so that an erroneous action can be reverted.
- **Blacklist events are emitted for no-op updates**. `addToBlacklist()` and `removeFromBlacklist()` do not check the current status of the account, so repeated calls emit duplicate `AddedToBlacklist`/`RemovedFromBlacklist` events. Off-chain mirrors of the blacklist should derive the status from the latest event (or from `blacklisted()`) rather than count or toggle on events.
- **The blacklist is enforced on Ethereum only**. RESOLV is bridged to BNB Chain via LayerZero (a lockbox `OFTAdapter` on Ethereum and a `SimpleOFT` on BNB Chain), and the BNB Chain token has no blacklist. Any non-blacklisted address can bridge RESOLV to a blacklisted entity's address on BNB Chain, and RESOLV already held there by a blacklisted entity is neither frozen nor reachable by `burnFromBlacklist()`/`seizeFromBlacklist()`. In the opposite direction, a transfer from BNB Chain to a blacklisted address on Ethereum reverts on delivery: the tokens are burned on BNB Chain but remain locked in the adapter, and the LayerZero message stays pending until the recipient is removed from the blacklist.
- **`stRESOLV` is transferable and traded on-chain**. `ResolvStakingV2.transferEnabled()` has returned `true` since August 2025, and `stRESOLV` is actively traded on Uniswap v4 and through aggregators such as CoW Protocol and LI\.FI. A blacklisted staker can therefore move a staked position to a fresh address or sell it immediately, without going through the 14-day withdrawal cooldown. Monitoring should track `stRESOLV` `Transfer` events and withdrawal requests, or transfers should be disabled.
- **`burnFromBlacklist()` breaks the fixed-supply invariant of RESOLV**. Any off-chain tooling, analytics, or tokenomics assumptions relying on a constant `totalSupply()` should be revisited.
- If RESOLV is ever added as a staking reward token, `claim()` and `withdraw(claim=true)` will revert for blacklisted reward receivers — the same integration-robustness category as the `claimEnabled` note above.


***
### 1.3 Project Overview

#### Summary
    
Title | Description
--- | ---
Client | Resolv
Category| Staking
Project | Resolv Staking
Type| Solidity
Platform| EVM
Timeline| 08.04.2025 - 02.12.2026
    
#### Scope of Audit

File | Link
--- | ---
contracts/staking/ResolvStakingSilo.sol| https://github.com/resolv-im/resolv-contracts/blob/771e82ae7e487d1740a85d80ce96a6f764471419/contracts/staking/ResolvStakingSilo.sol
contracts/staking/ResolvStaking.sol| https://github.com/resolv-im/resolv-contracts/blob/771e82ae7e487d1740a85d80ce96a6f764471419/contracts/staking/ResolvStaking.sol
contracts/staking/libraries/ResolvStakingCheckpoints.sol| https://github.com/resolv-im/resolv-contracts/blob/771e82ae7e487d1740a85d80ce96a6f764471419/contracts/staking/libraries/ResolvStakingCheckpoints.sol
contracts/staking/libraries/ResolvStakingErrors.sol| https://github.com/resolv-im/resolv-contracts/blob/771e82ae7e487d1740a85d80ce96a6f764471419/contracts/staking/libraries/ResolvStakingErrors.sol
contracts/staking/libraries/ResolvStakingEvents.sol| https://github.com/resolv-im/resolv-contracts/blob/771e82ae7e487d1740a85d80ce96a6f764471419/contracts/staking/libraries/ResolvStakingEvents.sol
contracts/staking/libraries/ResolvStakingStructs.sol| https://github.com/resolv-im/resolv-contracts/blob/771e82ae7e487d1740a85d80ce96a6f764471419/contracts/staking/libraries/ResolvStakingStructs.sol
contracts/airdrop/StakedTokenDistributor.sol| https://github.com/resolv-im/resolv-contracts/blob/771e82ae7e487d1740a85d80ce96a6f764471419/contracts/airdrop/StakedTokenDistributor.sol
contracts/staking/ResolvStakingV2.sol | https://github.com/resolv-im/resolv-contracts/blob/f7d7fee7ca456a564fb24b2db5b3f740ef7fa525/contracts/staking/ResolvStakingV2.sol
contracts/ResolvToken.sol | https://github.com/resolv-im/resolv-contracts/blob/f7d7fee7ca456a564fb24b2db5b3f740ef7fa525/contracts/ResolvToken.sol
core/contracts/ResolvToken.sol | https://github.com/resolv-im/resolv-contracts/blob/b5697a1020c8877a5d2d86ebd55edc7bc04913b7/core/contracts/ResolvToken.sol
core/contracts/interfaces/IResolvToken.sol | https://github.com/resolv-im/resolv-contracts/blob/b5697a1020c8877a5d2d86ebd55edc7bc04913b7/core/contracts/interfaces/IResolvToken.sol

***
#### Versions Log

Date                                      | Commit Hash | Note
-------------------------------------------| --- | ---
08.04.2025 | 771e82ae7e487d1740a85d80ce96a6f764471419 | Commit for the audit
11.04.2025 | 8eac98d46a46f25303d4832f605e270081bc8322 | Commit for re-audit
29.04.2025 | f1d45d1835c9f61e279a50bae6953f58280dc343 | Commit for re-audit
14.05.2025 | 49969c0e55cdf40236c8530d6b4cbbfa4bf780c9 | Commit for re-audit
24.07.2025 | f7d7fee7ca456a564fb24b2db5b3f740ef7fa525 | Commit for re-audit
28.07.2025 | 2f71574f8d57d9ecac9cbf30dc38064394796f60 | Commit for re-audit
06.11.2026 | b5697a1020c8877a5d2d86ebd55edc7bc04913b7 | Commit for re-audit
09.11.2026 | 42e9d3c8f14df11ecaab6dbd0554ed71690699b1 | Final Commit for re-audit


#### Mainnet Deployments

File  | Address | Blockchain
--- | --- | ---
TransparentUpgradeableProxy.sol | [0xFE4BCE4b3949c35fB17691D8b03c3caDBE2E5E23](https://etherscan.io/address/0xFE4BCE4b3949c35fB17691D8b03c3caDBE2E5E23) | Ethereum
ResolvStaking.sol | [0x1d2D1e12db390D5F6046102EEE25DbF2Cfd827E6](https://etherscan.io/address/0x1d2D1e12db390D5F6046102EEE25DbF2Cfd827E6) | Ethereum
ProxyAdmin.sol | [0x1400e080850C611920f12D19804e4d2427f85b4D](https://etherscan.io/address/0x1400e080850C611920f12D19804e4d2427f85b4D) | Ethereum
ResolvStakingCheckpoints.sol | [0x253C6e08dB15E2912Cf3aFE5a89F2a7a4d8F2784](https://etherscan.io/address/0x253C6e08dB15E2912Cf3aFE5a89F2a7a4d8F2784) | Ethereum
ResolvStakingSilo.sol | [0x502f9F85770437d102B767D6e311A4560eC88D4f](https://etherscan.io/address/0x502f9F85770437d102B767D6e311A4560eC88D4f) | Ethereum
ResolvStakingHelpers.sol | [0x948AdEd191e90B94fCB94E0e2Aa6775786f17970](https://etherscan.io/address/0x948AdEd191e90B94fCB94E0e2Aa6775786f17970) | Ethereum
ResolvStakingV2.sol | [0xD1062547981471b821755c13CaFa0F13D099705A](https://etherscan.io/address/0xD1062547981471b821755c13CaFa0F13D099705A) | Ethereum
TransparentUpgradeableProxy.sol (RESOLV) | [0x259338656198eC7A76c729514D3CB45Dfbf768A1](https://etherscan.io/address/0x259338656198eC7A76c729514D3CB45Dfbf768A1) | Ethereum
ResolvToken.sol | [0x3baC065C066e7b383b6FC408375E31fbb172384D](https://etherscan.io/address/0x3baC065C066e7b383b6FC408375E31fbb172384D) | Ethereum
ProxyAdmin.sol (RESOLV) | [0x8F3C8cFaA08f0dDc6Fb988e2DFeC324E11e4bE37](https://etherscan.io/address/0x8F3C8cFaA08f0dDc6Fb988e2DFeC324E11e4bE37) | Ethereum

The RESOLV token upgrade was reviewed against https://github.com/resolv-im/resolv-contracts/commit/42e9d3c8f14df11ecaab6dbd0554ed71690699b1, block 26541986.

The verified source of the `ResolvToken` implementation and of the RESOLV `TransparentUpgradeableProxy`, including all OpenZeppelin 5.0.1 dependencies, matches the audited commit byte-for-byte, and the runtime bytecode compiled from the audited commit (solc 0.8.29, optimizer enabled with 20000 runs, EVM version paris) is identical to the on-chain bytecode of the implementation, including the metadata hash. The proxy's ERC-1967 implementation slot points to the new implementation and its admin slot to the `ProxyAdmin`, which is owned by the Timelock [0x4f0B08294C0700bd751c316a5a70DB1E6E78aa18](https://etherscan.io/address/0x4f0B08294C0700bd751c316a5a70DB1E6E78aa18) with a minimum delay of 86400 seconds. The upgrade was scheduled by the admin Safe on 19.11.2026 and executed on 24.11.2026 in transaction [0x9752a2ccf58f88ee43c25a0cb70bb37e495484de24d3a9b5c7baff0274fd5b12](https://etherscan.io/tx/0x9752a2ccf58f88ee43c25a0cb70bb37e495484de24d3a9b5c7baff0274fd5b12) as `ProxyAdmin.upgradeAndCall()` with empty call data. The replaced implementation matches the audited pre-blacklist version of `ResolvToken`, the storage layout is compatible (the new `blacklisted` mapping occupies the previously unused slot 0, while all OpenZeppelin parents use ERC-7201 namespaced storage), and initializers are disabled on the new implementation. `BLACKLISTER_ROLE` was granted to the admin Safe in the same transaction that scheduled the upgrade.

On-chain privileged roles of the RESOLV token, its `ProxyAdmin` and the Timelock that owns it resolve as follows:

Role | Address | What this is
--- | --- | ---
ResolvToken.DEFAULT_ADMIN_ROLE (defaultAdmin) | [0x6025f799271d45Af21953F9D8297e6e5EFdC4A0f](https://etherscan.io/address/0x6025f799271d45Af21953F9D8297e6e5EFdC4A0f) | Gnosis Safe v1.4.1 multisig, 2-of-3, all owners EOAs, no modules, no guard; defaultAdminDelay 86400 s
ResolvToken.BLACKLISTER_ROLE | [0x6025f799271d45Af21953F9D8297e6e5EFdC4A0f](https://etherscan.io/address/0x6025f799271d45Af21953F9D8297e6e5EFdC4A0f) | Same Gnosis Safe, 2-of-3
ProxyAdmin.owner (RESOLV) | [0x4f0B08294C0700bd751c316a5a70DB1E6E78aa18](https://etherscan.io/address/0x4f0B08294C0700bd751c316a5a70DB1E6E78aa18) | Timelock (OpenZeppelin `TimelockController`), minDelay 86400 s
Timelock.PROPOSER_ROLE / EXECUTOR_ROLE / CANCELLER_ROLE | [0x6025f799271d45Af21953F9D8297e6e5EFdC4A0f](https://etherscan.io/address/0x6025f799271d45Af21953F9D8297e6e5EFdC4A0f) | Same Gnosis Safe, 2-of-3
Timelock.DEFAULT_ADMIN_ROLE | [0x4f0B08294C0700bd751c316a5a70DB1E6E78aa18](https://etherscan.io/address/0x4f0B08294C0700bd751c316a5a70DB1E6E78aa18), [0x6025f799271d45Af21953F9D8297e6e5EFdC4A0f](https://etherscan.io/address/0x6025f799271d45Af21953F9D8297e6e5EFdC4A0f) | The Timelock itself and the same Gnosis Safe

### 1.4 Security Assessment Methodology
    
#### Project Flow

| **Stage** | **Scope of Work** |
|-----------|------------------|
| **Stage 1: Interim Audit** | **Project Architecture Review:**<br>**Objective:** Understand the overall structure of the protocol and identify potential security risks, including primitives and abstractions implemented by the system, how they interact architecturally, and where design or integration weaknesses could be exploited.<br> - Understanding overall system design and contract interactions.<br> - Mapping responsibilities of each component and protocol workflows.<br> - Conducting a thorough line-by-line review of contracts and modules.<br> - Tracing execution paths and mapping state transitions.<br> - Identifying trust boundaries and external integrations.<br> - Forming an independent architectural understanding directly from code before validating documentation.<br> - Running the project test suite to observe implementation behavior and encoded invariants.<br> - Reviewing documentation, specifications, READMEs, and deployment guides and reconciling them with code. |
| **Stage 1: Interim Audit** | **Adversarial Code Review:**<br>**Objective:** Identify potential vulnerabilities specific to the protocol architecture, business logic, and economic mechanisms.<br> - Analyzing the codebase from an attacker's perspective, focusing on what can fail rather than only confirming intended behavior.<br> - Searching for overlooked edge cases, invalid assumptions, unexpected call sequences, and unsafe state transitions.<br> - Attempting to violate protocol invariants and identifying scenarios where system guarantees break.<br> - Analyzing economic attack surfaces including liquidation logic, oracle dependencies, vault accounting, and cross-contract interactions.<br> - Writing targeted tests, modelling adversarial scenarios, applying mutation testing and fuzzing, and developing proof-of-concept exploits.<br> - Conducting independent exploit path discovery by each auditor to reduce anchoring bias.<br> - Reviewing high-risk code collaboratively in pair-auditing sessions led by the Team Lead. |
| **Stage 1: Interim Audit** | **Systematic Vulnerability Analysis:**<br>**Objective:** Apply structured analysis and known attack patterns to ensure comprehensive coverage across the codebase.<br> - Reviewing code against an internally maintained vulnerability checklist derived from past exploits and research.<br> - Analyzing common DeFi attack classes such as reentrancy, accounting manipulation, oracle manipulation, privilege escalation, and state desynchronization.<br> - Using proprietary AI tooling to surface candidate issues across broader attack vectors.<br> - Manually validating and triaging AI-generated candidates. |
| **Stage 1: Interim Audit** | **Consolidation of Auditors' Reports:**<br>**Objective:** Merge interim inputs from all auditors into a coherent report with consistent severity levels and reproducible findings.<br> - Cross-checking findings across auditors.<br> - Consolidating and deduplicating issues.<br> - Resolving discrepancies in severity assessments.<br> - Using proprietary AI tooling to assist with report drafting and consistency checks.<br> - Manually reviewing and finalizing the report narrative.<br> - Preparing the interim audit report for client review. |
| **Stage 2: Re-audit & Mainnet Deployment Verification** | **Re-audit:**<br>**Objective:** Verify that client remediations are correctly implemented and that the updated code does not introduce new vulnerabilities.<br> - Confirming each remediation matches the original recommendation.<br> - Documenting rationale for any unresolved findings.<br> - Verifying modified logic and integration points remain secure.<br> - Executing the project's tests after remediation, including targeted coverage of fixed areas.<br> - Using proprietary AI tooling on the updated codebase to surface potential new issues. |
| **Stage 2: Re-audit & Mainnet Deployment Verification** | **Mainnet Deployment Verification:**<br>**Objective:** Perform final verification of deployed contracts and configuration before issuing the public audit report.<br> - Verifying deployed contract bytecode across all target networks matches the build produced from the audited commit using identical compiler version, settings, and project configuration.<br> - Reviewing constructor and initializer arguments used in deployment.<br> - Verifying proxy deployment order, initialization flow, and admin configuration.<br> - Ensuring implementations are not left uninitialized or exposed to initialization front-running.<br> - Publishing the final report after alignment between client and audit team. |

### 1.5 Risk Classification

#### Severity Level Matrix

| Severity  | Impact: High | Impact: Medium | Impact: Low |
|-----------|-------------|---------------|-------------|
| **Likelihood: High**   | Critical   | High    | Medium  |
| **Likelihood: Medium** | High       | Medium  | Low     |
| **Likelihood: Low**    | Medium     | Low     | Low     |

#### Impact

- **High** – Theft exceeding 0.5% of the protocol's TVL, partial or complete blocking of funds on the contract without the possibility of withdrawal (>0.5%), or loss of user funds exceeding 1% for users interacting with the protocol.
- **Medium** – Contract lock that can only be resolved through a contract upgrade, one-time theft of rewards or an amount up to 0.5% of the protocol's TVL, or funds lock where withdrawal is still possible by an administrator.
- **Low** – One-time contract lock that can be resolved by an administrator without requiring a contract upgrade.

#### Likelihood

- **High** – An event with an estimated 50–60% probability of occurring within a year, which can be triggered by any actor (e.g., due to a market condition that the actor cannot influence).
- **Medium** – An unlikely event (10–20% probability of occurring) that can be triggered by a trusted actor.
- **Low** – A highly unlikely event that can only be triggered by the contract owner.

#### Action Required

- **Critical** – Must be fixed as soon as possible.
- **High** – Strongly advised to be fixed in order to minimize potential risks.
- **Medium** – Recommended to be fixed to improve security and stability.
- **Low** – Recommended to be fixed to improve overall robustness and efficiency.

#### Finding Status

- **Fixed** – The recommended fixes have been implemented in the project code and the issue no longer impacts the security of the protocol.
- **Partially Fixed** – The recommended fixes have been partially implemented, reducing the impact of the finding, but the issue has not been fully resolved.
- **Acknowledged** – The recommended fixes have not been implemented, and the finding remains unresolved or has been accepted by the project team without code changes.

### 1.6 Summary of Findings

#### Findings Count

| Severity  | Count |
|-----------|-------|
| **Critical** | 0 |
| **High**     | 2 |
| **Medium**   | 0 |
| **Low**      | 4 |

## 2. Findings Report

### 2.1 Critical
Not found.

---

### 2.2 High

#### 1. `checkpoint()` resets `totalEffectiveSupply`

##### Status
Fixed in https://github.com/resolv-im/resolv-contracts/commit/8eac98d46a46f25303d4832f605e270081bc8322

##### Description
When `ResolvStaking.checkpoint()` is called with the zero address as the user, the variable `totalEffectiveSupply` is reset to zero because the function `ResolvStakingCheckpoints.updateEffectiveBalance()` returns zero for the zero address.

- https://github.com/resolv-im/resolv-contracts/blob/530d997b010b803691abab53835ad70f780ac5db/contracts/staking/libraries/ResolvStakingCheckpoints.sol#L128

A hacker can pass the zero address to the `checkpoint()` function via `ResolvStaking.updateCheckpoint()`. Resetting `totalEffectiveSupply` to zero would prevent users from being able to withdraw funds from the contract due to an underflow at the following line:
```solidity
newTotalEffectiveSupply = 
    // (
    _params.totalEffectiveSupply // =0
    - oldEffectiveBalance // >0
    // )
    + newEffectiveBalance;
```
https://github.com/resolv-im/resolv-contracts/blob/530d997b010b803691abab53835ad70f780ac5db/contracts/staking/libraries/ResolvStakingCheckpoints.sol#L163
<br/>
##### Recommendation
1. In `ResolvStakingCheckpoints.updateEffectiveBalance()`, return the current `totalEffectiveSupply` when the user address is zero.
2. Change the order of operations when calculating `newTotalEffectiveSupply`, adding first, subtracting last:
   ```solidity
   newTotalEffectiveSupply = 
       (_params.totalEffectiveSupply + 
        newEffectiveBalance) 
        - oldEffectiveBalance;
   ```

> **Client's Commentary:**
> https://github.com/resolv-im/resolv-contracts/commit/56f2fe95f87a4e1f51221a366efb4fa697fdb2d0

---

#### 2. Self‑transfer inflates effective balance

##### Status
Fixed in https://github.com/resolv-im/resolv-contracts/commit/2f71574f8d57d9ecac9cbf30dc38064394796f60

##### Description

`ResolvStakingV2._update()` calls `checkpoint()` two times *before* the user balance is changed.

For a `transfer(user, user, v)` the first checkpoint sets effective balance to `balanceOf(user) - v`, while the second checkpoint updates the effective balance to `balanceOf(user) + v`. Note that the `balanceOf(user)` stays the same.

This is because both calls  to `updateEffectiveBalance()` use the real balance of the same user which isn't changed:
```
updateEffectiveBalance(
    ...
    userStakedBalance: balanceOf(_user)
    ...
);
```
https://github.com/resolv-im/resolv-contracts/blob/f7d7fee7ca456a564fb24b2db5b3f740ef7fa525/contracts/staking/ResolvStakingV2.sol#L403

The first call to `updateEffectiveBalance()` subtracts the transferred amount `delta` from the `userStakedBalance` (which is `balanceOf(user)`):
```
newStakedBalance = 
    _params.userStakedBalance 
    - SafeCast.toUint256(- _params.delta);
...
newEffectiveBalance = newStakedBalance 
    * boostFactor 
    / ResolvStakingStructs.BOOST_FIXED_POINT;
```
https://github.com/resolv-im/resolv-contracts/blob/f7d7fee7ca456a564fb24b2db5b3f740ef7fa525/contracts/staking/libraries/ResolvStakingCheckpoints.sol#L148-L149

The second call to `updateEffectiveBalance()` adds the transferred amount `delta` to the `userStakedBalance` (which is still `balanceOf(user)`):
```
newStakedBalance = 
    _params.userStakedBalance +      
    SafeCast.toUint256(_params.delta)
...
newEffectiveBalance = 
    newStakedBalance 
    * boostFactor 
    / ResolvStakingStructs.BOOST_FIXED_POINT;
```
https://github.com/resolv-im/resolv-contracts/blob/f7d7fee7ca456a564fb24b2db5b3f740ef7fa525/contracts/staking/libraries/ResolvStakingCheckpoints.sol#L147

This allows an attacker to double their effective balance by doing a self-to-self transfer.

**Example:**

*Case 1. Without attack:*

1. Attacker stakes 1 000 RESOLV → Effective Balance 1 000.
2. Others hold Effective Balance 9 000.
3. Total Effective Balance 10 000.
4. Distributor adds 10 000 Rewards.
5. Attacker share = 1 000 / 10 000 = 10 % → receives 1 000 Rewards.

*Case 2. With attack:*
1. Stake 1 000 RESOLV.
2. Call `transfer(msg.sender, msg.sender, 1_000)` → Effective Balance jumps to 2 000.
3. Distributor deposits 10 000 Rewards; attacker share = 2 000 / 11 000 ≈ 18 % ⇒ 1 800 Rewards.
4. Execute `claim()` to collect 1 800 Rewards.
5. Repeat step 2 before every new reward deposit to keep the boost.


##### Recommendation

We recommend skipping all logic when `_from == _to`.

> **Client's Commentary:**
> https://github.com/resolv-im/resolv-contracts/pull/383

---

### 2.3 Medium

Not found.

---

### 2.4 Low

#### 1. No restriction on emergency withdrawal of `RESOLV` staking tokens

##### Status
Acknowledged
##### Description

`ResolvStaking` and `ResolvStakingSilo` have a function `emergencyWithdrawERC20()`, which allows the admin to withdraw `RESOLV` tokens from the contract.
- https://github.com/resolv-im/resolv-contracts/blob/530d997b010b803691abab53835ad70f780ac5db/contracts/staking/ResolvStaking.sol#L212
- https://github.com/resolv-im/resolv-contracts/blob/530d997b010b803691abab53835ad70f780ac5db/contracts/staking/ResolvStakingSilo.sol#L33

The ability to withdraw `RESOLV` tokens (the main staking asset) via this function may present centralization concerns, as it could allow administrators to remove staked user funds.
<br/>
##### Recommendation
We recommend restricting the emergency withdrawal function from transferring out the main staking asset.

> **Client's Commentary:**
> Acknowledged

---


#### 2. Incomplete reward balance check

##### Status
Fixed in https://github.com/resolv-im/resolv-contracts/commit/8eac98d46a46f25303d4832f605e270081bc8322
##### Description
The condition
```solidity
reward.token.balanceOf(address(this)) > reward.rewardRate * duration
```
fails when the balance is exactly sufficient. Since the multiplication could be precise, `>=` should be used.

- https://github.com/resolv-im/resolv-contracts/blob/6dc09abb178de6173b92c7961396e409e131c355/contracts/staking/ResolvStaking.sol#L172

##### Recommendation
We recommend replacing `>` with `>=` to allow exact-match balances.

> **Client's Commentary:**
> https://github.com/resolv-im/resolv-contracts/commit/8eac98d46a46f25303d4832f605e270081bc8322

---

#### 3. RESOLV blacklist does not extend to staked positions



##### Status
Acknowledged

##### Description

The blacklist introduced in `ResolvToken` at commit `b5697a1` is enforced only on token movements in `ResolvToken._update()`:
- https://github.com/resolv-im/resolv-contracts/blob/b5697a1020c8877a5d2d86ebd55edc7bc04913b7/core/contracts/ResolvToken.sol#L60-L63

However, the staking contract `ResolvStakingV2` (the transferable `stRESOLV` token) is not blacklist-aware, so the blacklist neither freezes a staked position nor allows confiscating it:

1. **Exit to a fresh address.** A blacklisted staker can call `initiateWithdrawal()` (RESOLV moves between the staking contract and the silo — both non-blacklisted) and then `withdraw(_claimRewards, _receiver)`, which sends the tokens to an **arbitrary** `_receiver`:
   - https://github.com/resolv-im/resolv-contracts/blob/b5697a1020c8877a5d2d86ebd55edc7bc04913b7/core/contracts/staking/ResolvStakingV2.sol#L93
2. **Rewards to an arbitrary receiver.** `claim(_user, _receiver)` likewise pays out to any non-blacklisted address. The same applies when a blacklisted address acts as a `checkpointDelegatee` and calls `claim()` on behalf of a non-blacklisted user, choosing the reward receiver:
   - https://github.com/resolv-im/resolv-contracts/blob/b5697a1020c8877a5d2d86ebd55edc7bc04913b7/core/contracts/staking/ResolvStakingV2.sol#L126
3. **The position itself stays liquid.** When `transferEnabled` is set, `stRESOLV` can be freely transferred or sold; the blacklisted staker also retains their `ERC20Votes` voting power and keeps accruing rewards, diluting the share of other stakers.
4. **Confiscation cannot reach staked funds.** `seizeFromBlacklist()` and `burnFromBlacklist()` operate on the direct `balanceOf()` of the blacklisted account, so RESOLV held by the staking contract and by the silo (pending withdrawals) is out of their reach.
5. **Front-running.** A user who observes `addToBlacklist()` in the public mempool can front-run it by depositing into staking, making their funds non-confiscatable while preserving the position and reward accrual.
6. **Staking on behalf of a blacklisted address.** `deposit(_amount, _receiver)` pulls RESOLV from `msg.sender`, so anyone can mint `stRESOLV` to a blacklisted `_receiver`, which then keeps accruing a position and rewards:
   - https://github.com/resolv-im/resolv-contracts/blob/b5697a1020c8877a5d2d86ebd55edc7bc04913b7/core/contracts/staking/ResolvStakingV2.sol#L288
   
   Similarly, `StakedTokenDistributor` maintains its own independent blacklist, and adding an address to the RESOLV blacklist does not block distributor claims staked on its behalf.

<div style="page-break-before: always"></div>

##### Recommendation

We recommend explicitly deciding whether staked positions must be covered by the blacklist. If so, consider checking `ResolvToken.blacklisted()` in `ResolvStakingV2` — at least for `msg.sender` / `_user` and for the `_receiver` of withdrawals and claims — and restricting `stRESOLV` transfers from/to blacklisted accounts. Regardless of that decision, we recommend submitting `addToBlacklist()` (and any subsequent `seizeFromBlacklist()`) through a private mempool (e.g., Flashbots Protect) to prevent front-running.

> **Client's Commentary:**
> There is no market for stRESOLV, and exits from staking go through a 14-day cooldown and are visible on-chain, so we will cover this with monitoring.

---

#### 4. A blacklisted address can still act as a spender



##### Status
Fixed in https://github.com/resolv-im/resolv-contracts/commit/42e9d3c8f14df11ecaab6dbd0554ed71690699b1

##### Description

The blacklist is enforced only in `ResolvToken._update()`, which checks the `from` and `to` addresses of a token movement but not the caller:
- https://github.com/resolv-im/resolv-contracts/blob/b5697a1020c8877a5d2d86ebd55edc7bc04913b7/core/contracts/ResolvToken.sol#L60-L63

As a result, a blacklisted address remains fully functional as a spender:
1. **Allowances can still be spent.** A blacklisted spender can call `transferFrom(victim, cleanAddress, amount)` using previously granted allowances, since neither `victim` nor `cleanAddress` is blacklisted. The typical reason to blacklist an address is a drainer contract holding allowances from phishing victims — such a contract keeps pulling victims' tokens to fresh addresses after being blacklisted.
2. **New allowances remain usable.** Since `approve()` and `permit()` do not check the spender, the same applies to allowances granted after the address was blacklisted (e.g., via phishing permit signatures).


##### Recommendation

We recommend additionally checking `msg.sender` against the blacklist in `ResolvToken._update()`, which blocks a blacklisted spender from moving tokens via `transferFrom()`.

Note that this check covers direct spenders only: a blacklisted spender can still pull victims' tokens through approval managers such as Permit2, since in that case the token sees Permit2, not the blacklisted spender, as `msg.sender`. This limitation cannot be addressed at the token level.

---

## 3. About MixBytes

**MixBytes** is a blockchain security firm specializing in the analysis of decentralized protocols and smart contract systems.

The company helps Web3 teams build resilient protocol architecture, smart contract logic, and economic mechanisms through a combination of AI-assisted analysis and senior human expertise.

Rather than focusing solely on one-time audits before deployment, MixBytes works with protocols across their entire lifecycle — from early architecture design to production audits and ongoing protocol evolution.

Our team consists of experienced security researchers, engineers, and protocol analysts with deep expertise in DeFi systems, adversarial protocol analysis, and smart contract security.

Over the years, MixBytes has worked with many of the most widely used protocols in the ecosystem, including **Lido**, **Aave**, **Curve**, **1inch**, **OKX**, **Mantle**, **Fluid**, **Gearbox**, **Resolv**, and others, helping teams identify vulnerabilities, strengthen protocol design, and improve the robustness of decentralized systems.

To enhance analysis efficiency and coverage, MixBytes also develops and uses internal AI-assisted tooling that helps surface potential risk signals during development and code review. These tools augment the work of senior auditors but do not replace expert analysis.

### Protocol Security Lifecycle

MixBytes supports protocols across the full lifecycle of their development and operation.
- **Design Review.** Independent assessment of protocol architecture and economic design before critical decisions are embedded in production code.
- **AI Tooling.** AI-assisted analysis integrated into development workflows to surface potential risk signals during protocol development.
- **Smart Contract Audit.** Comprehensive manual verification of smart contract logic and protocol invariants before production deployment.
- **Security Retainer.** Continuous expert support for protocol upgrades, integrations, governance changes, and evolving attack surfaces after launch.

### Contacts

- [**Website**](https://mixbytes.io/)
- [**GitHub**](https://github.com/mixbytes/audits_public)
- [**X**](https://x.com/MixBytes)
- **Mail:** [hello@mixbytes.io](mailto:hello@mixbytes.io)

