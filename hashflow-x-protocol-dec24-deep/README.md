# Hashflow (`x-protocol`) — Deep Compiled & Fuzz Security Review

- **Target:** https://github.com/hashflownetwork/x-protocol
- **Commit:** `e41cfaadac7d9bacfa368be904a93bd98b5a2df6`
- **Program:** Immunefi — Hashflow (`https://immunefi.com/bug-bounty/hashflow/information/`, KYC not required, no submission fee)
- **Date:** 2026-12-24
- **Methodology:** Local clone, Foundry compile of all 4 in-scope EVM contracts (Solc 0.8.18, `--via-ir --optimize`, OZ v4.9.6), custom 3,000-run Foundry fuzz harness (`HashflowAuditFuzzTest`), and manual source review. No live networks or mainnet RPC used.
- **Payable Findings:** None.

## Scope Reviewed
- `evm/contracts/HashflowFactory.sol`
- `evm/contracts/pool/HashflowPool.sol`
- `evm/contracts/HashflowRouter.sol`
- `evm/contracts/xchain/HashflowWormholeMessenger.sol`

## Test & Fuzz Verification
- Compiled all 4 in-scope EVM contracts cleanly with Foundry (Solc 0.8.18, `--via-ir --optimize`).
- Custom `HashflowAuditFuzzTest` (3 fuzz tests × 1,000 runs = **3,000 fuzz runs**): **3 passed, 0 failed, 0 skipped** (router authorization on `tradeRFQT`, `fillXChain` auth & `txid` replay protection, and `wormholeReceive` emitter/sender validation).

## Key Observations (Non-Payable / Informational)
1. **`HashflowPool.sol:342-351` (`isValidSignature`):** ERC-1271 `isValidSignature` verifies `ECDSA.recover(hash, signature) == signerConfiguration.signer` without checking `signerConfiguration.enabled`. Triaged as **non-payable / informational** because a valid signature from the maker's own signer key is still required, all native Hashflow trade paths (`tradeRFQT`, `tradeRFQM`, `tradeXChainRFQM`) enforce `signerConfiguration.enabled`, and disabling a pool without revoking external ERC-20 approvals is not an unprivileged theft of user funds.
2. **`HashflowWormholeMessenger.sol:50-165`:** Verified Wormhole VAA verification, emitter allowlist (`xChainRemotes`), and `txid` replay guards.
