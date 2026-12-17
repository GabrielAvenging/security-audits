# Lido vaults-wrapper v1.1.0 (deep review)

**Status: No validated reportable finding in this review; source-only plus local Foundry unit tests; nothing submitted.**

- **Target:** https://github.com/lidofinance/vaults-wrapper
- **Commit:** tag `v1.1.0` = `e7c68c7168207f42969f484c3826c93d5cfb4567` (note: `main` HEAD `7209f220dade1376f3d66e52d96e160ebaed1393` has zero `src/` changes vs `v1.1.0`; delta from `v1.0.0` `5555a70d` adds `MellowStrategy` + `MellowStrategyFactory`)
- **Date:** 2026-12-17
- **Program:** [Immunefi Lido](https://immunefi.com/bug-bounty/lido/information/) (no KYC; PoC required; Primacy of Rules; local testing only; `vaults-wrapper` added to scope Dec 14, 2026)

## Scope

- Mainnet deployment addresses in `deployments/pool-factory-mainnet.json` match `docs.lido.fi/deployed-contracts`: DeFi Wrapper Factory `0x3f221b8E5bC098cC6C23611BEeacaeCfD77e1587` and Lido Earn Strategy Factory (`mellowStrategyFactory`) `0x8Fac09FD82F031D390B94622E2E4baBf16Fd2236`.
- Reviewed all 20 non-mock, non-interface production Solidity contracts in `src/` (5,006 lines): `MellowStrategy`, `MellowStrategyFactory`, `StrategyCallForwarder`, `StrategyCallForwarderRegistry`, `StvPool`, `StvStETHPool`, `WithdrawalQueue`, `GGVStrategy`, `Factory`, sub-factories, `Distributor`, `AllowList`, `FeaturePausable`, and `OssifiableProxy`.
- Prior audits noted in `SECURITY.md`: Ackee Blockchain (01-2026) and MixBytes (01-2026, 03-2026 MellowStrategyAdapter).
- Known issues on the program page were checked: LDO flash-loan Easy Track objection (May 30, 2026), Triggerable Withdrawals Gateway shared quota (Dec 12, 2026), and voluntary stVault disconnection fee for the final reporting period (Dec 12, 2026). No lead overlapped with them.

## Methodology

1. Scope, mainnet deployment address, and known-issues verification against the Immunefi program rules.
2. Line-by-line review of `v1.1.0` additions (`MellowStrategy`, `MellowStrategyFactory`, `StrategyCallForwarder`, `StrategyCallForwarderRegistry`), core pool accounting (`StvPool`, `StvStETHPool`), `WithdrawalQueue` finalization/claiming/checkpoints, `Factory` two-phase deployment and role wiring, `Distributor`, `GGVStrategy`, and `OssifiableProxy`.
3. Local Foundry unit tests (`forge 1.9.0`), no fork or RPC.

## Leads checked and ruled out

| Lead | Why it was ruled out |
|---|---|
| `Factory.sol:640-645` `ALLOW_LIST_MANAGER_ROLE` left on `Factory` when `allowListEnabled == false` | `Factory` has no external path to call allowlist methods on an existing pool, `ALLOW_LIST_ENABLED` is `immutable false` (role is inert), and `timelock` holds `DEFAULT_ADMIN_ROLE`. |
| `MellowStrategy.sol:216` `_pauseFeature(SUPPLY_FEATURE)` in constructor | Intentional defense-in-depth used across all implementation contracts so direct implementation calls are blocked while proxies initialize unpaused. |
| `StvPool.sol:216-228` `depositETH` when `totalAssets() == 0` | `_update` enforces `_checkNoBadDebt()` and `_checkNoUnassignedLiability()`; reaching `totalAssets() == 0` without reverting requires 100% vault wipeout or accrued fee >= totalValue, where `previewDeposit` visibly returns 0 and no existing user funds can be stolen or frozen. |
| `StvStETHPool.sol:794-807` permissionless `transferWithLiability` | Enforces `_stv >= calcStvToLockForStethShares(_stethShares)` and blocks `WITHDRAWAL_QUEUE`; recipient's own unlocked `stv` remains fully withdrawable/transferable and sender gifts net positive equity. |
| `StvStETHPool.sol:618` `previewForceRebalance` subtraction underflow | Zero underflows across realistic stVault parameters (`F=1000..9800`, `R=1500..9900`, share rate 1.22); only theoretically reachable at extreme boundary `F=9997, R=9998` with `1 wei` dust liability. |
| `MellowStrategy.sol:528-533` same-block exit IDs & call forwarder recovery | Same-timestamp merging in Mellow's `RedeemQueue` is explicitly documented and handled; `StrategyCallForwarder` uses deterministic CREATE2 salt with `(chainid, STRATEGY_ID, address(this), _user)` and atomic `initialize`; `safeTransferERC20` cannot bypass `StvStETHPool` reserve locks. |
| `WithdrawalQueue.sol:520-618, 980-1020` finalization/claim math & hints | Both `finalize` and `_calcClaimableEther` call the identical pure `_calcRequestAmounts` function (zero drift), `_claim` follows strict CEI, `_hint` bounds are validated independently, and leftover `maxStvToRebalance - totalStvRebalanced` is burned. |
| `GGVStrategy.sol:143` `supply` with `_wstethToMint == 0` | Already documented as a known unfixed issue in `test/integration/ggv.test.sol:357`, fixed in `MellowStrategy`, and `GGVStrategyFactory` is not deployed on mainnet. |

## Tests

| Suite | Command | Result |
|---|---|---|
| Local Foundry unit tests | `FOUNDRY_PROFILE=test forge test --no-match-path 'test/integration/*' --summary` | 61 suites: 582 passed, 0 failed, 102 skipped |

- Skipped tests: `MellowStrategyTest` (5 passed, 101 skipped) and `MellowSolvencyTest` (0 passed, 1 skipped) call `vm.skip(true)` when `block.chainid != 1 || block.number < 24307000` (require a mainnet fork for Mellow's external vault factory).
- `test/integration/*` suites require `--fork-url` and were not run.

## Result

**No payable finding** in the reviewed scope.

## Limits

- Local source-code review and offline unit tests only; no mainnet fork, on-chain, or RPC verification.
- External Mellow Vault / queue implementations and Lido core contracts (`VaultHub`, `Dashboard`, `LazyOracle`) were not audited as part of this review (Lido core v4.1.0 was reviewed separately in [lido-dec17](../lido-dec17/)).
- The local checkout and temporary files were deleted after the review.
