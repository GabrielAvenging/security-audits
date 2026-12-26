# Spark User Actions (`sparkdotfi/spark-user-actions`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `sparkdotfi/spark-user-actions`
- **Commit pinned:** `d9371fee30807d849a5e27c2f3cdd85334ad11b2` (`fix: Update README (#16)`)
- **Bug bounty program:** Immunefi `sparklend` (Spark, up to $5,000,000, no KYC)
- **Review method:** Complete line-by-line static read of all core contracts — `src/MigrationActions.sol` (143 lines) and `src/PSMVariant1Actions.sol` (124 lines) — plus full upstream Foundry unit suite, custom 7,680-call stateful invariant suite, 2,000-run fuzz suite, and live Ethereum mainnet fork verification.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry unit suite:** **83/83 passed** across all `MigrationActions`, `PSMVariant1Actions`, and `PSMVariant2Actions` unit test suites.
- **Custom stateful invariant suite (`R7B3SparkUserActionsAuditTest::invariant_routerHoldsNoSignificantFunds`):** **256 runs / 7,680 calls / 0 reverts** across `swapAndDeposit`, `withdrawAndSwap`, `redeemAndSwap`, and dynamic `tin`/`tout` fee mutations.
  - Verified zero USDC or sDAI shares ever remain trapped in `PSMVariant1Actions`, and any residual DAI from `redeemAndSwap` integer rounding stays strictly bounded to sub-1-USDC dust per redemption.
- **Custom fuzz test (`testFuzz_slippageAndFeeProtection`):** **2,000/2,000 runs passed** across randomized USDC amounts and `tin`/`tout` fee rates, confirming exact `minAmountOut` slippage enforcement.
- **Live Ethereum mainnet fork (`testFork_liveMainnetMigrationActions`):** **Passed** against live Sky `Chainlog` (`0xdA0Ab1e0017DEbCd72Be8599041a2aa3bA7e740F`), `MCD_JOIN_DAI`, `USDS_JOIN`, `sDAI`, and `sUSDS`, atomically migrating 1,000 DAI to `sUSDS` with zero residual DAI left in the contract.
- **Static review notes:** Both router contracts are completely stateless with immutable token/join/vault bindings set in their constructors. `PSMVariant1Actions` uses balance-delta checks around `psm.sellGem`/`psm.buyGem` so pre-existing dust cannot distort `amountOut`/`amountIn` accounting or bypass slippage checks. `MigrationActions` routes all user-supplied funds directly to `receiver` via `daiJoin`/`usdsJoin` and `susds.deposit`.
