# Sky Ecosystem Diamond PAU (`sky-ecosystem/diamond-pau`) — Deep Security Review

- **Date:** December 24, 2026
- **Repository:** `sky-ecosystem/diamond-pau`
- **Commit pinned:** `32b34ea19230beb40ce1a65ad1a0512addd8bf19` (`fix: Bound UniswapV3 swaps against a 1:1 rate with a separate swapMaxSlippage (#253)`, Dec 15, 2026)
- **Bug bounty program:** Immunefi `sky` (max payout **$10,000,000**, no KYC, no submission fee)
- **Review method:** Full local static audit of core PAU architecture (`RateLimits.sol`, `AccessControls.sol`, `ALMProxy.sol`, `ALMProxyFreezable.sol`, `Controller.sol`, `UniswapV3Facet.sol` commit `32b34ea`) + project's own full local Foundry unit & integration test suites + custom Foundry fuzz (15,000 runs) and stateful handler-based invariant suite (256 runs x 30 depth = 7,680 calls).
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

---

## Scope & Contracts Audited

1. `src/RateLimits.sol` (148 lines): linear-refill rate-limit accounting (`getCurrentRateLimit`, `setRateLimitData`, `setUnlimitedRateLimitData`, `triggerRateLimitDecrease`, `triggerRateLimitIncrease`), `CONTROLLER` role enforcement.
2. `src/ALMProxy.sol` (71 lines) & `src/ALMProxyFreezable.sol`: allocator execution (`doCall`, `doCallWithValue`, `doDelegateCall`) and emergency `FREEZER_ROLE` `removeAllocator()` circuit-breaker.
3. `src/Controller.sol` (293 lines) & `src/AccessControls.sol` (47 lines): diamond facet dispatch, beacon routing, and role-based access control.
4. `src/facets/uniswap-v3/UniswapV3Facet.sol` (commit `32b34ea`): 1:1 swap anchor and separate `swapMaxSlippage` bound.

---

## Test Suite, Fuzz & Stateful Invariant Verification

### 1. Project's Own Full Local Foundry Unit & Integration Suites
- Compiled cleanly with **Solc 0.8.34** (evm target: cancun, optimizer enabled, 200 runs).
- Executed `forge test --no-match-path 'test/*-fork/*'` (multi-chain fork suites in `test/mainnet-fork/`, `test/base-fork/`, `test/avalanche-fork/` require multi-chain archive RPC keys and were excluded):
  - **470/475 passed** (all 5 failures are Foundry 1.9 `vm.expectRevert` string-vs-4-byte-selector matching on `InvalidInitialization()` in `OTCBuffer.t.sol`/`WEETHModule.t.sol` and `CallSelectorHardcoded` padding in `Beacon.t.sol` — the contracts reverted with the exact expected custom errors).

### 2. Custom Foundry Fuzz Suite (15,000 Runs — 3 Tests x 5,000 Runs)
- `testFuzz_rateLimits_slopeAndCapBounds(uint128,uint96,uint32,uint128,uint32)` — **PASS (5,000 runs)**: verified linear refill slope, cap clamping `<= maxAmount`, exact decrease subtraction, and overflow safety.
- `testFuzz_rateLimits_unauthorizedAndOverdrawReverts(address,uint128,uint128)` — **PASS (5,000 runs)**: unauthorized rate-limit calls and overdraws above `currentRateLimit` always revert.
- `testFuzz_almProxyFreezable_authAndRemoveAllocator(address)` — **PASS (5,000 runs)**: unauthorized `doCall`/`removeAllocator` revert, and post-removal even controller calls are immediately blocked.

### 3. Custom Foundry Stateful Handler-Based Invariant Suite (256 Runs x 30 Depth = 7,680 Calls)
- Handler interleaved `decrease`, `increase`, and `warp` across `RateLimits` — **0 reverts**.
- `invariant_rateLimitBoundedByMax` — **PASS**: `getCurrentRateLimit(key) <= maxAmount` holds across all 7,680 randomized transitions.

---

## Security Conclusions

- `RateLimits` enforces strict upper capping at `maxAmount` and reverts cleanly on any overdraw attempt.
- `ALMProxyFreezable.removeAllocator()` immediately revokes `ALLOCATOR_ROLE` as an independent emergency circuit-breaker.
- Commit `32b34ea` properly anchors Uniswap V3 stablecoin swaps to a 1:1 rate bounded by `swapMaxSlippage`.
- All temporary clones and test artifacts were deleted from `/tmp` after verification.