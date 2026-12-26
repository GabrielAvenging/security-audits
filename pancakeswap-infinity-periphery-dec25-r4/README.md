# PancakeSwap Infinity Periphery (`pancakeswap/infinity-periphery`) — Deep Security Review

- **Date:** December 25, 2026
- **Repository:** `pancakeswap/infinity-periphery`
- **Commit pinned:** `2177fa811d0b1ef63d82cd569cb1a89379ddcbea` (`feat: add CLReservesLens for Infinity CL pool TVL (#101)`, Dec 4, 2026)
- **Bug bounty program:** Immunefi `pancakeswap` (PancakeSwap, up to $1,000,000, no KYC)
- **Review method:** Static read of `DeltaResolver.sol`, `ReentrancyLock.sol`, `BaseActionsRouter.sol`, and the newly added `CLReservesLens.sol` + full upstream Foundry suite (554/554 passed) + all 114 fuzz tests across 17 suites rerun at 500 runs each (57,000 fuzz runs) + live BSC mainnet fork verification against deployed `CLPositionManager` (`0x55f4c8abA71A1e923edC303eb4fEfF14608cC226`).
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

---

## Scope & Contracts Audited

| Contract | Role |
|---|---|
| `src/base/DeltaResolver.sol` | Sync/settle/take vault delta settlement, `OPEN_DELTA`/`CONTRACT_BALANCE` mapping, and wrap/unwrap bounds |
| `src/base/ReentrancyLock.sol` | EIP-1153 transient reentrancy guard storing `msg.sender` as active locker |
| `src/base/BaseActionsRouter.sol` | Action-batch dispatcher for position manager and router operations |
| `src/pool-cl/lens/CLReservesLens.sol` | Paginated CL pool TVL & populated-tick bitmap reader (PR #101) |

## Verification Summary

- **Upstream Foundry suite (`--no-match-path "test/gas/*"`):** **554/554 passed (0 failed)**.
- **High-depth fuzz rerun (`--match-test "test_fuzz|testFuzz" --fuzz-runs 500`):** **114/114 fuzz tests passed across 17 suites (57,000 total fuzz runs)** covering `CalldataDecoderTest`, `BinCalldataDecoderTest`, `CLCalldataDecoderTest`, `CLReservesLensTest`, `TickLensTest`, `UnorderedNonceTest`, `ERC721PermitTest`, `ERC721PermitForAllTest`, `PositionInfoLibraryTest`, `PositionManagerTest`, `ExecuteTest`, `FeeCollectionTest`, `NativeTokenTest`, and `PermitTest`.
- **BSC mainnet fork check (`https://bsc-dataseed.binance.org`):** **1/1 passed** — verified live `CLPositionManager` (`0x55f4c8abA71A1e923edC303eb4fEfF14608cC226`) references canonical `Vault` and `CLPoolManager` with active minted positions (`nextTokenId() > 1`).

## Leads Evaluated & Ruled Out

1. **Delta sign confusion in `DeltaResolver`:** `_getFullDebt` reverts on `_amount > 0` (`DeltaNotNegative`) and `_getFullCredit` reverts on `_amount < 0` (`DeltaNotPositive`), preventing sign-flip abuse in `OPEN_DELTA` settlement/take paths.
2. **Wrap/unwrap balance overdraw:** `_mapWrapUnwrapAmount` explicitly checks `if (amount > balance) revert InsufficientBalance()`.
3. **Transient reentrancy across multicall/actions:** `ReentrancyLock` uses EIP-1153 `tstore`/`tload` and reverts with `ContractLocked()` if `_getLocker() != address(0)`.
