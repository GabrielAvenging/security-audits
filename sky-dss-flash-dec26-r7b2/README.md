# Sky DSS Flash Mint Module (`sky-ecosystem/dss-flash`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `sky-ecosystem/dss-flash`
- **Commit pinned:** `9d492aa6148c35f568400a1ab85cd6df43b2ccc8` (`update action version (#42)`)
- **Bug bounty program:** Immunefi `sky` (Sky / MakerDAO, up to $10,000,000, no KYC)
- **Review method:** Complete line-by-line static read of all core contracts — `src/flash.sol` (173 lines) and `src/base/FlashLoanReceiverBase.sol` (61 lines) — plus upstream Foundry test suite (after deduplicating nested dapphub submodule remappings), custom 7,680-call stateful invariant suite, 2,000-run dual-path fuzz suite, explicit revert-guard verification, and live Ethereum mainnet `DssFlash` fork test.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry suite:** **5/5 non-legacy tests passed** (`test_dex_trade`, `test_flash_fee`, `test_max_flash_loan`, `test_mint_payback`, `test_mint_zero_amount`). The 17 legacy dapphub `testFail_*` tests are unsupported by Foundry 1.9.0; core revert guards (unsupported token, ceiling exceeded, ERC-3156 & Vat reentrancy, caged `Vat`) were re-verified in `R7FlashAuditTest::test_revertGuards`.
- **Custom stateful invariant suite (`R7FlashAuditTest`):** **256 runs / 7,680 calls / 0 reverts** across `flashLoan`, `vatDaiFlashLoan`, `file("max", ...)`, and reentrancy attempts.
  - Verified `vat.sin(flash) == 0`, `vat.dai(flash) == 0`, `vat.debt() == 0`, `vat.vice() == 0`, `dai.totalSupply() == 0`, and `maxFlashLoan(dai) == max` after every sequence.
- **Custom fuzz test (`testFuzz_flashAndVatFlash`):** **2,000/2,000 runs passed** across randomized ERC-3156 DAI and Vat-internal RAD flash-mint amounts.
- **Live Ethereum mainnet fork (`testFork_liveMainnetDssFlash`):** **Passed** against live `DssFlash` (`0x60744434d6339a6B27d73d9Eda62b6F66a0a04FA`), executing an atomic 1,000,000 DAI flash mint and repayment with exact `DAI.totalSupply()` conservation.
- **Static review notes:** `file("max", data)` enforces `max <= RAD` (`10**45`), preventing overflow in `_mul(amount, RAY)`. Both `flashLoan` and `vatDaiFlashLoan` share the `lock` reentrancy guard (and `maxFlashLoan` reports `0` while locked), verify `vat.live() == 1`, require exact ERC-3156 / Vat callback magic hashes, and pair `vat.suck` with `vat.heal` of the exact `amt` so system debt/surplus accounting cannot drift.
