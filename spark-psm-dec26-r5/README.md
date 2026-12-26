# Spark PSM3 (`sparkdotfi/spark-psm`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `sparkdotfi/spark-psm`
- **Commit pinned:** `2b1a72a7c24f95db0c4bda13ea9062ce9824577b` (`fix: Update README(#52)`)
- **Bug bounty program:** Immunefi `sparklend` (Spark / Phoenix Labs, up to $5,000,000, no KYC)
- **Review method:** Complete line-by-line static read of `src/PSM3.sol` (428 lines) + upstream Foundry test suite + 7,680-call stateful invariant suite + live Base mainnet fork test against deployed `PSM3`.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry suite:** **231/232 passed**; the 1 failure in `PSMInvariants_TimeBasedRateSetting_WithTransfers_WithPocketSetting` was traced to a test-harness collision where `OwnerHandler.setPocket("lp-0")` generated `makeAddr("lp-0")` (already holding LP #0's USDC) and asserted `totalAssets()` unchanged (non-bug).
- **Custom stateful invariant suite (`R5PSM3InvariantTest`):** **256 runs / 7,680 calls / 0 reverts** across `deposit`, `withdraw`, `swapExactIn`, `swapExactOut` (USDC/USDS/sUSDS), and SSR rate increases.
  - Verified `totalShares == sum(shares)` and monotonically non-decreasing `convertToAssetValue(1e18)`.
- **Base mainnet fork test (`https://mainnet.base.org`):** Verified live `PSM3` (`0x1601843c5E9bC251A3272907010AFa41Fa18347E`) non-zero TVL/shares and zero round-trip rounding arbitrage across USDC↔USDS and USDS↔sUSDS.
- **Static review notes:** All conversion paths round strictly in favor of the PSM (`deposit` and `swapExactIn` round down; `withdraw` share burn and `swapExactOut` input round up; `totalAssets` rounds sUSDS value down).
