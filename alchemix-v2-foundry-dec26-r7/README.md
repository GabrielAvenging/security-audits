# Alchemix V2 Transmuter & Foundry Infrastructure (`alchemix-finance/v2-foundry`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `alchemix-finance/v2-foundry`
- **Commit pinned:** `8915ef7b1714c16f9e260a4ef41c5f254d5b7f58` (`Rebase from yearn optimism and master`)
- **Bug bounty program:** Immunefi `alchemix-1` (Alchemix, up to $150,000, no KYC)
- **Review method:** Complete line-by-line static read of `src/TransmuterV2.sol` (630 lines) and `src/TransmuterBuffer.sol` (640 lines) + build/upstream suite inspection + custom 7,680-call stateful invariant suite + 2,000-run transmutation fuzz + live Ethereum mainnet `alUSD/DAI` fork test.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry suite:** Compiles cleanly under Foundry 1.9.0 / Solc 0.8.13. Legacy upstream tests (`TransmuterConduit.t.sol`, `InvariantsTests.t.sol`, `Harvester.t.sol`, `XTokens.t.sol`) fail under Foundry 1.9 due to removed `testFail*` support, parameterized `invariantA*` helper names, and historical mainnet fork state drift.
- **Custom stateful invariant suite (`R7TransmuterV2Test`):** **256 runs / 7,680 calls / 0 reverts** across `deposit`, `withdraw`, `exchange`, and `claim`.
  - Verified `synth.balanceOf(transmuter) >= unexchanged + exchanged`, `ghostClaimed <= ghostExchanged`, and `withdrawn + claimed + unexchanged + exchanged <= ghostDeposited` (strict conservation with zero over-crediting).
- **Custom fuzz test (`testFuzz_depositExchangeClaimExact1to1`):** **2,000/2,000 runs passed**, confirming `claimable <= min(deposit, exchange)` with conservative fixed-point rounding favoring the protocol.
- **Live Ethereum mainnet fork (`testFork_liveMainnetDaiAlusdTransmutation`):** **Passed** against live mainnet `alUSD` (`0xBC6DA0FE9aD5f3b0d58160288917AA56653660E9`) and `DAI` (`0x6B175474E89094C44Da98b954EedeAC495271d0F`), verifying initialization, decimal conversion factor, deposit, and partial withdrawal.
- **Static review notes:** `TransmuterV2` guards `deposit`, `withdraw`, `claim`, and `exchange` with `nonReentrant`, follows CEI before external transfers/burns (`TokenUtils.safeBurn` via `burnSelf`), enforces the contract whitelist on non-EOA callers, and maintains doubly-linked active tick queue integrity through its 3-branch `_updateAccount` state machine while parking unallocated exchange overflow in `totalBuffered`.
