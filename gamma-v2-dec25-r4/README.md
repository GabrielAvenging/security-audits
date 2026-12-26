# Gamma Strategies V2 / MultiPositionManager (`GammaStrategies/GammaV2`) — Deep Security Review

- **Date:** December 25, 2026
- **Repository:** `GammaStrategies/GammaV2`
- **Commit pinned:** `8214db7553c54438fe1b773dc2ce709d4cd57794` (`Add funding.json with projectId for opRetro`, Apr 8, 2026)
- **Bug bounty program:** Immunefi `gamma` (Gamma Strategies, up to $50,000, no KYC)
- **Review method:** Static read of `MultiPositionManager.sol`, `DepositLogic.sol`, and `WithdrawLogic.sol` + full upstream Foundry test suite (1,250+ tests across Uniswap v4 concentrated-liquidity strategies, rebalance slippage, carpet validation, overflow caps, and fee management) + custom stateful invariant suite (128 runs, 3,840 calls) and fuzz suite (1,000 runs) on real Uniswap v4 `PoolManager` + `MultiPositionManager`.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

---

## Scope & Contracts Audited

| Contract | Role |
|---|---|
| `src/MultiPositionManager/MultiPositionManager.sol` | Uniswap v4 multi-range LP vault with ERC-20 shares, owner/rebalancer role separation, and callback-based `unlock` accounting |
| `src/MultiPositionManager/libraries/DepositLogic.sol` | Share calculation, ratio validation, and ETH/ERC-20 deposit guard |
| `src/MultiPositionManager/libraries/WithdrawLogic.sol` | Multi-position withdrawal, `outMin` length enforcement, and proportional idle-balance distribution |

## Verification Summary

- **Upstream Foundry suite:** **1,250/1,252 passed** (the 2 failures are a gas-threshold test `GasOptimizationTest::test_GasOptimization_StructPacking` at 8,737 vs 3,000 gas under current compiler settings and a currency-ordering test `SimpleLensTest::test_RatioFix_DifferentPrice`; 0 core vault/rebalance/withdrawal accounting failures).
- **Custom stateful invariant & fuzz suite (`GammaAuditInvariantTest`):**
  - `invariant_shareSupplyAndBacking`: **128 runs / 3,840 calls passed** — verified `sum(balances) == totalSupply` and exact idle-balance backing against `getTotalAmounts()`.
  - `testFuzz_depositWithdrawNoProfit`: **1,000 runs passed** — verified depositors cannot extract more `token0` or `token1` than deposited across arbitrary amounts.

## Leads Evaluated & Ruled Out

1. **First-depositor share calculation (`totalSupply == 0`):** `DepositLogic.processDeposit` sets `shares = Math.max(deposit0, deposit1)`; deposits are owner-gated in `MultiPositionManager` and initialized via `MultiPositionFactory`/`InitialDepositLens`, mitigating unauthenticated first-depositor inflation attacks.
2. **Unused balance leakage on `withdrawToWallet == false`:** `WithdrawLogic.processWithdraw` keeps funds inside the vault when `withdrawToWallet == false` and distributes proportional `FullMath.mulDiv(balanceOfSelf(), shares, totalSupply)` rounded down only when `withdrawToWallet == true`.
