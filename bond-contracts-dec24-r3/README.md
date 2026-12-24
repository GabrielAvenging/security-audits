# OlympusDAO Bond Protocol (`bond-contracts`) — Deep Security Review

- **Date:** December 24, 2026
- **Repository:** `OlympusDAO/bond-contracts`
- **Commit pinned:** `eebeef2ef6100ec13556c6a003139932ea724cfe`
- **Bug bounty program:** Immunefi `olympus` (max payout **$3,333,333**, no KYC, no submission fee; distinct repository from `olympus-v3`)
- **Review method:** Full local static audit of `LimitOrders.sol`, `BondAggregator.sol`, `BondBaseTeller.sol`, `BondFixedExpiryTeller.sol`, `BondBaseSDA.sol`, and `BondFixedExpirySDA.sol` + full Solc 0.8.15 Foundry compilation + custom end-to-end real-stack Foundry fuzz (20,000 runs) and stateful handler-based invariant suite (256 runs, 128,000 calls).
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

---

## Project's Own Test Suite Status

- `OlympusDAO/bond-contracts` at commit `eebeef2ef6100ec13556c6a003139932ea724cfe` contains only `src/`, `lib/`, and `audits/` — there is **no `test/` directory** in the public repository (`forge test` reports 0 upstream tests). All dynamic verification was performed by wiring the real protocol contracts (`BondAggregator`, `BondFixedExpiryTeller`, `BondFixedExpirySDA`, `LimitOrders`, `ERC20BondToken`) together end-to-end in our custom Foundry fuzz and stateful invariant suites.

---

## Scope & Contracts Audited

1. `src/LimitOrders.sol` (commit `9505c18`): EIP-712 `getDigest` / `_validateOrder`, `orderStatus[digest]` replay protection, `requiresAuth` keeper execution, partial-fill `maxAccepted` clamping and `minAmountOut` scaling, `cancelOrder` / `reinstateOrder` auth.
2. `src/BondAggregator.sol` (302 lines): auctioneer registration, market routing, `isLive`, `maxAmountAccepted`, `marketScale`.
3. `src/bases/BondBaseTeller.sol` & `src/BondFixedExpiryTeller.sol` (227 lines): `purchase`, `redeem`, protocol + referrer fee accounting, `ERC20BondToken` mint/burn backing.
4. `src/bases/BondBaseSDA.sol` & `src/BondFixedExpirySDA.sol`: Sequential Dutch Auction market creation, price decay, debt buffer, and minimum price floor.

---

## Fuzz & Stateful Invariant Verification (Real Protocol Stack)

### 1. Custom Foundry Fuzz Suite (20,000 Runs — 4 Tests x 5,000 Runs)
- `testFuzz_realSDAMarket_purchaseAndRedeemSolvency(uint80,uint32)` — **PASS (5,000 runs)**: real `BondFixedExpirySDA` + `BondFixedExpiryTeller` purchase with protocol/referrer fees and post-expiry `redeem`, confirming exact payout backing.
- `testFuzz_realSDAMarket_priceDecayAndBounds(uint32)` — **PASS (5,000 runs)**: verified SDA `marketPrice()` remains strictly `>= MIN_PRICE` and decays cleanly across time warps.
- `testFuzz_limitOrders_endToEndWithRealSDAAndTeller(uint72,uint72)` — **PASS (5,000 runs)**: real EIP-712 signed `LimitOrders` routed through real `BondAggregator` -> `BondFixedExpirySDA` -> `BondFixedExpiryTeller`; verified keeper fee + owner proceeds, bond token minting, and replay rejection.
- `testFuzz_limitOrders_cancelReinstateAndAuth(address,uint72)` — **PASS (5,000 runs)**: unauthorized `executeOrder`, unauthorized `cancelOrder`, `fee > maxFee`, and post-cancel execution all revert.

### 2. Custom Foundry Stateful Handler-Based Invariant Suite (256 Runs, 128,000 Calls, 0 Reverts)
- Handler interleaved `buy` (32,082 calls), `warpSmall` (32,126 calls), and `redeemIfMatured` (31,728 calls) across 3 actors against a live SDA market and `BondFixedExpiryTeller`.
- `invariant_tellerPayoutSolvency` — **PASS**: `payout.balanceOf(teller) >= totalBondMinted - totalBondRedeemed`.
- `invariant_bondTokenTotalSupplyMatchesHandler` — **PASS**: `ERC20BondToken.totalSupply() == totalBondMinted - totalBondRedeemed`.
- `invariant_liveMarketPriceFloor` — **PASS**: `sda.marketPrice(marketId) >= MIN_PRICE` whenever `agg.isLive(marketId)`.

---

## Security Conclusions

- `LimitOrders` keys `orderStatus` by EIP-712 `digest` and transitions to `Status.Executed` before external calls (CEI), preventing replay and signature-malleability attacks.
- Partial-fill fee semantics (`fee_ <= order_.maxFee` collected on clamped `maxAccepted`) are gated by `requiresAuth` and bounded by the signer's explicit `maxFee` (informational, non-payable).
- All temporary clones and test artifacts were deleted from `/tmp` after verification.