# Charm Finance (`alpha-vaults-v2-contracts`) — Deep Compiled & Fuzz Security Review

- **Target:** https://github.com/charmfinance/alpha-vaults-v2-contracts
- **Commit:** `0174095f918b5a883c3726cbe4556aaa58f12c82`
- **Program:** Immunefi — Charm (`https://immunefi.com/bug-bounty/charm/information/`, KYC not required, no submission fee, max bounty $6,000)
- **Date:** 2026-12-24
- **Methodology:** Local clone, Foundry compile (Solc 0.7.6 with OZ v3.4.0 & Uniswap v3 core/periphery v1.0.0), custom 2,000-run Foundry fuzz harness (`CharmAuditFuzzTest`), and full manual source review of all 5 core contracts. No live networks or mainnet RPC used.
- **Payable Findings:** None.

## Scope Reviewed
- `contracts/AlphaProVault.sol` (`initialize`, `deposit`, `_calcSharesAndAmounts`, `withdraw`, `rebalance`, `_burnAndCollect`, `uniswapV3MintCallback`, `uniswapV3SwapCallback`, fee collection, `emergencyBurn`)
- `contracts/AlphaProVaultFactory.sol`
- `contracts/AlphaProPeriphery.sol`
- `contracts/CloneFactory.sol`
- `contracts/ManagerStore.sol`

## Test & Fuzz Verification
- Compiled all core contracts cleanly with Foundry (Solc 0.7.6).
- Custom `CharmAuditFuzzTest` (2 fuzz tests × 1,000 runs = **2,000 fuzz runs**): **2 passed, 0 failed, 0 skipped** (`testFuzz_depositAndWithdraw_solvency`, `testFuzz_callbacks_unauthorizedRevert`).

## Key Observations (Non-Payable / Informational)
- `AlphaProVault` locks `MINIMUM_LIQUIDITY` (1,000 shares) to `address(factory)` on first deposit, preventing zero-supply share-inflation attacks.
- `uniswapV3MintCallback` and `uniswapV3SwapCallback` enforce `msg.sender == address(pool)`.
- `protocolFee` and `managerFee` are hard-capped at 20% (`20e4`) and updated after `_burnAndCollect` during `rebalance()` so fee increases are not applied retroactively.
- `AlphaProVault` template does not disable initializers in a constructor, but because clones use EIP-1167 minimal proxies and the contract has no `delegatecall` or `selfdestruct`, initializing the template has no impact on user vaults.
