# Lista DAO Moolah V3 fixed-term markets (deep review)

**Status: No validated reportable finding in this review; source-only plus local Foundry tests; nothing submitted.**

- **Target:** https://github.com/lista-dao/moolah
- **Commit:** `a43f8e62523849802bdf3c2f4795324ad92b142e` (PR #268 merge; 9 source files, +567/-47)
- **Date:** 2026-12-17
- **Program:** [Immunefi Lista DAO](https://immunefi.com/bug-bounty/listadao/information/) (no KYC; PoC required; Primacy of Rules; local testing only)

This is a later change than the November 20, 2026 Moolah review in [`lista-dao/`](../lista-dao/) (`abf18896` → `284fb57`). It does not replace that write-up.

## Scope

- The program lists 45 assets. From the moolah repository, Moolah (`0x8F73…5D8C`) and PublicLiquidator (`0x8824…C6D9`) are listed, plus older providers.
- BrokerLiquidator, LendingBroker, MarketFactory, V3Provider, and V3Liquidator are **not** listed. They would count only under the program's discretionary "other asset" clause.
- Known issues are everything in `docs/audits`, including `HashDit-V3FixedTermMarket-AuditReport-20261211` (M01, L01, I01–I07, N01–N11).

## Methodology

1. Scope and known-issue check against the Immunefi program rules.
2. Review of the V3 fixed-term market change: BrokerLiquidator, V3MarketLib, MarketFactory, and the V3 providers, plus related diffs.
3. Follow-up on a scanner flag at `BrokerLiquidator.sol:1008` (a wrap-native step), and on each lead found in the diff.
4. Local Foundry tests, no fork or RPC.

## Leads checked and ruled out

| Lead | Why it was ruled out |
|---|---|
| `BrokerLiquidator.sol:1008` scanner flag ("exact-balance check") | Not an `==` check: it is `address(this).balance > 0` and wraps the whole balance. `before` (L990) already includes pre-existing native, so a donation only raises `out`. The entry point is also BOT-only, and BrokerLiquidator is not a listed asset. A fork PoC could not run (needs `BSC_RPC`). |
| `V3Provider.transfer` now allows a registered broker (`V3ProviderLib.requireBroker`) | Requires `Moolah.brokers(id) == caller`, which only the Moolah manager or factory OPERATOR can set. A broker only moves its own balance. The only transfer site is `LendingBroker.onMoolahLiquidate` (`onlyMoolah`, liquidation context). |
| Share donation to broker (`withdrawShares` with receiver = broker) | The `preCollateral` snapshot excludes it; only the donor loses. |
| `_swapV3Collateral` trusting broker data | Re-validated against market params and whitelists; the residual is HashDit N01 (known). |
| Native leg sends `minTokenXAmt` instead of the redeemed amount / stale swap data | HashDit N05 (known); BOT-only. |
| Flash V3 path bypasses vault loss guard / pre-funded path has no value floor | HashDit N03/N04/M01 (known); BOT-only. |
| Zero adjusted collateral price leads to free seizure | HashDit N02 (known); LendingBroker/oracle not listed. |
| slisBNBx minter / relayer reverts could DoS liquidation | HashDit N10 (known). |
| Fixed-term maturity: interest capped at `position.end` until the BOT calls `refinanceMaturedFixedPositions` | Documented as intended (natspec) and pre-existing; BOT-only. The penalty at `ts == end` is 0 (`timeLeft` 0), which is correct. |
| MarketFactory `wireV3FixedTerm` / `setV3Oracle` / `lltv < WAD` / `requireSameImmutables` | OPERATOR / DEFAULT_ADMIN only. |
| PublicLiquidator diff | Only adds `whenNotPaused` to BOT setters, a BOT role admin, and an upgrade immutables check; no new attack surface. |
| `V3Liquidator.liquidate` now requires the V3 provider to be listed | Tightening only. |

## Tests

Baseline run with targeted non-fork suites, using `FOUNDRY_PROFILE=ci forge test --mp <suite>` (forge 1.8.1, as pinned in CI). The full suite was OOM-killed compiling 392 files with `via_ir` on the shared box.

| Suite | Result |
|---|---|
| `BrokerLiquidator.t.sol` | 30/30 passed |
| `PublicLiquidator.t.sol` | 6/6 passed |
| `MarketFactoryTest.sol` | 46/46 passed |
| `LendingBroker.t.sol` | 149/149 passed |
| **Total** | **231 passed, 0 failed** |

Skipped because they need a `BSC_RPC` mainnet fork: `LendingBrokerV3Collateral.t.sol`, `V3Liquidator.t.sol`, `*V3Provider*.t.sol`, and `test/fork/**`.

## Result

**No payable finding.** The scanner flag at `BrokerLiquidator.sol:1008` is a false positive: the code wraps the whole balance, so donated BNB only adds to the proceeds. The other leads were already known from the HashDit audit, restricted to admin or BOT roles, or intended behavior. Several touched contracts are also not listed in-scope assets.

## Limits

- Deep review of the V3 fixed-term change, not a full audit of Lista DAO or Moolah.
- Tests that need a BSC mainnet fork were skipped, so the `BrokerLiquidator.sol:1008` conclusion comes from reading the code.
- No on-chain or fork verification.
- The local checkout and temporary test files were deleted after the review.
