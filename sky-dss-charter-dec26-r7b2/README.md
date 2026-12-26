# Sky DSS Charter Institutional Vaults (`sky-ecosystem/dss-charter`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `sky-ecosystem/dss-charter`
- **Commit pinned:** `8caa2bc35b44e174535b0f1eae36aef2e0cc3c78` (`add bprotocol audit`)
- **Bug bounty program:** Immunefi `sky` (Sky / MakerDAO, up to $10,000,000, no KYC)
- **Review method:** Complete line-by-line static read of `src/Charter.sol` (349 lines — `UrnProxy`, `Charter` proxy, and `CharterImp`), full upstream Foundry unit & proxy-action test suites (after deduplicating nested dapphub remappings), custom 7,680-call stateful invariant suite, 2,000-run origination-fee/ceiling fuzz suite, and live Ethereum mainnet `Vat`/`Vow`/`Spotter` fork verification.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry unit & proxy-action suites:** **62/62 non-legacy local tests passed** (`CharterTest`: 31/31; `DssProxyActionsTest`: 31/31; `ProxyManagerClipperIntegrationTest` requires external fork setup and legacy dapphub `testFail*` tests are omitted on Foundry 1.9.0).
- **Custom stateful invariant suite (`R7CharterAuditTest`):** **256 runs / 7,680 calls / 0 reverts** across `lockAndDraw` and `repay`.
  - Verified exact origination fee routing `vat.dai(vow) == ghostFeeRad`, exact DAI conservation `sum(userDai) + vat.dai(vow) == ghostDrawnRad - ghostRepaidRad`, per-user debt ceiling `tab <= uline[ilk][u]`, and custom collateralization ratio `tab <= ink * peaceSpot`.
- **Custom fuzz test (`testFuzz_feeAndUlineEnforcement`):** **2,000/2,000 runs passed** across randomized collateral locks, debt draws, and origination fee `nib` rates up to 50%.
- **Live Ethereum mainnet fork (`testFork_liveMainnetVatAndSpotterWiring`):** **Passed** deploying `Charter` + `CharterImp` against live Ethereum mainnet `Vat`, `Vow`, and `Spotter` and verifying `UrnProxy` creation and storage wiring.
- **Static review notes:** `Charter` and `CharterImp` align storage slots (`slot0` + `wards` at `slot1`). Per-user `UrnProxy` isolates collateral/debt in `Vat`. `frob` enforces `allowed(u)` and `allowed(w)` and `u == v`, charges `_nib` origination fee to `vow` on positive draws, and validates `uline` and `peace` whenever `dart > 0 || dink < 0`. `quit` is gated on `Vat.live() == 0`.
