# c-ares PR #1408: size_t overflow guards before NUL-terminated allocations

**Status: Merged upstream hardening fix. The PR itself describes it as "defensive arithmetic hardening... not a vulnerability report."**

- **Target:** [c-ares/c-ares](https://github.com/c-ares/c-ares) (asynchronous DNS resolver library, C)
- **Pull request:** [#1408, "ares: guard size_t additions before NUL-terminated allocations"](https://github.com/c-ares/c-ares/pull/1408)
- **Author:** `GabrielAvenging`
- **Merge commit:** [`3a87f9aac146165d6c5d13049df6743e1a8c3bb1`](https://github.com/c-ares/c-ares/commit/3a87f9aac146165d6c5d13049df6743e1a8c3bb1) on `main`
- **Merged:** November 29, 2026, 4:33 PM ET, by maintainer `bradh352` (approved review at 4:33 PM ET the same day)
- **Change size:** 5 files, +167 / −8, one commit (`b38a4b44`)

## Summary

Four allocation sites in c-ares computed a buffer size as a `size_t` addition with no overflow check. If the sum wrapped, the allocation came out too small and the copies that followed could write past it. PR #1408 adds a shared checked-addition helper, `ares_size_t_add_overflow()`, and uses it at all four sites. A wrapped size now returns `ARES_ENOMEM`. The PR also adds unit tests for the helper and a regression test for the three buffer helpers.

## Affected component and versions

| File | Function | Unchecked expression |
|---|---|---|
| `src/lib/ares_search.c` | `ares_cat_domain()` | `nlen + 1 + dlen + 1` |
| `src/lib/str/ares_buf.c` | `ares_buf_tag_fetch_strdup()` | `ptr_len + 1` |
| `src/lib/str/ares_buf.c` | `ares_buf_fetch_str_dup()` | `len + 1` |
| `src/lib/str/ares_buf.c` | `ares_buf_fetch_bytes_dup()` (only when `null_term` is set) | `len + 1` |

- **Fixed in:** `main` at merge commit `3a87f9aa` (Nov 29, 2026).
- **Released version:** The newest c-ares release listed on GitHub is v1.34.9 (Oct 19, 2026 ET), which came out before the merge. No release containing the fix was listed as of Dec 15, 2026.
- **Versions:** Fixed on `main` after v1.34.9; no release with the fix yet (checked Dec 15, 2026).

## How it was found

The unchecked additions were found through AI-assisted code review, not fuzzing.

Earlier local patch sketches, dated Nov 9, 2026, 6:22 PM ET, guarded the same four sites with direct `SIZE_MAX` comparisons. The merged version uses the shared helper instead.

The fix may be eligible for Google Patch Rewards; nothing has been claimed yet.

## Root cause

Each site added 1 or 2 to a length to make room for a separator or terminating NUL, then passed the sum to `ares_malloc()` without checking for wrap-around. `size_t` arithmetic wraps silently.

`ares_cat_domain()` before the fix:

```c
size_t nlen = ares_strlen(name);
size_t dlen = ares_strlen(domain);

*s = ares_malloc(nlen + 1 + dlen + 1);
```

The PR description says that on a 32-bit `size_t`, two large strings can wrap this sum, "and the copies that follow write past the short buffer."

`ares_buf_tag_fetch_strdup()` before the fix (the other two buffer helpers follow the same `len + 1` pattern):

```c
*str = ares_malloc(ptr_len + 1);
```

When the length is `SIZE_MAX`, `len + 1` wraps to 0. The PR describes it this way: "allocated len + 1, which wraps to zero when len is SIZE_MAX."

## The fix

A new helper next to the existing `ares_size_t_mul_overflow()` (`src/lib/util/ares_math.c`):

```c
ares_bool_t ares_size_t_add_overflow(size_t a, size_t b, size_t *res)
{
  if (a > SIZE_MAX - b) {
    return ARES_TRUE;
  }
  *res = a + b;
  return ARES_FALSE;
}
```

`ares_cat_domain()` after the fix:

```c
if (ares_size_t_add_overflow(nlen, dlen, &total) ||
    ares_size_t_add_overflow(total, 2, &total)) {
  *s = NULL;          /* LCOV_EXCL_LINE: DefensiveCoding */
  return ARES_ENOMEM; /* LCOV_EXCL_LINE: DefensiveCoding */
}

*s = ares_malloc(total);
```

`ares_buf_fetch_str_dup()` after the fix. The check runs before charset validation, which would otherwise walk `len` bytes:

```c
/* Room for the NUL.  Check before charset validation, which walks len
 * bytes, and before the allocation, which would wrap to zero. */
if (ares_size_t_add_overflow(len, 1, &alloclen)) {
  return ARES_ENOMEM;
}
```

**Tests** (`test/ares-test-internal.cc`):
- `Math.SizeTAddOverflow` covers normal sums, the `SIZE_MAX` boundaries, the rule that `*res` is left untouched on overflow, and the `nlen + dlen + 2` pattern used by `ares_cat_domain()`.
- `LibraryTest.BufFetchDupNulOverflow` builds a const buffer whose reported length is `SIZE_MAX`. It checks that each of the three buffer helpers returns `ARES_ENOMEM` and never asks the allocator for the wrapped size 0. It also checks the non-NUL path of `ares_buf_fetch_bytes_dup()` and a normal successful copy.

## Maintainer review

The only review is an approval from maintainer `bradh352`. There are no other comments on the PR. The approval says:

> "Thanks. A shared `ares_size_t_add_overflow()` next to `ares_size_t_mul_overflow()` is the right way to do this, and checking before the charset scan matters. I confirmed `BufFetchDupNulOverflow` fails on `main` at all three buffer sites and passes here, including under the address and undefined-behaviour sanitizers. #1416 covers the same three helpers, so I am closing it in favour of this one."

[#1416](https://github.com/c-ares/c-ares/pull/1416), opened by another contributor on Nov 17, 2026, proposed `SIZE_MAX` checks for the same three `ares_buf` helpers. It was closed without merging on Nov 29, 2026, 4:33 PM ET, when #1408 was merged.

## Impact and severity

- The PR describes the change as "defensive arithmetic hardening of local API and buffer helpers" and states: "DNS wire lengths that reach these fetchers are far below SIZE_MAX, and ares_cat_domain() is not a DNS message parser. It is not a vulnerability report."
- #1416 likewise says none of the three buffer helpers "are reachable from parsing DNS wire input since message sizes are capped at 64k" and calls its checks "defense-in-depth for public API callers."
- **Severity:** none assigned. No CVE, advisory, or severity rating appears in the sources. This write-up presents the change as hardening, not as a fixed vulnerability.
- **Program:** may be eligible for Google Patch Rewards; nothing has been claimed yet.

## Timeline (ET)

| When (ET) | Event |
|---|---|
| Nov 9, 2026, 6:22 PM | Local patch sketches for the same four sites (file headers) |
| Nov 9, 2026, 6:56 PM | Commit `b38a4b44` authored |
| Nov 9, 2026, 7:04 PM | PR #1408 opened |
| Nov 17, 2026, 3:30 AM | #1416 opened by another contributor, covering the same three buffer helpers |
| Nov 29, 2026, 4:33 PM | Maintainer `bradh352` approves #1408 |
| Nov 29, 2026, 4:33 PM | #1408 merged to `main` as `3a87f9aa`; #1416 closed |

## Links

- Pull request: https://github.com/c-ares/c-ares/pull/1408
- Merge commit: https://github.com/c-ares/c-ares/commit/3a87f9aac146165d6c5d13049df6743e1a8c3bb1
- PR head commit: https://github.com/c-ares/c-ares/pull/1408/commits/b38a4b4418641891cb2789d354ab5d6065c0d857
- Overlapping PR closed in favor of #1408: https://github.com/c-ares/c-ares/pull/1416

## Limits

- Based only on the public PR, its diff, its review, the merge commit, #1416, and local notes. No code was built or tested for this write-up.
