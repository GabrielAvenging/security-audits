# Sky DSS Kiln Token Swap/Burn Module (`sky-ecosystem/dss-kiln`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `sky-ecosystem/dss-kiln`
- **Commit pinned:** `6ebf72fff8592bfcd844c2efecc19bc8549a1e0d` (`KilnBase Certora Specs (#14)`)
- **Bug bounty program:** Immunefi `sky` (Sky / MakerDAO, up to $10,000,000, no KYC)
- **Review method:** Complete line-by-line static read of all 4 core contracts — `src/KilnBase.sol` (123 lines), `src/KilnMom.sol` (91 lines), `src/KilnUniV3.sol` (126 lines), and `src/uniV3/TwapProduct.sol` (102 lines) — plus full upstream Ethereum mainnet fork test suites, custom 7,680-call stateful invariant suite, and 2,000-run fuzz suite.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry Ethereum mainnet fork suites (block 26713284):** **43/44 passed** (1 live-head UniV3 pool liquidity drift):
  - `KilnBaseTest`: **17/17 passed**
  - `KilnMomTest`: **8/8 passed**
  - `KilnTest` (`KilnUniV3` live Uniswap V3 mainnet fork): **18/19 passed** (`testFireAfterLowTwap` hit UniV3 `AS` swap-amount error on live-head pool liquidity; 1 legacy `testFailZeroScope` in `TwapProductTest` omitted on Foundry 1.9.0).
- **Custom stateful invariant suite (`R7KilnAuditTest`):** **256 runs / 7,680 calls / 0 reverts** across `fund`, `setParams`, `warpAndFire`, and `rugFunds`.
  - Verified exact token conservation `sell.balanceOf(kiln) + totalSwappedIn + ghostRugged == ghostMinted`, exact output accounting `totalSwappedIn == totalDropped == buy.balanceOf(receiver)`, `zzz` timestamp monotonicity, and `locked == 0`.
- **Custom fuzz test (`testFuzz_fireHopAndLotCap`):** **2,000/2,000 runs passed** across randomized balances, `lot` sizes, `hop` intervals, and cooldown sub-intervals, confirming exact `min(balance, lot)` sell sizing and `KilnBase/fired-too-soon` enforcement.
- **Static review notes:** `KilnBase` protects `fire()` and `rug()` with a shared `lock` reentrancy mutex. `KilnUniV3` enforces non-zero `scope <= int32.max` for safe Uniswap V3 TWAP arithmetic, uses `deadline: block.timestamp` and TWAP-scaled `amountOutMinimum = quote(...) * yen / WAD`, and sets exact per-swap approval `approve(uniV3Router, amount)`. `KilnMom` allows emergency `rug()` without governance delay only from authorized callers or when `Vat.live() == 0`, always routing funds to the immutable `dst`.
