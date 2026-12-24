# OlympusDAO (`olympus-v3`) — Deep Compiled & Fuzz Security Review

- **Target:** https://github.com/OlympusDAO/olympus-v3
- **Commit:** `3ff314d49fceba2d21add50073c0b20d7796e65c`
- **Program:** Immunefi — Olympus (`https://immunefi.com/bug-bounty/olympus/information/`, KYC not required, no submission fee)
- **Date:** 2026-12-24
- **Methodology:** Local clone, dependency install (`forge soldeer install`), Foundry compile (`FOUNDRY_PROFILE=deploy`, Solc 0.8.36), baseline + 1,000-run Foundry fuzz suites, custom stateful fuzzing, and manual triage. No live networks or mainnet RPC used.
- **Payable Findings:** None.

## Scope Reviewed
- `src/periphery/LimitOrders.sol` (`CDAuctioneerLimitOrders`, mainnet deployment `0x7d8f82A0D5B67d5FDd1B77A899FF517818FaFc2e`)
- `src/policies/deposits/DepositRedemptionVault.sol`
- `src/policies/deposits/ConvertibleDepositFacility.sol`

## Test & Fuzz Verification
- `CDAuctioneerLimitOrdersTest`: **86 passed, 0 failed, 0 skipped** (`--fuzz-runs 1000`).
- `DepositRedemptionVault` (13 test suites): **165 passed, 0 failed, 0 skipped** (`--fuzz-runs 1000`).
- Custom fuzz test (`LimitOrdersAuditFuzzTest`): tested multi-order `sweepYield()` followed by sequential `cancelOrder()` calls.

## Key Observations (Non-Payable / Informational)
1. **`LimitOrders.sol:524-533` (`sweepYield()` multi-order ERC-4626 rounding):** `sweepYield()` computes `sUsdsRequired = sUsds.previewWithdraw(totalUsdsOwed)` for a single aggregate withdrawal, whereas N separate `cancelOrder()` calls invoke N individual `sUsds.withdraw(usdsAmount, ...)` calls that each round up by up to 1 share. In an isolated mock vault with zero subsequent yield accrual, sweeping immediately before N cancellations caused the last cancellation to revert with a 1-share deficit. Triaged as **non-payable / informational** because `sUSDS` continuously accrues yield every second (self-healing on the next block or 1 wei donation), cannot steal or permanently freeze funds, and falls outside Olympus's direct loss-of-funds bounty rubric.
2. **`DepositRedemptionVault.sol`:** Verified redemption timing (`redeemableAt`), active-loan guards (`_redemptionLoan.principal == 0` before finishing redemption, `dueDate == 0` before borrowing), `mulDivUp` interest rounding, and `nonReentrant` guards.
