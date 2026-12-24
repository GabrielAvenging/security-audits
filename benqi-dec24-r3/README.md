# BENQI (`BENQI-Smart-Contracts`) — Deep Compiled & Fuzz Security Review

- **Target:** https://github.com/Benqi-fi/BENQI-Smart-Contracts
- **Commit:** `e0cfd244726719dfe027c9740878d64d1cad98f2`
- **Program:** Immunefi — BENQI (`https://immunefi.com/bug-bounty/benqi/information/`, KYC not required, no submission fee, max bounty $500,000)
- **Date:** 2026-12-24
- **Methodology:** Local clone, Foundry compile of `sAVAX/StakedAvax.sol` (Solc 0.6.12 with OZ Upgradeable v3.4.0), custom 2,000-run Foundry fuzz harness (`BenqiAuditFuzzTest`), and manual source review of `StakedAvax.sol`, `PauseGuardian.sol`, and `BenqiChainlinkOracle.sol`. No live networks or mainnet RPC used.
- **Payable Findings:** None.

## Scope Reviewed
- `sAVAX/StakedAvax.sol` (`initialize`, `submit`, `requestUnlock`, `cancelUnlockRequest`, `redeem`, `redeemOverdueShares`, `_getExchangeRateByUnlockTimestamp`, role/reentrancy guards)
- `lending/PauseGuardian.sol`
- `lending/Chainlink/BenqiChainlinkOracle.sol`

## Test & Fuzz Verification
- Compiled `sAVAX/StakedAvax.sol` (13 files, Solc 0.6.12) cleanly with Foundry.
- Custom `BenqiAuditFuzzTest` (2 fuzz tests × 1,000 runs = **2,000 fuzz runs**): **2 passed, 0 failed, 0 skipped** (`testFuzz_implAndProxyReinitReverts`, `testFuzz_submitUnlockCancel_accountingInvariant`).

## Key Observations (Non-Payable / Informational)
- `StakedAvax` locks its implementation via `constructor() initializer public {}`, enforces `nonReentrant` and CEI before external AVAX transfers in `_redeem`, and safely bounds binary search in `_getExchangeRateByUnlockTimestamp`.
- `BenqiChainlinkOracle.getChainlinkPrice` reads `feed.latestAnswer()` without staleness/round-completeness checks (standard legacy Compound-fork oracle pattern; non-payable without a live exploit proof).
