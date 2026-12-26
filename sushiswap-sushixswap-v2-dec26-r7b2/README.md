# SushiSwap Cross-Chain Router V2 (`sushiswap/sushixswap-v2`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `sushiswap/sushixswap-v2`
- **Commit pinned:** `b108d9542ce83ab716e6a2034ad24c6c8ac964df` (`Merge pull request #30 from 0xMasayoshi/feat/squid-adapter`)
- **Bug bounty program:** Immunefi `sushiswap` (SushiSwap, up to $200,000, no KYC)
- **Review method:** Line-by-line static read of `src/SushiXSwapV2.sol` (202 lines), `src/adapters/CCTPAdapter.sol` (231 lines), and `src/adapters/SquidAdapter.sol` (69 lines), plus upstream Ethereum mainnet fork tests, custom 7,680-call stateful invariant suite, and 2,000-run `swapAndBridge` fuzz suite.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry Ethereum mainnet fork suites (block 26713316):**
  - `SushiXSwapBaseTest`: **6/6 passed** (live Ethereum mainnet ERC20-to-ERC20 swap, Native-to-ERC20 swap, owner guard, pause/resume, token rescue, Stargate message guard)
  - `CCTPAdapterBridgeTest`: **2/5 passed** (3 failures returned `Burn token not supported` from live Circle CCTP TokenMessenger config drift at current head)
- **Custom stateful invariant suite (`R7SushiXSwapAuditTest`):** **256 runs / 7,680 calls / 0 reverts** across `doSwapERC20`, `doSwapETH`, `doBridgeERC20`, and `togglePause`.
  - Verified exact zero residual ERC20 and ETH balances on `SushiXSwapV2` after every sequence, exact conservation of swapped tokens/ETH into `RouteProcessor`, and exact conservation of bridged tokens/ETH into the approved adapter.
- **Custom fuzz test (`testFuzz_swapAndBridgeConservation`):** **2,000/2,000 runs passed** across randomized swap amounts and bridge ETH fees.
- **Static review notes:** `SushiXSwapV2` guards `swap`, `sendMessage`, `bridge`, and `swapAndBridge` with a combined reentrancy and pause modifier (`lock`), restricts bridge/message targets via `onlyApprovedAdapters`, transfers ERC20 inputs directly from `msg.sender` to `rp` or the approved adapter (never holding custody), and forwards `address(this).balance` to the adapter so no ETH dust remains stranded on the router.
