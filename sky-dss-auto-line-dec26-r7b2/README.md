# Sky DSS Debt Ceiling Instant Access Module (`sky-ecosystem/dss-auto-line`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `sky-ecosystem/dss-auto-line`
- **Commit pinned:** `bff7e6cc43dbd7d9a054dd359ef18a1b4d06b6f5` (`Move to GH Actions`)
- **Bug bounty program:** Immunefi `sky` (Sky / MakerDAO, up to $10,000,000, no KYC)
- **Review method:** Complete line-by-line static read of `src/DssAutoLine.sol` (163 lines), full upstream Foundry test suite, custom 7,680-call stateful invariant suite, 2,000-run debt-ceiling fuzz test, and live Ethereum mainnet `MCD_IAM_AUTO_LINE` fork test.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry suite:** **7/7 non-legacy tests passed** (0 failed; legacy dapphub `testFail_*` tests omitted on Foundry 1.9.0).
- **Custom stateful invariant suite (`R7AutoLineAuditTest`):** **256 runs / 7,680 calls / 0 reverts** across `updateDebt`, `execIlk`, and `advanceTimeAndBlock`.
  - Verified global debt ceiling conservation `vat.Line() == sum(vat.ilks[i].line)`, per-ilk cap `line <= maxLine`, at-most-once-per-block update enforcement, and `ttl` cooldown enforcement on every ceiling increase.
- **Custom fuzz test (`testFuzz_execBounds`):** **2,000/2,000 runs passed** across randomized `Art`, `gap`, `maxLine`, and timestamps.
- **Live Ethereum mainnet fork (`testFork_liveMainnetDssAutoLine`):** **Passed** against live `MCD_IAM_AUTO_LINE` resolved via MakerDAO Chainlog (`0xdA0Ab1e0017DEbCd72Be8599041a2aa3bA7e740F`), verifying `vat` wiring and permissionless `exec("ETH-A")` cap compliance.
- **Static review notes:** `exec` enforces single-block idempotency (`ilkLast == block.number`) to prevent intra-block flash-mint ceiling manipulation, enforces `ttl` cooldown on ceiling increases while permitting immediate decreases, and preserves global `Vat.Line` via `add(sub(vat.Line(), line), lineNew)`.
