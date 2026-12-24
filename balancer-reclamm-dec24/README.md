# Balancer ReCLAMM

**Status: No validated reportable finding in this review; static source-code analysis only; nothing submitted.**

- **Target:** https://github.com/balancer/reclamm
- **Commit:** `6a13f2c9bec048996a8908f498121b20ec4e6c78` (`main`)
- **Date:** 2026-12-24
- **Program:** [Immunefi Balancer](https://immunefi.com/bug-bounty/balancer/information/) (no KYC; no submission fee; Critical $100k–$1M, High $25k–$75k, Medium $5k; PoC required)

## Scope

- Reviewed core production contracts: `ReClammPool.sol`, `ReClammMath.sol`, `ReClammPoolHelper.sol`, and `ReClammPoolFactory.sol`.

## Leads checked and ruled out

| Lead | Why it was ruled out |
|---|---|
| `ReClammPool.sol:267-271` unbalanced liquidity / donation virtual balance skew | `onRegister` enforces `tokenConfig.length == 2`, `disableUnbalancedLiquidity == true`, and `enableDonation == false`. |
| `ReClammMath.sol:132-235` `computeOutGivenIn` / `computeInGivenOut` rounding & virtual balance drain | `computeOutGivenIn` rounds down, `computeInGivenOut` rounds up (`FixedPoint.mulDivUp`), and both enforce `amountOutScaled18 <= balancesScaled18[tokenOutIndex]`. |
| `ReClammPool.sol:350-396` `onBeforeRemoveLiquidity` virtual balance scaling | Updates elapsed virtual balances first, scales proportionally by `(poolTotalSupply - exactBptAmountIn) / poolTotalSupply`, and reverts with `ZeroVirtualBalance()` if either virtual balance rounds to zero. |
| `ReClammPool.sol:275-300` `onBeforeInitialize` centeredness & rate consistency | Enforces `centeredness >= _INITIAL_CENTEREDNESS_MARGIN` and fetches token rates once per update (hardened in commit `1726262`). |

## Tests

- Static source-code review only; no live RPC or fork used.

## Result

**No payable finding** in the reviewed scope. Temporary checkout deleted after review.
