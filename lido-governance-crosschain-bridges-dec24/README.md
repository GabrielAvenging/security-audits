# Lido Governance Crosschain Bridges

**Status: No validated reportable finding in this review; static source-code analysis only; nothing submitted.**

- **Target:** https://github.com/lidofinance/governance-crosschain-bridges
- **Commit:** `ad77e31d0fa44fc9587764bbceb2328ca9e081c2` (`main`)
- **Date:** 2026-12-24
- **Program:** [Immunefi Lido](https://immunefi.com/bug-bounty/lido/information/) (no KYC; no submission fee; Critical $50k–$2M, High $10k–$250k, Medium $1k–$50k)

## Scope

- Full review of all 5 bridge executor contracts: `BridgeExecutorBase.sol`, `L2BridgeExecutor.sol`, `ArbitrumBridgeExecutor.sol`, `OptimismBridgeExecutor.sol`, and `PolygonBridgeExecutor.sol`.

## Leads checked and ruled out

| Lead | Why it was ruled out |
|---|---|
| `ArbitrumBridgeExecutor.sol:15-18` L1->L2 sender spoofing | Enforces `AddressAliasHelper.undoL1ToL2Alias(msg.sender) == _ethereumGovernanceExecutor`. |
| `OptimismBridgeExecutor.sol:19-25` cross-domain sender spoofing | Enforces both `msg.sender == OVM_L2_CROSS_DOMAIN_MESSENGER` and `xDomainMessageSender() == _ethereumGovernanceExecutor`. |
| `PolygonBridgeExecutor.sol:70-89` FxChild message authentication | Enforces both `msg.sender == _fxChild` and `rootMessageSender == _fxRootSender`. |
| `BridgeExecutorBase.sol:82-107, 166-178` `execute` replay & `executeDelegateCall` access | Marks `actionsSet.executed = true` and clears `_queuedActions[actionHash]` before external calls (CEI); `executeDelegateCall` is strictly `onlyThis`. |

## Tests

- Static source-code review only; no live RPC or fork used.

## Result

**No payable finding** in the reviewed scope. Temporary checkout deleted after review.
