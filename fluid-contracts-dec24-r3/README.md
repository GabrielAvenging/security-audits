# Instadapp Fluid (`fluid-contracts-public`) — Deep Compiled & Fuzz Security Review

- **Target:** https://github.com/Instadapp/fluid-contracts-public
- **Commit:** `404d73f91e6806f881f8dabeb30494f93f9e99b7`
- **Program:** Immunefi — Instadapp (`https://immunefi.com/bug-bounty/instadapp/information/`, KYC not required, no submission fee, max bounty $500,000)
- **Date:** 2026-12-24
- **Methodology:** Local clone with submodules, Foundry compile (Solc 0.8.21 & 0.8.36), baseline + 1,000-run Foundry fuzz suites on Fluid Liquidity (`operate`) and Lending (`fToken`), and manual static source review. No live networks or mainnet RPC used.
- **Payable Findings:** None.

## Scope Reviewed
- `contracts/liquidity/userModule/main.sol` (`operate()`, `_isInOutBalancedOut`, `_isNetTransfers`, balance-delta callback verification, exchange-price storage update thresholds, pause-by-class checks)
- `contracts/protocols/lending/fToken/main.sol` (ERC-4626 `_executeDeposit`, `_executeWithdraw`, `_depositToLiquidity`, `_withdrawFromLiquidity`, `_updateRates`, `ReentrancyGuard`)

## Test & Fuzz Verification
- `test/foundry/liquidity/userModule/liquidityOperate.t.sol` (5 suites): **46 passed, 0 failed, 0 skipped** (`--fuzz-runs 1000`).
- `test/foundry/lending/fToken*.t.sol` (local non-fork suites): **137 passed, 0 failed, 0 skipped** (`--fuzz-runs 1000`; 8 mainnet-fork tests requiring `MAINNET_RPC_URL` skipped/excluded per offline rule).

## Key Observations
- `Liquidity.operate()` verifies exact ERC-20 balance deltas around `IProtocol(msg.sender).liquidityCallback` with bounded excess tolerances (`MAX_INPUT_AMOUNT_EXCESS`) and enforces pause-by-class and packed-slot overflow checks before storage updates.
- `fToken` mints and burns shares using Liquidity's internal `tokenExchangePrice_` (`(assets_ * EXCHANGE_PRICES_PRECISION) / tokenExchangePrice_`) rather than raw `asset.balanceOf(address(this))`, eliminating classic ERC-4626 first-depositor donation inflation attacks.
- No exploitable accounting, callback, or access-control defects found.
