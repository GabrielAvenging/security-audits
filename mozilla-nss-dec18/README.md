# Mozilla NSS (deep review)

**Status: No validated reportable finding in this review; local source-code analysis only (missing `gyp` and NSPR/SQLite/zlib dev headers prevented building `gtests`); nothing submitted.**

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

## Methodology

1. Verified Mozilla Client Bug Bounty scope and eligibility for bundled NSS.
2. Audited recent Dec 2026 commits and traced untrusted TLS 1.3, ECH, ASN.1 DER/BER, and PKCS#7/CMS parser paths for length/offset/integer bounds, arena lifetimes, and error-path cleanup.
3. Local build check: `gyp` and system dev headers (`/usr/include/nspr`, `/usr/include/sqlite3.h`, `/usr/include/zlib.h`) were not installed on the review box, so NSS `gtests` could not be compiled locally; all findings are from static code-path analysis. No live hosts or services were touched.

## Leads checked and ruled out

| Lead | Why it was ruled out |
|---|---|
| `lib/pkcs7/p7decode.c` sibling check for `25640ff` (`PORT_ArenaMark`/`PORT_ArenaRelease` dangling pointer) | `p7decode.c` releases the arena mark on allocation failure before storing pointers into parent structures. |
| `lib/ssl/tls13ech.c:294` `extensionTypes` allocation (`PORT_NewArray(PRUint16, tmpBuf.len / 2 * sizeof(PRUint16))`) | Redundant `sizeof(PRUint16)` over-allocates (bounded by 16-bit TLS extension length <= 64 KB) rather than under-allocating; for `tmpBuf.len == 1`, `sslRead_ReadNumber` fails before indexing `extensionTypes`. |
| `lib/ssl/tls13exthandle.c:1419,1465` `PORT_Assert(!xtnData->ech)` across HRR + EncryptedExtensions | `ssl3_SendClientHello` (`lib/ssl/ssl3con.c:5644`) calls `ssl3_ResetExtensionData(&ss->xtnData, ss)` on CH2 after HRR, destroying and NULLing `xtnData->ech`. |
| `lib/util/secasn1d.c:2848` check order (`len > cx->max_input_size - cx->total_consumed || cx->total_consumed > cx->max_input_size`) | `cx->total_consumed` is only incremented after this check passes, so `cx->total_consumed <= cx->max_input_size` is an invariant and subtraction cannot underflow. |
| `lib/util/quickder.c` `definite_length_decoder` & `GetItem` | Subtraction-safe bounds checks (`data_length > (buf_length - used_length)`), canonical DER length checks, and overflow-safe `includeTag` addition. |

## Cleanup

Temporary checkout `/tmp/mozilla-review` was deleted and verified removed after the review.
