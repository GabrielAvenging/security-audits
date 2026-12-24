# Threshold Network (`solidity-contracts`) — Deep Security Review

- **Date:** December 24, 2026
- **Repository:** `threshold-network/solidity-contracts`
- **Commit pinned:** `25e3b7538a39607dd8dd558ee2c016c31dbc4ac6`
- **Bug bounty program:** Immunefi `thresholdnetwork` (max payout **$100,000**, no KYC, no submission fee)
- **Review method:** Full local static audit of `T.sol`, `VendingMachine.sol`, `TokenStaking.sol`, and governance contracts + project's own full Hardhat test suite + custom Foundry fuzz (15,000 runs) + stateful handler-based invariant suite (256 runs x 30 depth = 7,680 calls).
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

---

## Scope & Contracts Audited

1. `contracts/vending/VendingMachine.sol`: fixed-ratio `wrap` / `unwrap` conversions (`conversionToT`, `conversionFromT`, `FLOATING_POINT_DIVISOR = 1e15`), `receiveApproval` callback auth.
2. `contracts/token/T.sol`: ERC-20 + ERC20Permit + ERC20Votes (`delegate`, checkpoints) + `approveAndCall` + owner-only `mint`, `recoverERC20`, and holder `burn`.
3. `contracts/staking/TokenStaking.sol` (896 lines): stake/topUp/unstake, application authorization & deauthorization delays, `slash` / `seize`, and staking checkpoints.
4. `contracts/governance/`: `TokenholderGovernor.sol`, `StakerGovernor.sol`, `GovernorParameters.sol`, `ProxyAdminWithDeputy.sol`.

---

## Test Suite, Fuzz & Stateful Invariant Verification

### 1. Project's Own Full Hardhat Test Suite
- Compiled 75 Solidity files cleanly with **Solc 0.8.9** (optimizer enabled, 200 runs).
- Executed all 9 test suites (`T.test.js`, `VendingMachine.test.js`, `TokenStaking.test.js`, `StakerGovernor.test.js`, `TokenholderGovernor.test.js`, `StakerGovernorVotes.test.js`, `TokenholderGovernorVotes.test.js`, `GovernorParameters.test.js`, `ProxyAdminWithDeputy.test.js`):
  - **380/380 passed (0 failed)** in ~1 minute.

### 2. Custom Foundry Fuzz Suite (15,000 Runs)
- `testFuzz_wrapUnwrap_exactRatioAndNoFreeT(uint88,uint88)` — **PASS (5,000 runs)**: multi-user KEEP->T wrap and T->KEEP unwrap round-trips confirm rounding never yields extra legacy tokens and total T conservation holds.
- `testFuzz_receiveApprovalAndRescue_auth(address,uint96)` — **PASS (5,000 runs)**: unauthorized `receiveApproval`, `T.recoverERC20`, and `T.mint` always revert.
- `testFuzz_tToken_delegationAndBurnConservation(uint88,uint88)` — **PASS (5,000 runs)**: ERC20Votes delegation and `burn` update voting checkpoints identically to token balances.

### 3. Custom Foundry Stateful Handler-Based Invariant Suite (256 Runs x 30 Depth = 7,680 Calls)
- Handler interleaved `wrap` and `unwrap` across 3 actors — **0 reverts**.
- `invariant_tSupplyConservation` — **PASS**: `tToken.balanceOf(vendingMachine) + sum(user T) == WRAPPED_ALLOC`.
- `invariant_legacyBackingExact` — **PASS**: `legacy.balanceOf(vendingMachine) == totalDeposited - totalWithdrawn` and always `>= conversionFromT(sum(user T))`.

---

## Security Conclusions

- `VendingMachine` rounding strictly favors the contract (dust stays inside `VendingMachine`, preventing round-trip arbitrage; zero-value conversions `< 1e15` revert cleanly).
- `receiveApproval` strictly enforces `msg.sender == address(token)` matching the token parameter.
- All temporary clones and test artifacts were deleted from `/tmp` after verification.