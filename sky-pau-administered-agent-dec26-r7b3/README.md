# Sky PAU Administered Agent (`sky-ecosystem/pau-administered-agent`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `sky-ecosystem/pau-administered-agent`
- **Commit pinned:** `6d096227873fbf8a854ca816973fde9378681c6d` (`feat: Add script (#9)`)
- **Bug bounty program:** Immunefi `sky` (Sky / MakerDAO, up to $10,000,000, no KYC)
- **Review method:** Complete line-by-line static read of all core contracts — `src/AdministeredAgent.sol` (227 lines) and `src/AdministeredAgentFactory.sol` (23 lines) — plus full upstream Foundry unit & integration suites, custom 7,680-call stateful invariant suite, 2,000-run fuzz suite, and live Ethereum mainnet fork verification.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry suite:** **80/80 passed** (`AdministeredAgent_UnitTests` 58/58, `AdministeredAgentInit_Unit_Tests` 18/18, `AdministeredAgent_IntegrationTests` 3/3, `AdministeredAgentFactory_UnitTests` 1/1).
- **Custom stateful invariant suite (`R7B3AdministeredAgentAuditTest::invariant_roleIntegrityAndNoAdminBrick`):** **256 runs / 7,680 calls / 0 reverts** across `tryAddAdmin`, `tryRemoveAdmin`, `tryGrantorOp`, `tryRevokerOp`, `tryActorRole`, and `tryCall` (including self-call escalation probes).
  - Verified zero unauthorized role mutations or executions (`unauthedSuccesses == 0`), `adminCount() >= 1` (cannot brick contract with zero admins), and `address(0)` never present in any role set.
- **Custom fuzz test (`testFuzz_factorySaltIsolationAndSelfCallGuard`):** **2,000/2,000 runs passed** across randomized deployers and `CREATE2` salts, verifying cross-deployer salt isolation, `InvalidTarget` self-call blocking, and `NoAdminsRemaining` last-admin protection.
- **Live Ethereum mainnet fork (`testFork_liveMainnetBatchCallWETH`):** **Passed** on live Ethereum mainnet fork (`https://ethereum-rpc.publicnode.com`), deploying via `AdministeredAgentFactory` and executing an atomic `batchCall` (`WETH.deposit` + `WETH.withdraw`) against live mainnet `WETH` (`0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2`).
- **Static review notes:** Role separation strictly partitions `admin`, `grantor` (`addActor` only), `revoker` (`removeActor` only), and `actor` (`call`/`batchCall`/`sendValue` only). Both `call` and `batchCall` enforce `target != address(this)`, preventing self-call privilege escalation, and `AdministeredAgentFactory.deploy` scopes `CREATE2` salts by `keccak256(abi.encode(msg.sender, salt))` to prevent deployment front-running.
