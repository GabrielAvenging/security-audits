# Sky DSS Lite PSM (`sky-ecosystem/dss-lite-psm`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `sky-ecosystem/dss-lite-psm`
- **Commit pinned:** `93d5059f99e73c49092551571c510d50b06fce11` (`Fix USDC fork tests and Certora call resolution in DaiJoin (#25)`)
- **Bug bounty program:** Immunefi `sky` (Sky / MakerDAO, up to $10,000,000, no KYC)
- **Review method:** Complete line-by-line static read of `src/DssLitePsm.sol` (519 lines) and `src/DssLitePsmMom.sol` (136 lines) + upstream integration tests + 2,000-run fuzz suite + 7,680-call stateful invariant suite + live Ethereum mainnet LitePSM USDC fork check.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream integration suite:** `DssLitePsmMomTest` and `DssLitePsmUsdcTest` target historical Ethereum mainnet block `20384902`; 16/37 passed on public `eth.drpc.org` before hitting public-tier HTTP 429 rate limits.
- **Custom fuzz & stateful invariant suite (`R6DssLitePsmInvariantTest`):** **3/3 passed**
  - `invariant_accountingSolvencyAndFeeConservation`: **256 runs / 7,680 calls / 0 reverts** across `sellGem`, `buyGem`, `sellGemNoFee`, `buyGemNoFee`, `fill`, `trim`, and `chug`. Verified the exact accounting conservation law `cash + pocketWad - art == unchuggedFees` and exact `vow` surplus crediting.
  - `testFuzz_feeAndHaltBoundaries`: **2,000 fuzz runs** across `tin` and `tout` in `[0, WAD]` and `DssLitePsmMom.halt(BOTH)` enforcement.
- **Ethereum mainnet fork test (`https://ethereum-rpc.publicnode.com`):** Verified live mainnet `DssLitePsm` USDC (`0xf6e72Db5454dd049d0788e411b06CfAF16853042`) reports `dec() == 6`, `live() == 1`, and satisfies live solvency `cash + pocketWad >= art`.
- **Static review notes:** `rush()` and `gush()` enforce `rate == RAY` before minting/burning Dai; `tin` and `tout` are strictly bounded to `<= WAD` or `HALTED`; `cut()` caps fee chugging at `min(cash, cash + pocketWad - art)` so fees cannot drain pre-minted Dai backing.
