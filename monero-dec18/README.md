# Monero (deep review)

**Status: No validated reportable finding in this review; local source-code analysis only (missing system dev headers prevented building C++ unit tests); nothing submitted.**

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
  - `src/cryptonote_basic/cryptonote_format_utils.cpp`, `src/ringct/rctSigs.cpp`, `src/cryptonote_core/tx_verification_utils.cpp` (transaction parsing & RingCT verification)
  - `src/rpc/core_rpc_server.cpp` (restricted RPC endpoints)

## Methodology

1. Verified program rules and scope from the Monero VRP.
2. Audited recent Dec 2026 PRs and traced untrusted peer/RPC input paths for length/offset/count validation, allocation bounds, integer overflow/underflow, memory lifetimes, and consensus invariants.
3. Local build check: system development headers (`/usr/include/boost`, `/usr/include/sodium*`, `/usr/include/zmq*`, `/usr/include/unbound*`) were not present on the review box (only runtime `.so` packages), so `tests/unit_tests` could not be compiled locally; all findings are from static code-path analysis. No live nodes or networks were touched.

## Leads checked and ruled out

| Lead | Why it was ruled out |
|---|---|
| `request_manager.cpp` (`enqueue_requests`, `record_round`, `erase_tx_request`) state/counter consistency | `let_it_fly` enforces `!request_is_in_flight(tx_hash)`, every insertion initializes `m_connection_stats[peer_id]` under `m_mutex`, and `remove_peer` erases container entries and stats atomically under `m_mutex`. |
| `rctSigs.cpp:1532` `verRctNonSemanticsSimple` indexing `CLSAGs[i]` / `MGs[i]` | Caller `expand_tx_and_ver_rct_non_sem` (`tx_verification_utils.cpp:64-65`) enforces `n_sigs == tx.vin.size()` and key-image equality before calling `verRctNonSemanticsSimple`, and `verRctSemanticsSimple` verifies `pseudoOuts.size() == CLSAGs.size()`/`MGs.size()`. |
| `cryptonote_format_utils.cpp:188` legacy Bulletproof `1 << (L.size() - 6)` shift without upper-bound check | Unlike `bulletproof_plus` (which calls `n_bulletproof_plus_max_amounts`), legacy Bulletproof omits the `L.size() <= 10` check during `expand_transaction_1`. However, `max_outputs` is only compared against `tx.vout.size()` (not used for allocation), `V.resize` uses `tx.vout.size()`, and `verRctSemanticsSimple` immediately rejects `L.size() > 10` via `n_bulletproof_amounts_base`. Non-payable UBSan-only hygiene issue with no crash, memory corruption, or consensus impact in release builds. |
| `core_rpc_server.cpp` restricted RPC endpoints (`on_get_outs`, `on_get_transactions`, `on_get_output_distribution`) | Restricted mode enforces `MAX_RESTRICTED_GLOBAL_FAKE_OUTS_COUNT`, `RESTRICTED_TRANSACTIONS_COUNT`, and `req.amounts == {0}`. |
| `portable_storage_from_bin.h` & `container.h` deserialization OOM / recursion | Recursion capped at 100 (`EPEE_PORTABLE_STORAGE_RECURSION_LIMIT_INTERNAL`), `ps_min_bytes<T>::strict` and `do_reserve` bound upfront reservations against remaining buffer bytes. |

## Cleanup

Temporary checkout `/tmp/monero-review` was deleted and verified removed after the review.
