# Charm Finance Alpha Vaults v2 (`alpha-vaults-v2-contracts`) — Deep Security Review

- **Date:** December 24, 2026
- **Repository:** `charmfinance/alpha-vaults-v2-contracts`
- **Commit pinned:** `0174095f918b5a883c3726cbe4556aaa58f12c82`
- **Bug bounty program:** Immunefi `charm` (max payout **$6,000**, no KYC, no submission fee)
- **Review method:** Full local static audit of all 5 production contracts + project's own Hardhat mainnet-fork test suite (Ethereum block `17073835` via free public read-only RPC) + custom Foundry fuzz (15,000 runs) and stateful handler-based invariant suite (256 runs × 30 depth = 7,680 calls).
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

---

## Scope & Contracts Audited (All 5 Production Contracts)

1. `contracts/AlphaProVault.sol` (836 lines): `initialize`, `deposit`, `withdraw`, `_calcSharesAndAmounts`, `rebalance`, `_burnAndCollect`, `_poke`, `getTotalAmounts`, `uniswapV3MintCallback`, `uniswapV3SwapCallback`, `collectProtocol`, `collectManager`, `emergencyBurn`, and governance setters.
2. `contracts/AlphaProVaultFactory.sol` (88 lines): `createVault`, `protocolFee` cap (`<= 200000` / 20%), two-step governance transfer.
3. `contracts/AlphaProPeriphery.sol` (180 lines): read-only `getVaultPositions` and `getFees` fee-growth calculations.
4. `contracts/ManagerStore.sol` (93 lines): manager registration and owner-gated authorization reset semantics.
5. `contracts/CloneFactory.sol` (63 lines): EIP-1167 minimal proxy creation.

---

## Test Suite, Fuzz & Stateful Invariant Verification

### 1. Project's Own Full Hardhat Mainnet-Fork Test Suite
- Compiled 39 Solidity files cleanly with **Solc 0.7.6** (optimizer enabled, 200 runs).
- Executed all 7 test files (`deposit-withdraw.test.ts`, `factory.test.ts`, `governance-methods.test.ts`, `invariants.test.ts`, `manager-strore.test.ts`, `periphery.test.ts`, `rebalance.test.ts`) against Ethereum mainnet fork at block `17073835` via free public read-only RPC (`https://eth.drpc.org`):
  - **26/26 passed** (24/26 on cold-cache first pass + 2/2 passed in 799ms on warm-cache rerun after cold-RPC 40s timeout).

### 2. Custom Foundry Fuzz Suite (15,000 Runs)
- `testFuzz_multiUserDepositWithdraw_solvency(uint96,uint96,uint96,uint96,uint8)` — **PASS (5,000 runs)**: multi-user proportional share minting/burning, withdrawal bounds, and fee-solvency invariant.
- `testFuzz_callbacksAndAuth_reverts(address,uint256,uint256,uint24)` — **PASS (5,000 runs)**: unauthorized `uniswapV3MintCallback` / `uniswapV3SwapCallback` and `setManagerFee` (>20% cap or non-manager) all revert.
- `testFuzz_directDonationAndRebalance_feeAccounting(uint96,uint64,uint64)` — **PASS (5,000 runs)**: direct ERC-20 donations cannot break `getTotalAmounts()` or vault solvency.

### 3. Custom Foundry Stateful Handler-Based Invariant Suite (256 Runs × 30 Depth = 7,680 Calls)
- Handler randomly interleaved `deposit` (1,885 calls), `withdraw` (1,947 calls), `donate` (1,913 calls), and `setFee` (1,935 calls) across 3 actors — **0 reverts**.
- `invariant_totalSupplyConservation` — **PASS**: `vault.totalSupply() == sum(actor shares) + vault.balanceOf(factory)`.
- `invariant_feeSolvencyAndGetTotalAmounts` — **PASS**: vault balances always cover `accruedProtocolFees + accruedManagerFees` and `getTotalAmounts()` remains bounded by actual balances.

---

## Security Conclusions

- First-depositor share inflation is mitigated by permanently minting `MINIMUM_LIQUIDITY` (1,000 wei) to `address(factory)` on initial deposit.
- Uniswap V3 mint/swap callbacks strictly require `msg.sender == address(pool)`, preventing arbitrary token pulls.
- Protocol and manager performance fees are hard-capped at 20% (`200000 / 1e6`) and tracked cleanly across rebalances.
- All temporary clones and test artifacts were deleted from `/tmp` after verification.
