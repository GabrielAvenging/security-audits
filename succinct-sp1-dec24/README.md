# Succinct SP1 (Verifier & zkVM Lib)

**Status: No validated reportable finding in this review; static source-code analysis only; nothing submitted.**

- **Target:** https://github.com/succinctlabs/sp1
- **Commit:** `7534b7c89e2747b42a2b989abc9c2a7518118ab8` (`dev`)
- **Date:** 2026-12-24
- **Program:** [Immunefi SP1](https://immunefi.com/bug-bounty/sp1/information/) (no KYC; no submission fee; Critical up to $1M)

## Scope

- Reviewed in-scope verifier and zkVM library files: `crates/prover/src/verify.rs`, `crates/zkvm/lib/src/verify.rs`, and `crates/zkvm/lib/src/ecdsa.rs`.

## Leads checked and ruled out

| Lead | Why it was ruled out |
|---|---|
| `crates/prover/src/verify.rs:800-887` Groth16 & Plonk BN254 public input / metadata binding | Parses all 5 public inputs with 32-byte length check, rejects nonzero `exit_code` unless `experimental` is enabled, validates `vk_root` and `vk.hash_bn254()`, enforces `encoded_bytes.len() >= 96 + 256`, and checks `encoded_bytes[0..96]` matches `(exit_code, vk_root, proof_nonce)`. |
| `crates/prover/src/verify.rs:321-650` core shard & recursion proof checks | Verifies contiguous memory init/finalize addresses & page indices across shards, zero-address init/finalize, `is_untrusted_programs_enabled` / `mprotect` config parity, `vk_root`, `is_complete == 1`, and `sp1_vk_digest == vk.hash_koalabear()`. |
| `crates/prover/src/verify.rs:899-914` `verify_public_values` digest check | Verifies `SP1PublicValues` SHA-256 or BLAKE3 BN254 hash directly against `expected_public_values_hash`. |
| `crates/zkvm/lib/src/verify.rs:7-20` `verify_sp1_proof` transmute safety | Enforces `target_endian = "little"` at compile time before transmuting fixed-size arrays for `syscall_verify_sp1_proof`. |

## Tests

- Static source-code review only; no live networks or external services touched.

## Result

**No payable finding** in the reviewed scope. Temporary checkout deleted after review.
