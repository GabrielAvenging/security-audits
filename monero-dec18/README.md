# Monero (deep review)

**Status: No validated reportable finding in this review; local source-code analysis, compiled C++ unit tests, and ASan/UBSan libFuzzer runs complete; nothing submitted.**

- **Target:** https://github.com/monero-project/monero
- **Commit:** `ac5ef17c0a7e0a857e8ee3a575487d5108469190` (`master`)
- **Date:** 2026-12-18
- **Program:** [Monero Vulnerability Response Process](https://github.com/monero-project/meta/blob/master/VULNERABILITY_RESPONSE_PROCESS.md) (pays in XMR from community pool; no KYC or submission fee stated; source code only; AI usage must be disclosed with working PoC)

## Scope

- Recent Dec 2026 protocol and security commits merged to `master`:
  - `4d9b845a` (TX relay v2: `request_manager.h`, `request_manager.cpp`, `txrequestqueue.h`, `cryptonote_protocol_handler.inl`)
  - `9f13dce0` & `58865ec0` (Tor/I2P inbound-only delayed tx relay; excluding hidden peers from sync targets)
  - `4fcce9fd` & `fac3060f` (`block_queue.cpp`: block span coordination across peers)
  - `dd32de4e` & `e417aee5` (`contrib/epee/src/file_io_utils.cpp`: safe file writer)
  - `e7faf6ab` (Boost portable archive negative length byte fix) & `a1509495` (zero-length `memcpy`/`memset` guard in `byte_stream`/`byte_slice`)
- Core untrusted input surfaces:
  - `contrib/epee/include/storages/portable_storage_from_bin.h` (binary deserialization)
  - `contrib/epee/include/net/http_protocol_handler.inl` (HTTP/RPC framing)
  - `src/serialization/binary_archive.h` & `src/serialization/container.h` (varint/container allocation bounds)
  - `src/p2p/net_node.inl` & `src/p2p/net_peerlist.cpp` (peerlist bounds)
  - `src/cryptonote_basic/cryptonote_format_utils.cpp`, `src/ringct/rctTypes.h`, `src/ringct/rctSigs.cpp`, `src/cryptonote_core/tx_verification_utils.cpp` (transaction parsing & RingCT verification)
  - `src/rpc/core_rpc_server.cpp` (restricted RPC endpoints)

## Local Build, Unit Tests & Fuzzing

- **Toolchain:** Debian Clang 19.1.7, Rust 1.100.1 (`fcmp_pp_rust`), Boost 1.83.0, libsodium, libzmq 4.3.5, libunbound, OpenSSL 3.5.10, Ninja.
- **Unit tests (`unit_tests` + `test_notifier`):**
  - Command: `./tests/unit_tests/unit_tests --data-dir .../tests/data --gtest_filter="-DNSResolver.*:DNS_PUBLIC.*"`
  - Result: **1,587 tests from 178 suites ran** — **1,580 PASSED**, **4 SKIPPED** (`fcmp_pp.force_init_gen_u_v`, `is_hdd.rotational_drive`, `is_hdd.ssd`, `tls/blocked_mode_client_ssl.key_update_allows_request_and_response/0`), **3 FAILED** initially.
  - `AddressFromURL.Success` and `AddressFromURL.Failure` failed only due to external DNSSEC TXT lookup (`updates.moneropulse.org`) in the offline environment; `notify.works` passed (100 ms) once helper `test_notifier` was built — **1,581/1,581 offline unit tests passed (0 offline failures)**.
- **Upstream Fuzz Harnesses (Clang 19 + ASan + UBSan + libFuzzer, `-DSANITIZE=ON -DOSSFUZZ=ON`, 100% local):**

| Fuzz target | Duration | Executed units | Result |
|---|---:|---:|---|
| `transaction_fuzz_tests` | 30s | 120 | 0 crashes / 0 sanitizer hits |
| `block_fuzz_tests` | 30s | 49,626 | 0 crashes / 0 sanitizer hits |
| `levin_fuzz_tests` | 30s | 41,139 | 0 crashes / 0 sanitizer hits |
| `p2p-commands_fuzz_tests` | 30s | 18,983 | 0 crashes / 0 sanitizer hits |
| `p2p-peerlist_fuzz_tests` | 30s | 11,879 | 0 crashes / 0 sanitizer hits |
| `http-client_fuzz_tests` | 30s | 48,450 | 0 crashes / 0 sanitizer hits |
| `load-from-binary_fuzz_tests` | 25s | 40,895 | 0 crashes / 0 sanitizer hits |
| `load-from-json_fuzz_tests` | 25s | 38,743 | 0 crashes / 0 sanitizer hits |
| `bulletproof_fuzz_tests` | 25s | 4,991 | 0 crashes / 0 sanitizer hits |
| `bulletproof-plus_fuzz_tests` | 25s | 8,458 | 0 crashes / 0 sanitizer hits |
| `parse-url_fuzz_tests` | 25s | 29,256 | 0 crashes / 0 sanitizer hits |
| `base58_fuzz_tests` | 25s | 3,697,418 | 0 crashes / 0 sanitizer hits |
| **Total (12 targets)** | **330s** | **3,989,958** | **0 crashes / 0 ASan/UBSan hits** |

## Leads checked and ruled out

| Lead | Why it was ruled out |
|---|---|
| `request_manager.cpp` (`enqueue_requests`, `record_round`, `erase_tx_request`) state/counter consistency | `let_it_fly` enforces `!request_is_in_flight(tx_hash)`, every insertion initializes `m_connection_stats[peer_id]` under `m_mutex`, and `remove_peer` erases container entries and stats atomically under `m_mutex`. |
| `rctSigs.cpp:1532` `verRctNonSemanticsSimple` indexing `CLSAGs[i]` / `MGs[i]` | Caller `expand_tx_and_ver_rct_non_sem` (`tx_verification_utils.cpp:64-65`) enforces `n_sigs == tx.vin.size()` and key-image equality before calling `verRctNonSemanticsSimple`, and `verRctSemanticsSimple` verifies `pseudoOuts.size() == CLSAGs.size()`/`MGs.size()`. |
| `cryptonote_format_utils.cpp:188` legacy Bulletproof `1 << (L.size() - 6)` shift | Empirically tested under UBSan via `transaction_fuzz_tests` (exit 0, no UBSan hit) and confirmed unreachable in source: `rctSigPrunable::serialize_rctsig_prunable` (`src/ringct/rctTypes.h:470`) calls `n_bulletproof_max_amounts(bulletproofs)` during deserialization, enforcing `L_size <= 10` before `expand_transaction_1` is ever reached. |
| `core_rpc_server.cpp` restricted RPC endpoints (`on_get_outs`, `on_get_transactions`, `on_get_output_distribution`) | Restricted mode enforces `MAX_RESTRICTED_GLOBAL_FAKE_OUTS_COUNT`, `RESTRICTED_TRANSACTIONS_COUNT`, and `req.amounts == {0}`. |
| `portable_storage_from_bin.h` & `container.h` deserialization OOM / recursion | Recursion capped at 100 (`EPEE_PORTABLE_STORAGE_RECURSION_LIMIT_INTERNAL`), `ps_min_bytes<T>::strict` and `do_reserve` bound upfront reservations against remaining buffer bytes. |

## Cleanup

Temporary checkout and build artifacts in `/tmp/monero-review` were deleted and verified removed after testing.
