# Lista DAO slisBNB Liquid Staking (`lista-dao/synclub-contracts`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `lista-dao/synclub-contracts`
- **Commit pinned:** `a8b7ca7c511666ef07d654b686790b378d645da2` (`Merge pull request #64 from lista-dao/feat/claim-by-uuid`)
- **Bug bounty program:** Immunefi `listadao` (Lista DAO, up to $1,000,000, no KYC)
- **Review method:** Complete line-by-line static read of `contracts/ListaStakeManager.sol` (1,110 lines), `contracts/SubStaker.sol` (183 lines), and `contracts/AutoRefunder.sol` (147 lines) + upstream Foundry unit suite + custom 7,680-call stateful invariant suite + 2,000-run instant-withdraw fee fuzz + live BSC mainnet `slisBNB` fork test.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry suite:** **41/41 local unit tests passed** across `ListaStakeManagerTest` (34/34), `AutoRefunderTest` (4/4), and `SLisLibraryTest` (3/3). `ListaStakeManagerMainnet` (1 suite) pins a historical BSC archive block and fails on public RPC without an archive key.
- **Custom stateful invariant suite (`R7SynclubInvariantTest`):** **256 runs / 7,680 calls / 0 reverts** across `depositBnb`, `requestWithdraw`, and `instantWithdraw`.
  - Verified `address(mgr).balance >= mgr.amountToDelegate()`, `slis.balanceOf(mgr) >= mgr.instantWithdrawFee()`, and exact `amountToDelegate == ghostDeposited - ghostInstantWithdrawn` conservation.
- **Custom fuzz test (`testFuzz_depositAndInstantWithdrawNeverProfits`):** **2,000/2,000 runs passed**, confirming deposit -> instantWithdraw under active fee rates always returns strictly less BNB than deposited.
- **Live BSC mainnet fork (`testFork_liveBscSlisBnbDepositAndRequestWithdraw`):** **Passed** against live BSC `ListaStakeManager` (`0x1adB950d8bB3dA4bE104211D5AB038628e477fE6`) and `slisBNB` (`0xB0b84D294e0C75A6abe60171b70edEb2EFd14A1B`), verifying live exchange rate > 1 BNB, BNB deposit, and withdrawal queue entry.
- **Static review notes:** `claimWithdrawByUUID` resolves swap-and-pop index drift safely; `_claimWithdrawFor` pops `userWithdrawalRequests` before `AddressUpgradeable.sendValue` (CEI); `instantWithdraw` decrements `amountToDelegate` and burns `slisBnb` before sending BNB; and `SubStaker` restricts all state mutations and BNB transfers exclusively to `stakeManager`.
