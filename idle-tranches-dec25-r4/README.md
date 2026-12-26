# Idle Tranches / Pareto Credit Vaults (`Idle-Labs/idle-tranches`) — Deep Security Review

- **Date:** December 25, 2026
- **Repository:** `Idle-Labs/idle-tranches`
- **Commit pinned:** `cd1f1eee5cd7350a571f775e94d1bc70f67acba9` (`NEW: update Ethereum implied price oracle for PR #112 credit vaults`, Dec 15, 2026)
- **Bug bounty program:** Immunefi `pareto` (Pareto / Idle Labs, up to $50,000, no KYC)
- **Review method:** Static read of `IdleCreditVaultWriteOffEscrow.sol`, `IdleCreditVaultImpliedPrice.sol`, `IdleCDOCreditVault.sol`, and `IdleCDOEpochQueue.sol` + upstream Foundry mainnet/Optimism fork tests (`IdleCreditVaultWriteOffEscrow`, `DefaultDistributor`, `HypernativeBatchPauser`, `IdleCreditVaultFactory`, `IdleCDOEpochQueue`) + custom stateful invariant suite (256 runs, 7,680 calls, 0 reverts) and fuzz suite (2,000 runs) on `IdleCreditVaultWriteOffEscrow`.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

---

## Scope & Contracts Audited

| Contract | Role |
|---|---|
| `contracts/IdleCreditVaultWriteOffEscrow.sol` | Trustless lender-to-buyer/borrower write-off escrow with exit fee and `pendingUnderlyings` aggregate tracking |
| `contracts/IdleCreditVaultImpliedPrice.sol` | Implied price oracle for Pareto credit vaults |
| `contracts/IdleCDOCreditVault.sol`, `IdleCDOEpochQueue.sol` | Epoch-based credit vault CDO and withdrawal queue |

## Verification Summary

- **Upstream Foundry fork & unit suites (via `https://eth.drpc.org` and `https://mainnet.optimism.io`):**
  - `TestIdleCreditVaultWriteOffEscrow`: **16/16 passed** (Ethereum mainnet fork).
  - `TestDefaultDistributor`: **4/4 passed** (including `testClaim` at 1,000 fuzz runs).
  - `TestHypernativeBatchPauser`: **5/5 passed** (Optimism mainnet fork).
  - `IdleCreditVaultFactoryTest`: **55/55 Ethereum fork tests passed** (3 additional tests require Base/Arbitrum RPC env vars).
  - `TestIdleCDOEpochQueue`: **33/38 passed** (5 historical block-20933865 fork tests reverted).
- **Custom stateful invariant & fuzz suite (`IdleAuditInvariantTest`):**
  - `invariant_escrowAccountingExact`: **256 runs / 7,680 calls / 0 reverts** — verified `tranche.balanceOf(escrow) == sum(requests.tranches)`, `pendingUnderlyings == sum(requests.underlyings)`, and `underlying.balanceOf(escrow) == 0`.
  - `testFuzz_feeAndFulfillConservation`: **2,000 runs passed** — verified exact underlying conservation (`lender + feeReceiver == paid`) across all valid exit fees up to `MAX_EXIT_FEE` (1%).

## Leads Evaluated & Ruled Out

1. **Legacy request `pendingUnderlyings` underflow:** Both `deleteWriteOffRequest` and `fullfillWriteOffRequest` safely clamp subtraction (`pendingUnderlyings >= currentRequest.underlyings ? currentRequest.underlyings : pendingUnderlyings`), preventing DoS on pre-upgrade requests.
2. **Reentrancy on escrow fulfillment/deletion:** All three mutating flows are `nonReentrant` and delete `userRequests[_user]` before external token transfers.
