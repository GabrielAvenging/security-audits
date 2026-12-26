# Metric OMM Periphery (`Metricxyz/periphery-contracts`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `Metricxyz/periphery-contracts`
- **Commit pinned:** `639357b0c882f29d3107e981df19abb559a4ce1a` (`Merge pull request #5 from Metricxyz/docs/audit-nov-2026`)
- **Bug bounty program:** Immunefi `metric` (Metric, up to $500,000, no KYC)
- **Review method:** Static read of `MetricOmmSimpleRouter.sol`, `ExternalSwap.sol`, `ExternalSwapExecutor.sol`, `Sequence.sol`, `PeripheryPayments.sol`, `TransientCallbackPool.sol`, `OracleValueStopLossExtension.sol`, and `PriceVelocityGuardExtension.sol` + full upstream Foundry suite + 4,000-run custom fuzz suite.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry suite (`solc 0.8.35`):** **262/262 passed** across 23 test suites (0 failed, 0 skipped).
- **Custom fuzz suite (`R5PeripheryAuditTest`):** **4,000 runs** (4 tests × 1,000 runs):
  - `testFuzz_routerExactInputZeroResidual`: exact input accounting and zero residual WETH/token1 in router.
  - `testFuzz_routerExactOutputZeroResidual`: exact output accounting and zero residual funds.
  - `testFuzz_multicallNativeEthNoDoubleSpend`: verified `PeripheryPayments.pay` wraps `address(this).balance` rather than `msg.value`, preventing `multicall` native ETH reuse.
  - `testFuzz_unauthorizedCallbackAlwaysReverts`: verified `TransientCallbackPool` rejects unauthenticated `metricOmmSwapCallback` calls.
- **Static review notes:** Stateless router holds no persistent user funds; `ExternalSwap` verifies pre/post recipient output and router refund balances; `OracleValueStopLossExtension` timelocks drawdown and decay parameter updates.
