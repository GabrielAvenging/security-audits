# Sky stUSDS (`sky-ecosystem/stusds`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `sky-ecosystem/stusds`
- **Commit pinned:** `486bfe342c01afab7387a920dfcd7eeaaf91f4b7` (`Merge pull request #8 from sky-ecosystem/feat/add-audits-drip`)
- **Bug bounty program:** Immunefi `sky` (Sky / MakerDAO, up to $10,000,000, no KYC)
- **Review method:** Complete line-by-line static read of `src/StUsds.sol` (592 lines), `src/StUsdsMom.sol` (114 lines), and `src/StUsdsRateSetter.sol` (213 lines) + full upstream Foundry & mainnet fork suite + 7,680-call custom stateful invariant suite.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry & mainnet fork suite (`ETH_RPC_URL=https://ethereum-rpc.publicnode.com`):** **112/112 passed** across all 5 suites (0 failed, 0 skipped):
  - `StUsdsERC4626Test`: 26/26 passed (256-run ERC-4626 property fuzz tests)
  - `StUsdsIntegrationTest`: 39/39 passed (mainnet fork + UUPS upgrade + fuzz)
  - `StUsdsMomIntegrationTest`: 5/5 passed
  - `StUsdsMomTest`: 15/15 passed
  - `StUsdsRateSetterTest`: 27/27 passed
- **Custom stateful invariant suite (`R6StUsdsInvariantTest`):** **256 runs / 7,680 calls / 0 reverts** across `deposit`, `mint`, `withdraw`, `redeem`, and `warpAndDrip`.
  - Verified `totalSupply == sum(balances)`, vault USDS solvency `usds.balanceOf(vault) >= totalAssets()`, and ERC-4626 rounding favoring the vault (`convertToAssets(convertToShares(x)) <= x`).
- **Static review notes:** `_burn` enforces `Art * rate + clip.Due() + assets * RAY <= totalSupply * chi` so withdrawals cannot breach active borrower debt or liquidation auctions; `cut()` safely scales down `chi` and handles `chi == 0` in `maxDeposit`/`maxMint`; `file("str", ...)` requires `rho == block.timestamp` so rate changes cannot retroactively re-rate un-dripped intervals.
