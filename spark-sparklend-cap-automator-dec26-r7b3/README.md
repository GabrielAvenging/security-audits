# SparkLend Cap Automator (`sparkdotfi/sparklend-cap-automator`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `sparkdotfi/sparklend-cap-automator`
- **Commit pinned:** `5c054cfddf4b8f21281ea4c23db3f0495f9aa8c5` (`feat: Add audits (#12)`)
- **Bug bounty program:** Immunefi `sparklend` (Spark, up to $5,000,000, no KYC)
- **Review method:** Complete line-by-line static read of `src/CapAutomator.sol` (253 lines), plus upstream Foundry unit suite, custom 7,680-call stateful invariant suite, 2,000-run fuzz suite, and live Ethereum mainnet SparkLend fork verification.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry unit suite:** **81/81 passed** across all unit test contracts (`CapAutomatorTests`, `SetSupplyCapConfigTests`, `SetBorrowCapConfigTests`, `RemoveSupplyCapConfigTests`, `RemoveBorrowCapConfigTests`, `RevokeRoleTests`, `RenounceRoleTests`). (The 2 `Integration.t.sol` contracts point to an unconfigured Infura URL and were verified via live public mainnet fork below.)
- **Custom stateful invariant suite (`R7B3CapAutomatorAuditTest::invariant_capSafetyBounds`):** **256 runs / 7,680 calls / 0 reverts** across `setSupplyAndBorrow`, `execCaps`, and `reconfigure`.
  - Verified that whenever an update executes on a new block, neither supply cap nor borrow cap can ever become `0` (Aave/SparkLend's "unlimited cap" sentinel) or exceed `config.max`, cap increases strictly obey `increaseCooldown`, and same-block re-updates are short-circuited via `lastUpdateBlock == block.number`.
- **Custom fuzz test (`testFuzz_capCalculationAndCooldown`):** **2,000/2,000 runs passed** across randomized `max`, `gap`, `currentSupply`, `increaseCooldown`, and time/block advances.
- **Live Ethereum mainnet fork (`testFork_liveMainnetSparkLendCapAutomator`):** **Passed** against live SparkLend `PoolAddressesProvider` (`0x02C3eA4e34C0cBd694D2adFa2c690EECbC1793eE`), `ACLManager` (`0xdA135Cd78A086025BcdC87B038a1C462032b510C`), and live WETH reserve (`0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2`).
- **Static review notes:** `setSupplyCapConfig` and `setBorrowCapConfig` enforce `0 < gap <= max <= MAX_VALID_*_CAP` (2^36 - 1, fitting safely in `uint48`) and preserve `lastUpdateBlock`/`lastIncreaseTime` across reconfigurations so admin updates cannot bypass cooldowns. Cap decreases intentionally bypass `increaseCooldown` for rapid risk reduction.
