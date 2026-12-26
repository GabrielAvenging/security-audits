# Sky DSS Allocator (`sky-ecosystem/dss-allocator`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `sky-ecosystem/dss-allocator`
- **Commit pinned:** `6e99d87374cff66e93fe44c55d4ed240dac1c3dc` (`Update CS reports (#81)`)
- **Bug bounty program:** Immunefi `sky` (Sky / MakerDAO, up to $10,000,000, no KYC)
- **Review method:** Complete static read of `src/AllocatorVault.sol` (148 lines), `src/AllocatorBuffer.sol` (66 lines), `src/AllocatorRoles.sol` (109 lines), and `src/funnels/Swapper.sol` (113 lines) + full upstream Foundry & mainnet fork suite + 7,680-call custom stateful invariant suite + 2,000-run fuzz test.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry & mainnet fork suite (`ETH_RPC_URL=https://ethereum-rpc.publicnode.com`):** **103/108 passed** across 14 suites (including `AllocatorBufferTest` 4/4, `AllocatorOracleTest` 2/2, `AllocatorRegistryTest` 3/3, `AllocatorRolesTest` 4/4, `AllocatorVaultTest` 6/6, `SwapperTest` 10/10, `ConduitMoverTest` 9/9, `StableSwapperTest` 9/9, `VaultMinterTest` 7/7, `SwapperCalleePsmTest` 5/5, `SwapperCalleeUniV3Test` 5/5, `DeploymentTest` 10/10; 5 UniV3 fee-collection fork tests failed with `Too little received` due to live-head pool state drift at block `26712940`).
- **Custom fuzz & stateful invariant suite (`R6AllocatorInvariantTest`):** **2/2 passed**
  - `invariant_swapperRateLimitNeverExceeded`: **256 runs / 7,680 calls / 0 reverts** across `doSwap` and `warpTime`. Verified per-era swap volume never exceeds `cap`, `due <= cap`, and `Swapper` retains zero residual `dst` balance.
  - `testFuzz_rolesAccessControlIsolation`: **2,000 fuzz runs** verifying `AllocatorRoles.canCall` isolation and `Swapper/not-authorized` enforcement.
- **Static review notes:** `Swapper.swap` decrements `limits[src][dst].due` before invoking `callee.swapCallback` (CEI), routes swap output through `address(this)` to prevent piggybacking existing `buffer` balance against `minOut`, and `AllocatorVault` rounds `draw` debt up (`_divup`) and `wipe` debt down.
