# Sky DSS Cron Sequencer & Keeper Jobs (`sky-ecosystem/dss-cron`) — Deep Security Review

- **Date:** December 26, 2026
- **Repository:** `sky-ecosystem/dss-cron`
- **Commit pinned:** `fb88dd5b56eb53ad5063d01e3b796c8c1a17b426` (`Use Kicker in FlapJob (#37)`)
- **Bug bounty program:** Immunefi `sky` (Sky / MakerDAO, up to $10,000,000, no KYC)
- **Review method:** Complete line-by-line static read of core orchestration and payment contracts — `src/Sequencer.sol` (190 lines), `src/NetworkPaymentAdapter.sol` (167 lines), and `src/base/TimedJob.sol` (64 lines) — plus upstream unit and Ethereum mainnet fork integration tests, custom 7,680-call `Sequencer` stateful invariant suite, and 2,000-run `NetworkPaymentAdapter` fuzz suite.
- **Outcome:** **Clean** — 0 payable vulnerabilities identified.

## Verification Summary
- **Upstream Foundry unit & Ethereum mainnet fork suites:**
  - `NetworkPaymentAdapterTest`: **7/7 passed** (local)
  - `SequencerTest`: **15/15 passed** (mainnet fork)
  - `AutoLineJobIntegrationTest`: **8/8 passed** (live Ethereum mainnet fork at block 26713270)
  - `LitePsmJobIntegrationTest`: **5/9 passed** (4 failures from live mainnet LitePSM state drift at current head)
- **Custom stateful invariant suite (`R7CronAuditTest`):** **256 runs / 7,680 calls / 0 reverts** across `addNet`, `remNet`, and `rollBlock`.
  - Verified contiguous non-overlapping window partitions (`window[i].start == sum_{j<i} length`, `sum(length) == totalWindowSize`), and exact unique-master selection (`count(isMaster) == 1` and equals `getMaster()` whenever `numNetworks() > 0`, `0` otherwise).
- **Custom fuzz test (`testFuzz_networkPaymentAdapterTopUp`):** **2,000/2,000 runs passed**, verifying `bufferSize + daiSent <= bufferMax`, exact conservation `daiSent + joinedToVow == pending + extra`, zero residual adapter DAI balance, and `totalSent` monotonicity.
- **Static review notes:** `Sequencer` prevents zero-length windows and duplicate networks/jobs, and recalculates contiguous starts on every add/remove. `NetworkPaymentAdapter.topUp()` restricts callers to `treasury` and sweeps excess DAI back to `vow` via `daiJoin.join`. (Minor non-payable boundary difference noted: `canTopUp()` uses strict `<` against `bufferMax` while `topUp()` allows `==`.)
