# Gearbox Protocol Midas Integration Update Security Audit Report 

###### tags: `Gearbox`

## 1. Introduction

### 1.1 Disclaimer
The audit makes no statements or warranties regarding the utility, safety, or security of the code, the suitability of the business model, investment advice, endorsement of the platform or its products, the regulatory regime for the business model, or any other claims about the fitness of the contracts for a particular purpose or their bug-free status. 
    

    

### 1.2 Executive Summary

Gearbox is a lending protocol in which a borrower takes a loan from a pool into a Credit Account and uses it in external protocols through adapters allowed for its market. Its `integrations-v3` repository holds these adapters and their helper contracts. The scope of this audit is its Midas integration, which lets Credit Accounts buy and redeem mTokens at the Midas vaults.

In scope, `MidasIssuanceVaultAdapter` and `MidasRedemptionVaultAdapter` pass instant purchases and redemptions to the vaults. For a delayed request, `MidasDepositGateway` or `MidasRedemptionGateway`, called through its adapter, creates a clone (`MidasDepositor` or `MidasRedeemer`) that files the request and receives its payout. The gateway's phantom token reports to Gearbox, as the account's collateral, what the clone is expected to receive and, once Midas has paid, what it holds. `MidasLiquidator` lets a liquidator take the clones of a liquidated account, `MidasAliasedLossPolicyV3` refuses liquidations with a loss while a request of the account is rejected, and `MidasDegenNFT` lets only addresses greenlisted by Midas open Credit Accounts. Gearbox core, which values the collateral and runs liquidations, and the Midas vaults, whose administrator approves or rejects each request and chooses its rate, are outside the scope.

This is a diff audit of the changes made since the [Midas RWA audit](https://github.com/mixbytes/audits_public/blob/master/Gearbox%20Protocol/Integrations-v3%20%28Midas%20RWA%29/Gearbox%20Protocol%20integrations-v3%20%28Midas%20RWA%29%20Security%20Audit%20Report.pdf) of the same repository. The update adapts the integration to Midas v2 vaults: it adds delayed deposits, which mirror the redemption side, and hybrid requests, in which Midas executes part of the amount at once. The audit team reviewed the changes line by line against the Midas v2 contracts and examined what a borrower, a liquidator, a bot, the market curator and Midas can do on purpose and by mistake. It wrote tests to confirm or refute suspected issues and used AI-assisted candidate generation with manual triage. The engagement took 2 team days.

#### Scope Limitations

The audit covered the changes to the listed files since the diff base. Gearbox core and the Midas contracts were read only where the scope code depends on them and were not audited. The Midas version was not named for the audit, so the audit team used the `feat/v2-contracts` branch of the Midas repository at commit `4e812825`. The re-audit added to the scope `LiquidationChecksTrait.sol`, which `MidasLiquidator` now inherits, and the change to `CreditFacadeV3.sol` of Gearbox core since its diff base; the rest of Gearbox core was not audited.

#### Review Coverage

In addition to the audit team's EVM security checklist, the review covered the following questions specific to this codebase:

- Does the estimate of a pending request match what Midas v2 pays for it under each kind of approval?
- Can a liquidator take every clone it pays for when the account has requests in several gateways?
- After Midas rejects a request, can its clone change hands or leave the set that the loss policy checks?
- Can a third party block an account's withdrawal or its liquidation by sending tokens to its clones?
- Can a clone, or the Midas role granted to it, pass to another Credit Manager that uses the same gateway or to the next borrower of a closed account?
- While a new clone has no request id yet, does the phantom token count another account's request for it?
- Do the clones pass amounts and minimums to the Midas v2 vaults in the decimals the vaults expect?
- Can the new contracts be installed in a market whose accounts still hold requests made through the earlier `MidasGateway`?

#### Additional Attack Hypotheses

In addition to the issues described in this report, the audit examined the following attack hypotheses specific to this codebase.

- Whether a liquidator could gain by filing a plain request from the account's tokens during the liquidation and taking the new clone too. Taking the clone makes the facade's check of the borrower's remaining funds revert until the liquidator adds the amount the clone was counted at.
- Whether a bot allowed only external calls could move the account's clones or their payout away through the gateway adapters. `transferDepositor` and `transferRedeemer` pass only while `MidasLiquidator` liquidates that account, and a clone pays only to its own account.
- Whether the mToken allowance that a hybrid redemption leaves from the clone to the Midas vault could pull mToken that Midas later returns to the clone. The Midas v2 redemption vault takes mToken only from the caller of a new request, and `MidasRedeemer` makes only one request.

#### Additional Notes

The following observations concern settings and actions outside the scope code, mostly of Midas. Whether each of them matters depends on the Midas products and settings the markets will use.

- The clones and `MidasAliasedLossPolicyV3` decode the request record of Midas v2. A redemption gateway on a vault of the earlier version accepts a request, but the phantom token's `balanceOf` then reverts and the account cannot be liquidated. In a market whose accounts hold uncollected requests of the earlier `MidasGateway`, the policy lets no liquidation with loss pass for them.
- A `MidasDepositGateway` values pending deposits at the rate saved in the request or at the live mToken rate, as set at deployment. If Midas approves deposits at the other rate, the phantom token can report more mToken than Midas mints, so the setting should match how Midas approves deposits of that mToken.
- A gateway set to the live mToken rate reads the Midas rate feed to value its phantom token. The feed reverts on stale or out-of-range data; until it recovers, Gearbox cannot value an account with a pending request, and the account cannot be liquidated. Its borrower can still borrow and withdraw while other collateral covers the debt.
- If Midas enforces the mToken's minimum holding balance (`isMinHoldingBalanceEnforced`), Gearbox's whole-balance withdrawals, which leave 1 wei, revert, also in a liquidation. If Midas revokes a borrower's greenlist role in `Permissioned` mode, liquidators cannot take that account's clones while the phantom token keeps counting them.
- If the vault's greenlist is on for a gateway in `Permissionless` mode, or Midas removes a redemption gateway's quote token from the vault, pending requests cannot be approved while the phantom token keeps counting them. If the role that grants the greenlist carries a timelock delay, new requests fail in the other two modes.
- A rejection in Midas v2 only changes the request's status; Midas sends the funds back itself, possibly much later, before the rejection or in another token. The clones pass on only the token of the request, so Gearbox and Midas should agree on a return in that token after the rejection; otherwise the result is unpredicted.
- If a gateway's adapter is forbidden in the Credit Manager, the borrower cannot withdraw from the gateway's clones and a liquidator cannot take them, while the phantom token keeps counting them. Forbidding the phantom token instead stops new requests and leaves both open.
- A clone's withdrawal also sends the Credit Account the clone's other token. After anyone sends 1 wei of it to a settled clone, a liquidation that withdraws the payout reverts if the account has a quota for that token and a zero balance. Taking the clone itself avoids this.
- Midas v2 can require a minimum amount for an address's first deposit, counted by the caller of the vault. Each request through `MidasDepositGateway` comes from a new clone, so a request below that minimum reverts even for an account that has deposited before.

The following notes concern the changes reviewed in the re-audit:

- Both gateways take a pricing mode at deployment: `Initial`, `Live` or `Average`. Only `Average` leaves a hybrid request out of the phantom token balance until Midas settles it and keeps its clone from being transferred; in the other two the scenario of Critical 1 still works, so a gateway of a vault with hybrid requests should use `Average`.
- `MidasRedemptionGatewayAdapter.redeemRequestHybrid` passes the minimum for the instant share to Midas as given, and Midas compares it with an 18-decimal amount; `MidasRedemptionVaultAdapter.redeemInstant` converts its minimum from the token's decimals. A hybrid minimum given in the decimals of a 6-decimal quote token has no effect, so callers should pass it in 18 decimals.
- A liquidator can file up to ten Midas requests from the account it liquidates and leave their clones on it. In the `Average` pricing mode a pending hybrid request passes the Credit Facade's check of the remaining balances, and the borrower cannot file a request through that gateway until Midas settles them. Redemption requests have no first-deposit minimum, only the vault's `minAmount`, so there this costs the liquidator little.

Overall, apart from the issues described in this report, no way was found for a borrower, a bot or an outside address to move a clone or its payout away from its Credit Account. The findings should be addressed before the integration is deployed on Midas v2 vaults.

Based on the re-audit of `integrations-v3` commit `537d5f08` and `core-v3` commit `5b0d97ff`, all findings of the audit and the two Low findings added in the re-audit are fixed. The revision is considered ready for deployment on Midas v2 vaults, provided that the gateways of vaults that accept hybrid requests are deployed in the `Average` pricing mode.

### 1.3 Project Overview

#### Summary

Title | Description
--- | ---
Client | Gearbox Protocol
Category | Lending
Project | Midas Integration Update
Type | Solidity
Platform | EVM
Timeline | 07.12.2026 – 20.12.2026

#### Scope of Audit

File | Link
--- | ---
contracts/integrations/midas/MidasDepositGateway.sol | [MidasDepositGateway.sol](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasDepositGateway.sol)
contracts/integrations/midas/MidasDepositGatewayAdapter.sol | [MidasDepositGatewayAdapter.sol](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasDepositGatewayAdapter.sol)
contracts/integrations/midas/MidasDepositVaultPhantomToken.sol | [MidasDepositVaultPhantomToken.sol](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasDepositVaultPhantomToken.sol)
contracts/integrations/midas/MidasDepositor.sol | [MidasDepositor.sol](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasDepositor.sol)
contracts/integrations/midas/MidasAliasedLossPolicyV3.sol | [MidasAliasedLossPolicyV3.sol](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasAliasedLossPolicyV3.sol)
contracts/integrations/midas/MidasDegenNFT.sol | [MidasDegenNFT.sol](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasDegenNFT.sol)
contracts/integrations/midas/MidasIssuanceVaultAdapter.sol | [MidasIssuanceVaultAdapter.sol](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasIssuanceVaultAdapter.sol)
contracts/integrations/midas/MidasLiquidator.sol | [MidasLiquidator.sol](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasLiquidator.sol)
contracts/integrations/midas/MidasRedeemer.sol | [MidasRedeemer.sol](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasRedeemer.sol)
contracts/integrations/midas/MidasRedemptionGateway.sol | [MidasRedemptionGateway.sol](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasRedemptionGateway.sol)
contracts/integrations/midas/MidasRedemptionGatewayAdapter.sol | [MidasRedemptionGatewayAdapter.sol](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasRedemptionGatewayAdapter.sol)
contracts/integrations/midas/MidasRedemptionVaultAdapter.sol | [MidasRedemptionVaultAdapter.sol](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasRedemptionVaultAdapter.sol)
contracts/integrations/midas/MidasRedemptionVaultPhantomToken.sol | [MidasRedemptionVaultPhantomToken.sol](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasRedemptionVaultPhantomToken.sol)
contracts/integrations/common/LiquidationChecksTrait.sol | [LiquidationChecksTrait.sol](https://github.com/Gearbox-protocol/integrations-v3/blob/cca939fb4c64cbd7e0289738b0bf74fd6f6ba054/contracts/integrations/common/LiquidationChecksTrait.sol)
contracts/credit/CreditFacadeV3.sol | [CreditFacadeV3.sol](https://github.com/Gearbox-protocol/core-v3/blob/5b0d97ffb295c78f3bde80cdbc15e9c247ca9347/contracts/credit/CreditFacadeV3.sol)

#### Versions Log

**integrations-v3**

Date | Commit Hash | Note
--- | --- | ---
07.12.2026 | 22754fff8278c5338e5ff0249d9c37d4680186f4 | Diff Base
07.12.2026 | f85bd93ad043a8d7b217f7a917b56197152e1b43 | Initial Commit
14.12.2026 | cca939fb4c64cbd7e0289738b0bf74fd6f6ba054 | Re-audit Commit
16.12.2026 | 537d5f08b3d13c84a91e61556ff9f5c2db3f0518 | Final Re-audit Commit
20.12.2026 | 43fbf7363ae385e2793a86ba8ce44ffd6ecd8543 | Deployment Commit

**core-v3**

Date | Commit Hash | Note
--- | --- | ---
14.12.2026 | 934c2c8d187c3c25a11db201f0b6f795f3bcd921 | Diff Base
14.12.2026 | 5b0d97ffb295c78f3bde80cdbc15e9c247ca9347 | Final Re-audit Commit

#### Mainnet Deployments

Deployment verification will be conducted via https://bcr.gearbox.finance/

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
| **Critical** | 1 |
| **High**     | 0 |
| **Medium**   | 2 |
| **Low**      | 3 |

## 2. Findings Report

### 2.1 Critical

#### 1. Hybrid request is overvalued under average-rate approval and can create bad debt

##### Status
Fixed in https://github.com/Gearbox-protocol/integrations-v3/commit/cca939fb4c64cbd7e0289738b0bf74fd6f6ba054

##### Description

[`MidasDepositor.sol:141-154`](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasDepositor.sol#L141-L154) and [`MidasRedeemer.sol:130-141`](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasRedeemer.sol#L130-L141) value the delayed share of a hybrid request as a plain request of the same size and ignore the instant share recorded in the request. When Midas approves the request at an average rate after the mToken rate has risen (for a deposit) or fallen (for a redemption), the delayed share receives less than the phantom token reported. If the borrower has withdrawn the instant share, the account's collateral falls below its debt inside the approval transaction, and until then nobody can liquidate it.

In a hybrid request Midas executes a chosen share at once and pays it to the Credit Account (the instant share). The rest waits in the clone for approval (the delayed share) ([`MidasDepositor.sol:106-120`](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasDepositor.sol#L106-L120), [`MidasRedeemer.sol:99-112`](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasRedeemer.sol#L99-L112); Midas v2: [`DepositVault.sol:445-473`](https://github.com/midas-apps/contracts/blob/4e8128256fddc90d8452577e3840cee78124cfaf/contracts/DepositVault.sol#L445-L473), [`RedemptionVault.sol:616-641`](https://github.com/midas-apps/contracts/blob/4e8128256fddc90d8452577e3840cee78124cfaf/contracts/RedemptionVault.sol#L616-L641)). An average-rate approval (`safeBulkApproveRequestAvgRate`) settles both shares as one request at the new rate: the delayed share gets what the whole request is worth at the new rate minus what the instant share already got at the request rate ([`DepositVault.sol:915-928`](https://github.com/midas-apps/contracts/blob/4e8128256fddc90d8452577e3840cee78124cfaf/contracts/DepositVault.sol#L915-L928), [`RedemptionVault.sol:1292-1303`](https://github.com/midas-apps/contracts/blob/4e8128256fddc90d8452577e3840cee78124cfaf/contracts/RedemptionVault.sol#L1292-L1303)). The instant share thus keeps the request rate, and the delayed share pays the whole difference: it loses the rate change times the instant amount, which for a large instant share is most of its value. The clone's estimate sees none of this, at the saved or at the live rate. And the instant share is ordinary collateral of the account: the borrower can withdraw it while the estimate of the delayed share still covers the debt.

For example, with one mToken at 1.00 DAI and a 90 % liquidation threshold of the phantom token:

1. A borrower adds 991,009 DAI, borrows 8,991 DAI and files a hybrid deposit of 1,000,000 DAI with a 99 % instant share. Midas mints 990,000 mToken to the Credit Account, and 10,000 DAI wait in the clone.
2. The phantom token reports the clone as 10,000 mToken. At the threshold they count as 9,000 DAI and cover the debt, so the borrower withdraws the 990,000 mToken.
3. The rate rises by 0.6 %, and the price Gearbox gives the phantom token rises with it. The clone is now reported as 10,000 mToken at the saved rate or 9,940 mToken at the live rate, worth 10,060 or 10,000 DAI. The account stays healthy, and nobody can liquidate it.
4. Midas approves the request at the average rate. At the new rate 1,000,000 DAI buy 994,036 mToken; 990,000 are already minted, so the clone receives 4,036 mToken, worth 4,060 DAI.
5. The account now holds 4,060 DAI of collateral against 8,991 DAI of debt, so the pool cannot recover 4,931 DAI.
6. The borrower abandons the account. The rise made the mToken it withdrew more valuable, and the approval charged this gain to the clone, which stays in the abandoned account. The borrower brought 991,009 DAI and holds mToken worth 995,940 DAI: it is ahead by the same 4,931 DAI.

The loss grows with the instant share, which the vault's `maxInstantShare` limits ([`DepositVault.sol:350-353`](https://github.com/midas-apps/contracts/blob/4e8128256fddc90d8452577e3840cee78124cfaf/contracts/DepositVault.sol#L350-L353), [`RedemptionVault.sol:553-556`](https://github.com/midas-apps/contracts/blob/4e8128256fddc90d8452577e3840cee78124cfaf/contracts/RedemptionVault.sol#L553-L556)), and with the rate change between the request and the approval. It also adds up over requests, and a request does not tie up the borrower's funds: the instant share returns at once, and after an instant redemption the same funds back the next request. A hybrid redemption gives the same result when the rate falls: the borrower withdraws the quote token paid for the instant share, and the approval takes the fall out of the delayed payout. A liquidator can use the same gap against a borrower: it takes the borrower's pending clone and leaves a hybrid request of the same estimate, filed from the account, whose delayed share an average-rate approval then cuts.

The impact is High: the pool is left with bad debt, the borrower keeps the account's shortfall as its gain and can repeat this with every hybrid request. The likelihood is High: any borrower can do this, and the only other step, an average-rate approval by the Midas vault administrator, is the normal operation of the vault. By the matrix, the severity is Critical.

##### Recommendation

We recommend leaving a pending hybrid request out of `pendingAndClaimableTokenOutAmounts` of both gateways until Midas settles it and reverting `transferDepositor` and `transferRedeemer` for its clone until then. A gateway parameter can enable this for the vaults that accept hybrid requests.



---

### 2.2 High

NOT FOUND

---

### 2.3 Medium

#### 1. Account with requests in two Midas gateways can be unprofitable to liquidate

##### Status
Fixed in https://github.com/Gearbox-protocol/integrations-v3/commit/cca939fb4c64cbd7e0289738b0bf74fd6f6ba054

##### Description

[`MidasLiquidator.sol:64-67`](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasLiquidator.sol#L64-L67) unlocks clone transfers of the liquidated account in one gateway only, because each Midas gateway deploys its own `MidasLiquidator` ([`MidasDepositGateway.sol:126`](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasDepositGateway.sol#L126), [`MidasRedemptionGateway.sol:125`](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasRedemptionGateway.sol#L125)). When a Credit Account has pending requests in two Midas gateways of one Credit Manager, the liquidator pays for both requests but can take the clones of only one. If the clone left behind is worth more than the liquidation premium plus the borrower's due, the liquidation is a loss for the liquidator, and the account stays unliquidated until Midas settles a request.

`CreditManagerV3.liquidateCreditAccount` of Gearbox core-v3 3.10 computes the payment to the pool from the account's total value, with both phantom tokens counted ([`MidasDepositVaultPhantomToken.sol:38-43`](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasDepositVaultPhantomToken.sol#L38-L43)). The clone that cannot be transferred ([`MidasDepositGateway.sol:225-232`](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasDepositGateway.sol#L225-L232)) stays on the account, and the borrower keeps it at full value. A partial liquidation helps only while the account is just below the liquidation threshold.

The impact is Medium: until Midas settles a request no liquidation is profitable, and the pool carries the price risk of the wait. The likelihood is Medium: an ordinary price move triggers it, but only when a Credit Manager lists the phantom tokens of two Midas gateways, both requests are pending, and the clone left behind outweighs the liquidation premium plus the borrower's due. By the matrix, the severity is Medium.

##### Recommendation

We recommend passing the transfer master to the constructors of `MidasDepositGateway` and `MidasRedemptionGateway` instead of deploying a `MidasLiquidator` in each, and pointing all Midas gateways of one Credit Manager to one shared `MidasLiquidator`.



---

#### 2. Liquidator can take a rejected request's clone and keep the funds Midas later returns

##### Status
Fixed in https://github.com/Gearbox-protocol/integrations-v3/commit/537d5f08b3d13c84a91e61556ff9f5c2db3f0518

##### Description

[`MidasDepositGateway.sol:225-242`](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasDepositGateway.sol#L225-L242) `transferDepositor` hands a depositor clone over to a liquidator without checking whether Midas has rejected the clone's request, and [`MidasRedemptionGateway.sol:224-241`](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasRedemptionGateway.sol#L224-L241) `transferRedeemer` does the same for redeemer clones. A rejected request is valued at zero, so the liquidator takes its clone for nothing and keeps whatever Midas later returns to it.

After a rejection a clone counts only its payout token as claimable ([`MidasDepositor.sol:158-160`](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasDepositor.sol#L158-L160)). The asset Midas returns to it, the payment token for a deposit or mToken for a redemption, is not collateral, and a withdrawal sends it to the clone's current owner ([`MidasDepositor.sol:125-131`](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasDepositor.sol#L125-L131), [`MidasRedeemer.sol:117-147`](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasRedeemer.sol#L117-L147)). `rejectRequest` of the Midas v2 vaults only marks the request as canceled ([`DepositVault.sol:261-274`](https://github.com/midas-apps/contracts/blob/4e8128256fddc90d8452577e3840cee78124cfaf/contracts/DepositVault.sol#L261-L274), [`RedemptionVault.sol:266-274`](https://github.com/midas-apps/contracts/blob/4e8128256fddc90d8452577e3840cee78124cfaf/contracts/RedemptionVault.sol#L266-L274)), so any return is a separate transfer by Midas.

`MidasAliasedLossPolicyV3` refuses liquidations with loss while the account has a rejected request ([`MidasAliasedLossPolicyV3.sol:48-55`](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasAliasedLossPolicyV3.sol#L48-L55)). But the Credit Facade asks the loss policy only for an account with bad debt. A liquidator that first sends the shortfall to the account liquidates it without the loss policy and takes the clone through `MidasLiquidator.liquidateWithRedeemerTransfers` ([`MidasLiquidator.sol:44-68`](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasLiquidator.sol#L44-L68)).

For example, an account has a debt of 15,000 DAI, mToken worth 14,000 DAI and a rejected deposit request of 3,000 DAI. A liquidator tops the account up, liquidates it at a net cost of about 1,000 DAI and takes the clone. When Midas returns the 3,000 DAI to the clone, the liquidator ends 2,000 DAI ahead, and the borrower receives nothing.

The impact is High: the borrower loses the whole later return of the rejected request, a loss of user funds above 1%. The likelihood is Low: the window between the rejection and the return of the funds has to find the account liquidatable but not in bad debt, or a liquidator has to cover the shortfall first. High impact with Low likelihood gives Medium severity.

##### Recommendation

We recommend making `transferDepositor` and `transferRedeemer` revert for a clone whose request is rejected.



---

### 2.4 Low

#### 1. Pending redemption estimate ignores the Midas fee taken at approval

##### Status
Fixed in https://github.com/Gearbox-protocol/integrations-v3/commit/cca939fb4c64cbd7e0289738b0bf74fd6f6ba054

##### Description

[`MidasRedeemer.sol:130-141`](https://github.com/Gearbox-protocol/integrations-v3/blob/f85bd93ad043a8d7b217f7a917b56197152e1b43/contracts/integrations/midas/MidasRedeemer.sol#L130-L141) values a pending redemption at the full amount of mToken times the rate, so the redemption phantom token reports more quote token than the clone will receive. The Midas v2 `RedemptionVault` stores the quote token's fee in the request's `feePercent` and deducts it at approval ([`RedemptionVault.sol:1101-1110`](https://github.com/midas-apps/contracts/blob/4e8128256fddc90d8452577e3840cee78124cfaf/contracts/RedemptionVault.sol#L1101-L1110), [`RedemptionVault.sol:476-485`](https://github.com/midas-apps/contracts/blob/4e8128256fddc90d8452577e3840cee78124cfaf/contracts/RedemptionVault.sol#L476-L485)).

The difference falls on whoever holds the clone at approval: the borrower whose debt was sized on the full amount, or a liquidator that took the clone. The pool loses only if the fee exceeds the account's buffer above its debt. This needs a vault where Midas sets a non-zero fee for the quote token.

##### Recommendation

We recommend reading `feePercent` from the request in `MidasRedeemer.pendingTokenOutAmount` and subtracting that share of the amount from the estimate.



---

#### 2. Caller without `LOSS_LIQUIDATOR` can liquidate with loss through `MidasLiquidator`

##### Status
Fixed in https://github.com/Gearbox-protocol/integrations-v3/commit/537d5f08b3d13c84a91e61556ff9f5c2db3f0518

##### Description

[`MidasLiquidator.sol:70-75`](https://github.com/Gearbox-protocol/integrations-v3/blob/cca939fb4c64cbd7e0289738b0bf74fd6f6ba054/contracts/integrations/midas/MidasLiquidator.sol#L70-L75) checks whether the caller may liquidate with loss on the prices set by the first `onDemandPriceUpdates` call only. The remaining calls go to the Credit Facade ([`MidasLiquidator.sol:81`](https://github.com/Gearbox-protocol/integrations-v3/blob/cca939fb4c64cbd7e0289738b0bf74fd6f6ba054/contracts/integrations/midas/MidasLiquidator.sol#L81)), which applies a price update that comes first among them and asks the loss policy about `MidasLiquidator`, not about the caller. A caller who sends an empty price update followed by a fresh one is checked on the stored price, where the account has no bad debt, and liquidates on the fresh price, where it has.

This matters when the loss policy admits only holders of `LOSS_LIQUIDATOR` and `MidasLiquidator` holds that role, which it needs for a liquidation with loss to pass through it. An address without the role then liquidates an account with bad debt and keeps the liquidation premium. It needs a signed price that puts the account into bad debt while the stored price does not.

##### Recommendation

We recommend reverting in `MidasLiquidator.liquidateWithRedeemerTransfers` when the calls passed to the Credit Facade start with another `onDemandPriceUpdates` call.



---

#### 3. Gateway stops tracking a pending hybrid request valued at zero

##### Status
Fixed in https://github.com/Gearbox-protocol/integrations-v3/commit/537d5f08b3d13c84a91e61556ff9f5c2db3f0518

##### Description

In the `Average` pricing mode a clone values a pending hybrid request at zero while its instant share is worth at least the whole request ([`MidasDepositor.sol:202-205`](https://github.com/Gearbox-protocol/integrations-v3/blob/cca939fb4c64cbd7e0289738b0bf74fd6f6ba054/contracts/integrations/midas/MidasDepositor.sol#L202-L205)). The gateways treat a zero estimate as a settled request: `withdraw`, `withdrawFromDepositor` and `withdrawFromRedeemer` remove such a clone from the pending set ([`MidasDepositGateway.sol:199-201`](https://github.com/Gearbox-protocol/integrations-v3/blob/cca939fb4c64cbd7e0289738b0bf74fd6f6ba054/contracts/integrations/midas/MidasDepositGateway.sol#L199-L201)), and nothing adds it back. A borrower withdrawing the payout of another request can drop the hybrid clone without noticing. A later Midas payout is not counted by the phantom token, so the account can be liquidated while solvent, and the liquidator takes the payout for free with `withdrawFromDepositor`.

With a 99 % instant share the estimate is zero once the mToken rate is about 1 % above the rate of a deposit request or 1 % below that of a redemption request. Midas cannot approve such a request at the average rate ([`DepositVault.sol:632`](https://github.com/midas-apps/contracts/blob/4e8128256fddc90d8452577e3840cee78124cfaf/contracts/DepositVault.sol#L632), [`RedemptionVault.sol:466`](https://github.com/midas-apps/contracts/blob/4e8128256fddc90d8452577e3840cee78124cfaf/contracts/RedemptionVault.sol#L466)); the payout arrives if it uses another approval function or the rate returns first. The payout is at most the delayed share of the request, and the borrower can collect it earlier with `withdrawFromDepositor` or `withdrawFromRedeemer`.

##### Recommendation

We recommend removing a clone from the pending set in `withdraw`, `withdrawFromDepositor` and `withdrawFromRedeemer` only when its Midas request is no longer pending and the clone holds no payout.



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
