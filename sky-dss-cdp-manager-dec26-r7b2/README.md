# Sky DSS CDP Manager (`sky-ecosystem/dss-cdp-manager`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `sky-ecosystem/dss-cdp-manager`
- **Commit pinned:** `95eb088495239d6033e4ff4ccc28427adb20500b` (`dapp upgrade dss-deploy`)
- **Bug bounty program:** Immunefi `sky` (Sky / MakerDAO, up to $10,000,000, no KYC)
- **Review method:** Complete line-by-line static read of `src/DssCdpManager.sol` (275 lines — `UrnHandler` and `DssCdpManager`) and `src/GetCdps.sol` (59 lines), full upstream Foundry test suite (after deduplicating nested dapphub remappings), custom 7,680-call stateful invariant suite, 2,000-run fuzz suite, and live Ethereum mainnet `CDP_MANAGER` fork test.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry suite (`DssCdpManagerTest`):** **20/20 non-legacy tests passed** (0 failed; legacy dapphub `testFail*` tests omitted on Foundry 1.9.0).
- **Custom stateful invariant suite (`R7CdpManagerAuditTest`):** **256 runs / 7,680 calls / 0 reverts** across `openCdp`, `giveCdp`, and `allowAndGive`.
  - Verified full doubly-linked list integrity for all users (`GetCdps.getCdpsAsc` exact mirror of `getCdpsDesc`, `asc.length == desc.length == count[u]`, `asc[0] == first[u]`, `asc[last] == last[u]`, `owns[id] == u`, and `sum(count[u]) == cdpi`).
- **Custom fuzz test (`testFuzz_openGiveAndListConsistency`):** **2,000/2,000 runs passed** across randomized multi-CDP opens and ownership transfers.
- **Live Ethereum mainnet fork (`testFork_liveMainnetDssCdpManager`):** **Passed** against live `CDP_MANAGER` (`0x5ef30b9986345249bc32d8928B7ee64DE9435E39`), verifying `Vat` wiring (`0x35D1b3F3D7966A1DFe207aa4514C12a259A0492B`), live `cdpi > 20,000`, and clean `open` linked-list state transition.
- **Static review notes:** `DssCdpManager` isolates each CDP in a dedicated `UrnHandler`, enforces `cdpAllowed` / `urnAllowed` on every mutating entry point, scopes `cdpCan` by `owns[cdp]` so prior delegations are automatically invalidated upon `give`, validates `ilks[cdpSrc] == ilks[cdpDst]` on `shift`, and guards `uint -> int` casts via `toInt`.
