# Metric OMM Pool Core (`Metricxyz/pool-contracts`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `Metricxyz/pool-contracts`
- **Commit pinned:** `ddf8ae0cdb2ad0041c3ff3aebc200cf488d5b0d3` (`Merge pull request #1 from Metricxyz/docs/audited-code`)
- **Bug bounty program:** Immunefi `metric` (Metric, up to $500,000, no KYC)
- **Review method:** Full static read of `MetricOmmPool.sol` (1,074 lines), `SwapMath.sol` (821 lines), `LiquidityLib.sol` (323 lines), `FeeMath.sol` (85 lines), `MetricReentrancyGuardTransient.sol` (53 lines), and `ExtensionCalling.sol` (227 lines) + full upstream Foundry suite + custom 8,000-op stateful accounting/solvency fuzz test.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry suite (`solc 0.8.35`, `via_ir = true`):** **333/333 passed** across 35 test suites (0 failed, 0 skipped), including upstream 1,000-run accounting/rounding fuzz suites.
- **Custom stateful fuzz suite (`R5MetricPoolInvariantTest`):** **500 runs × 16 steps = 8,000 stateful operations** across exact-in/exact-out swaps in both directions, multi-bin liquidity adds, oracle bid/ask price shifts, and `collectFees`.
  - Verified exact `binTotals.scaledToken0/1 == sum(binState[i].token0/1BalanceScaled)`, strict pool token solvency (`balance >= binTotals`), and zero free-output swaps.
- **Static review notes:** Transient EIP-1153 reentrancy guard (`MetricReentrancyGuardTransient`) blocks cross-action reentrancy; callback deltas are verified against pre/post token balances; `FeeMath` splits platform/notional/spread fees cleanly with checked underflow guards in `_calculateUpdatedPendingFees`.
