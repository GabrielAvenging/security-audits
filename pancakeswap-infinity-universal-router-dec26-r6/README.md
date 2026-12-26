# PancakeSwap Infinity Universal Router (`pancakeswap/infinity-universal-router`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `pancakeswap/infinity-universal-router`
- **Commit pinned:** `1b6d479e1f76361f5950d1168d9392361e73a1e8` (`chore: arc testnet config (#60)`)
- **Bug bounty program:** Immunefi `pancakeswap` (PancakeSwap, up to $1,000,000, no KYC)
- **Review method:** Complete static read of `src/UniversalRouter.sol`, `src/base/Dispatcher.sol`, `src/base/Lock.sol`, and `src/modules/Payments.sol` + full local upstream Foundry suite + 7,680-call custom stateful invariant suite + 2,000-run fuzz suite + live BSC mainnet WBNB fork test.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry suite:** **68/68 local unit tests passed** across 8 suites (`UniversalRouterTest` 31/31, `CLPancakeSwapInfinityTest` 9/9, `BinPancakeSwapInfinityTest` 7/7, `StableSwapMockTest` 7/7, `BinNativePancakeSwapInfinityTest` 4/4, `CLNativePancakeSwapInfinityTest` 4/4, `UniversalRouterCrossVersionTest` 4/4, `MaxInputAmountTest` 2/2). The 7 historical BSC/Arbitrum archive fork suites require an authenticated archive RPC (public non-archive RPCs return HTTP 403 `-32602`).
- **Custom fuzz & stateful invariant suite (`R6RouterInvariantTest`):** **3/3 passed**
  - `invariant_routerRetainsZeroBalanceAndExactAccounting`: **256 runs / 7,680 calls / 0 reverts** across `wrapAndSweep` and `wrapThenUnwrap`. Verified zero residual ETH and WETH balances on the router and exact user WETH accounting.
  - `testFuzz_deadlineAndPauseEnforcement`: **2,000 fuzz runs** verifying `TransactionDeadlinePassed`, owner-only `pause`/`unpause`, and `EnforcedPause` on `execute`.
- **BSC mainnet fork test (`https://bsc-rpc.publicnode.com`):** Verified `UniversalRouter` round-trip `WRAP_ETH` + `UNWRAP_WETH` against live BSC WBNB (`0xbb4CdB9CBd36B01bD1cBaEBF2De08d9173bc095c`) with zero dust left on the router.
- **Static review notes:** `execute` enforces `isNotLocked` (transient-storage reentrancy lock via `Lock.sol`) and `whenNotPaused`, `receive()` restricts native ETH senders to `WETH9` and `vault`, and `msgSender()` returns `_getLocker()` so self-reentrant sub-plans preserve the original caller identity.
