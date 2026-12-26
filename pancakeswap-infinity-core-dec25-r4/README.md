# PancakeSwap Infinity Core (`pancakeswap/infinity-core`) — Deep Security Review

- **Date:** December 25, 2026
- **Repository:** `pancakeswap/infinity-core`
- **Commit pinned:** `3c5ef1be1f71442d8bc60cc6fd11f9c677b714df` (`chore: arc mainnet config update (#267)`, Oct 1, 2026)
- **Bug bounty program:** Immunefi `pancakeswap` (PancakeSwap, up to $1,000,000, no KYC)
- **Review method:** Static read of singleton `Vault.sol`, transient deficit accounting (`AppDeficit.sol`), `SettlementGuard.sol`, `VaultReserve.sol`, and `ProtocolFees.sol` + full upstream Foundry test suite + high-depth `VaultInvariant` (512 runs, 25,600 calls) and `VaultAppDeficitTest` fuzzing (2,000 runs) + live BSC mainnet fork verification against deployed Vault (`0x238a358808379702088667322f80aC48bAd5e6c4`).
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

---

## Scope & Contracts Audited

| Contract | Role |
|---|---|
| `src/Vault.sol` | Singleton ERC-6909 + transient-lock flash-accounting vault across CL and Bin pool managers |
| `src/libraries/AppDeficit.sol` | EIP-1153 transient storage tracker for mid-lock per-app reserve deficits |
| `src/libraries/SettlementGuard.sol`, `VaultReserve.sol` | Transient locker, unsettled delta count, and sync/settle reserve tracking |
| `src/ProtocolFees.sol` | Staticcall fee controller lookup (32-byte gas-griefing guard) and protocol fee accrual/collection |

## Verification Summary

- **Upstream Foundry suite:** **856/858 passed** (the 2 failures are `TickMathTestTest` `vm.ffi` calls to `npx ts-node` failing under Node 24 without `typescript` installed; 0 Solidity logic failures).
- **High-depth invariant & fuzz suites:**
  - `VaultInvariant`: **512 runs / 25,600 calls** — all 6 invariants (`LockDataLengthZero`, `Locker`, `TokenBalanceInVaultGeMinted`, `TokenbalanceInVaultGeReserveOfPoolManagerPlusSurplusToken`, `TotalFeeCollected`, `TotalMintedCurrency`) passed.
  - `VaultAppDeficitTest`: **8/8 passed** including `testFuzzOverdrawRepayRoundTrip` at **2,000 runs**.
  - `VaultReentrancyTest`: **4/4 passed**.
- **BSC mainnet fork check (`https://bsc-dataseed.binance.org`):** **1/1 passed** — verified live `Vault` (`0x238a358808379702088667322f80aC48bAd5e6c4`) has `CLPoolManager` and `BinPoolManager` registered with `getLocker() == address(0)` and `getUnsettledDeltasCount() == 0`.

## Leads Evaluated & Ruled Out

1. **Transient reserve deficit escape across lock boundary:** `lock()` enforces both `SettlementGuard.getUnsettledDeltasCount() == 0` and `AppDeficit.count() == 0` before clearing the locker; `AppDeficit.add` uses checked addition so deficit accumulation cannot wrap.
2. **Fee collection between `sync()` and `settle()`:** `collectFee` checks `!currency.isNative() && syncedCurrency == currency` and reverts with `FeeCurrencySynced()`, blocking balance-delta manipulation.
3. **Return-data bomb from `protocolFeeController`:** `ProtocolFees._fetchProtocolFee` copies only 32 bytes via `staticcall(..., 0, 32)` and requires `returndatasize() == 32`.
