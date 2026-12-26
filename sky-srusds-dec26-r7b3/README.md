# Sky Senior Risk USDS (`sky-ecosystem/srusds`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `sky-ecosystem/srusds`
- **Commit pinned:** `a3fa2db1d31b92a1e79a8e0012cb88cdf9439540` (`Add SrUsdsBeam and SrUsdsMom Certora specs`)
- **Bug bounty program:** Immunefi `sky` (Sky / MakerDAO, up to $10,000,000, no KYC)
- **Review method:** Complete line-by-line static read of all core contracts — `src/SrUsds.sol` (441 lines), `src/SrUsdsQueues.sol` (441 lines), `src/SrUsdsBeam.sol` (141 lines), and `src/SrUsdsMom.sol` (82 lines) — plus full upstream Foundry unit and live Ethereum mainnet fork integration suites, custom 7,680-call stateful invariant suite, and 2,000-run fuzz suite.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry suite:** **99/99 passed** (72/72 local tests across `SrUsdsTest`, `SrUsdsQueuesTest`, and `SrUsdsERC4626Test` with 17 expected skips for disabled direct ERC-4626 deposit/redeem, plus **27/27 live Ethereum mainnet fork tests** in `SrUsdsIntegrationTest` against mainnet `USDS`/`sUSDS`/`Vat`/`UsdsJoin`).
- **Custom stateful invariant suite (`R7B3SrUsdsAuditTest::invariant_solvencyAndQueueUnits`):** **256 runs / 7,680 calls / 0 reverts** across `queueDeposit`, `cancelDeposit`, `claimDeposit`, `queueRedeem`, `cancelRedeem`, `claimRedeem`, and `SrUsdsBeam.settle` (randomized positive/negative profits and partial/full conversion capacities).
  - Verified `susds.balanceOf(srUsds) >= srUsds.totalAssets()`, `(totalUnits == 0) == (pendingUnderlying == 0)`, `totalUnits >= pendingUnderlying`, and full queue token solvency (`pendingUnderlying + sum(claimable)`) for both deposit and redeem queues.
- **Custom fuzz test (`testFuzz_partialFillAndBeamBounds`):** **2,000/2,000 runs passed** across randomized multi-actor partial queue fills, Beam `maxMint`/`maxCut` bounds, `cut-with-deposits` protection, and `SrUsdsMom.haltBeam` circuit-breaker enforcement.
- **Static review notes:** `SrUsds.settle` rounds `chi` conservatively in both gain (round down) and loss (round up via `_divup`) directions, guaranteeing backing solvency. `SrUsdsQueues` caps unit-to-underlying ratio at `MAX_UNIT_RATIO = 1e9` to prevent precision loss under repeated partial fills, and `SrUsdsBeam` forbids combining negative `profit` with non-zero `depositCapacity`, preventing queued depositors from being converted at a newly slashed `chi` in the same transaction. Both UUPS proxies disable implementation initializers in their constructors and gate upgrades with `auth`.
