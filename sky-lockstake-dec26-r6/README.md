# Sky Lockstake Engine (`sky-ecosystem/lockstake`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `sky-ecosystem/lockstake`
- **Commit pinned:** `e389dc18fa21b5ae460714522a9f484d0b1b9f30` (`Add LockstakeCappedOsmWrapper (#76)`)
- **Bug bounty program:** Immunefi `sky` (Sky / MakerDAO, up to $10,000,000, no KYC)
- **Review method:** Complete static read of `src/LockstakeEngine.sol` (426 lines), `src/LockstakeCappedOsmWrapper.sol` (149 lines), and `src/LockstakeSky.sol` (146 lines) + upstream Foundry & mainnet fork suites (with unified `forge-std` remapping) + 4,000 custom fuzz runs.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry & mainnet fork suite (`ETH_RPC_URL=https://ethereum-rpc.publicnode.com`):** **78/83 passed** across 7 suites:
  - `LockstakeClipperTest`: **66/66 passed**
  - `LockstakeEngineIntegrationTest`: **1/1 passed** (stateful mainnet-fork invariant across `open`, `lock`, `free`, `draw`, `wipe`, `selectVoteDelegate`, `selectFarm`, `kick`, `take`, `yank`, `warp`)
  - `LockstakeSkyTest`: **2/2 passed**
  - `LockstakeCappedOsmWrapperTest`: **9/10 passed** (1 live-head fork drift in `testUpdateOsm`)
  - 4 remaining failures are non-code env/fork issues: 2 historical archive RPC 403s (`LockstakeEngineTest`, `LockstakeMigratorTest`) and 2 pre-upgrade mainnet permission checks (`LockstakeClipperUpdateTest`).
- **Custom fuzz suite (`R6LockstakeFuzzTest`):** **2/2 passed (4,000 total fuzz runs)**
  - `testFuzz_cappedOsmNeverExceedsCap`: **2,000 fuzz runs** verifying `peek`, `peep`, and `read` never exceed `cap` and properly revert when `has == false`.
  - `testFuzz_lsskyNonTransferableAndSupplyExact`: **2,000 fuzz runs** verifying exact `totalSupply` conservation, self-address rejection, and allowance-checked burn on `LockstakeSky`.
- **Static review notes:** `LockstakeEngine.onKick` / `onTake` / `onRemove` are strictly `auth`-gated, unwind vote delegation and farm stake before burning `lssky`, and compute liquidation exit-fee burn `min(sold * fee / (WAD - fee), left)` safely without underflow. `LockstakeCappedOsmWrapper` enforces `toll` on all price readers and caps both `peek` and `peep` at `cap`.
