# Lido core v4.1.0 DSM delta + CircuitBreaker (deep review)

**Status: No validated reportable finding in this review; source-only plus local Hardhat and Foundry tests; nothing submitted.**

- **Targets:** https://github.com/lidofinance/core, https://github.com/lidofinance/circuit-breaker
- **Commits:** core `v4.1.0` = `1440c830eb1d0916a436468a71cd73bc8b8deffb` (delta from `v4.0.1` = `2da0f48f`); circuit-breaker `1.0.0` = `6829a5a962ece56564bd9d72d01c29cabf157579`
- **Date:** 2026-12-17
- **Program:** [Immunefi Lido](https://immunefi.com/bug-bounty/lido/information/) (no KYC; PoC required; Primacy of Rules; local testing only)

## Scope

- The public deployed-contracts page lists the protocol version as `v4.1.0`. The circuit-breaker repo's `deployed.mainnet.json` matches the CircuitBreaker address on that page.
- Release delta `v4.0.1` → `v4.1.0` under `contracts/`: `DepositSecurityModule.sol` (`VERSION` 4 → 5) plus four one-time upgrade files (`contracts/upgrade/EDFUpgrade*.sol`).
- Also read: the state-changing entry points of `TopUpGateway` and `ConsolidationGateway`, and all of `CircuitBreaker.sol`.
- Known issues on the program page were checked: the LDO flash-loan Easy Track objection (May 30, 2026), the Triggerable Withdrawals Gateway shared quota (Dec 12, 2026), and stVault disconnection fees (Dec 12, 2026). No lead overlapped with them.

## Methodology

1. Scope and known-issue check against the Immunefi program rules.
2. Line-by-line review of the DepositSecurityModule v5 change: ERC-1271 guardian signatures through OpenZeppelin `SignatureChecker`, the guardian address added to every signed message, and the ERC-165 check on `addGuardian`.
3. Review of CircuitBreaker pause, heartbeat, and pauser registration.
4. Local Hardhat and Foundry tests, no fork or RPC.

## Leads checked and ruled out

| Lead | Why it was ruled out |
|---|---|
| Replay of a guardian signature for another guardian or another DSM | Each attest, pause, and unvet message now includes the guardian address, and every prefix binds `chainid` and the DSM address. |
| Duplicate or unordered guardian signatures toward quorum | Strictly ascending guardian addresses are required, the guardian set is checked first, and the quorum length is checked before verification. |
| ECDSA fallback inside `SignatureChecker` for contract guardians | A recovered EOA would have to equal the guardian contract's address, and OZ 4.4 rejects malleable signatures. |
| A guardian contract's own `isValidSignature` accepts too much | Guardian trust is a privileged setup choice; out of scope. |
| Third-party replay of `pauseDeposits` | Same as before: needs a real guardian signature within the validity window, and pausing is idempotent; now guardian-bound. |
| `EDFUpgrade*` contracts | A one-time DAO vote template that only validates and applies the governance-approved configuration. |
| CircuitBreaker pause | Only the registered, live pauser of a pausable can pause it, once. The pauser is cleared before the external call, a transient lock blocks reentry, and `isPaused` is checked afterward. All configuration is admin-only. |
| `TopUpGateway` / `ConsolidationGateway` | Every state-changing function is role-gated; no unprivileged entry point found. |

## Tests

| Suite | Command | Result |
|---|---|---|
| core Hardhat unit tests | `NODE_OPTIONS='--no-experimental-strip-types' yarn hardhat test <all test/**/*.test.ts except integration, testnets, upgrade, deploy> --parallel` | 3736 passing, 13 pending, 0 failing |
| core Foundry tests | `FOUNDRY_FUZZ_RUNS=256 FOUNDRY_INVARIANT_RUNS=32 forge test` | 190 passed, 0 failed |
| circuit-breaker | `FOUNDRY_FUZZ_RUNS=256 forge test` | 152 passed, 0 failed |

- The only excluded unit file was `test/testnets/sepolia/sepolia-deposit-adapter.test.ts`, which needs a network. Integration suites (fork/RPC) were not run.
- `--no-experimental-strip-types` was needed because the box runs Node 24 and the repo pins Node 22.15.

## Result

**No payable finding** in the reviewed scope.

## Limits

- Deep review of the v4.1.0 release delta and CircuitBreaker, not a full audit of Lido's 31 in-scope assets.
- The Community Staking Module and `vaults-wrapper` (added to scope on December 14, 2026) were not reviewed.
- No on-chain or fork verification.
- The local checkouts and temporary files were deleted after the review.
