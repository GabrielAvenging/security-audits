# Stader ETHx (`stader-labs/ethx`) — Deep Security Review

- **Date:** December 25, 2026
- **Repository:** `stader-labs/ethx`
- **Commit pinned:** `9d4a9211431d6c0cdf014bd64d3718cba4ce96ab` (`cache non-terminal keys (#263)`, Dec 18, 2025; pushed Dec 2, 2026)
- **Bug bounty program:** Immunefi `staderforeth` (Stader for ETH, up to $1,000,000, no KYC)
- **Review method:** Static read of core liquid-staking and withdrawal accounting (`ETHx.sol`, `StaderStakePoolsManager.sol`, `UserWithdrawalManager.sol`, `StaderOracle.sol`) + upstream Foundry test suite + custom stateful invariant suite (256 runs, 7,680 calls, 0 reverts) + fuzz suite (2,000 runs) + live Ethereum mainnet fork check against deployed `StaderStakePoolsManager` (`0xcf5EA1b38380f6aF39068375516Daf40Ed70D299`).
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

---

## Scope & Contracts Audited

| Contract | Lines | Role |
|---|---|---|
| `contracts/ETHx.sol` | 88 | Upgradeable ERC-20 liquid staking token with role-gated `mint`/`burnFrom` and `Pausable` |
| `contracts/StaderStakePoolsManager.sol` | 343 | ETH staking entrypoint, share conversion, pool allocation, and withdrawal ETH transfer |
| `contracts/UserWithdrawalManager.sol` | 254 | FIFO withdrawal queue, capped-rate batch finalization, ETHx burn, and `claim` |
| `contracts/StaderOracle.sol` | 826 | Exchange-rate oracle, safe-mode guard, and consensus reporting |

## Verification Summary

- **Upstream Foundry suite:** **137/137 non-legacy tests passed** (`forge test --no-match-test "^testFail"`; the 22 skipped tests use Foundry's removed legacy `testFail*` prefix).
- **Custom stateful invariant & fuzz suite (`StaderAuditInvariantTest`):**
  - `invariant_withdrawalQueueAccounting`: **256 runs / 7,680 calls / 0 reverts** across `deposit`, `requestWithdraw`, `finalize`, and `claim` — verified `ethRequestedForWithdraw == sum(pending ethExpected)`, `ETHx.balanceOf(uwm) == sum(pending ethXAmount)`, and `uwm.balance >= sum(finalized unclaimed ethFinalized)`.
  - `testFuzz_depositWithdrawFinalizeClaim`: **2,000 runs passed**.
- **Mainnet fork check (`StaderMainnetForkCheck` via `https://eth.drpc.org`):** **1/1 passed** — verified live `getExchangeRate() > 1e18` and `previewDeposit(1 ether)` bounds on `0xcf5EA1b38380f6aF39068375516Daf40Ed70D299`.

## Leads Evaluated & Ruled Out

1. **Exchange-rate slashing arbitrage in withdrawal queue:** `finalizeUserWithdrawalRequest` caps payout at `Math.min(requiredEth, (lockedEthX * exchangeRate) / ethxDecimals)`, ensuring users cannot extract pre-slashing ETH rates if the exchange rate drops before finalization.
2. **Reentrancy on `claim`:** Protected by `nonReentrant` and CEI (`deleteRequestId` executes before `sendValue`).
3. **Finalization during oracle safe mode or unhealthy vault:** Blocked by explicit `safeMode()` and `isVaultHealthy()` checks.
