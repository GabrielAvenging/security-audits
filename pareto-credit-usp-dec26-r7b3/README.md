# Pareto Credit USP (`pareto-credit/USP`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `pareto-credit/USP`
- **Commit pinned:** `2cb0a098c7ccb9813497ef3982d78c44a596c87b` (`FIX: add an additional test for the credit pending`)
- **Bug bounty program:** Immunefi `pareto` (Pareto Credit, up to $50,000, no KYC)
- **Review method:** Complete line-by-line static read of `src/ParetoDollar.sol` (276 lines) and `src/ParetoDollarStaking.sol` (250 lines), plus custom 7,680-call stateful invariant suite, 2,000-run fuzz suite, and live Ethereum mainnet fork verification.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Build & upstream suite note:** Compiled cleanly with Solc `0.8.29` after `bun install`; the 4 upstream test suites target Alchemy archive blocks (`API_KEY_ALCHEMY`), so full stateful, fuzz, and live latest-block mainnet fork verification were executed directly below.
- **Custom stateful invariant suite (`R7B3ParetoUSPAuditTest::invariant_stakingSolvencyAndVesting`):** **256 runs / 7,680 calls / 0 reverts** across `stake`, `unstake`, `addRewards`, and `warpTime`.
  - Verified `staking.totalAssets() <= usp.balanceOf(staking)` and `convertToAssets(totalSupply) <= totalAssets()` across randomized reward streams, partial vesting windows, and multi-actor deposits/redemptions.
- **Custom fuzz test (`testFuzz_mintOracleAndScaling`):** **2,000/2,000 runs passed** across randomized collateral amounts, oracle prices, and staleness ages, verifying `InvalidOraclePrice`, `CollateralPriceBelowThreshold` (`MIN_PRICE = 0.995e18`), and exact 6-to-18 decimal scaling.
- **Live Ethereum mainnet fork (`testFork_liveMainnetParetoUSPAndSUSP`):** **Passed** against live mainnet `USP` (`0x97cCC1C046d067ab945d3CF3CC6920D3b1E54c88`) and `sUSP` (`0x271C616157e69A43B4977412A64183Cf110Edf16`), confirming live asset wiring, active collateral list, and `totalAssets() <= USP.balanceOf(sUSP)` solvency.
- **Static review notes:** `ParetoDollar` and `ParetoDollarStaking` disable implementation initializers in constructors and protect entry points with `ReentrancyGuardUpgradeable` and pause/collateralization checks. `updateRewardsVesting` prevents re-vesting already released rewards. (Informational admin-only note: `addCollateral` checks `collateralInfo[token].allowed` to detect overwrites, so re-adding a previously `removeCollateral`-disabled token would append a duplicate entry in `collaterals[]`; requires trusted owner action and is non-payable.)
