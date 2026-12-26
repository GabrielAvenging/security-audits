# Beets FT Lend Vault (`beethovenxfi/ft-vault`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `beethovenxfi/ft-vault`
- **Commit pinned:** `1c0d21fd3370574eb0bddb29c7bb5dc1f1c7bc00` (`add hop for harvest`)
- **Bug bounty program:** Immunefi `beets` (Beets / Beethoven X, up to $200,000, no KYC)
- **Review method:** Complete line-by-line static read of `src/FtLendVault.sol` (183 lines) and `src/interfaces/IFtLend.sol` (105 lines) + full upstream Sonic mainnet fork & Balancer v3 ERC-4626 compatibility suite + 7,680-call custom stateful invariant suite + 2,000-run fuzz suite.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Sonic mainnet fork suite (`SONIC_RPC_URL=https://sonic-rpc.publicnode.com`):** **42/42 passed** across all 3 suites (0 failed, 0 skipped):
  - `FtLendVaultForkTest`: **21/21 passed**
  - `FtLendVaultUsdcBalancerCompatTest`: **17/17 passed** (including 11 × 256-run Balancer v3 ERC-4626 buffer fork-fuzz tests)
  - `ZzCbBypassPoC`: **4/4 passed** (circuit-breaker recipient whitelist verification)
- **Custom fuzz & stateful invariant suite (`R6FtLendVaultInvariantTest`):** **2/2 passed**
  - `invariant_solvencySupplyAndHarvestIsolation`: **256 runs / 7,680 calls / 0 reverts** across `deposit`, `redeem`, and `harvest`. Verified `totalSupply == sum(balances)`, zero idle asset/FT balances retained on the vault, exact harvested FT routing to `rewardRecipient`, exact `PositionsManager` principal backing, and vault-favoring rounding.
  - `testFuzz_onlyOwnerSetRewardRecipient`: **2,000 fuzz runs** verifying `onlyOwner` and `ZeroAddress` guards on `setRewardRecipient`.
- **Static review notes:** Constructor rejects `asset == FT` (`AssetIsFT`) so `harvest()` cannot touch principal; `_withdraw` and `harvest` route through `address(this)` before forwarding via `safeTransfer` so FT Lend's recipient-based circuit breaker whitelist applies cleanly; `maxDeposit`/`maxMint`/`maxWithdraw`/`maxRedeem` conservatively round down and reflect pause flags, supply caps, PM cash, and `ftYieldWrapper.maxAbleToWithdraw`.
