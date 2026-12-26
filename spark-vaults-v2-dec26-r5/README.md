# Spark Vaults V2 (`sparkdotfi/spark-vaults-v2`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `sparkdotfi/spark-vaults-v2`
- **Commit pinned:** `51c6d7a1da85944804ba87234f2eac13dba8330e` (`fix: Update fuzzing and invariants (#48)`)
- **Bug bounty program:** Immunefi `sparklend` (Spark / Phoenix Labs, up to $5,000,000, no KYC)
- **Review method:** Complete line-by-line static read of `src/SparkVault.sol` (561 lines) + full upstream Foundry suite (with unified `forge-std` remapping) + 7,680-call stateful invariant suite + Ethereum mainnet USDC fork test.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry suite:** **100/100 passed** across 33 test suites (0 failed, 0 skipped), including ERC-20 fuzz checks, ERC-4626 standard conformance, `rpow`/`divup` math, UUPS upgrade tests, value accrual E2E, and upstream invariants.
- **Custom stateful invariant suite (`R5SparkVaultInvariantTest`):** **256 runs / 7,680 calls / 0 reverts** across `deposit`, `mint`, `withdraw`, `redeem`, and `warpAndDrip`.
  - Verified `totalSupply == sum(balances)`, monotonically non-decreasing `nowChi()`, `totalAssets() == convertToAssets(totalSupply())`, and `convertToAssets(convertToShares(x)) <= x`.
- **Ethereum mainnet fork test (`https://eth.drpc.org`):** Verified `SparkVault` UUPS proxy integration with live Mainnet USDC (`0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48`) across deposit, 30-day VSR accrual, and redemption.
- **Static review notes:** `setVsr` is bounded by admin-configured `[minVsr, maxVsr]` capped at `MAX_VSR` (100% APY) and calls `drip()` before mutating `vsr`; `maxRedeem` and `maxDeposit` conservatively round down.
