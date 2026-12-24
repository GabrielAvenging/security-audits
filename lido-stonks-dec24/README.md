# Lido Stonks (v2.0.0)

**Status: No validated reportable finding in this review; static source-code analysis only; nothing submitted.**

- **Target:** https://github.com/lidofinance/stonks
- **Commit:** tag `v2.0.0` = `a7812a48642ace0b1f4a2747773a8e952ce719bb` (`main` HEAD `6693a1ef` has zero `contracts/` diff vs `v2.0.0`)
- **Date:** 2026-12-24
- **Program:** [Immunefi Lido](https://immunefi.com/bug-bounty/lido/information/) (no KYC; no submission fee; Critical $50k–$2M, High $10k–$250k, Medium $1k–$50k)

## Scope

- Reviewed `Order.sol`, `Stonks.sol`, `AmountConverter.sol`, `BuybackExecutor.sol`, and `BuybackAllocator.sol`.

## Leads checked and ruled out

| Lead | Why it was ruled out |
|---|---|
| `Order.sol:229-360` EIP-1271 `isValidSignature` price-check & partial-fill math | Validates exact `orderHash`, `validTo >= block.timestamp`, `!cancelled`, `!areSignaturesPaused()`, available balance, and both downside (`priceToleranceBps`) and upside (`maxImprovementBps`) bounds using `Math.mulDiv` with 2-wei rounding tolerance. |
| `BuybackExecutor.sol:369-410` permissionless `addLiquidity` Curve price manipulation | Enforces Curve EMA vs oracle price divergence tolerance (`poolPriceDivergenceToleranceBps`) and `minDepositValueUsd` under `nonReentrant whenNotPaused`. |
| `BuybackExecutor.sol:424-457` `removeLiquidityAndRecoverToTreasury` | Restricted to `MANAGER_ROLE`, enforces `minLdoAmount_` and `minWstEthAmount_`, and sends unwrapped stETH and LDO directly to `TREASURY`. |
| `AmountConverter.sol:134-160` token pair & zero-price validation | Enforces `tokenFrom != tokenTo`, `amountFrom > 0`, explicit sell/buy token allowlists, and nonzero oracle prices. |

## Tests

- Static source-code review only; no live RPC or fork used.

## Result

**No payable finding** in the reviewed scope. Temporary checkout deleted after review.
