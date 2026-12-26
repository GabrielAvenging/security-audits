# Sky USDS Core Token & Exchanger (`sky-ecosystem/usds`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `sky-ecosystem/usds`
- **Commit pinned:** `d65551dbc11cfe1afcc4718ab790663b99d766af` (`Merge pull request #19 from makerdao/l2`)
- **Bug bounty program:** Immunefi `sky` (Sky / MakerDAO, up to $10,000,000, no KYC)
- **Review method:** Complete line-by-line static read of all 3 core contracts — `src/Usds.sol` (264 lines), `src/DaiUsds.sol` (84 lines), and `src/UsdsJoin.sol` (63 lines) — plus full upstream Foundry test suite, custom 7,680-call stateful invariant suite, 2,000-run EIP-2612 permit fuzz, and live Ethereum mainnet `DaiUsds` fork test.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry suite:** **53/53 passed** across all 5 suites (0 failed, 0 skipped):
  - `UsdsTest`: 49/49 passed (including 256-run fuzz suites for permit, transfer, transferFrom, mint/burn, and UUPS upgrade)
  - `DaiUsdsTest`, `UsdsJoinTest`, `DeploymentTest`, `L2DeploymentTest`: 4/4 passed
- **Custom stateful invariant suite (`R7UsdsInvariantTest`):** **256 runs / 7,680 calls / 0 reverts** across `mint`, `transfer`, and `burn`.
  - Verified `totalSupply == sum(balances)`, `totalSupply == ghostMinted - ghostBurned`, and zero balance at `address(0)` and `address(usds)`.
- **Custom fuzz test (`testFuzz_permitAndTransferFrom`):** **2,000/2,000 runs passed** across EIP-712 permit signing, nonce consumption, and `transferFrom` spending.
- **Live Ethereum mainnet fork (`testFork_liveMainnetDaiUsdsRoundTrip`):** **Passed** against live `DaiUsds` (`0x3225737a9Bbb6473CB4a45b7244ACa2BeFdB276A`), verifying atomic 1:1 `DAI -> USDS -> DAI` conversion and exact `USDS.totalSupply()` delta conservation.
- **Static review notes:** `Usds` disables implementation initializers in the constructor, guards UUPS upgrades via `auth`, computes `DOMAIN_SEPARATOR` dynamically from `block.chainid`, rejects `address(0)` and `address(this)` recipients, and checks `owner != address(0)` before `ecrecover` / ERC-1271 `staticcall`. `UsdsJoin` uses checked `RAY * wad` arithmetic, and `DaiUsds` asserts matching `vat` addresses in its constructor.
