# Yearn yBOLD (`yearn/yBOLD`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `yearn/yBOLD`
- **Commit pinned:** `d622b07ff5dd2642b49e0b3ac21e2a929657a530` (`Supply-chain hardening sweep (#10)`)
- **Bug bounty program:** Immunefi `yearnfinance` (Yearn Finance, up to $200,000, no KYC)
- **Review method:** Complete line-by-line static read of core contracts — `src/Strategy.sol` (320 lines), `src/Staker.sol` (59 lines), and `src/periphery/OnLossDepositLimit.sol` (28 lines) — plus upstream Foundry mainnet-fork test suites, custom 7,680-call stateful invariant suite, 2,000-run fuzz suite, and live Ethereum mainnet `yBOLD` fork verification.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry mainnet-fork suites:** `SettersTest` **13/13 passed** and `ShutdownTest` **2/2 passed** on latest Ethereum mainnet fork (`https://ethereum-rpc.publicnode.com`). (`DepositLimitModuleTest`'s 4 tests target a strategy address rotated out since historical block 23,135,620; `OnLossDepositLimit` was verified directly against live mainnet `yBOLD` below.)
- **Custom stateful invariant suite (`R7B3YBoldAuditTest::invariant_estimatedAssetsAndBounds`):** **256 runs / 7,680 calls / 0 reverts** across `addGainsAndClaim`, `updateSettings`, and `flipOracle`.
  - Verified `estimatedTotalAssets() == bold.balanceOf(strategy) + SP.getCompoundedBoldDeposit(strategy)`, `minAuctionPriceBps < 10_000`, `bufferPercentage >= MIN_BUFFER_PERCENTAGE`, `dustThreshold >= MIN_DUST_THRESHOLD`, and `maxAuctionAmount > 0` across every transition.
- **Custom fuzz test (`testFuzz_sweepAndSetterGuards`):** **2,000/2,000 runs passed** across randomized parameter bounds and non-sweepability of `asset` (BOLD) and `COLL`.
- **Live Ethereum mainnet fork (`testFork_liveMainnetYBoldVaultAndDepositLimit`):** **Passed** against live mainnet `yBOLD` vault (`0x9F4330700a36B29952869fac9b33f45EEdd8A3d8`), verifying live `pricePerShare()` and `OnLossDepositLimit.available_deposit_limit`.
- **Static review notes:** `LiquityV2SPStrategy._tend` protects collateral auctions during oracle degradation by multiplying the starting-price buffer by `200x` whenever `_isOracleDown` or `priceSource() != primary` and enforcing `minAuctionPriceBps`. `sweep` strictly prohibits extracting `asset` or `COLL`, and `OnLossDepositLimit` halts deposits whenever `pricePerShare() < 1e18`.
