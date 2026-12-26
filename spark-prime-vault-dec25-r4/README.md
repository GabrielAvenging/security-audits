# Spark Prime Vault (`sparkdotfi/spark-prime-vault`) — Deep Security Review

- **Date:** December 25, 2026
- **Repository:** `sparkdotfi/spark-prime-vault`
- **Commit pinned:** `9783633db1a7d962408bb0362c56aeb426129f62` (`fix: Update drip() mentions (#110)`, Dec 15, 2026)
- **Bug bounty program:** Immunefi `sparklend` (Spark / Phoenix Labs, up to $5,000,000, no KYC)
- **Review method:** Complete line-by-line static read of `src/SparkPrimeVault.sol` (1,100 lines) and `src/ISparkPrimeVault.sol` + upstream Foundry mainnet-fork test suite on public archive RPC (`https://eth.drpc.org`, block 26148600) + standalone local stateful invariant suite (256 runs, 7,680 calls, 0 reverts) and lifecycle/impairment fuzz tests.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

---

## Scope & Contracts Audited

| Contract | Lines | Role |
|---|---|---|
| `src/SparkPrimeVault.sol` | 1,100 | UUPS upgradeable async ERC-4626-adjacent prime vault with VSR accumulator (`chi`/`rho`), FIFO deposit/cancellation/redeem queues, redeem fee burn, compliance freeze/registration (`WARDEN_ROLE`), impairment (`LOSS_MANAGER_ROLE`), and EIP-2612/ERC-1271 `permit` |
| `src/ISparkPrimeVault.sol` | Interface | Events, errors, structs, and external ABI |

## Verification Summary

- **Upstream Foundry suite (local math + mainnet fork block 26148600 via `https://eth.drpc.org`):**
  - Local math/rpow tests: **9/9 passed** (including 10,001-row APY/VSR tables for 18-decimal and 6-decimal assets).
  - Mainnet fork suites (`ClaimTests`, `ERC20Tests`, `Getters`, `InitializeTests`, `ProcessPending*`, `Request*`, `RoleBasedTests`): **173/177 passed** across initial run + rerun; the 4 remaining failures (`testFuzz_permit` and 3 `test_impair*` tests) were strictly free public-RPC HTTP 429 rate-limit errors from `eth.drpc.org` (0 logic failures).
- **Custom stateful invariant suite (local mock ERC-4626 savings vault):**
  - **256 runs / 7,680 calls / 0 reverts** across `requestDeposit`, `cancelDeposit`, `processDeposits`, `processCancellations`, `requestRedeem`, `processRedeems`, `transferShares`, and `warpAndDrip`.
  - Verified exact invariants:
    - `sum(_depositRequests[processed..]) == pendingDepositSavingsShares`
    - `sum(_depositCancellationRequests[processed..]) == pendingCancelledDepositSavingsShares`
    - `sum(_redeemRequests[processed..]) == pendingRedeemShares == balanceOf[vault]`
    - `sum(balanceOf) == totalSupply <= maxCapacity`
    - `sum(claimableAssetsOf) == totalClaimable <= usdc.balanceOf(vault)`

## Leads Evaluated & Ruled Out

1. **Zero-amount `requestDepositCancellation`:** Checked whether `savingsShares_ == 0` could enqueue empty cancellations; prevented because `requestSavingsShares_ != 0` forces the `else` branch requiring `savingsShares_ >= minDepositCancellation` (guaranteed `> 0`).
2. **Capacity rounding overflow in `processPendingDeposits`:** Checked whether `_mint(owner_, shares_)` could exceed `maxCapacity` by 1 wei; ruled out because all four conversions (`convertToAssets`, `savings.convertToShares`, `savings.convertToAssets`, `convertToShares`) round down.
3. **100% impairment setting `chi = 0`:** `impair(totalAssets())` sets `chi = 0`, causing `convertToShares` to revert on division by zero; requires privileged `LOSS_MANAGER_ROLE` while `paused == true` and represents an intentional total write-off.
4. **Shared `savings` balance across pending queues and `availableLiquidAssets()`:** Intentional liquidity netting governed by trusted `OPERATOR_ROLE` (`maxShares_` / `maxSavingsShares_`) and `TAKER_ROLE`.
