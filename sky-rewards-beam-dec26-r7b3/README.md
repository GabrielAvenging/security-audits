# Sky Rewards Beam (`sky-ecosystem/rewards-beam`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `sky-ecosystem/rewards-beam`
- **Commit pinned:** `02d0575e39f0f134ba5e71770bd73b26b1ba3807` (`Merge pull request #1 from sky-ecosystem/dev`)
- **Bug bounty program:** Immunefi `sky` (Sky / MakerDAO, up to $10,000,000, no KYC)
- **Review method:** Complete line-by-line static read of all core contracts — `src/RewardsBeam.sol` (153 lines) and `src/RewardsBeamMom.sol` (120 lines) — plus full upstream Foundry mainnet-fork test suite, custom 7,680-call stateful invariant suite, and 2,000-run fuzz suite.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry mainnet-fork suite (`RewardsBeamTest`):** **36/36 passed** on live Ethereum mainnet fork (`https://ethereum-rpc.publicnode.com`) against live `REWARDS_DIST_LSSKY_SKY`, `DssVestTransferrable`, and `MCD_PAUSE_PROXY` (re-targeted from historical `FORK_BLOCK` to latest mainnet state for non-archive RPC execution).
- **Custom stateful invariant suite (`R7B3RewardsBeamAuditTest::invariant_cooldownAndVestLifecycle`):** **256 runs / 7,680 calls / 0 reverts** across `warpAndSet`, `fileParams`, and `emergencyStop`.
  - Verified `vest.createdCount() == successfulSets`, every active vesting stream is restricted (`vest.restrict(vestId)`), every retired stream is yanked (`vest.yank(prevVestId)`), and `RewardsBeamMom.stop()` atomically locks `tau = type(uint64).max` and yanks the active stream while preventing any subsequent `set()` calls.
- **Custom fuzz test (`testFuzz_boundsAndEmergencyStop`):** **2,000/2,000 runs passed** across randomized `maxVestTot`, `vestTot`, cooldown `tau`, elapsed time `dt`, and emergency halt transitions.
- **Static review notes:** `RewardsBeam.set` updates `toc = uint128(block.timestamp)` before external calls, flushes unpaid rewards (`dist.distribute()`) prior to yanking the previous stream, pins `bgn = block.timestamp` with `eta = 0` (no retroactive frontloading), restricts the new stream so only the recipient can yank/manage it, and enforces `vestTau <= vest.TWENTY_YEARS()`. `RewardsBeamMom.stop()` is idempotent and safely handles `vestId == 0`.
