# Hydration Money Market (`galacticcouncil/money-market`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `galacticcouncil/money-market`
- **Commit pinned:** `75313ceacbd07659b072cbe9ecae92b237e32ef5` (`Merge pull request #110 from galacticcouncil/feat/stables-rate-strategy`)
- **Bug bounty program:** Immunefi `hydration` (Hydration, up to $222,222, no KYC)
- **Review method:** Static read of custom Hydration contracts (`LockableAToken.sol`, `BILDepositZap.sol`, `CheckedOracle.sol`, `DiscountedCheckedOracle.sol`, `HybridOracleAggregator.sol`, `OraclesAggregator.sol`, `PotRewardsTransferStrategy.sol`) + full upstream Foundry suite (including fork test) + 4,000-run custom fuzz suite.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified (1 informational code-quality note).

## Verification Summary
- **Upstream Foundry suite:** **95/95 passed** across 4 suites (`CheckedOracleTest`: 56, `DiscountedCheckedOracleTest`: 32, `UiGhoDataProviderCompatTest`: 6, `UiGhoDataProviderCompatForkTest`: 1), including upstream band/access-control fuzz tests.
- **Custom fuzz suite (`R5HydrationAuditTest`):** **4,000 runs** (2 tests × 2,000 runs):
  - `testFuzz_zapAtomicZeroHollarResidual`: verified `BILDepositZap.depositAndSupply` leaves 0 HOLLAR residual and credits exact minted BIL shares to caller.
  - `testFuzz_hybridOracleProductAndNegativeReverts`: verified `HybridOracleAggregator` 8-decimal product precision and Solidity 0.8 overflow revert on negative oracle inputs.
- **Informational observations (non-payable):**
  - `HybridOracleAggregator.sol:22` has a local variable typo (`rountId` instead of `roundId`), so `latestRoundData()` always returns `roundId = 0` (benign for Aave v3 `AaveOracle`, which reads `latestAnswer()`).
  - `LockableAToken._transfer` enforces `amount <= getFreeBalance(from)` on all transfers including liquidations; safety relies on Hydration's Substrate `LOCK_MANAGER` precompile (`0x...0806`) not permitting arbitrary user locks on active collateral.
