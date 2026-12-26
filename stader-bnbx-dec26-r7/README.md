# Stader Labs BNBx Liquid Staking V2 (`stader-labs/bnbX`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `stader-labs/bnbX`
- **Commit pinned:** `18442f84715411f2a9c6984e509263ef92181b50` (`Blockgroot/bnbx upgrade (#97)`)
- **Bug bounty program:** Immunefi `staderforeth` / Stader Labs (up to $1,000,000, no KYC)
- **Review method:** Complete line-by-line static read of `contracts/StakeManagerV2.sol` (642 lines), `contracts/OperatorRegistry.sol` (212 lines), and `contracts/BnbX.sol` (47 lines) + upstream BSC fork suite inspection + custom 7,680-call stateful invariant suite + 2,000-run snapshot-redemption fuzz + live BSC mainnet `BNBx` fork test.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry suite:** Compiles cleanly under Foundry 1.9.0 / Solc 0.8.25 once the optional npm-only campaign helper (`contracts/campaigns/KOLReferral.sol`) is excluded. The 5 upstream BSC fork suites fail in `StakeManagerV2Setup.setUp()` at live-head BSC block `141565503` with `NoWithdrawalRequests()` due to live-head state drift from the historical upgrade harness.
- **Custom stateful invariant suite (`R7BnbXInvariantTest`):** **256 runs / 7,680 calls / 0 reverts** exercising `redeemBnbxForBnb` across 3 actors after full operator undelegation and reward accrual.
  - Verified exact BNB and `BNBx` conservation (`address(mgr).balance + ghostRedeemedBnb == initialBnb`, `bnbx.totalSupply() + ghostBurnedBnbx == initialBnbx`) and solvency (`address(mgr).balance >= convertBnbXToBnb(bnbx.totalSupply())`).
- **Custom fuzz test (`testFuzz_redeemSnapshotRateRoundsDown`):** **2,000/2,000 runs passed**, confirming split redemptions under the snapshot exchange rate never exceed a single combined redemption.
- **Live BSC mainnet fork (`testFork_liveBscBnbXStateAndConversion`):** **Passed** against live BSC `BNBx` (`0x1bdd3Cf7F79cfB8EdbB955f20ad99211551BA275`) and `StakeManager` (`0x7276241a669489E4BBB76f63d2A43Bfe63080F2F`), verifying non-zero live supply and live exchange rate `>= 1 BNB`.
- **Static review notes:** `StakeManagerV2` uses `nonReentrant` across `delegate`, `requestWithdraw`, `claimWithdrawal`, `redeemBnbxForBnb`, `claimAllBnbFromAllOperators`, and `updateER`; `redeemBnbxForBnb` burns `BNBx` before sending BNB (CEI) and rounds payouts down against the `(totalBnbUndelegated, totalBnbxSupplyAtUndelegation)` snapshot; `delegate` and `requestWithdraw` are gated by `whenNotPaused` while `redeemBnbxForBnb` and `claimWithdrawal` remain callable when paused for clean sunset redemptions; `updateER` enforces `maxExchangeRateSlippageBps`.
