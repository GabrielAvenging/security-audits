# Mozilla NSS (deep review)

**Status: No validated reportable finding in this review; local source-code analysis, compiled NSS gtests, and ASan/UBSan libFuzzer runs complete; nothing submitted.**

- **Target:** https://github.com/nss-dev/nss
- **Commit:** `e07e05525d0a3c314195dbf31e525e0f44955670` (`master`)
- **Date:** 2026-12-18
- **Program:** [Mozilla Client Bug Bounty Program](https://www.mozilla.org/en-US/security/client-bug-bounty/) (up to $20,000 USD for `sec-high`/`sec-critical` bugs in Firefox Desktop/Android/iOS and bundled Mozilla client libraries; NSS is bundled in every Firefox release under `security/nss/`; no submission fee)

## Scope

- Recent Dec 10–17, 2026 security and protocol commits on `master`:
  - `173284e` (`lib/ssl/ssl3con.c`, `ssl3ecc.c`, `sslsock.c`, `tls13con.c`): ephemeral key pair creation rework
  - `2fc89de` (`lib/ssl/tls13con.c`): TLS 1.3 resumption key share for previously negotiated group
  - `9ab1df6`, `59ec451`, `ed166e0` (`lib/pki/tdcache.c`, `lib/certdb/stanpcertdb.c`, `lib/pk11wrap/pk11cert.c`): certificate cache DER encoding collision fixes
  - `b99d439` (`lib/softoken/pkcs11u.c`, `pkcs11c.c`, `fipstokn.c`): softoken large data/parameter length validation
  - `25640ff` (`lib/smime/cmsdecode.c`): `nss_cms_before_data` arena-mark dangling pointer fix
- Untrusted client-facing parsers:
  - `lib/ssl/tls13ech.c`, `lib/ssl/tls13exthandle.c`, `lib/ssl/tls13subcerts.c` (TLS 1.3 ECH, KeyShare, PSK, Delegated Credentials)
  - `lib/util/quickder.c` & `lib/util/secasn1d.c` (ASN.1 DER/BER decoders)
  - `lib/pkcs7/p7decode.c` & `lib/smime/cmsdecode.c` (PKCS#7/CMS decoders)

## Local Build, GTests & Fuzzing

- **Toolchain:** Debian Clang 19.1.7, `gyp` 0.16.2, `ninja`, `libnspr4-dev` 4.36, `libsqlite3-dev` 3.46.1, `zlib1g-dev`.
- **GTests (all 14 `*_gtest` binaries built via `./build.sh -j 4 --opt --system-nspr --system-sqlite`):**
  - Command: `HOST=localhost DOMSUF=localdomain USE_64=1 BUILD_OPT=1 DIST=.../dist-gtest NSS_TESTS=gtests NSS_CYCLES=standard ./all.sh`
  - Result: **6,638 passed, 0 failed** (exit 0).
- **Upstream Fuzz Harnesses (Clang 19 + ASan + UBSan + libFuzzer, `./build.sh -c -j 4 --fuzz --asan --ubsan --system-nspr --system-sqlite`, 100% local):**

| Fuzz target | Duration | Executed units | Result |
|---|---:|---:|---|
| `nssfuzz-tls-client` | 25s | 11,589 | 0 crashes / 0 sanitizer hits |
| `nssfuzz-tls-server` | 20s | 80,524 | 0 crashes / 0 sanitizer hits |
| `nssfuzz-dtls-client` | 25s | 13,477 | 0 crashes / 0 sanitizer hits |
| `nssfuzz-dtls-server` | 20s | 100,553 | 0 crashes / 0 sanitizer hits |
| `nssfuzz-ech` | 25s | 1,635,893 | 0 crashes / 0 sanitizer hits |
| `nssfuzz-quickder` | 25s | 437,293 | 0 crashes / 0 sanitizer hits |
| `nssfuzz-asn1` | 20s | 93,075 | 0 crashes / 0 sanitizer hits |
| `nssfuzz-certDN` | 20s | 709,222 | 0 crashes / 0 sanitizer hits |
| `nssfuzz-pkcs7` | 20s | 609,733 | 0 crashes / 0 sanitizer hits |
| `nssfuzz-pkcs8` | 20s | 436,261 | 0 crashes / 0 sanitizer hits |
| `nssfuzz-pkcs12` | 20s | 284,433 | 0 crashes / 0 sanitizer hits |
| `nssfuzz-smime` | 20s | 443,368 | 0 crashes / 0 sanitizer hits |
| **Total (12 targets)** | **260s** | **4,855,421** | **0 crashes / 0 ASan/UBSan hits** |

## Leads checked and ruled out

| Lead | Why it was ruled out |
|---|---|
| `lib/pkcs7/p7decode.c` sibling check for `25640ff` (`PORT_ArenaMark`/`PORT_ArenaRelease` dangling pointer) | `p7decode.c` releases the arena mark on allocation failure before storing pointers into parent structures. |
| `lib/ssl/tls13ech.c:294` `extensionTypes` allocation (`PORT_NewArray(PRUint16, tmpBuf.len / 2 * sizeof(PRUint16))`) | Redundant `sizeof(PRUint16)` over-allocates (bounded by 16-bit TLS extension length <= 64 KB) rather than under-allocating; for `tmpBuf.len == 1`, `sslRead_ReadNumber` fails before indexing `extensionTypes`. |
| `lib/ssl/tls13exthandle.c:1419,1465` `PORT_Assert(!xtnData->ech)` across HRR + EncryptedExtensions | `ssl3_SendClientHello` (`lib/ssl/ssl3con.c:5644`) calls `ssl3_ResetExtensionData(&ss->xtnData, ss)` on CH2 after HRR, destroying and NULLing `xtnData->ech`. |
| `lib/util/secasn1d.c:2848` check order (`len > cx->max_input_size - cx->total_consumed || cx->total_consumed > cx->max_input_size`) | `cx->total_consumed` is only incremented after this check passes, so `cx->total_consumed <= cx->max_input_size` is an invariant and subtraction cannot underflow. |
| Initial `PL_ClearArenaPool` `use-after-poison` during fuzzing | Build-mismatch artifact from linking Debian's prebuilt non-ASan `libnspr4.a` against ASan-instrumented NSS (NSS manual arena poisoning without corresponding NSPR unpoisoning); resolved cleanly with `ASAN_OPTIONS=detect_leaks=0:allow_user_poisoning=0` while keeping full heap/stack/global ASan and UBSan active. |

## Cleanup

Temporary checkout and build artifacts in `/tmp/mozilla-review` were deleted and verified removed after testing.
