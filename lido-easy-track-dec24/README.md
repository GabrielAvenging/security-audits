# Lido Easy Track (v4.0.0)

**Status: No validated reportable finding in this review; static source-code analysis only; nothing submitted.**

- **Target:** https://github.com/lidofinance/easy-track
- **Commit:** tag `v4.0.0` = `551089429de784e954deecbef35f6bd54f07b08d`
- **Date:** 2026-12-24
- **Program:** [Immunefi Lido](https://immunefi.com/bug-bounty/lido/information/) (no KYC; no submission fee; Critical $50k–$2M, High $10k–$250k, Medium $1k–$50k)

## Scope

- Reviewed `EasyTrack.sol`, `EVMScriptPermissions.sol`, `LimitsChecker.sol`, `VaultsAdapter.sol`, `ReportWithdrawalsForSlashedValidators.sol`, and `TopUpAllowedRecipients.sol`.
- Checked Lido's known issue: LDO flash-loan Easy Track objection (May 30, 2026) — explicitly excluded.

## Leads checked and ruled out

| Lead | Why it was ruled out |
|---|---|
| `EVMScriptPermissions.sol:40-58` script parsing & selector bypass | Parses every call from offset 4 (`SPEC_ID_SIZE`), advances by `20 + 4 + uint32(callDataLength)` (no overflow), and `BytesUtils` reverts on any out-of-bounds read. |
| `EasyTrack.sol:169-187` `enactMotion` replay / reentrancy / script substitution | Deletes motion before invoking `_createEVMScript` and `executeEVMScript` (CEI), verifies `keccak256(evmScript) == motion.evmScriptHash`, and re-validates factory registration and permissions. |
| `LimitsChecker.sol:132-154` period rollover & spend limit enforcement | Restricted to `UPDATE_SPENT_AMOUNT_ROLE`, resets `spentAmount` cleanly when `block.timestamp >= currentPeriodEndTimestamp`, and enforces `_payoutAmount <= _spendableBalance`. |
| `VaultsAdapter.sol:86-120` access control & batch failure handling | Every mutating function enforces `msg.sender == evmScriptExecutor` and skips disconnected/already-jailed vaults gracefully rather than reverting batch motions. |

## Tests

- Static source-code review only; no live RPC or fork used.

## Result

**No payable finding** in the reviewed scope. Temporary checkout deleted after review.
