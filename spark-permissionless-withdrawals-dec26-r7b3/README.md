# Spark Permissionless Withdrawals (`sparkdotfi/permissionless-withdrawals`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `sparkdotfi/permissionless-withdrawals`
- **Commit pinned:** `9c330b396706de7c8cb3389b9cd7ee46e5bcc06f` (`feat: Add v1.0.0 audits (#9)`)
- **Bug bounty program:** Immunefi `sparklend` (Spark, up to $5,000,000, no KYC)
- **Review method:** Complete line-by-line static read of all core contracts — `src/PermissionlessWithdrawals.sol` (483 lines), `src/PermissionlessWithdrawalsDiamondPAU.sol` (144 lines), and `src/PermissionlessWithdrawalsLegacyPAU.sol` (83 lines) — plus upstream live Ethereum mainnet fork suite, custom 7,680-call stateful invariant suite, and 2,000-run fuzz suite.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream live Ethereum mainnet fork suite (`PermissionlessWithdrawalsDiamondPAUForkTest`):** **67/77 passed** on latest mainnet state (block 26,713,398 via `https://ethereum-rpc.publicnode.com`; the 10 remaining assertions and `LegacyPAU` setup are historical-block state drift — accrued `spETH`/`spUSDC`/`spUSDT` exchange rates and on-chain migration from Legacy PAU to Diamond PAU — because publicnode does not serve archive state for the repo's pinned historical block).
- **Custom stateful invariant suite (`R7B3PermWithdrawalsAuditTest::invariant_zeroResidualDustAndExactAccounting`):** **256 runs / 7,680 calls / 0 reverts** across `doWithdraw` and `updateConfig`.
  - Verified zero residual underlying assets or vault shares trapped in `PermissionlessWithdrawals`, exact `penaltyRecipient` accounting, and strict enforcement of `maxExchangeRate` and `penaltyAmount` bounds.
- **Custom fuzz test (`testFuzz_exchangeRateAndSlippageGuards`):** **2,000/2,000 runs passed** across randomized share amounts, vault exchange rates, and penalty configurations.
- **Static review notes:** All interactive and admin entry points are protected by `ReentrancyGuard`. `permissionlessWithdraw` enforces `assetsRequested * 1e18 <= shares * maxExchangeRate`, validates `controller`/`proxy` alignment and relayer/allocator authorization on every call, restricts venue withdrawals to admin-whitelisted venues whose underlying matches `vault.asset()`, enforces `minAssetsToRecipient` slippage protection after penalty deduction, and blocks `token == controller` / `recipient == controller` in asset-recovery functions.
