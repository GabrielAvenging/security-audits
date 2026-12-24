# Lido Dual Governance (v1.1.0)

**Status: No validated reportable finding in this review; static source-code analysis only; nothing submitted.**

- **Target:** https://github.com/lidofinance/dual-governance
- **Commit:** tag `v1.1.0` = `ba9dfc9213ec888993937a699e2a587a0082720f`
- **Date:** 2026-12-24
- **Program:** [Immunefi Lido](https://immunefi.com/bug-bounty/lido/information/) (no KYC; no submission fee; Critical $50k–$2M, High $10k–$250k, Medium $1k–$50k)

## Scope

- Reviewed core production contracts: `Escrow.sol`, `DualGovernance.sol`, `EmergencyProtectedTimelock.sol`, `AssetsAccounting.sol`, and `DualGovernanceStateTransitions.sol`.

## Leads checked and ruled out

| Lead | Why it was ruled out |
|---|---|
| `Escrow.sol:196-220` `lockWstETH` / `unlockWstETH` share-rounding drift | `getSharesByPooledEth(WST_ETH.unwrap(amount))` and `WST_ETH.wrap(getPooledEthByShares(...))` both round conservatively in favor of the escrow (at most 1 wei dust retained, never over-crediting or draining other vetoers). |
| `Escrow.sol:284-293, 377-381` `claimUnstETH` ETH accounting & `receive()` | `receive()` rejects ETH from any sender other than `WITHDRAWAL_QUEUE`, and `claimUnstETH` asserts `totalAmountClaimed == ethBalanceAfter - ethBalanceBefore`. |
| `Escrow.sol:248-270` `startRageQuitExtensionPeriod` premature exit | Strictly requires `_batchesQueue.isClosed()`, `boundaryUnstETHId <= WITHDRAWAL_QUEUE.getLastFinalizedRequestId()`, and `_batchesQueue.isAllBatchesClaimed()`. |
| `DualGovernanceStateTransitions.sol:42-113` state machine transitions | Enforces `isVetoSignallingDurationPassed`, `isSecondSealRageQuitSupportReached`, and `isVetoSignallingReactivationDurationPassed`, plus `minAssetsLockDuration` on unlock. |
| `EmergencyProtectedTimelock.sol:139-160` governance handoff & emergency mode | `setGovernance` atomically calls `_proposals.cancelAll()`, and `execute` enforces `emergencyMode == false`. |

## Tests

- Static source-code review only; no live RPC or fork used.

## Result

**No payable finding** in the reviewed scope. Temporary checkout deleted after review.
