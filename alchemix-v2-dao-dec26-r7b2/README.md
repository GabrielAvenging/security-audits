# Alchemix v2 veALCX DAO (`alchemix-finance/alchemix-v2-dao`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `alchemix-finance/alchemix-v2-dao`
- **Commit pinned:** `f1007439ad3a32e412468c4c42f62f676822dc1f` (`Merge pull request #200 from alchemix-finance/updates`)
- **Bug bounty program:** Immunefi `alchemix-1` (Alchemix, up to $150,000, no KYC)
- **Review method:** Line-by-line static read of core DAO tokenomics contracts — `src/FluxToken.sol` (236 lines) and `src/Minter.sol` (194 lines) — plus upstream Ethereum mainnet fork tests, custom 7,680-call stateful invariant suite across `FluxToken` + `Minter`, 2,000-run emission-split fuzz suite, and live Ethereum mainnet `ALCX` fork verification.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry mainnet fork suite (`FluxTokenTest` at block 26713297):** **6/9 passed** (3 failures hit `shutdown` on a deprecated live mainnet pool used by the upstream fork harness; `MinterTest::setUp` hit the same pool `shutdown` on live head).
- **Custom stateful invariant suite (`R7AlchemixDaoAuditTest`):** **256 runs / 7,680 calls / 0 reverts** across `accrue`, `spendUnclaimed`, `claim`, `merge`, and `stepEpoch`.
  - Verified exact `FluxToken` conservation `flux.totalSupply() + sum(unclaimedFlux) == ghostAccrued - ghostUpdated`, exact `Minter` emission conservation `sum(rewardsDistributor + timeGauge + treasury + voter) == ghostMinterEmitted`, zero residual ALCX on `Minter`, and stepdown termination at `TAIL_EMISSIONS_RATE`.
- **Custom fuzz test (`testFuzz_minterSplitConservation`):** **2,000/2,000 runs passed** across randomized emissions and valid `veAlcxEmissionsRate` values.
- **Live Ethereum mainnet fork (`testFork_liveMainnetAlcxToken`):** **Passed** against live `ALCX` (`0xdBdb4d16EdA451D0503b854CF79D55697F90c8DF`).
- **Static review notes:** `FluxToken` enforces role separation (`onlyMinter`, `voter`, `veALCX`, two-step `admin`/`pendingAdmin`), marks NFTs claimed before minting, and requires `isApprovedOrOwner` for non-`veALCX` claims. `Minter.updatePeriod()` restricts execution to `voter`, enforces one distribution per 2-week epoch after `initialize()`, and redirects gauge emissions to `rewardsDistributor` when `voter.totalWeight() == 0`.
