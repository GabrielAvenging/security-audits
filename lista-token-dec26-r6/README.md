# Lista DAO Token & OFT V2 (`lista-dao/lista-token`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `lista-dao/lista-token`
- **Commit pinned:** `df9068e81aa1a54fea7cea39446a13318fbcd605` (`Merge pull request #127 from lista-dao/codex/buyback-swap-validation`)
- **Bug bounty program:** Immunefi `listadao` (Lista DAO, up to $1,000,000, no KYC)
- **Review method:** Complete static read of `contracts/oft/v2/ListaOFTv2.sol` (202 lines), `contracts/oft/v2/ListaOFTAdapterV2.sol` (204 lines), and `contracts/oft/v2/TransferLimiterV2.sol` (189 lines) + full upstream Foundry & mainnet fork suite + 7,680-call custom stateful invariant suite + 2,000-run fuzz suite.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry & mainnet fork suite:** **309/309 passed** across all 30 test suites (0 failed, 0 skipped), including `ListaOFTV2ForkTest` (5/5 mainnet fork), `ListaOFTV2LocalTest` (11/11), `OFTTest` (8/8), `VeListaTest` (21/21), `BuybackPriceGuardTest` (23/23), `ListaAutoBuybackGuardTest` (16/16), and `PreIPODistributorTest` (64/64).
- **Custom fuzz & stateful invariant suite (`R6TransferLimiterV2InvariantTest`):** **2/2 passed**
  - `invariant_dailyGlobalAndPerUserCapsHold`: **256 runs / 7,680 calls / 0 reverts** across `attemptTransfer` and `warpTime`. Verified fixed UTC-day boundary resets, global daily cap, per-address daily amount cap, per-address attempt cap, and exact sum conservation.
  - `testFuzz_outOfBoundsAmountRevertsWithoutMutatingStorage`: **2,000 fuzz runs** verifying zero/sub-minimum/above-maximum amounts revert without mutating daily transfer counters.
- **Static review notes:** `ListaOFTv2` and `ListaOFTAdapterV2` disable implementation initializers, gate UUPS upgrades and `setPeer` to `DEFAULT_ADMIN_ROLE`, enforce `whenNotPaused` and `_checkAndUpdateTransferLimit` on post-dust-removal `amountReceivedLD` in `_debit`, and reserve a `uint256[44] __gap` in `TransferLimiterV2` for safe upgrades.
