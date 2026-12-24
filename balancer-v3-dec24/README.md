# Balancer v3 (Vault & CLR Hooks)

**Status: No validated reportable finding in this review; static source-code analysis only; nothing submitted.**

- **Target:** https://github.com/balancer/balancer-v3-monorepo
- **Commit:** `2b9ce4b1b8ad49eafcad8d136f0872ea7c7d5d53` (`main`)
- **Date:** 2026-12-24
- **Program:** [Immunefi Balancer](https://immunefi.com/bug-bounty/balancer/information/) (no KYC; no submission fee; Critical $100k–$1M, High $25k–$75k, Medium $5k; PoC required)

## Scope

- Reviewed `Vault.sol` transient accounting and swap lifecycle plus recent commits `129823b` (`CompositeLiquidityRouterHooks.sol` Recovery Mode & buffer minimum refactor) and `f7d1c0a` (`LBPCommon.sol` liquidity/swap validation).

## Leads checked and ruled out

| Lead | Why it was ruled out |
|---|---|
| `Vault.sol:96-163` transient accounting (`unlock`, `settle`, `sendTo`) | `transient()` enforces `_nonZeroDeltaCount().tload() == 0` before locking and increments `_sessionIdSlot()`; `settle` caps credit at `amountHint` while syncing `_reservesOf[token]`. |
| `CompositeLiquidityRouterHooks.sol` (commit `129823b`) `limitRaw: 0` on buffer unwrap & zero-value ops | `minAmountOut` is checked in the underlying token at the end of the hook after unwrapping; zero-amount unwraps skip the Vault buffer call while still registering the token to avoid `WrongTokensOut`; `RevertCodec` safely bubbles non-matching reverts. |
| `Vault.sol:197-280` `beforeSwap` hook stale-balance manipulation | Reloads pool balances and token rates via `poolData.reloadBalancesAndRates` immediately after `callBeforeSwapHook` before computing `amountGivenScaled18` and executing `_swap`. |

## Tests

- Static source-code review only; no live RPC or fork used.

## Result

**No payable finding** in the reviewed scope. Temporary checkout deleted after review.
