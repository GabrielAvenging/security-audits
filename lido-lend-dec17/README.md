# Lido Lend core, markets, and IRM (deep review)

**Status: No validated reportable finding in this review; source-only plus local Foundry tests; nothing submitted.**

- **Targets:** https://github.com/lidofinance/lend-markets, https://github.com/lidofinance/lend, https://github.com/lidofinance/lend-irm
- **Commits (deployed source):** lend-markets `f756655d713d28ac69465515c405de2294420a5e`; lend `422d589f9d098124249b54b55306884165833207`; lend-irm `566d31f7dfdf83d07a6593f641f7474c263a7f89`
- **Date:** 2026-12-17
- **Program:** [Immunefi Lido Lend](https://immunefi.com/bug-bounty/lido-lend/information/) (no KYC; PoC required; Primacy of Rules; local testing only)

## Scope

- The commits are the ones pinned in lend-markets' own deployed-source verification config (`deployed/mainnet/diffyscan/protocol.yaml`). lend-markets has no release tags.
- The `src/` trees of lend `422d589f` and lend-irm `566d31f7` are identical to tags `v1.0.0` and `v1.0.1` (`git diff --quiet` exit 0).
- Per the public deployed-contracts page, the WETH/wstETH market was not activated yet, and the Exit Books were deployed but not used by any market.
- Known issues: the Lido Lend audits (Cyfrin, MixBytes), the Morpho Blue / IRM / Bundler3 audits, the Morpho Blue whitepaper, behavior the repo docs or tests describe as intended, and the repos' issue trackers.

## Methodology

1. Scope and known-issue check against the Immunefi program rules.
2. Review of the Lido additions on top of the Morpho Blue fork: core controller hooks, transient hook lock, `settle`, and owner-only market creation; `LidoLendMarketController` hook handlers; `CollateralActivationLib`; `SettlementQueueLib` and its max-heap risk key; `GuardianSignals`; `LidoLendERC4626` (deposit, withdraw, settle, fallback exit); Bundler3 adapters; Exit Books; `IrmRouter` and `AdaptiveCurveIrm`.
3. Each lead checked against the specs in `lend-markets/docs/specs` and the mainnet market config.
4. Local Foundry tests, no fork or RPC.

## Leads checked and ruled out

| Lead | Why it was ruled out |
|---|---|
| A third party supplies collateral on a borrower's behalf to delay activation or extend the activating lock | Documented (a top-up "may postpone activation"; stranger-dust note in the market-controller spec). Resetting the timer means gifting at least `min_activation_amount` (10 wstETH) to the victim each time, and the mainnet `activating_lock_duration` is 0, so there is no withdrawal lock to extend. |
| `settle` has no health check and no bonus | Designed lender-exit path. Seizure is priced at the oracle with debt rounded down and the supply burn rounded up. A personal slice needs the borrower's opt-in; a root slice is limited to the queue root and to the supplier's supply above free liquidity; a bad-debt root blocks all settlement. |
| Stale settlement-queue ordering | The risk key (borrow shares / collateral) changes only through hooked core calls that resync it, and the order does not depend on price or interest because all positions share one market. |
| Reentry into the core from a controller hook | Transient `_hookInProgress` lock in the core; the controller only accepts calls from the core for its own market id. |
| ERC-4626 share inflation or donation | `totalAssets` counts only vault-managed core supply shares, zero-share mints revert, and Morpho supply shares cannot be inflated by donation. |
| Vault settle / fallback-exit rounding | Budget rounded down, partial burns rounded up, managed shares reduced by the exact core shares burned, allowance spent for non-owner callers. |
| `LidoLendVaultAdapter` takes an arbitrary vault | The owner is always the bundle initiator, and the vault only pulls the initiator's shares through allowance. |
| Permissionless `GuardianSignals.prune` / `syncQuorumFrontier` | Prune only drops signals from removed guardians and latches a ban only when the remaining flags already meet quorum. Heartbeat, flag, and suspect need a guardian or its delegate; heartbeats are blockhash-checked and cannot regress. |
| IRM rate manipulation | `AdaptiveCurveIrm.borrowRate` is router-only, the router's `borrowRate` is core-only, and configuration is manager-only. |
| Exit Book filled with flash-supplied liquidity | The filler earns the fee the lender chose, by design; no market uses Exit Books yet. |
| Borrow-share-rate guard blocking repay or settle | Reverts only on a transition across `MAX_BORROW_SHARE_RATE`; an intended anti-inflation guard with tests. |

## Tests

Fuzz and invariant runs were reduced to 256 / 64 (`FOUNDRY_FUZZ_RUNS=256 FOUNDRY_INVARIANT_RUNS=64`) to limit CPU.

| Repo | Command | Result |
|---|---|---|
| lend (`v1.0.0`, same `src/` as deployed) | `forge test` (forge 1.9.0) | 238 passed, 0 failed |
| lend-irm (`v1.0.1`, same `src/` as deployed) | `forge test` (forge 1.9.0) | 146 passed, 0 failed |
| lend-markets `f756655d` | `forge test --no-match-path 'test/{fork,acceptance}/**'` (forge 1.9.0) | 1208 passed, 19 failed, 12 skipped |

- 15 of the 19 failures are same-transaction inflow-reversal tests that depend on transient storage (`CollateralActivationLib.t.sol`, `ForcedSeizureActivationInflow.t.sol`). The repo pins forge v1.7.1 (`.foundryref`); rerun with forge v1.7.1, they all pass. This is a toolchain difference, not a contract bug.
- The other 4 are `setUp()` failures (`vm.getCode` finds no Bundler3 artifact) in the bundler-flow suites under both forge versions, so those suites did not run.
- `test/fork/**` and `test/acceptance/**` were skipped because they need an RPC or a deployed registry.

## Result

**No payable finding.** Every lead was documented or intended behavior, needed a privileged role, or had no impact under the deployed configuration.

## Limits

- Deep review of the on-chain Lido additions, not a full audit of the Morpho Blue base code.
- The guardian daemon (TypeScript) and the website were not reviewed.
- Fork, acceptance, and 4 bundler-flow suites did not run; no on-chain or fork verification.
- The local checkouts and temporary files were deleted after the review.
