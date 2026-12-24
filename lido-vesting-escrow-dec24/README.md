# Lido Vesting Escrow

**Status: No validated reportable finding in this review; static source-code analysis only; nothing submitted.**

- **Target:** https://github.com/lidofinance/lido-vesting-escrow
- **Commit:** `2d53525f0431ac8cfffd6d7c5a2f70fb64ce3058` (`main`)
- **Date:** 2026-12-24
- **Program:** [Immunefi Lido](https://immunefi.com/bug-bounty/lido/information/) (no KYC; no submission fee; Critical $50k–$2M, High $10k–$250k, Medium $1k–$50k)

## Scope

- Full line-by-line review of all 3 production Vyper contracts: `VestingEscrow.vy`, `VestingEscrowFactory.vy`, and `VotingAdapter.vy`.

## Leads checked and ruled out

| Lead | Why it was ruled out |
|---|---|
| `VestingEscrow.vy:202-239` `revoke_unvested` / `revoke_all` pre-start or double revocation | Pre-start revocation sets `disabled_at = block.timestamp < start_time`, yielding `_unclaimed() == 0` and transferring all `total_locked` to `_owner()`; second call reverts with `"nothing to revoke"` (`_locked() == 0`). |
| `VestingEscrow.vy:243-259` permissionless `recover_erc20` | Always transfers to `self.recipient` (never `msg.sender`), and for `self.token` caps recoverable balance at `balanceOf(self) - (_locked() + _unclaimed())`. |
| `VestingEscrow.vy:274-325` `delegatecall` into `VotingAdapter.vy` | `VotingAdapter` stores target addresses as immutables in bytecode and writes zero storage slots during `delegatecall`, preventing storage collision. |
| `VestingEscrow.vy:134-140` `_total_vested_at` division by zero / overflow | `VestingEscrowFactory.deploy_vesting_contract` enforces `vesting_duration > 0` (`end_time > start_time`) and Vyper enforces checked arithmetic. |

## Tests

- Static source-code review only; no live RPC or fork used.

## Result

**No payable finding** in the reviewed scope. Temporary checkout deleted after review.
