# Alchemix v3 (`alchemix-finance/v3`) — Deep Security Review

- **Date:** December 24, 2026
- **Repository:** `alchemix-finance/v3`
- **Commit pinned:** `f9532e07a70a42f2062e56a68426454febf7690a` (`Merge pull request #69 from alchemix-finance/bhGROeco_morphoV2Vault_usdc_base_strat`, Dec 15, 2026)
- **Bug bounty program:** Immunefi `alchemix-1` (linked from the repository `SECURITY.md`)
- **Review method:** Full local static read of the core accounting contracts (`AlchemistV3.sol`, `Transmuter.sol`, `AlchemistRouter.sol`, allocator/curator access control) + the project's own full Foundry suite on public RPC endpoints + the project's own fuzz tests rerun at 5,000 runs + the project's own stateful invariant suites at increased runs/depth + manual replay of every core-accounting failure.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified. The core-accounting test failures that did occur were traced to test-harness artifacts, a tolerance tighter than the project's own hardened invariant, or conservative rounding drift.

---

## Scope & Contracts Audited

1. `src/AlchemistV3.sol` (1,874 lines): `deposit`, `withdraw`, `mint`/`mintFrom`, `burn`, `repay`, `liquidate`/`batchLiquidate`, `selfLiquidate`, transmuter-only `redeem`, lazy per-account sync (`_sync`, `_computeUnrealizedAccount`), global earmarking (`_earmark`), Q128 earmark/redemption survival weights, collateral subtraction (`_subCollateralBalance`), bad-debt detection (`_isProtocolInBadDebt`).
2. `src/Transmuter.sol` (362 lines): `createRedemption`, `claimRedemption` (bad-debt scaling, partial redemption from Alchemist earmarked collateral, shortfall returned as synthetics), staking graph `queryGraph`, `pokeMatured`.
3. `src/router/AlchemistRouter.sol` (485 lines): batched deposit/borrow/repay/withdraw/self-liquidate/claim flows, position-owner checks, approval clearing, balance-delta accounting.
4. `src/AlchemistAllocator.sol`, `src/AlchemistCurator.sol`, `src/AlchemistStrategyClassifier.sol`: role checks (`"PD"` permission denials) and cap validation.
5. Strategy adapters were exercised through the project's own fork suites but were not the primary static-read target.

---

## Test Suite Results

### 1. Project's own full Foundry suite (`forge test --summary`)

Environment: Foundry 1.9.0, default profile (solc 0.8.28, via_ir), public Tenderly gateways for `MAINNET_RPC_URL`, `OPTIMISM_RPC_URL`, `ARBITRUM_RPC_URL`, `BASE_RPC_URL`. Default fuzz runs: 256.

**Result: 1,446 passed, 74 failed, 2 skipped (1,522 total).**

Core accounting suites:

| Suite | Result |
|---|---|
| `AlchemistV3.t.sol` | 162/162 passed |
| `AlchemistV3PerformanceFee.t.sol` | 11/11 passed |
| `AlchemistV3_6_decimals.t.sol` | 2/2 passed |
| `Transmuter.t.sol` | 46/46 passed |
| `router/AlchemistRouter.t.sol` | 68/68 passed |
| `AlchemistTokenVault.t.sol` / `AlchemistETHVault.t.sol` | 9/9 and 11/11 passed |
| `MYTStrategy.t.sol` | 18/18 passed |
| `ZeroXSwapVerifier.t.sol` | 13/13 passed |
| `IntegrationTest.t.sol` (mainnet fork) | 14/15 passed, 1 failed (see below) |
| `Invariants/HardenedInvariantsTest` | passed |
| `Invariants/FullSystemInvariantsTest` | passed in this run (seed-dependent, see below) |
| `Invariants/CrucibleTest` | 3/4 passed, 1 regression test failed (see below) |

Classification of the 74 failures:

| Count | Class | Explanation |
|---|---|---|
| 31 | Foundry 1.9 `expectRevert` string-encoding mismatch | `AlchemistAllocatorTest` (4), `AlchemistCuratorTest` (23), `AlchemistStrategyClassifierTest` (4). The call reverted with the expected string (`"PD"` or `"INVALID_ADDRESS"`, raw data starts with `0x08c379a0`), but Foundry 1.9 compares the expected string against the raw revert bytes including the `Error(string)` selector. The access-control checks themselves worked. |
| 19 | Foundry `UnexpectedRevert` where expected and actual selectors are identical | Strategy fuzz tests in BhGROeco (3), GauntletUSDCFrontier (3), KPKUSDCYield (3), Re7WETH (4), YearnOGUSDCV2 (3), AaveV3 ETH/OP WETH (2), EulerWETH (1). Reported as `UnexpectedRevert(0x44e1772c, 0x44e1772c)` (`RelativeCapExceeded()`), `0xf58f733a` (`SupplyCapExceeded()`), `0x426073f2` (`E_SupplyCapExceeded()`). The revert is a cap guard firing; the test expected a revert but the matcher rejected identical selectors/data. |
| 5 | Arbitrum fork could not be created | AaveV3 ARB USDC/WETH, Euler ARB USDC/WETH, Fluid ARB USDC suites failed in `setUp()`: `arbitrum.gateway.tenderly.co` returned HTTP 429. Other free Arbitrum endpoints had no archive state (`arb1.arbitrum.io` "missing trie node", publicnode "Archive requests require a personal token"). |
| 3 | SiUSD strategy fuzz | `SlippageTooHigh(x, x-1)`: slippage exceeded by one unit; reported through the same `UnexpectedRevert` matcher. |
| 2 | Strategy invariant campaigns | `GauntletUSDCFrontierInvariantTest` (`AbsoluteCapExceeded()`) and `AaveV3ETHWETHInvariantTest` (`SupplyCapExceeded()`) abort on cap-guard reverts because `fail_on_revert = true`. These are allocation caps enforcing correctly, not accounting breaks. |
| 6 | Deploy-script tests | `DeployWstETHEthereum`, `DeployWstETHL2`, `DeployYvWETH` (2): "unexpected curator adapter mapping" (mapping is `address(0)`); `DeployYvWETH` fork allocate: "strategy not registered"; `DeployIporLiquityETHCarry` fork deploy and `DeployV3Base` `test_grantBackFlow`: bare `EvmError: Revert`. These are deployment/configuration scripts, not protocol accounting. |
| 3 | StakeDAO WETH direct strategy | One manipulation precondition did not hold at the pinned block ("manipulation did not breach virtual-price floor"), one deallocate reverted with Curve's `"Not enough coins removed"` instead of the expected `CurveLpPriceBelowFloor`, and one fuzz test hit an empty revert. Strategy-level fork behavior. |
| 2 | YvWETH2 strategy | One `UnexpectedRevert` on an `Error(string)` revert, one arithmetic underflow in `test_yearnWeth2_liquidityAdapter_depositAndWithdraw` on the mainnet fork. |
| 1 | `IntegrationTest.testVulnerability_Repay_PrecisionLoss_LocksCollateral_FullTrigger` | Failed at its own precondition assertion "Earmark failed, no funds to redeem. Transmuter did not generate yield." The test mocks `queryGraph` to simulate yield; the mock did not produce an earmark, so the scenario never started. Not a reproduced vulnerability. |
| 1 | `CrucibleTest.test_Regression_BadDebtClaimLossCollateralDriftWithinTolerance` | Collateral drift beyond the regression tolerance (see triage below). |

Skips: 2 — `ERC4626RemoteStrategyTest` and `ERC4626RemoteInvariantTest`, both skipped by design unless `ERC4626_VAULT` and `ERC4626_RPC_URL` are set.

A run without any RPC variables gave 773 passed / 98 failed, and a run on non-archive public RPCs gave 1,012 passed / 132 failed, mostly fork setup failures ("pruned history unavailable", HTTP 403/429). The Tenderly run above is the most complete.

### 2. Fork tests

Suites whose files create forks (strategy, deploy-script, integration and MYT suites) on the public Tenderly gateways: **263 passed, 7 failed, 2 skipped**. Failures: the IntegrationTest precondition, 3 StakeDAO manipulation tests, and 3 deploy-script fork tests listed above. Mainnet, Optimism and Base forks worked; Arbitrum forks could not be created on a free endpoint (5 suites).

### 3. Fuzz at 5,000 runs (core accounting)

`AlchemistV3`, `AlchemistV3PerformanceFee`, `AlchemistV3_6_decimals`, `Transmuter`, `IntegrationTest`, `AlchemistTokenVault`, `AlchemistETHVault` with `FOUNDRY_FUZZ_RUNS=5000`: **255 passed, 1 failed** (the same IntegrationTest precondition). **34 fuzz tests x 5,000 = 170,000 fuzz runs passed**, covering deposits, withdrawals, mints, `mintFrom` allowances, burns, repays, liquidation guards, ownership transfer, collateralization parameter bounds, and Transmuter redemption creation/claims/fees.

### 4. Stateful invariant suites (64 runs x depth 128 = 8,192 calls each)

- `HardenedInvariantsTest`: passed, 0 reverts.
- `CrucibleTest`: invariant campaign passed (11/11 invariants, 0 reverts); the separate regression unit test failed (below).
- `FullSystemInvariantsTest`: passed with the default `fail_on_revert = true` on some seeds; on seed 6 it failed with `IllegalState()` from `Transmuter.claimRedemption -> AlchemistV3.redeem`. With `fail_on_revert = false` it failed `invariantConsistentDebtAndEarmark` with a drift of 5,992,648 against a tolerance of 100.
- Most strategy invariant campaigns passed (BhGROeco, EulerUSDC, FluidUSDCBase, EtherfiEETH, YearnOGUSDCV2, YearnUSDCHorizon, YvWETH2, SteakhouseUSDC, IporLiquityETHCarry, YvWETH, Re7ETHMidas, KPKUSDCYield, MorphoSavUSDUSDC, Re7WETH, SFraxETH).

---

## Triage of Core-Accounting Failures

**Crucible collateral drift.** Replaying `test_Regression_BadDebtClaimLossCollateralDriftWithinTolerance` and summing every account after a full sync: sum of account collateral = 6,840,398,096,561,761,346,234,772,163 shares; `getTotalDeposited()` = 6,840,398,113,672,034,702,428,429,584 shares, equal to the Alchemist's actual MYT balance. The accounts together are credited 17,110,273,356,193,657,421 shares (about 17.1e18) **less** than the contract holds, i.e. about 2.5 parts per billion of deposits. The direction is conservative: the protocol holds at least what it accounts to users, so no user can withdraw more than backing. Sum of account debt exceeded `totalDebt` by 1 wei. The regression tolerance is `totalDeposited / 1e9`. Not exploitable; killed at the impact gate.

**FullSystem `IllegalState` on claim.** Replaying the 13-call sequence: before the failing claim, `alToken.totalSupply()` was 10,357,644,893,515,471,832,635,000 while `totalSyntheticsIssued()` was 9,916,019,205,749,853,301,540,372. The `InvariantBaseTest._stake` helper mints alTokens directly to the staker (`alToken.mint(onBehalf, amount)`; the test senders are whitelisted minters), which creates synthetics that no Alchemist debt backs. The surplus (about 4.42e23) is on the order of the 4.41e23 stake minted earlier in the sequence. `CrucibleTest` explicitly avoids this ("no direct alToken.mint!") and stakes only borrowed tokens, and its campaign passed. The revert persisted on retry after rolling forward, but the state depends on unbacked synthetics that an unprivileged user cannot mint. Treated as a harness artifact; killed at the realistic-trigger gate.

**FullSystem debt/earmark drift of 5,992,648 vs tolerance 100.** The project's own `HardenedInvariantsTest` documents that mixed Q128 ceil/floor rounding produces this drift ("A replayed 8-step counterexample reached ~8.15e15 debt drift") and uses a floor tolerance of 5e12. 5,992,648 is far below that documented bound, and the drift is wei-scale relative to debts of about 1e25. Killed as rounding within the project's documented tolerance.

---

## Static Read Notes

- `withdraw` clamps an account's stored collateral to `_mytSharesDeposited` and checks locked collateral against debt before transfer, then revalidates collateralization.
- `burn` only repays unearmarked debt and enforces `BurnLimitExceeded` so transmuter positions stay fulfillable; `burn`/`repay` and `mint` block same-block round trips.
- `repay` pays earmarked debt first and charges the protocol fee only on the earmarked portion; fees are bounded by account collateral.
- `redeem` is transmuter-only, clamps to live earmarked debt, and reverts `IllegalState` if the applied Q128 survival ratio redeems materially less than requested (guard margin 5,256,001).
- `claimRedemption` rounds the bad-debt ratio up, caps distribution by available shares, returns shortfall as synthetics, and only the position owner can claim.
- Router checks `ownerOf(tokenId) == msg.sender` for existing positions, clears approvals, and uses balance deltas for refunds.
- Allocator and curator privileged functions enforce admin/operator roles.

---

## Security Conclusions

- No payable vulnerability was found in the Alchemix v3 core accounting, Transmuter, or router.
- The full own-suite run is not 100% green in this environment: 31 failures are Foundry 1.9 revert-expectation encoding mismatches, 5 are Arbitrum fork setup failures on free RPCs, and the rest are strategy, deploy-script and harness/tolerance issues described above. All core suites (`AlchemistV3`, `Transmuter`, `AlchemistRouter`) passed.
- All temporary clones, logs and diagnostic contracts were deleted from `/tmp` after verification.
