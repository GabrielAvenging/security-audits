# Lista DAO New Contracts — Surfin Credit Fund, RWA & InterestDistributor (`lista-dao/lista-new-contracts`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `lista-dao/lista-new-contracts`
- **Commit pinned:** `9e89ecf4e7ba1fa634908c9f54c096c9e172a2bf` (`Merge pull request #105 from lista-dao/feat/distributor-stack-impl-deploy-bsc`)
- **Bug bounty program:** Immunefi `listadao` (Lista DAO, up to $1,000,000, no KYC)
- **Review method:** Complete line-by-line static read of `src/surfin/InterestDistributor.sol` (287 lines), `src/surfin/CreditFundBase.sol` (438 lines), and `src/surfin/SurfinAdapter.sol` (482 lines) + upstream Foundry unit/invariant suites across `surfin`, `rwa`, `safe`, `token`, and `emergencySwitchHub` + custom 7,680-call stateful invariant suite + 2,000-run timelock fuzz + live BSC mainnet USDT fork test.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry suite:** **333/333 passed** (0 failed, 0 skipped):
  - `test/surfin/*`: **253/253 passed** across 16 suites (including `SurfinInvariant` with 128,000 stateful calls across `FlexInvariantHandler`, `BpnEarnPoolInvariant`, `InterestDistributorTest`, `LockedEarnPoolTest`, `RenaissNavPoolTest`, and `SurfinAdapter*`)
  - `test/rwa/*`, `test/safe/*`, `test/token/*`, `test/emergencySwitchHub/*`: **80/80 passed** (65 RWA, 8 NonTransferableLpERC20, 6 EmergencySwitchHub, 1 SafeGuard fuzz)
- **Custom stateful invariant suite (`R7InterestDistributorTest`):** **256 runs / 7,680 calls / 0 reverts** across `fundAndStage`, `acceptOrNoop`, `claimAlice`, and `claimBob`.
  - Verified `totalClaimed == sum(claimed)` and strict token conservation (`token.balanceOf(dist) + totalClaimed == ghostFunded`).
- **Custom fuzz test (`testFuzz_timelockFrozenAcrossWaitingPeriodChange`):** **2,000/2,000 runs passed**, confirming `pendingActivationTime` is frozen at staging and cannot be shortened mid-flight by `changeWaitingPeriod`.
- **Live BSC mainnet fork (`testFork_liveBscUsdtDistributeAndClaim`):** **Passed** against live BSC USDT (`0x55d398326f99059fF775485246999027B3197955`), verifying reward funding, timelocked root activation, and Merkle claim payout.
- **Static review notes:** `InterestDistributor` binds Merkle leaves to `(block.chainid, address(this), this.claim.selector, account, totalAmount)`, enforces CEI before `safeTransfer`, freezes `pendingActivationTime` on root staging, and skips only exact-equality already-claimed entries in `batchClaim`. `CreditFundBase` protects `claimWithdraw` against third-party swap-and-pop front-running by restricting calls to `user` or `BOT` and verifying `expectedAmount`.
