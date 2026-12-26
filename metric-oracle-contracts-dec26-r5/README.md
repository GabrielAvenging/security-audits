# Metric Oracle Contracts (`Metricxyz/oracle-contracts`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `Metricxyz/oracle-contracts`
- **Commit pinned:** `22df191801dd15d806abb54a856819601c590791` (`Merge pull request #6 from Metricxyz/docs/audit-nov-2026`)
- **Bug bounty program:** Immunefi `metric` (Metric, up to $500,000, no KYC)
- **Review method:** Static read of `PriceProvider.sol` (274 lines), `AnchoredPriceProvider.sol` (641 lines), `CompressedOracle.sol` (438 lines), and `LazerConsumer.sol` (360 lines) + full upstream Foundry suite + 4,000-run custom fuzz suite.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry suite:** **612/612 passed** across 27 test suites (0 failed, 0 skipped), covering `AnchoredPriceProvider`, `PriceProvider`, `ChainlinkOracle`, `PythCompressedOracle`, `CompressedOracle`, `MultiplierOracle`, `LazerConsumer`, and `PackedEvmLib`.
- **Custom fuzz suite (`R5MetricOracleAuditTest`):** **4,000 runs** (4 tests × 1,000 runs):
  - `testFuzz_bidLeRefLeAskAndBoundsHold`: verified `0 < bid <= referencePrice <= ask` across fuzzed prices, spreads, and ages.
  - `testFuzz_stallSentinelAlwaysReverts`: verified reserved `0xffff` stall sentinel always fails closed.
  - `testFuzz_excessiveSpreadAlwaysReverts`: verified spreads `> MAX_SPREAD_BPS` (5%) always fail closed.
  - `testFuzz_staleTimestampAlwaysReverts`: verified stale observations `> MAX_TIME_DELTA` always fail closed.
- **Static review notes:** Single 512-bit `Math.mulDiv` in `_shapedQuote` preserves sub-quantum confidence spreads with floor rounding on bid and ceil rounding on ask; future timestamps are treated as stale.
