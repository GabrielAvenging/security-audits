# Sky MomsAuthority (`sky-ecosystem/moms-authority`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `sky-ecosystem/moms-authority`
- **Commit pinned:** `21ba3a62c32002b4462a12adb761372662948cbc` (`Add Certora specs`)
- **Bug bounty program:** Immunefi `sky` (Sky / MakerDAO, up to $10,000,000, no KYC)
- **Review method:** Complete line-by-line static read of `src/MomsAuthority.sol` (89 lines) + full upstream Foundry & mainnet fork suite + 7,680-call custom stateful invariant suite + 2,000-run fuzz suite.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry & mainnet fork suite (`ETH_RPC_URL=https://ethereum-rpc.publicnode.com`):** **18/18 passed** (0 failed, 0 skipped), including live Chainlog Mom coverage (`test_init_coversEveryChainlogMom`), `chief` hat-change tests, and upstream `testFuzz_canCall`.
- **Custom fuzz & stateful invariant suite (`R6MomsAuthorityInvariantTest`):** **2/2 passed**
  - `invariant_canCallAndBudsExact`: **256 runs / 7,680 calls / 0 reverts** across `kiss`, `dissByOwner`, `dissByAuth`, and `toggleAuth`. Verified exact truth table `canCall(a) == (buds[a] == 1 || authority.canCall(a, dst, sig))`.
  - `testFuzz_unauthorizedKissAndDissRevert`: **2,000 fuzz runs** verifying `only-owner` on `kiss` and `not-authorized` on `diss`.
- **Static review notes:** `buds[src] == 1` short-circuits before `authority.canCall` so emergency multisigs remain operational even if the forwarded authority reverts; `kiss` is strictly `owner`-only (requiring governance pause delay) while `diss` also permits immediate removal by `authority` (the chief's hat).
