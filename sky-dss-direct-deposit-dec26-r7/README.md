# Sky Direct Deposit Module / D3M (`sky-ecosystem/dss-direct-deposit`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `sky-ecosystem/dss-direct-deposit`
- **Commit pinned:** `8e8ab516c472a5274e88911d4e6a34b03b470f38` (`add usds aave chainsecurity audit (#126)`)
- **Bug bounty program:** Immunefi `sky` (Sky / MakerDAO, up to $10,000,000, no KYC)
- **Review method:** Complete line-by-line static read of `src/D3MHub.sol` (530 lines), `src/D3MMom.sol` (79 lines), `src/D3MOracle.sol` (116 lines), `src/pools/D3M4626TypePool.sol` (155 lines), `src/pools/D3MAaveV3USDSNoSupplyCapTypePool.sol` (273 lines), `src/plans/D3MOperatorPlan.sol` (96 lines), and `src/plans/D3MAaveTypeBufferPlan.sol` (107 lines) + full upstream Foundry suite + custom 7,680-call stateful invariant suite + 2,000-run fuzz + live Ethereum mainnet `sUSDS` fork test.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry suite (`ETH_RPC_URL=https://ethereum-rpc.publicnode.com`):** **186/199 passed** (13 failures were non-bug environmental/version drifts: 1 Foundry 1.9 `testFail*` removal in `D3MHubTest`, 4 archive-block fork tests requiring an archive RPC key, and 8 live-head Compound v2 `cDAI` tests where mainnet cDAI minting is paused).
- **Custom stateful invariant suite (`R7D3MInvariantTest`):** **256 runs / 7,680 calls / 0 reverts** across `setTarget`, `accrueYield`, `setDebtCeiling`, and `execOnly`.
  - Verified `ink == art` after every `exec`, zero leftover DAI on `D3MHub`, debt ceiling enforcement, and `vow` surplus solvency (`vat.dai(vow) >= vat.sin(vow)`).
- **Custom fuzz test (`testFuzz_windYieldUnwind`):** **2,000/2,000 runs passed** across wind, yield injection, and unwind transitions.
- **Live Ethereum mainnet fork (`testFork_liveMainnetSUSDSPool`):** **Passed** against live mainnet `USDS` (`0xdC035D45d973E3EC169d2276DDab16f1e407384F`) and `sUSDS` (`0xa3931d71877C0E7a3148CB7Eb4463524FEc27fbD`), confirming wind, 30-day SSR yield accrual, fee capture to `vow`, and clean unwind.
- **Static review notes:** `D3MHub.exec` enforces a reentrancy `lock`, requires `rate == RAY` and `spot == RAY`, bounds fee accounting `fixInk` by `SAFEMAX + art - ink` and `(lineWad - ink) + maxWithdraw` so `vat.grab` cannot overflow `int256`, triggers full unwind if caged/inactive or `currentAssets + WAD < ink`, and `D3MOracle.read()` blocks `end.cage(ilk)` while `culled == 1` until `uncull()` restores collateral. Both `D3M4626TypePool.exit` and `D3MAaveV3USDSNoSupplyCapTypePool.exit` compute sequential pro-rata redemptions rounding down against remaining `end.Art(ilk) - exited`.
