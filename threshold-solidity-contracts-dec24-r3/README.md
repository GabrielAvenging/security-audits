# Threshold Network (`solidity-contracts`) — Deep Compiled & Fuzz Security Review

- **Target:** https://github.com/threshold-network/solidity-contracts
- **Commit:** `25e3b7538a39607dd8dd558ee2c016c31dbc4ac6`
- **Program:** Immunefi — Threshold Network (`https://immunefi.com/bug-bounty/thresholdnetwork/information/`, KYC not required, no submission fee, max bounty $100,000)
- **Date:** 2026-12-24
- **Methodology:** Local clone, Foundry compile of `VendingMachine.sol` and `T.sol` (Solc 0.8.9 with OZ v4.9.6 and `@thesis/solidity-contracts` @ `4985bcf`), custom Foundry fuzz harness (`ThresholdAuditFuzzTest`), and manual source review of `TokenStaking.sol` and `VendingMachine.sol`. No live networks or mainnet RPC used.
- **Payable Findings:** None.

## Scope Reviewed
- `contracts/vending/VendingMachine.sol` (`wrap`, `unwrap`, `receiveApproval`, `conversionToT`, `conversionFromT`)
- `contracts/staking/TokenStaking.sol` (`initialize`, `approveAuthorizationDecrease`, `forceDecreaseAuthorization`, `migrateAndRelease`, `slash`/`seize` stubs, checkpoint accounting)
- `contracts/token/T.sol`

## Test & Fuzz Verification
- Compiled `VendingMachine.sol` and `T.sol` cleanly with Foundry (Solc 0.8.9).
- Custom `ThresholdAuditFuzzTest`:
  - `testFuzz_wrapUnwrap_exactSolvency`: **1,000 passed, 0 failed** (verified exact round-trip solvency with zero rounding drift).
  - `testFuzz_receiveApproval_unauthorizedReverts`: **1,000 passed, 0 failed** (verified only `wrappedToken` may invoke `receiveApproval`).

## Key Observations
- `VendingMachine` strips non-convertible remainders (`amount % FLOATING_POINT_DIVISOR` on wrap, `amount % ratio` on unwrap) before computing outputs, ensuring exact round-trip solvency and enforcing `wrappedBalance[tokenHolder] >= wrappedTokenAmount` on unwrap.
- `TokenStaking.approveAuthorizationDecrease` and `migrateAndRelease` verify `ApplicationStatus.APPROVED`, decrement `tStake` and checkpoints before transferring `T`, and clear `deauthorizing` / `authorized`.
- No exploitable accounting, callback, or access-control defects found.
