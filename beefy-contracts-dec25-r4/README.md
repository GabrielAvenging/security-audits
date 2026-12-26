# Beefy Finance Vaults & Strategies (`beefyfinance/beefy-contracts`) — Deep Security Review

- **Date:** December 25, 2026
- **Repository:** `beefyfinance/beefy-contracts`
- **Commit pinned:** `2efe6f1a5db07a0fd85fa6a132a1bd0ceaf60669` (`Merge pull request #292 from iamjackgale/2026-10-22-aero`, Nov 5, 2026)
- **Bug bounty program:** Immunefi `beefyfinance` (Beefy Finance, up to $75,000, no KYC)
- **Review method:** Static read of `BeefyVaultV7.sol`, `BeefyVaultV7Native.sol`, and `BeefyWrapper.sol` + upstream `StrategyAaveV4SpokeTest` unit and fuzz suite rerun at 512 runs (3,072 fuzz runs) + custom `BeefyVaultV7` stateful invariant suite (256 runs, 7,680 calls, 0 reverts).
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

---

## Scope & Contracts Audited

| Contract | Role |
|---|---|
| `contracts/BIFI/vaults/BeefyVaultV7.sol` | Upgradeable yield-optimizing vault with `moo` ERC-20 shares, timelocked strategy upgrades (`proposeStrat`/`upgradeStrat`), and `nonReentrant` deposit accounting |
| `contracts/BIFI/vaults/BeefyVaultV7Native.sol` | Native-ETH wrapper variant of `BeefyVaultV7` |
| `contracts/BIFI/vaults/BeefyWrapper.sol` | ERC-4626 wrapper around `BeefyVaultV7` |
| `StrategyAaveV4Spoke` (tested via `StrategyAaveV4SpokeTest`) | Recent Aave v4 spoke strategy with locked-profit checkpoints, Merkl reward claiming, and harvest-on-deposit |

## Verification Summary

- **Upstream `StrategyAaveV4SpokeTest` suite:** **29/29 passed**, including **6 fuzz tests at 512 runs each (3,072 fuzz runs)** verifying multi-user principal conservation, repeated attacker round-trips, seeded donation non-profitability, rounding bounds, locked reward checkpoints, and withdrawal availability while factory-paused.
- **Custom stateful invariant suite (`BeefyAuditInvariantTest`):**
  - `invariant_supplyAndPricePerShare`: **256 runs / 7,680 calls / 0 reverts** across `deposit`, `withdraw`, and `harvestYield` — verified `sum(actor balances) == totalSupply` and `getPricePerFullShare() >= 1e18` under monotonic yield.

## Leads Evaluated & Ruled Out

1. **First-depositor donation on unseeded `BeefyVaultV7`:** Known operational assumption explicitly documented and tested in `StrategyAaveV4SpokeTest::test_reproduceFirstDepositorDonationTheft` and `testFuzz_seededDonationCannotProfit` (Beefy seeds new vaults at deployment).
2. **Deflationary / fee-on-transfer `want` accounting:** `deposit()` computes `_amount = balance() - _pool` after `safeTransferFrom` and `earn()`, and `withdraw()` caps payout `r` by actual `_after - b` received from the strategy.
3. **Token rescue draining `want`:** `inCaseTokensGetStuck` explicitly enforces `_token != address(want())`.
