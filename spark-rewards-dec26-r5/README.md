# Spark Rewards (`sparkdotfi/spark-rewards`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `sparkdotfi/spark-rewards`
- **Commit pinned:** `77bc191d027d33399440c49831a4f6700ccfe7b7` (`Add Avalanche deployment (#18)`)
- **Bug bounty program:** Immunefi `sparklend` (Spark / Phoenix Labs, up to $5,000,000, no KYC)
- **Review method:** Complete line-by-line static read of `src/SparkRewards.sol` (111 lines) + full upstream Foundry suite + 7,680-call stateful invariant suite + live Ethereum mainnet fork test against deployed `SparkRewards`.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry suite:** **23/23 passed** across 5 suites (0 failed, 0 skipped), including file-based multi-user/multi-token/multi-epoch Merkle E2E and fuzz tests.
- **Custom stateful invariant suite (`R5SparkRewardsInvariantTest`):** **256 runs / 7,680 calls / 0 reverts** across incremental reward accrual (root updates), user claims, and epoch close/reopen toggles.
  - Verified `cumulativeClaimed[u] <= entitled[u]`, `balanceOf[u] == cumulativeClaimed[u]`, and exact wallet outflow conservation.
- **Ethereum mainnet fork test (`https://eth.drpc.org`):** Verified live `SparkRewards` (`0xbaf21A27622Db71041Bd336a573DDEdC8eB65122`) configured `wallet`, non-zero `merkleRoot`, and rejection of invalid proofs.
- **Static review notes:** Double-hashed leaf encoding blocks Merkle second-preimage attacks; CEI updates `cumulativeClaimed` prior to `safeTransferFrom`; `expectedMerkleRoot` prevents root-update front-running with stale proofs.
