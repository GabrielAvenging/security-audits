# Lido Clutch (`lidofinance/clutch`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `lidofinance/clutch`
- **Commit pinned:** `18614bd71b940cf005206e8f69aa15f83469ba18` (`Merge pull request #79 from lidofinance/docs/2026-11-19-adr-012-and-agents-prune`)
- **Bug bounty program:** Immunefi `lido` (Lido, up to $2,000,000, no KYC, no submission fee)
- **Review method:** Complete line-by-line static read of `src/factory/UniversalFactory.sol` (157 lines) and `src/exec/SafeExec.sol` (85 lines) + 2,000-run fuzz suite + 7,680-call stateful invariant suite + Ethereum mainnet fork check.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream rehearsal suite:** Upstream `test/UniversalFactory.t.sol` (`UniversalFactoryRehearsal`) pins historical Ethereum mainnet block `26249900`, which requires an authenticated archive RPC (public non-archive RPCs reject historical state lookups with `-32602`). Core contract behavior was verified directly via standalone unit, fuzz, invariant, and live-head mainnet fork tests.
- **Custom fuzz & stateful invariant suite (`R6ClutchInvariantTest`):** **4/4 passed**
  - `invariant_epochAndPolicyVersionMonotonicAndExact`: **256 runs / 7,680 calls / 0 reverts** across `raiseCounter`, `applyActionMotion`, and `applyPolicyMotion`. Verified exact epoch tracking, exact `policyVersion` increment on modifier-targeted writes only, and exact write execution count.
  - `testFuzz_accessControlAndValidation`: **2,000 fuzz runs** verifying `NotTrustedCaller`, `NotExecutor`, `NotAllowedToRaiseCounter`, `StaleCounter`, `UnknownModifier`, and `StalePolicyVersion`.
  - `test_emptyReturnAndFalseReturnRevert`: Verified that EOA / empty-return or `false`-returning modifier calls revert with `WriteFailed(i)`.
- **Ethereum mainnet fork test (`https://ethereum-rpc.publicnode.com`):** Verified `UniversalFactory` instantiation wired to live Lido Aragon Voting (`0x2e59A20f205bB85a89C53f1936454680651E618e`) and Easy Track `EVMScriptExecutor` (`0xFE5986E06210aC1eCC1aDCafc0cc7f8D63B3F977`), confirming live code presence and counter-raise authorization.
- **Static review notes:** `applyMotion` follows CEI by incrementing `policyVersion` before external modifier calls, hardcodes plain `Call` (`operation = 0`, `value = 0`, `shouldRevert = true`), bounds write count to `MAX_WRITES = 64`, and validates 32-byte `bool(true)` return data so empty-code targets cannot silently succeed.
