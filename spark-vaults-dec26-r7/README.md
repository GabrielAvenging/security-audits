# Spark USDC Vaults V1 (`sparkdotfi/spark-vaults`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `sparkdotfi/spark-vaults`
- **Commit pinned:** `78d37c8919f0d8c9943db02b9bca7077b6c38c10` (`feat: Add deploy script for USDCVaultL2`)
- **Bug bounty program:** Immunefi `sparklend` (Spark, up to $5,000,000, no KYC)
- **Review method:** Complete line-by-line static read of both core contracts — `src/UsdcVault.sol` (573 lines) and `src/UsdcVaultL2.sol` (475 lines) — plus upstream Ethereum mainnet and Base mainnet fork integration suites, custom 7,680-call stateful invariant suite, and 2,000-run fee-rounding fuzz test.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry fork suites (after normalizing duplicate `forge-std` remapping):** **72/72 integration fork tests passed** (0 failed, 0 skipped):
  - `test/UsdcVault-integration.t.sol` (`ETH_RPC_URL=https://ethereum-rpc.publicnode.com`): **37/37 passed** (live Ethereum mainnet fork covering ERC-4626, PSM fee regimes, low pocket balance, permit, UUPS upgrade, and `exit`)
  - `test/UsdcVaultL2-integration.t.sol` (`BASE_RPC_URL=https://base-rpc.publicnode.com`): **35/35 passed** (live Base mainnet fork covering PSM3 swaps, zero-amount edge cases, permit, UUPS upgrade, and `exit`)
- **Custom stateful invariant suite (`R7UsdcVaultInvariantTest`):** **256 runs / 7,680 calls / 0 reverts** across `deposit`, `mint`, `redeem`, `exitShares`, and `accrue`.
  - Verified `totalSupply == sum(balances)`, strict 1:1 `sUSDS` backing (`susds.balanceOf(vault) == vault.totalSupply()`), and zero trapped USDC in the vault.
- **Custom fuzz test (`testFuzz_depositWithdrawRoundTripNoProfit`):** **2,000/2,000 runs passed** across 0–500 bps `tin`/`tout` fee regimes, proving round-trip deposit/redeem never extracts value from the vault.
- **Static review notes:** Both L1 (`UsdcVault`) and L2 (`UsdcVaultL2`) maintain exact 1:1 share parity with `sUSDS`, disable implementation initializers, gate UUPS upgrades with `auth`, conservatively round PSM fee conversions against the caller, and expose a permissionless `exit()` escape hatch returning raw `sUSDS` even if PSM swaps are halted or pocket liquidity is depleted.
