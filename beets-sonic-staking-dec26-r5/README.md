# Beets Staked Sonic (`beethovenxfi/sonic-staking`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `beethovenxfi/sonic-staking`
- **Commit pinned:** `877087b5c3cbeb6830cc0aa1c2b4c5d958fc60b2` (`update readme with addresses`)
- **Bug bounty program:** Immunefi `beets` (Beets, up to $200,000, no KYC)
- **Review method:** Complete line-by-line static read of `src/SonicStaking.sol` (860 lines) + upstream Foundry test suite + 7,680-call stateful invariant suite + live Sonic mainnet fork test against deployed `stS` proxy.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry suite:** **143/145 passed** across 8 suites; the 2 failures in `SonicStakingTestSetupFail` (`testZeroSFC`, `testZeroTreasury`) are Foundry 1.9 `expectRevert` call-depth checks on internal setup helpers (0 logic failures).
- **Custom stateful invariant suite (`R5BeetsStSInvariantTest`):** **256 runs / 7,680 calls / 0 reverts** across `deposit`, `delegate`, `undelegateFromPool`, `undelegate`, `withdraw`, `donate`, `operatorInitiateClawBack`, and `operatorExecuteClawBack`.
  - Verified native balance solvency (`address(sts).balance >= totalPool + pendingPoolWithdrawals`), `totalDelegated == sum(SFC.getStake)`, `totalAssets == totalPool + totalDelegated + pendingClawBackAmount`, non-decreasing `getRate()` without slashing, and `totalSupply == sum(balances)`.
- **Sonic mainnet fork test (`https://rpc.soniclabs.com`):** Verified live `stS` proxy (`0xE5DA20F15420aD15DE0fa650600aFc998bbE3955`) rate `> 1e18`, deposit minting, and non-decreasing exchange rate.
- **Static review notes:** `receive()` restricts native transfers to `SFC`; `convertToShares` and `convertToAssets` both round down in favor of the protocol; slashing is gated by explicit `emergency = true` acknowledgment.
