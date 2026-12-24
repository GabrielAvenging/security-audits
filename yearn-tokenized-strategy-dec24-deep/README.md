# Yearn Finance (`tokenized-strategy` v3.1.0) — Deep Compiled, Fuzz & Invariant Security Review

- **Target:** https://github.com/yearn/tokenized-strategy
- **Commit:** `9b7a1811d8e63e28fc59f54aa0c1f98e6b2e307a` (v3.1.0)
- **Program:** Immunefi — Yearn Finance (`https://immunefi.com/bug-bounty/yearnfinance/information/`, KYC not required, no submission fee)
- **Date:** 2026-12-24
- **Methodology:** Local clone with submodules, Foundry compile (Solc 0.8.18), full upstream fuzz suite (1,000 runs per test), both upstream stateful invariant suites, targeted custom fuzzing, and manual review of v3.1.0 instant-accrual and profit-locking logic. No live networks or mainnet RPC used.
- **Payable Findings:** None.

## Scope Reviewed
- `src/TokenizedStrategy.sol` (v3.1.0 instant accrual `_accrue`, `_simulatedTotals`, `MINIMUM_SUPPLY` dead-share confiscation, `report`, `_chargeFees`, `_realizeLoss`, `_deposit`, `_withdraw`, `pause`)
- `src/BaseStrategy.sol`
- `src/libraries/TokenizedStrategyLib.sol`

## Test, Fuzz & Invariant Verification
- **13 upstream test suites** (`AccessControlTest`, `AccountingTest`, `CustomImplementationsTest`, `ERC20BaseTest`, `ERC20PermitTest`, `ERC4626StdTest`, `FaultyStrategy`, `LegacyAccountingTest`, `PauseTest`, `ProfitLockingTest`, `ShutdownTest`, `TokenizedStrategyLibViewsTest`, `e2eTest`): **177 passed, 0 failed, 0 skipped** (`--fuzz-runs 1000`).
- **2 upstream invariant suites:** `ConstantAccrualInvariantTest` (**2 passed, 0 failed** across >10,000 stateful handler calls including `sameBlockDoubleAccrual`) and `SingleStrategyInvariantTest` (**1 passed, 0 failed**).
- **Custom fuzz test:** `YearnAuditFuzzTest::testFuzz_depositReportRedeem_solvency` (**1,000 runs passed**).

## Key Observations
- Verified v3.1.0 `_accrue()` / `_simulatedTotals()` parity, block-timestamp latch (`S.lastAccrual`), `MINIMUM_SUPPLY = 1e3` confiscation to `DEAD_ADDRESS` for live-accruing strategies, `report()` locked-profit `sharesToLock >= totalFeeShares` safety, and reentrancy / pause / shutdown guards. No exploitable accounting or access-control defects found.
