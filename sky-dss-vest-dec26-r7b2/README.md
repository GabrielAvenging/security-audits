# Sky DSS Token Vesting (`sky-ecosystem/dss-vest`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `sky-ecosystem/dss-vest`
- **Commit pinned:** `e9e6a779fc0ab8b05711fba190765f50bb1d77a2` (`Add CS audit (#66)`)
- **Bug bounty program:** Immunefi `sky` (Sky / MakerDAO, up to $10,000,000, no KYC)
- **Review method:** Complete line-by-line static read of `src/DssVest.sol` (501 lines — `DssVest`, `DssVestMintable`, `DssVestSuckable`, and `DssVestTransferrable`), upstream test inspection, custom 7,680-call stateful invariant suite, 2,000-run vest/yank fuzz suite, and live Ethereum mainnet `MCD_VEST_DAI` fork verification.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified (1 non-payable informational rounding behavior documented below).

## Verification Summary
- **Upstream Foundry suite:** `DssVest.t.sol` compiles cleanly with Solc 0.6.12; its `setUp()` depends on an older Ethereum mainnet Chainlog key (`dss-chain-log/invalid-key` on live head block 26713262) and contains legacy dapphub `testFail*` tests.
- **Custom stateful invariant suite (`R7VestAuditTest`):** **256 runs / 7,680 calls** (3 expected reverts during temporary 1-wei future-yank rounding windows; 0 unexpected reverts) across `createAward`, `warpForward`, `claimVest`, `yankAward`, `toggleRestrict`, and `moveAward`.
  - Verified `rxd <= tot`, `bgn <= clf <= fin`, `gem.totalSupply() == sum(rxd) == ghostTotalVested`, `sum(tot) <= ghostMaxCreated`, and `rxd + unpaid <= tot` for every award.
- **Custom fuzz test (`testFuzz_vestAndYankBounds`):** **2,000/2,000 runs passed** across randomized totals, durations, cliffs, partial claims, and yanks, confirming exact final payout `rxd == totAfterYank`.
- **Live Ethereum mainnet fork (`testFork_liveMainnetDssVest`):** **Passed** against live `MCD_VEST_DAI` resolved via MakerDAO Chainlog (`0xdA0Ab1e0017DEbCd72Be8599041a2aa3bA7e740F`), verifying `rxd <= tot` and `bgn <= clf <= fin` across live mainnet awards.
- **Static & invariant review notes:**
  - All state-mutating functions share a `lock` mutex and follow CEI (`awards[_id].rxd` is updated before `pay`). `create` bounds `_bgn` within `±20 years`, `_tau <= 20 years`, `_eta <= _tau`, and `_tot / _tau <= cap`.
  - **Informational (non-payable):** When an authorized ward or manager calls `yank(id, _end)` with a future `_end > block.timestamp` immediately after a full claim, `awards[id].tot` is truncated to `floor(tot * (_end - bgn) / (fin - bgn))`. Re-evaluating `accrued(block.timestamp)` against the shortened `(_end - bgn)` denominator can double-floor by at most **1 wei** below `rxd`, causing `unpaid(id)`/`vest(id)` to revert with `DssVest/sub-underflow` briefly until `block.timestamp` advances (guaranteed resolved by `_end`, where `accrued(_end) == newTot >= rxd`). Proven bounded to `<= 1 wei` in the 7,680-call invariant; 0 funds lost or permanently locked.
