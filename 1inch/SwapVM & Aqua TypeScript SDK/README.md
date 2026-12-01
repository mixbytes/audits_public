# 1inch SwapVM & Aqua TypeScript SDK Security Audit Report

###### tags: `1inch`

## 1. Introduction

### 1.1 Disclaimer
The audit makes no statements or warranties regarding the utility, safety, or security of the code, the suitability of the business model, investment advice, endorsement of the platform or its products, the regulatory regime for the business model, or any other claims about the fitness of the contracts for a particular purpose or their bug-free status. 
    
### 1.2 Executive Summary
The audited codebase is the TypeScript SDK layer of the 1inch Swap VM and Aqua protocol stack, published as the `@1inch/swap-vm-sdk` and `@1inch/aqua-sdk` packages. The Swap VM is a lightweight on-chain virtual machine in which a maker order carries an executable program: a sequence of opcodes covering balance management, control flow, swap curves (XYC, concentrated liquidity, pegged, decay, TWAP, Dutch auction), fees, and order invalidation. The SDK compiles typed instruction lists and strategy templates into the tightly packed program bytecode consumed by the on-chain VM, mirrors the on-chain `MakerTraits`/`TakerTraits` bit layouts and the ABI/EIP-712 order hashing scheme, and reproduces the protocol's fixed-point math (sqrt prices, pegged-swap curves) off-chain. The Aqua side of the SDK encodes the `ship`/`dock` lifecycle calls that deposit and withdraw virtual balances for a strategy, decodes protocol events, and targets AquaSwapVM router deployments across 16 EVM networks.

The interim security review was conducted over 9 working days via manual code review and a proprietary AI-assisted analysis tool.

Our review targeted both the SDK's own logic - binary serialization and deserialization, bit-packing, and fixed-point arithmetic - and its fidelity to the on-chain Swap VM and Aqua contracts for which it compiles programs and calldata. Alongside this parity-oriented focus, the team worked through the standard internal checklist: input validation, integer width and BigInt handling, rounding and truncation behaviour, encode/decode symmetry, and offset arithmetic in variable-length payloads. The project-specific vectors investigated for this engagement are listed below.

- **Encoding parity with the on-chain VM.** Every args coder, opcode table, and packed traits layout was checked against the contracts' ArgsBuilders and opcode tables at both the pinned and deployed commits - the SDK's core job is producing bytes the VM interprets identically, and a width or layout drift silently changes program semantics.
- **Composition safety of builder-assembled programs.** The builders accept any instruction sequence without control-flow or composition checks; we investigated limit orders without amount invalidators, unreachable bodies combined with `allowZeroAmountIn`, and unbounded loops, since the VM executes whatever the maker signs.
- **Fidelity of the sizing math.** The concentrate and pegged calculators were differentially tested against the on-chain helpers - rounding order, sentinel semantics, float paths, and decimal scaling - because a wrong reserve ratio opens the pool away from the maker's intended price and invites arbitrage.
- **Round-trip fidelity of decode and re-encode.** Foreign orders and programs were decoded and re-encoded to find silent byte or hash changes (empty hook slices, reserved opcode slots, salt truncation, non-canonical traits) - any tooling that re-signs or re-ships must reproduce the original bytes exactly.
- **Hostile-input decoding.** The decode paths were treated as an attack surface for resolvers and indexers parsing counterparty data: wrong-table decode relabeling instructions, out-of-range offsets accepted silently, and quote behavior that diverges from swap.

The on-chain Swap VM and Aqua protocol contracts (pinned as reference commits in the Versions Log) were outside the audit scope of this engagement; our coverage was limited to the integration points visible in the SDK - ABI usage, opcode tables, and encoded calldata - with those repositories serving as parity references rather than subjects of line-by-line review.

Below we set out our overall assessment, key assumptions, and main recommendations.

- **Well-structured, layered architecture.** The codebase consistently applies an args/coder/opcode triad per instruction, with a generic `ProgramBuilder` over injectable opcode tables, specialized `AquaProgramBuilder`/`RegularProgramBuilder` variants, and a thin strategy layer on top. Documentation is unusually thorough: bit-layout diagrams, encoding gotchas, and deployment-capability notes sit next to the relevant code.
- **Systematic input validation.** Argument classes validate ranges at construction time (fee bounds, price positivity, pegged-swap linear-width limits), and decoding paths assert canonical token ordering and section boundaries, so malformed data generally fails loudly instead of producing silently wrong structures.
- **Primary risk area: SDK/on-chain parity drift.** Correctness ultimately depends on the off-chain opcode tables, bit layouts, and math matching the deployed contracts exactly: the SDK already exposes the full Swap VM instruction set while current deployments support only the Aqua subset, and an opcode-table mismatch executes the wrong instruction on-chain without any build- or encode-time failure. The key recommendation is to keep SDK releases synchronized with the audited on-chain commits and to surface the supported instruction subset explicitly to integrators.
- **Stale parity pin.** The SDK pins its swap-vm dependency at `be0a9cc` (root `package.json`) while the deployed routers run `v1.0.2`, two deploys ahead. The gap arose by mirroring without re-pinning: 1inch fixed the contracts in June 2026 and copied both fixes into the SDK within days - the pegged `linearWidth` cap raised from `2e27` to `5000e27` (`5f676cd`, mirroring `08e335c`) and the `tx.origin` access-token opcode added at index 33 (`69914f8`, mirroring `880d159`) - without moving the pin, so the SDK's own tables and caps are invalid against its pinned reference: the documented `linearWidthFromSymmetricRangePercent(0.2)` example yields `249.5e27`, which the pinned parser rejects, and access-token strategies revert `Panic(0x32)` on the pin. Against the deployed `v1.0.2` none of this manifests - the SDK matches production. We recommend re-pinning the dependency (and the audit baseline) to the deployed commit and version-tying the opcode tables and caps to the router addresses.
- **Offset arithmetic in packed traits.** Hook and callback offsets are packed into 4 x `uint16` (MakerTraits) and 10 x `uint16` (TakerTraits) slots; oversized hook payloads can overflow these fields unnoticed, so explicit length assertions would harden both encoding paths.
- **Fixed-point math precision.** Off-chain helpers (sqrt prices in 1e18, pegged-swap constants in 1e27) round differently from their Solidity counterparts by design; divergent rounding between an SDK-computed quote and on-chain settlement should be bounded and documented so integrators can set thresholds accordingly. The concentrate `computeBalances` divergence is not of this kind: its formula was transcribed from a contract revision reverted within a week, and it silently mis-sizes deposits for low-priced tokens.

### 1.3 Project Overview

#### Summary
    
Title | Description
--- | ---
Client | 1inch
Category| DEX Aggregator
Project | SwapVM & Aqua TypeScript SDK
Type| TypeScript
Platform| Off-chain
Timeline| 16.09.2026 - 06.11.2026
    
#### Scope of Audit

File | Link
--- | ---
typescript/swap-vm/src/swap-vm/instructions/balances/balances-args-coder.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/balances/balances-args-coder.ts
typescript/swap-vm/src/swap-vm/instructions/balances/balances-args.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/balances/balances-args.ts
typescript/swap-vm/src/swap-vm/instructions/balances/opcodes.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/balances/opcodes.ts
typescript/swap-vm/src/swap-vm/instructions/balances/types.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/balances/types.ts
typescript/swap-vm/src/swap-vm/instructions/base-fee-adjuster/base-fee-adjuster-args-coder.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/base-fee-adjuster/base-fee-adjuster-args-coder.ts
typescript/swap-vm/src/swap-vm/instructions/base-fee-adjuster/base-fee-adjuster-args.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/base-fee-adjuster/base-fee-adjuster-args.ts
typescript/swap-vm/src/swap-vm/instructions/base-fee-adjuster/opcodes.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/base-fee-adjuster/opcodes.ts
typescript/swap-vm/src/swap-vm/instructions/concentrate/concentrate-grow-liquidity-2d-args-coder.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/concentrate/concentrate-grow-liquidity-2d-args-coder.ts
typescript/swap-vm/src/swap-vm/instructions/concentrate/concentrate-grow-liquidity-2d-args.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/concentrate/concentrate-grow-liquidity-2d-args.ts
typescript/swap-vm/src/swap-vm/instructions/concentrate/concentrate-liquidity-calculator/concentrate-liquidity-calculator.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/concentrate/concentrate-liquidity-calculator/concentrate-liquidity-calculator.ts
typescript/swap-vm/src/swap-vm/instructions/concentrate/concentrate-liquidity-calculator/types.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/concentrate/concentrate-liquidity-calculator/types.ts
typescript/swap-vm/src/swap-vm/instructions/concentrate/concentrate-liquidity-math/concentrate-liquidity-math.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/concentrate/concentrate-liquidity-math/concentrate-liquidity-math.ts
typescript/swap-vm/src/swap-vm/instructions/concentrate/opcodes.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/concentrate/opcodes.ts
typescript/swap-vm/src/swap-vm/instructions/concentrate/price-range/price-range.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/concentrate/price-range/price-range.ts
typescript/swap-vm/src/swap-vm/instructions/concentrate/price-range/types.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/concentrate/price-range/types.ts
typescript/swap-vm/src/swap-vm/instructions/concentrate/price/price.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/concentrate/price/price.ts
typescript/swap-vm/src/swap-vm/instructions/concentrate/price/types.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/concentrate/price/types.ts
typescript/swap-vm/src/swap-vm/instructions/concentrate/token-reserve/token-reserve.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/concentrate/token-reserve/token-reserve.ts
typescript/swap-vm/src/swap-vm/instructions/concentrate/token-reserve/types.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/concentrate/token-reserve/types.ts
typescript/swap-vm/src/swap-vm/instructions/controls/deadline-args-coder.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/controls/deadline-args-coder.ts
typescript/swap-vm/src/swap-vm/instructions/controls/deadline-args.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/controls/deadline-args.ts
typescript/swap-vm/src/swap-vm/instructions/controls/jump-args-coder.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/controls/jump-args-coder.ts
typescript/swap-vm/src/swap-vm/instructions/controls/jump-args.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/controls/jump-args.ts
typescript/swap-vm/src/swap-vm/instructions/controls/jump-if-token-args-coder.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/controls/jump-if-token-args-coder.ts
typescript/swap-vm/src/swap-vm/instructions/controls/jump-if-token-args.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/controls/jump-if-token-args.ts
typescript/swap-vm/src/swap-vm/instructions/controls/only-taker-token-balance-gte-args-coder.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/controls/only-taker-token-balance-gte-args-coder.ts
typescript/swap-vm/src/swap-vm/instructions/controls/only-taker-token-balance-gte-args.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/controls/only-taker-token-balance-gte-args.ts
typescript/swap-vm/src/swap-vm/instructions/controls/only-taker-token-balance-non-zero-args-coder.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/controls/only-taker-token-balance-non-zero-args-coder.ts
typescript/swap-vm/src/swap-vm/instructions/controls/only-taker-token-balance-non-zero-args.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/controls/only-taker-token-balance-non-zero-args.ts
typescript/swap-vm/src/swap-vm/instructions/controls/only-taker-token-supply-share-gte-args-coder.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/controls/only-taker-token-supply-share-gte-args-coder.ts
typescript/swap-vm/src/swap-vm/instructions/controls/only-taker-token-supply-share-gte-args.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/controls/only-taker-token-supply-share-gte-args.ts
typescript/swap-vm/src/swap-vm/instructions/controls/only-tx-origin-token-balance-non-zero-args-coder.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/controls/only-tx-origin-token-balance-non-zero-args-coder.ts
typescript/swap-vm/src/swap-vm/instructions/controls/only-tx-origin-token-balance-non-zero-args.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/controls/only-tx-origin-token-balance-non-zero-args.ts
typescript/swap-vm/src/swap-vm/instructions/controls/opcodes.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/controls/opcodes.ts
typescript/swap-vm/src/swap-vm/instructions/controls/salt-args-coder.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/controls/salt-args-coder.ts
typescript/swap-vm/src/swap-vm/instructions/controls/salt-args.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/controls/salt-args.ts
typescript/swap-vm/src/swap-vm/instructions/debug/debug-args.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/debug/debug-args.ts
typescript/swap-vm/src/swap-vm/instructions/debug/debug-empty-args.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/debug/debug-empty-args.ts
typescript/swap-vm/src/swap-vm/instructions/debug/opcodes.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/debug/opcodes.ts
typescript/swap-vm/src/swap-vm/instructions/debug/print-amount-for-swap.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/debug/print-amount-for-swap.ts
typescript/swap-vm/src/swap-vm/instructions/debug/print-context.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/debug/print-context.ts
typescript/swap-vm/src/swap-vm/instructions/debug/print-free-memory-pointer.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/debug/print-free-memory-pointer.ts
typescript/swap-vm/src/swap-vm/instructions/debug/print-gas-left.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/debug/print-gas-left.ts
typescript/swap-vm/src/swap-vm/instructions/debug/print-swap-query.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/debug/print-swap-query.ts
typescript/swap-vm/src/swap-vm/instructions/debug/print-swap-registers.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/debug/print-swap-registers.ts
typescript/swap-vm/src/swap-vm/instructions/decay/decay-xd-args-coder.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/decay/decay-xd-args-coder.ts
typescript/swap-vm/src/swap-vm/instructions/decay/decay-xd-args.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/decay/decay-xd-args.ts
typescript/swap-vm/src/swap-vm/instructions/decay/opcodes.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/decay/opcodes.ts
typescript/swap-vm/src/swap-vm/instructions/dutch-auction/dutch-auction-args-coder.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/dutch-auction/dutch-auction-args-coder.ts
typescript/swap-vm/src/swap-vm/instructions/dutch-auction/dutch-auction-args.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/dutch-auction/dutch-auction-args.ts
typescript/swap-vm/src/swap-vm/instructions/dutch-auction/opcodes.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/dutch-auction/opcodes.ts
typescript/swap-vm/src/swap-vm/instructions/empty.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/empty.ts
typescript/swap-vm/src/swap-vm/instructions/extruction/extruction-args-coder.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/extruction/extruction-args-coder.ts
typescript/swap-vm/src/swap-vm/instructions/extruction/extruction-args.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/extruction/extruction-args.ts
typescript/swap-vm/src/swap-vm/instructions/extruction/opcodes.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/extruction/opcodes.ts
typescript/swap-vm/src/swap-vm/instructions/fee/dynamic-protocol-fee/dynamic-protocol-fee-args-coder.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/fee/dynamic-protocol-fee/dynamic-protocol-fee-args-coder.ts
typescript/swap-vm/src/swap-vm/instructions/fee/dynamic-protocol-fee/dynamic-protocol-fee-args.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/fee/dynamic-protocol-fee/dynamic-protocol-fee-args.ts
typescript/swap-vm/src/swap-vm/instructions/fee/flat-fee/flat-fee-args-coder.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/fee/flat-fee/flat-fee-args-coder.ts
typescript/swap-vm/src/swap-vm/instructions/fee/flat-fee/flat-fee-args.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/fee/flat-fee/flat-fee-args.ts
typescript/swap-vm/src/swap-vm/instructions/fee/opcodes.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/fee/opcodes.ts
typescript/swap-vm/src/swap-vm/instructions/fee/protocol-fee/protocol-fee-args-coder.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/fee/protocol-fee/protocol-fee-args-coder.ts
typescript/swap-vm/src/swap-vm/instructions/fee/protocol-fee/protocol-fee-args.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/fee/protocol-fee/protocol-fee-args.ts
typescript/swap-vm/src/swap-vm/instructions/instruction.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/instruction.ts
typescript/swap-vm/src/swap-vm/instructions/invalidators/invalidate-bit-1d-args-coder.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/invalidators/invalidate-bit-1d-args-coder.ts
typescript/swap-vm/src/swap-vm/instructions/invalidators/invalidate-bit-1d-args.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/invalidators/invalidate-bit-1d-args.ts
typescript/swap-vm/src/swap-vm/instructions/invalidators/invalidate-token-in-1d-args-coder.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/invalidators/invalidate-token-in-1d-args-coder.ts
typescript/swap-vm/src/swap-vm/instructions/invalidators/invalidate-token-in-1d-args.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/invalidators/invalidate-token-in-1d-args.ts
typescript/swap-vm/src/swap-vm/instructions/invalidators/invalidate-token-out-1d-args-coder.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/invalidators/invalidate-token-out-1d-args-coder.ts
typescript/swap-vm/src/swap-vm/instructions/invalidators/invalidate-token-out-1d-args.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/invalidators/invalidate-token-out-1d-args.ts
typescript/swap-vm/src/swap-vm/instructions/invalidators/opcodes.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/invalidators/opcodes.ts
typescript/swap-vm/src/swap-vm/instructions/limit-swap/limit-swap-direction-args-coder.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/limit-swap/limit-swap-direction-args-coder.ts
typescript/swap-vm/src/swap-vm/instructions/limit-swap/limit-swap-direction-args.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/limit-swap/limit-swap-direction-args.ts
typescript/swap-vm/src/swap-vm/instructions/limit-swap/opcodes.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/limit-swap/opcodes.ts
typescript/swap-vm/src/swap-vm/instructions/min-rate/min-rate-args-coder.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/min-rate/min-rate-args-coder.ts
typescript/swap-vm/src/swap-vm/instructions/min-rate/min-rate-args.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/min-rate/min-rate-args.ts
typescript/swap-vm/src/swap-vm/instructions/min-rate/opcodes.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/min-rate/opcodes.ts
typescript/swap-vm/src/swap-vm/instructions/opcode.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/opcode.ts
typescript/swap-vm/src/swap-vm/instructions/oracle-price-adjuster/opcodes.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/oracle-price-adjuster/opcodes.ts
typescript/swap-vm/src/swap-vm/instructions/oracle-price-adjuster/oracle-price-adjuster-args-coder.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/oracle-price-adjuster/oracle-price-adjuster-args-coder.ts
typescript/swap-vm/src/swap-vm/instructions/oracle-price-adjuster/oracle-price-adjuster-args.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/oracle-price-adjuster/oracle-price-adjuster-args.ts
typescript/swap-vm/src/swap-vm/instructions/pegged-swap/opcodes.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/pegged-swap/opcodes.ts
typescript/swap-vm/src/swap-vm/instructions/pegged-swap/pegged-swap-args-coder.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/pegged-swap/pegged-swap-args-coder.ts
typescript/swap-vm/src/swap-vm/instructions/pegged-swap/pegged-swap-args.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/pegged-swap/pegged-swap-args.ts
typescript/swap-vm/src/swap-vm/instructions/pegged-swap/pegged-swap-calculator/pegged-swap-calculator.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/pegged-swap/pegged-swap-calculator/pegged-swap-calculator.ts
typescript/swap-vm/src/swap-vm/instructions/pegged-swap/pegged-swap-calculator/types.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/pegged-swap/pegged-swap-calculator/types.ts
typescript/swap-vm/src/swap-vm/instructions/pegged-swap/pegged-swap-math/pegged-swap-math.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/pegged-swap/pegged-swap-math/pegged-swap-math.ts
typescript/swap-vm/src/swap-vm/instructions/pegged-swap/price/pegged-price.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/pegged-swap/price/pegged-price.ts
typescript/swap-vm/src/swap-vm/instructions/pegged-swap/price/types.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/pegged-swap/price/types.ts
typescript/swap-vm/src/swap-vm/instructions/pegged-swap/rate-resolver.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/pegged-swap/rate-resolver.ts
typescript/swap-vm/src/swap-vm/instructions/pegged-swap/types.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/pegged-swap/types.ts
typescript/swap-vm/src/swap-vm/instructions/twap-swap/opcodes.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/twap-swap/opcodes.ts
typescript/swap-vm/src/swap-vm/instructions/twap-swap/twap-swap-args-coder.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/twap-swap/twap-swap-args-coder.ts
typescript/swap-vm/src/swap-vm/instructions/twap-swap/twap-swap-args.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/twap-swap/twap-swap-args.ts
typescript/swap-vm/src/swap-vm/instructions/types.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/types.ts
typescript/swap-vm/src/swap-vm/instructions/utils/bigint-sqrt.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/utils/bigint-sqrt.ts
typescript/swap-vm/src/swap-vm/instructions/utils/truncate-human-decimal-string.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/utils/truncate-human-decimal-string.ts
typescript/swap-vm/src/swap-vm/instructions/xyc-swap/opcodes.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/xyc-swap/opcodes.ts
typescript/swap-vm/src/swap-vm/instructions/xyc-swap/xyc-swap-xd-args-coder.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/xyc-swap/xyc-swap-xd-args-coder.ts
typescript/swap-vm/src/swap-vm/instructions/xyc-swap/xyc-swap-xd-args.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/xyc-swap/xyc-swap-xd-args.ts
typescript/swap-vm/src/swap-vm/maker-traits.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/maker-traits.ts
typescript/swap-vm/src/swap-vm/order.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/order.ts
typescript/swap-vm/src/swap-vm/programs/aqua-program-builder.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/programs/aqua-program-builder.ts
typescript/swap-vm/src/swap-vm/programs/program-builder.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/programs/program-builder.ts
typescript/swap-vm/src/swap-vm/programs/regular-program-builder.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/programs/regular-program-builder.ts
typescript/swap-vm/src/swap-vm/programs/swap-vm-program.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/programs/swap-vm-program.ts
typescript/swap-vm/src/swap-vm/strategies/aqua-amm-strategy.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/strategies/aqua-amm-strategy.ts
typescript/swap-vm/src/swap-vm/strategies/aqua-pegged-amm-strategy.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/strategies/aqua-pegged-amm-strategy.ts
typescript/swap-vm/src/swap-vm/strategies/aqua-xyc-amm-strategy.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/strategies/aqua-xyc-amm-strategy.ts
typescript/swap-vm/src/swap-vm/strategies/types.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/strategies/types.ts
typescript/swap-vm/src/swap-vm/taker-traits.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/taker-traits.ts
typescript/aqua/src/aqua-protocol-contract/aqua-protocol-contract.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/aqua/src/aqua-protocol-contract/aqua-protocol-contract.ts
typescript/aqua/src/aqua-protocol-contract/constants.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/aqua/src/aqua-protocol-contract/constants.ts
typescript/aqua/src/aqua-protocol-contract/types.ts | https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/aqua/src/aqua-protocol-contract/types.ts
    
#### Versions Log

**SwapVM & Aqua TypeScript SDK**

Date                                      | Commit Hash | Note
-------------------------------------------| --- | ---
16.09.2026 | 715b12b311193d6091f4bdb5f294db69a9e14596 | Initial Commit
26.10.2026 | 7d6c48d487da177babbd44f0302b8d7f64af0fad | Commit with Updates
26.10.2026 | 2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f | Commit for Re-audit
05.11.2026 | eacf331e66fe5c453e9c59327cfac41d8a1df288 | Commit with Updates

**SwapVM**

Date                                      | Commit Hash | Note
-------------------------------------------| --- | ---
16.09.2026 | be0a9cc840bb63b9f1abf864a39f4393e1a7312e | Reference commit for parity check

**Aqua Protocol**

Date                                      | Commit Hash | Note
-------------------------------------------| --- | ---
16.09.2026 | af53fc31b636c683a6b72cf4755f5aad089c12e8 | Reference commit for parity check
    
#### Release Verification

The published release [`sdk-core/v0.2.0`](https://github.com/1inch/sdks/releases#release-sdk-core/v0.2.0) was verified against the audited codebase. The annotated Git tag `sdk-core/v0.2.0` resolves to commit `eacf331e66fe5c453e9c59327cfac41d8a1df288`, which matches the commit reviewed during the audit's fix-verification stage with no additional code changes beyond the scope.
    
### 1.4 Security Assessment Methodology
    
#### Project Flow

| **Stage** | **Scope of Work** |
|-----------|------------------|
| **Stage 1: Interim Audit** | **Project Architecture Review:**<br>**Objective:** Understand the overall structure of the protocol and identify potential security risks, including the primitives and abstractions implemented by the system and where design or integration weaknesses could be exploited.<br> - Understanding overall system design and service and module interactions.<br> - Mapping responsibilities of each component and protocol workflows.<br> - Conducting a thorough line-by-line review of the codebase and modules.<br> - Tracing request and data flows, trust boundaries, and state transitions.<br> - Identifying external integrations, RPC and API surfaces, and third-party dependencies.<br> - Forming an independent architectural understanding directly from code before validating documentation.<br> - Running the project test suite to observe behavior and encoded invariants. |
| **Stage 1: Interim Audit** | **Adversarial Code Review:**<br>**Objective:** Identify potential vulnerabilities specific to the protocol architecture, business logic, and economic mechanisms.<br> - Analyzing the codebase from an attacker's perspective: what can fail, not only what works.<br> - Searching for edge cases, invalid assumptions, unexpected call and message sequences, and unsafe state transitions.<br> - Attempting to violate protocol invariants and find where guarantees break.<br> - Analyzing the authorization surface, input validation, and the encoding parity the on-chain side relies on.<br> - Writing targeted tests, modelling adversarial scenarios, mutation testing, fuzzing, and PoC exploits.<br> - Independent exploit-path discovery by each auditor to reduce anchoring bias.<br> - Collaborative pair-auditing of high-risk code led by the Team Lead. |
| **Stage 1: Interim Audit** | **Systematic Vulnerability Analysis:**<br>**Objective:** Apply structured analysis and known attack patterns to ensure comprehensive coverage across the codebase.<br> - Reviewing code against an internally maintained vulnerability checklist derived from past exploits and research.<br> - Analyzing common off-chain attack classes: authentication and authorization bypass, input validation and deserialization, race conditions and idempotency, secret and key handling, dependency and supply-chain risk, encoding parity with the on-chain parser.<br> - Using proprietary AI tooling to surface candidate issues across broader attack vectors.<br> - Manually validating and triaging AI-generated candidates. |
| **Stage 1: Interim Audit** | **Consolidation of Auditors' Reports:**<br>**Objective:** Merge interim inputs from all auditors into a coherent report with consistent severity levels and reproducible findings.<br> - Cross-checking findings across auditors; consolidating and deduplicating issues.<br> - Resolving discrepancies in severity assessments.<br> - Using proprietary AI tooling to assist with report drafting and consistency checks.<br> - Manually reviewing and finalizing the report narrative for client review. |
| **Stage 2: Re-audit** | **Re-audit:**<br>**Objective:** Verify that client remediations are correctly implemented and the updated code introduces no new vulnerabilities.<br> - Confirming each remediation matches the original recommendation.<br> - Documenting rationale for any unresolved findings.<br> - Verifying modified logic and integration points remain secure.<br> - Executing the test suite after remediation, targeting fixed areas.<br> - Running AI tooling on the updated codebase. |


### 1.5 Risk Classification

#### Severity Level Matrix

| Severity  | Impact: High | Impact: Medium | Impact: Low |
|-----------|-------------|---------------|-------------|
| **Likelihood: High**   | Critical   | High    | Medium  |
| **Likelihood: Medium** | High       | Medium  | Low     |
| **Likelihood: Low**    | Medium     | Low     | Low     |

#### Impact

- **High** – Loss or theft of user or protocol assets, compromise of keys, credentials or privileged access, or an attacker acting on behalf of users or operators.
- **Medium** – Partial or temporary loss of a security property, such as disruption that needs operator intervention, exposure of sensitive data, or incorrect outputs that do not directly move funds.
- **Low** – Limited security effect, such as degraded behavior that recovers on its own, with no assets or sensitive data at risk.

#### Likelihood

- **High** – Any external party can trigger it, or it arises under normal operating conditions.
- **Medium** – Needs specific conditions, such as an authenticated or trusted actor, a particular configuration, or a failing external dependency.
- **Low** – Needs privileged access to the system or its infrastructure, or an unlikely combination of conditions.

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
| **Medium**   | 14 |
| **Low**      | 22 |

## 2. Findings Report

### 2.1 Critical

NOT FOUND
    
---

### 2.2 High

#### 1. `computeBalances` ports a reverted contract formula and silently mis-sizes concentrated-liquidity deposits
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
`computeBalances` computes `bLt` as `L * (max - spot) / floor(max * spot / 1e18)` ([`concentrate-liquidity-math.ts:60-77`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/concentrate/concentrate-liquidity-math/concentrate-liquidity-math.ts#L60-L77)) - a verbatim port of a contract formula that existed only from [`657de5e`](https://github.com/1inch/swap-vm/commit/657de5e) (2026-03-19) to `e669c8f` (2026-03-25) and shipped in no tag; the pinned and deployed contracts use a difference of reciprocal sqrt prices ([`XYCConcentrate.sol:57-72`](https://github.com/1inch/swap-vm/blob/be0a9cc840bb63b9f1abf864a39f4393e1a7312e/src/instructions/XYCConcentrate.sol#L57-L72)), and the stale NatSpec there still describing the old form is the likely source - the SDK JSDoc repeats it. The forms are algebraically equal but round differently: the SDK truncates the denominator, so the error grows as `max * spot` approaches 1e18 - a cheap token0 - where the SDK overstates the required balance manyfold or throws a division-by-zero the contract does not have. On normal pairs the divergence is dust.

The output is what makers ship: `ConcentrateLiquidityCalculator` and `PriceRange` are the SDK's sizing API ([`concentrate-liquidity-calculator.ts:42-85`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/concentrate/concentrate-liquidity-calculator/concentrate-liquidity-calculator.ts#L42-L85)), and on-chain the pool's opening price is implied by the actually shipped reserves, so a wrong ratio opens the pool away from the maker's spot and arbitrage extracts the difference. Reproduced on the pinned router through the full ship -> quote/swap path with an 18-decimal token at raw price 1.4e-6: the pool opened 17.754% below the specified spot, roughly 1.6% of position value extractable; on standard pairs the effect is dust-level.

The issue is classified High severity because a maker using the SDK's own sizing API correctly, on deployed contracts, silently receives amounts that open the pool at the wrong price and lose value to arbitrage.
##### Recommendation
We recommend adopting the deployed contract's reciprocal formula, deriving SDK math from a single source instead of hand-copying, correcting the stale NatSpec in the contract, and adding a round-trip test asserting that reserves computed for a target spot re-derive that spot within tolerance.

> **Client's Commentary:**
> Fixed: https://github.com/1inch/sdks/pull/100

---

### 2.3 Medium

#### 1. `balances` and `jumpIfToken` coders encode 10-byte token halves where the contracts read 20-byte addresses
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
`Address.lastHalf()` returns the last 20 hex characters of an address, i.e. 10 bytes (defined in the out-of-scope sdk-core, [`address.ts:54-56`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/sdk-core/src/domains/address.ts#L54-L56)). `BalancesArgsCoder` and `JumpIfTokenArgsCoder` write this half for `STATIC_BALANCES_XD` / `DYNAMIC_BALANCES_XD` and `JUMP_IF_TOKEN_IN` / `JUMP_IF_TOKEN_OUT` ([`balances-args-coder.ts:10-24`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/balances/balances-args-coder.ts#L10-L24), [`jump-if-token-args-coder.ts:9-15`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/controls/jump-if-token-args-coder.ts#L9-L15)), while the contracts parse full 20-byte addresses ([`Balances.sol:30-39`](https://github.com/1inch/swap-vm/blob/be0a9cc840bb63b9f1abf864a39f4393e1a7312e/src/instructions/Balances.sol#L30-L39), [`Controls.sol:80-98`](https://github.com/1inch/swap-vm/blob/be0a9cc840bb63b9f1abf864a39f4393e1a7312e/src/instructions/Controls.sol#L80-L98), identical in the deployed [v1.0.2](https://github.com/1inch/swap-vm/blob/v1.0.2/src/instructions/Balances.sol#L30-L39)). The sibling `onlyTaker*` / `onlyTxOrigin*` coders use `addAddress` and encode all 20 bytes, so the divergence is limited to these two. The SDK tests stay green because they compare the coders against themselves; a differential run against the compiled on-chain `*ArgsBuilder` libraries mismatches exactly on these cases.

Every contract-side read is a bounds-checked `args.slice(start, end, error)`, and the SDK payload is always shorter than the layout requires, so a program using these opcodes reverts deterministically (`BalancesParsingMissingInitialBalances` for balances, `ControlsMissingTokenArg` for `jumpIfToken`) rather than executing different logic. A shipped strategy therefore cannot swap until docked - the funds stay withdrawable and nothing is misdirected. In the opposite direction, decoding a valid on-chain program through the affected coders silently misparses the arguments (misaligned offsets), misleading integrators that parse order data off-chain.

The issue is classified Medium severity because the impact is limited to a non-executable strategy and silently wrong off-chain parsing, and only hand-built programs are affected - no shipped strategy uses these opcodes - but the encoding succeeds with no diagnostic at all.
##### Recommendation
We recommend restoring the full 20-byte address encoding (`Address` + `addAddress`) in both coders, matching the sibling controls coders. A cross-validation test against the compiled on-chain `*ArgsBuilder` libraries would prevent this class of drift.

> **Client's Commentary:**
> Fixed: https://github.com/1inch/sdks/pull/108

---

#### 2. One-sided concentrated-liquidity range zeroes the maker's fixed reserve
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
`computeFixedAllocation` passes the fixed amount for one side and `UINT_256_MAX` for the other ([`price-range.ts:102-132`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/concentrate/price-range/price-range.ts#L102-L132)); in `computeLiquidityFromAmounts`, a side with the spot on its bound discards its input and returns `UINT_256_MAX` ([`concentrate-liquidity-math.ts:33-39`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/concentrate/concentrate-liquidity-math/concentrate-liquidity-math.ts#L33-L39)). One-sided ranges are supported - `fromPriceBounds` builds them with the spot on a bound ([`price-range.ts:76-85`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/concentrate/price-range/price-range.ts#L76-L85)) - and fixing the token such a range does not consume drops the fixed amount entirely: fixing 1,000,000 USDC on a spot-at-max range returns `reserve0 = 0` and `reserve1` around 5.87e76 WETH, no error. The contract counterpart reverts on the same input - `Panic(0x11)` in the helper, and `Aqua.ship` rejects the oversized result with `SafeCastOverflowedUintDowncast(248, amount)` ([`XYCConcentrate.sol:79-93`](https://github.com/1inch/swap-vm/blob/be0a9cc840bb63b9f1abf864a39f4393e1a7312e/src/instructions/XYCConcentrate.sol#L79-L93)) - while the SDK's unbounded bigint math completes it silently.

The issue is classified Medium severity because a supported configuration silently produces a meaningless allocation with no fund-loss path - the output cannot execute.
##### Recommendation
We recommend a distinct sentinel for the unbounded side, rejecting in `computeFixedAllocation` a fixed token the range does not consume, or computing the liquidity from the fixed side without substituting the sentinel.

> **Client's Commentary:**
> Fixed: https://github.com/1inch/sdks/pull/117

---

#### 3. Unreachable program body with `allowZeroAmountIn` becomes a free withdrawal
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
In exact-out mode the taker's request seeds `query.amountOut` directly and the program computes the counter-`amountIn` ([`SwapVM.sol:141-142`](https://github.com/1inch/swap-vm/blob/be0a9cc840bb63b9f1abf864a39f4393e1a7312e/src/SwapVM.sol#L141-L142)); an empty body or a `jump` past the end terminates the program without computing anything, and the taker's payment is entirely gated on `if (ctx.swap.amountIn > 0)` ([`SwapVM.sol:229`](https://github.com/1inch/swap-vm/blob/be0a9cc840bb63b9f1abf864a39f4393e1a7312e/src/SwapVM.sol#L229)). With `allowZeroAmountIn` set - a flag the SDK exposes, defaults to false, and no shipped strategy uses ([`maker-traits.ts:70-75`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/maker-traits.ts#L70-L75)) - the on-chain require passes, the taker receives the requested amount and pays nothing: executed on the router, an exact-out taker receives 20e18 of token B for 0 of token A, repeatable until the maker's inventory is empty. The SDK builds and signs such a program without any check.

The issue is classified Medium severity because the impact is direct fund loss, but reaching it needs an undocumented maker misconfiguration - a hand-built empty program, the flag set deliberately, no test fill - with no attacker vector or documented pattern.
##### Recommendation
We recommend rejecting empty or unreachable program bodies in `build()` and rejecting `allowZeroAmountIn` where the program provides no payment path.

> **Client's Commentary:**
> **Client:** `build()` has been fixed here: https://github.com/1inch/sdks/pull/131 
> As for `allowZeroAmountIn where the program provides no payment path`, the warning comment was added
>
> **MixBytes:** PR #131 rejects empty programs in build() and adds an explicit warning to allowZeroAmountIn describing execution paths that terminate without calculating the taker’s payment. The jump-to-program-end path remains constructible and is not rejected by build() or flagged by the current linter - for example, a single jump targeting the program length can still produce a zero-payment exact-out withdrawal when the maker deliberately enables allowZeroAmountIn. We nevertheless accept this finding as Fixed: the builder is intentionally a low-level, general-purpose tool, the dangerous flag is opt-in, and the residual behavior is now explicitly documented as the program author’s responsibility.

---

#### 4. `sliceBytes` treats an empty first hook slice as unbounded, corrupting order decode
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
`parseHook` slices a flagged hook by its cumulative offsets ([`maker-traits.ts:393-395`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/maker-traits.ts#L393-L395)); for a first hook with empty data both offsets are 0, and `HexString.sliceBytes` maps `end = 0` to "no upper bound" via a truthiness check ([`hex-string.ts:50`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/sdk-core/src/domains/hex-string.ts#L50), out-of-scope sdk-core), so `sliceBytes(0, 0)` returns the whole remaining blob - the other hooks' data and the program ([`order.ts:57-64`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/order.ts#L57-L64) feeds `hooksData ++ program`). On-chain the same slice is empty and valid: the bounded `Calldata.slice(0, 0)` returns empty and a flagged hook with empty data is accepted. Decoding such a valid order and re-encoding it produces different `data` and a different order hash - BadSignature or a wrong Aqua strategyHash on resubmission, and the hook receives program bytes instead of empty data. No test covers empty hook data.

The issue is classified Medium severity because a valid on-chain order round-trips into a silently corrupted one - DoS-grade corruption, not direct fund loss.
##### Recommendation
We recommend special-casing empty slices in `parseHook` (`endDataIdx <= startDataIdx` returns an empty Interaction) or distinguishing `end === 0` from `undefined` in `sliceBytes`, and adding an empty-first-hook round-trip test.

> **Client's Commentary:**
> Fixed: https://github.com/1inch/sdks/pull/129

---

#### 5. `0x` payloads are rejected as invalid bytes: empty hooks and payload-less extruction cannot be expressed or re-encoded
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
`isHexBytes` rejects `0x` - its [regex requires at least one hex character](https://github.com/1inch/ts-byte-utils-lib/blob/master/src/validations.ts) - even though `HexString.EMPTY` is a valid `HexString`. Two surfaces. Hooks: `Interaction`'s constructor asserts `isHexBytes(data)` ([`interaction.ts:11-23`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/sdk-core/src/domains/interaction.ts#L11-L23), out-of-scope sdk-core), and the SDK stores hooks as `Interaction`, so a hook with empty `makerData` - valid on-chain, with or without a 20-byte target - can be neither constructed nor decoded ([`maker-traits.ts:397-401`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/maker-traits.ts#L397-L401)): `Order.decode` throws on such strategies, and the dummy-byte workaround changes the orderHash. Extruction: the coder unconditionally calls `addBytes` ([`extruction-args-coder.ts:12`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/extruction/extruction-args-coder.ts#L12)), which asserts `isHexBytes` and throws `Invalid bytes` on an empty payload, so `extruction({ target, extructionArgs: HexString.EMPTY })` cannot be built although the on-chain instruction requires only the 20-byte target; `decode` accepts the 20-byte form, and `ProgramBuilder.decode(program).build()` then throws on re-encode - an on-chain-valid program fails round-trip, breaking indexers that rebuild foreign programs.

The issue is classified Medium severity because classes of valid on-chain orders and programs cannot be created, parsed, or round-tripped through the SDK - no fund loss, but the SDK cannot represent them at all.
##### Recommendation
We recommend making `0x` a valid bytes value across the stack - allowing it in `isHexBytes`/`addBytes` in byte-utils and dropping the redundant assert in `Interaction` (the `HexString` constructor already guarantees valid even-length hex) - or special-casing empty payloads in `parseHook` and `ExtructionArgsCoder.encode`.

> **Client's Commentary:**
> Fixed: https://github.com/1inch/sdks/pull/126

---

#### 6. `TakerTraits.with()` mutates in place, contradicting its documented contract
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
`TakerTraits.with()` is documented to create a new instance but does `Object.assign(this, data)` and returns `this` ([`taker-traits.ts:255-263`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/taker-traits.ts#L255-L263)); the return type `this` confirms the aliasing, and `MakerTraits.with()` shares the code but documents the mutation honestly. A base used as a template is therefore mutated by every derived call: `base.with({ customReceiver: A })` followed by `base.with({ customReceiver: B })` leaves all references holding B, and bytes encoded after the second call - deferred params, quote-then-swap - pay B where A was intended; the same applies to `threshold` and `deadline`. `Object.assign` also copies `undefined` values that `Partial<...>` permits: `with({ threshold: undefined })` silently drops the slippage threshold from the encoded bytes, and `with({ customReceiver: undefined })` leaves traits whose `encode()` throws a TypeError.

The issue is classified Medium severity because the method violates its documented contract and can silently encode a wrong receiver or drop the slippage threshold - no SDK-internal code uses `with()`, and no direct fund-loss mechanism in the SDK itself.
##### Recommendation
We recommend returning a new instance (`TakerTraits.new({ ...this, ...patch })`), stripping `undefined` keys from the patch, and aligning `MakerTraits.with()` or its documentation.

> **Client's Commentary:**
> Fixed comment and added a new method to handle the new-instance return use case (.with hasn't changed for backwards compatibility): https://github.com/1inch/sdks/pull/116

---

#### 7. Aqua-incompatible `shouldUnwrap`/`customReceiver` encode cleanly and always revert at swap
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
`MakerTraits.default()` sets Aqua mode, and `encode()` packs flags with no cross-field validation ([`maker-traits.ts:293-366`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/maker-traits.ts#L293-L366)), so Aqua traits combined with `shouldUnwrap` or a `customReceiver` other than the maker encode without error. On-chain both combinations are hard-rejected inside the `amountIn > 0` branch ([`SwapVM.sol:229-233`](https://github.com/1inch/swap-vm/blob/be0a9cc840bb63b9f1abf864a39f4393e1a7312e/src/SwapVM.sol#L229-L233)), so `ship` succeeds and `quote` returns a price while every non-zero-`amountIn` swap reverts with `MakerTraitsUnwrapIsIncompatibleWithAqua` or `MakerTraitsCustomReceiverIsIncompatibleWithAqua` - the strategy is untradeable until docked, discovered only after ship. The SDK's own documentation suggests the combination: the JSDoc example for `with()` is `MakerTraits.default().with({ shouldUnwrap: true })` ([`maker-traits.ts:245-254`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/maker-traits.ts#L245-L254)), which is Aqua by default and therefore always reverts; the `customReceiver` description ("receiver of the maker's output assets") is also wrong - on-chain the receiver takes `tokenIn`, the taker's payment, and under Aqua only the maker itself. Confirmed on a real router: the doc-example traits quote fine and swap reverts; `customReceiver` equal to the maker passes.

The issue is classified Medium severity because the SDK's documented example produces a strategy that ships and quotes but can never execute - inventory stuck until `dock`, no fund loss, and no shipped strategy sets these flags itself.
##### Recommendation
We recommend validating the invariant in `MakerTraits.encode()` (throw under Aqua when `shouldUnwrap` is set or `customReceiver` is non-zero and not the maker), replacing the JSDoc example with a compatible one, and correcting the `customReceiver` description.

> **Client's Commentary:**
> Fixed: https://github.com/1inch/sdks/pull/132

---

#### 8. `PeggedPrice` truncates the rate before reserves, opening pegged pools off the set price
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
`fromHuman` computes the raw gt-per-lt rate with an integer division that truncates to whole 1e18 units ([`pegged-price.ts:84-88`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/pegged-swap/price/pegged-price.ts#L84-L88)), and the raw round-trip through `fromGtPerLtE18`/`toGtPerLtE18` truncates again ([`:108-119`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/pegged-swap/price/pegged-price.ts#L108-L119), [`:166-171`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/pegged-swap/price/pegged-price.ts#L166-L171)); `PeggedSwapCalculator.computeFixedAllocation` sizes reserves from the rounded rate ([`pegged-swap-calculator.ts:45-58`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/pegged-swap/pegged-swap-calculator/pegged-swap-calculator.ts#L45-L58)). When Lt has far more decimals than Gt the rate is a small integer and the truncation is material: for PDAI (Lt, 18 decimals) / PEURS (Gt, 2) at 0.9951 PDAI per PEURS, the exact parse 995100000000000000 yields a rate of 100.4924 that truncates to 100, so fixing 100,000 PDAI returns 100,000.00 PEURS instead of 100,492.41 - the pool opens 0.492% off, confirmed in execution, and an arbitrageur extracts the difference. Modeled loss at the pinned cap (`A <= 2`, wide bands) is 3-6 PDAI per 100,000; on production `v1.0.x` narrow bands (`A` around 250) the deviation can exceed the whole band, with a modeled loss around 0.2% of position value.

The issue is classified Medium severity because a realistic decimal-asymmetric pair gets a silently wrong opening price with a bounded fund-loss path through the public calculator - the strategy itself does not compute reserves, so an explicit calculator call is required.
##### Recommendation
We recommend storing the price as an exact fraction of minimal units and rounding only the final token amounts, and adding a full-path test (`fromHuman` -> `computeFixedAllocation` -> `ship` -> `quote/swap`) for pairs with different decimals.

> **Client's Commentary:**
> Fixed: https://github.com/1inch/sdks/pull/122

---

#### 9. `SaltArgs` is uint64-only: foreign strategies with non-8-byte salts fail to decode or silently change
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
On-chain the salt is arbitrary bytes - `buildSalt(bytes)` preserves any length ([`Controls.sol:13-19`](https://github.com/1inch/swap-vm/blob/be0a9cc840bb63b9f1abf864a39f4393e1a7312e/src/instructions/Controls.sol#L13-L19)) and `_salt` never reads its args - but the SDK represents it as a `uint64`: `encode` writes exactly 8 bytes and `decode` reads `nextUint64()` ([`salt-args-coder.ts:9-21`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/controls/salt-args-coder.ts#L9-L21)). A valid program with a 0-7 byte salt therefore fails to decode (empty salt: `invalid bytes value`; four bytes: `Can not consume 8 bytes`), and a longer salt decodes to its first 8 bytes only, so `decode` -> `build` silently produces different program bytes, a different `Order.hash()` and `strategyHash`. For a strategy already shipped to Aqua, the re-assembled order finds no balances: `quote`/`swap` revert `SafeBalancesForTokenNotInActiveStrategy` and `dock` under the recalculated hash reverts `DockingShouldCloseAllTokens`; docking with the original hash still recovers the funds. Confirmed end to end with a 32-byte reference salt: the original strategy ships and quotes, the re-assembled one does not.

The issue is classified Medium severity because both shapes of a valid on-chain strategy break the SDK management workflow - short salts are undecodable, long salts silently become a different strategy - with funds recoverable only via the original hash; the SDK's own `withSalt` writes 8 bytes and is unaffected.
##### Recommendation
We recommend storing the raw salt bytes in `SaltArgs`, decoding them without a length limit and re-encoding them unchanged, keeping the `uint64` constructor as a separate factory.

> **Client's Commentary:**
> Fixed: https://github.com/1inch/sdks/pull/107

---

#### 10. `fromBps` computes in floating point: strategies cannot express ordinary fractional fees
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
`FlatFeeArgs.fromBps` and `ProtocolFeeArgs.fromBps` compute `BigInt(bps * 100000)` in a JS double, and `fromPercent` feeds `percent * 100` into it ([`flat-fee-args.ts:38-51`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/fee/flat-fee/flat-fee-args.ts#L38-L51), [`protocol-fee-args.ts:46-60`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/fee/protocol-fee/protocol-fee-args.ts#L46-L60)); for many decimal literals the product is non-integral (`1.1` -> `110000.00000000001`, `2.3` -> `229999.99999999997`) and `BigInt` throws `RangeError`, although the exact value is an ordinary fee the contract accepts across its full `uint32` domain. The strategies expose fees only as `number` and route them through `fromBps` at `build()` ([`aqua-xyc-amm-strategy.ts:49-65`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/strategies/aqua-xyc-amm-strategy.ts#L49-L65), likewise the pegged strategy), so `AquaXYCAmmStrategy.new().withFeeTokenIn(1.1).build()` throws and there is no bigint entry point: 17,412 of 100,001 one-decimal bps values in [0, 10000] and 1,146 of 10,001 two-decimal percents cannot be expressed through the standard maker path, with the failure landing at `build()` rather than in the setter. The low-level workaround (`new FlatFeeArgs(110000n)` plus a hand-rebuilt strategy program) exists but is impractical.

The issue is classified Medium severity because a realistic fraction of the valid fee domain cannot be created through the documented strategy API - loud failure, never wrong bytes, no fund loss.
##### Recommendation
We recommend computing the units without a double (parse the decimal string, or `Math.round` with an epsilon and range check), and accepting `bigint` fees on the strategies (`withFeeTokenInRaw` / `withProtocolFeeRaw` or overloads).

> **Client's Commentary:**
> Fixed: https://github.com/1inch/sdks/pull/104

---

#### 11. BaseFeeAdjuster `maxPriceDecay=0` is an unbounded decay floor
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
`BaseFeeAdjusterArgs` validates `maxPriceDecay` only as a uint64 ([`base-fee-adjuster-args.ts:55-58`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/base-fee-adjuster/base-fee-adjuster-args.ts#L55-L58)) while the sibling `OraclePriceAdjusterArgs` asserts `< 1e18` ([`oracle-price-adjuster-args.ts:49`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/oracle-price-adjuster/oracle-price-adjuster-args.ts#L49)); the on-chain builder adds no range check. `Math.max(priceDecay, maxPriceDecay)` ([`BaseFeeAdjuster.sol:104`](https://github.com/1inch/swap-vm/blob/be0a9cc840bb63b9f1abf864a39f4393e1a7312e/src/instructions/BaseFeeAdjuster.sol#L104), byte-identical on `v1.0.2`) makes the parameter a decay floor: 0 means an uncapped exactOut discount; `> 2e18` underflows `2e18 - maxPriceDecay` (exactIn branch, basefee > base only); `(1e18, 2e18]` breaks the adjuster's only-benefits-taker invariant by inflating exactOut amountIn above par. `quote()` runs the same adjuster, so quotes include the effect; the victim is the misconfiguring maker, reachable via `RegularProgramBuilder.baseFeeAdjuster1D`.

The issue is classified Medium severity because a silent misconfiguration can drain maker inventory during basefee spikes with no SDK guard, while the sibling args class carries the stricter check - quotes stay honest, so the harm is bounded to the misconfiguring maker.
##### Recommendation
We recommend asserting `0 < maxPriceDecay < 1e18` in `BaseFeeAdjusterArgs`, mirroring `OraclePriceAdjusterArgs`, and documenting that the parameter is a floor on decay, not a discount amount.

> **Client's Commentary:**
> Fixed: https://github.com/1inch/sdks/pull/102

---

#### 12. TakerTraits threshold defaults to `0n`, skipping the on-chain slippage check
##### Status
Acknowledged

##### Description
`threshold` defaults to `0n` ([`taker-traits.ts:68,158`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/taker-traits.ts#L68)), `encode()` then omits the threshold section, and the on-chain check is gated by `hasThreshold` (exactly-32-byte slice) ([`TakerTraits.sol:172-198`](https://github.com/1inch/swap-vm/blob/be0a9cc840bb63b9f1abf864a39f4393e1a7312e/src/libs/TakerTraits.sol#L172-L198), byte-identical on `v1.0.2`); SDK `validate()` also early-returns on `threshold === 0n` and has zero non-test callers. The README's canonical quote/swap examples ship `TakerTraits.default()`, so integrators copying them fill with no slippage bound: a validator sandwich, or a hostile maker's extruction that quotes well but extracts down to 1 wei - only `require(amountOut > 0)` bounds the loss. The constructor JSDoc discloses `0n = no threshold`, but the shipped examples teach the unprotected path, and the on-chain audit calls the threshold the last line of defense.

The issue is classified Medium severity because the SDK's own documented default path disables the only on-chain slippage protection, exposing takers to sandwiches and hostile-quote extruction - bounded by `amountOut > 0` and requiring the taker to copy the examples unchanged.
##### Recommendation
We recommend requiring an explicit threshold or an explicit opt-out in `new()`/`default()`, documenting that `0n` disables the only on-chain slippage check, and calling `validate()` automatically in quote/fill helpers.

> **Client's Commentary:**
> Only docs have been updated here: https://github.com/1inch/sdks/pull/124. Takers are professional players who mostly manage slippage on their own side. Omitting the threshold would save a bit of calldata and gas

---

#### 13. `Price.toRaw()` is a lossy input format that shifts `newConcentrate` ranges for low-priced tokens

##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
`Price.toRaw()` returns `(sqrtP * sqrtP) / 1e18` - the square of an already-floored sqrt, floored again ([`price.ts:130-135`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/concentrate/price/price.ts#L130-L135)) - and `ConcentrateGrowLiquidity2DArgs.fromRawPrices()` re-derives the bound as `bigintSqrt(raw * 1e18)` ([`concentrate-grow-liquidity-2d-args.ts:55-60`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/concentrate/concentrate-grow-liquidity-2d-args.ts#L55-L60)), so the round trip loses a whole unit whenever the raw price is small. For an 18-decimal tokenLt priced in a 6-decimal tokenGt below ~0.001 the raw price is a small integer: PEPE at 0.00001 USDC gives `sqrtP` 3162277660 and `toRaw()` 9, so `newConcentrate({ rawPriceMin: ...toRaw() })` encodes sqrt 3e9 - a 10% lower range, widening to 50% at 0.000002. The SDK's own tests use `toRaw()` output as the raw-price unit, and a maker defining the range through `Price.fromHuman`/`PriceRange` and building via the raw form ships a pool opened below the market (132 bps of the position lost to arbitrage in the reproduced scenario).

The issue is classified Medium severity because a public, documented path silently shifts program bounds for a class of realistic pairs - a bounded, one-time maker loss.
##### Recommendation
We recommend carrying program bounds as sqrt prices (exact) or scaling raw prices by 1e36, making `fromRawPrices()` reject lossy inputs, and documenting that `toRaw()` is not an input format for program bounds.

> **Client's Commentary:**
> Fixed: https://github.com/1inch/sdks/pull/121

---

#### 14. SDK assembles a limit order with no volume cap and no replay protection
##### Status
Acknowledged

##### Description
`RegularProgramBuilder` lets a maker assemble and sign a limit-order program - `staticBalancesXD` + `limitSwap1D` ([`regular-program-builder.ts:51-55`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/programs/regular-program-builder.ts#L51-L55), [`:238-244`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/programs/regular-program-builder.ts#L238-L244)) - with neither a volume cap nor replay protection, and warns about neither: `build()` checks only opcode membership ([`program-builder.ts:78-93`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/programs/program-builder.ts#L78-L93)). `_limitSwap1D` sets only the rate, `amountOut = amountIn * balanceOut / balanceIn` ([`LimitSwap.sol:49-55`](https://github.com/1inch/swap-vm/blob/be0a9cc840bb63b9f1abf864a39f4393e1a7312e/src/instructions/LimitSwap.sol#L49-L55)); the volume cap lives in the amount invalidators, which the maker did not add ([`Invalidators.sol:105-118`](https://github.com/1inch/swap-vm/blob/be0a9cc840bb63b9f1abf864a39f4393e1a7312e/src/instructions/Invalidators.sol#L105-L118)). The program is stateless - balances are re-set from their arguments on every call - so the same signature replays until the maker's balance is exhausted.

The reference documentation teaches the unsafe pattern: `PROGRAMS.md` Example A, titled "One-time limit order", is exactly this program, with the bit invalidator commented "One-time replay protection" ([`PROGRAMS.md:64-78`](https://github.com/1inch/swap-vm/blob/be0a9cc840bb63b9f1abf864a39f4393e1a7312e/docs/PROGRAMS.md#L64-L78)) - it bounds replay, not volume, and the documented example drains 5x in one execution; Example B, which adds `_invalidateTokenOut1D`, reverts at the cap ([`PROGRAMS.md:82-96`](https://github.com/1inch/swap-vm/blob/be0a9cc840bb63b9f1abf864a39f4393e1a7312e/docs/PROGRAMS.md#L82-L96)). These opcodes are outside the Aqua subset of current deployments, so the exposure begins once a full SwapVM router goes live.

The issue is classified Medium severity because a maker following the documented pattern signs an order that permits draining balances far beyond the intended amount, and the SDK assembles and signs it without any warning; however, exploitation is currently limited by the absence of a production limit-order strategy and the affected instructions being outside the deployed Aqua instruction subset.
##### Recommendation
We recommend requiring an amount invalidator (`_invalidateTokenIn1D` / `_invalidateTokenOut1D`, not the bit invalidator) in any `RegularProgramBuilder` program containing `limitSwap1D` - the generic `ProgramBuilder` stays instruction-set-agnostic - and fixing Example A in the protocol documentation (use `_limitSwapOnlyFull1D` or add `_invalidateTokenOut1D`).

> **Client's Commentary:**
> **Client:** The original idea was to use the program builder as a general-purpose builder with no business-logic restrictions. It serves as a helper for assembling real strategies.
Ready-to-use strategies live in the strategies folder. There is no limit order strategy there yet, because limit orders were out of scope for the first SwapVM deployment. The program builder supports every instruction, but the ready-to-use limit order strategy is intentionally omitted until we decide to implement and adopt it.
For now, it's fine that there are no checks. They will be added together with the limit order strategy.
>
> **MixBytes:** We agree with marking this finding as Acknowledged. RegularProgramBuilder is intentionally a low-level, general-purpose instruction assembler rather than a ready-to-use limit-order strategy, and imposing amount-invalidator requirements at this layer would restrict legitimate custom program compositions. No production limit-order strategy is currently shipped, and the affected limit-order instructions are outside the currently deployed Aqua instruction subset, so the identified fund-loss scenario is not reachable through the current production integration path. The residual risk is accepted for the present deployment scope. Before introducing a ready-to-use limit-order strategy or supporting a full SwapVM/Limit router, the implementation must include appropriate amount invalidation and replay protection, and the unsafe documented pattern must not be presented as a production-safe order template.

---

### 2.4 Low

#### 1. No step limit - a backward jump loops until out of gas and the SDK signs it without warning
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
The builders place no bound on program length or control flow: `build()` validates only opcode membership ([`program-builder.ts:47-93`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/programs/program-builder.ts#L47-L93)), so a backward `jump` assembles into an unbounded loop. Executed on the compiled router, such a program burns 3,005,327 of a 3,000,000 gas budget doing nothing. Gas is the protocol's documented bound for loops ([`README.md:983`](https://github.com/1inch/swap-vm/blob/be0a9cc840bb63b9f1abf864a39f4393e1a7312e/README.md#L983)), and the program-author checklist already assigns termination to the maker ([`PROGRAMS.md:291`](https://github.com/1inch/swap-vm/blob/be0a9cc840bb63b9f1abf864a39f4393e1a7312e/docs/PROGRAMS.md#L291)), so the harm is griefing only: the maker's order is unfillable, and a taker loses gas only by submitting without simulating first. No funds move.

The issue is classified Low severity because it is a self-inflicted, simulation-avoidable denial of service with no fund-loss path.
##### Recommendation
We recommend a lint in the standard-set builders that warns on backward jumps, unreachable instructions, and jump targets that do not land on instruction boundaries - a warning, not a rejection, since backward jumps are a legitimate pattern - and a note in the SDK README that the builders do not lint control flow.

> **Client's Commentary:**
> Added simple manual linter: https://github.com/1inch/sdks/pull/130

---

#### 2. Node `assert`-based validation can vanish in browser builds
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
All 85 argument-validation checks in the SDK are calls to Node's built-in `assert` (`import assert from 'assert'` in 23 in-scope files, e.g. [`price.ts:5`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/concentrate/price/price.ts#L5)), while the package builds with `platform: 'neutral'` and no polyfill ([`tsdown.config.js:4`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/tsdown.config.js#L4)), so resolving `"assert"` is delegated to the consumer. In Node the checks always throw; in a browser build the default outcomes are loud (a build error, or a TypeError on the first call when `assert` is stubbed via a bundler fallback), but a consumer aliasing `assert` to a no-op function silently disables every check - out-of-range `FlatFeeArgs`, `DutchAuctionArgs` and `PeggedSwapArgs` then construct without error.

The issue is classified Low severity because the silent path requires a deliberate consumer-side no-op stub, Node usage is unaffected, and voided checks mostly collapse into on-chain reverts.
##### Recommendation
We recommend replacing Node `assert` with an internal `invariant()` helper that behaves identically in every environment, before adding any further assert-based checks.

> **Client's Commentary:**
> Fixed: https://github.com/1inch/sdks/pull/101

---

#### 3. `decode()` is table-relative: the same bytes mean different instructions under different builders
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
`decode()` looks bytes up in whichever table the chosen builder carries - nothing binds a program to its table ([`program-builder.ts:20-42`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/programs/program-builder.ts#L20-L42)) - and the regular and Aqua tables diverge from wire byte 18 ([`index.ts`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/index.ts)): byte 22 is `xycSwapXD` under `RegularProgramBuilder` but EMPTY under `AquaProgramBuilder`, byte 17 is a swap under Aqua and throws under regular, bytes 20-21 are amount invalidators under regular but throw under Aqua on the args-length mismatch. A resolver or indexer using the wrong builder silently sees a different strategy than the chain will execute. Two adjacent decode defects. First, the reserved slots: a single shared `EMPTY_OPCODE` id sits at several indices, so `build()`'s `findIndex` collapses every reserved slot (bytes 1-9, and 22-26 on Aqua) to index 0, while `decode()` guards only index 0 - `decode('0x0100').build()` yields `0x0000`, changing the program bytes and their hash and producing a program `decode()` itself rejects, though both bytes are equivalent no-op slots on-chain. The slot's args are silently dropped as well (`EmptyCoder` ignores its input): `decode('0x0503aabbcc1600').build()` yields `0x00001600`, and the shortened program shifts absolute jump targets after the collapsed slot. Second, `LimitSwapDirectionArgsCoder` normalizes non-canonical direction bytes instead of rejecting them ([`limit-swap-direction-args-coder.ts:19`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/limit-swap/limit-swap-direction-args-coder.ts#L19)).

The issue is classified Low severity because the harm is off-chain misreading by an integrator using the wrong builder - only Aqua routers are deployed today and the README names the right one; the ambiguity becomes structural once a second router family goes live.
##### Recommendation
We recommend tagging programs and builders with their instruction set, making `decode()` reject EMPTY hits uniformly (not only index 0) and args-length mismatches, not placing one opcode id at several reserved indices (or having `build()` verify it re-emits the source index), decoding the direction byte strictly (0x00/0x01 only), and documenting that decode is table-relative.

> **Client's Commentary:**
> **Client:** Fixed: https://github.com/1inch/sdks/pull/135
> 
> **MixBytes:** PR #135 makes program decoding strict and byte-lossless: all reserved opcode slots are rejected, decoded arguments must re-encode byte-for-byte identically, decoding is atomic, reserved or foreign instructions are rejected during construction, and limit-swap direction bytes are restricted to 0x00 or 0x01. Decoding remains table-relative, so identical bytecode can still represent different instructions under the Regular and Aqua builders; no router or instruction-set identity is embedded in the program. We nevertheless accept this finding as Fixed, because this behavior is now explicitly documented and callers are instructed to decode using the opcode table of the target router.

---

#### 4. `toJSON()` returns a raw `bigint`, so `JSON.stringify` throws
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
`JumpArgs.toJSON()` and `JumpIfTokenArgs.toJSON()` return `nextPC` as a raw bigint ([`jump-args.ts:31-35`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/controls/jump-args.ts#L31-L35), [`jump-if-token-args.ts:19-24`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/controls/jump-if-token-args.ts#L19-L24)) - `tokenTail` is stringified on the adjacent line, and every other argument class stringifies its numeric fields. `JSON.stringify` cannot serialize a bigint, so serializing any program containing a jump throws `TypeError` while jump-free programs serialize fine.

The issue is classified Low severity because it breaks serialization robustness with no fund impact and only manifests under `JSON.stringify`.
##### Recommendation
We recommend stringifying `nextPC` (or converting it to `Number` - it is a `uint16`), matching the other argument classes.

> **Client's Commentary:**
> Fixed: https://github.com/1inch/sdks/pull/112

---

#### 5. `withDebug` opcode map diverges from the contract's debug injection
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
`withDebug` installs six debug opcodes at slots 0-5 in both builders, inserting `printAmountForSwap` at slot 3 ([`regular-program-builder.ts:36-46`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/programs/regular-program-builder.ts#L36-L46)); the contract's `_injectDebugOpcodes` installs five at slots 0-4 without it ([`Debug.sol:17-24`](https://github.com/1inch/swap-vm/blob/be0a9cc840bb63b9f1abf864a39f4393e1a7312e/src/instructions/Debug.sol#L17-L24)) - a function that exists in no swap-vm revision, although the SDK's JSDoc references `Debug._printAmountForSwap`. On every debug-enabled router (all three `*Debug` variants share the same injection) the SDK's debug instructions therefore execute the wrong functions: `debugPrintAmountForSwap` (byte 3) runs `printFreeMemoryPointer`, `debugPrintFreeMemoryPointer` (byte 4) runs `printGasLeft`, and `debugPrintGasLeft` (byte 5) is a no-op. Additionally, the SDK's own `decode()` rejects byte 0 (`printSwapRegisters`), so debug programs are non-round-trippable, and on deployed non-debug routers all six instructions are silent no-ops with no build-time warning. The SDK tests pin the SDK layout rather than comparing against the contract, so the divergence was never caught.

The issue is classified Low severity because it affects only the debug layer - the `*Debug` routers are deployed nowhere - and cannot influence production programs or funds.
##### Recommendation
We recommend deriving the debug map from the contract's injection (five opcodes, contract order), removing `printAmountForSwap` or making `debugPrintAmountForSwap()` throw until the contract has such a function, warning on `build()` that debug instructions are no-ops on deployed routers, and version-tying the layout - main moves debug opcodes to a different bank, where SDK debug bytes would dispatch to real instructions.

> **Client's Commentary:**
> Fixed: https://github.com/1inch/sdks/pull/134

---

#### 6. `mulDiv` is unbounded while the contract's `Math.mulDiv` rejects results above `uint256`
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
Both duplicated copies of `mulDiv` compute `(a * b) / c` on arbitrary-precision bigint with only a divisor check ([`concentrate-liquidity-math.ts:117-123`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/concentrate/concentrate-liquidity-math/concentrate-liquidity-math.ts#L117-L123), [`pegged-swap-math.ts:124-130`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/pegged-swap/pegged-swap-math/pegged-swap-math.ts#L124-L130)), while the contract's `Math.mulDiv` reverts when a result exceeds `uint256`: `Math.mulDiv(2^255, 2^255, 1)` reverts where the SDK returns 2^510, and `computeLiquidityFromAmounts` with `uint256/2` available reverts on-chain where the SDK returns `targetL` around 3.06e77. The same class extends to ship amounts: Aqua stores balances as `uint248` and `ship` SafeCasts each amount, so an oversized calculator result is rejected only at `ship` with `SafeCastOverflowedUintDowncast(248, amount)`, and in PeggedSwap there is a confirmed path where `ship` passes with reserves around 2e50 raw units and the next `quote` reverts `Panic(0x11)` on normalization. The value is rejected at execution, so there is no direct loss - but the SDK completes computations the contract rejects, the same mechanism behind the silent completion in the `computeFixedAllocation` finding.

The issue is classified Low severity because the unrepresentable result is rejected by the contract on execution - a divergence surfacing at transaction time, not a loss.
##### Recommendation
We recommend adding a `result <= UINT_256_MAX` check to `mulDiv` so the divergence surfaces at build time, consolidating the two duplicated copies, and validating ship amounts against the `2^248 - 1` bound Aqua accepts.

> **Client's Commentary:**
> Fixed: https://github.com/1inch/sdks/pull/119

---

#### 7. `bigintSqrt` violates the integer-square-root postcondition
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
The float branch of `bigintSqrt` (`value <= 2^53 - 1`) returns `Math.floor(Math.sqrt(Number(v)))` ([`bigint-sqrt.ts:10-12`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/utils/bigint-sqrt.ts#L10-L12)). All integers below `2^53` are exactly representable as doubles, but `Math.sqrt` rounds to nearest: for `v = n^2 - 1` with `n > 2^26`, the true root `n - 1/(2n)` is within half-ulp of `n`, so the result rounds up to `n`, violating `root^2 <= v`. The first violation is `n = 2^26 + 1` (`bigintSqrt(4503599761588224)` returns `67108865`, should be `67108864`), and one value per `n` violates across `[2^26 + 1, 94906265]` - 27,797,401 inputs. The existing test compares the float branch against itself and cannot catch it. The violations are reachable structurally, not by coincidence: in `computeLiquidityAndPrice` with bounds `2e18`/`4e18` and a 2-unit `bGt`, the discriminant equals `(2 * bLt + 1)^2 - 1` by construction, so small-balance pools hit the window exactly - `bLt = 40000000` yields `L = 160000001` where the contract's OZ `Math.sqrt` gives `160000000`. The same drift reaches the implied spot in `PriceRange.fromPriceBounds` / `computeSpotPrice` and the sqrt price in `Price.fromHuman` for ultra-cheap token0; normal pools exceed the fast-path threshold and use the exact Newton branch, and the `fromRawPrices` path is unaffected. The function is also exported for direct use.

The issue is classified Low severity because the error is a 1-wei upward-only prediction drift (at most 1.5e-8 relative) against the contract's OZ `Math.sqrt` - nothing reverts and no funds are affected.
##### Recommendation
We recommend checking `root * root > value` after the fast path and decrementing (`r * r > value ? r - 1n : r` suffices - the fast path never errs downward), or dropping the branch and starting Newton from `1n << (bitLength / 2 + 1)`, and testing the postcondition `root^2 <= v < (root + 1)^2` instead of another implementation of the same rounding.

> **Client's Commentary:**
> Fixed: https://github.com/1inch/sdks/pull/118

---

#### 8. `truncateHumanDecimalString` breaks on negative inputs
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
The function splits on the dot and reassembles via BigInt arithmetic whose sign handling is wrong for negatives ([`truncate-human-decimal-string.ts:40-51`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/utils/truncate-human-decimal-string.ts#L40-L51)): BigInt division truncates toward zero and `%` keeps the dividend's sign, so the sign migrates into the fractional part or is lost. `("-1.5", 1)` returns `"0.-5"` (not a number), `("-1.6", 0)` returns `"0"`, and `("-0.25", 1)` returns `"0.3"` - the sign silently dropped with the magnitude rounded half-up. Positive inputs, including half-up rounding, are correct. Unreachable through the SDK's own callers (`Price` asserts `sqrtP > 0`), but the function is exported.

The issue is classified Low severity because internal callers cannot produce a negative value, but the exported utility silently returns invalid or wrong values for external callers.
##### Recommendation
We recommend handling the sign explicitly, or rejecting negative input, so the function never returns a syntactically invalid string.

> **Client's Commentary:**
> Fixed: https://github.com/1inch/sdks/pull/110

---

#### 9. `TakerTraits.encode` silently drops out-of-range `threshold`/`deadline`
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
`encode()` pads rather than validates: `threshold` is hex-encoded with `padStart(64)` and `deadline` with `padStart(10)`, both gated by `> 0n` ([`taker-traits.ts:271-279`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/taker-traits.ts#L271-L279)), so a `threshold >= 2^256` becomes a 33-byte slice and a `deadline >= 2^40` (for example a nanosecond timestamp) a 6+-byte slice, while negative values encode as empty. The contract accepts the bytes but reads the threshold only from an exactly-32-byte slice and the deadline only from exactly 5 bytes, and its reference builder rejects other lengths outright (`TakerTraitsThresholdLengthInvalid`, typed `uint40`) - so an out-of-range value silently means "no threshold" / "no deadline" and the check never runs. The consequence equals the literal default semantics (a giant deadline is no deadline), the SDK's own `DeadlineArgs` coder rejects such values via `addUint40`, and the victim is only the taker who passed the value.

The issue is classified Low severity because the values are nonsense or unit mistakes, the encoded semantics match the default, and the SDK merely fails to catch the caller's error.
##### Recommendation
We recommend rejecting `threshold < 0 || threshold >= 2^256` and `deadline < 0 || deadline >= 2^40` before encoding, or validating the fields in the constructor.

> **Client's Commentary:**
> Fixed: https://github.com/1inch/sdks/pull/113

---

#### 10. `MakerTraits.decode` depends on the case of the hook-target hex string
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
`Interaction.decode` passes a raw 20-byte slice of the input to `new Address(...)` ([`interaction.ts:19-23`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/sdk-core/src/domains/interaction.ts#L19-L23), out-of-scope sdk-core), and the `Address` constructor validates through viem's `isAddress`, which is checksum-strict by default ([`address.ts:17`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/sdk-core/src/domains/address.ts#L17)): lowercase passes, valid EIP-55 mixed-case passes, any other spelling of the same bytes throws `Invalid address`. Because the slice preserves the input's case, `MakerTraits.decode(traits, hooksData)` ([`maker-traits.ts:397-401`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/maker-traits.ts#L397-L401)) rejects byte-identical hook data purely on spelling - case does not exist on-chain. `Order.decode` is unaffected in practice, as the ABI decoder returns lowercase hex.

The issue is classified Low severity because only direct `MakerTraits.decode` calls are exposed and no funds are involved.
##### Recommendation
We recommend normalizing the target slice to lowercase in `Interaction.decode`, or adding an `Address.fromBytes(...)` factory that does not checksum-validate byte-derived addresses.

> **Client's Commentary:**
> Fixed: https://github.com/1inch/sdks/pull/128

---

#### 11. `MakerTraits.decode` accepts invalid hook-data offsets
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
`parseHook` trusts the four packed offsets and slices with JS semantics - out-of-range ends clamp, `start > end` yields an empty slice, nothing is validated ([`maker-traits.ts:393-401`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/maker-traits.ts#L393-L401)) - while the on-chain reader bounds-checks every slice and reverts `MakerTraitsMissingHookData` ([`MakerTraits.sol:219-236`](https://github.com/1inch/swap-vm/blob/be0a9cc840bb63b9f1abf864a39f4393e1a7312e/src/libs/MakerTraits.sol#L219-L236)). A hostile or corrupt traits value therefore decodes cleanly through `MakerTraits.decode`/`Order.decode` with clamped or empty hook data (the no-target path accepts silently; the with-target path still throws on sub-20-byte slices) - a false-positive validation for integrators screening foreign orders, where the same traits revert on-chain. Maker hooks also run at swap settlement rather than in the static quote context, so an order can quote as valid yet fail at swap. No funds are involved.

The issue is classified Low severity because it requires hostile or corrupt input and the harm is a false-positive decode result.
##### Recommendation
We recommend validating in `parseHook` that `start <= end <= data.length`, and, when the target bit is set, that the slice is at least 20 bytes with a non-zero target.

> **Client's Commentary:**
> Fixed: https://github.com/1inch/sdks/pull/127

---

#### 12. `TakerTraits.decode` misinterprets non-canonical taker data the contract accepts
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
The contract recognizes the threshold only from an exactly-32-byte slice, the deadline only from exactly 5 bytes, and the receiver only from exactly 20 - other lengths mean no limit, no deadline, and the taker as receiver. `decode()` instead treats any non-empty section as a value ([`taker-traits.ts:180-250`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/taker-traits.ts#L180-L250)), so for the same accepted bytes it can report a threshold or deadline the contract does not have, throw on a sub-20-byte `to` (`new Address` on a short slice), or normalize a present-but-zero 20-byte `to` into "taker as receiver" where on-chain the receiver is `address(0)`. The semantics change after round-trip: `encode(decode(x))` can add a threshold, deadline, or callback - the callback flag is set whenever callback data is present at encode ([`taker-traits.ts:303-313`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/taker-traits.ts#L303-L313)), while the contract calls the callback only when the flag is set.

The issue is classified Low severity because it needs a direct `decode()` of foreign taker data, normal `build()`/`encode()` never produce the non-canonical forms, and no fund loss is shown.
##### Recommendation
We recommend applying the exact on-chain length and flag rules in `decode()`, and either extending the representation with explicit presence markers or rejecting the non-canonical forms (a present-zero `to`, a present-zero threshold) that the current model cannot round-trip without changing semantics.

> **Client's Commentary:**
> Fixed: https://github.com/1inch/sdks/pull/115

---

#### 13. README's concentrate example ignores decimals and opens the pool 10^12 off the stated price
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
The README's main quick-start and its `SimpleAmmStrategy` example translate "1500-3000 USDC per WETH" as `rawPriceMin = 1e18 / 3000n`, `rawPriceMax = 1e18 / 1500n` ([`README.md:44-49`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/README.md#L44-L49)), omitting both tokens' decimals - the SDK's own JSDoc for the same type gives the correct formula with `10^WETH_DECIMALS * 1e18 / parseUnits(..., USDC_DECIMALS)` ([`strategies/types.ts:18-28`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/strategies/types.ts#L18-L28)). The instruction prices raw balances, so for USDC (6 decimals, tokenLt) / WETH (18 decimals, tokenGt) the example's bounds are off by 10^12 in rawPrice: the pool from the example (10,000 USDC + 5 WETH) opens with WETH valued at around 1.5e15 USDC, pinned at `P_max` with the whole USDC side offered at that price - executed on the pinned router, an exact-out swap of 9,999 USDC costs the taker 6.7e-12 WETH, while the same pool with the JSDoc-formula range trades at ~2101.5 USDC per WETH inside the stated band. `XYCConcentrate.sol` is identical on `be0a9cc` and `v1.0.2`, so production behaves the same. The SDK code itself is correct, the `Price.fromHuman` / `PriceRange` path handles decimals automatically, and for equal-decimals pairs the README formula happens to be right.

The issue is classified Low severity because it is a purely documentation defect - the SDK encodes exactly what the example asks - though a maker copying the main integration example with real mainnet tokens gives away the USDC side of the position.
##### Recommendation
We recommend correcting both README examples to the decimals-aware bounds, or replacing them with the `Price.fromHuman` / `PriceRange` path that handles decimals automatically, and adding an executable test of the example against the contract.

> **Client's Commentary:**
> Fixed: https://github.com/1inch/sdks/pull/125

---

#### 14. `AquaXYCAmmStrategy` places decay after concentrate, off the canonical swap-vm order
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
The reference test for Aqua strategies with both decay and concentrate builds `aquaProtocolFeeAmountIn -> decay -> concentrate -> flatFee -> swap -> salt` ([`AquaAccounting.t.sol:239-263`](https://github.com/1inch/swap-vm/blob/be0a9cc840bb63b9f1abf864a39f4393e1a7312e/test/AquaAccounting.t.sol#L239-L263), canonical since `b9e1b02`), but the SDK's `build()` emits concentrate before decay ([`aqua-xyc-amm-strategy.ts:54-60`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/strategies/aqua-xyc-amm-strategy.ts#L54-L60)) - an order inherited from the deleted in-repo `AquaAMM.sol` strategy. Both programs execute, but the same parameters produce different program bytes (a different strategyHash than the reference strategy) and slightly different trade amounts against decay offsets, since decay applies at a different point in the balance computation. The swap-vm documentation itself calls instruction ordering security-critical for pricing.

The issue is classified Low severity because both orders are executable and no fund loss or revert is shown - the SDK strategy simply diverges from the canonical reference behavior for the same parameters.
##### Recommendation
We recommend aligning the SDK order to the canonical one, or agreeing the SDK's order with 1inch and documenting it explicitly.

> **Client's Commentary:**
> Fixed: https://github.com/1inch/sdks/pull/106

---

#### 15. Args classes accept dead configs (deadline=0, empty balances, extruction 0x0, TWAP zeros)
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
Multiple Args classes accept configs that are guaranteed-reverting or silently wrong, with no SDK error. `DeadlineArgs` has no asserts (0 always fails `block.timestamp <= deadline`, [`Controls.sol:104`](https://github.com/1inch/swap-vm/blob/be0a9cc840bb63b9f1abf864a39f4393e1a7312e/src/instructions/Controls.sol#L104)); `BalancesArgs` accepts empty lists (revert `StaticBalancesRequiresSettingBothBalances`; duplicates last-wins on-chain); `ExtructionArgs` accepts target `0x0` (call returns empty returndata, decode reverts); `TWAPSwapArgs`' six asserts are 0..UINT_256_MAX tautologies against duration division ([`TWAPSwap.sol:113-114`](https://github.com/1inch/swap-vm/blob/be0a9cc840bb63b9f1abf864a39f4393e1a7312e/src/instructions/TWAPSwap.sol#L113-L114), Panic 0x12; priceBump=0 drops compensation); `DutchAuctionArgs` allows decayFactor=0 (on-chain revert) and duration=0 (instant expiry); `ProtocolFeeArgs` allows fee=1e9 (ceilDiv Panic, [`Fee.sol:86`](https://github.com/1inch/swap-vm/blob/be0a9cc840bb63b9f1abf864a39f4393e1a7312e/src/instructions/Fee.sol#L86) - the exact-out division-by-zero the on-chain team acknowledged and declined to check for gas, making the SDK the right layer for the guard) and zero `to`. Aqua strategies gate decayPeriod with JS truthiness so `0n` silently skips; `DecayXD` decayPeriod=0 silently disables decay via early return - no panic.

The issue is classified Low severity because every affected configuration is guaranteed-reverting or self-inflicted on execution - the SDK merely fails to reject it early.
##### Recommendation
We recommend adding asserts mirroring the on-chain requires: deadline>0, non-empty duplicate-free balances, non-zero extruction target, twap duration>0 / priceBump>=1e18, decayFactor>0 / duration>0, fee<1e9 and to!=0; and `!== undefined` checks in strategies.

> **Client's Commentary:**
> Fixed: https://github.com/1inch/sdks/pull/133

---

#### 16. `TakerTraits.validate` does not mirror the full on-chain check set
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
SDK `validate()` ([`taker-traits.ts:341-368`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/taker-traits.ts#L341-L368)) mirrors only the four threshold comparisons and early-returns on `threshold === 0n`, while on-chain `validate` ([`TakerTraits.sol:172-198`](https://github.com/1inch/swap-vm/blob/be0a9cc840bb63b9f1abf864a39f4393e1a7312e/src/libs/TakerTraits.sol#L172-L198)) additionally requires `amountOut > 0`, `takerAmount == amountIn/amountOut`, and the deadline before the threshold branch. Integrators using the SDK method as an off-chain preflight get false positives - the transaction then reverts on-chain, wasting taker gas (`validate(1000n, 0n)` returns silently; the chain reverts `TakerTraitsAmountOutMustBeGreaterThanZero`). A crafted 32-zero-byte threshold section with strictThreshold always reverts on-chain but SDK decode maps it to `0n` and skips. Error names also diverge from the on-chain ones.

The issue is classified Low severity because the harm is a false-positive preflight check wasting taker gas, not a wrong execution.
##### Recommendation
We recommend mirroring the full on-chain contract (amountOut > 0, takerAmount consistency, deadline) or renaming and documenting `validate()` as threshold-only, and mirroring the on-chain error names.

> **Client's Commentary:**
> **Client:** Fixed: https://github.com/1inch/sdks/pull/114
> 
> **MixBytes:** PR #114 extends TakerTraits.validate() with the amountOut > 0 requirement, deadline enforcement, direction-specific exact-in/exact-out threshold checks, contract-aligned validation ordering, and matching error names. The helper still does not accept or validate takerAmount, so it is not a complete simulation of every on-chain validation rule. We nevertheless accept this finding as Fixed: the material preflight gaps identified in the finding have been addressed, while the residual takerAmount consistency check remains enforced on-chain and can only result in a reverted transaction rather than incorrect settlement or loss of funds.

---

#### 17. No EIP-712 domain constants or `eip712Domain()` helper shipped
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
`Order.hash()` uses the caller-supplied domain verbatim - it only asserts presence, and the aqua branch ignores it ([`order.ts:86-108`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/order.ts#L86-L108)). The routers' EIP-712 name/version are per-chain deployment config (swap-vm `Config.sol` reading `config/constants.json`; the SDK's `constants.ts` records '1inch SwapVM v1.0'/'1.0.2' only in a comment), and `SwapVMContract` has no `eip712Domain()` helper despite the ABI entry. A wrong guess yields a valid-looking hash whose signature always reverts `BadSignature`. The only hash-vs-contract test uses `MakerTraits.default()` (aqua=true), so the EIP-712 branch has zero end-to-end coverage; the `order.ts` docstring does warn callers.

The issue is classified Low severity because it is a documented DX gap rather than a defect in correct usage - the domain is knowable and the docstring warns.
##### Recommendation
We recommend shipping per-chain domain constants next to the router addresses and/or adding a helper that reads `eip712Domain()` from the router, plus an e2e signature-mode hash test for a non-aqua order.

> **Client's Commentary:**
> Fixed: https://github.com/1inch/sdks/pull/123

---

#### 18. No limit-router opcode table; LimitOpcodes renumber everything from wire byte 18
##### Status
Acknowledged

##### Description
`LimitOpcodes.sol` (identical at `be0a9cc` and `v1.0.2`) drops dynamicBalancesXD/xycSwap/concentrate/decay/pegged and renumbers everything after wire byte 17 (staticBalancesXD=17, limitSwap1D=21, dutchAuctionBalanceIn1D=25, salt=30, flatFeeAmountInXD=31). The SDK ships only the regular and aqua tables: a `RegularProgramBuilder` program submitted to a `LimitSwapVMRouter` (deployable via `make deploy-swap-vm-limit`, documented in the README) misdispatches from byte 18 - SDK dynamicBalancesXD (byte 18) hits limit-table invalidateBit1D; SDK limitSwap1D (0x19) hits `_dutchAuctionBalanceIn1D`. The SDK ships no limit-router address and the README states only AquaSwapVMRouter is deployed, so this requires deliberately targeting a non-shipped router.

The issue is classified Low severity because reaching it requires deliberately targeting a router family that is not shipped and carries no SDK address.
##### Recommendation
We recommend adding a `LimitProgramBuilder` with the LimitOpcodes table (or a loud doc note that `RegularProgramBuilder` bytes are valid only for SwapVMRouter), and having builders validate a router hint parameter.

> **Client's Commentary:**
> This would be added later. Limit order instructions are not used in production for now

---

#### 19. On-chain security warnings not ported into builder docs (extruction, fee preconditions)
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
`regular-program-builder.ts:341-352` exposes `extruction()` with a one-line docstring, while `Extruction.sol` carries CRITICAL SECURITY REQUIREMENTS and taker/resolver warnings - the instruction hands `ctx.vm.nextPC` and `ctx.swap` to maker-chosen code inside the state-changing branch, guarded only by per-orderHash reentrancy locks. Nothing in the SDK flags such programs for resolvers screening maker orders (a hostile extruction can quote well and swap to dust). The six fee builder methods likewise omit `Fee.sol`'s maker preconditions (pre-hold tokenIn + router approval for direct variants; per-order Aqua ship keyed by orderHash) and the QUOTE/SWAP DIVERGENCE warning - quotes skip the transfer/pull, so quotes succeed while swaps revert.

The issue is classified Low severity because it is a documentation gap: the on-chain code enforces the invariants, and the missing SDK-side warnings matter for resolver screening rather than execution correctness.
##### Recommendation
We recommend porting the on-chain warnings into `extruction()`/`ExtructionArgs` and the six fee builder docs - including the documented safe instruction combinations and the acknowledged taker-args desync across conditional branches - and exposing a program-analysis helper flagging extruction/debug instructions and tracing jump targets.

> **Client's Commentary:**
> Updated: https://github.com/1inch/sdks/pull/111

---

#### 20. Documentation defects: approvals, signatures, opcode catalog, examples
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
Docs contradict the audited code in a dozen places, each with misled-integrator potential. The aqua README "Example 1" ships `ship()` with no prior approve though Aqua escrows real tokens via transferFrom, and claims push/pull methods that do not exist; the swap-vm README uses wrong signatures (`aqua.ship(token, amount)` and a nonexistent `AQUA.balances(...)`; real: `ship(app, strategy, tokens[], amounts[])` and rawBalances/safeBalances). The opcode catalog headers claim 44/29 opcodes over arrays of 46/34; the README lists the unwired ORACLE_PRICE_ADJUSTER_1D as "safely encodable", omits pegged/onlyTxOrigin/IN-fee opcodes, carries a legacy "stableSwap" alias, and leaves the five experimental fee opcodes unmarked in builders. The swap-vm README bytecode example is wrong on every byte; PROGRAMS.md references a nonexistent `XYCConcentrateExperimental` function, and the pegged example's scale is wrong. Field docs contradict constructors (`dutch-auction-args.ts:40` says "1e18 = no decay" where the constructor asserts `< 1e18`).

The issue is classified Low severity because every defect is documentation-only - the code behaves correctly and each has misled-integrator rather than fund-loss potential.
##### Recommendation
We recommend regenerating the opcode catalog and bytecode examples from actual `build()` output and the opcode arrays, fixing the approve step, signatures, and field-doc contradictions, and deleting the phantom references and the stableSwap alias.

> **Client's Commentary:**
> Updated: https://github.com/1inch/sdks/pull/109

---

#### 21. Raw `PeggedSwapArgs` constructor does not enforce the x0/rateLt lower-address convention
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
On-chain, the fix for the on-chain audit's Critical direction bug made `x0`/`rateLt` mean the LOWER-address token's reserve/rate. `PeggedSwapArgs.fromTokens` implements this correctly (address-sorted, verified against the Solidity example), but the raw constructor accepts any x0/y0/rateLt/rateGt with only positivity/range asserts ([`pegged-swap-args.ts:36-47`](https://github.com/1inch/sdks/blob/715b12b311193d6091f4bdb5f294db69a9e14596/typescript/swap-vm/src/swap-vm/instructions/pegged-swap/pegged-swap-args.ts#L36-L47)): a caller passing x0 as the higher-address token's reserve reintroduces exactly the fixed Critical's economics (wrong normalization per direction, value extractable by alternating swap directions). The JSDoc states the convention but nothing enforces it, and the failure is silent - quotes come from the same wrong args, so nothing looks off until reserves are uneven.

The issue is classified Low severity because the documented, token-aware path (`fromTokens`) is correct and the raw constructor requires deliberate misuse - but the misuse silently reintroduces a fixed Critical's economics.
##### Recommendation
We recommend routing strategy/builder APIs through `fromTokens` only, or adding an optional token-pair parameter to the constructor that validates the convention; at minimum, a loud doc block on the raw constructor tying it to the on-chain `parseRatesAndBalances`.

> **Client's Commentary:**
> Added comment: https://github.com/1inch/sdks/pull/120

---

#### 22. Strategies silently drop `salt=0n`, enabling the cross-swap phishing scenario
##### Status
Fixed in https://github.com/1inch/sdks/commit/2e56b160dcfcfc0e7a3645e06d29bd160a7d4d8f

##### Description
Both Aqua strategies add the salt instruction only when `salt` is truthy, so `0n`/omitted skips it - and the easy path constructs a strategy whose hash is fully determined by program+traits. The on-chain audit's maker-security observation (cross-swap phishing via non-isolated token pairs + `ship()` accepting extra tokens for an existing strategyHash) concludes "salt should be made mandatory"; with the SDK defaulting to no salt, every strategy built the lazy way is a candidate for the documented "Strategy Hash Uniqueness and Token Safety" pitfalls. Exploitation still requires tricking the maker into a hostile `ship`, so likelihood stays low, but the SDK is the natural enforcement point the on-chain side lacks.

The issue is classified Low severity because exploitation requires tricking the maker into a hostile `ship` on top of the hash-deterministic strategy.
##### Recommendation
We recommend defaulting `salt` to a fresh random value (uint64 from a CSPRNG) in both strategies with an explicit opt-out, and documenting the cross-strategy token-isolation rationale next to the opt-out.

> **Client's Commentary:**
> **Client:** Fixed: https://github.com/1inch/sdks/pull/105
> 
> **MixBytes:** PR #105 fixes the silent handling of salt = 0n, adds withRandomSalt() using a cryptographically secure random uint64, and documents the strategy-hash isolation and cross-token risks associated with unsalted strategies. Random salt generation remains opt-in rather than the default, so identical unsalted constructions can still produce identical strategy hashes. We nevertheless accept this finding as Fixed: the SDK now provides an explicit secure mechanism, preserves deterministic builds for backward compatibility, and clearly assigns the choice of salt and strategy isolation to the integrator.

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