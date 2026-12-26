# Metric Authority Contracts (`Metricxyz/authority-contracts`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `Metricxyz/authority-contracts`
- **Commit pinned:** `1fe8801b33b5c19a65259cd69c8718effc5e1f6d` (`Sync from authority@deabd86`)
- **Bug bounty program:** Immunefi `metric` (Metric, up to $500,000, no KYC)
- **Review method:** Complete line-by-line static read of all 4 contracts (245 lines total: `RolesAuthority.sol`, `ProtocolPauseHelper.sol`, `ImmutableAppPoolHelper.sol`, `IProtocolPauseHelper.sol`) + upstream Foundry suite + 4,000-run custom fuzz suite.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry suite:** **22/22 passed** across 3 suites (`ImmutableAppPoolHelperTest`: 15, `ProtocolPauseHelperTest`: 5, `RolesAuthorityTest`: 2).
- **Custom fuzz suite (`R5AuthorityFuzzTest`):** **4,000 runs** (2 tests × 2,000 runs):
  - `testFuzz_roleCapabilityIsolation`: verified 256-bit role bitmask isolation across all `uint8` roles, target addresses, and selectors (default deny, disjoint role deny, grant, and revoke).
  - `testFuzz_nonOwnerCannotMutateRolesOrCaps`: verified unauthorized callers always revert with `Auth_Unauthorized()`.
- **Static review notes:** `ProtocolPauseHelper` separates pauser and unpauser whitelists and validates `POOL_FACTORY.isPool(pool)` before forwarding transitions; `ImmutableAppPoolHelper` restricts asymmetry overrides to registered immutable APP pools and current `poolAdmin(pool)`.
