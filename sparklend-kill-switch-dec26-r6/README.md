# SparkLend Kill Switch (`sparkdotfi/sparklend-kill-switch`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `sparkdotfi/sparklend-kill-switch`
- **Commit pinned:** `12cf956146bfb16498db961a8399d9c5fdf34e20` (`fix: Update README (#7)`)
- **Bug bounty program:** Immunefi `sparklend` (Spark / Phoenix Labs, up to $5,000,000, no KYC)
- **Review method:** Complete line-by-line static read of `src/KillSwitchOracle.sol` (130 lines) and `src/interfaces/IKillSwitchOracle.sol` (143 lines) + full upstream Foundry unit suite + 7,680-call custom stateful invariant suite + 2,000-run fuzz suite + live Ethereum mainnet SparkLend/Chainlink fork check.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry suite:** **19/19 unit tests passed** across 5 suites (`KillSwitchOracleConfigureOracleTests` 9/9, `KillSwitchOracleConstructorTests` 1/1, `KillSwitchOracleOwnerTests` 2/2, `KillSwitchOracleResetTests` 3/3, `KillSwitchOracleTriggerTests` 4/4). Upstream `KillSwitchOracleIntegrationTest` hardcodes `mainnet.infura.io` (402 without Infura key) and was verified instead via live public-RPC mainnet fork below.
- **Custom fuzz & stateful invariant suite (`R6KillSwitchInvariantTest`):** **3/3 passed**
  - `invariant_triggeredMatchesAndOraclesConsistent`: **256 runs / 7,680 calls / 0 reverts** across `setPriceAndTrigger` and `resetSwitch`. Verified `triggered` state parity, `numOracles()` consistency, and that borrowing is disabled on all active reserves whenever triggered.
  - `testFuzz_triggerPriceAndThreshold`: **2,000 fuzz runs** across negative, zero, below-threshold, and above-threshold oracle prices.
- **Ethereum mainnet fork test (`https://ethereum-rpc.publicnode.com`):** Verified `KillSwitchOracle` wired to live SparkLend `PoolAddressesProvider` (`0x02C3eA4e34C0cBd694D2adFa2c690EECbC1793eE`) and live Chainlink USDC/USD feed (`0x8fFfFfd4AfB6115b954Bd326cbe7B4BA576818f6`) properly rejects premature trigger above the `$0.90` threshold.
- **Static review notes:** `trigger()` validates `threshold != 0`, `price > 0`, and `uint256(price) <= threshold`, sets `triggered = true` before iterating reserves (CEI), and skips inactive, frozen, or paused reserves so it cannot revert on unconfigurable reserves.
