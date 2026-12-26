# Sky Cross-Chain SSR Oracle (`sky-ecosystem/xchain-ssr-oracle`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `sky-ecosystem/xchain-ssr-oracle`
- **Commit pinned:** `4a23d1f826e32b0bf92a71436dd00ec8dfadef59` (`Add audit reports for LZForwarder (#48)`)
- **Bug bounty program:** Immunefi `sky` (Sky, up to $10,000,000, no KYC)
- **Review method:** Complete static read of `SSROracleBase.sol` (148 lines), `SSRAuthOracle.sol` (72 lines), `SSRMainnetOracle.sol` (35 lines), `SSROracleForwarderBase.sol` (59 lines), `SSROracleForwarderLZ.sol` (61 lines), `SSRChainlinkRateProviderAdapter.sol` (54 lines), and `SSRBalancerRateProviderAdapter.sol` (29 lines) + upstream unit tests + 7,680-call stateful invariant suite + live Ethereum mainnet `sUSDS` fork test.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry unit suite:** **34/34 passed** across 4 suites (`SSRAuthOracleTest`: 12, `SSRMainnetOracleTest`: 17, `SSRChainlinkRateProviderAdapterTest`: 3, `SSRBalancerRateProviderAdapterTest`: 2). Upstream cross-chain integration tests in `test/*Integration*` were skipped due to a nested `lib/xchain-helpers` OpenZeppelin `Ownable` constructor mismatch under Foundry 1.9.
- **Custom stateful invariant suite (`R5SSROracleInvariantTest`):** **256 runs / 7,680 calls / 0 reverts** across time warps, valid `setSUSDSData` rate updates, and adversarial out-of-order replay attempts (`rho - 1`).
  - Verified strictly monotonic `getConversionRate()`, out-of-order replay rejection, and approximation ordering (`linear <= binomial <= exact + 2 wei`).
- **Ethereum mainnet fork test (`https://eth.drpc.org`):** Verified `SSRMainnetOracle.refresh()` against live Mainnet `sUSDS` (`0xa3931d71877C0E7a3148CB7Eb4463524FEc27fbD`) and monotonic 30-day rate projection.
- **Static review notes:** `SSRAuthOracle.setSUSDSData` enforces `rho <= block.timestamp`, strictly increasing `rho`, non-decreasing `chi`, and `chi <= _rpow(maxSSR, dt) * prevChi / RAY`, bounding cross-chain bridge/provider blast radius.
