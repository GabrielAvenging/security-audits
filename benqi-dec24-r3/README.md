# BENQI Liquid Staking (`sAVAX` / `BENQI-Smart-Contracts`) — Deep Security Review

- **Date:** December 24, 2026
- **Repository:** `Benqi-fi/BENQI-Smart-Contracts`
- **Commit pinned:** `e0cfd244726719dfe027c9740878d64d1cad98f2`
- **Bug bounty program:** Immunefi `benqi` (max payout **$500,000**, no KYC, no submission fee)
- **Review method:** Full local static audit of `sAVAX/` contracts + custom Foundry fuzz (15,000 runs) + stateful handler-based invariant suite (256 runs x 30 depth = 7,680 calls) + live Avalanche C-Chain read-only fork test against deployed `sAVAX` proxy (`0x2b2C81e08f1Af8835a78Bb2A90AE924ACE0eA4bE`).
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

---

## Project's Own Test Suite Status

- `Benqi-fi/BENQI-Smart-Contracts` is a **contracts-only repository** (no `package.json`, no `hardhat.config`, no `foundry.toml`, and no `test/` directory). There is no upstream test suite in the repository; all verification was performed via custom Foundry fuzz, stateful invariant, and live Avalanche C-Chain fork suites compiled with **Solc 0.6.12** (optimizer enabled, 200 runs).

---

## Scope & Contracts Audited

1. `sAVAX/StakedAvax.sol` (824 lines): proxy initialization (`constructor() initializer {}`, `initialize`), `submit`, `requestUnlock`, `cancelUnlockRequest`, `cancelPendingUnlockRequests`, `redeem`, `redeemOverdueShares`, `accrueRewards`, `deposit`, `withdraw`, binary-search historical exchange-rate lookup (`_getExchangeRateByUnlockTimestamp`), expired-entry pruning (`_dropExpiredExchangeRateEntries`), and granular role-based access control (`ROLE_ACCRUE_REWARDS`, `ROLE_DEPOSIT`, `ROLE_WITHDRAW`, `ROLE_SET_TOTAL_POOLED_AVAX_CAP`, `ROLE_PAUSE`).
2. `sAVAX/StakedAvaxStorage.sol` (70 lines) & `sAVAX/IStakedAvax.sol`.

---

## Fuzz, Stateful Invariant & Avalanche C-Chain Fork Verification

### 1. Custom Foundry Fuzz Suite (15,000 Runs)
- `testFuzz_submitUnlockRedeem_exchangeRateAndSolvency(uint88,uint88,uint80)` — **PASS (5,000 runs)**: multi-user `submit`, validator `deposit` + `accrueRewards`, `requestUnlock`, and post-cooldown `redeem`, confirming monotonic exchange rate and AVAX solvency.
- `testFuzz_cancelUnlock_shareConservation(uint88,uint8,uint8)` — **PASS (5,000 runs)**: multi-request `requestUnlock`, arbitrary-index `cancelUnlockRequest` swap-and-pop removal, and `cancelPendingUnlockRequests`, confirming exact share restoration and zero orphaned entries.
- `testFuzz_rolesPauseAndReinit_reverts(address,uint256)` — **PASS (5,000 runs)**: unauthorized re-initialization, `accrueRewards`, `pause`, and `setTotalPooledAvaxCap` all revert.

### 2. Custom Foundry Stateful Handler-Based Invariant Suite (256 Runs x 30 Depth = 7,680 Calls)
- Handler randomly interleaved `submit`, `requestUnlock`, `cancelUnlock`, `warpAndRedeem`, and `accrue` across 3 actors — **0 reverts**.
- `invariant_totalSupplyConservation` — **PASS**: `totalSupply() == sum(actor sAVAX) + balanceOf(address(sAvax))`.
- `invariant_exchangeRateNeverDrops` — **PASS**: `getPooledAvaxByShares(1e18)` never drops below high-water mark (within 2 wei rounding).
- `invariant_contractAvaxCoversPooled` — **PASS**: `address(sAvax).balance >= totalPooledAvax()`.

### 3. Live Avalanche C-Chain Read-Only Fork Test
- Forked Avalanche C-Chain via public read-only RPC (`https://api.avax.network/ext/bc/C/rpc`) against deployed `sAVAX` proxy `0x2b2C81e08f1Af8835a78Bb2A90AE924ACE0eA4bE` (live implementation `0x97F85201c422Fb5A4f229279B95FeB5057666c82`, live rate `~1.3010 AVAX/sAVAX`):
  - `testFork_liveSavax_submitAndRequestUnlock` — **PASS (1/1)**: verified live `submit`, `requestUnlock`, share accounting, and exchange-rate stability.
  - *Fork observation:* The live proxy runs an upgraded implementation that burns shares immediately on `requestUnlock` (emitting `WithdrawalRequested` + `UnlockRequested`) and no longer exposes `cancelUnlockRequest`.

---

## Security Conclusions

- Implementation contract is locked against initialization via `constructor() initializer {}`.
- Granular OpenZeppelin `AccessControlUpgradeable` roles isolate reward accrual, cap updates, deposits/withdrawals, and pausing.
- Binary-search historical exchange-rate lookup prevents capturing post-unlock rewards during the cooldown window.
- All temporary clones and test artifacts were deleted from `/tmp` after verification.