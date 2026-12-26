# Origin Protocol xOGN Governance & ExponentialStaking (`OriginProtocol/ousd-governance`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `OriginProtocol/ousd-governance`
- **Commit pinned:** `7bbad105a2ca213afb6e6a82bdb02528ea03e116` (`fix: require patched runtimes for Brotli security update (#448)`)
- **Bug bounty program:** Immunefi `originprotocol` (Origin Protocol, up to $1,000,000, no KYC)
- **Review method:** Complete line-by-line static read of `contracts/ExponentialStaking.sol` (280 lines), `contracts/FixedRateRewardsSource.sol` (143 lines), `contracts/Migrator.sol` (196 lines), and `contracts/MigrationZapper.sol` (88 lines) + upstream Foundry unit suite + custom 7,680-call stateful invariant suite + 2,000-run early-unstake penalty fuzz + live Ethereum mainnet `OGN` fork test.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry suite:** **76/76 local unit tests passed** across `ExponentialStakingTest` (27/27), `MigratorTest` (13/13), `RewardsSourceTest` (13/13), `OgvStakingTest` (12/12), and `FixedRateRewardsSourceTest` (11/11). (The 5 upstream fork suites revert in `setUp()` without `PROVIDER_URL` / archive RPC.)
- **Custom stateful invariant suite (`R7ExponentialStakingTest`):** **256 runs / 7,680 calls / 0 reverts** across `stakeNew`, `unstakeOne`, and `collect`.
  - Verified `ogn.balanceOf(staking) >= ghostStakedPrincipal` and exact `xOGN` balance / `totalSupply` equality with the sum of active lockup points.
- **Custom fuzz test (`testFuzz_earlyUnstakePenaltyStrictlyBounded`):** **2,000/2,000 runs passed**, confirming early unstake penalties stay strictly in `(0, principal]` and matured unstakes incur `0` penalty.
- **Live Ethereum mainnet fork (`testFork_liveMainnetXOGNStakeAndUnstake`):** **Passed** against live mainnet `OGN` (`0x8207c1FfC5B6804F6024322CcF34F29c3541Ae26`), verifying stake, 30-day reward accrual, and full unstake.
- **Static review notes:** `ExponentialStaking` enforces strict CEI on `unstake` (deleting lockup and burning points before transfers), settles `_collectRewards` prior to minting/burning so new points cannot claim historical rewards, wraps `rewardsSource.collectRewards()` in `try/catch` to prevent reward-source DoS, and restricts third-party `stake` gifts to `NEW_STAKE` with `stakeRewards == false`.
