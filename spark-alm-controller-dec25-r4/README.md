# Spark ALM Controller (`sparkdotfi/spark-alm-controller`) — Deep Security Review

- **Date:** December 25, 2026
- **Repository:** `sparkdotfi/spark-alm-controller`
- **Commit pinned:** `9c7dffe3c1171428684bc63cbbfb17e23b8a7bf3` (`fix: CCTPV2 approval to 0 (Chain Security #002) (#265)`, Oct 20, 2026)
- **Bug bounty program:** Immunefi `sparklend` (Spark / Phoenix Labs, up to $5,000,000, no KYC)
- **Review method:** Static read of core proxy, rate-limiter, buffer, module, and library contracts (`ALMProxy.sol`, `ALMProxyFreezable.sol`, `RateLimits.sol`, `RateLimitHelpers.sol`, `OTCBuffer.sol`, `WEETHModule.sol`, `CCTPV2Lib.sol`, `ERC4626Lib.sol`, `ApproveLib.sol`) + full upstream unit test suite + custom stateful invariant suite (256 runs, 7,680 calls, 0 reverts) and fuzz suite (2,000 runs).
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

---

## Scope & Contracts Audited

| Contract | Role |
|---|---|
| `src/ALMProxy.sol`, `src/ALMProxyFreezable.sol` | Role-gated execution proxy (`CONTROLLER`, `FREEZER`, `DEFAULT_ADMIN_ROLE`) |
| `src/RateLimits.sol`, `src/RateLimitHelpers.sol` | Linear-refill token-bucket rate limiter with unlimited sentinel and namespaced keys |
| `src/OTCBuffer.sol`, `src/WEETHModule.sol` | UUPS ERC-7201 upgradeable OTC allowance buffer and Ether.fi weETH withdrawal claimer |
| `src/libraries/CCTPV2Lib.sol`, `ERC4626Lib.sol`, `ApproveLib.sol` | CCTP v2 batched burn/approval reset, ERC-4626 deposit/withdraw/redeem with exchange-rate cap, force-approve helper |

## Verification Summary

- **Upstream unit suite (`test/unit/**`):** **130/134 passed**. The 4 failures (`OTCBufferInitializeTests` x2, `WEETHModuleInitializeTest` x2) are strictly Foundry 1.9 custom-error assertion formatting mismatches (`InvalidInitialization()` selector `0xf92ee8a9` vs legacy string `vm.expectRevert("InvalidInitialization()")`); the initializer guards themselves revert as intended.
- **Custom stateful invariant & fuzz suite (`SparkALMAuditInvariantTest`):**
  - `invariant_rateLimitBounded`: **256 runs / 7,680 calls / 0 reverts** — confirmed `getCurrentRateLimit(k) <= maxAmount`, `lastAmount <= maxAmount`, `lastUpdated <= block.timestamp`, and unlimited-key invariance across random decreases, increases, config updates, and time warps.
  - `testFuzz_rateLimitDecreaseIncreaseAndFreeze`: **2,000 runs passed** — confirmed monotonic refill, cap enforcement, and `ALMProxyFreezable.removeController` immediate revocation.
- **Upstream fork suite caveat:** `test/mainnet-fork/ForkTestBase.t.sol` currently fails to compile upstream due to a submodule signature mismatch in `AllocatorInit.initShared(dss, sharedInst)` (storage ref vs memory struct).

## Leads Evaluated & Ruled Out

1. **CCTP v2 residual approval:** Confirmed fixed at `9c7dffe3` (`_approve(proxy, usdc, cctp, 0)` after the burn loop in `CCTPV2Lib.transfer`).
2. **ERC-4626 donation/inflation attack on ALM deposits:** `ERC4626Lib.deposit` enforces both `shares >= minSharesOut` and `getExchangeRate(shares, amount) <= maxExchangeRate`, reverting on `shares == 0` when `assets > 0`.
3. **Rate-limit overflow on `slope * dt`:** Only reachable if `DEFAULT_ADMIN_ROLE` configures an extreme `slope` (`> 2^256 / dt`); non-admin callers cannot trigger.
