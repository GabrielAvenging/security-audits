# Lido Community Staking Module (mainnet/vote-207)

**Status: No validated reportable finding in this review; static source-code analysis only; nothing submitted.**

- **Target:** https://github.com/lidofinance/community-staking-module
- **Commit:** tag `mainnet/vote-207` = `db1bb6d446d9ba7741d4105859118145c5b670c0`
- **Date:** 2026-12-24
- **Program:** [Immunefi Lido](https://immunefi.com/bug-bounty/lido/information/) (no KYC; no submission fee; Critical $50k–$2M, High $10k–$250k, Medium $1k–$50k; local testing only; deployed releases only)

## Scope

- Reviewed core production contracts at the latest deployed mainnet release tag (`mainnet/vote-207`): `Accounting.sol`, `BondCore.sol`, `BondLock.sol`, `FeeDistributor.sol`, `FeeSplits.sol`, `ValidatorStrikes.sol`, `ExitPenalties.sol`, `Ejector.sol`, `Verifier.sol`, `SSZ.sol`, `CSModule.sol`, and `BaseModule.sol`.
- Checked Lido's Immunefi known-issues list (including the Dec 12, 2026 Triggerable Withdrawals Gateway shared quota note).

## Leads checked and ruled out

| Lead | Why it was ruled out |
|---|---|
| `Accounting.sol:117-131` `updateFeeSplits` bypass with forged `cumulativeFeeShares` | `FEE_DISTRIBUTOR.getFeesToDistribute` verifies the Merkle proof against the oracle-set `treeRoot`, reverting on any invalid proof or share count; `_updateFeeSplits` also requires `pendingSharesToSplit[nodeOperatorId] == 0`. |
| `ValidatorStrikes.sol:94-122, 145-147` Merkle multi-proof leaf second-preimage or value split rounding | `hashLeaf` double-hashes `keccak256(bytes.concat(keccak256(abi.encode(...))))`, `msg.value` must be nonzero and evenly divisible by `keysCount`, and TWG quota consumption is an explicitly listed known issue. |
| `Verifier.sol:313-347` `_processWithdrawalProof` partial withdrawal spoof or fork GIndex mismatch | Enforces `withdrawalCredentials` and `withdrawalAddress == WITHDRAWAL_ADDRESS`, `!slashed`, `epoch >= withdrawableEpoch`, `withdrawalAmount >= (expectedBalance * MIN_WITHDRAWAL_RATIO) / MAX_BP`, and switches GIndices at `PIVOT_SLOT`. |
| `SSZ.sol:65-81` `hashTreeRoot(Validator)` assembly `mcopy` | `pubkey` is matched via `keccak256` against a 48-byte stored signing key before hashing, and `0x60` is Solidity's zero slot. |
| `FeeDistributor.sol:114-135` `processOracleReport` accounting | Enforces `totalClaimableShares + distributed + rebate <= STETH.sharesOf(address(this))` and restricts execution to `onlyOracle`. |

## Tests

- Static source-code review only (`node_modules` not installed offline; no live RPC or fork used).

## Result

**No payable finding** in the reviewed scope. Temporary checkout deleted after review.
