# Lido Tech Sync Vote Security Audit Report

###### tags: `Lido`, `Tech Sync Vote`

## 1. Introduction

### 1.1 Disclaimer
The audit makes no statements or warranties regarding the utility, safety, or security of the code, the suitability of the business model, investment advice, endorsement of the platform or its products, the regulatory regime for the business model, or any other claims about the fitness of the contracts for a particular purpose or their bug-free status. 
    
    
### 1.2 Executive Summary
The audited contract is the deterministic payload builder for Lido DAO's 16 December 2026 technical synchronization vote. It constructs one Aragon vote item that submits a Dual Governance proposal containing a zero-value Aragon Agent forward with six ordered calls. These calls remove the legacy Optimism rate observer, forward an a.DI governance message to BNB Smart Chain, atomically grant, use, and revoke the role needed to raise the Accounting Oracle consolidation sanity limit, and recover WETH stranded in the Ethereum CCIP Direct Staking receiver to the Liquidity Observation Lab (LOL) Committee multisig. The omnibus itself holds no funds, privileged roles, or mutable protocol state.

The security review was conducted over 2 working days via manual code review and a proprietary AI-assisted analysis tool. The WETH recovery call was added after the initial review and was reviewed in a follow-up iteration at commit `f0984b4bb4cee044e21bed014cc3766a83a010df`, together with the deployment recorded at commit `6ef5a01cb77abe0cf245dd33f52e69eb7739d57f`. We reviewed the full diff from the initial commit. In the omnibus source, the contract and directory are renamed. A local `IRecoveryReceiver` interface is added; its struct layout matches Chainlink's `Client.Any2EVMMessage`, and its `recoverTokens` selector `0x3671d285` appears in the deployed receiver implementation's dispatcher. Ten recovery constants are added (`LOL_COMMITTEE`, `RECEIVER`, `BASE_SENDER`, `BASE_ORACLE_POOL`, `ETHEREUM_WETH`, `MESSAGE_ID`, `BASE_CHAIN_SELECTOR`, `ORIGINAL_AMOUNT`, `ORIGINAL_DATA_SUFFIX`, `RECOVERY_AMOUNT`). The call tree is split into `_proposalCalls()` and `_forwardedCalls()` without changing the first five calls, the sixth call is appended, and the title and metadata are extended. `_updateBnbConfirmationsMessage()` is unchanged. Outside the vote directory, the only changes that reach compilation are a new, unused `IWithdrawalsManagerProxy` interface and a comment in `hardhat.config.ts`. The shared builder libraries are unchanged. In the fork test, the only removed check is a `checkFinalState` call at the end of `testProposal`. It duplicated the same check in `testFinalState`, which the runtime runs immediately afterwards.

**WETH recovery background.** On Base, `CustomSender._ccipBuildAndSend` sends `amount + feeAmountDtoO` WETH through CCIP and encodes the same `amount` in the message payload. On Ethereum, the single-token branch of `CustomReceiver._processMessage`, used by every WETH sync, requires the delivered token amount to equal `amount + feeAmount` exactly. The receiver therefore assumes that CCIP delivers everything sent on L2. Chainlink then replaced the prepaid CCIP fee on the WETH routes with a 5 bps fee deducted from the transferred WETH, which broke that assumption. The Base sync of 11 December 2026 declared 8.845052789915419624 WETH but delivered 8.840630263520461915 WETH. The difference of 0.004422526394957709 WETH is exactly 5 bps, rounded down. The equality check reverted inside the defensive receiver, which stored the message hash and emitted `MessageFailed` ([transaction](https://etherscan.io/tx/0xeb9a31b31c4ba5f85db55ddff35c783045587c1bb9d4b84e5fd177bdb332053f), log 230). No user funds were lost. Base users had already received wstETH from the pre-funded pool, and only the pool's replenishment stopped. A retry cannot succeed because the stored hash permanently records the mismatched amounts. Only the receiver's `DEFAULT_ADMIN_ROLE` holder, the Aragon Agent, can release the WETH through `recoverTokens`, so a DAO vote is required. According to the [disclosure](https://research.lido.fi/t/misconfiguration-disclosure-ccip-direct-staking-paused-after-a-ccip-fee-change-user-funds-are-safe/12305), Lido contributors paused Direct Staking on all four networks and Chainlink restored the prepaid fee on all four routes. The receiver code and its exact amount check are unchanged.

Our review covered both the omnibus logic and the external governance, oracle, and cross-chain integration points that determine whether the encoded actions can be executed safely. We also applied our standard checklist for access control, privilege escalation, reentrancy, calldata encoding, value transfer, replay, and state-transition safety. The following vote-specific attack vectors received particular attention:

* **Payload substitution and metadata drift.** We independently decoded the committed and on-chain EVM scripts, checked every target, selector, argument, value, and call position, and compared the Dual Governance metadata byte-for-byte with the fenced specification. We also compared the deployed creation and runtime bytecode with the audited build and checked the immutable Voting address.
* **Privilege escalation and incomplete role cleanup.** We traced the Agent's authority through Dual Governance and the sanity checker, tested rejection by an unauthorized sender, and verified that the consolidation-limit role is granted only inside the atomic execution and is absent afterward.
* **Oracle limit manipulation.** We checked the 148,275 ETH/day derivation, boundary behavior for validator exits and consolidations, and preservation of every unrelated oracle limit.
* **Cross-chain forgery and quorum bypass.** We checked the chain IDs, executor, gas budget, canonical signature, arguments-only calldata, zero value, and disabled delegatecall. Tests rejected unapproved adapters, direct executor calls, wrong origins, wrong origin and destination chain IDs, zero or excessive quorum settings, and unauthorized quorum updates. Delivery under the old threshold and every distinct pair under the new 2-of-4 threshold was exercised.
* **Stale confirmations, retries, and replay.** We tested messages partially confirmed before the quorum change, the receiver's `>=` transition, independent confirmation sets for original and retried transaction IDs, duplicate and late confirmations, failed portal delivery, permissionless `deliverEnvelope`, and rejection of every attempt to queue a delivered envelope again.
* **Bridge outage and execution liveness.** We simulated failure of all four source adapters and confirmed that the governance action still commits while each failed send is logged. We then recovered the adapters and exercised the owner-only envelope and transaction retry paths. On BNB, we verified execution at the exact 24-hour grace-period boundary and rejection one second later.
* **Observer removal and service liveness.** We verified removal of only the specified Optimism observer, continued revenue notifications, and the independent permissionless Optimism rate-push path.
* **Stranded-fund recovery and message forgery.** We rebuilt the `Any2EVMMessage` passed to `recoverTokens` from the on-chain `MessageFailed` event. We confirmed that `keccak256(abi.encode(message))` equals the hash stored by the receiver, `0x63b94c1d40b101116985e7765891aab744b9f51e734b376581d36004c26c73cc`. We decoded the payload and confirmed the Base OraclePool, the gross amount, and zero `feeAmount` in the 21-byte CCIP fee data. That fee data forces `total = amount`, so the receiver's equality check fails for every retry. The recovered amount equals the single WETH `destTokenAmounts` entry. We confirmed that the Agent holds `DEFAULT_ADMIN_ROLE`: role history shows the deployer granted it to the Agent and then renounced its own role. The Agent also owns the receiver's ProxyAdmin. The permissionless `retryFailedMessage` reverts deterministically under the deployed implementation. No other party can therefore consume, alter, or redirect the message before execution. A second recovery reverts with `CCIPDefensiveReceiverMessageNotFound`. The recipient matches the Ethereum LOL Committee Safe listed in the Lido documentation (Safe 1.3.0, 5-of-9).

Bridge adapters, the CCIP Direct Staking sender and receiver contracts, and the connected Optimism contracts were outside the audit scope. We reviewed their integration surfaces, deployed interfaces, documented behavior and live configuration rather than performing a new line-by-line audit of those dependencies.

We specifically revisited the [Lido Delivery Infrastructure audit report](https://github.com/mixbytes/audits_public/blob/master/Lido/a.DI/README.md) at commit `41c81975c2ce5b430b283e6f4aab922c3bde1555`. Its two acknowledged Medium findings concern execution of previously expired actions after a grace-period extension and a compromised guardian canceling a guardian-change action. This vote changes neither parameter, and the live executor guardian is zero. The acknowledged Low assumptions concerning adapter removal, immutable trusted remotes, unrestricted adapter entry points, and validity-timestamp configuration likewise remain dependency governance assumptions; this vote does not alter those settings. They are not duplicated as new findings in this vote-scoped report.

Below we set out our overall assessment, key assumptions, and main recommendations. No Critical, High, Medium, or Low severity findings were identified within the audit scope, including the WETH recovery added after the initial review. The deployed contract and committed script match the audited source. The full current-state fork run of the final commit passed all vote-specific checks, including the recovery transfer, the cleared message hash, and rejection of a second recovery, and 234 protocol acceptance tests.

- **The payload is deterministic and least-privileged.** The single proposal and six Agent calls match the specification exactly, all proposal and BNB action values are zero, and delegatecall is disabled. The temporary role grant and revocation are ordered correctly and execute atomically with the limit update. The first five Agent calls are byte-identical to those in the initially audited script. The only payload changes are the appended recovery call and the extended metadata.
- **The WETH recovery is exact but makes the whole proposal depend on receiver state.** Item 1.1.6 transfers exactly the net 8.840630263520461915 WETH that the receiver received for the failed message. The 5 bps CCIP fee of 0.004422526394957709 WETH is not recoverable. If the stored message hash is cleared before execution, or the receiver holds less than that amount, item 1.1.6 reverts and the entire Dual Governance proposal reverts with it, including the three unrelated changes. Only the Agent can cause either condition: by recovering the message separately, or by upgrading the receiver to logic that tolerates fees, which would let anyone complete the message through `retryFailedMessage`. The receiver also holds 0.0012546993390016 WETH more than this vote recovers. This is exactly the sum of four older failed test messages from Arbitrum, Optimism, and Linea (2024–2025) that are still outstanding; this vote does not touch them. Replenishing the Base pool and resuming Direct Staking are separate steps. Until the receiver is changed, any future in-token CCIP fee on these routes will strand funds in the same way and require another DAO vote.
- **The BNB quorum change is an explicit security tradeoff.** Once the cross-chain action is executed on BNB, lowering the threshold from 3-of-4 to 2-of-4 reduces the number of independent adapter confirmations needed to accept a message from three to two, while improving tolerance of a stalled automatic bridge. The Ethereum vote and Dual Governance proposal do not change the live BNB threshold by themselves. This is the intended design described by the governance proposal; its security depends on the independence and integrity of at least two adapter paths.
- **A committed vote does not prove bridge delivery.** `CrossChainForwarder` intentionally ignores individual adapter failures, including the case where every send fails. Operations must therefore monitor `TransactionForwardingAttempted`, ensure that the BNB action is queued, and use the Agent's envelope or transaction retry path if required. Once queued, the action must be executed before its 24-hour grace period expires.
- **Deployment checks are complete, but vote-lifecycle checks remain.** The deployed bytecode and `getEVMScript()` result match the audited build and committed script. No real Aragon vote ID was recorded at review time, so `isValidVoteScript(voteId)` must still be checked against the actual vote after it is created; the fork rehearsal's vote ID is not a mainnet identifier.
- **Recommendations.** Before launch, run the cross-repository `omnibus:multi-test` regression and repeat the manual address review. After vote creation, verify the exact script through `isValidVoteScript`. Until the proposal executes, do not upgrade `LidoCustomReceiver` and do not recover message `0x190921b5f374b37a7b19fb7826c31969780ef42cd3922f14b285d4a45a364727` through another proposal. During execution, monitor all four bridge attempts and the BNB queue, retry missing deliveries through governance, execute the action before expiry, and verify the final 2-of-4 configuration and the `TokensRecovered` event. Preserve the fork tests covering role cleanup, quorum transitions, replay rejection, oracle boundaries, execution expiry, and recovery replay.

### 1.3 Project Overview

#### Summary
    
Title | Description
--- | ---
Client | Lido
Category| Liquid Staking
Project | Tech Sync Vote
Type| Solidity
Platform| EVM
Timeline| 10.12.2026 - 15.12.2026
    
#### Scope of Audit

File | Link
--- | ---
omnibuses/ongoing/mainnet/2026_12_16/Omnibus_2026_12_16.sol | https://github.com/lidofinance/depot/blob/6ef5a01cb77abe0cf245dd33f52e69eb7739d57f/omnibuses/ongoing/mainnet/2026_12_16/Omnibus_2026_12_16.sol
    
#### Versions Log

Date                                      | Commit Hash | Note
-------------------------------------------| --- | ---
10.12.2026 | 74df7a522194b05750a39dc98e417a15c9e4db92 | Initial Commit
14.12.2026 | f0984b4bb4cee044e21bed014cc3766a83a010df | Commit with Updates (WETH recovery added)
14.12.2026 | 6ef5a01cb77abe0cf245dd33f52e69eb7739d57f | Final Commit (deployment record)
    
#### Mainnet Deployments

File| Address | Blockchain
--- | --- | ---
Omnibus_2026_12_16.sol | [0x33e400E0263FB1835542bd465872d80214ac5183](https://etherscan.io/address/0x33e400E0263FB1835542bd465872d80214ac5183) | Ethereum

The deployment record added to the vote wrapper in commit `6ef5a01cb77abe0cf245dd33f52e69eb7739d57f` points to the address above. That commit changes only the TypeScript wrapper relative to `f0984b4bb4cee044e21bed014cc3766a83a010df`; the Solidity sources are identical. The contract was created in [transaction `0x0bd7a0ae79eeadfb6e1af40604159c2c7fa68f5e82c65eff76de2edd0d1da404`](https://etherscan.io/tx/0x0bd7a0ae79eeadfb6e1af40604159c2c7fa68f5e82c65eff76de2edd0d1da404) at Ethereum block 26,629,518. It is not a proxy and has no constructor arguments. It is fully verified with Solidity 0.8.26, the optimizer enabled, via-IR, and the Cancun EVM target. The verified main source and all 15 additional sources are byte-for-byte identical to the files at the final commit. Creation and runtime bytecode obtained from Blockscout matched a local Hardhat build of the final commit after the single documented 32-byte immutable reference was normalized. That reference is at runtime offset 4,117, and its deployed value is the expected Aragon Voting address [`0x2e59A20f205bB85a89C53f1936454680651E618e`](https://etherscan.io/address/0x2e59A20f205bB85a89C53f1936454680651E618e). The previous deployment, [`0x59780a4Ccb38E2b2a5A2E96C1A67A5832B276359`](https://etherscan.io/address/0x59780a4Ccb38E2b2a5A2E96C1A67A5832B276359), carries the superseded five-call script and must not be used to start the vote.

The deployed `getEVMScript()` result at Ethereum block 26,633,983 is byte-for-byte identical to the committed script. Its Keccak-256 hash is `0x105dad8c60b9bc45a93cf45daac0f89b227359a63c5beef13e288e1c4f87c9c4`, and the hash of the `submitProposal` calldata is `0x0808aacb2da27cf2747a36a9d21807770c6338998e5da9a341eec52d05c14cd5`, as stated in the specification. Independent decoding confirmed one Dual Governance submission, one zero-value Agent forward, and the six specified calls in order. The proposal metadata matches the fenced Item 1 text exactly. The nested BNB action contains only `updateConfirmations((uint256,uint8)[])` arguments for `[(1,2)]`, with zero value and delegatecall disabled. The sixth call is `recoverTokens(message, recipient)` on `LidoCustomReceiver` [`0x6F357d53d6bE3238180316BA5F8f11467e164588`](https://etherscan.io/address/0x6F357d53d6bE3238180316BA5F8f11467e164588), with the LOL Committee Safe [`0x87D93d9B2C672bf9c9642d853a8682546a5012B5`](https://etherscan.io/address/0x87D93d9B2C672bf9c9642d853a8682546a5012B5) as the recipient. Its message hashes to `0x63b94c1d40b101116985e7765891aab744b9f51e734b376581d36004c26c73cc`, which equals the receiver's stored failed-message hash at the same block, and its single `destTokenAmounts` entry is 8,840,630,263,520,461,915 wei of WETH.

The full current-state fork rehearsal of the initial commit ran at Ethereum block 26,602,184 and BNB Smart Chain block 138,595,151. All vote, proposal, event, final-state, and gas-budget checks passed, followed by 234 passing protocol acceptance tests with no skipped checks. The rehearsal covered the previous 3-of-4 BNB delivery threshold, all six distinct 2-of-4 adapter pairs after execution, duplicate and late confirmation rejection, permission boundaries, role cleanup, oracle limits, and continued Optimism rate updates.

The rehearsal was repeated for the final commit against the deployed contract [`0x33e400E0263FB1835542bd465872d80214ac5183`](https://etherscan.io/address/0x33e400E0263FB1835542bd465872d80214ac5183), at Ethereum block 26,633,952 and BNB Smart Chain block 139,443,746. The runtime confirmed that the local source matches the deployment and that the proposal metadata matches the description file. The regenerated EVM script is identical to the committed one. All vote, proposal, event, and final-state checks passed. These included every check listed above, plus the following for item 1.1.6:
* the WETH `Transfer` of exactly 8,840,630,263,520,461,915 wei from the receiver to the LOL Committee, followed by `TokensRecovered`;
* the matching changes in both balances;
* the cleared failed-message hash;
* rejection of a second recovery by the Agent with `CCIPDefensiveReceiverMessageNotFound`.

A separate adversarial fork harness passed nine scenario groups at Ethereum block 26,602,481 and BNB Smart Chain block 138,602,794. Seven BNB groups covered quorum-bypass attempts, partially confirmed pre-change messages, original and retried transaction isolation, replay rejection, failed portal delivery and permissionless recovery, wrong callers and chain IDs, quorum-update bounds, and the execution expiry boundary. Two Ethereum groups covered a complete four-adapter outage, governance-only retry authorization, successful recovery, and the distinct nonce semantics of `retryEnvelope` and `retryTransaction`.

Live a.DI checks at Ethereum block 26,602,526 and BNB Smart Chain blocks 138,603,368–138,603,377 confirmed the implementations recorded in the prior audit: [`0x5f456f29238F8d63b3ae69bCEF9e9d4E953f2c63`](https://etherscan.io/address/0x5f456f29238F8d63b3ae69bCEF9e9d4E953f2c63) on Ethereum and [`0xB7Ba81dd07885ae7BFD18452B36D3404d7EDD8Ee`](https://bscscan.com/address/0xB7Ba81dd07885ae7BFD18452B36D3404d7EDD8Ee) on BNB. Both implementations reject initialization and have owner `0xDEAD`. The Ethereum controller and its ProxyAdmin are owned by the Agent; the BNB controller and its ProxyAdmin are owned by the CrossChainExecutor. Both controller guardians and the executor guardian are zero. The Agent is an approved sender, and the executor authenticates that Agent on chain 1 through the expected BNB controller.

At the cited review blocks, before this vote's BNB action had been delivered and executed, the live BNB route retained all four CCIP, LayerZero, HyperLane, and Wormhole adapters with `requiredConfirmation = 3` (3-of-4) and validity timestamp 0. The intended configuration after successful BNB delivery and action execution is `requiredConfirmation = 2` (2-of-4); until that execution occurs, the live threshold remains 3-of-4. Every destination adapter identifies the expected BNB controller, trusts only the Ethereum controller as the chain-1 remote, maps Ethereum's provider chain ID correctly, and has zero base gas overhead. Source adapters map BNB to the expected provider IDs; Wormhole's refund address is the BNB controller. The executor had zero action sets, zero delay, and an 86,400-second grace period, so no pre-existing queued action could overwrite this vote's result and this vote's action will be immediately executable but expire after 24 hours.

At the initial commit, the omnibus build, TypeScript type checking, and linting passed; the Solidity suite passed 33 tests and the Depot unit suite passed 79 tests. At the final commit, the Hardhat build, TypeScript type checking, and omnibus linting passed; the Solidity suite passed 33 tests and the Depot unit suite passed 91 tests.

No mainnet Aragon vote ID existed in the wrapper at review time, including at the final commit (`voteId: undefined`). Accordingly, mainnet `isValidVoteScript(voteId)` validation remains a post-creation requirement.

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
| **High**     | 0 |
| **Medium**   | 0 |
| **Low**      | 0 |

## 2. Findings Report

### 2.1 Critical

NOT FOUND

---

### 2.2 High

NOT FOUND

---

### 2.3 Medium

NOT FOUND

---

### 2.4 Low

NOT FOUND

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