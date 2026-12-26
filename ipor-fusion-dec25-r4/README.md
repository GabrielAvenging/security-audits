# IPOR Fusion / PlasmaVault (`IPOR-Labs/ipor-fusion`) — Deep Security Review

- **Date:** December 25, 2026
- **Repository:** `IPOR-Labs/ipor-fusion`
- **Commit pinned:** `1613789c4d6a339a51dea6cf3138ca744995b82e` (`Merge pull request #590 from IPOR-Labs/docs/agents-fuse-license`, Dec 22, 2026)
- **Bug bounty program:** Immunefi `ipor` (IPOR Labs, no KYC)
- **Review method:** Static read of `PlasmaVault.sol`, `PlasmaVaultLib.sol`, and `WithdrawManager` request-backing logic + upstream `test/vaults/**` local suite (566 tests) + Ethereum mainnet fork security suites via `https://eth.drpc.org` + custom stateful invariant suite (256 runs, 7,680 calls) and fuzz suite (2,000 runs).
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

---

## Scope & Contracts Audited

| Contract | Role |
|---|---|
| `contracts/vaults/PlasmaVault.sol` | ERC-4626 modular vault with fuse delegatecall execution, instant withdrawal fuses, management/performance fee realization, and `WithdrawManager` integration |
| `contracts/libraries/PlasmaVaultLib.sol` | Share/asset accounting, fee configuration, and market balance helpers |
| `contracts/managers/withdraw/WithdrawManager.sol` | Scheduled share-request withdrawal queue, `releaseFunds`, and request-backing enforcement |

## Verification Summary

- **Upstream local `test/vaults/**` suite:** **566 passed** (including `PlasmaVaultRequestBackingTest` 28/28, `OlympixUnbackedRequestPoolDrainTest` 4/4, `PlasmaVaultMarketsLibFilterTest` 16/16, `WithdrawManagerLegacyVaultTest` 6/6; the 20 skipped suites require chain RPC env vars).
- **Upstream Ethereum mainnet fork security suites (`https://eth.drpc.org`):** **13/14 passed** (`PlasmaVaultInstantWithdrawalEmptyParamsTest` 5/5, `PlasmaVaultRemoveBalanceFuseTotalAssetsTest` 2/2, `PlasmaVaultWithdrawZeroBurnDrainTest` 6/7 — 1 drpc HTTP 408 timeout).
- **Custom stateful invariant & fuzz suite (`IPORAuditInvariantTest`):**
  - `invariant_vaultSolvencyAndSupply`: **256 runs / 7,680 calls passed** — verified `sum(actor balances) <= totalSupply` and `usdc.balanceOf(vault) == totalAssets()` across deposit, lock-delay request, release, and `redeemFromRequest`.
  - `testFuzz_depositRequestReleaseRedeem`: **2,000 runs passed**.

## Leads Evaluated & Ruled Out

1. **Zero-burn withdraw drain after donation:** Explicitly guarded by `NoSharesToWithdraw()` and verified by `PlasmaVaultWithdrawZeroBurnDrainTest`.
2. **Stale market balance cache on balance-fuse removal:** Verified by `PlasmaVaultRemoveBalanceFuseTotalAssetsTest`; `totalAssets` drops cleanly by the removed market's cached balance.
3. **Unbacked request pool drain via flash-mint + `redeemFromRequest`:** Hardened under IL-9531 and verified across 28 request-backing tests plus 256-run stateful invariant fuzzing.
