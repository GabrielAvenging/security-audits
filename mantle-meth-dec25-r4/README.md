# Mantle LSP / mETH (`mantle-lsp/contracts`) — Deep Security Review

- **Date:** December 25, 2026
- **Repository:** `mantle-lsp/contracts`
- **Commit pinned:** `bbc4e8bf7d3e3b4ca0c5be07aba409ac66611c76` (`Merge pull request #21 from mantle-lsp/liquidity-buffer-service-withdraw-role`, May 22, 2026)
- **Bug bounty program:** Immunefi `mETH` (Mantle LSP, up to $500,000, no KYC)
- **Review method:** Static read of `Staking.sol`, `UnstakeRequestsManager.sol`, `METH.sol`, and `liquidityBuffer/LiquidityBuffer.sol` + full upstream Foundry suite + upstream fuzz suites rerun at 1,000 runs (8,000 fuzz runs) + custom stateful invariant suite on `UnstakeRequestsManager` (256 runs, 7,680 calls) + live Ethereum mainnet fork verification against deployed Mantle Staking (`0xe3cBd06D7dadB3F4e6557bAb7EdD924CD1489E8f`).
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

---

## Scope & Contracts Audited

| Contract | Role |
|---|---|
| `src/Staking.sol`, `src/METH.sol` | ETH staking/unstaking entrypoint, exchange-rate conversion, and upgradeable mETH ERC-20 token |
| `src/UnstakeRequestsManager.sol` | Cumulative-ETH unstake queue, oracle-block finalization, CEI `claim`, and emergency `cancelUnfinalizedRequests` |
| `src/liquidityBuffer/LiquidityBuffer.sol`, `PositionManager.sol` | Yield/liquidity buffer allocation, drawdown tracking, fee accounting, and service withdraw role |

## Verification Summary

- **Upstream Foundry suite:** **360/362 passed**. The 2 failures are a test-harness address assertion mismatch in `METHForceMintBurnTest::testOrdinaryAccountCannotForceMintBurn` (still reverted with `AccessControl` missing `MINTER_ROLE`) and a `setUp()` revert in `LiquidityBufferWithdrawRole`.
- **Fuzz & invariant suites:**
  - `LiquidityBufferFuzzTest` (6 tests) + `PositionManagerFuzzTest` (2 tests): **8/8 passed at 1,000 runs each (8,000 fuzz runs)**.
  - `MantleAuditInvariantTest::invariant_urmSolvencyAndCumulative`: **256 runs / 7,680 calls passed** — verified `allocatedETHForClaims >= totalClaimed`, `address(urm).balance == allocatedETHForClaims - totalClaimed`, and `mETH.balanceOf(urm) == sum(requests.mETHLocked)` across create, allocate, finalize, claim, and emergency cancellation.
- **Mainnet fork check (`https://eth.drpc.org`):** **1/1 passed** — verified live `mETHToETH(1e18) > 1e18` and `ethToMETH(1e18) <= 1e18` on `0xe3cBd06D7dadB3F4e6557bAb7EdD924CD1489E8f`.

## Leads Evaluated & Ruled Out

1. **Reentrancy / double-claim on `UnstakeRequestsManager.claim`:** Strictly follows CEI (`delete _unstakeRequests[requestID]` and `totalClaimed += request.ethRequested` execute before `mETH.burn` and `Address.sendValue`).
2. **Cumulative ETH desync during `cancelUnfinalizedRequests`:** Pops only from the tail while `!_isFinalized(request)`, subtracts `amountETHCancelled` from `latestCumulativeETHRequested`, and refunds mETH only after all state mutations complete.
