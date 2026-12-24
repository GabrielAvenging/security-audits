# Security Audits

Public collection of defensive secure source-code reviews, including independent limited reviews, recorded baseline tests, and bounded reviews.

| Audit | Target | Commit / range | Date |
|---|---|---|---|
| [MoneroOcean/nodejs-pool](./moneroocean-nodejs-pool/) | https://github.com/MoneroOcean/nodejs-pool | `d56fdbc873fd9d82abce52c6f78fe5cef80dd86c` | 2026-10-27 |
| [GMX V2 (gmx-synthetics)](./gmx-v2/) | https://github.com/gmx-io/gmx-synthetics | `a85ea3491c19c93bb4b5a002d9b358fb769b7849` | 2026-10-27–28 |
| [Twyne](./twyne/) | https://github.com/0xTwyne/twyne-contracts-v1 | `beb4bf15a70b1a8abcf7e17e8a08f556ee5f84ab` | 2026-10-28–29 |
| [Enzyme Finance Protocol Onyx](./enzyme-onyx/) | https://github.com/enzymefinance/protocol-onyx | `b98576f` → in-scope pins `61ef53d` / `7b48d24` | 2026-11-05 |
| [OnRe Solana program](./onre/) | https://github.com/onre-finance/onre-sol | `1dbc6ec` → `c049083` | 2026-11-05 |
| [Origin Protocol ARM (limited review)](./origin-arm/) | https://github.com/OriginProtocol/arm-oeth | `3e36db1` | 2026-11-05 |
| [dHEDGE V2 (limited review)](./dhedge/) | https://github.com/dhedge/V2-Public | `ec35e7e` | 2026-11-05 |
| [GammaSwap DeltaSwap V2 (limited review)](./gammaswap/) | https://github.com/gammaswap/v2-deltaswap | `b20ce4d` | 2026-11-05 |
| [Nexus Mutual (limited review)](./nexus-mutual/) | https://github.com/NexusMutual/smart-contracts | `9e88562` on `release-candidate` | 2026-11-05 |
| [Flux Finance (limited review)](./flux-finance/) | https://github.com/flux-finance/contracts | docs review unpinned; setup inspection `05bba79` (tests not executed) | 2026-11-06 |
| [deBridge contracts-v1 (baseline test)](./debridge/) | https://github.com/debridge-finance/debridge-contracts-v1 | `2e9f9c7` | 2026-11-06 |
| [deBridge contracts-v1 (Nov 9 follow-up)](./debridge/#nov-9-2026-follow-up-passes) | https://github.com/debridge-finance/debridge-contracts-v1 | `2e9f9c7` | 2026-11-09 |
| [Raydium CP swap (bounded review)](./raydium-cp-swap/) | https://github.com/raydium-io/raydium-cp-swap | `3d69122` | 2026-11-09 |
| [Enzyme Onyx (Nov 9 bounded review)](./enzyme-onyx/#november-9-2026-bounded-review) | https://github.com/enzymefinance/protocol-onyx | `d8a522d` | 2026-11-09 |
| [Orca Whirlpools (bounded review)](./orca-whirlpools/) | https://github.com/orca-so/whirlpools | `cc683ec` | 2026-11-09 |
| [xORCA (bounded review)](./xorca/) | https://github.com/orca-so/xorca | `05fe66b` | 2026-11-09 |
| [tBTC v2 (bounded review)](./tbtc-v2/) | https://github.com/threshold-network/tbtc-v2 | `5d2af6c` | 2026-11-09 |
| [Twyne (Nov 9 follow-up)](./twyne/#november-9-2026-follow-up) | https://github.com/0xTwyne/twyne-contracts-v1 | `beb4bf1` | 2026-11-09 |
| [DeFi Saver v3 CurveUsd/LlamaLend swappers + Fluid (bounded diff review)](./defisaver/) | https://github.com/defisaver/defisaver-v3-contracts | `26146bf1` → `cae44d54` | 2026-11-14 |
| [Lista DAO Moolah (bounded review)](./lista-dao/) | https://github.com/lista-dao/moolah | `abf18896` → `284fb57` | 2026-11-20 |
| [DeFi Saver v3 strategy partial-execution (bounded follow-up)](./defisaver-nov20/) | https://github.com/defisaver/defisaver-v3-contracts | `cae44d54` → `c14d8e35` | 2026-11-20 |
| [GMTrade / gmx-solana (bounded review)](./gmtrade/) | https://github.com/gmsol-labs/gmx-solana | `d81a3e69` → `3e0a4115` | 2026-11-22 |
| [Sei Chain (bounded review)](./sei/) | https://github.com/sei-protocol/sei-chain | `f70ab582` → `1d3b8021` | 2026-11-22 |
| [Hermetica hBTC trading v2 (bounded review)](./hermetica/) | https://github.com/hermetica-fi/hermetica-contracts | `5e13e43` → `4e473be` | 2026-11-22 |
| [c-ares PR #1408 (merged hardening fix)](./c-ares-pr-1408/) | https://github.com/c-ares/c-ares | merge `3a87f9aa` (PR #1408) | 2026-11-09 → merged 2026-11-29 |
| [Lista DAO Moolah V3 fixed-term markets (deep review)](./lista-dao-dec17/) | https://github.com/lista-dao/moolah | `a43f8e62` (PR #268 merge) | 2026-12-17 |
| [DeFi Saver v3 restored legacy contracts (deep review)](./defisaver-dec17/) | https://github.com/defisaver/defisaver-v3-contracts | `25b93726` | 2026-12-17 |
| [Lido Lend core, markets, and IRM (deep review)](./lido-lend-dec17/) | https://github.com/lidofinance/lend-markets | `f756655d` (deployed; pins lend `422d589f`, lend-irm `566d31f7`) | 2026-12-17 |
| [Lido core v4.1.0 DSM delta + CircuitBreaker (deep review)](./lido-dec17/) | https://github.com/lidofinance/core | `v4.1.0` `1440c830` (delta from `v4.0.1`); circuit-breaker `1.0.0` `6829a5a9` | 2026-12-17 |
| [Lido vaults-wrapper v1.1.0 (deep review)](./lido-vaults-wrapper-dec17/) | https://github.com/lidofinance/vaults-wrapper | `v1.1.0` (`e7c68c71`) | 2026-12-17 |
| [Monero (deep review)](./monero-dec18/) | https://github.com/monero-project/monero | `ac5ef17c0a7e0a857e8ee3a575487d5108469190` (`master`) | 2026-12-18 |
| [Mozilla NSS (deep review)](./mozilla-nss-dec18/) | https://github.com/nss-dev/nss | `e07e05525d0a3c314195dbf31e525e0f44955670` (`master`) | 2026-12-18 |
| [Lido Community Staking Module (mainnet/vote-207)](./lido-csm-dec24/) | https://github.com/lidofinance/community-staking-module | `mainnet/vote-207` (`db1bb6d4`) | 2026-12-24 |
| [Lido Dual Governance (v1.1.0)](./lido-dual-governance-dec24/) | https://github.com/lidofinance/dual-governance | `v1.1.0` (`ba9dfc92`) | 2026-12-24 |
| [Lido Easy Track (v4.0.0)](./lido-easy-track-dec24/) | https://github.com/lidofinance/easy-track | `v4.0.0` (`55108942`) | 2026-12-24 |
| [Lido Stonks (v2.0.0)](./lido-stonks-dec24/) | https://github.com/lidofinance/stonks | `v2.0.0` (`a7812a48`) | 2026-12-24 |
| [Lido Vesting Escrow](./lido-vesting-escrow-dec24/) | https://github.com/lidofinance/lido-vesting-escrow | `2d53525f` | 2026-12-24 |
| [Lido Governance Crosschain Bridges](./lido-governance-crosschain-bridges-dec24/) | https://github.com/lidofinance/governance-crosschain-bridges | `ad77e31d` | 2026-12-24 |
| [Balancer ReCLAMM](./balancer-reclamm-dec24/) | https://github.com/balancer/reclamm | `6a13f2c9` | 2026-12-24 |
| [Balancer v3 (Vault & CLR Hooks)](./balancer-v3-dec24/) | https://github.com/balancer/balancer-v3-monorepo | `2b9ce4b1` | 2026-12-24 |
| [Gnosis Chain OmniBridge](./gnosis-omnibridge-dec24/) | https://github.com/gnosischain/omnibridge | `009202cf` | 2026-12-24 |
| [Succinct SP1 (Verifier & zkVM Lib)](./succinct-sp1-dec24/) | https://github.com/succinctlabs/sp1 | `7534b7c8` | 2026-12-24 |
| [OlympusDAO (`olympus-v3`, deep fuzz)](./olympus-v3-dec24-deep/) | https://github.com/OlympusDAO/olympus-v3 | `3ff314d49fceba2d21add50073c0b20d7796e65c` | 2026-12-24 |
| [Extra Finance (`xlend-contracts`, deep fuzz)](./extrafi-xlend-dec24-deep/) | https://github.com/ExtraFi/xlend-contracts | `9c0c5aaac7c87f733884e3316a394e209b23241f` | 2026-12-24 |
| [Hashflow (`x-protocol`, deep fuzz)](./hashflow-x-protocol-dec24-deep/) | https://github.com/hashflownetwork/x-protocol | `e41cfaadac7d9bacfa368be904a93bd98b5a2df6` | 2026-12-24 |
| [Mt Pelerin Bridge v2 (bounded review)](./mtpelerin-bridge-v2-dec24-deep/) | https://github.com/MtPelerin/bridge-v2 | `1126cfca433dcd92882795e8c44d0995776e03f4` | 2026-12-24 |
| [Yearn Finance (`tokenized-strategy` v3.1.0, deep fuzz & invariant)](./yearn-tokenized-strategy-dec24-deep/) | https://github.com/yearn/tokenized-strategy | `9b7a1811d8e63e28fc59f54aa0c1f98e6b2e307a` | 2026-12-24 |
| [Blood programming language (static audit)](./blood/) | https://github.com/anomalyco/blood | `ded82f1279f119821a9ab42cd392cadfc0977c40` (ahead of `v0.0.22`) | 2026-12-24 |
| [Instadapp Fluid (`fluid-contracts-public`, deep fuzz)](./fluid-contracts-dec24-r3/) | https://github.com/Instadapp/fluid-contracts-public | `404d73f91e6806f881f8dabeb30494f93f9e99b7` | 2026-12-24 |
| [Charm Finance Alpha Vaults v2](./charm-alpha-vaults-v2-dec24-r3/README.md) | `0174095f918b` | Immunefi `charm` ($6,000 max) | 2026-12-24 | Clean (0 payable; 26/26 Hardhat fork tests, 15,000 fuzz runs, 7,680 stateful invariant calls) |
| [BENQI (`sAVAX`)](./benqi-dec24-r3/README.md) | `e0cfd2447267` | Immunefi `benqi` ($500,000 max) | 2026-12-24 | Clean (0 payable; contracts-only repo / no upstream tests; 15,000 fuzz runs, 7,680 stateful invariant calls, 1/1 live Avalanche C-Chain fork test) |
| [Origin Protocol ARM (`arm-oeth`)](./origin-arm-oeth-dec24-r3/README.md) | `bc862ff6f60e` | Immunefi `originprotocol` ($1,000,000 max) | 2026-12-24 | Clean (0 payable; 476/476 local tests, 150,000 fuzz runs, 7/7 stateful invariant suites passed) |
| [Sky Ecosystem Diamond PAU (`diamond-pau`)](./sky-diamond-pau-dec24-r3/README.md) | `32b34ea19230` | Immunefi `sky` ($10,000,000 max) | 2026-12-24 | Clean (0 payable; 470/475 local unit+integration tests, 15,000 fuzz runs, 7,680 stateful invariant calls) |
| [OlympusDAO Bond Protocol (`bond-contracts`)](./bond-contracts-dec24-r3/README.md) | `eebeef2ef610` | Immunefi `olympus` ($3,333,333 max) | 2026-12-24 | Clean (0 payable; no upstream tests in repo; 38 contracts compiled, 20,000 real-stack fuzz runs, 128,000 stateful invariant calls) |
| [Threshold Network (`solidity-contracts`)](./threshold-solidity-contracts-dec24-r3/README.md) | `25e3b7538a39` | Immunefi `thresholdnetwork` ($100,000 max) | 2026-12-24 | Clean (0 payable; 380/380 Hardhat tests, 15,000 fuzz runs, 7,680 stateful invariant calls) |

## Notes

- Reviews are **static source-code analysis only**, except where a write-up explicitly records read-only deployment checks, local-fork simulation, offline tests, or a read-only fork over a public RPC. No transactions were sent to live networks.
- Where a review is a post-audit diff pass, only code between the last audited (or inferred-audited) commit and the current in-scope commit was examined in depth.
- Findings and recommended fixes, when present, are intended for operators and maintainers hardening their deployments.
- Origin ARM, dHEDGE, GammaSwap, and Nexus Mutual (2026-11-05) and Flux Finance (2026-11-06) are independent limited reviews. The status line for each is: "No validated reportable finding in this bounded review; production applicability not established." Read the linked write-up for the exact slice, recorded checks, and limits. They are not commissioned audits, coverage certificates, project endorsements, or accepted bounty reports.
- The Flux Finance row splits two passes. The documented review pinned no commit. The later setup inspection is pinned at `05bba79` and is labeled "test setup attempted, not executed (fork-dependent fixtures)." That pin does not cover the unpinned documented review, and no Flux test is recorded as passed or failed.
- deBridge contracts-v1 (2026-11-06) is a baseline run of the existing `test/00_SignatureVerifier.test.js` suite: 16 passing, 0 failing. It is not a security review and does not record a vulnerability finding. The November 9 section on that page is a separate bounded review.
- November 9, 2026 rows are bounded reviews. Each states: "No validated reportable finding in this bounded review; source-only unless noted; nothing submitted." Twyne's November 9 pass records a read-only mainnet fork over a public RPC and no transactions. Skipped fork tests, suites that did not execute, and the Raydium admin-only hardening note are described in the linked write-ups.
- November 20 and 22, 2026 rows are bounded reviews. Each states: "No validated reportable finding in this bounded review; source-only, or source-only plus local tests as recorded; nothing submitted." Lista DAO recorded 152 local Foundry tests passing. Sei recorded 2,014 local Go tests passing (7 skipped). DeFi Saver (Nov 20) and Hermetica tests were not run because they need a live-network fork. GMTrade program tests were not run because they need a live test-network connection.
- DeFi Saver (2026-11-14) is a bounded diff review: "No validated reportable finding in this bounded review; source-only plus offline unit tests (4 passing); nothing submitted." FluidView changes are in the program-excluded `views` folder.
- The DeFi Saver November 20 write-up is a later range (`cae44d54` → `c14d8e35`) than the November 14 CurveUsd/LlamaLend swapper review (`26146bf1` → `cae44d54`), and does not duplicate it.
- c-ares PR #1408 is an upstream hardening contribution merged on November 29, 2026. The PR describes it as defensive arithmetic hardening, "not a vulnerability report," and no severity or CVE is recorded. It may be eligible for Google Patch Rewards; nothing has been claimed yet.
- December 17, 2026 rows are deep reviews. Each states: "No validated reportable finding in this review; source-only plus local Foundry tests; nothing submitted." Lista DAO recorded 231 local Foundry tests passing; tests that need a BSC mainnet fork were skipped, so the `BrokerLiquidator.sol:1008` conclusion comes from reading the code. DeFi Saver recorded 6 of 24 baseline tests passing; the other 18 failed in `setUp` because they need an Ethereum mainnet fork.

## Services

Independent, source-focused security research:

- **Pay-per-bug research:** $150 per valid bug, after the project confirms the issue is in scope and is not a duplicate. Work stays on code the client provides or already publishes. Nothing is tested on live production systems unless the client explicitly authorizes a written scope.
- **Fixed-price security reviews:** quoted per project. A typical engagement is a scoped source review (and local tests where they can run offline), with a written report covering methodology, findings, and recommended fixes. Timeline and price depend on language, size, and whether a prior audit already covers the same code.

To inquire, open a GitHub issue on this repository or email the address on the [GitHub profile](https://github.com/GabrielAvenging).

## Tooling

Reviews use a local, user-level toolchain. Tools are pointed at checkouts on disk only, not at live hosts, RPC endpoints, or networks.

Typical inventory:

- **Smart contracts:** Slither, Aderyn, Semgrep (including Decurity's smart-contract rules), Mythril, Halmos, Echidna, Medusa, Wake, Foundry, Surya, and heimdall-rs (EVM decompiler, used only on local bytecode).
- **Rust, Go, C/C++, Python, and JavaScript:** rustc/cargo with clippy, cargo-audit, cargo-fuzz, and cargo-geiger; gosec, govulncheck, and staticcheck; clang with ASan/UBSan/libFuzzer, cppcheck, and flawfinder; bandit, pip-audit, and Atheris; njsscan.
- **Secrets and dependencies:** gitleaks, trufflehog (filesystem, no live verification), osv-scanner, syft, grype, and trivy (filesystem or local-repo mode only).
- **Deeper analysis:** CodeQL (OSI-approved open-source code or academic research only), Certora Prover (local formal specs), Ghidra and rizin (local binaries only), and Jazzer (Java fuzzing).
- **Authorized web testing helpers:** OWASP ZAP and ffuf are installed for manual, in-scope testing that a client has explicitly authorized. They are not used against any host by default.
- **Harness helpers:** selected [OSS-Fuzz](https://github.com/google/oss-fuzz) infra scripts for building local libFuzzer targets.

A machine-specific install list, versions, and skip reasons live with the scanner used for these reviews and are not part of this repository.
| [Alchemix v3 (`alchemix-finance/v3`)](./alchemix-v3-dec24-r3/README.md) | `f9532e07a70a` | Immunefi `alchemix-1` | 2026-12-24 | Clean (0 payable; own suite 1,446/1,522 passed, 74 failed, 2 skipped — classified; 170,000 core fuzz runs; stateful invariants 64x128) |
