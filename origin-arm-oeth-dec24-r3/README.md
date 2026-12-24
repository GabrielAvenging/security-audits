# Origin Protocol Automated Redemption Manager (`OriginProtocol/arm-oeth`) — Deep Security Review

- **Date:** December 24, 2026
- **Repository:** `OriginProtocol/arm-oeth`
- **Commit pinned:** `bc862ff6f60eefaf5d6179631e8a3683ccc894a3` (`Add separate Lido and Ether.fi pricing ladders to the WETH ARM (#394)`)
- **Bug bounty program:** Immunefi `originprotocol` (max payout **$1,000,000**, no KYC, no submission fee)
- **Review method:** Full local static audit of `AbstractARM.sol`, `MultiAssetARM.sol`, `CapManager.sol`, and pricing/adapter architecture + project's own full Soldeer/Foundry local suite + 150,000-run fuzz suite (30 tests x 5,000 runs) + stateful handler-based invariant suites (`FuzzerFoundry_EthenaARM` & `FuzzerFoundry_LidoARM`, 256 runs x 30 depth).
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

---

## Scope & Contracts Audited

1. `src/contracts/AbstractARM.sol` (1,313 lines): ERC-4626-style `deposit` / `requestRedeem` / `claimRedeem` withdrawal queue, `swapExactTokensForTokens` / `swapTokensForExactTokens`, `crossPrice` / `traderate0` / `traderate1` pricing invariants, performance fee accrual, and active market allocation.
2. `src/contracts/MultiAssetARM.sol` (52 lines), `src/contracts/LidoARM.sol`, `src/contracts/EthenaARM.sol`, `src/contracts/CapManager.sol` (93 lines).
3. Asset adapters (`EtherFiAssetAdapter.sol`, `StETHAssetAdapter.sol`, `WstETHAssetAdapter.sol`, `WeETHAssetAdapter.sol`, `EthenaAssetAdapter.sol`, `PaxosAssetAdapter.sol`) and `MorphoBlueMarket.sol`.

---

## Test Suite, Fuzz & Stateful Invariant Verification

### 1. Project's Own Full Local Foundry Suite
- Installed dependencies via `forge soldeer install` and executed `forge test --no-match-path 'test/fork/*'`: **476/476 local unit, fuzz, and invariant tests passed (0 failures)**.
- *Fork/smoke suite note:* The 6 live mainnet smoke tests (`test/smoke/*.t.sol`) and `test/fork/*` suites hit HTTP 429 rate limits on free public RPC (`https://eth.drpc.org`) during `setUp()` and could not complete without a dedicated archive RPC key.

### 2. High-Run Fuzz Suite (150,000 Runs — 30 Tests x 5,000 Runs)
- `Unit_Fuzz_MultiAssetARM_ClaimRedeem_Test` (4/4), `Deposit_Test` (3/3), `RequestRedeem_Test` (3/3), `Swap_Test` (8/8), `Scaling_Fuzz_18dec_Test` (4/4), `Scaling_Fuzz_6dec_Test` (4/4), and `Unit_Fuzz_LidoARM_Split_Test` (4/4) — **30/30 passed @ 5,000 runs each (150,000 total fuzz runs)**.

### 3. Stateful Handler-Based Invariant Suites (256 Runs x 30 Depth)
- `FuzzerFoundry_EthenaARM` (1/1 passed, **0 reverts** across 16 handlers including swaps, deposits, redeems, fees, cross-prices, Morpho deposits/withdraws, and sUSDe cooldowns/unstakes) + `Unit_Ethena_replay` (1/1 passed).
- `FuzzerFoundry_LidoARM` (6/6 passed, **0 reverts**).

---

## Security Conclusions

- Withdrawal queue accounting, decimal scaling (6-dec and 18-dec), `crossPrice` bounds, and Morpho/sUSDe market integrations held across 150,000 fuzz runs and all stateful invariant campaigns with zero violations.
- All temporary clones and test artifacts were deleted from `/tmp` after verification.