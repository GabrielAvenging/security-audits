# OlympusDAO Bond Protocol (`bond-contracts`) — Security Review

- **Date:** December 24, 2026
- **Repository:** `OlympusDAO/bond-contracts`
- **Commit pinned:** `eebeef2ef6100ec13556c6a003139932ea724cfe`
- **Bug bounty program:** Immunefi `olympus` (max payout **$3,333,333**, no KYC, no submission fee; distinct repository from `olympus-v3`)
- **Review method:** Local static source audit + full Solc 0.8.15 Foundry compilation + custom 3,000-run Foundry fuzz test suite (no live-network interaction).
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

---

## Scope & Files Audited

1. `src/LimitOrders.sol` (most recent feature addition, commit `9505c18`):
   - EIP-712 order hashing (`getDigest`), signature validation (`_validateOrder`), and order status state machine (`orderStatus[digest]`).
   - `executeOrder` / `executeOrders` keeper execution path (`requiresAuth`), partial-fill `maxAccepted` clamping and `minAmountOut` price scaling, fee collection (`fee_ <= order_.maxFee`), and token approval/transfer flow.
   - `cancelOrder` and `reinstateOrder` caller authentication (`msg.sender == order_.user`).
2. `src/bases/BondBaseTeller.sol`:
   - `purchase`, `redeem`, fee accounting, and callback/reentrancy protections.
3. `src/bases/BondBaseSDA.sol` (sequential Dutch auction pricing & decay updates).

---

## Build & Fuzz Verification

- Compiled all 38 repository Solidity contracts cleanly with **Solc 0.8.15** (`forge build`, 0 errors).
- Authored and ran `BondAuditFuzzTest` at **1,000 fuzz runs per test (3,000 total fuzz runs)**:
  - `testFuzz_executeOrder_noReplayAndFeeBound(uint96,uint96)` — **PASS (1,000 runs)**: verified exact quote-token split between keeper fee and teller purchase amount and confirmed replay of an executed order digest always reverts.
  - `testFuzz_executeOrder_unauthorizedReverts(address,uint96)` — **PASS (1,000 runs)**: verified arbitrary non-authorized callers cannot execute signed orders (`requiresAuth` enforced).
  - `testFuzz_cancelOrder_blocksExecution(uint96)` — **PASS (1,000 runs)**: verified user-cancelled orders cannot subsequently be executed.
- All temporary clones and test artifacts were deleted from `/tmp` after verification.

---

## Security Observations & Notes

- **Replay & malleability protection:** `orderStatus` is keyed by the EIP-712 `digest` (not raw signature bytes) and transitions to `Status.Executed` prior to external token transfers and teller calls (Checks-Effects-Interactions).
- **Partial-fill fee semantics (informational, non-payable):** When `amount > maxAccepted`, `_executeOrder` clamps the purchase amount to `maxAccepted` and scales `minAmountOut` proportionally, while collecting `fee_` up to the user-signed `order_.maxFee`. Because `executeOrder` is gated by `requiresAuth` (trusted protocol executors) and bounded by the signer's explicit `maxFee`, this is an expected design constraint rather than an exploitable vulnerability.
