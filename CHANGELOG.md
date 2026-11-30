# Changelog

## gh-pr-audit 0.2.1

Three follow-up issues resolved with red-green tests.

- [#11](https://github.com/nyx60002/gh-pr-audit/issues/11) — JSON now exposes `future_count` and `future_urls` via a shared helper.
- [#12](https://github.com/nyx60002/gh-pr-audit/issues/12) — `--checks-workers` bounds concurrent check lookups (1-8) and duplicates are fetched once.
- [#10](https://github.com/nyx60002/gh-pr-audit/issues/10) — no more false truncation warnings from repeated URLs in `gh search` pages.

27 unit tests passing, no runtime dependencies added.
---

## gh-pr-audit 0.2.0

All seven project issues closed, with a red-green test written before every production change.

- [PR #8](https://github.com/nyx60002/gh-pr-audit/pull/8) — redact GitHub tokens and token-bearing URL userinfo from `gh` errors.
- [PR #9](https://github.com/nyx60002/gh-pr-audit/pull/9) — warn when a role search hits `--limit` (`truncated` in JSON).
- Future-dated PR ages clamped to `0d` with a report warning ([issue #5](https://github.com/nyx60002/gh-pr-audit/issues/5)).
- Validated `gh` executable path, `GH_PR_AUDIT_GH_PATH` override and `--verbose` ([issue #6](https://github.com/nyx60002/gh-pr-audit/issues/6)).
- `--org OWNER` for organization-wide audits, mutually exclusive with `--mine` ([issue #4](https://github.com/nyx60002/gh-pr-audit/issues/4)).
- Opt-in `--checks` for CI status with graceful API-error degradation ([issue #3](https://github.com/nyx60002/gh-pr-audit/issues/3)).
- Contributor guide and issue/PR templates ([issue #7](https://github.com/nyx60002/gh-pr-audit/issues/7)).

23 unit tests passing. No runtime dependencies added.