# Blood Programming Language (`anomalyco/blood`) — Static Security Audit

- **Repository:** https://github.com/anomalyco/blood (MIT license, pre-alpha)
- **Pinned Commit:** `ded82f1279f119821a9ab42cd392cadfc0977c40` (latest `dev` HEAD; latest release tag `v0.0.22` is `0d07ddcf89721ce27cff19f8a346029fc0f28937`)
- **Date:** 2026-12-24
- **Private Issues Reported:** 0 (no Critical, High, or Medium exploitable vulnerabilities identified in this static review).

## Security Policy Summary (`.github/SECURITY.md`)
- **Reporting process:** Private reports via [GitHub Security Advisories](https://github.com/anomalyco/blood/security/advisories/new) with component, version/commit, OS/architecture, minimal reproducer, and attacker impact. Only the latest release and `dev` receive fixes.
- **In scope:** Compiler (memory safety, ownership/`needs`/`caps`/`ffi` bypasses, crashes on untrusted source), standard library and packages (memory safety, cryptography, TLS, certificate validation, native bindings, parsing untrusted input), CLI tools (`apps/`, installers, Homebrew/AUR), and build/release tooling.
- **Known & excluded:** Pre-alpha ownership-checker gaps (documented in `.github/SECURITY.md` and `docs/features/ownership-spec.md`), unaudited pre-alpha status of `std.crypto`/`pkg/tls` (including missing dynamic constant-time CI on `arm64`, `--dev`, and Argon2), `std.Map` predictable hashing (`std.SecureMap` is recommended for untrusted keys), `allow_ffi: true` not being a sandbox, and untrusted `.blood/` build caches.

## Methodology
Static source-code review of a local temporary checkout (deleted after review). No live hosts, networks, or external services were touched. Findings were triaged for concrete exploitability, scope alignment, and deduplication against documented pre-alpha limitations.

## Areas Reviewed
1. **Compiler ownership/capability gates & runtime (`compiler/own/`, `compiler/query/stage/`, `std/rt/`, `std/sync/`):**
   - Verified `std.Unsafe` is excluded from manifest grants (`compiler/query/stage/entry_needs.blood:67-70`, `provides.blood:309`).
   - Checked `std/rt/buf.blood`, `std/rt/mem.blood`, and `std/rt/arena.blood` for allocation-size integer overflows and alignment wrap; `cap * elem_size + BUF_GUARD_BYTES` uses trapping overflow, and `arena_alloc` (`std/rt/arena.blood:65-71`) validates power-of-two alignment and wrap (`begin < start || begin > lim || bytes > lim - begin`) before delegating to `@overflow(trap)` `arena_slow`.
   - Known pre-alpha ownership-checker gaps were excluded per policy.
2. **Parsers (`std/json/`, `pkg/http/`, `pkg/toml/`, `pkg/tar/`, `pkg/zip/`):**
   - `std/json`: enforces `std.json.MAX_DEPTH` (128) across scanning/skipping (`std/json/parse.blood:1186,1298,1429`) and strict RFC 8259 scalar boundaries.
   - `pkg/http`: enforces RFC 9112 §6.3 framing in `pkg/http/http.blood:1018-1375` (rejects `Transfer-Encoding` on HTTP/1.0, rejects `Content-Length` + `Transfer-Encoding` combinations, rejects duplicate `Transfer-Encoding` and conflicting `Content-Length`, enforces `Host` on HTTP/1.1, default `MAX_HEAD = 8192` and `MAX_HEADERS = 32`). `pkg/http/h1/chunked.blood` bounds chunk-size hex digits (32), extensions (4,096 B), trailers (16,384 B), and empty reads. `pkg/http/h2/hpack.blood` enforces `H2_MAX_FIELDS = 128` and `H2_MAX_LIST = 65536`. `pkg/http/client/redirect.blood` defaults `strip_sensitive_cross_origin = true` and `allow_https_downgrade = false`. `pkg/http/client/decompress.blood` enforces decoded byte and zstd window (8 MiB) caps and rejects stacked codings. `pkg/http/server/static.blood` enforces `ReadNonBlockNoFollow`, `FileKind.File`, and `file_id` verification.
   - `pkg/toml`: enforces `MAX_DEPTH` (`pkg/toml/value.blood:195,203`, `ValueFault.Depth`).
3. **TLS & Cryptography (`pkg/tls/`, `pkg/http/tls/`, `std/crypto/`, `pkg/jwt/`):**
   - TLS 1.3 only with system trust roots loaded by default (`pkg/http/tls/native_tls/provider.blood`) and cleartext HTTP disabled by default (`FetchError.Insecure`).
   - `pkg/tls/x509/verify.blood`: rejects SHA-1 signatures on peer/intermediate certificates (`SigAlg.RsaPkcs1Sha1` / `EcdsaSha1` unconditionally fail `BadSignature` at lines 295–296; parsed only for legacy trust-anchor DER headers), enforces SAN-only hostname matching (no CN fallback), `BasicConstraints` `cA` and `pathLenConstraint`, `KeyUsage`, `ExtendedKeyUsage`, `NameConstraints` (including IPv4-mapped IPv6), and DoS budgets (`X509_MAX_DEPTH = 8`, `X509_NAME_BUDGET = 1024`, `X509_SIGNATURE_BUDGET = 32`).
   - `pkg/tls/record.blood`: rotates keys at `2^23` records and refuses decryption at `2^24` (`SeqOverflow`), staying under AES-GCM's `2^24.5` limit.
   - `std/crypto/`: provides `ct_eq`, `ct_eq_fixed`, and `ct_eq16` with `black_box` barriers; AEAD open paths verify tags in constant time and zeroize partial output on mismatch; `ed25519_verify_bytes` enforces canonical `S < L` and prime-order keys; `ed25519_create_key_file` (`std/crypto/ed25519.blood:183-204`) uses `O_WRONLY | O_CREAT | O_EXCL` mode `0600` with `volatile_zero` and `fsync`; `std.rand.Rng` (SplitMix64) is not used for secrets. `pkg/jwt` enforces double algorithm pinning and unconditionally rejects `"alg": "none"`.
4. **Archive & ZIP extraction (`pkg/tar/`, `pkg/zip/`):**
   - `pkg/tar` implements fail-closed path and symlink validation (`PathFault`, `PathIndex`, `Options.extract()`) rejecting traversal, absolute paths, Windows drive prefixes, backslashes, duplicates, conflicts, forward hardlinks, and escaping symlinks.
   - `pkg/zip` implements strict zip-bomb bounds, overlap checks, duplicate detection, and CRC-32/size verification, but lacks built-in path-traversal and symlink validation (see Low finding #1).
5. **Installer (`tools/install/install.sh`):**
   - Uses `set -eu`, HTTPS-only TLS 1.2+ (`curl -q --proto '=https' --tlsv1.2 --max-redirs 5`), fail-closed `SHA256SUMS.txt` validation, pre-extraction `tar -tf`/`tar -tvf` inspection rejecting absolute paths, drive letters, `..`, and non-regular entries (symlinks, hardlinks, devices), `mktemp -d` staging, atomic `mkdir` locking, no `sudo`, no shell profile edits, and `main "$@"` wrapping against truncated `curl | sh`.
   - Lacks cryptographic signature/attestation verification on `SHA256SUMS.txt` (see Low finding #3).
6. **CLI apps & `std/` skim (`apps/bgrep/`, `apps/bfd/`, `apps/bjq/`, `std/`):**
   - `bgrep`: streams 64 KiB chunks for decompression; spawns external decompressors (`bzip2 -dc`, `xz -dc`, `lz4 -dc`, `uncompress -c`) reading from stdin via duplicated FD with no filename operand (immune to filename argument injection) and `POSIX_SPAWN_CLOEXEC_DEFAULT`.
   - `bfd`: `Exec.parse_raw` executes child commands directly via argv without shell interpolation.
   - `bjq`: incomplete module path containment in `lookup_module` (see Low finding #2).

## Findings by Severity

### Critical (0)
None.

### High (0)
None.

### Medium (0)
None.

### Low (4)

1. **Missing path-traversal and symlink-entry validation in `pkg/zip`**
   - **Location:** `pkg/zip/zip/directory.blood:559-567`, `pkg/zip/zip.blood`
   - **Detail:** `pkg/zip` is a pure in-memory container reader (`caps: []`) that validates entry names only for non-empty, NUL-free valid UTF-8 up to 65,535 bytes. Unlike `pkg/tar` (which ships fail-closed `PathFault` and `Options.extract()`), `pkg/zip` accepts entries with `../` segments, leading `/`, backslashes, Windows drive prefixes (`C:\`), and Unix symlink mode bits in `external_attrs` without offering a safe-extraction path validator or option. Callers that extract entries to disk without re-implementing full path/symlink checks are exposed to Zip-Slip.
   - **Recommendation:** Provide a fail-closed safe-path validator (e.g., `Options.extract()` or `Entry.validate_extract_path()`) mirroring `pkg/tar/path.blood`, and document Zip-Slip/symlink risks prominently in `pkg/zip/README.md`.

2. **Incomplete module path containment in `apps/bjq`**
   - **Location:** `apps/bjq/query/modules.blood:111-157`
   - **Detail:** `lookup_module` enforces `if part == ".."` by splitting only on `'/'`, then joins the module name onto each library root via `root.join_str(name.concat(ext))`. Because `std.path.OsPath.join_in` replaces the base path when given an absolute segment, an import such as `import "/abs/path" as $x;` (or `..\` on Windows) bypasses the library root check. Additionally, `search_paths` accepts arbitrary absolute `options.search` paths from query metadata. While `bjq` is a local CLI tool where queries are normally user-supplied, this diverges from upstream `jq`'s `validate_relpath` restriction if `bjq -L <dir>` is used with untrusted filters.
   - **Recommendation:** Reject leading `'/'`, backslashes, drive prefixes, and `".."` segments in `lookup_module`, and restrict `options.search` to relative paths resolved inside configured library directories.

3. **No cryptographic signature or provenance attestation verification in `tools/install/install.sh`**
   - **Location:** `tools/install/install.sh:459-467`
   - **Detail:** `install.sh` downloads `SHA256SUMS.txt` over HTTPS from the same GitHub Release URL as the toolchain archive. This protects against transport corruption and truncation, but not against a compromised release asset or GitHub account modifying both the archive and `SHA256SUMS.txt` together.
   - **Recommendation:** Sign `SHA256SUMS.txt` (e.g., Sigstore/cosign or GitHub Build Provenance Attestations) and verify the signature/attestation when verification tooling is present or via an opt-in strict mode.

4. **Unkeyed deterministic hashing on untrusted keys in archive and TOML parsers**
   - **Location:** `pkg/tar/path/index.blood:55-82`, `pkg/zip/zip/index.blood:55-70`, `pkg/toml/cst.blood:645-678`, `pkg/toml/parse/doc.blood:77`
   - **Detail:** The internal open-addressing hash tables for archive entry names (`pi_hash`, `IDX_WYP0` wyhash) and TOML keys/table addresses (`hash_bytes_fast`) use fixed compile-time seeds. Adversarially crafted archives or TOML files with colliding names can trigger O(N²) CPU probing (bounded in `pkg/zip` by `DEFAULT_MAX_ENTRIES = 16,384`, though still quadratic within the cap).
   - **Recommendation:** Seed parser hash tables with a per-parse random key when parsing untrusted inputs (or use SipHash / `std.SecureMap`-style keyed hashing).

### Informational (2)

1. **Documented pre-alpha exclusions:** Known ownership-checker gaps (`.github/SECURITY.md`, `docs/features/ownership-spec.md`), unaudited pre-alpha status of `std.crypto`/`pkg/tls`, lack of dynamic constant-time CI on `arm64`/`--dev`/Argon2, and `std.Map`'s predictable hash are already publicly documented and excluded from findings.
2. **Notable positive security controls:** Strict `std.Unsafe` capability gating, trapping runtime allocation math, RFC 9112 HTTP/1.1 smuggling resistance, TLS 1.3-only with SHA-1 peer rejection and key-update limits, `bgrep` FD-based stdin piping to external decompressors, and hardened `install.sh` archive inspection and atomic staging.
