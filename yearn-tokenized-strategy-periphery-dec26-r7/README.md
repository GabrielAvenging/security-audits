# Yearn Tokenized Strategy Periphery & Dutch Auctions (`yearn/tokenized-strategy-periphery`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `yearn/tokenized-strategy-periphery`
- **Commit pinned:** `1e334fbdd5955a50c085ec3662c6051efb7fc615` (`Merge pull request #110 from yearn/chore/tokenized-strategy-v3.1.1`)
- **Bug bounty program:** Immunefi `yearnfinance` (Yearn Finance, up to $200,000, no KYC)
- **Review method:** Complete line-by-line static read of `src/Auctions/Auction.sol` (675 lines) and `src/Bases/HealthCheck/BaseHealthCheck.sol` (193 lines) + upstream Ethereum mainnet fork suite + custom 7,680-call stateful invariant suite + 2,000-run price-decay fuzz + live Ethereum mainnet `USDC/WETH` auction fork test.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry mainnet fork suite (`--fork-url https://ethereum-rpc.publicnode.com`):** **251/256 passed** across 25+ suites (4 failures in `CommonTriggerTest` require `--ffi` for Vyper vault deployment; 1 failure in `AuctionSwapperTest` is a revert-reason mismatch on `test_kickAuction_selfAddressRevertsWithoutProtectedTokenEntry`).
- **Custom stateful invariant suite (`R7AuctionInvariantTest`):** **256 runs / 7,680 calls / 0 reverts** across `fundAndKick` and `takePartial`.
  - Verified exact `want` proceeds delivered to `receiver`, zero `want` trapped in `Auction`, and exact `from` token conservation.
- **Custom fuzz test (`testFuzz_priceMonotonicallyNonIncreasing`):** **2,000/2,000 runs passed**, confirming step-decay Dutch auction pricing is monotonically non-increasing across the entire 24-hour window.
- **Live Ethereum mainnet fork (`testFork_liveMainnetUsdcWethAuctionCycle`):** **Passed** against live mainnet `USDC` (`0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48`) and `WETH` (`0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2`), verifying kick, 2-hour decay, full take, proceeds delivery, and settlement.
- **Static review notes:** `Auction._take` uses `nonReentrant`, rejects `needed == 0`, supports flash-take callbacks before pulling `want` directly to `receiver`, and settles `kicked = 0` on full take. CoW Protocol ERC-1271 `isValidSignature` blocks calls while `_reentrancyGuardEntered()`, validates the live `COW_SETTLEMENT.domainSeparator()`, enforces `feeAmount == 0`, `buyAmount >= paymentAmount`, `receiver`, `validTo`, and `erc20` balance types. All governance parameter setters reject changes while any auction is active.
