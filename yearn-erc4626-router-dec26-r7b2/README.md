# Yearn ERC-4626 Router (`yearn/yearn-erc4626-router`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `yearn/yearn-erc4626-router`
- **Commit pinned:** `fc96fe36be61459fdd6102914d3ddc7a11396cc1` (`chore: bump Node.js to November 2026 security releases (#18)`)
- **Bug bounty program:** Immunefi `yearnfinance` (Yearn Finance, up to $200,000, no KYC)
- **Review method:** Complete line-by-line static read of all 5 core contracts — `src/Yearn4626Router.sol` (261 lines), `src/Yearn4626RouterBase.sol` (78 lines), `src/external/Multicall.sol` (31 lines), `src/external/PeripheryPayments.sol` (84 lines), and `src/external/SelfPermit.sol` (68 lines) — plus full upstream Foundry fuzz & stateful invariant suite, 2,000-run extended fuzz verification, and live Ethereum mainnet `sDAI` fork test.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry suite:** **40/40 passed** (0 failed, 0 skipped):
  - `ERC4626Test`: **39/39 fuzz tests passed** (256 runs each across deposit, mint, redeem, withdraw, ETH/WETH wrapping, EIP-2612 permit + multicall, V3-to-V3 migration, and V2-to-V3 migration)
  - `ERC4626RouterInvariantTest`: **256 runs / 7,680 calls / 0 reverts** verifying `invariant_zeroBalance()` across `deposit`, `depositToVault`, `mint`, `redeem`, and `withdraw`.
- **Extended 2,000-run fuzz verification:** All 14 matched `testDeposit*`, `testRedeemDefault*`, and `testMigrateTo*` tests passed at **2,000 runs each** (0 failures).
- **Live Ethereum mainnet fork (`testFork_liveMainnetMulticallDepositAndRedeemSDAI`):** **Passed** against live mainnet `WETH`, `DAI`, and `sDAI` (`0x83F20F44975D03b1b09e64809B757c47f942BEeA`), verifying atomic `multicall` (`approve` + `depositToVault`) and `redeemDefault` round-trip with exact zero residual router balances.
- **Static review notes:** `wrapWETH9()` wraps `address(this).balance` rather than `msg.value`, eliminating the classic `payable` + `multicall` `msg.value` double-counting bug. All pull/withdraw/redeem paths bind to `msg.sender`, preventing unauthorized cross-user share or allowance consumption. The router is intentionally stateless and documents that funds must not be left idle inside it.
