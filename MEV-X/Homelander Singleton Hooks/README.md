# MEV-X Homelander Singleton Hooks Security Audit Report

###### tags: `MEV-X`, `Homelander`

## 1. Introduction

### 1.1 Disclaimer
The audit makes no statements or warranties regarding the utility, safety, or security of the code, the suitability of the business model, investment advice, endorsement of the platform or its products, the regulatory regime for the business model, or any other claims about the fitness of the contracts for a particular purpose or their bug-free status. 
    
    

### 1.2 Executive Summary

MEV-X Homelander Singleton Hooks are two hook contracts, one for Uniswap V4 and one for PancakeSwap Infinity CL. Each hook is a single non-upgradeable contract that serves every pool created with it, and anyone can create such a pool. The hook sets the LP fee of each swap. After a user's swap it asks the MEV-X router for an arbitrage route and has the MEV-X executor run it in the same transaction, as a backrun. It donates a configurable share of the profit to the pool's liquidity providers and sends the rest to the MEV-X profit distributor.

The router, the executor and the distributor are separate contracts of the MEV-X team, set by the hook admin and trusted by the hooks. The hooks call them with a gas limit and swallow their failures, so that a user's swap completes whatever they do. A per-pool hard mode instead reverts a swap whose transaction left the backrun too little gas.

The engagement took 2 team days. It covered the two hooks, the factory that deploys them, their interfaces and the constants file of the `MEV-X-Homelander` repository. The audit team reviewed the code manually and ran the project's tests. It also wrote targeted tests for candidate issues, on local deployments of both AMMs and on a fork of one deployment chain with the deployed MEV-X contracts, and used AI-assisted candidate generation with manual triage.

#### Scope Limitations

The audit was limited to the files listed in the scope. Tests, deployment scripts and configuration, the other contracts of the repository, the MEV-X router, executor and profit distributor, the Uniswap V4 and PancakeSwap Infinity contracts and the base contracts that the hooks inherit were not audited. They were reviewed only as far as needed to assess how the in-scope code interacts with them.

#### Review Coverage

In addition to the audit team's EVM security checklist, the review covered the following questions specific to this codebase:

- Can anyone take or redirect backrun profit or a hook's balance, other than through the split between the pool's liquidity providers and the distributor?
- Can a failure of the router, the executor or the distributor, or a third party, make a user's swap revert or run out of gas?
- Can a swapper avoid the backrun of its swap, and does hard mode revert only swaps that left the backrun too little gas?
- Can a swapper pay a lower LP fee than the pool's configuration sets, or change the fee of another account's swap?
- Does the LP donation settle to zero inside the swapper's unlock, for ERC-20 tokens and for the native currency?
- Can anyone but the AMM call the hook's callbacks, start a nested backrun, or use its own pool to affect another pool?
- Can the holder of a per-pool role act on another pool or obtain a role?
- Can a deployment through the factory be taken over, or end with other parameters or permissions than intended?

#### Additional Attack Hypotheses

In addition to the issues described in this report, the audit examined the following attack hypotheses, which did not hold:

- Whether tokens or native currency already held by a hook could be paid out as the profit of a later backrun. Profit is the change of the hook's balance across the executor call, and the hook pays out exactly that amount.
- Whether a swapper could starve the router's dynamic fee query of gas so that the static fee applies. Such a query leaves too little gas to finish the swap: across 181 gas limits every swap that completed paid the dynamic fee.
- Whether a successful answer of the router or the executor with malformed data could revert a user's swap. Every such answer is decoded inside the gas-limited self-call, whose failure only emits `BackrunFailed`.
- Whether a transfer of 1 wei of a token to the AMM or to the hook ahead of the swap could make the LP donation fail. It changed nothing for ERC-20 or native donations.

#### Deployment Requirements

The audit team will verify the following on the deployed contracts and their initial configuration before issuing the final report:

- Each hook is wired to the pool manager of its AMM, the intended admin, and the intended router, executor and distributor, each holding code, because the hook's address does not depend on them.
- The defaults of each hook and the configuration of every existing pool, hard mode included, have the intended values, because a pool keeps the values it was created with.
- Each hook is listed in the MEV-X plugin registry and every existing pool is known to the router, because a hook registers each pool once and the router accepts the registration only from a listed hook.
- Each hook has the executor in `backrunSkippedAllPools`, because otherwise a backrun route of one hook that passes through a pool of another hook starts a second backrun there and the first one fails.

#### Additional Notes

The following observations concern the interaction of the hooks with the MEV-X router and executor, which are outside the scope of this audit. Whether each of them matters depends on how these contracts build and execute backruns.

- Hard mode reverts a swap only when its failed backrun hands back at most (1 + `outOfGasDepth`)/64 of the gas, 9/64 by default. When the executor nests each hop of a route inside the previous pool's callback, a backrun that ran out of gas can hand back more, so its swap completes without the backrun, even at a node's gas estimate.
- A hard-mode swap sent with a node's gas estimate reverts when a backrun opens between the estimate and inclusion, because the estimate covers the swap without the backrun. A market move of 0.1% or a small swap placed in front of it is enough.
- A higher `outOfGasDepth` makes hard mode revert swaps whose backrun failed for a reason other than gas after using most of its gas, so no value of it separates the two kinds of failure.
- Just-in-time liquidity can capture part of the LP donation within the transaction that triggers the backrun, without supplying tokens. At an LP share of 100% of the profit, on a pool whose price lags the market, this returns more than the same arbitrage made by the attacker itself, because the executor pays no pool fee.
- A backrun that fails for a reason other than gas does not revert the swap, even in hard mode. A swapper can cause this at no cost by swapping inside the callback of a Uniswap V3 pool on the route, which the executor then finds locked.
- The backrun runs on the swapper's gas, and the hooks do not weigh that gas against its profit, because the router's answer carries no expected profit.
- Tokens sent to a hook outside a backrun stay there. So does anything that the executor delivers in a token other than the profit token, or on a route that it reports as not executed.
- Nothing is donated when the profit token is not a currency of the pool. The profit token is the route's start token, so a native-currency pool whose routes start in the wrapped native token pays its LPs nothing.
- The executor pays no LP fee on the pools of the hook whose backrun is running, including pools that a route only passes through, whose LPs get no share of the profit.
- Hard mode judges a failed backrun by the gas it hands back, and EIP-8037, scheduled for Ethereum's next hard fork, makes a reverted call also hand back the gas charged for the storage slots it created. A backrun that ran out of gas may then hand back more, and its swap completes without it. The hard fork has no activation date yet; for background, see [EIP-8037](https://eips.ethereum.org/EIPS/eip-8037) and [Glamsterdam Hard Fork: When Spent Gas Comes Back](https://www.chainsecurity.com/blog/glamsterdam-gas/index.html).

Overall, the two hooks are compact, differ only where the AMMs differ, and consistently keep failures of the MEV-X contracts away from the user's swap. Much of the remaining risk lies in the behaviour of the router, the executor and the distributor. The High finding should be fixed, the other findings addressed and the deployment requirements met before the hooks are deployed.

Based on the re-audit of commit `96919f64bdc9c671ab77c200637df33600c12853`, all findings of the audit are either fixed or acknowledged. The re-audit added two Low findings, which do not block the deployment. Hard mode now reverts a swap that would be backrun when the swap brings less than `callGasBudget` of gas, so the Additional Notes about `outOfGasDepth` and EIP-8037 no longer apply. The revision is considered ready for deployment, provided that the deployment requirements are met.

Based on the re-audit of commit `66696e2e688bccea80ad719b5cc3c59a2fc8f10b`, all findings of the audit and of the re-audit are either fixed or acknowledged. The fix adds lists that apply to all pools of a hook, through which the admin decides which addresses, the executor included, pay no LP fee, are not backrun or are exempt from hard mode. As of this re-audit, the deployed executor refuses swaps from other callers. The revision is considered ready for deployment, provided that the deployment requirements are met.

### 1.3 Project Overview

#### Summary

Title | Description
--- | ---
Client | MEV-X
Category | DEX
Project | Homelander Singleton Hooks
Type | Solidity
Platform | EVM
Timeline | 20.11.2026 - 18.12.2026

#### Scope of Audit

File | Link
--- | ---
contracts/singleton_hook/HomelanderUniV4SingletonHook.sol | [HomelanderUniV4SingletonHook.sol](https://github.com/mev-x-project/MEV-X-Homelander/blob/1a566a116dc31762cc77145ca85a692ffff05e65/contracts/singleton_hook/HomelanderUniV4SingletonHook.sol)
contracts/singleton_hook/HomelanderPancakeInfinitySingletonHook.sol | [HomelanderPancakeInfinitySingletonHook.sol](https://github.com/mev-x-project/MEV-X-Homelander/blob/1a566a116dc31762cc77145ca85a692ffff05e65/contracts/singleton_hook/HomelanderPancakeInfinitySingletonHook.sol)
contracts/singleton_hook/SingletonHookFactory.sol | [SingletonHookFactory.sol](https://github.com/mev-x-project/MEV-X-Homelander/blob/1a566a116dc31762cc77145ca85a692ffff05e65/contracts/singleton_hook/SingletonHookFactory.sol)
contracts/singleton_hook/interfaces/ISingletonHookFactory.sol | [ISingletonHookFactory.sol](https://github.com/mev-x-project/MEV-X-Homelander/blob/1a566a116dc31762cc77145ca85a692ffff05e65/contracts/singleton_hook/interfaces/ISingletonHookFactory.sol)
contracts/singleton_hook/interfaces/IMevxDynamicFeeSource.sol | [IMevxDynamicFeeSource.sol](https://github.com/mev-x-project/MEV-X-Homelander/blob/1a566a116dc31762cc77145ca85a692ffff05e65/contracts/singleton_hook/interfaces/IMevxDynamicFeeSource.sol)
contracts/singleton_hook/interfaces/IMevxExecutorWithStatus.sol | [IMevxExecutorWithStatus.sol](https://github.com/mev-x-project/MEV-X-Homelander/blob/1a566a116dc31762cc77145ca85a692ffff05e65/contracts/singleton_hook/interfaces/IMevxExecutorWithStatus.sol)
contracts/interfaces/IMevxRouter.sol | [IMevxRouter.sol](https://github.com/mev-x-project/MEV-X-Homelander/blob/1a566a116dc31762cc77145ca85a692ffff05e65/contracts/interfaces/IMevxRouter.sol)
contracts/interfaces/IMevxExecutor.sol | [IMevxExecutor.sol](https://github.com/mev-x-project/MEV-X-Homelander/blob/1a566a116dc31762cc77145ca85a692ffff05e65/contracts/interfaces/IMevxExecutor.sol)
contracts/interfaces/IProfitDistributor.sol | [IProfitDistributor.sol](https://github.com/mev-x-project/MEV-X-Homelander/blob/1a566a116dc31762cc77145ca85a692ffff05e65/contracts/interfaces/IProfitDistributor.sol)
contracts/Constants.sol | [Constants.sol](https://github.com/mev-x-project/MEV-X-Homelander/blob/1a566a116dc31762cc77145ca85a692ffff05e65/contracts/Constants.sol)

#### Versions Log

Date | Commit Hash | Note
--- | --- | ---
20.11.2026 | 1a566a116dc31762cc77145ca85a692ffff05e65 | Initial Commit
30.11.2026 | 38bf5716afdefe0924e871d429a7cf9862de0c9a | Commit for Re-audit
15.12.2026 | 96919f64bdc9c671ab77c200637df33600c12853 | Commit for 2nd Re-audit
17.12.2026 | 66696e2e688bccea80ad719b5cc3c59a2fc8f10b | Deployment Commit


#### Mainnet Deployments

Contract| Address | Blockchain
--- | --- | ---
| HomelanderUniV4SingletonHook | [0x5B9251d408C168dD00B8E1028D8E71fC6Da7F0c0](https://etherscan.io/address/0x5B9251d408C168dD00B8E1028D8E71fC6Da7F0c0) | Ethereum |
| HomelanderUniV4SingletonHook | [0x5B9251d408C168dD00B8E1028D8E71fC6Da7F0c0](https://basescan.org/address/0x5B9251d408C168dD00B8E1028D8E71fC6Da7F0c0) | Base |
| HomelanderUniV4SingletonHook | [0x5B9251d408C168dD00B8E1028D8E71fC6Da7F0c0](https://bscscan.com/address/0x5B9251d408C168dD00B8E1028D8E71fC6Da7F0c0) | BNB Chain |
| HomelanderUniV4SingletonHook | [0x5B9251d408C168dD00B8E1028D8E71fC6Da7F0c0](https://robin.etherscan.io/address/0x5B9251d408C168dD00B8E1028D8E71fC6Da7F0c0) | Robinhood Chain |
| HomelanderUniV4SingletonHook | [0x5B9251d408C168dD00B8E1028D8E71fC6Da7F0c0](https://polygonscan.com/address/0x5B9251d408C168dD00B8E1028D8E71fC6Da7F0c0) | Polygon |
| HomelanderUniV4SingletonHook | [0x5B9251d408C168dD00B8E1028D8E71fC6Da7F0c0](https://arbiscan.io/address/0x5B9251d408C168dD00B8E1028D8E71fC6Da7F0c0) | Arbitrum One |
| HomelanderUniV4SingletonHook | [0x5B9251d408C168dD00B8E1028D8E71fC6Da7F0c0](https://uniscan.xyz/address/0x5B9251d408C168dD00B8E1028D8E71fC6Da7F0c0) | Unichain |
| HomelanderUniV4SingletonHook | [0x5B9251d408C168dD00B8E1028D8E71fC6Da7F0c0](https://snowscan.xyz/address/0x5B9251d408C168dD00B8E1028D8E71fC6Da7F0c0) | Avalanche C-Chain |
| HomelanderUniV4SingletonHook | [0x5B9251d408C168dD00B8E1028D8E71fC6Da7F0c0](https://hyperevmscan.io/address/0x5B9251d408C168dD00B8E1028D8E71fC6Da7F0c0) | HyperEVM |
| HomelanderPancakeInfinitySingletonHook | [0x6107dE82E5895fa72A90F569478530429719D694](https://basescan.org/address/0x6107dE82E5895fa72A90F569478530429719D694) | Base |
| HomelanderPancakeInfinitySingletonHook | [0x6107dE82E5895fa72A90F569478530429719D694](https://bscscan.com/address/0x6107dE82E5895fa72A90F569478530429719D694) | BNB Chain |
| HomelanderPancakeInfinitySingletonHook | [0x6107dE82E5895fa72A90F569478530429719D694](https://robin.etherscan.io/address/0x6107dE82E5895fa72A90F569478530429719D694) | Robinhood Chain |
| SingletonHookFactory | [0xB972d7effAe885202C0DE695108fd659fe0C7f40](https://etherscan.io/address/0xB972d7effAe885202C0DE695108fd659fe0C7f40) | Ethereum |
| SingletonHookFactory | [0xB972d7effAe885202C0DE695108fd659fe0C7f40](https://basescan.org/address/0xB972d7effAe885202C0DE695108fd659fe0C7f40) | Base |
| SingletonHookFactory | [0xB972d7effAe885202C0DE695108fd659fe0C7f40](https://bscscan.com/address/0xB972d7effAe885202C0DE695108fd659fe0C7f40) | BNB Chain |
| SingletonHookFactory | [0xB972d7effAe885202C0DE695108fd659fe0C7f40](https://robin.etherscan.io/address/0xB972d7effAe885202C0DE695108fd659fe0C7f40) | Robinhood Chain |
| SingletonHookFactory | [0xB972d7effAe885202C0DE695108fd659fe0C7f40](https://polygonscan.com/address/0xB972d7effAe885202C0DE695108fd659fe0C7f40) | Polygon |
| SingletonHookFactory | [0xB972d7effAe885202C0DE695108fd659fe0C7f40](https://arbiscan.io/address/0xB972d7effAe885202C0DE695108fd659fe0C7f40) | Arbitrum One |
| SingletonHookFactory | [0xB972d7effAe885202C0DE695108fd659fe0C7f40](https://uniscan.xyz/address/0xB972d7effAe885202C0DE695108fd659fe0C7f40) | Unichain |
| SingletonHookFactory | [0xB972d7effAe885202C0DE695108fd659fe0C7f40](https://snowscan.xyz/address/0xB972d7effAe885202C0DE695108fd659fe0C7f40) | Avalanche C-Chain |
| SingletonHookFactory | [0xB972d7effAe885202C0DE695108fd659fe0C7f40](https://hyperevmscan.io/address/0xB972d7effAe885202C0DE695108fd659fe0C7f40) | HyperEVM |

The deployed bytecode of each contract matches the bytecode compiled from commit `66696e2e688bccea80ad719b5cc3c59a2fc8f10b` with the same compiler version and settings, apart from the metadata hash, which reflects the layout of the source files.

The deployment requirements listed in the Executive Summary were verified on the contracts above as of 18 December 2026, 06:57 UTC (Ethereum block 26655585, Base block 71933372, BNB Chain block 140021116, Robinhood Chain block 140939806, Polygon block 99247729, Arbitrum One block 534395331, Unichain block 66828775, Avalanche C-Chain block 103434560, HyperEVM block 54208642):

- Each hook is wired as required: on every chain it uses the pool manager of its AMM listed in the Uniswap and PancakeSwap documentation, and the router, the executor and the distributor it calls are proxies holding code.
- The admin of every hook is the externally owned account that administered the hooks of the audited commit, with no delay on transferring the admin role, and no other role is granted. A compromise of this key puts no funds of pool users at risk, but the admin should still be moved to a multisig, as a compromised key would mean redeploying the hooks.
- The defaults of both hooks match the values the client provided, and no pool has been created on either hook yet. On every chain a new pool gets a fee of 0.01%, 0.05%, 0.25%, 0.3% or 1% for tick spacing 1, 10, 50, 60 or 200 and 0.3% otherwise, a 50% LP share of the backrun profit, a call gas budget of 1,000,000 and hard mode off.
- Both hooks are listed in the MEV-X plugin registry that the executor of each chain checks.
- Each hook has the executor of its chain in `backrunSkippedAllPools` and no other account, and sets no fee override in `feeOverridePlusOneAllPools`. Its `hardModeSkippedAllPools` holds only quoter contracts, which simulate swaps without executing them, among them the quoters from the Uniswap and PancakeSwap documentation.
- The executor of every chain refuses swaps from other callers.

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
| **High**     | 1 |
| **Medium**   | 0 |
| **Low**      | 5 |

## 2. Findings Report

### 2.1 Critical

NOT FOUND

---

### 2.2 High

#### 1. Any trader can swap through the executor without LP fee or backrun

##### Status
Fixed in https://github.com/mev-x-project/MEV-X-Homelander/commit/38bf5716afdefe0924e871d429a7cf9862de0c9a

##### Description

Any trader can swap on a pool of either hook without paying the LP fee and without being backrun, by having the MEV-X executor make the swap. `getFee` returns a zero fee and `_afterSwap` skips the backrun whenever the sender of the swap is the executor ([`HomelanderUniV4SingletonHook.sol:296`](https://github.com/mev-x-project/MEV-X-Homelander/blob/1a566a116dc31762cc77145ca85a692ffff05e65/contracts/singleton_hook/HomelanderUniV4SingletonHook.sol#L296), [`HomelanderUniV4SingletonHook.sol:383-388`](https://github.com/mev-x-project/MEV-X-Homelander/blob/1a566a116dc31762cc77145ca85a692ffff05e65/contracts/singleton_hook/HomelanderUniV4SingletonHook.sol#L383-L388), [`HomelanderPancakeInfinitySingletonHook.sol:297`](https://github.com/mev-x-project/MEV-X-Homelander/blob/1a566a116dc31762cc77145ca85a692ffff05e65/contracts/singleton_hook/HomelanderPancakeInfinitySingletonHook.sol#L297), [`HomelanderPancakeInfinitySingletonHook.sol:387-392`](https://github.com/mev-x-project/MEV-X-Homelander/blob/1a566a116dc31762cc77145ca85a692ffff05e65/contracts/singleton_hook/HomelanderPancakeInfinitySingletonHook.sol#L387-L392)). The exemption is meant for the swaps that the executor makes inside the hook's own backrun. The hooks, however, check only the address of the sender and not whether their backrun is running.

The deployed executor makes swaps for any caller and sends the output to the address that the caller names. Its check that only plugins listed in the MEV-X registry may call it covers the functions that run a backrun route, not its swap functions. A trader can therefore have its swap on a hook pool made by the executor within one transaction. The executor holds no balance of its own, so the cost falls on the pool and not on the executor.

For example, a swap of 100,000 USDC on a pool with a 0.3% fee pays 300 USDC to the LPs when sent directly and nothing when made through the executor. Such a swap is also not backrun, so the distributor and the LPs get no share of the arbitrage that follows it. Arbitrageurs gain the most, since they can trade a hook pool against other markets at no fee, while the fee is what normally compensates the LPs for such trades. Any aggregator that looks for the cheapest path has the same reason to use it. Until the hooks are fixed, the hook admin can stop this only by setting an executor whose swap functions refuse other callers.

The impact is medium: every swap made this way takes the fee that the LPs would earn and the backrun income of the distributor and the LPs, while the LPs' deposits stay intact. The likelihood is high: any trader gains from it, and the deployed executor allows it. Hence, the severity is High.

##### Recommendation

We recommend granting the zero fee and skipping the backrun only for the executor's swaps made during the hook's own backrun. For example, `runArbitrage` of both hooks can set a transient flag around the `executeRouteWithStatus` call, which `getFee` and `_afterSwap` check together with the sender.

> **Client's Commentary:**
> The executor's entry functions are guarded by the registry: only registered callers can start a route. The entry function sets a transient flag for the duration of the route in the same way as the proposed fix, and the executor's swap steps and callbacks revert while no route is active. So the executor itself cannot be used to swap on our pools from outside.
>
>Still, the hook should not rely on the executor's internals, so that a future change or bug in the executor cannot reopen this issue. We implemented the proposed fix in the hook as well: runArbitrage sets a transient flag around executeRouteWithStatus, and getFee returns 0 for the executor, and afterSwap skips the backrun for it, only while that flag is set. Any other swap that comes from the executor pays the pool fee and is backrun like a regular swap. The flag is restored to its previous value when the executor returns, so a backrun nested in another one (third-party code inside the route swapping on a pool of the hook) cannot clear the outer one's flag.

---

### 2.3 Medium

NOT FOUND

---

### 2.4 Low

#### 1. Pool creation can leave the pool unregistered with the router

##### Status
Acknowledged

##### Description

A pool created on either hook can stay unregistered with the MEV-X router, and its swaps are then never backrun. `_afterInitialize` calls `initializePoolExternally` on the gas left in the creator's transaction and ignores the result ([`HomelanderUniV4SingletonHook.sol:356-358`](https://github.com/mev-x-project/MEV-X-Homelander/blob/1a566a116dc31762cc77145ca85a692ffff05e65/contracts/singleton_hook/HomelanderUniV4SingletonHook.sol#L356-L358), [`HomelanderPancakeInfinitySingletonHook.sol:360-362`](https://github.com/mev-x-project/MEV-X-Homelander/blob/1a566a116dc31762cc77145ca85a692ffff05e65/contracts/singleton_hook/HomelanderPancakeInfinitySingletonHook.sol#L360-L362)). With the deployed router, a creation on the Uniswap V4 hook sent with a node's gas estimate leaves the pool unregistered, and so does every creation before the hook is listed in the MEV-X plugin registry.

The router rejects the arbitrage check for an unknown pool, which `runArbitrage` reads as no arbitrage ([`HomelanderUniV4SingletonHook.sol:420-423`](https://github.com/mev-x-project/MEV-X-Homelander/blob/1a566a116dc31762cc77145ca85a692ffff05e65/contracts/singleton_hook/HomelanderUniV4SingletonHook.sol#L420-L423)), so the pool's swaps emit no `BackrunFailed` and do not revert in hard mode. The distributor and the LPs lose their shares. The hook cannot repeat the registration and a pool cannot be initialized twice, so only the router's owner can register the pool. A new router set by `setMevxRouter` likewise receives no registration for existing pools ([`HomelanderUniV4SingletonHook.sol:176-180`](https://github.com/mev-x-project/MEV-X-Homelander/blob/1a566a116dc31762cc77145ca85a692ffff05e65/contracts/singleton_hook/HomelanderUniV4SingletonHook.sol#L176-L180)).

##### Recommendation

We recommend reverting pool creation in `_afterInitialize` of both hooks when the `initializePoolExternally` call reverts.

> **Client's Commentary:**
> Registration in the router is best-effort by design: a failed initializePoolExternally must never block pool creation. If a pool is not registered, the router owner registers it manually. Until then the pool works normally, only without backruns.

---

#### 2. Native LP donation may fail under a swapper's pending sync

##### Status
Fixed in https://github.com/mev-x-project/MEV-X-Homelander/commit/38bf5716afdefe0924e871d429a7cf9862de0c9a

##### Description

When the backrun profit is paid in the native currency, an ERC-20 sync that the swapper left pending in the AMM makes the LP donation fail, and the LP share goes to the distributor. `donateAndSettle` settles a native donation with `settle{value: amount}()` without calling `sync` first, unlike its ERC-20 branch ([`HomelanderUniV4SingletonHook.sol:494-499`](https://github.com/mev-x-project/MEV-X-Homelander/blob/1a566a116dc31762cc77145ca85a692ffff05e65/contracts/singleton_hook/HomelanderUniV4SingletonHook.sol#L494-L499), [`HomelanderPancakeInfinitySingletonHook.sol:498-503`](https://github.com/mev-x-project/MEV-X-Homelander/blob/1a566a116dc31762cc77145ca85a692ffff05e65/contracts/singleton_hook/HomelanderPancakeInfinitySingletonHook.sol#L498-L503)). Both AMMs keep one synced currency per transaction, a settlement with native value reverts while an ERC-20 is synced, and `_donateToPool` catches the revert and returns zero ([`HomelanderUniV4SingletonHook.sol:481-485`](https://github.com/mev-x-project/MEV-X-Homelander/blob/1a566a116dc31762cc77145ca85a692ffff05e65/contracts/singleton_hook/HomelanderUniV4SingletonHook.sol#L481-L485)). The sync is still pending at the donation only when two conditions hold. First, the swapper synced an ERC-20 on the AMM before its swap, as a caller does when it transfers its input ahead of the swap and settles afterwards. Second, the backrun pays the profit in the native currency and neither calls `sync` nor settles an ERC-20 on that AMM, for example when its legs there net out and it only takes the profit.

##### Recommendation

We recommend calling `sync` with the native currency before `settle{value: amount}()` in `donateAndSettle` of both hooks.

> **Client's Commentary:**
> The issue was wider than the native donation path. A caller that keeps a currency synced across the swap (sync, transfer input, swap, settle later) had its sync consumed or reset by the settlements of the backrun: the executor settles and syncs in every Uniswap V4 / Infinity step, and the ERC20 donation path also syncs. The caller's later settle() then credited nothing, and the swap reverted with CurrencyNotSettled whenever a backrun ran.
The suggested sync(native) fixes the donation but not the caller: it clears the caller's pending sync too, and the caller's swap still reverts. So instead of changing the donation path, afterSwap now sets a pending sync aside. If a non-native currency is synced, the hook settles the amount the caller has already paid before the backrun, or resets the sync if nothing has been paid yet. After the backrun and the donation the hook takes the settled amount, syncs the currency again and transfers the amount back, so the caller's settle() is credited exactly what it paid. A native sync needs nothing.
---

#### 3. Soft-mode swaps sent with the gas limit from `eth_estimateGas` are not backrun

##### Status
Acknowledged

##### Description

Both hooks are integrated with `MevxRouter`, and with its current version the integration does not work for pools in soft mode. A soft-mode swap starts the backrun on whatever gas its transaction has left, up to `callGasBudget` ([`HomelanderUniV4SingletonHook.sol:390-394`](https://github.com/mev-x-project/MEV-X-Homelander/blob/1a566a116dc31762cc77145ca85a692ffff05e65/contracts/singleton_hook/HomelanderUniV4SingletonHook.sol#L390-L394), [`HomelanderPancakeInfinitySingletonHook.sol:394-398`](https://github.com/mev-x-project/MEV-X-Homelander/blob/1a566a116dc31762cc77145ca85a692ffff05e65/contracts/singleton_hook/HomelanderPancakeInfinitySingletonHook.sol#L394-L398)). When less than about 800,000 gas reaches the router, `constructArbitrageRoute` returns `false` early and does not evaluate the backrun conditions. `runArbitrage` reads this as no arbitrage, so the swap completes without a backrun and without `BackrunFailed` ([`HomelanderUniV4SingletonHook.sol:433-442`](https://github.com/mev-x-project/MEV-X-Homelander/blob/1a566a116dc31762cc77145ca85a692ffff05e65/contracts/singleton_hook/HomelanderUniV4SingletonHook.sol#L433-L442), [`HomelanderPancakeInfinitySingletonHook.sol:437-446`](https://github.com/mev-x-project/MEV-X-Homelander/blob/1a566a116dc31762cc77145ca85a692ffff05e65/contracts/singleton_hook/HomelanderPancakeInfinitySingletonHook.sol#L437-L446)). Gas limits taken from `eth_estimateGas`, which wallets and routers commonly use, cover the swap but not this margin. As a result, a soft-mode swap is backrun only when its sender sets a gas limit well above a node's estimate, such as a constant above about 1,000,000 or a multiplier of about 2. The distributor and the LPs earn nothing from the other swaps.

##### Recommendation

We recommend reconsidering the interaction between the hooks and `MevxRouter` so that a soft-mode backrun does not depend on the gas limit chosen by standard gas estimation.

> **Client's Commentary:**
> Through our tests we see that estimateGas still settles on a gas limit that does not revert the transaction but leaves the backrun unexecuted due to insufficient gas. The check was created so that no gas is spent on a backrun that would fail anyway. The parameter is changeable, and the router owner now sets it per hook.

---

#### 4. Executor swaps of other MEV-X routes start nested backruns

##### Status
Fixed in https://github.com/mev-x-project/MEV-X-Homelander/commit/66696e2e688bccea80ad719b5cc3c59a2fc8f10b

##### Description

A backrun route of one hook can pass through a pool of another hook that uses the same executor, for example a route of the Uniswap V4 hook through a pool of the PancakeSwap hook. Each hook exempts the executor's swap from the LP fee and from the backrun only while its own backrun is running ([`HomelanderUniV4SingletonHook.sol:318`](https://github.com/mev-x-project/MEV-X-Homelander/blob/96919f64bdc9c671ab77c200637df33600c12853/contracts/singleton_hook/HomelanderUniV4SingletonHook.sol#L318), [`HomelanderUniV4SingletonHook.sol:406-411`](https://github.com/mev-x-project/MEV-X-Homelander/blob/96919f64bdc9c671ab77c200637df33600c12853/contracts/singleton_hook/HomelanderUniV4SingletonHook.sol#L406-L411), [`HomelanderPancakeInfinitySingletonHook.sol:316`](https://github.com/mev-x-project/MEV-X-Homelander/blob/96919f64bdc9c671ab77c200637df33600c12853/contracts/singleton_hook/HomelanderPancakeInfinitySingletonHook.sol#L316), [`HomelanderPancakeInfinitySingletonHook.sol:407-412`](https://github.com/mev-x-project/MEV-X-Homelander/blob/96919f64bdc9c671ab77c200637df33600c12853/contracts/singleton_hook/HomelanderPancakeInfinitySingletonHook.sol#L407-L412)). The second hook therefore treats the executor's swap on its pool as a regular swap: the swap pays the LP fee, and the second hook starts its own backrun inside the first one. This nested backrun makes the first backrun fail, and the user's swap completes without it. In hard mode the second hook reverts the executor's swap, because inside the first backrun there is less gas than its budget. If the second pool has its own route book, in either mode, the nested backrun takes the tokens the executor needs to pay for its swap on that pool. Such routes are set by the router's owner.

##### Recommendation

We recommend keeping the backrun flag in the factory instead of in each hook. Every hook deployed by the factory sets the flag for its executor around `executeRouteWithStatus`, and `getFee` and `_afterSwap` exempt a swap of the executor while the factory's flag for that executor is set. The factory should accept the flag only from the hooks it deployed.

> **Client's Commentary:**
> Fixed in 66696e2. We plan one hook per protocol per chain (one Uniswap V4 hook and one PancakeSwap Infinity hook), all sharing the chain's executor. We decided to keep the flag per hook and to put the executor on the backrun skip list for all pools of every hook instead.
>
> 66696e2 adds skip lists and fee overrides that apply to all pools (setBackrunSkipAllPools, setHardModeSkipAllPools, setFeeOverrideAllPools). With the executor on the backrun skip list for all pools, a swap the executor makes in a pool of another hook returns from afterSwap before the hard mode check and before any backrun.

---

#### 5. A backrun that runs out of gas reverts the user's swap

##### Status
Acknowledged

##### Description

When a backrun runs out of gas, the user's whole swap reverts, because the hook keeps no gas for the rest of the swap. `_afterSwap` gives the self-call `callGasBudget`, or all but 1/64 of the gas left when the transaction has less ([`HomelanderUniV4SingletonHook.sol:420-426`](https://github.com/mev-x-project/MEV-X-Homelander/blob/96919f64bdc9c671ab77c200637df33600c12853/contracts/singleton_hook/HomelanderUniV4SingletonHook.sol#L420-L426), [`HomelanderPancakeInfinitySingletonHook.sol:421-427`](https://github.com/mev-x-project/MEV-X-Homelander/blob/96919f64bdc9c671ab77c200637df33600c12853/contracts/singleton_hook/HomelanderPancakeInfinitySingletonHook.sol#L421-L427)), so a backrun that spends it all leaves the hook only that 1/64.

In soft mode, anyone can cause this for a pending swap with a small trade on another pool of the route: the trade opens a backrun, and the backrun runs out of the swap's gas. In hard mode, a swap sent with its gas estimate can revert when the backrun costs more than the budget at inclusion.

##### Recommendation

We recommend keeping a fixed gas reserve for the rest of the swap: compare `callGasBudget` with the gas left minus the reserve, and give the self-call at most that amount. The gas estimate of a hard-mode swap then grows by the reserve.

> **Client's Commentary:**
> Acknowledged. We do not add a fixed reserve. The gas the rest of a swap needs depends on the caller (router, multicall, settlement and transfers after the swap), so no single constant fits every caller. A small reserve does not protect such callers, and a large one raises the gas every hard-mode swap must bring and leaves less gas to the backrun in soft mode.
>
> The backrun's gas is capped by callGasBudget, so its cost is bounded and known in advance. A sender who adds a margin above the swap and the budget is guaranteed that this margin stays available to complete the swap.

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