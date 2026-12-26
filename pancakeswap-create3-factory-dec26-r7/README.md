# PancakeSwap CREATE3 Factory (`pancakeswap/pancake-create3-factory`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `pancakeswap/pancake-create3-factory`
- **Commit pinned:** `99b1663c999c5d926eb8593a017872c690553bf8` (`chore: remove deprecated Polygon zkEVM from README (#12)`)
- **Bug bounty program:** Immunefi `pancakeswap` (PancakeSwap, up to $1,000,000, no KYC)
- **Review method:** Complete line-by-line static read of all 3 core files — `src/Create3Factory.sol` (59 lines), `src/CustomizedProxyChild.sol` (44 lines), and `src/libraries/Create3.sol` (84 lines) — plus full upstream Foundry + BSC fork suite, custom 7,680-call stateful invariant suite, 2,000-run salt-determinism fuzz, and live BSC mainnet fork test.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry suite:** **15/15 passed** across `Create3FactoryTest` (13/13, including 256-run fuzz suites) and `Create3FactoryForkTest` (2/2, including `test_Deploy_OpenZeppelinERC20_LocalVsBscFork`).
- **Custom stateful invariant suite (`R7Create3InvariantTest`):** **256 runs / 7,680 calls / 0 reverts** across `deployUnique` and `deployWithInit`.
  - Verified zero ETH retained on `Create3Factory`, exact `computeAddress(salt)` prediction match, exact constructor/backrun ETH forwarding, and `deployedCount == nonce`.
- **Custom fuzz test (`testFuzz_addressIndependentOfCreationCode`):** **2,000/2,000 runs passed**, confirming deployed CREATE3 addresses depend solely on `salt` and are independent of creation bytecode and constructor arguments.
- **Live BSC mainnet fork (`testFork_liveBscDeployMatchesComputedAddress`):** **Passed** on live BSC mainnet RPC.
- **Static review notes:** `Create3Factory` uses `Ownable2Step`, `ReentrancyGuard`, and `onlyWhitelisted`, validates `creationCodeHash == keccak256(creationCode)` and `creationFund + afterDeploymentExecutionFund == msg.value`. `CustomizedProxyChild` restricts `deploy` to its immutable `parent` and bubbles up backrun revert data. `Create3.create3` enforces `codeSize(preCalculatedAddr) == 0` and `preCalculatedAddr == addr`, ensuring failed `create` calls revert cleanly. (Informational note: if a whitelisted deployer passes `afterDeploymentExecutionFund > 0` with an empty `afterDeploymentExecutionPayload`, that ETH remains in `CustomizedProxyChild`; strictly caller-self-inflicted.)
