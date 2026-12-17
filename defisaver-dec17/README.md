# DeFi Saver v3 restored legacy contracts (deep review)

**Status: No validated reportable finding in this review; source-only plus local Foundry tests; nothing submitted.**

- **Target:** https://github.com/defisaver/defisaver-v3-contracts
- **Commit:** `25b9372677ce6c8d77cd4d76e266332896115eb5` (main, 2026-12-17)
- **Restoring commits:** FLMaker and FLBalancer (`1398c1df`, `85fbbcf1`, `fcca1e06`); FLFeeFaucet (`664350d0`); MCDPriceVerifier and LegacyAdminAuth (`6ca15513`)
- **Date:** 2026-12-17
- **Program:** [Immunefi DeFi Saver](https://immunefi.com/bug-bounty/defisaver/information/) (no KYC; PoC code required for all severities; assets in scope: `defisaver-v3-contracts/contracts`, excluding `mocks/` and `views/`)

This is a later snapshot than the [November 14](../defisaver/) and [November 20](../defisaver-nov20/) DeFi Saver reviews. It does not replace them.

## Scope

All five restored contracts (FLMaker, FLBalancer, FLFeeFaucet, MCDPriceVerifier, LegacyAdminAuth) are under `contracts/` and are in scope. Attacks that need a malicious bot, and privileged-access attacks, are out of scope. Known issues are everything in the project's published security reviews.

## Leads checked and ruled out

| Lead | Why it was ruled out |
|---|---|
| `FLBalancer.receiveFlashLoan` has no initiator check (Balancer V2 gives none) | Anyone can call `Vault.flashLoan(recipient = FLBalancer, userData = (recipe, victimWallet))`, but `_executeRecipe` needs the wallet to authorize FLBalancer (DSProxy auth / Safe module / DSA / SF proxy). `RecipeExecutor._parseFLAndExecute` grants that only for the flash-loan window and removes it afterwards. In-window re-entry is blocked by the Balancer V2 Vault `nonReentrant` and FLBalancer `nonReentrant`. Identical to the production `FLAction.receiveFlashLoan`. |
| `FLMaker.executeAction` is public | An attacker-initiated DssFlash loan passes the initiator check (initiator = FLMaker) but hits the same wallet-permission wall. DssFlash has its own lock for in-window re-entry. Same as `FLAction.onFlashLoan`. |
| Exact-balance payback check (`!=`) in both flash-loan contracts | The snapshot is taken inside the callback after forwarding the principal, so pre-transaction donations are included. A mid-transaction donation is only possible from the victim's own recipe. |
| `withdrawTokens(type(uint).max)` sweep | The amount comes from the lender callback; lenders cannot lend `uint.max`. |
| Residual tokens held by the flash-loan contracts | The payback check preserves `balanceBefore`, so a recipe cannot pull pre-existing balances. |
| `FLFeeFaucet.my2Wei`: anyone can take 2 wei per call | Documented as intended; gas cost far exceeds the value. |
| `MCDPriceVerifier` returns true when not a bud on the OSM, so `McdRatioTrigger` accepts any `nextPrice` | `nextPrice` is bot-supplied trigger calldata (`StrategyExecutor`, bot-only). Attacks that require a malicious bot are out of scope; legacy behavior. |
| `MCDPriceVerifier.setAuthorized` / `LegacyAdminAuth` owner and admin setters | Owner/admin-only; `setAdminByOwner` is one-shot. |
| `verifyVaultNextPrice` / `verifyNextPrice` require `authorized[msg.sender]` | View-only; no state or funds affected. |

## Tests

All flash-loan, strategy, and trigger tests fork mainnet (`BaseTest` → `vm.envString("ETHEREUM_NODE")`; hardhat via Tenderly), so they were skipped under the no-RPC rule.

Baseline: `forge test --mp "test-sol/{auth,core}/*.t.sol"` → **6 passed, 18 failed, 24 total**. All 18 failures are `setUp` needing the `ETHEREUM_NODE` fork.

A local fix was needed to build: the repo has both `contracts/actions/aaveV4` and `aavev4` directories, which only resolve on a case-insensitive filesystem; they were merged locally.

Targeted build of the five contracts: `forge build <files>` succeeded, with 1 warning (constructor visibility in `LegacyAdminAuth`).

## Result

**No payable finding.** The flash-loan callbacks do not check who started the loan, but this is not exploitable: running a recipe in a victim's wallet needs authorization that the wallet grants only during its own flash loan, and re-entry is blocked. The payback-check and donation leads did not work, the 2 wei faucet is intended, and the `MCDPriceVerifier` fallback depends on DeFi Saver's own bot, which the program excludes.

## Limits

- Deep review of the five restored legacy contracts, not a full audit of DeFi Saver v3.
- Fork-dependent tests were not run (6 of 24 baseline tests passed).
- No on-chain or fork verification.
- The local checkout and temporary test files were deleted after the review.
